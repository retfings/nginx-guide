# 第 9 章：访问控制与安全

**前置知识**：第 2 章（基本配置）、第 4 章（虚拟主机）

**主题**：IP 访问控制、HTTP 认证、请求限流、连接限流、CORS、防盗链、安全头

**预计时间**：45 分钟

## 学习目标

学完本章后，你将能够：
- 使用 allow/deny 实现 IP 访问控制
- 配置 HTTP Basic Authentication
- 限制请求频率和并发连接数
- 配置防盗链和 CORS
- 设置安全相关的响应头

## 内容

### 9.1 基于 IP 的访问控制

使用 `allow` 和 `deny` 指令控制 IP 访问权限：

```nginx
location /admin {
    # 顺序重要：先允许，后拒绝
    allow 192.168.1.0/24;
    allow 10.0.0.1;
    deny all;  # 拒绝所有其他 IP
}

location /api/internal {
    # 只允许内部网络访问
    allow 10.0.0.0/8;
    allow 172.16.0.0/12;
    deny all;
}

# 拒绝爬虫 IP 段
location / {
    deny 123.45.67.0/24;
    deny 98.76.0.0/16;
    # 允许所有其他访问
}
```

### 9.2 HTTP Basic Authentication

#### 9.2.1 创建用户文件

```bash
# 安装 htpasswd 工具
sudo apt install apache2-utils -y

# 创建用户文件并添加第一个用户
sudo htpasswd -c /etc/nginx/.htpasswd admin

# 添加更多用户（不使用 -c）
sudo htpasswd /etc/nginx/.htpasswd user1
sudo htpasswd /etc/nginx/.htpasswd user2

# 删除用户
sudo htpasswd -D /etc/nginx/.htpasswd user1
```

#### 9.2.2 配置认证

```nginx
location /admin/ {
    # 启用基本认证
    auth_basic "Admin Area - Please Login";

    # 用户文件路径
    auth_basic_user_file /etc/nginx/.htpasswd;

    proxy_pass http://backend:3000;
}

# 对某些路径跳过认证
location /admin/public/ {
    auth_basic off;
    proxy_pass http://backend:3000;
}
```

#### 9.2.3 结合 IP 访问控制

```nginx
location /admin/ {
    # 内部网络免认证
    satisfy any;  # 满足任一条件即可
    # satisfy all;  # 需要同时满足所有条件

    allow 192.168.1.0/24;
    deny all;

    auth_basic "Admin Area";
    auth_basic_user_file /etc/nginx/.htpasswd;

    proxy_pass http://backend:3000;
}
```

### 9.3 请求频率限制（limit_req）

`limit_req` 用于限制同一 IP 的请求速率，防止 DDoS 和暴力破解：

```nginx
http {
    # 定义请求限制区域
    # $binary_remote_addr 使用客户端 IP 作为键
    # zone=login:10m 内存区域名称和大小（10MB 约存储 160,000 个 IP）
    # rate=1r/s 每秒 1 个请求
    limit_req_zone $binary_remote_addr zone=login:10m rate=1r/s;

    # 按 URI 限流
    limit_req_zone $binary_remote_addr zone=api:10m rate=30r/m;

    # 按请求头限流
    limit_req_zone $http_x_forwarded_for zone=ddos:10m rate=100r/s;

    server {
        listen 80;
        server_name example.com;

        location / {
            # 基本限流
            limit_req zone=api;

            # 带突发和延迟
            limit_req zone=login burst=5 nodelay;

            # 可选：返回的响应码（默认 503）
            limit_req_status 429;

            proxy_pass http://backend;
        }

        location /api/login/ {
            # 登录接口严格的限流
            limit_req zone=login burst=3 nodelay;
            limit_req_status 429;

            # 记录被限流的请求
            limit_req_log_level warn;

            proxy_pass http://backend;
        }

        # 白名单（不限流）
        location /health {
            limit_req off;
            proxy_pass http://backend;
        }
    }
}
```

**参数说明：**

| 参数 | 说明 |
|------|------|
| `zone=name:size` | 共享内存区域名称和大小 |
| `rate=1r/s` | 每秒 1 个请求（也支持 r/m 每分钟） |
| `burst=5` | 突发请求队列大小 |
| `nodelay` | 突发请求不延迟（立即处理队列中的请求） |

**rate 格式：**
- `1r/s` = 每秒 1 个请求
- `30r/m` = 每分钟 30 个请求
- `100r/s` = 每秒 100 个请求

### 9.4 连接数限制（limit_conn）

`limit_conn` 限制同一 IP 的并发连接数：

```nginx
http {
    # 定义连接限制区域
    limit_conn_zone $binary_remote_addr zone=addr:10m;

    # 按 server name 限制
    limit_conn_zone $server_name zone=server:10m;

    server {
        listen 80;
        server_name example.com;

        # 每个 IP 最多 10 个并发连接
        limit_conn addr 10;

        # 日志级别
        limit_conn_log_level warn;

        # 超限时的响应码
        limit_conn_status 503;

        location / {
            # 每个 IP 最多 5 个并发连接
            limit_conn addr 5;

            proxy_pass http://backend;
        }

        location /downloads/ {
            # 下载限制更严格
            limit_conn addr 2;
            limit_rate 500k;  # 限制下载速度 500KB/s
            proxy_pass http://backend;
        }
    }
}
```

### 9.5 防盗链

防止其他网站直接引用你的资源：

```nginx
location ~* \.(jpg|jpeg|png|gif|webp|svg)$ {
    # valid_referers 定义合法的来源
    valid_referers none blocked
                    server_names
                    ~\.google\.com
                    ~\.baidu\.com;

    if ($invalid_referer) {
        return 403;  # 非法来源返回 403
        # 或者替换为防盗链图片
        # rewrite ^(.*)$ /images/hotlink-protected.jpg break;
    }

    root /var/www/images;
    expires 30d;
}

location /images/hotlink-protected.jpg {
    # 防盗链提示图片
    root /var/www/images;
}
```

**参数说明：**
- `none`：没有 Referer 头的请求（直接访问）
- `blocked`：有 Referer 但被代理/防火墙移除
- `server_names`：当前服务器域名
- `~\.google\.com`：正则匹配的域名

### 9.6 CORS 跨域配置

```nginx
location /api/ {
    # 处理预检请求
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin "*";
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "DNT, X-CustomHeader, Keep-Alive, User-Agent, X-Requested-With, If-Modified-Since, Cache-Control, Content-Type, Authorization";
        add_header Access-Control-Max-Age 86400;
        return 204;
    }

    # 常规请求
    add_header Access-Control-Allow-Origin "*" always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
    add_header Access-Control-Allow-Headers "DNT, X-CustomHeader, Keep-Alive, User-Agent, X-Requested-With, If-Modified-Since, Cache-Control, Content-Type, Authorization";
    add_header Access-Control-Expose-Headers "Content-Length, X-Kuma-Revision";

    proxy_pass http://backend;
}
```

### 9.7 安全头

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    # HSTS - 强制 HTTPS
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

    # 阻止 MIME 类型嗅探
    add_header X-Content-Type-Options nosniff always;

    # 防止点击劫持
    add_header X-Frame-Options SAMEORIGIN always;
    # 可选: DENY（完全禁止）/ SAMEORIGIN（同源允许）

    # XSS 保护
    add_header X-XSS-Protection "1; mode=block" always;

    # 内容安全策略
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' https://fonts.gstatic.com" always;

    # 限制引用信息
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # 权限策略
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    location / {
        proxy_pass http://backend;
    }
}
```

### 9.8 完整示例：安全配置

```nginx
http {
    # 限流区域定义
    limit_req_zone $binary_remote_addr zone=general:10m rate=30r/m;
    limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;
    limit_conn_zone $binary_remote_addr zone=addr:10m;

    server {
        listen 443 ssl http2;
        server_name example.com;

        # SSL 配置
        ssl_certificate /etc/nginx/ssl/example.com.crt;
        ssl_certificate_key /etc/nginx/ssl/example.com.key;

        # 安全头
        add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
        add_header X-Content-Type-Options nosniff always;
        add_header X-Frame-Options SAMEORIGIN always;
        add_header X-XSS-Protection "1; mode=block" always;

        # 全局限流
        limit_conn addr 20;

        # 公开可访问
        location / {
            limit_req zone=general burst=10 nodelay;
            root /var/www/example;
        }

        # 管理后台 - 多重防护
        location /admin/ {
            # IP 限制 + 认证 + 限流
            allow 192.168.1.0/24;
            deny all;

            auth_basic "Admin Login";
            auth_basic_user_file /etc/nginx/.htpasswd;

            limit_req zone=login burst=3 nodelay;
            limit_req_status 429;

            proxy_pass http://admin-backend;
        }

        # API - CORS + 限流
        location /api/ {
            limit_req zone=general burst=20 nodelay;

            if ($request_method = OPTIONS) {
                add_header Access-Control-Allow-Origin "*";
                add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
                add_header Access-Control-Allow-Headers "Authorization, Content-Type";
                add_header Access-Control-Max-Age 86400;
                return 204;
            }

            add_header Access-Control-Allow-Origin "*" always;
            proxy_pass http://api-backend;
        }

        # 静态文件 - 防盗链
        location ~* \.(jpg|png|gif|webp)$ {
            valid_referers none blocked server_names;
            if ($invalid_referer) {
                return 403;
            }
            root /var/www/static;
            expires 30d;
        }

        # 健康检查 - 不限流
        location /health {
            limit_req off;
            access_log off;
            return 200 "OK";
        }
    }
}
```

## 总结

Nginx 提供了多层安全机制：IP 访问控制、HTTP 基础认证、请求/连接限流、防盗链、CORS 和 HTTP 安全头。生产环境应组合使用这些机制。推荐始终设置安全相关的响应头（HSTS、X-Content-Type-Options、X-Frame-Options），并对敏感端点实施多重防护。

## 参考文献

见 [references.md](./references.md)