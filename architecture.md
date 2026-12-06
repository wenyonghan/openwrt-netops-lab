# 家庭双路由 IPv4/IPv6 双栈边缘网络架构设计说明

> 定位：纯逻辑网络架构与工程设计决策文档（真实公网域名、公网 IP、管理端口与主机暴露面已按 RFC 规范脱敏）。

## 核心架构定位

本实验与生产环境采用**「主网关（x86 OpenWrt）+ 旁路接入/存储边缘节点（ARM QWRT）」双路由双栈架构**，围绕家庭宽带环境下无固定公网 IPv4、动态 IPv6 前缀与多终端接入场景，解决以下四类核心网络工程问题：

1. **双栈地址与路由可达性**：在 PPPoE IPv4 NAT 与 IPv6 动态前缀下发（PD `/60` 下发 GUA + ULA + LLA）并存环境下，保证内外网统一域名访问的低延迟与真实源地址可观测性。
2. **控制面与数据面安全隔离**：区分状态防火墙（`fw4` / `nftables`）、UPnP 控制面协商与 FullCone NAT / IPv6 直连数据面，落盘默认拒绝（Default Deny）与最小暴露原则。
3. **跨网段服务发现与远程运维**：通过 Split DNS、**Lucky（[lucky666.cn](https://lucky666.cn/)）** 应用层网关（`HTTPS/QUIC 444` 反代透传与内置 WOL 唤醒）以及 EasyTier Overlay 虚拟组网，替代高风险的端口裸奔与三角路由。
4. **嵌入式网关可观测与可靠性**：在资源受限的嵌入式/轻量级 Linux 宿主机上，围绕 `overlayfs` 容量隔离、`tmpfs` 内存边界、`procd`/`ubus` 进程生命周期与备份轮转建立闭环保障。

## 逻辑拓扑总览

![OpenWrt 双路由 IPv4/IPv6 双栈边缘网络拓扑](./topology/network-topology.svg)

## 核心网络设计决策

### 1. 双栈地址规划与内网直连优化

| 网段 / 前缀类型 | 规划值（脱敏示例） | 作用与设计意图 | 对应原理文档 |
|---|---|---|---|
| **IPv4 内网管理段** | `192.168.100.0/24` | 主网关 `.1`、旁路节点 `.188`、管理终端与服务器固定分配，统一承接二层广播与本地服务 | [nat-hairpinning.md](./principles/nat-hairpinning.md) |
| **IPv6 GUA 公网动态前缀** | `240e:390:4a80:c100::/60`（随机脱敏示例） | 通过运营商 PPPoE PD 动态获取 `/60` 前缀并向 LAN 下发 `/64`（如 `main-gw` `::1`、`lan-bridge` `::188`），用于公网直连业务与端到端通信 | [stateful-firewall.md](./principles/stateful-firewall.md) |
| **IPv6 ULA 稳定内网段** | `fd00:db8:100::/64`（RFC 4193） | 即使宽带重拨导致公网 GUA 前缀变化，内网仍具备固定不变的 IPv6 地址平面供 Split DNS 与内部路由使用 | [nat-hairpinning.md](./principles/nat-hairpinning.md) |
| **IPv6 LLA 链路本地段** | `fe80::/64` | 二层链路接口自动生成（如 `fe80::1/64`），承担 NDP 邻居发现、RA 路由通告与内网本地下一跳 | [nat-hairpinning.md](./principles/nat-hairpinning.md) |

### 2. Split DNS 替代 NAT 回流（NAT Hairpinning）

- **设计取舍**：内外网共用同一域名（`*.home.example.com`）时，若仅依赖网关的 NAT 回流（DNAT + SNAT），会导致内网互访流量绕行网关 CPU 且后端日志源 IP 全部失真为网关地址。
- **落地策略**：在主网关 `dnsmasq` 配置域名泛解析，内网终端查询 `*.home.example.com` 时直接返回 `192.168.100.1` 与 `fd00:db8:100::1`，同时依赖路由器 RA 向内网通告同前缀 ULA 路由，实现零 NAT 损耗且保留真实客户端源 IP 的二/三层直达。详见 [nat-hairpinning.md](./principles/nat-hairpinning.md)。

### 3. 控制面与数据面安全边界分层

- **状态防火墙默认拒绝**：IPv4 与 IPv6 的 WAN 入站均采用状态检测（`conntrack`），默认阻断外部主动发起的新建入站连接；公网入站仅收敛放行 Lucky 统一监听端口 **`HTTPS (TCP 444)` 与 `QUIC (UDP 444)`**（不暴露 `443` 或外网 `UDP 9`），以及 EasyTier Overlay 组网双栈端口 **`UDP/TCP 11010`**（`wan -> 设备输入`，主力裸 UDP + TCP 兜底），其余内部主动出站会话仅放行匹配回包（详见 [stateful-firewall.md](./principles/stateful-firewall.md)）。
- **UPnP 与手动端口映射隔离**：高风险核心管理面（SSH、网关后台、NAS）严格禁止 UPnP 自动开洞，仅限内网或经 Overlay 虚拟组网访问（详见 [upnp-vs-port-forwarding.md](./principles/upnp-vs-port-forwarding.md)）。
- **控制面不等于数据面**：关闭 UPnP（IGD）仅切断新映射请求的控制面；对于已经建立的 `conntrack` 会话、FullCone NAT 打洞以及公网 IPv6 直连数据面，必须结合 `nftables` 规则清理、会话计数与终端/上游限速做分层治理（详见 [2026-10-25-upnp-pcdn-exposure.md](./incidents/2026-10-25-upnp-pcdn-exposure.md)）。

### 4. Lucky 应用层网关、内置 WOL 与反向代理透传规范

- **Lucky 内置 WOL（网关代发唤醒）**：现网已下线高风险的外网 UDP `9` 端口转发方案，统一通过主网关 `main-gw` 上的 **Lucky（[lucky666.cn](https://lucky666.cn/)）** 经 `HTTPS/QUIC 444` 认证入口触发其内置 WOL 功能，由网关直接在局域网代发二层魔术包唤醒主机；既避免在公网暴露 UDP `9`，也天然规避路由器 DNAT 转发场景下的 ARP 老化丢包问题（传统 UDP 9 端口转发与 ARP 老化机理保留于 [wol-wan-udp9-firewall.md](./principles/wol-wan-udp9-firewall.md)）。
- **反向代理标准透传**：**Lucky（[lucky666.cn](https://lucky666.cn/)）** 作为 `main-gw` 统一应用层网关对外承载 `HTTPS (TCP 444)` 与 `QUIC (UDP 444)`；反向代理具有 `Origin` 同源校验的现代 Web 后台时，禁止随意开启「改写目标地址 `Host` 头」，避免 `Origin` 与 `Host` 失配引发全站资源 `403`（详见 [2026-09-14-lucky-reverse-proxy-blank-screen.md](./incidents/2026-09-14-lucky-reverse-proxy-blank-screen.md)）。

## 架构模块与故障复盘映射

| 架构模块 | 涉及协议 / 机制 | 沉淀的典型排障案例 |
|---|---|---|
| **L1/L2 物理与交换接入** | 以太网 PHY 自协商、EEE、交换芯片端口映射 | [WOL 主机链路协商降速至 10Mb/s 定位](./incidents/2026-11-12-wol-host-10mbps-link.md) |
| **L3/L4 状态防火墙与 NAT** | `fw4/nftables`、`conntrack`、FullCone NAT、TCP RST、Overlay MTU | [UPnP 关闭后 PCDN 仍可打洞治理](./incidents/2026-10-25-upnp-pcdn-exposure.md)、[IP 过滤误封引发 TCP RST 排查](./incidents/2026-11-09-lucky-ip-blacklist.md)、[Moonlight 跨 EasyTier 隧道 MTU 分片调优](./incidents/2026-12-05-moonlight-easytier-mtu-fragmentation.md)、[EasyTier 按需 Mesh 与容器 DNS 解耦](./incidents/2026-12-06-easytier-on-demand-mesh-and-dns.md) |
| **DNS 与服务发现** | `dnsmasq`、SRV 回退、DoH 交叉校验、污染抑制 | [域名直查 NXDOMAIN 但服务可连（SRV 机制）](./incidents/2026-08-20-nxdomain-game-connectable.md)、[上游 DNS 污染拦截与 UCI 语法避坑](./incidents/2026-11-09-github-raw-dns.md) |
| **L7 反向代理与存储协议** | HTTP `Origin`/`Host` 校验、WebDAV `ENOSPC` 映射 | [反代后台白屏（Host 改写冲突）](./incidents/2026-09-14-lucky-reverse-proxy-blank-screen.md)、[WebDAV 0 字节残留（overlayfs 写满）](./incidents/2026-09-14-webdav-upload-failure.md) |
| **网关运行时与数据可靠性** | `procd`/`ubus`、Docker `overlay`、`tmpfs`、SQLite `.backup` | [关机卡在 overlay umount](./incidents/2026-11-06-shutdown-umount-hang.md)、[EasyTier 持久化与备份断裂](./incidents/2026-11-08-easytier-persistence-and-backup.md)、[备份自锁满盘](./incidents/2026-11-12-disk-full.md)、[init 误杀升级 worker](./incidents/2026-11-26-lucky-self-update-kill.md)、[嵌入式低内存治理](./incidents/2026-11-30-memory-reduction.md) |

- 返回总览：[./README.md](./README.md) ｜ 原理笔记：[./principles/README.md](./principles/README.md) ｜ 排障索引：[./incidents/README.md](./incidents/README.md)
