# 第 7 章：HTTPS 与 SSL/TLS 配置

**前置知识**：第 2 章（基本配置）、第 4 章（虚拟主机）

**主题**：SSL 证书、HTTPS 服务器、HTTP/2、TLS 优化、HTTPS 重定向

**预计时间**：50 分钟

## 学习目标

学完本章后，你将能够：
- 生成和配置 SSL 证书
- 配置 HTTPS 服务器
- 启用 HTTP/2 和 HTTP/3
- 优化 TLS 性能和安全性
- 实现 HTTP 到 HTTPS 的重定向
- 配置 TLS 终止代理

## 内容

### 7.1 SSL/TLS 基础

SSL（Secure Sockets Layer）和其继任者 TLS（Transport Layer Security）是用于在网络通信中提供加密、认证和完整性的协议。

```
客户端                          Nginx
  |                              |
  |--- TCP 握手 ----------------->|
  |<-- TCP 握手确认 -------------|
  |                              |
  |--- TLS 握手开始 ------------->|
  |     ClientHello              |
  |<-- ServerHello               |
  |     Certificate              |
  |     ServerHelloDone           |
  |--- ClientKeyExchange -------->|
  |     ChangeCipherSpec          |
  |     Finished                  |
  |<-- ChangeCipherSpec          |
  |     Finished                 |
  |                              |
  |--- 加密通信开始 ------------->|
```

### 7.2 获取 SSL 证书

#### 方法一：Let's Encrypt（免费）

```bash
# 安装 certbot
sudo apt install certbot python3-certbot-nginx -y

# 获取并自动配置证书
sudo certbot --nginx -d example.com -d www.example.com

# 仅获取证书
sudo certbot certonly --nginx -d example.com

# 证书位置
# /etc/letsencrypt/live/example.com/fullchain.pem
# /etc/letsencrypt/live/example.com/privkey.pem
```

#### 方法二：自签名证书（开发/测试用）

```bash
# 生成私钥和自签名证书
sudo mkdir -p /etc/nginx/ssl

# 生成私钥
sudo openssl genrsa -out /etc/nginx/ssl/example.com.key 2048

# 生成证书签名请求（CSR）
sudo openssl req -new -key /etc/nginx/ssl/example.com.key \
    -out /etc/nginx/ssl/example.com.csr \
    -subj "/C=CN/ST=Beijing/L=Beijing/O=Example/CN=example.com"

# 自签名证书（有效期 365 天）
sudo openssl x509 -req -days 365 \
    -in /etc/nginx/ssl/example.com.csr \
    -signkey /etc/nginx/ssl/example.com.key \
    -out /etc/nginx/ssl/example.com.crt
```

### 7.3 基本 HTTPS 服务器配置

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    root /var/www/example;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 7.4 HTTP 到 HTTPS 重定向

```nginx
# 方法一：使用 return（推荐）
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}

# 方法二：使用 rewrite（不推荐，效率更低）
server {
    listen 80;
    server_name example.com www.example.com;
    rewrite ^(.*)$ https://$host$1 permanent;
}

# 方法三：在同一 server 块中处理（适用于 HTTP 和 HTTPS 共享配置的场景）
server {
    listen 80;
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    # HTTP 时重定向到 HTTPS
    if ($scheme = http) {
        return 301 https://$host$request_uri;
    }

    root /var/www/example;
}
```

### 7.5 HTTP/2 支持

HTTP/2 允许在单个连接上多路复用并发请求，减少延迟：

```nginx
server {
    # 在 listen 指令中添加 http2 参数
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    # HTTP/2 连接调优
    http2_max_concurrent_streams 128;
    http2_idle_timeout 5m;
    http2_max_field_size 4k;
    http2_max_header_size 16k;
}
```

### 7.6 HTTP/3（QUIC）支持

HTTP/3 基于 QUIC 协议，使用 UDP 而非 TCP，进一步减少连接延迟：

```nginx
server {
    # 需要编译时启用 HTTP/3 模块
    listen 443 quic reuseport;
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    # 通知客户端支持 HTTP/3 的 Alt-Svc 头
    add_header Alt-Svc 'h3=":443"; ma=86400';

    # QUIC 调优
    quic_gso on;
    quic_retry on;
}
```

### 7.7 TLS 配置优化

#### 7.7.1 协议和加密套件

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    # 只允许 TLS 1.2 和 1.3
    ssl_protocols TLSv1.2 TLSv1.3;

    # 推荐的安全加密套件
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';

    # 使用服务器的首选加密套件顺序
    ssl_prefer_server_ciphers on;

    # ECDH 密钥交换曲线
    ssl_ecdh_curve X25519:prime256v1:secp384r1;
}
```

#### 7.7.2 会话缓存和票据

```nginx
server {
    # SSL 会话缓存
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # SSL 会话票据
    ssl_session_tickets on;
    ssl_session_ticket_key /etc/nginx/ssl/session_ticket.key;
}
```

#### 7.7.3 OCSP Stapling

OCSP Stapling 让 Nginx 代为查询证书吊销状态，减少客户端的验证延迟：

```nginx
server {
    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 1.1.1.1 valid=300s;
    resolver_timeout 5s;

    # 如果需要，可以指定信任链
    ssl_trusted_certificate /etc/nginx/ssl/chain.pem;
}
```

### 7.8 完整示例：HTTPS 服务器

```nginx
server {
    # 监听 HTTPS 和 HTTP/2
    listen 443 ssl http2;
    server_name example.com www.example.com;

    # 证书
    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    # TLS 协议和加密套件
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers on;
    ssl_ecdh_curve X25519:prime256v1:secp384r1;

    # 会话缓存
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets on;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 1.1.1.1 valid=300s;
    resolver_timeout 5s;

    # HSTS - 告诉浏览器始终通过 HTTPS 访问
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

    # 其他安全头
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options DENY;
    add_header X-XSS-Protection "1; mode=block";

    root /var/www/example;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# HTTP 重定向到 HTTPS
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}
```

### 7.9 TLS 终止代理

Nginx 作为 TLS 终止代理，解密流量后再转发给后端（后端不需要处理 HTTPS）：

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate /etc/nginx/ssl/api.example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/api.example.com.key;

    # 向后端传递客户端信息
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Https on;

    location / {
        proxy_pass http://backend:3000;
    }
}
```

### 7.10 SSL 性能测试

```bash
# 检查证书信息
openssl x509 -in /etc/nginx/ssl/example.com.crt -text -noout

# 测试 SSL 连接
openssl s_client -connect example.com:443 -tls1_2

# 使用 ssllabs 测试（在线）
# https://www.ssllabs.com/ssltest/

# 本地性能测试
openssl speed aes-128-cbc
openssl speed ecdh
```

## 总结

HTTPS 是现代 Web 的必备功能。Nginx 作为 TLS 终止代理非常高效，通过配置 SSL 证书、TLS 协议和加密套件、会话缓存、OCSP Stapling 和 HSTS，可以构建既安全又高效的 HTTPS 服务。推荐使用 Let's Encrypt 获取免费证书，并始终将 HTTP 重定向到 HTTPS。

## 参考文献

见 [references.md](./references.md)