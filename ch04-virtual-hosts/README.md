# 第 4 章：虚拟主机（Server Blocks）

**前置知识**：第 2 章（基本配置与核心概念）、第 3 章（静态内容服务）

**主题**：基于名称的虚拟主机、基于 IP 的虚拟主机、默认服务器、SNI

**预计时间**：35 分钟

## 学习目标

学完本章后，你将能够：
- 配置基于名称的虚拟主机
- 理解 Nginx 的虚拟主机匹配规则
- 配置默认服务器
- 使用监听指令绑定端口和 IP
- 理解 SNI 在 HTTPS 虚拟主机中的作用

## 内容

### 4.1 虚拟主机概述

虚拟主机（Virtual Hosting）是指在一台服务器上运行多个网站的技术。Nginx 通过 `server` 块实现虚拟主机功能，每个 `server` 块代表一个虚拟主机。

Nginx 支持两种虚拟主机方式：
- **基于名称**（Name-based）：根据 HTTP 请求头中的 `Host` 字段区分
- **基于 IP**（IP-based）：根据请求的目标 IP 地址和端口区分

### 4.2 server_name 匹配规则

`server_name` 指令定义虚拟主机的域名。Nginx 按照以下优先级匹配请求：

1. 精确匹配：`example.com`
2. 通配符前缀：`*.example.com`
3. 通配符后缀：`www.example.*`
4. 正则匹配：`~^(?<name>\w+)\.example\.com$`
5. 默认服务器（如果都没有匹配）

```nginx
server {
    listen 80;
    server_name example.com www.example.com;  # 精确匹配
    ...
}

server {
    listen 80;
    server_name *.example.com;  # 通配符：匹配 sub.example.com 等
    ...
}

server {
    listen 80;
    server_name mail.*;  # 通配符：匹配 mail.example.com 等
    ...
}

server {
    listen 80;
    server_name ~^(www\.)?(?<domain>.+)$;  # 正则捕获
    ...
}
```

### 4.3 通配符与正则表达式

```nginx
server {
    listen 80;

    # 通配符以 * 开头或结尾
    server_name *.example.com;

    # 正则表达式以 ~ 开头
    server_name ~^(www|api|admin)\.example\.com$;

    # 可以将多个名称放在一行
    server_name example.com www.example.com api.example.com;
}
```

### 4.4 默认服务器

当一个请求没有匹配任何 server_name 时，Nginx 使用**默认服务器**处理该请求。

通过在 `listen` 指令中添加 `default_server` 参数指定：

```nginx
# 默认服务器（任何未匹配的域名都会到这里）
server {
    listen 80 default_server;
    server_name _;  # 下划线是一个无效域名，通常用于默认服务器
    root /var/www/default;

    location / {
        return 404;
    }
}

# 具体网站
server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example;
}

# API 子域名
server {
    listen 80;
    server_name api.example.com;
    root /var/www/api;
}
```

**注意事项：**
- 如果没有任何 `server` 块标记为 `default_server`，Nginx 会将第一个定义 `listen 80` 的 `server` 块作为默认
- 建议始终显式配置默认服务器，用于处理意外的请求
- `server_name _;` 是一个惯用约定，表示"无效/任意域名"

### 4.5 基于端口的虚拟主机

通过不同的端口区分虚拟主机：

```nginx
# HTTP 站点
server {
    listen 80;
    server_name example.com;
    root /var/www/example;
}

# 管理后台（使用不同端口）
server {
    listen 8080;
    server_name admin.example.com;
    root /var/www/admin;

    location / {
        # 需要认证
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}
```

### 4.6 基于 IP 的虚拟主机

配置服务器监听特定 IP 地址（需要在服务器上有多个网络接口）：

```nginx
# 绑定到特定 IP:Port
server {
    listen 192.168.1.10:80;
    server_name example.com;
    root /var/www/site1;
}

server {
    listen 192.168.1.11:80;
    server_name example.com;
    root /var/www/site2;
}
```

### 4.7 HTTPS 与 SNI

在使用 HTTPS 时，加密发生在 HTTP 请求之前，Nginx 无法读取 `Host` 头来确定使用哪个虚拟主机。**SNI（Server Name Indication）** 解决了这个问题——客户端在 TLS 握手期间发送目标主机名。

```nginx
# 需要 SNI 支持来区分 HTTPS 虚拟主机
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/nginx/ssl/example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/example.com.key;

    root /var/www/example;
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/nginx/ssl/api.example.com.crt;
    ssl_certificate_key /etc/nginx/ssl/api.example.com.key;

    root /var/www/api;
}
```

### 4.8 虚拟主机配置的最佳实践

推荐将每个虚拟主机配置为独立的文件：

```nginx
# /etc/nginx/sites-available/example.com.conf
server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example.com;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# /etc/nginx/sites-available/api.example.com.conf
server {
    listen 80;
    server_name api.example.com;
    root /var/www/api.example.com;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```

使用符号链接启用站点：

```bash
# 启用站点
sudo ln -s /etc/nginx/sites-available/example.com.conf /etc/nginx/sites-enabled/

# 禁用站点
sudo rm /etc/nginx/sites-enabled/example.com.conf

# 应用配置
sudo nginx -t && sudo nginx -s reload
```

### 4.9 完整示例：多站点配置

```nginx
# ====== 默认服务器 ======
server {
    listen 80 default_server;
    server_name _;
    return 404;
}

# ====== 主站点 ======
server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example/public;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# ====== API 服务 ======
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# ====== 管理后台（HTTPS） ======
server {
    listen 443 ssl;
    server_name admin.example.com;

    ssl_certificate /etc/nginx/ssl/admin.example.com.pem;
    ssl_certificate_key /etc/nginx/ssl/admin.example.com.key;

    auth_basic "Admin Login";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://127.0.0.1:5000;
    }
}

# HTTP 重定向到 HTTPS
server {
    listen 80;
    server_name admin.example.com;
    return 301 https://$host$request_uri;
}
```

## 总结

虚拟主机是 Nginx 的核心功能，通过 `server` 块实现。基于名称的虚拟主机使用 `server_name` 根据 HTTP Host 头匹配请求，基于 IP 的虚拟主机则通过 `listen` 绑定特定地址。建议始终配置默认服务器以处理未知域名的请求，并为 HTTPS 虚拟主机启用 SNI 支持。

## 参考文献

见 [references.md](./references.md)