# 第 3 章：静态内容服务

**前置知识**：第 2 章（基本配置与核心概念）

**主题**：root/alias、索引文件、自动索引、try_files、缓存控制

**预计时间**：40 分钟

## 学习目标

学完本章后，你将能够：
- 区分 root 和 alias 的使用场景
- 配置索引文件和自动目录列表
- 使用 try_files 实现优雅的回退策略
- 配置静态文件缓存控制
- 优化静态文件传输性能

## 内容

### 3.1 root 与 alias

`root` 和 `alias` 是两个容易混淆的指令，它们在 URI 映射到文件系统路径时有不同的行为。

#### root 指令

`root` 将完整的 URI 追加到指定的路径后面：

```nginx
location /images/ {
    root /var/www/static;
}
# 请求 /images/logo.png -> /var/www/static/images/logo.png
```

#### alias 指令

`alias` 将匹配的 location 部分替换为指定路径：

```nginx
location /images/ {
    alias /var/www/static/media/;
}
# 请求 /images/logo.png -> /var/www/static/media/logo.png
```

**关键区别：**

| 特性 | root | alias |
|------|------|-------|
| URI 处理 | 追加完整 URI | 替换匹配路径 |
| 路径拼接 | `root + URI` | `alias`（直接映射） |
| 末尾斜杠 | 重要 | 更重要 |
| 适用场景 | HTTP、server、location | 仅 location |

**常见陷阱：**

```nginx
# 错误：alias 使用了完整路径而丢失了部分 URI
location /files/ {
    alias /var/www/static/;
}
# 请求 /files/data.txt -> /var/www/static/data.txt (正确，/files/ 被替换为 /var/www/static/)

# 错误：alias 没有尾部斜杠
location /files/ {
    alias /var/www/static;
}
# 请求 /files/data.txt -> /var/www/staticdata.txt (错误！缺少斜杠)

# 正确：root 不需要考虑路径替换
location /files/ {
    root /var/www;
}
# 请求 /files/data.txt -> /var/www/files/data.txt (正确)
```

### 3.2 索引文件

使用 `index` 指令指定目录的默认文件：

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/html;

    # 按优先级查找索引文件
    index index.html index.htm index.php;
}
```

当客户端访问目录 `/` 时，Nginx 按顺序查找 `/var/www/html/index.html`，如果找不到则尝试 `index.htm`，依此类推。

### 3.3 自动索引（autoindex）

当目录中没有索引文件时，`autoindex` 允许 Nginx 生成目录列表：

```nginx
location /downloads/ {
    root /var/www;
    autoindex on;             # 开启目录列表
    autoindex_exact_size off; # 显示近似大小（KB/MB/GB）
    autoindex_localtime on;   # 使用本地时间而非 UTC
}
```

**autoindex 选项：**

| 指令 | 默认值 | 说明 |
|------|--------|------|
| `autoindex` | off | 启用/禁用目录列表 |
| `autoindex_exact_size` | on | 精确文件大小（on）或格式化显示（off） |
| `autoindex_localtime` | off | 本地时间（on）或 UTC 时间（off） |
| `autoindex_format` | html | 输出格式：html、xml、json、jsonp |

### 3.4 try_files

`try_files` 是 Nginx 最强大和常用的指令之一。它按顺序检查文件是否存在：

```nginx
location / {
    # 依次尝试：$uri, $uri/ 目录, 回退到 404
    try_files $uri $uri/ =404;
}

location / {
    # 尝试文件，不存在则交给 index.php 处理
    try_files $uri $uri/ /index.php?$query_string;
}

location / {
    # 自定义错误页面
    try_files $uri /error.html;
}
```

**参数说明：**
- `$uri`：当前请求的 URI 路径
- `$uri/`：将 URI 视为目录
- `=404`：返回 404 状态码
- `/index.php`：内部重定向到该 URI
- `$query_string`：保留原始查询参数

### 3.5 静态文件优化

#### 3.5.1 sendfile

`sendfile` 启用零拷贝数据传输，避免数据在内核空间和用户空间之间复制：

```nginx
http {
    sendfile on;

    # 建议与 tcp_nopush 配合使用
    tcp_nopush on;
}
```

#### 3.5.2 打开文件缓存

缓存已打开的文件描述符，减少磁盘 I/O：

```nginx
http {
    # max=1000：最多缓存 1000 个文件描述符
    # inactive=20s：20 秒未访问则从缓存中移除
    open_file_cache max=1000 inactive=20s;

    # 在 inactive 时间内，每 30 秒检查一次文件是否更新
    open_file_cache_valid 30s;

    # 最少访问 2 次才加入缓存
    open_file_cache_min_uses 2;

    # 缓存文件查找错误（如 "File not found"）
    open_file_cache_errors on;
}
```

#### 3.5.3 过期时间控制

使用 `expires` 指令为静态资源设置缓存头：

```nginx
server {
    # 图片 - 长期缓存
    location ~* \.(jpg|jpeg|png|gif|ico|svg|webp)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # CSS/JS - 适中缓存
    location ~* \.(css|js)$ {
        expires 7d;
        add_header Cache-Control "public";
    }

    # 字体文件 - 长期缓存
    location ~* \.(woff|woff2|ttf|otf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # HTML - 不缓存
    location ~* \.html$ {
        expires -1;
        add_header Cache-Control "no-store, no-cache, must-revalidate";
    }
}
```

### 3.6 完整示例：静态资源服务器

```nginx
server {
    listen 80;
    server_name static.example.com;
    root /var/www/static;

    # 索引文件
    index index.html;

    # 性能优化
    sendfile on;
    tcp_nopush on;
    open_file_cache max=2000 inactive=20s;
    open_file_cache_valid 60s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;

    # 通用路由
    location / {
        try_files $uri $uri/ =404;
    }

    # 图片
    location ~* \.(jpg|jpeg|png|gif|ico|webp)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;  # 静态资源不记录访问日志
    }

    # CSS/JS
    location ~* \.(css|js)$ {
        expires 7d;
        add_header Cache-Control "public";
        access_log off;
    }

    # 下载目录 - 显示文件列表
    location /downloads/ {
        alias /var/www/downloads/;
        autoindex on;
        autoindex_exact_size off;
        autoindex_localtime on;
    }

    # 私有文件 - 禁止直接访问
    location /private/ {
        deny all;
        return 404;
    }
}
```

## 总结

正确使用 `root` 和 `alias` 是配置静态文件服务的基础。`try_files` 是实现优雅回退策略的关键工具。通过 `sendfile`、`open_file_cache` 和合理的缓存控制，可以显著提升静态文件的传输性能。对不同类型的静态资源设置不同的过期时间，是实现高效缓存的最佳实践。

## 参考文献

见 [references.md](./references.md)