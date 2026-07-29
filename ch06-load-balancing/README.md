# 第 6 章：负载均衡

**前置知识**：第 4 章（虚拟主机）、第 5 章（反向代理）

**主题**：upstream、负载均衡算法、健康检查、会话保持、被动健康检查

**预计时间**：45 分钟

## 学习目标

学完本章后，你将能够：
- 配置 upstream 服务器组
- 理解并选择合适的负载均衡算法
- 实现被动和主动健康检查
- 配置会话保持
- 实现优雅的故障转移

## 内容

### 6.1 upstream 配置基础

`upstream` 块定义一组后端服务器，Nginx 将请求分发到这些服务器：

```nginx
http {
    upstream backend {
        server 192.168.1.10:3000;
        server 192.168.1.11:3000;
        server 192.168.1.12:3000;
    }

    server {
        listen 80;
        server_name example.com;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

### 6.2 server 指令参数

在 `upstream` 块中，每个 `server` 指令可以附加参数：

```nginx
upstream backend {
    # 基本定义
    server 192.168.1.10:3000;

    # 带权重（weight=3 表示承担 3 倍流量）
    server 192.168.1.11:3000 weight=3;

    # 最大失败次数和失败超时
    server 192.168.1.12:3000 max_fails=3 fail_timeout=30s;

    # 连接数上限
    server 192.168.1.13:3000 max_conns=100;

    # 备份服务器（仅在主服务器不可用时使用）
    server 192.168.1.14:3000 backup;

    # 标记为已下线（不参与负载均衡）
    server 192.168.1.15:3000 down;
}
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `weight` | 1 | 权重值，越高分配的请求越多 |
| `max_fails` | 1 | 允许的最大失败次数 |
| `fail_timeout` | 10s | 失败后的冷却时间 |
| `max_conns` | 0（无限制） | 最大并发连接数 |
| `backup` | - | 标记为备用服务器 |
| `down` | - | 永久标记为不可用 |

### 6.3 负载均衡算法

Nginx 支持以下负载均衡算法：

#### 6.3.1 轮询（Round Robin）

默认算法，按顺序将请求分发到各服务器：

```nginx
upstream backend {
    # 默认轮询
    server backend1:3000;
    server backend2:3000;
    server backend3:3000;
}
```

#### 6.3.2 最少连接（Least Connections）

将请求发送到当前活跃连接数最少的服务器：

```nginx
upstream backend {
    least_conn;
    server backend1:3000;
    server backend2:3000;
    server backend3:3000;
}
```

#### 6.3.3 IP Hash

根据客户端 IP 地址进行哈希，确保同一客户端的请求始终发到同一台服务器（会话保持）：

```nginx
upstream backend {
    ip_hash;
    server backend1:3000;
    server backend2:3000;
    server backend3:3000;
}
```

#### 6.3.4 通用哈希（Generic Hash）

使用自定义键进行哈希分发：

```nginx
upstream backend {
    hash $request_uri consistent;
    server backend1:3000;
    server backend2:3000;
    server backend3:3000;
}
```

#### 6.3.5 随机（Random）

随机选择服务器，可以附带权重：

```nginx
upstream backend {
    random two least_conn;  # 随机选两台，取连接数较少的那台
    server backend1:3000 weight=3;
    server backend2:3000 weight=2;
    server backend3:3000;
}
```

### 6.4 算法比较

| 算法 | 指令 | 特点 | 适用场景 |
|------|------|------|---------|
| 轮询 | （默认） | 均匀分发 | 通用场景 |
| 最少连接 | `least_conn` | 避免过载 | 请求处理时间不均 |
| IP Hash | `ip_hash` | 会话保持 | 需要粘性会话 |
| 通用哈希 | `hash` | 自定义键 | 缓存亲和性 |
| 随机 | `random` | 简单高效 | 大规模集群 |

### 6.5 被动健康检查

Nginx 默认使用被动健康检查——通过代理请求的结果判断服务器健康：

```nginx
upstream backend {
    server backend1:3000 max_fails=3 fail_timeout=30s;
    server backend2:3000 max_fails=3 fail_timeout=30s;

    # 可选：当所有服务器都失败时保持连接
    keepalive 32;
}
```

**工作原理：**
1. Nginx 代理请求到 backend1
2. 如果请求失败（超时、连接拒绝等），计入失败计数
3. 连续失败 `max_fails` 次后，该服务器被标记为不可用
4. 在 `fail_timeout` 期间不再向其发送请求
5. 冷却期结束后，恢复发送请求

### 6.6 主动健康检查（商业版）

Nginx Plus 支持主动健康检查：

```nginx
# 需要 Nginx Plus
upstream backend {
    zone backend 64k;

    server backend1:3000;
    server backend2:3000;

    # 主动健康检查
    health_check interval=5s fails=3 passes=2 uri=/health;
}

server {
    listen 80;

    # 在 location 中启用健康检查状态
    location /status {
        status;
    }
}
```

### 6.7 会话保持

除了 `ip_hash`，还可以通过 `sticky` 指令实现会话保持：

```nginx
# 需要 Nginx Plus
upstream backend {
    sticky cookie srv_id expires=1h domain=.example.com path=/;
    server backend1:3000;
    server backend2:3000;
}
```

### 6.8 故障转移

```nginx
upstream backend {
    server backend1:3000 max_fails=3 fail_timeout=30s;
    server backend2:3000 max_fails=3 fail_timeout=30s;
    server backend3:3000 backup;  # 热备
    server backend4:3000 backup;  # 热备
}
```

结合 `proxy_next_upstream` 指令：

```nginx
location / {
    proxy_pass http://backend;

    # 在哪些情况下尝试下一个服务器
    proxy_next_upstream error timeout invalid_header http_500 http_503;

    # 最大重试次数
    proxy_next_upstream_tries 3;

    # 重试间隔
    proxy_next_upstream_timeout 0;
}
```

### 6.9 完整示例：多服务负载均衡

```nginx
http {
    upstream web_servers {
        least_conn;
        server web1:3000 weight=3 max_fails=3 fail_timeout=30s;
        server web2:3000 weight=3 max_fails=3 fail_timeout=30s;
        server web3:3000 weight=2 max_fails=5 fail_timeout=60s;
        keepalive 32;
    }

    upstream api_servers {
        ip_hash;
        server api1:4000;
        server api2:4000;
    }

    upstream static_servers {
        random two least_conn;
        server static1:8000;
        server static2:8000;
        server static3:8000 backup;
    }

    server {
        listen 80;
        server_name www.example.com;

        # Web 应用
        location / {
            proxy_pass http://web_servers;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_next_upstream error timeout http_500;
        }

        # API
        location /api/ {
            proxy_pass http://api_servers;
            proxy_set_header Host $host;
        }
    }

    server {
        listen 80;
        server_name static.example.com;

        location / {
            proxy_pass http://static_servers;
        }
    }
}
```

## 总结

Nginx 提供了多种负载均衡算法以适应不同的应用场景。轮询适用于通用场景，最少连接适用于请求处理时间不均的场景，IP Hash 适用于需要会话保持的场景。通过合理配置 `max_fails`、`fail_timeout` 和 `proxy_next_upstream`，可以在后端服务器发生故障时自动转移服务，实现高可用。

## 参考文献

见 [references.md](./references.md)