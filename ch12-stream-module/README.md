# 第 12 章：TCP/UDP 代理（Stream 模块）

**前置知识**：第 2 章（基本配置）、第 5 章（反向代理）

**主题**：Stream 上下文、TCP/UDP 代理、四层负载均衡、SSL 透传、SNI

**预计时间**：35 分钟

## 学习目标

学完本章后，你将能够：
- 理解 Stream 上下文与 HTTP 上下文的区别
- 配置 TCP 和 UDP 代理
- 实现四层负载均衡
- 配置 SSL/TLS 透传和终止
- 为 TCP 服务配置 SNI 路由

## 内容

### 12.1 Stream 模块概述

Nginx 的 Stream 模块用于处理 TCP 和 UDP 流量（四层代理），与 HTTP 模块（七层代理）不同，Stream 工作在更低的网络层次。

**七层代理（HTTP）vs 四层代理（Stream）：**

| 特性 | HTTP（七层） | Stream（四层） |
|------|-------------|---------------|
| 协议 | HTTP/HTTPS | TCP、UDP |
| 能解析的内容 | HTTP 请求/响应 | 不能解析内容 |
| 路由依据 | URL、Host 头等 | 目标 IP、端口 |
| 负载均衡算法 | 相同 | 相同 |
| 适用场景 | Web 应用 | 数据库、Redis、MQ |

### 12.2 基本 TCP 代理

```nginx
# Stream 上下文是顶层上下文，与 http 平级
stream {
    upstream mysql_backend {
        server 10.0.0.1:3306;
        server 10.0.0.2:3306;
    }

    server {
        listen 3306;
        proxy_pass mysql_backend;
        proxy_connect_timeout 5s;
        proxy_timeout 30s;
    }
}
```

### 12.3 UDP 代理

```nginx
stream {
    upstream dns_servers {
        server 8.8.8.8:53;
        server 8.8.4.4:53;
    }

    server {
        listen 53 udp;  # UDP 协议
        proxy_pass dns_servers;
        proxy_timeout 5s;

        # UDP 需要指定 proxy_responses
        # 告诉 Nginx 期望多少个响应数据包
        proxy_responses 1;
    }
}
```

### 12.4 SSL/TLS 透传（Passthrough）

SSL 透传让后端直接处理 TLS 加密，Nginx 只做 TCP 层转发（不解密）：

```nginx
stream {
    # SSL 透传 MySQL
    server {
        listen 3306 ssl;
        proxy_pass 10.0.0.1:3306;
        # 注意：这里不配置证书，因为不终止 TLS
    }

    # SSL 透传 PostgreSQL
    server {
        listen 5432 ssl;
        proxy_pass 10.0.0.1:5432;
    }
}
```

### 12.5 SSL/TLS 终止（Termination）

Nginx 在四层也可以终止 TLS，然后以明文转发到后端：

```nginx
stream {
    server {
        listen 443 ssl;
        proxy_pass 10.0.0.1:8080;

        ssl_certificate /etc/nginx/ssl/example.com.crt;
        ssl_certificate_key /etc/nginx/ssl/example.com.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
        ssl_prefer_server_ciphers on;

        ssl_session_cache shared:SSL:10m;
        ssl_session_timeout 10m;
    }
}
```

### 12.6 SNI 路由（Stream 级别）

在四层根据 TLS SNI 转发到不同后端：

```nginx
stream {
    # 首先，需要从 TLS 握手提取 SNI
    map $ssl_preread_server_name $backend {
        default backend1;
        db.example.com db_backend;
        app.example.com app_backend;
    }

    # 上游定义
    upstream backend1 {
        server 10.0.0.1:443;
    }
    upstream db_backend {
        server 10.0.0.2:5432;
    }
    upstream app_backend {
        server 10.0.0.3:8080;
    }

    server {
        listen 443;
        proxy_pass $backend;
        ssl_preread on;  # 启用 SNI 预读取
    }
}
```

### 12.7 Stream 上下文中的访问控制

```nginx
stream {
    # 允许的内部网络
    allow 10.0.0.0/8;
    allow 172.16.0.0/12;
    deny all;

    server {
        listen 3306;
        proxy_pass db_backend;
    }

    # 更严格的限制
    server {
        listen 6379;  # Redis
        allow 10.0.1.0/24;
        deny all;
        proxy_pass redis_backend;
    }
}
```

### 12.8 Stream 负载均衡

```nginx
stream {
    upstream redis_cluster {
        least_conn;
        server redis1:6379 max_fails=3 fail_timeout=30s;
        server redis2:6379 max_fails=3 fail_timeout=30s;
        server redis3:6379 max_fails=3 fail_timeout=30s;
    }

    upstream rabbitmq_cluster {
        hash $remote_addr consistent;
        server rabbit1:5672;
        server rabbit2:5672;
        server rabbit3:5672;
    }

    server {
        listen 6379;
        proxy_pass redis_cluster;
        proxy_connect_timeout 5s;
        proxy_timeout 30s;
    }

    server {
        listen 5672;
        proxy_pass rabbitmq_cluster;
        proxy_connect_timeout 10s;
        proxy_timeout 60s;
    }
}
```

### 12.9 Stream 日志

```nginx
stream {
    log_format stream_log '$remote_addr [$time_local] '
                         '$protocol $status $bytes_sent '
                         '$bytes_received $session_time '
                         '"$upstream_addr"';

    access_log /var/log/nginx/stream_access.log stream_log;
    error_log /var/log/nginx/stream_error.log info;

    server {
        listen 3306;
        proxy_pass db_backend;
        access_log /var/log/nginx/mysql_access.log stream_log;
    }
}
```

**Stream 日志变量：**

| 变量 | 说明 |
|------|------|
| `$remote_addr` | 客户端地址 |
| `$protocol` | 协议（TCP/UDP） |
| `$status` | 会话状态码 |
| `$bytes_sent` | 发送的字节数 |
| `$bytes_received` | 接收的字节数 |
| `$session_time` | 会话持续时间 |
| `$upstream_addr` | 上游服务器地址 |

### 12.10 完整示例：四层代理网关

```nginx
stream {
    # 日志
    log_format tcp_log '$remote_addr [$time_local] $protocol '
                       '$status $bytes_sent -> $upstream_addr '
                       'rt=$session_time';

    access_log /var/log/nginx/tcp_access.log tcp_log;

    # 后端定义
    upstream mysql_servers {
        least_conn;
        server 10.0.1.10:3306 max_fails=3 fail_timeout=30s;
        server 10.0.1.11:3306 max_fails=3 fail_timeout=30s backup;
    }

    upstream redis_servers {
        hash $remote_addr consistent;
        server 10.0.2.10:6379;
        server 10.0.2.11:6379;
        server 10.0.2.12:6379;
    }

    upstream rabbitmq_servers {
        server 10.0.3.10:5672;
        server 10.0.3.11:5672;
    }

    upstream mongo_servers {
        server 10.0.4.10:27017;
        server 10.0.4.11:27017;
    }

    upstream dns_servers {
        server 8.8.8.8:53;
        server 8.8.4.4:53;
    }

    # MySQL 代理（仅内网访问）
    server {
        listen 3306;
        allow 10.0.0.0/8;
        deny all;
        proxy_pass mysql_servers;
        proxy_connect_timeout 5s;
        proxy_timeout 600s;
    }

    # Redis 代理
    server {
        listen 6379;
        allow 10.0.0.0/8;
        deny all;
        proxy_pass redis_servers;
        proxy_connect_timeout 5s;
        proxy_timeout 300s;
    }

    # RabbitMQ 代理
    server {
        listen 5672;
        proxy_pass rabbitmq_servers;
        proxy_connect_timeout 10s;
        proxy_timeout 3600s;
    }

    # MongoDB 代理
    server {
        listen 27017;
        proxy_pass mongo_servers;
        proxy_connect_timeout 5s;
        proxy_timeout 600s;
    }

    # DNS 代理（UDP）
    server {
        listen 53 udp;
        proxy_pass dns_servers;
        proxy_responses 1;
        proxy_timeout 5s;
    }
}

# 同时可以保留 HTTP 功能
http {
    server {
        listen 80;
        # ...
    }
}
```

## 总结

Stream 模块让 Nginx 能够处理四层（TCP/UDP）流量，适用于数据库、缓存、消息队列等非 HTTP 协议的负载均衡和代理。SSL 透传可以保留端到端的加密。SNI 路由允许在四层上根据域名进行转发。Stream 和 HTTP 模块可以并存于同一 Nginx 实例中。

## 参考文献

见 [references.md](./references.md)