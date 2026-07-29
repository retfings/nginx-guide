# 第 14 章：生产部署与最佳实践

**前置知识**：全部章节

**主题**：Docker 化部署、高可用方案、配置管理、安全加固、排错技巧

**预计时间**：50 分钟

## 学习目标

学完本章后，你将能够：
- 使用 Docker Compose 编排 Nginx 服务
- 设计高可用的反向代理架构
- 建立配置管理规范
- 对 Nginx 进行安全加固
- 排查常见问题

## 内容

### 14.1 Docker 化部署

#### 14.1.1 自定义 Dockerfile

```dockerfile
# Dockerfile
FROM nginx:1.26-alpine

# 删除默认配置
RUN rm /etc/nginx/conf.d/default.conf

# 复制自定义配置
COPY nginx.conf /etc/nginx/nginx.conf
COPY sites-enabled/*.conf /etc/nginx/conf.d/

# 复制 SSL 证书
COPY ssl/ /etc/nginx/ssl/

# 复制静态资源
COPY html/ /usr/share/nginx/html/

# 健康检查
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget -qO- http://localhost/health || exit 1

EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]
```

#### 14.1.2 Docker Compose 编排

```yaml
# docker-compose.yml
version: "3.8"

services:
  nginx:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: nginx-prod
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./sites-enabled:/etc/nginx/conf.d:ro
      - ./ssl:/etc/nginx/ssl:ro
      - ./html:/usr/share/nginx/html:ro
      - ./logs:/var/log/nginx
    restart: unless-stopped
    networks:
      - frontend
      - backend
    depends_on:
      - app1
      - app2

  app1:
    image: your-app:latest
    container_name: app-instance-1
    networks:
      - backend
    environment:
      - NODE_ENV=production

  app2:
    image: your-app:latest
    container_name: app-instance-2
    networks:
      - backend
    environment:
      - NODE_ENV=production

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # 后端网络不对外暴露
```

### 14.2 高可用架构

#### 14.2.1 双机主备（Keepalived + Nginx）

```bash
# /etc/keepalived/keepalived.conf（主节点）
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1234
    }
    virtual_ipaddress {
        192.168.1.100  # VIP
    }
    track_script {
        chk_nginx
    }
}

# 健康检查脚本
vrrp_script chk_nginx {
    script "/etc/keepalived/check_nginx.sh"
    interval 2
    weight -20
}
```

```bash
# /etc/keepalived/check_nginx.sh
#!/bin/bash
if systemctl is-active nginx > /dev/null 2>&1; then
    exit 0
fi
exit 1
```

#### 14.2.2 DNS 轮询

```nginx
# 多个 Nginx 入口节点
# DNS 配置
# api.example.com  A  192.168.1.10
# api.example.com  A  192.168.1.11
# api.example.com  A  192.168.1.12
```

#### 14.2.3 Multi-Zone 部署

```
                    +-----------------+
                    |  Global Load    |
                    |  Balancer (DNS) |
                    +--------+--------+
                             |
            +----------------+----------------+
            |                |                |
    +-------+----+   +-------+----+   +-------+----+
    | Zone 1     |   | Zone 2     |   | Zone 3     |
    | Nginx LB   |   | Nginx LB   |   | Nginx LB   |
    +-------+----+   +-------+----+   +-------+----+
            |                |                |
    +-------+----+   +-------+----+   +-------+----+
    | App Nodes  |   | App Nodes  |   | App Nodes  |
    +------------+   +------------+   +------------+
```

### 14.3 配置管理策略

#### 14.3.1 环境分离

```
config/
├── base/
│   ├── main.conf          # 公共配置
│   ├── ssl.conf           # SSL 配置片段
│   ├── gzip.conf          # Gzip 配置片段
│   ├── proxy.conf         # 代理配置片段
│   └── security.conf      # 安全头配置片段
├── development/
│   ├── nginx.conf
│   └── sites/
├── staging/
│   ├── nginx.conf
│   └── sites/
└── production/
    ├── nginx.conf
    └── sites/
```

#### 14.3.2 配置模板化（使用环境变量）

```nginx
# 在 nginx.conf 中使用变量
server {
    listen ${NGINX_PORT:-80};
    server_name ${DOMAIN_NAME:-localhost};

    location / {
        proxy_pass http://${BACKEND_HOST:-backend}:${BACKEND_PORT:-3000};
    }
}
```

使用 `envsubst` 替换变量：

```bash
# 在 Docker 启动时替换
envsubst '${NGINX_PORT} ${DOMAIN_NAME} ${BACKEND_HOST} ${BACKEND_PORT}' \
    < /etc/nginx/nginx.conf.template \
    > /etc/nginx/nginx.conf
```

#### 14.3.3 配置验证 CI

```yaml
# .github/workflows/nginx-test.yml
name: Nginx Configuration Test

on:
  push:
    paths:
      - "config/**"
      - "sites/**"

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Test Nginx Config
        uses: nginxinc/nginx-config-tester@v1
        with:
          config-dir: ./config
          sites-enabled-dir: ./sites-enabled
```

### 14.4 安全加固清单

#### 14.4.1 最小权限原则

```nginx
# 1. 使用非 root 用户运行
user nginx;

# 2. 限制访问敏感路径
location ~ /\. {
    deny all;
    access_log off;
}

location ~ (\.env|\.git|\.svn|composer\.json|package\.json) {
    deny all;
    access_log off;
}

# 3. 隐藏 Nginx 版本号
server_tokens off;

# 4. 限制请求方法
if ($request_method !~ ^(GET|HEAD|POST|PUT|DELETE)$) {
    return 405;
}
```

#### 14.4.2 防止常见攻击

```nginx
# 防止 SQL 注入 / XSS（基本过滤）
location ~* (union|select|insert|drop|alter|exec|eval|script) {
    return 403;
}

# 防止文件上传攻击
location ~* \.(php|pl|cgi|asp|aspx|jsp)$ {
    deny all;
    return 404;
}

# 限制请求体大小（防止大请求攻击）
client_max_body_size 10m;

# 限制请求头大小
client_header_buffer_size 1k;
large_client_header_buffers 4 8k;

# 超时设置（防止慢速攻击）
client_body_timeout 10s;
client_header_timeout 10s;
```

### 14.5 常见问题排查

#### 14.5.1 502 Bad Gateway

**可能原因：**
- 后端服务未启动
- FastCGI/PHP-FPM 进程挂掉
- Unix Socket 权限问题
- 后端超时

**排查步骤：**
```bash
# 1. 检查后端是否运行
systemctl status php8.2-fpm
curl http://127.0.0.1:3000/health

# 2. 检查 Socket 文件
ls -la /var/run/php/php8.2-fpm.sock

# 3. 检查错误日志
tail -f /var/log/nginx/error.log

# 4. 检查后端日志
tail -f /var/log/php-fpm/error.log
```

#### 14.5.2 504 Gateway Timeout

**可能原因：**
- 后端处理时间过长
- 代理超时设置过短

**解决方案：**
```nginx
# 增加超时时间
location / {
    proxy_read_timeout 120s;
    fastcgi_read_timeout 120s;
}
```

#### 14.5.3 403 Forbidden

**可能原因：**
- 目录权限问题
- index 文件不存在
- IP 被 deny 规则阻止

**排查步骤：**
```bash
# 1. 检查文件权限
ls -la /var/www/html/
# 目录需要 rx 权限，文件需要 r 权限

# 2. 检查目录的可执行权限
chmod 755 /var/www/html

# 3. 检查 SELinux
ls -Z /var/www/html
```

#### 14.5.4 性能问题排查

```bash
# 1. 检查连接数
curl http://localhost/nginx_status

# 2. 检查日志中的慢请求
awk '{if ($NF > 2) print $0}' /var/log/nginx/access.log

# 3. 查看 worker 进程
ps aux | grep nginx

# 4. 检查系统资源
top -bn1 | head -20
netstat -an | grep :80 | wc -l
```

#### 14.5.5 SSL/HTTPS 问题

```bash
# 1. 检查证书
openssl x509 -in /etc/nginx/ssl/example.com.crt -text -noout

# 2. 测试 SSL 连接
openssl s_client -connect example.com:443 -servername example.com

# 3. 检查证书链
openssl verify -CAfile chain.pem example.com.crt
```

### 14.6 生产环境检查清单

```markdown
## 部署前检查清单

### 基本配置
- [ ] 关闭 server_tokens（隐藏版本号）
- [ ] 设置合理的 worker_processes（auto 或 CPU 核心数）
- [ ] 配置正确的 error_log 级别
- [ ] 配置 access_log 格式和轮转

### 安全
- [ ] 使用非 root 用户运行 worker 进程
- [ ] 配置防火墙规则（仅开放必要端口）
- [ ] 启用 HTTPS 并重定向 HTTP
- [ ] 配置安全响应头（HSTS、X-Frame-Options 等）
- [ ] 设置合理的客户端请求体大小限制
- [ ] 禁用不安全的 TLS 版本和加密套件
- [ ] 保护敏感路径（/.git、/.env 等）

### 性能
- [ ] 启用 Gzip 压缩
- [ ] 配置静态资源缓存策略
- [ ] 启用 sendfile 和 tcp_nopush
- [ ] 配置 open_file_cache
- [ ] 适当设置 keepalive_timeout
- [ ] 配置限流防止滥用

### 监控
- [ ] 配置 Stub Status 监控
- [ ] 配置日志轮转（logrotate）
- [ ] 设置系统监控告警
- [ ] 配置健康检查端点

### 高可用
- [ ] 配置多节点负载均衡
- [ ] 设置 backup 服务器
- [ ] 配置 proxy_next_upstream
- [ ] 测试故障转移场景
```

### 14.7 完整示例：生产环境配置

```nginx
# ============================
# 全局配置
# ============================
user nginx;
worker_processes auto;
worker_rlimit_nofile 65535;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

# ============================
# HTTP 配置
# ============================
http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # 隐藏版本号
    server_tokens off;

    # 日志格式
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'rt=$request_time uct=$upstream_connect_time '
                    'uht=$upstream_header_time urt=$upstream_response_time';

    access_log /var/log/nginx/access.log main buffer=32k flush=5s;

    # 性能优化
    sendfile on;
    sendfile_max_chunk 512k;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    keepalive_requests 100;

    # 超时
    client_body_timeout 10s;
    client_header_timeout 10s;
    send_timeout 10s;
    reset_timedout_connection on;

    # 请求大小限制
    client_max_body_size 10m;
    client_body_buffer_size 128k;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;

    # 文件缓存
    open_file_cache max=5000 inactive=20s;
    open_file_cache_valid 60s;
    open_file_cache_min_uses 3;
    open_file_cache_errors on;

    # Gzip 压缩
    gzip on;
    gzip_comp_level 5;
    gzip_min_length 256;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml image/svg+xml;
    gzip_vary on;
    gzip_disable "msie6";

    # SSL 全局配置
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    ssl_session_tickets on;
    ssl_buffer_size 1400;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_ecdh_curve X25519:prime256v1;

    # 安全头（可以由 server 块覆盖）
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options SAMEORIGIN always;
    add_header X-XSS-Protection "1; mode=block" always;

    # 限流区域
    limit_req_zone $binary_remote_addr zone=default:10m rate=30r/m;

    # include 站点配置
    include /etc/nginx/conf.d/*.conf;
}

# ============================
# Stream 配置
# ============================
stream {
    # 四层代理配置（需要时启用）
    include /etc/nginx/stream.d/*.conf;
}
```

## 总结

生产环境部署 Nginx 需要考虑配置管理、安全加固、性能优化、高可用和监控等多个方面。Docker 化部署简化了环境一致性，Keepalived 方案提供高可用，完善的日志和监控确保可观测性。部署前应通过检查清单确保所有关键配置都已正确设置。

## 参考文献

见 [references.md](./references.md)