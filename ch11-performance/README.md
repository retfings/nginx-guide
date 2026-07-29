# 第 11 章：性能优化

**前置知识**：第 2 章（基本配置）、第 3 章（静态内容）

**主题**：Gzip 压缩、缓存策略、连接优化、Worker 调优、内核参数

**预计时间**：40 分钟

## 学习目标

学完本章后，你将能够：
- 配置 Gzip 压缩以减少传输数据量
- 优化客户端缓存策略
- 调优 worker 进程和连接数
- 配置连接池和 keepalive
- 应用 Linux 内核参数优化

## 内容

### 11.1 Gzip 压缩

Gzip 压缩可以减少传输数据大小，但会增加 CPU 负载：

```nginx
http {
    # 启用 Gzip 压缩
    gzip on;

    # 压缩级别（1-9，1 最快压缩率最低，9 最慢压缩率最高）
    gzip_comp_level 5;

    # 最小压缩阈值（小于此大小的文件不压缩）
    gzip_min_length 256;

    # 压缩缓冲区数量和大小的乘积决定了每个请求的压缩缓冲区大小
    gzip_buffers 16 8k;

    # 压缩的 HTTP 版本
    gzip_http_version 1.1;

    # 需要压缩的 MIME 类型
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml text/javascript image/svg+xml
               application/x-font-ttf font/opentype;

    # 禁用对某些 User-Agent 的压缩
    gzip_disable "msie6";

    # 添加 Vary 头，让缓存服务器区分压缩和非压缩版本
    gzip_vary on;

    # 即使后端没有发送压缩响应，Nginx 也会在代理时压缩
    gzip_proxied any;
}
```

**Gzip 压缩级别建议：**

| 级别 | 说明 | 适用场景 |
|------|------|---------|
| 1-2 | 快速压缩，压缩率低 | CPU 资源紧张的服务器 |
| 3-4 | 平衡 | 通用场景 |
| 5-6 | 较好压缩率 | 推荐默认值 |
| 7-9 | 最高压缩率，速度慢 | 静态资源预处理 |

### 11.2 Brotli 压缩（可选）

Brotli 是比 Gzip 更高效的压缩算法：

```nginx
# 需要安装 ngx_brotli 模块
http {
    brotli on;
    brotli_comp_level 6;
    brotli_types text/plain text/css application/json application/javascript
                 image/svg+xml application/x-font-ttf;
    brotli_static on;   # 检查并发送预压缩的 .br 文件
    brotli_min_length 256;
}
```

### 11.3 客户端缓存

合理的缓存策略可以减少重复请求：

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|svg|webp)$ {
    expires 30d;
    add_header Cache-Control "public, immutable";
    add_header Vary Accept-Encoding;
    access_log off;
}

location ~* \.(css|js)$ {
    expires 7d;
    add_header Cache-Control "public";
    add_header Vary Accept-Encoding;
    access_log off;
}

location ~* \.(woff|woff2|ttf|otf|eot)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
}

location ~* \.html$ {
    expires -1;
    add_header Cache-Control "no-cache, no-store, must-revalidate";
}
```

### 11.4 Worker 进程调优

```nginx
# 全局上下文
# worker 进程数：设置为 CPU 核心数或 auto
worker_processes auto;

# 绑定 worker 到特定 CPU 核心（避免上下文切换）
worker_cpu_affinity auto;

# worker 进程优先级（-20 到 19，越低优先级越高）
worker_priority -5;

# 单个 worker 可以打开的最大文件数
worker_rlimit_nofile 65535;

events {
    # 单个 worker 的最大连接数
    worker_connections 4096;

    # 使用 epoll 事件模型（Linux 2.6+）
    use epoll;

    # 一次接受尽可能多的连接
    multi_accept on;

    # 禁用惊群效应
    accept_mutex off;
}
```

**连接数计算：**

```
最大并发连接数 = worker_processes * worker_connections

例如：4 workers * 4096 连接 = 16384 并发连接
```

### 11.5 连接优化

```nginx
http {
    # 启用 sendfile (零拷贝)
    sendfile on;
    sendfile_max_chunk 512k;

    # TCP 优化
    tcp_nopush on;    # 优化数据包发送，与 sendfile 配合使用
    tcp_nodelay on;   # 禁用 Nagle 算法

    # keepalive 连接
    keepalive_timeout 65;
    keepalive_requests 100;  # 单个 keepalive 连接最大请求数

    # 客户端相关超时
    client_body_timeout 10;     # 读取请求体的超时
    client_header_timeout 10;   # 读取请求头的超时
    send_timeout 10;            # 发送响应的超时

    # 重置超时连接（节省资源）
    reset_timedout_connection on;

    # 客户端请求体大小限制
    client_max_body_size 10m;
    client_body_buffer_size 128k;
}
```

### 11.6 缓冲区调优

```nginx
http {
    # HTTP 头部缓冲区
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;  # 4 个 8k 缓冲区用于大请求头

    # 代理缓冲区
    proxy_buffers 8 8k;
    proxy_buffer_size 4k;
    proxy_busy_buffers_size 16k;
    proxy_temp_file_write_size 16k;

    # FastCGI 缓冲区
    fastcgi_buffers 8 8k;
    fastcgi_buffer_size 4k;
    fastcgi_busy_buffers_size 16k;
}
```

### 11.7 静态文件缓存

```nginx
http {
    # 打开文件缓存
    open_file_cache max=5000 inactive=20s;
    open_file_cache_valid 60s;
    open_file_cache_min_uses 3;
    open_file_cache_errors on;
}
```

### 11.8 Upstream Keepalive

对上游服务器启用连接复用：

```nginx
http {
    upstream backend {
        server backend1:3000;
        server backend2:3000;

        # 维护 32 个空闲连接
        keepalive 32;

        # 每个 keepalive 连接的最大请求数
        keepalive_requests 100;

        # 空闲连接超时
        keepalive_timeout 60s;
    }

    server {
        listen 80;
        server_name example.com;

        location / {
            proxy_pass http://backend;

            # 必须设置 HTTP/1.1 以支持 keepalive
            proxy_http_version 1.1;
            proxy_set_header Connection "";

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

### 11.9 Linux 内核参数优化

编辑 `/etc/sysctl.conf`：

```bash
# 网络连接优化
net.core.somaxconn = 65535              # 最大监听队列
net.core.netdev_max_backlog = 65535     # 网络设备队列
net.ipv4.tcp_max_syn_backlog = 65535    # SYN 队列

# TCP 优化
net.ipv4.tcp_fin_timeout = 15           # FIN-WAIT-2 超时
net.ipv4.tcp_tw_reuse = 1               # 复用 TIME_WAIT 连接
net.ipv4.tcp_tw_recycle = 0             # 不建议启用（有 NAT 问题）
net.ipv4.tcp_syncookies = 1             # SYN Cookie 保护
net.ipv4.tcp_keepalive_time = 300       # TCP keepalive 初始超时
net.ipv4.tcp_keepalive_intvl = 60       # TCP keepalive 间隔
net.ipv4.tcp_keepalive_probes = 5       # TCP keepalive 探测次数

# 内存优化
net.ipv4.tcp_mem = 786432 2097152 3145728    # TCP 内存使用范围
net.ipv4.tcp_rmem = 4096 87380 6291456       # TCP 接收缓冲区
net.ipv4.tcp_wmem = 4096 65536 6291456       # TCP 发送缓冲区
net.core.rmem_max = 6291456                  # 最大接收缓冲区
net.core.wmem_max = 6291456                  # 最大发送缓冲区

# 文件描述符限制
fs.file-max = 2097152

# 应用设置
sudo sysctl -p  # 立即生效
```

### 11.10 SSL 性能优化

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_session_cache shared:SSL:50m;     # 共享 SSL 会话缓存
    ssl_session_timeout 1d;              # 会话缓存过期时间

    # SSL 会话票据
    ssl_session_tickets on;
    ssl_session_ticket_key /etc/nginx/ssl/session_ticket.key;

    # 使用更快的加密套件
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers on;

    # 使用 ECDH 密钥交换（比 DHE 更快）
    ssl_ecdh_curve X25519:prime256v1;
}
```

### 11.11 性能测试工具

```bash
# 1. ab - Apache Bench
ab -n 10000 -c 100 http://localhost:8080/

# 2. wrk（更现代的压力测试工具）
# 安装：sudo apt install wrk
wrk -t12 -c400 -d30s http://localhost:8080/

# 3. 检查 Nginx 状态
curl http://localhost/nginx_status

# 4. 监控实时连接
watch -n 1 "curl -s http://localhost/nginx_status"

# 5. 分析慢请求（在日志中记录请求时间）
tail -f /var/log/nginx/access.log | awk '{if ($NF > 1) print $0}'
```

### 11.12 完整示例：性能优化配置

```nginx
user nginx;
worker_processes auto;
worker_cpu_affinity auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    # MIME
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # 日志（关闭静态资源日志以减少 I/O）
    access_log /var/log/nginx/access.log main buffer=32k flush=5s;

    # 基础优化
    sendfile on;
    sendfile_max_chunk 512k;
    tcp_nopush on;
    tcp_nodelay on;

    # Keepalive
    keepalive_timeout 65;
    keepalive_requests 100;

    # 超时
    client_body_timeout 10;
    client_header_timeout 10;
    send_timeout 10;
    reset_timedout_connection on;

    # 打开文件缓存
    open_file_cache max=5000 inactive=20s;
    open_file_cache_valid 60s;
    open_file_cache_min_uses 3;
    open_file_cache_errors on;

    # Gzip
    gzip on;
    gzip_comp_level 5;
    gzip_min_length 256;
    gzip_types text/plain text/css application/json application/javascript
               text/xml application/xml image/svg+xml;
    gzip_vary on;

    # 客户端设置
    client_max_body_size 10m;
    client_body_buffer_size 128k;

    # SSL 全局优化
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    ssl_session_tickets on;

    server {
        listen 80;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl http2;
        server_name example.com;

        # SSL 证书配置
        ssl_certificate /etc/nginx/ssl/example.com.crt;
        ssl_certificate_key /etc/nginx/ssl/example.com.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
        ssl_prefer_server_ciphers on;
        ssl_ecdh_curve X25519:prime256v1;

        root /var/www/example;

        # 缓存和过期策略
        location / {
            try_files $uri $uri/ =404;
        }

        location ~* \.(jpg|jpeg|png|gif|ico|webp|svg)$ {
            expires 30d;
            add_header Cache-Control "public, immutable";
            access_log off;
        }

        location ~* \.(css|js)$ {
            expires 7d;
            add_header Cache-Control "public";
            access_log off;
        }

        location ~* \.(woff|woff2|ttf|otf)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
            access_log off;
        }
    }
}
```

## 总结

性能优化是一个持续的过程。Gzip 压缩、合理缓存、worker 调优和连接池配置是最有效的优化手段。生产环境建议使用压力测试工具验证优化效果。SSL 性能优化通过会话缓存和选择合适的加密套件实现。最后，不要忽视 Linux 内核参数的调整对 Nginx 性能的影响。

## 参考文献

见 [references.md](./references.md)