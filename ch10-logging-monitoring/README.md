# 第 10 章：日志与监控

**前置知识**：第 2 章（基本配置与核心概念）

**主题**：访问日志、错误日志、日志格式、日志切割、Stub Status、syslog

**预计时间**：35 分钟

## 学习目标

学完本章后，你将能够：
- 配置和自定义访问日志格式
- 理解错误日志级别
- 实现日志切割和轮转
- 配置 syslog 远程日志
- 使用 Stub Status 监控 Nginx 状态

## 内容

### 10.1 访问日志（Access Log）

访问日志记录每个请求的详细信息：

```nginx
http {
    # 定义日志格式
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';

    # 启用访问日志
    access_log /var/log/nginx/access.log main;

    server {
        listen 80;
        server_name example.com;

        # 可以为特定 server 使用不同日志
        access_log /var/log/nginx/example.access.log main;

        # 可以记录到多个文件
        access_log /var/log/nginx/example.access.log main;
        access_log /var/log/nginx/example.json.log json;

        location / {
            # 某个 location 使用不同的日志
            access_log /var/log/nginx/api.access.log main;
        }
    }
}
```

### 10.2 自定义日志格式

```nginx
http {
    # 标准日志格式
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';

    # JSON 格式（便于日志分析系统解析）
    log_format json escape=json '{'
        '"timestamp":"$time_local",'
        '"remote_addr":"$remote_addr",'
        '"remote_user":"$remote_user",'
        '"request":"$request",'
        '"status":$status,'
        '"body_bytes_sent":$body_bytes_sent,'
        '"request_time":$request_time,'
        '"http_referer":"$http_referer",'
        '"http_user_agent":"$http_user_agent",'
        '"http_x_forwarded_for":"$http_x_forwarded_for"'
    '}';

    # 详细格式（含上游信息）
    log_format detailed '$remote_addr - $remote_user [$time_local] '
                        '"$request" $status $body_bytes_sent '
                        '"$http_referer" "$http_user_agent" '
                        'rt=$request_time uct=$upstream_connect_time '
                        'uht=$upstream_header_time urt=$upstream_response_time';

    # 使用 JSON 格式
    access_log /var/log/nginx/access.json.log json;
}
```

**有用的日志变量：**

| 变量 | 说明 |
|------|------|
| `$request_time` | 完整请求处理时间（秒） |
| `$upstream_connect_time` | 连接上游服务器的时间 |
| `$upstream_header_time` | 从上游接收响应头的时间 |
| `$upstream_response_time` | 上游响应时间 |
| `$upstream_cache_status` | 上游缓存状态（HIT/MISS/EXPIRED 等） |
| `$ssl_protocol` | SSL/TLS 协议版本 |
| `$ssl_cipher` | SSL/TLS 加密套件 |
| `$http_x_forwarded_for` | X-Forwarded-For 请求头 |
| `$upstream_addr` | 上游服务器地址 |

### 10.3 错误日志（Error Log）

错误日志记录 Nginx 运行时的错误信息：

```nginx
# 在 main 上下文中设置全局错误日志级别
error_log /var/log/nginx/error.log warn;

# 可以按 server 配置
server {
    error_log /var/log/nginx/example.error.log info;

    location / {
        # location 级别错误日志
        error_log /var/log/nginx/api.error.log debug;
    }
}
```

**错误日志级别（从低到高）：**

| 级别 | 说明 |
|------|------|
| `debug` | 调试信息，最详细 |
| `info` | 信息性消息 |
| `notice` | 需要注意的消息 |
| `warn` | 警告（默认） |
| `error` | 错误 |
| `crit` | 临界状态 |
| `alert` | 需要立即处理 |
| `emerg` | 紧急状态 |

### 10.4 日志切割

#### 方法一：使用 logrotate（推荐）

创建 Nginx 日志轮转配置 `/etc/logrotate.d/nginx`：

```
/var/log/nginx/*.log {
    daily              # 每日轮转
    missingok          # 如果日志不存在则忽略
    rotate 14          # 保留 14 天的日志
    compress           # 压缩旧日志
    delaycompress      # 延迟一天压缩
    notifempty         # 空日志不轮转
    dateext            # 使用日期作为后缀
    sharedscripts      # 只执行一次 postrotate 脚本
    postrotate
        if [ -f /var/run/nginx.pid ]; then
            kill -USR1 `cat /var/run/nginx.pid`
        fi
    endscript
}
```

#### 方法二：手动触发日志旋转

```bash
# 向 master 进程发送 USR1 信号，重新打开日志文件
kill -USR1 $(cat /var/run/nginx.pid)

# 或使用 nginx 命令
nginx -s reopen
```

### 10.5 日志条件控制

可以基于条件决定是否记录日志：

```nginx
# 不记录健康检查的日志
location /health {
    access_log off;
    return 200 "OK\n";
}

# 只记录某些状态码的日志
map $status $loggable {
    ~^[23]  0;   # 2xx 和 3xx 不记录
    default 1;    # 其他记录
}

server {
    access_log /var/log/nginx/access.log main if=$loggable;
}

# 按请求方法决定
map $request_method $log_method {
    GET     0;
    HEAD    0;
    default 1;
}

server {
    access_log /var/log/nginx/write.log main if=$log_method;
}
```

### 10.6 Syslog 日志

将日志发送到远程 syslog 服务器（集中式日志管理）：

```nginx
http {
    # 访问日志发送到 syslog
    access_log syslog:server=192.168.1.100:514,facility=local7,tag=nginx,severity=info main;

    # 错误日志发送到 syslog
    error_log syslog:server=192.168.1.100:514,facility=local7,tag=nginx,severity=warn;

    server {
        listen 80;
        server_name example.com;

        # 同时写入本地文件和 syslog
        access_log /var/log/nginx/access.log main;
        access_log syslog:server=192.168.1.101:514,tag=nginx-json,severity=info json;
    }
}

# 也可以在 stream 上下文中使用 syslog
stream {
    access_log syslog:server=192.168.1.100:514,facility=local7,tag=nginx-stream;
}
```

### 10.7 Stub Status 监控

Nginx 的 stub_status 模块提供基本的服务器状态信息：

```nginx
server {
    listen 80;
    server_name status.example.com;

    location /nginx_status {
        # 启用状态页面
        stub_status on;

        # 访问控制
        allow 127.0.0.1;
        allow 192.168.1.0/24;
        deny all;

        # 不记录状态页面的日志
        access_log off;
    }
}
```

**访问 `/nginx_status` 的输出示例：**

```
Active connections: 2
server accepts handled requests
 12345 12345 67890
Reading: 0 Writing: 1 Waiting: 1
```

**字段说明：**

| 字段 | 说明 |
|------|------|
| Active connections | 当前活跃连接数 |
| accepts | 已接受的总连接数 |
| handled | 已处理的连接数（通常与 accepts 相等） |
| requests | 已处理的请求总数 |
| Reading | 正在读取请求头的连接数 |
| Writing | 正在发送响应的连接数 |
| Waiting | 空闲 keepalive 连接数 |

### 10.8 调试日志

当需要排查复杂问题时，可以启用调试日志：

```bash
# 检查 Nginx 是否编译了调试模块
nginx -V 2>&1 | grep -- --with-debug

# 在配置中启用调试日志
error_log /var/log/nginx/debug.log debug;
```

或者在特定条件下启用调试：

```nginx
# 只对特定 IP 启用调试
events {
    debug_connection 192.168.1.100;
    debug_connection 10.0.0.0/24;
}
```

### 10.9 完整示例：日志配置

```nginx
http {
    # 日志格式定义
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'rt=$request_time';

    log_format json escape=json '{'
        '"time":"$time_local",'
        '"ip":"$remote_addr",'
        '"method":"$request_method",'
        '"uri":"$request_uri",'
        '"status":$status,'
        '"size":$body_bytes_sent,'
        '"rt":$request_time,'
        '"ua":"$http_user_agent"'
    '}';

    # 条件日志映射
    map $status $normal_log {
        ~^[23]  0;
        default 1;
    }

    # 错误日志
    error_log /var/log/nginx/error.log warn;

    server {
        listen 80;
        server_name example.com;

        # 只记录非 2xx/3xx 的请求
        access_log /var/log/nginx/example.access.log main if=$normal_log;

        # JSON 格式写入另一个文件
        access_log /var/log/nginx/example.json.log json;

        # 健康检查不记录日志
        location /health {
            access_log off;
            return 200 "OK";
        }

        # 状态监控
        location /nginx_status {
            stub_status on;
            allow 127.0.0.1;
            deny all;
            access_log off;
        }

        # 代理
        location / {
            proxy_pass http://backend;
        }
    }
}
```

## 总结

Nginx 的日志系统包括访问日志和错误日志。通过自定义日志格式，可以记录所需的任何请求信息。JSON 格式的日志便于日志分析系统处理。生产环境应使用 logrotate 进行日志切割，以及对监控端点禁用日志记录。Stub Status 提供了轻量级的服务器状态监控能力。

## 参考文献

见 [references.md](./references.md)