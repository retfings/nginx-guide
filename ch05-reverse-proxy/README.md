# 第 5 章：反向代理

**前置知识**：第 2 章（基本配置与核心概念）、第 4 章（虚拟主机）

**主题**：proxy_pass、请求头转发、缓冲区调优、超时设置、反向代理缓存

**预计时间**：50 分钟

## 学习目标

学完本章后，你将能够：
- 使用 proxy_pass 配置反向代理
- 正确转发客户端请求头
- 调优代理缓冲区以获得更好的性能
- 配置代理超时
- 实现反向代理缓存

## 内容

### 5.1 什么是反向代理

反向代理（Reverse Proxy）是位于客户端和后端服务器之间的中间服务器。客户端将请求发送到反向代理，由反向代理将请求转发到内部的后端服务器。

```
客户端                     反向代理                    后端服务器
  |                          |                          |
  |---- GET /api/users ----> |                          |
  |                          |---- GET /api/users ----> |
  |                          |<--- JSON Response ------ |
  |<--- JSON Response ------ |                          |
```

**反向代理 vs 正向代理：**
- **正向代理**：代理客户端，隐藏客户端身份（如翻墙代理）
- **反向代理**：代理服务器，隐藏服务器身份（如负载均衡器）

### 5.2 基本 proxy_pass 配置

最简单的反向代理配置：

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

**proxy_pass 的 URI 处理规则：**

```nginx
# 规则 1：proxy_pass 不带 URI（路径），将完整请求 URI 传递给后端
location /api/ {
    proxy_pass http://backend:8080;
}
# 请求 /api/users -> http://backend:8080/api/users

# 规则 2：proxy_pass 带 URI，匹配的 location 部分会被替换
location /api/ {
    proxy_pass http://backend:8080/;
}
# 请求 /api/users -> http://backend:8080/users

location /api/ {
    proxy_pass http://backend:8080/newapi/;
}
# 请求 /api/users -> http://backend:8080/newapi/users

# 规则 3：proxy_pass 带 URI 但末尾没有斜杠
location /api/ {
    proxy_pass http://backend:8080;
}
# 请求 /api/users -> http://backend:8080/api/users
```

### 5.3 请求头转发

默认情况下，Nginx 会重写某些请求头。使用 `proxy_set_header` 控制转发：

```nginx
location / {
    proxy_pass http://backend;

    # 必须：转发原始 Host
    proxy_set_header Host $host;

    # 必须：传递客户端真实 IP
    proxy_set_header X-Real-IP $remote_addr;

    # 推荐：传递完整的代理链 IP 列表
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    # 推荐：传递原始协议
    proxy_set_header X-Forwarded-Proto $scheme;

    # 可选：传递 HTTPS 标志
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Port $server_port;
}
```

**为什么需要转发这些头？**

| 请求头 | 用途 | 不转发的后果 |
|--------|------|-------------|
| `Host` | 后端知道客户端要访问的域名 | 后端路由/虚拟主机失效 |
| `X-Real-IP` | 后端获取客户端真实 IP | 日志中都是代理 IP |
| `X-Forwarded-For` | 记录完整代理链路 | 无法审计真实来源 |
| `X-Forwarded-Proto` | 指示原始协议是 HTTP 还是 HTTPS | 后端生成错误的重定向 URL |

### 5.4 缓冲区调优

Nginx 的代理缓冲机制可以优化后端响应的传输效率：

```nginx
location / {
    proxy_pass http://backend;
    proxy_buffering on;           # 启用缓冲（默认 on）

    # 缓冲区大小设置
    proxy_buffers 8 8k;           # 8 个 8KB 的缓冲区
    proxy_buffer_size 4k;         # 响应头缓冲区大小（通常为 4k）
    proxy_busy_buffers_size 16k;  # 忙缓冲区大小

    # 响应体大小限制
    proxy_max_temp_file_size 1024m;  # 最大临时文件大小
    proxy_temp_file_write_size 8k;   # 写入临时文件的块大小
}
```

**关于缓冲的重要说明：**

```
proxy_buffering on（启用缓冲）：
  - Nginx 先将完整响应收到缓冲区
  - 然后一次性发送给客户端
  - 适合大多数场景，性能更好

proxy_buffering off（禁用缓冲）：
  - Nginx 边收边发
  - 适合长连接（SSE、WebSocket）
  - 适合实时性要求高的场景
```

**何时关闭缓冲：**
```nginx
# 对于流式响应（SSE），需要关闭缓冲
location /events {
    proxy_pass http://backend;
    proxy_buffering off;
    proxy_cache off;
}

# 对于大文件下载，可以禁用缓冲以节省内存
location /downloads/ {
    proxy_pass http://storage;
    proxy_buffering off;
}
```

### 5.5 超时设置

Nginx 代理涉及的三种超时：

```nginx
location / {
    proxy_pass http://backend;

    # 1. 连接超时 - 与后端建立连接的最大等待时间
    proxy_connect_timeout 30s;

    # 2. 读取超时 - 从后端接收响应的最大等待时间
    proxy_read_timeout 30s;

    # 3. 发送超时 - 向后端发送请求的最大等待时间
    proxy_send_timeout 30s;
}
```

**超时调优建议：**

| 场景 | proxy_connect_timeout | proxy_read_timeout | proxy_send_timeout |
|------|----------------------|-------------------|-------------------|
| 通用 Web API | 30s | 30s | 30s |
| 慢速后端 | 60s | 120s | 60s |
| 实时聊天/SSE | 5s | 24h (86400s) | 30s |
| 内部微服务 | 5s | 10s | 10s |

### 5.6 反向代理缓存

Nginx 可以缓存后端响应，大幅提升性能。

#### 5.6.1 配置缓存

```nginx
http {
    # 定义缓存路径和参数
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m
                     max_size=1g inactive=60m use_temp_path=off;

    server {
        listen 80;
        server_name api.example.com;

        location / {
            proxy_pass http://backend;
            proxy_cache my_cache;  # 使用上面定义的缓存

            # 缓存有效性
            proxy_cache_valid 200 1h;    # 200 响应缓存 1 小时
            proxy_cache_valid 404 1m;    # 404 响应缓存 1 分钟
            proxy_cache_valid any 5m;    # 其他响应缓存 5 分钟

            # 缓存键（默认：$scheme$proxy_host$request_uri）
            proxy_cache_key "$scheme$request_method$host$request_uri";

            # 跳过缓存的请求
            proxy_cache_bypass $http_cache_control;
            proxy_no_cache $http_pragma $http_authorization;

            # 添加缓存状态头（用于调试）
            add_header X-Cache-Status $upstream_cache_status;

            # 缓存锁 - 防止缓存雪崩
            proxy_cache_lock on;
            proxy_cache_lock_timeout 5s;

            # 使用过期缓存（当后端不可用时）
            proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        }
    }
}
```

#### 5.6.2 缓存参数详解

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m
                 max_size=1g inactive=60m use_temp_path=off;
```

| 参数 | 说明 | 示例值 |
|------|------|--------|
| `levels=1:2` | 目录层级：二级目录，第一级 1 字符，第二级 2 字符 | `c/29/xxxx...` |
| `keys_zone=my_cache:10m` | 共享内存区域名称和大小 | 10MB 可存储约 80,000 个键 |
| `max_size=1g` | 缓存最大磁盘空间 | 1GB |
| `inactive=60m` | 缓存项未访问则过期 | 60 分钟 |
| `use_temp_path=off` | 临时文件与缓存同目录 | 建议设为 off |

#### 5.6.3 缓存状态解释

通过 `$upstream_cache_status` 变量获取缓存状态：

| 状态 | 说明 |
|------|------|
| MISS | 未命中，从后端获取 |
| HIT | 命中缓存 |
| EXPIRED | 缓存过期，从后端刷新 |
| STALE | 使用过期缓存（后端不可用时） |
| UPDATING | 正在更新缓存 |
| BYPASS | 请求绕过了缓存 |

### 5.7 完整示例：API 反向代理

```nginx
http {
    # 缓存配置
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m
                     max_size=1g inactive=60m use_temp_path=off;

    # 上游服务器
    upstream backend {
        server 127.0.0.1:3000;
        server 127.0.0.1:3001;
    }

    server {
        listen 80;
        server_name api.example.com;

        # 通用头设置
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 超时设置
        proxy_connect_timeout 10s;
        proxy_read_timeout 30s;
        proxy_send_timeout 10s;

        # 缓冲区设置
        proxy_buffers 8 8k;
        proxy_buffer_size 4k;

        # 默认代理
        location / {
            proxy_pass http://backend;
            proxy_cache api_cache;
            proxy_cache_valid 200 1h;
            proxy_cache_valid 404 1m;
            proxy_cache_use_stale error timeout updating http_500;
            add_header X-Cache-Status $upstream_cache_status;
        }

        # API 版本 endpoint - 不缓存
        location /api/v1/ {
            proxy_pass http://backend;
            proxy_no_cache 1;
            proxy_cache_bypass 1;
        }

        # 流式事件 - 不缓冲
        location /events {
            proxy_pass http://backend;
            proxy_buffering off;
            proxy_cache off;
            proxy_read_timeout 86400s;
        }

        # 管理端点 - 需要认证
        location /admin/ {
            proxy_pass http://backend:8080;
            auth_basic "Admin";
            auth_basic_user_file /etc/nginx/.htpasswd;
        }

        # 健康检查
        location /health {
            proxy_pass http://backend/health;
            proxy_cache off;
            access_log off;
        }
    }
}
```

## 总结

反向代理是 Nginx 最核心的用途之一。`proxy_pass` 是其配置基础，关键是理解 URI 处理规则。`proxy_set_header` 确保后端能获取到客户端的真实信息。通过合理配置缓冲区、超时和缓存，可以显著提升网站性能和可靠性。`proxy_cache_use_stale` 在降级场景中尤为重要，可以用过期缓存保持服务可用。

## 参考文献

见 [references.md](./references.md)