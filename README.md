# Clash Mihomo 配置指南

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/CG-spring/clash-mihomo-config.svg?style=flat-square)](https://github.com/CG-spring/clash-mihomo-config/stargazers)

> Clash Mihomo 配置指南 - Clash.Meta/Mihomo 内核高级配置
> 
> 规则配置、脚本增强、性能优化

**中文** | **[English](README_EN.md)**

---

## 目录

- [Mihomo 简介](#mihomo-简介)
- [基础配置](#基础配置)
- [规则配置](#规则配置)
- [脚本增强](#脚本增强)
- [性能优化](#性能优化)

---

## Mihomo 简介

### 什么是 Mihomo？

Mihomo（原 Clash.Meta）是 Clash 内核的增强版本，支持：
- 更多协议（VLESS, Hysteria, TUIC）
- 规则脚本
- 子规则
- 更多 DNS 功能

### 与原版 Clash 对比

| 功能 | Clash Premium | Mihomo |
|------|---------------|--------|
| VLESS | ❌ | ✅ |
| Hysteria | ❌ | ✅ |
| TUIC | ❌ | ✅ |
| 规则脚本 | ❌ | ✅ |
| 子规则 | ❌ | ✅ |

---

## 基础配置

### 完整配置示例

```yaml
# 基础设置
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false
unified-delay: true
tcp-concurrent: true

# DNS 配置
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - '*.lan'
    - localhost.ptlogin2.qq.com
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query
  fallback:
    - https://1.1.1.1/dns-query
    - https://dns.google/dns-query
  fallback-filter:
    geoip: true
    geoip-code: CN

# 代理节点
proxies:
  - name: "节点1"
    type: vless
    server: server.com
    port: 443
    uuid: uuid-here
    network: ws
    tls: true
    ws-opts:
      path: /path

# 代理组
proxy-groups:
  - name: Proxy
    type: select
    proxies:
      - Auto
      - 节点1
      - DIRECT

  - name: Auto
    type: url-test
    url: http://www.gstatic.com/generate_204
    interval: 300
    proxies:
      - 节点1

# 规则
rules:
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

---

## 规则配置

### 规则集

```yaml
rule-providers:
  reject:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/reject.txt"
    path: ./ruleset/reject.yaml
    interval: 86400

  proxy:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/proxy.txt"
    path: ./ruleset/proxy.yaml
    interval: 86400

  direct:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/clash-rules@release/direct.txt"
    path: ./ruleset/direct.yaml
    interval: 86400
```

### 规则脚本

```yaml
script:
  shortcuts:
    quic: network == 'udp' and dst_port == 443

rules:
  - SCRIPT,quic,REJECT
```

---

## 脚本增强

### JavaScript 规则

```yaml
script:
  code: |
    def main(ctx, metadata):
      # 根据域名选择节点
      if metadata.host.endswith('.netflix.com'):
        return 'PROXY'
      if metadata.host.endswith('.baidu.com'):
        return 'DIRECT'
      return 'MATCH'

rules:
  - SCRIPT,main,Proxy
```

---

## 性能优化

### 连接优化

```yaml
# TCP 并发
tcp-concurrent: true

# 统一延迟测试
unified-delay: true

# 连接超时
dialer:
  timeout: 5s
  FallbackDelay: 300ms
```

### 内存优化

```yaml
# 限制内存使用
profile:
  store-selected: true
  store-fake-ip: true
```

---

## 推荐机场

| 机场 | 特点 | 价格 | 链接 |
|------|------|------|------|
| **ClashVIP** | 高性价比 | ¥15/月起 | [官网](https://clashvip.net) |
| **ClashHub** | 专线优化 | ¥20/月起 | [官网](https://clashhub.net) |
| **机场导航** | 多机场对比 | 免费 | [导航](https://nav.clashvip.net) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a>
</p>