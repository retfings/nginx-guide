# 第 2 章：基本配置与核心概念

**前置知识**：第 1 章（Nginx 概述与安装）

**主题**：配置语法、上下文层级、变量体系、配置验证

**预计时间**：45 分钟

## 学习目标

学完本章后，你将能够：
- 理解 Nginx 配置文件的层级结构和上下文概念
- 正确书写配置指令和参数
- 使用内置变量和自定义变量
- 通过 include 机制组织配置文件
- 验证配置并应用更改

## 内容

### 2.1 配置文件结构

Nginx 的主配置文件通常是 `/etc/nginx/nginx.conf`，它采用层次化结构，由指令和上下文组成。每个 Nginx 配置至少包含以下层次：

```
main (全局上下文)
├── events { ... }         # 事件处理配置
└── http { ... }           # HTTP 服务器配置
    ├── server { ... }     # 虚拟主机配置（可以有多个）
    │   ├── location / { ... }      # URL 路径匹配
    │   ├── location /api/ { ... }
    │   └── location ~ \.php$ { ... } # 正则匹配
    └── upstream { ... }   # 上游服务器组（可选）
```

每个上下文（`{ }` 包围的块）形成独立的配置作用域。子上下文会继承父上下文的设置，但也可以覆盖它们。

### 2.2 指令语法

Nginx 配置由指令（directive）组成，分为两类：

**简单指令：**
```
directive_name parameters;
```
- 以分号 `;` 结尾
- 参数之间用空格分隔

**块指令（上下文）：**
```
directive_name { ... }
```
- 以大括号 `{ }` 包围
- 可以包含其他指令

**示例：**
```nginx
# 简单指令
worker_processes 4;
listen 80;
server_name example.com;
root /var/www/html;

# 块指令
events {
    worker_connections 1024;
}

http {
    include mime.types;
    default_type application/octet-stream;

    server {
        listen 80;
        server_name example.com;

        location / {
            root /var/www/html;
            index index.html;
        }
    }
}
```

### 2.3 完整的主配置文件示例

默认的 `/etc/nginx/nginx.conf` 内容如下：

```nginx
# 全局上下文
user nginx;                    # worker 进程运行用户
worker_processes auto;         # worker 进程数（auto = CPU 核心数）
error_log /var/log/nginx/error.log warn;  # 错误日志路径和级别
pid /var/run/nginx.pid;        # PID 文件路径

# 事件上下文
events {
    worker_connections 1024;   # 每个 worker 最大连接数
    multi_accept on;           # 一次接受多个新连接
    use epoll;                 # 使用 epoll 事件模型（Linux 2.6+）
}

# HTTP 上下文
http {
    include /etc/nginx/mime.types;           # MIME 类型映射
    default_type application/octet-stream;    # 默认 MIME 类型

    # 日志格式
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';

    access_log /var/log/nginx/access.log main;

    # 性能优化
    sendfile on;               # 启用零拷贝文件传输
    tcp_nopush on;             # 优化数据包发送
    tcp_nodelay on;            # 禁用 Nagle 算法

    keepalive_timeout 65;      # 长连接超时时间

    # Gzip 压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;

    # 包含站点配置
    include /etc/nginx/conf.d/*.conf;        # 额外配置
    include /etc/nginx/sites-enabled/*;      # 启用站点
}
```

### 2.4 上下文与继承规则

Nginx 的配置上下文形成严格的父子层级。理解继承规则至关重要：

```
http 上下文
  ├── server 上下文 (继承 http 设置)
  │     ├── location 上下文 (继承 server 设置)
  │     │     └── 嵌套 location (继承父 location 设置)
  │     └── location 上下文
  └── upstream 上下文
```

**继承规则：**
- 子上下文**继承**父上下文的所有指令设置
- 子上下文可以**覆盖**父上下文的指令
- 有些指令只能在特定上下文中使用

**示例：继承与覆盖**
```nginx
http {
    # 全局设置
    gzip on;
    gzip_types text/plain text/css;
    client_max_body_size 10m;

    server {
        listen 80;
        server_name example.com;

        # 继承 gzip on，但增加了额外的 gzip_types
        gzip_types text/plain text/css application/javascript;

        # 继承 client_max_body_size 10m

        location /api/ {
            # 对于 API 端点，允许更大的请求体
            client_max_body_size 100m;
        }

        location /static/ {
            # 静态文件不需要 gzip
            gzip off;
        }
    }

    server {
        listen 80;
        server_name api.example.com;
        # 完全继承 http 的设置
    }
}
```

### 2.5 变量系统

Nginx 拥有丰富的变量系统，分为内置变量和自定义变量。

#### 2.5.1 常用内置变量

| 变量 | 说明 | 示例值 |
|------|------|--------|
| `$remote_addr` | 客户端 IP 地址 | `192.168.1.1` |
| `$remote_user` | 认证用户名 | `admin` |
| `$time_local` | 本地时间 | `28/Jul/2026:22:30:00 +0800` |
| `$request` | 完整请求行 | `GET / HTTP/1.1` |
| `$request_method` | 请求方法 | `GET` |
| `$request_uri` | 完整请求 URI | `/api/user?id=123` |
| `$uri` | 当前 URI（可能已被重写） | `/api/user` |
| `$args` | 查询字符串 | `id=123` |
| `$status` | 响应状态码 | `200` |
| `$body_bytes_sent` | 发送的响应体字节数 | `1234` |
| `$http_<name>` | 请求头 | `$http_user_agent`、`$http_host` |
| `$sent_http_<name>` | 响应头 | `$sent_http_content_type` |
| `$server_name` | 服务器名称 | `example.com` |
| `$host` | 请求的 Host 头 | `example.com:8080` |
| `$scheme` | 请求协议 | `http` 或 `https` |
| `$document_root` | 当前请求的根目录 | `/var/www/html` |
| `$upstream_addr` | 上游服务器地址 | `10.0.0.1:8080` |
| `$upstream_status` | 上游响应状态码 | `200` |

#### 2.5.2 自定义变量

使用 `set` 指令可以创建和修改变量：

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        set $custom_var "hello_world";
        set $cache_key "$scheme://$host$request_uri";

        # 使用变量
        add_header X-Cache-Key $cache_key;
        add_header X-Custom $custom_var;
    }
}
```

#### 2.5.3 变量的使用场景

**日志记录：**
```nginx
log_format extended '$remote_addr - $remote_user [$time_local] '
                   '"$request" $status $body_bytes_sent '
                   '"$http_referer" "$http_user_agent" '
                   'rt=$request_time uct=$upstream_connect_time '
                   'uht=$upstream_header_time urt=$upstream_response_time';
```

**条件判断：**
```nginx
location / {
    if ($request_method = POST) {
        # 特殊处理 POST 请求
    }

    if ($http_user_agent ~* "curl") {
        # 对 curl 请求的特别处理
    }
}
```

**重写规则：**
```nginx
location / {
    if ($scheme != "https") {
        return 301 https://$host$request_uri;
    }

    if ($args ~ "session_id=") {
        rewrite ^ /clean-url$uri? permanent;
    }
}
```

### 2.6 include 与配置组织

`include` 指令允许将配置拆分为多个文件，便于管理和复用：

```nginx
# 包含整个目录的 .conf 文件
include /etc/nginx/conf.d/*.conf;

# 包含特定文件
include /etc/nginx/snippets/ssl.conf;
include /etc/nginx/snippets/gzip.conf;

# 使用相对路径（相对于主配置文件所在目录）
include mime.types;
include fastcgi_params;
```

**推荐的配置组织方式：**
```
/etc/nginx/
├── nginx.conf                  # 主配置文件
├── mime.types                  # MIME 类型
├── fastcgi_params              # FastCGI 参数
├── conf.d/
│   ├── gzip.conf               # Gzip 配置片段
│   ├── ssl.conf                # SSL 配置片段
│   └── proxy.conf              # 反向代理配置片段
├── sites-available/            # 可用站点
│   ├── example.com.conf
│   └── api.example.com.conf
└── sites-enabled/              # 启用站点（符号链接）
    └── example.com.conf -> ../sites-available/example.com.conf
```

### 2.7 配置验证与重载

#### 2.7.1 验证配置语法

每次修改配置后，都应该先检查语法：

```bash
# 验证配置
sudo nginx -t

# 显示配置内容
sudo nginx -T

# 指定配置文件检查
sudo nginx -t -c /etc/nginx/nginx.conf
```

#### 2.7.2 应用配置更改

```bash
# 平滑重载（推荐 - 不中断服务）
sudo nginx -s reload

# 通过 systemd 重载
sudo systemctl reload nginx

# 测试后无误再重载
sudo nginx -t && sudo nginx -s reload
```

### 2.8 配置示例：最小可用配置

一个能工作的最小 Nginx 配置：

```nginx
events {
    worker_connections 128;
}

http {
    server {
        listen 80;
        root /var/www/html;

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

只需要 `events` 和 `http` 两个顶层上下文，加上至少一个 `server` 块，Nginx 就能启动并服务静态文件。

## 总结

Nginx 的配置文件采用层次化的上下文结构，通过继承机制减少重复配置。变量系统提供了强大的运行时信息访问能力，而 include 机制则帮助组织大型配置项目。规则是：修改后必须先 `nginx -t` 验证，再 `nginx -s reload` 应用。

## 参考文献

见 [references.md](./references.md)