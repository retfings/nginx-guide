# 第 13 章：FastCGI 与 WebSocket 代理

**前置知识**：第 5 章（反向代理）

**主题**：FastCGI、PHP-FPM、WebSocket、gRPC、uwsgi、SCGI、Memcached

**预计时间**：45 分钟

## 学习目标

学完本章后，你将能够：
- 配置 Nginx 与 PHP-FPM 配合处理 PHP 请求
- 配置 WebSocket 代理
- 配置 gRPC 代理
- 了解 uwsgi、SCGI 和 Memcached 代理

## 内容

### 13.1 FastCGI 基础

FastCGI 是一种协议，用于将 Web 服务器与应用程序服务器连接。最常见的用例是 Nginx 与 PHP-FPM 配合。

**工作原理：**

```
Nginx                          PHP-FPM
  |                              |
  |---- FastCGI 请求 ----------->|
  |     (SCRIPT_FILENAME,        |
  |      QUERY_STRING, ...)      |
  |<--- FastCGI 响应 ------------|
  |     (输出、状态码)            |
```

### 13.2 PHP-FPM 配置

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/example/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP 文件处理
    location ~ \.php$ {
        # 连接到 PHP-FPM（Unix Socket 方式）
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;

        # 或使用 TCP 方式
        # fastcgi_pass 127.0.0.1:9000;

        # 包含 FastCGI 参数
        include fastcgi_params;

        # 重要的 FastCGI 参数
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;

        # 超时设置
        fastcgi_connect_timeout 60s;
        fastcgi_read_timeout 60s;
        fastcgi_send_timeout 60s;

        # 缓冲区设置
        fastcgi_buffers 8 8k;
        fastcgi_buffer_size 4k;
        fastcgi_busy_buffers_size 16k;

        # 缓存设置
        fastcgi_cache_bypass $http_cache_control;
        fastcgi_no_cache $http_pragma $http_authorization;
    }

    # 拒绝访问隐藏文件
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }
}
```

### 13.3 FastCGI 参数详解

```nginx
location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php-fpm.sock;

    # 包含标准 FastCGI 参数
    include fastcgi_params;

    # SCRIPT_FILENAME - PHP 要执行的脚本路径
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

    # HTTPS 指示
    fastcgi_param HTTPS on;

    # 客户端信息传递
    fastcgi_param REMOTE_ADDR $remote_addr;
    fastcgi_param REMOTE_PORT $remote_port;
    fastcgi_param SERVER_ADDR $server_addr;
    fastcgi_param SERVER_PORT $server_port;
    fastcgi_param SERVER_NAME $server_name;
}
```

`fastcgi_params` 文件通常包含以下内容：

```nginx
fastcgi_param  QUERY_STRING       $query_string;
fastcgi_param  REQUEST_METHOD     $request_method;
fastcgi_param  CONTENT_TYPE       $content_type;
fastcgi_param  CONTENT_LENGTH     $content_length;
fastcgi_param  SCRIPT_NAME        $fastcgi_script_name;
fastcgi_param  REQUEST_URI        $request_uri;
fastcgi_param  DOCUMENT_URI       $document_uri;
fastcgi_param  DOCUMENT_ROOT      $document_root;
fastcgi_param  SERVER_PROTOCOL    $server_protocol;
fastcgi_param  REQUEST_SCHEME     $scheme;
fastcgi_param  HTTPS              $https if_not_empty;
fastcgi_param  GATEWAY_INTERFACE  CGI/1.1;
fastcgi_param  SERVER_SOFTWARE    nginx/$nginx_version;
fastcgi_param  REMOTE_ADDR        $remote_addr;
fastcgi_param  REMOTE_PORT        $remote_port;
fastcgi_param  SERVER_ADDR        $server_addr;
fastcgi_param  SERVER_PORT        $server_port;
fastcgi_param  SERVER_NAME        $server_name;
```

### 13.4 FastCGI 缓存

```nginx
http {
    # 定义 FastCGI 缓存
    fastcgi_cache_path /var/cache/nginx/fastcgi levels=1:2 keys_zone=phpcache:10m
                       max_size=1g inactive=60m use_temp_path=off;

    server {
        listen 80;
        server_name example.com;
        root /var/www/example;

        location ~ \.php$ {
            fastcgi_pass unix:/var/run/php/php-fpm.sock;
            include fastcgi_params;

            # 启用 FastCGI 缓存
            fastcgi_cache phpcache;
            fastcgi_cache_valid 200 1h;
            fastcgi_cache_valid 404 1m;
            fastcgi_cache_key "$scheme$request_method$host$request_uri";

            # 跳过缓存
            fastcgi_cache_bypass $http_cache_control;
            fastcgi_no_cache $http_pragma $http_authorization;

            # 缓存状态头
            add_header X-FastCGI-Cache $upstream_cache_status;
        }
    }
}
```

### 13.5 WebSocket 代理

WebSocket 需要持久连接，与普通 HTTP 代理不同：

```nginx
http {
    # 定义上游 WebSocket 服务器
    upstream websocket_backend {
        # 需要 IP Hash 来保持会话
        ip_hash;
        server ws1:8080;
        server ws2:8080;
    }

    server {
        listen 80;
        server_name ws.example.com;

        location /ws {
            proxy_pass http://websocket_backend;

            # 升级 HTTP 到 WebSocket
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";

            # 标准代理头
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            # WebSocket 需要较长的超时时间
            proxy_read_timeout 86400s;
            proxy_send_timeout 86400s;

            # 必须关闭缓冲（WebSocket 是流式协议）
            proxy_buffering off;
        }
    }
}
```

**WebSocket 代理关键点：**

| 配置 | 说明 |
|------|------|
| `proxy_http_version 1.1` | WebSocket 需要 HTTP/1.1 |
| `proxy_set_header Upgrade $http_upgrade` | 传递 Upgrade 头 |
| `proxy_set_header Connection "upgrade"` | 指示连接升级 |
| `proxy_read_timeout 86400s` | 长超时（WebSocket 常连接） |
| `proxy_buffering off` | 必须关闭缓冲 |

### 13.6 gRPC 代理

gRPC 使用 HTTP/2 协议，需要特殊配置：

```nginx
server {
    # gRPC 需要 HTTP/2
    listen 443 ssl http2;
    server_name grpc.example.com;

    ssl_certificate /etc/nginx/ssl/grpc.example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/grpc.example.com.key;

    location / {
        # gRPC 代理
        grpc_pass grpc://grpc_backend;

        # 或使用 SSL 连接后端
        # grpc_pass grpcs://grpc_backend;

        # 超时设置
        grpc_connect_timeout 5s;
        grpc_read_timeout 3600s;
        grpc_send_timeout 3600s;

        # 缓冲区
        grpc_buffers 8 8k;
        grpc_buffer_size 4k;

        # SSL 设置
        grpc_ssl_certificate /etc/nginx/ssl/client.crt;
        grpc_ssl_certificate_key /etc/nginx/ssl/client.key;
    }
}

# gRPC 上游定义
upstream grpc_backend {
    server grpc1:50051;
    server grpc2:50051;
}
```

### 13.7 uwsgi 和 SCGI 代理

```nginx
# uwsgi（Python 应用，如 Django、Flask）
location / {
    include uwsgi_params;
    uwsgi_pass unix:/tmp/uwsgi.sock;
    uwsgi_read_timeout 60s;
}

# SCGI
location / {
    include scgi_params;
    scgi_pass unix:/tmp/scgi.sock;
    scgi_read_timeout 60s;
}
```

### 13.8 Memcached 代理

Nginx 可以直接从 Memcached 获取数据：

```nginx
location / {
    # 设置 Memcached 键
    set $memcached_key $uri;

    # 从 Memcached 获取
    memcached_pass 127.0.0.1:11211;

    # 超时
    memcached_connect_timeout 5s;
    memcached_read_timeout 5s;

    # 缓存未命中时的错误处理
    error_page 404 = @fallback;
}

location @fallback {
    proxy_pass http://application_backend;
}
```

### 13.9 完整示例：PHP 应用 + WebSocket

```nginx
http {
    upstream php_backend {
        server unix:/var/run/php/php8.2-fpm.sock;
    }

    upstream ws_backend {
        ip_hash;
        server ws1:8080;
        server ws2:8080;
    }

    server {
        listen 80;
        server_name example.com;
        root /var/www/example/public;
        index index.php;

        # 错误页面
        error_page 404 /404.html;
        error_page 500 502 503 504 /50x.html;

        # 安全头
        add_header X-Content-Type-Options nosniff;
        add_header X-Frame-Options SAMEORIGIN;

        # 静态文件
        location / {
            try_files $uri $uri/ /index.php?$query_string;
        }

        # 静态资源缓存
        location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
            expires 30d;
            access_log off;
        }

        # WebSocket 端点
        location /ws {
            proxy_pass http://ws_backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_read_timeout 86400s;
            proxy_buffering off;
        }

        # PHP 处理
        location ~ \.php$ {
            fastcgi_pass php_backend;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_read_timeout 60s;
            fastcgi_buffers 8 8k;
            fastcgi_buffer_size 4k;
        }

        # 隐藏文件访问保护
        location ~ /\. {
            deny all;
            access_log off;
        }

        # 日志
        access_log /var/log/nginx/example_access.log;
        error_log /var/log/nginx/example_error.log warn;
    }
}
```

## 总结

FastCGI 代理让 Nginx 能够与 PHP-FPM 等应用服务器协作处理动态内容。WebSocket 代理需要升级连接并设置长超时。gRPC 代理基于 HTTP/2 协议。同时支持 uwsgi、SCGI 和 Memcached 代理，使 Nginx 成为一个通用的应用程序代理网关。

## 参考文献

见 [references.md](./references.md)