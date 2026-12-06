# openwrt-netops-lab

> **双路由 IPv4/IPv6 双栈边缘网络架构设计、OpenWrt 网络原理与 L1–L7 工程故障复盘库**

本仓库脱敏沉淀自真实长期运行的家庭双路由实验与生产网络（`main-gw` x86 OpenWrt 主网关 + `lan-bridge` ARM QWRT 旁路接入节点），聚焦**网络排障方法论、协议栈取证闭环与嵌入式 Linux 网关稳定性工程**。

- **完整架构设计**：[architecture.md](./architecture.md)（纯逻辑双栈地址规划、Split DNS、防火墙与控制面/数据面隔离设计）
- **排障复盘总索引**：[incidents/README.md](./incidents/README.md)（14 篇，覆盖 L1/L2 → L3/L4 → DNS/L7 → Linux 网关运维）
- **原理机制笔记**：[principles/README.md](./principles/README.md)（5 篇，涵盖 NAT 回流、IPv6 状态防火墙、长连接隧道、UPnP、WOL）

---

## 网络拓扑概览

![OpenWrt 双路由 IPv4/IPv6 双栈边缘网络拓扑](./topology/network-topology.svg)

---

## 核心排障复盘导览（按网络分层）

> 所有排障文档均采用「现象界定 → 控制变量排查与决定性命令行回显 → 根因机理 → 多方案权衡与回滚 → 复核与排除项」闭环结构。

| 网络分层 | 故障案例 | 核心排查手段与协议 / 内核机制 | 文档 |
|---|---|---|---|
| **L1 / L2 物理链路** | WOL 主机有线链路仅协商至 `10Mb/s` | `ethtool`、`swconfig`、PHY 自协商通告（排除 EEE 误判）、`carrier_changes` | [2026-11-12-wol-host-10mbps-link.md](./incidents/2026-11-12-wol-host-10mbps-link.md) |
| **L3 / L4 防火墙与 NAT** | UPnP 关闭后 PCDN 仍可持续打洞 | `nftables` 清链、`miniupnpd.leases` vs UI 口径差异、`conntrack` 与字节计数区分控制面/数据面 | [2026-10-25-upnp-pcdn-exposure.md](./incidents/2026-10-25-upnp-pcdn-exposure.md) |
| **L3 / L4 防火墙与 TCP** | 内网管理机访问反代被立即 TCP RST | 控制变量对比（IPv4 vs IPv6 ULA）、`curl -vk` 握手定位、IP 自动黑名单与白名单机制 | [2026-11-09-lucky-ip-blacklist.md](./incidents/2026-11-09-lucky-ip-blacklist.md) |
| **L3 / L4 Overlay 与 MTU** | Moonlight 跨 EasyTier 隧道串流突发连续丢帧 | 私网目标触发 `1392B` 大包与 TUN `1340` MTU 失配、注册表 `packetsize=1200` + 双栈裸 UDP `11010` 调优 | [2026-12-05-moonlight-easytier-mtu-fragmentation.md](./incidents/2026-12-05-moonlight-easytier-mtu-fragmentation.md) |
| **L3 / L4 Overlay 与 Mesh** | EasyTier 演进为按需 Mesh 及容器 DNS 平面解耦 | 网关兜底 + 外网 `lazy_p2p` 按需打洞、独立 `resolv.conf` 解耦 `dnsmasq`、漫游子网冲突治理 | [2026-12-06-easytier-on-demand-mesh-and-dns.md](./incidents/2026-12-06-easytier-on-demand-mesh-and-dns.md) |
| **DNS 服务发现** | 域名直查 `NXDOMAIN` 但客户端可建连 | 多递归 + 权威 NS + DoH 交叉验证、RFC 8482 `ANY` 限制、`_minecraft._tcp` SRV 双栈分流 | [2026-08-20-nxdomain-game-connectable.md](./incidents/2026-08-20-nxdomain-game-connectable.md) |
| **DNS 污染治理** | 上游 DNS 污染 `0.0.0.0`/`::` 致拉取失败 | `dnsmasq` `local=/.../` 拦截上游 AAAA 转发、UCI `hostrecord` 语法陷阱防全网断 DNS | [2026-11-09-github-raw-dns.md](./incidents/2026-11-09-github-raw-dns.md) |
| **L7 反向代理** | 反向代理后台白屏（首页 200 但不渲染） | `curl` 逐请求头二分定位、无头 Chrome `netlog`、Vite `crossorigin` 与 `Host`/`Origin` 同源校验 | [2026-09-14-lucky-reverse-proxy-blank-screen.md](./incidents/2026-09-14-lucky-reverse-proxy-blank-screen.md) |
| **L7 存储与文件系统** | WebDAV 上传失败并残留 0 字节空壳 | HTTP `OPTIONS`/`405` 定位后端、`df`/`findmnt`/`dd` 揭穿客户端口径失真与 `overlayfs` `ENOSPC` | [2026-09-14-webdav-upload-failure.md](./incidents/2026-09-14-webdav-upload-failure.md) |
| **Linux 网关进程生命周期** | 守护进程自更新后消失 | `ubus service list`、`md5sum` 排除下载失败、定位 `init.d` `pgrep -f` 误杀升级 worker | [2026-11-26-lucky-self-update-kill.md](./incidents/2026-11-26-lucky-self-update-kill.md) |
| **Linux 网关存储与挂载** | 关机卡在 Docker `overlay` `umount` | `/etc/rc.d/K*` 关机审计、`overlayfs` 卸载等待与断电恢复边界 | [2026-11-06-shutdown-umount-hang.md](./incidents/2026-11-06-shutdown-umount-hang.md) |
| **Linux 网关内存与磁盘** | 嵌入式低内存治理 & 备份自锁满盘 | `/proc/meminfo` `Shmem`/`tmpfs` 清理、轮转脚本「先清理后写入」重构、宿主机 `sqlite3 .backup` 修复与 `machine_id` 持久化 | [内存治理](./incidents/2026-11-30-memory-reduction.md) · [满盘自锁](./incidents/2026-11-12-disk-full.md) · [备份与持久化修复](./incidents/2026-11-08-easytier-persistence-and-backup.md) |

---

## OpenWrt 核心网络原理笔记（5 篇）

| 专题 | 核心对比与工程结论 | 文档 |
|---|---|---|
| **NAT 回流与 Split DNS** | 剖析三角路由与双重 NAT 损耗；以 `dnsmasq` 双栈泛解析 + ULA RA 实现内网零损耗直达 | [nat-hairpinning.md](./principles/nat-hairpinning.md) |
| **IPv6 状态防火墙与穿透** | 无 NAT 环境下 `conntrack` 入站默认阻断机制；对比 UDP Hole Punching、Overlay 与中继方案 | [stateful-firewall.md](./principles/stateful-firewall.md) |
| **长连接与长连接隧道** | Keep-Alive 心跳周期与 CGNAT/防火墙会话老化时间匹配原则，规避反向隧道假死 | [persistent-connection-and-tunnel.md](./principles/persistent-connection-and-tunnel.md) |
| **UPnP 与手动端口转发** | 明确 IGD 与手动 DNAT 在 `nftables` 层等效性，划定设备与端口 ACL 最小权限边界 | [upnp-vs-port-forwarding.md](./principles/upnp-vs-port-forwarding.md) |
| **WOL 端口转发与 ARP 老化** | 解释关机后 ARP 老化导致单播唤醒失败机理与 `.255`/静态邻居表方案（现网已演进为 Lucky 内置 WOL 网关代发） | [wol-wan-udp9-firewall.md](./principles/wol-wan-udp9-firewall.md) |

---

## 脱敏与工程规范说明

为确保开源安全且符合网络工程文档规范，本仓库对所有生产环境标识进行了标准化脱敏处理：
- **域名**：遵循 **RFC 2606**，统一替换为 `home.example.com`、`game.example.net`、`tunnel.example.net` 等保留示例域名。
- **公网 IP 与入口收敛**：IPv4 遵循 **RFC 5737**（`198.51.100.0/24`、`203.0.113.0/24`）；IPv6 GUA 动态前缀采用随机生成的 `240e:` `/60` 示例前缀（`240e:390:4a80:c100::/60`），不保留任何真实宽带公网地址；网关公网入口统一收敛于 Lucky `HTTPS (TCP 444)` / `QUIC (UDP 444)`。
- **内网 ULA / LLA 与硬件标识**：去除包含真实网卡 EUI-64 MAC 的 ULA 前缀，统一使用脱敏 ULA 前缀 `fd00:db8:100::/64`、链路本地 `fe80::/64` 与 **RFC 7042** 示例 MAC；真实管理/反代端口与私有容器业务已剥离。
