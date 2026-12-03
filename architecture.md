# 家庭双路由 IPv4/IPv6 双栈边缘网络架构设计说明

> 定位：纯逻辑网络架构与工程设计决策文档（真实公网域名、公网 IP、管理端口与主机暴露面已按 RFC 规范脱敏）。

## 核心架构定位

本实验与生产环境采用**「主网关（x86 OpenWrt）+ 旁路接入/存储边缘节点（ARM QWRT）」双路由双栈架构**，围绕家庭宽带环境下无固定公网 IPv4、动态 IPv6 前缀与多终端接入场景，解决以下四类核心网络工程问题：

1. **双栈地址与路由可达性**：在 PPPoE IPv4 NAT 与 IPv6 动态前缀下发（PD + SLAAC/ULA）并存环境下，保证内外网统一域名访问的低延迟与真实源地址可观测性。
2. **控制面与数据面安全隔离**：区分状态防火墙（`fw4` / `nftables`）、UPnP 控制面协商与 FullCone NAT / IPv6 直连数据面，落盘默认拒绝（Default Deny）与最小暴露原则。
3. **跨网段服务发现与远程运维**：通过 Split DNS、反向代理 Host 透传、Overlay 虚拟组网与外网 WOL 二层广播投递，替代高风险的端口裸奔与三角路由。
4. **嵌入式网关可观测与可靠性**：在资源受限的嵌入式/轻量级 Linux 宿主机上，围绕 `overlayfs` 容量隔离、`tmpfs` 内存边界、`procd`/`ubus` 进程生命周期与备份轮转建立闭环保障。

## 逻辑拓扑总览

```mermaid
flowchart LR
    ISP["ISP PPPoE 双栈接入<br/>IPv4 动态公网 + IPv6 /56 PD"] -->|"WAN (pppoe-wan)"| MainGW["main-gw 主网关<br/>x86 OpenWrt 24.10 / kernel 6.6"]

    subgraph GWPlane["核心网络与安全控制平面 (main-gw)"]
        FW["fw4 / nftables 状态防火墙<br/>WAN 入站默认 REJECT"]
        DNS["dnsmasq Split DNS<br/>RFC 1918 + ULA 双栈解析"]
        RP["统一 HTTPS 反向代理<br/>TLS 终结 / Host 透传 / IP 过滤"]
        Overlay["Overlay 组网节点<br/>EasyTier 加密隧道"]
    end

    MainGW --- GWPlane
    MainGW -->|"LAN 二/三层互联<br/>192.168.100.0/24 + fd00:db8:100::/64"| LanBridge["lan-bridge 旁路接入节点<br/>ARM QWRT / 交换接入 + 边缘存储"]

    LanBridge -->|"千兆/百兆有线交换口"| WiredClients["有线终端与 WOL 主机<br/>192.168.100.x"]
    LanBridge -->|"无线接入"| WirelessClients["无线与物联网终端"]
    MainGW -->|"UDP 9 广播 / 静态邻居表"| WiredClients
```

## 核心网络设计决策

### 1. 双栈地址规划与内网直连优化

| 网段 / 前缀类型 | 规划值（脱敏示例） | 作用与设计意图 | 对应原理文档 |
|---|---|---|---|
| **IPv4 内网管理段** | `192.168.100.0/24` | 主网关 `.1`、旁路节点 `.188`、管理终端与服务器固定分配，统一承接二层广播与本地服务 | [nat-hairpinning.md](./principles/nat-hairpinning.md) |
| **IPv6 ULA 稳定内网段** | `fd00:db8:100::/64`（RFC 4193） | 即使宽带重拨导致公网 IPv6 前缀变化，内网仍具备固定不变的 IPv6 地址平面供 Split DNS 与内部路由使用 | [nat-hairpinning.md](./principles/nat-hairpinning.md) |
| **IPv6 公网动态前缀** | `2001:db8:5f32:b600::/56`（RFC 3849） | 通过运营商 PPPoE PD 动态获取并下发至 LAN，用于公网直连业务与 P2P 端到端通信 | [stateful-firewall.md](./principles/stateful-firewall.md) |

### 2. Split DNS 替代 NAT 回流（NAT Hairpinning）

- **设计取舍**：内外网共用同一域名（`*.home.example.com`）时，若仅依赖网关的 NAT 回流（DNAT + SNAT），会导致内网互访流量绕行网关 CPU 且后端日志源 IP 全部失真为网关地址。
- **落地策略**：在主网关 `dnsmasq` 配置域名泛解析，内网终端查询 `*.home.example.com` 时直接返回 `192.168.100.1` 与 `fd00:db8:100::1`，同时依赖路由器 RA 向内网通告同前缀 ULA 路由，实现零 NAT 损耗且保留真实客户端源 IP 的二/三层直达。详见 [nat-hairpinning.md](./principles/nat-hairpinning.md)。

### 3. 控制面与数据面安全边界分层

- **状态防火墙默认拒绝**：IPv4 与 IPv6 的 WAN 入站均采用状态检测（`conntrack`），默认阻断外部主动发起的新建入站连接，仅放行内部主动出站会话的匹配回包（详见 [stateful-firewall.md](./principles/stateful-firewall.md)）。
- **UPnP 与手动端口映射隔离**：高风险核心管理面（SSH、网关后台、NAS）严格禁止 UPnP 自动开洞，仅限内网或经 Overlay 虚拟组网访问（详见 [upnp-vs-port-forwarding.md](./principles/upnp-vs-port-forwarding.md)）。
- **控制面不等于数据面**：关闭 UPnP（IGD）仅切断新映射请求的控制面；对于已经建立的 `conntrack` 会话、FullCone NAT 打洞以及公网 IPv6 直连数据面，必须结合 `nftables` 规则清理、会话计数与终端/上游限速做分层治理（详见 [2026-10-25-upnp-pcdn-exposure.md](./incidents/2026-10-25-upnp-pcdn-exposure.md)）。

### 4. 远程唤醒与反向代理透传规范

- **外网 WOL 抗 ARP 老化**：关机主机不再响应 ARP 广播，路由器 ARP 缓存老化后向单播 IP 转发 UDP `9` 魔术包会因无法封装二层帧而丢弃；工程上采用「转发至子网广播地址 `.255`」或「绑定 `permanent` 静态邻居表项」解决（详见 [wol-wan-udp9-firewall.md](./principles/wol-wan-udp9-firewall.md)）。
- **反向代理标准透传**：反向代理具有 `Origin` 同源校验的现代 Web 后台时，禁止随意开启「改写目标地址 `Host` 头」，避免 `Origin` 与 `Host` 失配引发全站资源 `403`（详见 [2026-09-14-lucky-reverse-proxy-blank-screen.md](./incidents/2026-09-14-lucky-reverse-proxy-blank-screen.md)）。

## 架构模块与故障复盘映射

| 架构模块 | 涉及协议 / 机制 | 沉淀的典型排障案例 |
|---|---|---|
| **L1/L2 物理与交换接入** | 以太网 PHY 自协商、EEE、交换芯片端口映射 | [WOL 主机链路协商降速至 10Mb/s 定位](./incidents/2026-11-12-wol-host-10mbps-link.md) |
| **L3/L4 状态防火墙与 NAT** | `fw4/nftables`、`conntrack`、FullCone NAT、TCP RST | [UPnP 关闭后 PCDN 仍可打洞治理](./incidents/2026-10-25-upnp-pcdn-exposure.md)、[IP 过滤误封引发 TCP RST 排查](./incidents/2026-11-09-lucky-ip-blacklist.md) |
| **DNS 与服务发现** | `dnsmasq`、SRV 回退、DoH 交叉校验、污染抑制 | [域名直查 NXDOMAIN 但服务可连（SRV 机制）](./incidents/2026-08-20-nxdomain-game-connectable.md)、[上游 DNS 污染拦截与 UCI 语法避坑](./incidents/2026-11-09-github-raw-dns.md) |
| **L7 反向代理与存储协议** | HTTP `Origin`/`Host` 校验、WebDAV `ENOSPC` 映射 | [反代后台白屏（Host 改写冲突）](./incidents/2026-09-14-lucky-reverse-proxy-blank-screen.md)、[WebDAV 0 字节残留（overlayfs 写满）](./incidents/2026-09-14-webdav-upload-failure.md) |
| **网关运行时与数据可靠性** | `procd`/`ubus`、Docker `overlay`、`tmpfs`、SQLite `.backup` | [关机卡在 overlay umount](./incidents/2026-11-06-shutdown-umount-hang.md)、[EasyTier 持久化与备份断裂](./incidents/2026-11-08-easytier-persistence-and-backup.md)、[备份自锁满盘](./incidents/2026-11-12-disk-full.md)、[init 误杀升级 worker](./incidents/2026-11-26-lucky-self-update-kill.md)、[嵌入式低内存治理](./incidents/2026-11-30-memory-reduction.md) |

- 返回总览：[./README.md](./README.md) ｜ 原理笔记：[./principles/README.md](./principles/README.md) ｜ 排障索引：[./incidents/README.md](./incidents/README.md)
