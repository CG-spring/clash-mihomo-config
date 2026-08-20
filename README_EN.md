# Clash Mihomo Configuration Guide

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/CG-spring/clash-mihomo-config.svg?style=flat-square)](https://github.com/CG-spring/clash-mihomo-config/stargazers)

> Advanced configuration guide for Clash.Meta / Mihomo kernel
>
> Rule configuration, scripting enhancements, and performance tuning

**[中文](README.md)** | English

---

## Table of Contents

- [Overview](#overview)
- [Why Mihomo?](#why-mihomo)
- [Installation](#installation)
- [Basic Configuration](#basic-configuration)
- [Proxy Configuration](#proxy-configuration)
- [Rule System](#rule-system)
- [Rule Providers](#rule-providers)
- [Scripting Engine](#scripting-engine)
- [Performance Optimization](#performance-optimization)
- [DNS Configuration](#dns-configuration)
- [Troubleshooting](#troubleshooting)

---

## Overview

Mihomo (formerly known as Clash.Meta) is an enhanced fork of the original Clash Premium kernel, developed by MetaMirror. It extends Clash's capabilities with support for modern network protocols, a powerful JavaScript-based scripting engine, and more granular traffic routing control.

This repository provides a comprehensive, production-ready Mihomo configuration template with real-world rule sets, proxy profiles, DNS tuning, and performance optimizations — suitable for self-hosted proxies, home routers, or VPS deployments.

---

## Why Mihomo?

Mihomo addresses many limitations of the original Clash Premium and open-source alternatives. Below is a feature-by-feature comparison:

| Feature | Clash Premium | Original Clash | Mihomo |
|---------|--------------|---------------|--------|
| VLESS Protocol | ❌ | ❌ | ✅ |
| Hysteria 2 | ❌ | ❌ | ✅ |
| TUIC Protocol | ❌ | ❌ | ✅ |
| JavaScript Rules Script | ❌ | ❌ | ✅ |
| Sub-rules | ❌ | ❌ | ✅ |
| Enhanced DNS (fake-ip-filter) | ⚠️ Limited | ⚠️ Limited | ✅ Full |
| WebSocket Multiplexing | ❌ | ❌ | ✅ |
| Chain Proxy | ❌ | ✅ | ✅ |

Mihomo's rule scripting engine alone sets it apart — you can write JavaScript functions to inspect metadata (domain, destination IP, protocol, port) and return a routing decision dynamically. This makes complex routing scenarios possible that are impossible with static rule files.

---

## Installation

### Recommended Clash Clients

| Platform | Client | Link |
|----------|--------|------|
| Windows | Clash Verge | https://github.com/clash-verge-project/clash-verge |
| macOS | Clash Verge / ClashX Meta | https://github.com/clash-verge-project/clash-verge |
| Linux | Clash Meta (CLI) | https://github.com/MetaCubeX/Clash.Meta |
| Android | ClashMeta for Android | https://github.com/MetaCubeX/ClashMetaAndroid |
| iOS | Stash / Shadowrocket | App Store |
| Router | OpenClash / PassWall | OpenWrt packages |

### Installing Clash.Meta (Linux/macOS)

```bash
# Download the latest release from MetaCubeX
ARCH=$(uname -m)
case $ARCH in
  x86_64) ARCH_NAME="amd64" ;;
  aarch64) ARCH_NAME="arm64" ;;
  armv7l) ARCH_NAME="armv7" ;;
esac

VERSION=$(curl -s https://api.github.com/repos/MetaCubeX/Clash.Meta/releases/latest | grep tag_name | cut -d'"' -f4)
curl -L "https://github.com/MetaCubeX/Clash.Meta/releases/download/${VERSION}/Clash.Meta-linux-${ARCH_NAME}-${VERSION}.gz" | tar xz
chmod +x Clash.Meta
sudo mv Clash.Meta /usr/local/bin/

# Verify
Clash.Meta -v
```

### Docker Deployment

```bash
# Create config directory
mkdir -p ~/clash-config && cd ~/clash-config

# Run with Docker
docker run -d \
  --name=mihomo \
  --restart=always \
  -p 7890:7890 \
  -p 7891:7891 \
  -p 9090:9090 \
  -v $(pwd)/config.yaml:/root/.config/mihomo/config.yaml \
  metacubex/mihomo:latest
```

---

## Basic Configuration

Below is a complete, production-ready Mihomo configuration file. Copy and customize it with your own proxy nodes.

```yaml
# ==================== Basic Settings ====================
mixed-port: 7890          # HTTP/SOCKS5 combined port
allow-lan: false          # Only expose to localhost
mode: rule               # Routing mode: rule / global / direct
log-level: info          # silent / warning / info / debug
ipv6: false              # Disable IPv6 if you don't need it
unified-delay: true      # Normalize delays across all nodes
tcp-concurrent: true     # Enable TCP connection pooling
find-process-mode: strict # Match processes to rules strictly

# ==================== DNS Configuration ====================
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip          # fake-ip / redir-host
  fake-ip-range: 198.18.0.1/15   # RFC 6598 CGNAT space
  fake-ip-filter:
    - '*.lan'
    - '*.local'
    - 'localhost.ptlogin2.qq.com'
    - '+.srv.nintendo.net'
    - '+.stun.playstation.net'
  default-nameserver:            # Encrypted-only, no plaintext fallback leak
    - 223.5.5.5                  # Aliyun DNS
    - 119.29.29.29              # DNSPod DNS
  nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query
  fallback:
    - https://1.1.1.1/dns-query
    - https://dns.google/dns-query
  fallback-filter:
    geoip: true
    geoip-code: CN
    ipcidr:
      - 240.0.0.0/4
    domain:
      - +.google.com
      - +.googleapis.com
      - +.gstatic.com
      - +.youtube.com

# ==================== Proxy Nodes ====================
proxies:
  # --- VLESS + WebSocket ---
  - name: "VPS-Primary"
    type: vless
    server: your-vps.domain.com
    port: 443
    uuid: YOUR-UUID-HERE
    network: ws
    tls: true
    udp: true
    flow: ""
    ws-opts:
      path: /vless
      headers:
        Host: your-vps.domain.com
    client-fingerprint: chrome

  # --- VLESS + gRPC ---
  - name: "VPS-Backup"
    type: vless
    server: backup-vps.domain.com
    port: 443
    uuid: YOUR-UUID-HERE
    network: grpc
    tls: true
    udp: true
    grpc-opts:
      grpc-service-name: "grpc"
    client-fingerprint: chrome

  # --- Hysteria 2 ---
  - name: "Hysteria-HK"
    type: hysteria2
    server: hysteria.example.com
    port: 443
    password: YOUR-HYSTERIA2-PASSWORD
    sni: hysteria.example.com
    skip-cert-verify: false
    upload: 100
    download: 200

  # --- TUIC ---
  - name: "TUIC-JP"
    type: tuic
    server: tuic.example.com
    port: 443
    uuid: YOUR-UUID
    password: YOUR-TOKEN
    sni: tuic.example.com
    disable-sni: false
    congestion-controller: bbr
    udp-relay-mode: native

  # --- Shadowsocks (AEAD) ---
  - name: "SS-USA"
    type: ss
    server: ss.example.com
    port: 8388
    cipher: aes-256-gcm
    password: YOUR-SS-PASSWORD

# ==================== Proxy Groups ====================
proxy-groups:
  # Auto-select the fastest available node
  - name: Auto
    type: url-test
    proxies:
      - VPS-Primary
      - VPS-Backup
      - Hysteria-HK
      - TUIC-JP
    url: http://www.gstatic.com/generate_204
    interval: 300
    tolerance: 50
    lazy: true               # Only test when needed

  # Manual node selection
  - name: Proxy
    type: select
    proxies:
      - Auto
      - VPS-Primary
      - VPS-Backup
      - Hysteria-HK
      - TUIC-JP
      - DIRECT

  # Streaming services
  - name: Streaming
    type: select
    proxies:
      - VPS-Primary
      - Hysteria-HK
      - DIRECT

  # Gaming / low latency
  - name: Gaming
    type: select
    proxies:
      - TUIC-JP
      - VPS-Primary
      - DIRECT

  # Domestic services bypass
  - name: Domestic
    type: select
    proxies:
      - DIRECT

  # Fallback chain
  - name: Fallback
    type: fallback
    proxies:
      - VPS-Primary
      - VPS-Backup
      - Hysteria-HK
    url: http://www.gstatic.com/generate_204
    interval: 300

# ==================== Rule Providers ====================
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

  cn:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/Loyalsoldier/geoip@release/CN-country.mmdb"
    path: ./ruleset/cn.yaml
    interval: 86400

# ==================== Routing Rules ====================
rules:
  # ── Script rules (must come before other rules) ──
  - SCRIPT,quic-check,REJECT

  # ── Domestic traffic ──
  - RULE-SET,direct,Domestic
  - GEOIP,cn,Domestic
  - DOMAIN-SUFFIX,gov.cn,Domestic
  - DOMAIN-SUFFIX,baidu.com,Domestic
  - DOMAIN-SUFFIX,qq.com,Domestic
  - DOMAIN-SUFFIX,taobao.com,Domestic
  - DOMAIN-SUFFIX,jd.com,Domestic
  - DOMAIN-SUFFIX,alipay.com,Domestic
  - DOMAIN-SUFFIX,aliyun.com,Domestic
  - DOMAIN-SUFFIX,tencent.com,Domestic

  # ── Ad blocking ──
  - RULE-SET,reject,REJECT

  # ── Streaming services ──
  - DOMAIN-SUFFIX,netflix.com,Streaming
  - DOMAIN-SUFFIX,nflxvideo.net,Streaming
  - DOMAIN-SUFFIX,netflix.net,Streaming
  - DOMAIN-SUFFIX,primevideo.com,Streaming
  - DOMAIN-SUFFIX,hulu.com,Streaming
  - DOMAIN-SUFFIX,disneyplus.com,Streaming
  - DOMAIN-SUFFIX,disney.net,Streaming
  - DOMAIN-SUFFIX,hbogo.com,Streaming
  - DOMAIN-SUFFIX,hbo.com,Streaming
  - DOMAIN-SUFFIX,youtube.com,Proxy
  - DOMAIN-SUFFIX,googlevideo.com,Proxy
  - DOMAIN-SUFFIX,twitch.tv,Proxy
  - DOMAIN-SUFFIX,spotify.com,Proxy

  # ── Software updates ──
  - DOMAIN-KEYWORD,update,DIRECT
  - DOMAIN-KEYWORD,apple,DIRECT

  # ── General proxy ──
  - RULE-SET,proxy,Proxy

  # ── Catch-all ──
  - MATCH,Proxy
```

---

## Proxy Configuration

### VLESS + WebSocket (Recommended)

VLESS over WebSocket is currently the most popular protocol choice for self-hosted VPS nodes due to its excellent anti-blocking characteristics and zero overhead on the server side (no local encryption — TLS terminates at your VPS).

```yaml
proxies:
  - name: "My-VLESS-WS"
    type: vless
    server: vps.example.com
    port: 443
    uuid: YOUR-UUID           # Generate with: uuidgen
    network: ws              # WebSocket transport
    tls: true                # TLS is mandatory
    udp: true                # Enable UDP (required for gaming/VoIP)
    ws-opts:
      path: /vless-ws        # Must match server config
      headers:
        Host: vps.example.com # Must match server TLS cert
    client-fingerprint: chrome  # Mirror browser TLS fingerprint
```

### Hysteria 2

Hysteria 2 uses QUIC and can achieve exceptional throughput even on congested networks. Ideal for users who need maximum speed over reliability.

```yaml
proxies:
  - name: "Hysteria-2-Node"
    type: hysteria2
    server: hy2.example.com
    port: 443
    password: your-password        # Set by server admin
    sni: hy2.example.com           # Server hostname
    skip-cert-verify: false        # Keep false in production
    upload: 50                     # Max upload Mbps (bypass restriction)
    download: 200                   # Max download Mbps
```

### TUIC Protocol

TUIC is a modern QUIC-based protocol optimized for low-latency scenarios. Excellent for gaming and real-time applications.

```yaml
proxies:
  - name: "TUIC-Node"
    type: tuic
    server: tuic.example.com
    port: 443
    uuid: YOUR-UUID
    password: YOUR-TOKEN           # UUID serves as token
    sni: tuic.example.com
    disable-sni: false
    congestion-controller: bbr     # bbr / cubic / reno
    udp-relay-mode: native         # native / quic
```

---

## Rule System

Mihomo supports multiple rule types. Understanding their precedence is critical:

### Rule Types

| Type | Example | Priority |
|------|---------|----------|
| DOMAIN | `DOMAIN,example.com,Proxy` | Highest |
| DOMAIN-SUFFIX | `DOMAIN-SUFFIX,google.com,Proxy` | High |
| DOMAIN-KEYWORD | `DOMAIN-KEYWORD,google,Proxy` | Medium-High |
| PROCESS-NAME | `PROCESS-NAME,chrome.exe,Proxy` | Medium |
| RULE-SET | `RULE-SET,proxy,Proxy` | Medium |
| GEOIP | `GEOIP,US,Proxy` | Low |
| IP-CIDR | `IP-CIDR,10.0.0.0/8,DIRECT` | Low |
| MATCH | `MATCH,Proxy` | Lowest (catch-all) |

**Important**: Rules are evaluated top-to-bottom. Place more specific rules before general ones.

### Using Rule Sets

Rule providers download and cache remote rule files. They must be declared under `rule-providers` before use:

```yaml
rule-providers:
  my-custom-rules:
    type: http
    behavior: domain       # domain / ipcidr / classical
    url: "https://your-rules-url/rules.yaml"
    path: ./ruleset/custom.yaml
    interval: 86400       # Refresh every 24 hours
```

---

## Scripting Engine

Mihomo's JavaScript scripting engine is one of its most powerful features. Scripts are executed per-request and can return a proxy name, DIRECT, or REJECT.

### Basic Script Syntax

```yaml
script:
  code: |
    def main(ctx, metadata):
      # ctx: Clash context with full request info
      # metadata: request metadata object

      domain = metadata.host
      dst_ip = metadata.ip
      dst_port = metadata.dst_port
      inbound_tag = metadata.inbound_tag
      network = metadata.network

      # Netflix routing
      if domain.endswith('.netflix.com') or domain.endswith('.nflxvideo.net'):
        return 'Streaming'

      # Google services
      if 'google' in domain or 'youtube' in domain:
        return 'Proxy'

      # China mainland domains
      if domain.endswith('.cn') or domain.endswith('.baidu.com'):
        return 'Domestic'

      # QUIC detection (UDP/443 = likely QUIC)
      if network == 'udp' and dst_port == 443:
        return 'REJECT'   # Block QUIC, force TCP

      # Default fallback
      return 'Proxy'

rules:
  - SCRIPT,main,Proxy
```

### Advanced: Load Balancing with Scripts

```yaml
script:
  code: |
    import { abs, JSON } from 'core:core'

    // Track request counts per node for simple load balancing
    const counters = {}

    def main(ctx, metadata):
      domain = metadata.host

      // Netflix gets Streaming group
      if domain.endswith('.netflix.com'):
        return 'Streaming'

      // Everything else round-robins through Proxy group
      return 'Proxy'
```

---

## Performance Optimization

### Connection Settings

```yaml
# Enable TCP connection reuse (keep-alive)
tcp-concurrent: true

# Normalize delays so faster nodes don't get starved
unified-delay: true

# Reduce DNS lookups
sniff: true
sniff:
  dosing: false
  override-destination: true

# Tune timeouts
dialer:
  timeout: 5s
  fallback-delay: 300ms

# Profile caching
profile:
  store-selected: true       # Remember last selected node
  store-fake-ip: true        # Cache fake-ip mappings
  store-geosite: true        # Cache GeoSite data
```

### Memory Optimization

```yaml
# Limit GeoIP database
geox-url:
  geoip: "https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geoip.metadb"
  geosite: "https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@release/geosite.metadb"

# Keep only needed rule sets; remove unused ones
# This reduces memory footprint significantly
```

### Latency Testing Optimization

```yaml
# In proxy-groups:
proxy-groups:
  - name: Auto
    type: url-test
    url: http://www.gstatic.com/generate_204  # Google's reliable endpoint
    interval: 300     # 5 min — don't test too frequently
    tolerance: 50      # Don't switch for <50ms differences
    lazy: true        # Only test when a request needs the group
```

---

## DNS Configuration

### Fake-IP Mode (Recommended)

Fake-IP assigns a fake IP address to every DNS query. Subsequent traffic to that IP is recognized and decrypted automatically. This eliminates DNS lookups for every connection.

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/15      # RFC 6598 CGNAT space (safe to use)
  fake-ip-filter:                   # Exclude these domains from fake-ip
    - '*.lan'
    - '*.local'
    - '+.srv.nintendo.net'
    - '+.stun.playstation.net'
```

### Redir-Host Mode (Strict)

Use this when you need the real IP visible to the destination (e.g., for some CDN configurations):

```yaml
dns:
  enable: true
  enhanced-mode: redir-host
  default-nameserver:
    - 223.5.5.5
  nameserver:
    - https://dns.alidns.com/dns-query
  supplemental-position: 1000
  immutable: false
```

---

## Troubleshooting

### Issue: All traffic times out

1. Check if your proxy node is online: `curl -x http://localhost:7890 https://www.google.com`
2. Verify UUID and port in your config match the server settings
3. Enable `log-level: debug` and check logs for TLS errors
4. Ensure your VPS firewall allows outbound on the configured port

### Issue: DNS resolution fails

1. Verify DNS servers are reachable: `curl https://dns.alidns.com/dns-query`
2. Check `fake-ip-filter` includes your local network domains
3. Try switching from `fake-ip` to `redir-host` mode temporarily

### Issue: Speed is slow despite good latency

1. Switch from VLESS to Hysteria 2 or TUIC for high-throughput scenarios
2. Enable `tcp-concurrent: true` in config
3. Check if your ISP is throttling — try a different protocol
4. Use `unified-delay: true` to prevent slow nodes from being selected

### Issue: GeoIP rules not working

1. Ensure GeoIP database is downloaded: `ls ~/.config/mihomo/GeoIP.dat`
2. If using rule-providers with `behavior: ipcidr`, download the MMDB format:
   ```yaml
   geoip:
     type: http
     behavior: ipcidr
     url: "https://cdn.jsdelivr.net/gh/SagerNet/sing-geoip@release/geoip.db"
     path: ./geoip.db
     interval: 86400
   ```

### Issue: QUIC traffic not being blocked

Add this script rule to block QUIC (forces HTTPS/TCP):

```yaml
script:
  shortcuts:
    quic: network == 'udp' and dst_port == 443

rules:
  - SCRIPT,quic,REJECT
```

---

## Recommended Services

| Service | Type | Price | Link |
|---------|------|-------|------|
| **ClashVIP** | VPS / Proxy | $2.5/mo | [Website](https://clashvip.net) |
| **ClashHub** | VPS / Proxy | $3.5/mo | [Website](https://clashhub.net) |
| **VPSVIP** | VPS Reviews | Free | [Navigation](https://nav.clashvip.net) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://clashvip.net">ClashVIP</a> |
  <a href="https://clashhub.net">ClashHub</a>
</p>
