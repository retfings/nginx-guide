# 第 8 章：URL 重写与重定向

**前置知识**：第 2 章（基本配置）

**主题**：rewrite、if、return、break、last、正则匹配、重定向

**预计时间**：40 分钟

## 学习目标

学完本章后，你将能够：
- 使用 rewrite 指令修改 URL
- 理解 redirect 状态码 301/302 的区别
- 使用 if 指令进行条件判断
- 管理 rewrite 执行流程（break/last）
- 将 rewrite 规则迁移到 try_files

## 内容

### 8.1 rewrite 指令

`rewrite` 指令用于在请求处理期间修改 URI，语法如下：

```nginx
rewrite regex replacement [flag];
```

- `regex`：正则表达式匹配原始 URI
- `replacement`：替换后的 URI（可包含捕获组）
- `flag`：控制重写行为（last、break、redirect、permanent）

**基本示例：**

```nginx
# 将 /articles/123 重写为 /index.php?id=123
location /articles/ {
    rewrite ^/articles/(\d+)$ /index.php?id=$1 last;
}

# 将旧 URL 永久重定向到新 URL
location /old-path {
    rewrite ^/old-path(.*)$ /new-path$1 permanent;
}
```

### 8.2 rewrite 标志

| 标志 | 说明 |
|------|------|
| `last` | 重写后停止当前 server/location 处理，用新 URI 重新匹配 location |
| `break` | 重写后停止当前 location 处理，继续执行当前 location 内的其他指令 |
| `redirect` | 返回 302 临时重定向（仅当 replacement 以 http:// 开头时适用） |
| `permanent` | 返回 301 永久重定向 |

**last vs break 的区别：**

```nginx
location / {
    rewrite ^/old-product/(.*)$ /new-product/$1 last;
    # 如果有 last，Nginx 会重新匹配 location，可能进入下面的 location
    rewrite ^/special/(.*)$ /other/$1 break;
    # 如果有 break，Nginx 继续在当前的 / location 内处理
}

location /new-product/ {
    # 只有用 last 才会进入这里
}
```

### 8.3 return 指令

`return` 指令比 `rewrite` 更高效，用于返回指定状态码或重定向：

```nginx
# 返回状态码
location /gone {
    return 410;
}

# 返回状态码和文本
location /health {
    return 200 "OK";
}

# 重定向
location /old {
    return 301 http://example.com/new;
}

# 使用变量重定向
location / {
    # 如果不是 HTTPS
    if ($scheme = http) {
        return 301 https://$host$request_uri;
    }
}
```

### 8.4 HTTP 重定向状态码

| 状态码 | 含义 | 说明 |
|--------|------|------|
| 301 | 永久重定向 | 浏览器会缓存，搜索引擎会转移权重 |
| 302 | 临时重定向 | 浏览器不缓存，搜索引擎保持原 URL |
| 303 | 查看其他位置 | POST 后重定向到 GET（HTTP/1.1） |
| 307 | 临时重定向（保留方法） | 与 302 类似但保证 HTTP 方法不变 |
| 308 | 永久重定向（保留方法） | 与 301 类似但保证 HTTP 方法不变 |

### 8.5 if 指令

Nginx 的 `if` 指令有严格的使用规则，应在 `location` 上下文中使用：

```nginx
location / {
    # 字符串匹配
    if ($request_method = POST) {
        # POST 请求的处理
    }

    # 正则匹配
    if ($http_user_agent ~* "MSIE") {
        # Internet Explorer 的特别处理
    }

    # 检查变量是否存在
    if ($args != "") {
        # 有查询参数时
    }

    # 检查文件是否存在
    if (-f $request_filename) {
        # 文件存在时
    }

    # 反匹配（取反）
    if ($request_method !~ ^(GET|HEAD)$) {
        return 405;
    }
}
```

**`if` 的注意事项：**
- Nginx 官方警告 "if is evil"，因为在某些情况下 `if` 在 location 中的行为不符合直觉
- 尽量避免在 `if` 中嵌套 `proxy_pass`，可以使用 `try_files` 替代
- `if` 适用于 `return` 和 `rewrite`，但不适用于 `proxy_pass`

### 8.6 常见重写场景

#### 8.6.1 去掉 URL 中的 index.php

```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

#### 8.6.2 强制末尾斜杠

```nginx
rewrite ^([^.]*[^/])$ $1/ permanent;
```

#### 8.6.3 URL 规范化

```nginx
# 小写化 URL
location / {
    rewrite ^/(.*)$ /lowercase/$1;
}

# 去除重复斜杠
location / {
    rewrite /+ / break;
}
```

#### 8.6.4 手机端重定向

```nginx
location / {
    if ($http_user_agent ~* "(mobile|nokia|iphone|android|samsung)") {
        rewrite ^(.*)$ /mobile$1 last;
    }
}
```

#### 8.6.5 维护模式

```nginx
location / {
    if (-f $document_root/maintenance.html) {
        return 503;
    }
    ...
}

error_page 503 @maintenance;
location @maintenance {
    rewrite ^(.*)$ /maintenance.html break;
}
```

### 8.7 正则表达式参考

Nginx 使用 Perl 兼容正则表达式（PCRE）：

```nginx
~     # 区分大小写的正则匹配
~*    # 不区分大小写的正则匹配
!~    # 区分大小写的正则不匹配
!~*   # 不区分大小写的正则不匹配

# 元字符
.     # 任意单个字符
*     # 前一个字符零次或多次
+     # 前一个字符一次或多次
?     # 前一个字符零次或一次
^     # 字符串开始
$     # 字符串结束
()    # 捕获组
[]    # 字符类
\d    # 数字
\w    # 单词字符
\s    # 空白字符

# 量词
{n}   # 恰好 n 次
{n,}  # 至少 n 次
{n,m} # n 到 m 次

# 示例
^/user/(\d+)$          # /user/123
^/product/([a-z-]+)$   # /product/my-product
\.(jpg|png|gif)$       # .jpg .png .gif
/api/v[12]/            # /api/v1/ 或 /api/v2/
```

### 8.8 完整示例：URL 重写策略

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;

    # 1. HTTPS 重定向
    if ($scheme = http) {
        return 301 https://$host$request_uri;
    }

    # 2. 旧域名重定向
    server_name ~^(www\.)?old-domain\.com$;
    return 301 https://example.com$request_uri;

    # 3. 规范主机名
    if ($host !~* ^(www\.example\.com|example\.com)$) {
        return 301 https://example.com$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    root /var/www/example;
    index index.php;

    # 4. 强制末尾斜杠（目录）
    rewrite ^([^.]*[^/])$ $1/ permanent;

    # 5. 旧 URL 结构重定向
    location /old-blog/ {
        rewrite ^/old-blog/(\d+)/(.*)$ /posts/$1/$2 permanent;
    }

    # 6. 分类页面重写
    location /category/ {
        rewrite ^/category/(\w+)/?$ /index.php?cat=$1 last;
    }

    # 7. 短链接重定向
    location /go/ {
        rewrite ^/go/(\w+)$ /redirect.php?code=$1 last;
    }

    # 8. 文件扩展名隐藏
    location / {
        try_files $uri $uri/ $uri.html $uri.php?$query_string;
    }

    # 9. PHP 处理
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php-fpm.sock;
        include fastcgi_params;
    }
}
```

## 总结

`rewrite` 和 `return` 是 Nginx URL 重写的两个核心指令。`return` 执行效率更高，适用于重定向场景；`rewrite` 更灵活，适用于 URL 结构转换。`if` 指令应谨慎使用，推荐在简单条件下使用。对于大多数 PHP 框架的路由需求，`try_files` 是比 `rewrite` 更好的选择。

## 参考文献

见 [references.md](./references.md)