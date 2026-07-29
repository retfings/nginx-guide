# Nginx 完全指南：从入门到生产部署

## 书籍简介

本书是一本系统化的 Nginx 教程，从基础概念到生产环境部署，涵盖 Nginx 的核心功能模块。每个章节包含理论讲解、可运行代码示例和练习题。

## 目标读者

- 后端开发工程师
- 运维工程师
- DevOps 从业者
- 对反向代理和 Web 服务器感兴趣的技术人员

## 前置知识

- 基本的 Linux 命令行操作
- HTTP 协议基础（请求/响应模型、状态码、请求头）
- 网络基础概念（TCP/IP、DNS、端口）

## 目录结构

| 章节 | 标题 | 主题 |
|------|------|------|
| 第 1 章 | [Nginx 概述与安装](ch01-introduction/README.md) | 安装、架构、目录结构 |
| 第 2 章 | [基本配置与核心概念](ch02-basic-config/README.md) | 配置文件语法、上下文、变量 |
| 第 3 章 | [静态内容服务](ch03-static-content/README.md) | root/alias、索引、缓存控制 |
| 第 4 章 | [虚拟主机](ch04-virtual-hosts/README.md) | 基于名称/IP 的虚拟主机 |
| 第 5 章 | [反向代理](ch05-reverse-proxy/README.md) | proxy_pass、缓存、调优 |
| 第 6 章 | [负载均衡](ch06-load-balancing/README.md) | upstream、算法、健康检查 |
| 第 7 章 | [HTTPS 与 SSL/TLS](ch07-https-ssl/README.md) | 证书、HTTPS、HTTP/2 |
| 第 8 章 | [URL 重写与重定向](ch08-url-rewriting/README.md) | rewrite、if、return |
| 第 9 章 | [访问控制与安全](ch09-access-control/README.md) | 认证、限流、CORS |
| 第 10 章 | [日志与监控](ch10-logging-monitoring/README.md) | 日志格式、状态监控 |
| 第 11 章 | [性能优化](ch11-performance/README.md) | Gzip、缓存、连接优化 |
| 第 12 章 | [TCP/UDP 代理](ch12-stream-module/README.md) | Stream 模块、四层代理 |
| 第 13 章 | [FastCGI 与 WebSocket](ch13-fastcgi-websocket/README.md) | PHP-FPM、WebSocket、gRPC |
| 第 14 章 | [生产部署与最佳实践](ch14-production-deployment/README.md) | Docker、高可用、安全加固 |

## 如何使用本书

1. 按顺序阅读各章节，前置知识逐章递进
2. 每章的 `code/` 目录包含可运行的示例代码
3. 使用 Docker Compose 一键启动测试环境
4. 完成练习题巩固所学内容

## 全局参考文献

见 [references.md](./references.md)