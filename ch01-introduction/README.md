# 第 1 章：Nginx 概述与安装

**前置知识**：Linux 命令行基础、HTTP 协议基础

**主题**：Nginx 架构、安装方式、目录结构、命令行基础

**预计时间**：30 分钟

## 学习目标

学完本章后，你将能够：
- 理解 Nginx 的架构特点和适用场景
- 在 Linux 上完成 Nginx 的安装
- 了解 Nginx 的目录结构和关键文件
- 使用基本的 Nginx 命令进行启动、停止和重载

## 内容

### 1.1 什么是 Nginx

Nginx（发音为 "engine x"）是由 Igor Sysoev 于 2004 年首次公开发布的高性能 Web 服务器和反向代理服务器。它最初被设计用于解决 C10K 问题（同时处理 10,000 个并发连接），采用了事件驱动的异步非阻塞架构，使其在性能上显著优于传统的基于进程/线程的 Web 服务器。

根据 Netcraft 的网络服务器调查，Nginx 是目前互联网上最流行的 Web 服务器之一，被全球超过三分之一的网站使用。它同时也是 Docker Hub 上最受欢迎的镜像之一，并且是 Kubernetes Ingress Controller 的常用实现。

### 1.2 Nginx 核心特性

Nginx 提供以下核心功能：

**HTTP 服务器功能：**
- 提供静态文件和索引文件服务
- 反向代理（带缓存加速）
- 负载均衡和故障转移
- SSL/TLS 和 HTTPS 支持
- HTTP/2 和 HTTP/3 支持
- FastCGI、uWSGI、SCGI 和 gRPC 代理
- WebSocket 代理

**邮件代理服务器功能：**
- IMAP/POP3/SMTP 代理
- SSL/TLS 和 STARTTLS 支持
- 外部 HTTP 认证服务器集成

**TCP/UDP 代理服务器功能：**
- 通用的 TCP 和 UDP 代理
- TCP 的 SSL/TLS 和 SNI 支持
- 负载均衡和故障转移

**其他特性：**
- 模块化架构，支持动态模块加载
- 灵活的配置系统
- 热重载和热升级（无需中断服务）
- 访问控制和请求限流
- 丰富的日志功能

### 1.3 Nginx 架构

Nginx 采用 master-worker 多进程架构：

```
         +------------------+
         |   Master Process  |
         |  (root 用户运行)  |
         +--------+---------+
                  |
      +-----------+-----------+
      |           |           |
+-----+----+ +----+-----+ +----+-----+
| Worker 1 | | Worker 2 | | Worker N |
| (nobody) | | (nobody) | | (nobody) |
+----------+ +----------+ +----------+
```

**Master 进程：**
- 以 root 用户运行
- 负责读取配置、管理工作进程
- 处理信号（平滑重载、热升级等）
- 不直接处理客户端请求

**Worker 进程：**
- 以非特权用户（通常是 `nginx` 或 `nobody`）运行
- 实际处理客户端请求
- 使用事件驱动机制处理并发连接
- 数量通常等于 CPU 核心数

### 1.4 安装 Nginx

#### 方法一：使用包管理器安装（推荐）

**Ubuntu/Debian：**
```bash
# 更新包列表
sudo apt update

# 安装 Nginx
sudo apt install nginx -y

# 验证安装
nginx -v
```

**CentOS/RHEL/Fedora：**
```bash
# 安装 EPEL 仓库
sudo dnf install epel-release -y

# 安装 Nginx
sudo dnf install nginx -y

# 验证安装
nginx -v
```

#### 方法二：使用 Docker 安装

```bash
# 拉取官方镜像
docker pull nginx:latest

# 运行测试容器
docker run --name test-nginx -p 80:80 -d nginx:latest

# 验证运行
curl http://localhost:80

# 停止并删除容器
docker stop test-nginx && docker rm test-nginx
```

#### 方法三：从源码编译安装

```bash
# 安装编译依赖
sudo apt install build-essential libpcre3-dev libssl-dev zlib1g-dev -y

# 下载源码
wget https://nginx.org/download/nginx-1.26.0.tar.gz
tar -xzf nginx-1.26.0.tar.gz
cd nginx-1.26.0

# 配置编译选项
./configure \
    --prefix=/etc/nginx \
    --sbin-path=/usr/sbin/nginx \
    --modules-path=/usr/lib64/nginx/modules \
    --conf-path=/etc/nginx/nginx.conf \
    --error-log-path=/var/log/nginx/error.log \
    --http-log-path=/var/log/nginx/access.log \
    --pid-path=/var/run/nginx.pid \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_realip_module \
    --with-http_stub_status_module \
    --with-stream \
    --with-stream_ssl_module

# 编译并安装
make
sudo make install
```

### 1.5 Nginx 目录结构

安装完成后，Nginx 的典型目录结构如下：

| 路径 | 说明 |
|------|------|
| `/etc/nginx/` | 配置文件目录 |
| `/etc/nginx/nginx.conf` | 主配置文件 |
| `/etc/nginx/sites-available/` | 可用站点配置 |
| `/etc/nginx/sites-enabled/` | 已启用站点配置 |
| `/etc/nginx/conf.d/` | 其他配置片段 |
| `/usr/share/nginx/html/` | 默认网站根目录 |
| `/var/log/nginx/access.log` | 访问日志 |
| `/var/log/nginx/error.log` | 错误日志 |
| `/var/run/nginx.pid` | PID 文件 |
| `/etc/nginx/modules-available/` | 可用模块 |
| `/etc/nginx/modules-enabled/` | 已启用模块 |

### 1.6 基本命令

```bash
# 启动 Nginx
sudo systemctl start nginx

# 停止 Nginx
sudo systemctl stop nginx

# 重启 Nginx
sudo systemctl restart nginx

# 平滑重载配置（不中断服务）
sudo systemctl reload nginx
# 或
sudo nginx -s reload

# 检查配置语法
sudo nginx -t

# 查看 Nginx 版本
nginx -v
nginx -V    # 显示编译参数

# 查看运行状态
sudo systemctl status nginx
```

### 1.7 配置语法检查

每次修改配置文件后，都应该先检查语法是否正确：

```bash
# 检查所有配置文件语法
sudo nginx -t

# 输出示例（成功）：
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# 输出示例（失败）：
# nginx: [emerg] unknown directive "xyz" in /etc/nginx/nginx.conf:12
# nginx: configuration file /etc/nginx/nginx.conf test failed
```

### 1.8 验证安装

打开浏览器访问 `http://localhost`，如果看到 Nginx 的欢迎页面，则表示安装成功。或者使用命令行验证：

```bash
curl -I http://localhost
```

输出应包含 `HTTP/1.1 200 OK` 和 `Server: nginx/1.26.0` 等响应头。

## 总结

本章介绍了 Nginx 的概况、架构特点和安装方法。Nginx 采用 master-worker 多进程架构，通过事件驱动机制实现高性能并发处理。你可以通过包管理器、Docker 或源码编译三种方式安装 Nginx，其中包管理器方式最为简便。

## 参考文献

见 [references.md](./references.md)