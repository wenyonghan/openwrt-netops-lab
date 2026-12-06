# 网络与基础设施排障复盘索引

> 收录 14 篇基于家庭双路由双栈生产环境沉淀的真实故障复盘，按 **L1/L2 物理与链路层 → L3/L4 防火墙/NAT 与传输层 → DNS 与 L7 应用/反代层 → Linux/嵌入式网关系统运维层** 分组编排。

## 1. L1/L2 物理与链路层

| 日期 (+08:00) | 故障现象与根因 | 关键工具 / 协议机制 | 状态 | 记录 |
|---|---|---|---|---|
| 2026-11-12 | WOL 主机链路只协商到 `10Mb/s`：对端只通告 `10baseT`，EEE 不是根因 | `ethtool`、`swconfig`、PHY 自协商、`carrier_changes` | 观察中 | [2026-11-12-wol-host-10mbps-link.md](./2026-11-12-wol-host-10mbps-link.md) |

## 2. L3/L4 防火墙、NAT 与传输层

| 日期 (+08:00) | 故障现象与根因 | 关键工具 / 协议机制 | 状态 | 记录 |
|---|---|---|---|---|
| 2026-10-25 | UPnP 关闭后 PCDN 仍可打洞：控制面与 fullcone 数据面需分开治理 | `nftables`、`conntrack`、`miniupnpd.leases`、FullCone NAT、IPv6 | 控制面已清，数据面待限速 | [2026-10-25-upnp-pcdn-exposure.md](./2026-10-25-upnp-pcdn-exposure.md) |
| 2026-11-09 | 安全防护误封内网管理机 IPv4：TCP 三次握手后立即收到 RST | `curl -vk`、TCP RST、IP 过滤全局黑名单与白名单机制 | 已解决 | [2026-11-09-lucky-ip-blacklist.md](./2026-11-09-lucky-ip-blacklist.md) |
| 2026-12-05 | Moonlight 跨 EasyTier 隧道串流突发连续丢帧：LAN 大包策略撞上 TUN `1340` MTU | `Moonlight` 日志、`et_tun0` MTU、注册表 `packetsize=1200`、双栈裸 UDP `11010` | 已解决 | [2026-12-05-moonlight-easytier-mtu-fragmentation.md](./2026-12-05-moonlight-easytier-mtu-fragmentation.md) |
| 2026-12-06 | EasyTier 从纯 C/S 演进为按需 Mesh（`lazy_p2p`）及宿主容器独立 DNS 解耦 | `lazy_p2p`、独立 `resolv.conf`、`et.db` `json_set`、STUN | 已解决 | [2026-12-06-easytier-on-demand-mesh-and-dns.md](./2026-12-06-easytier-on-demand-mesh-and-dns.md) |

## 3. DNS 与 L7 应用 / 反向代理层

| 日期 (+08:00) | 故障现象与根因 | 关键工具 / 协议机制 | 状态 | 记录 |
|---|---|---|---|---|
| 2026-08-20 | 4 个游戏域名直查 `NXDOMAIN` 但客户端可连：`_minecraft._tcp` SRV 解耦双栈 | `nslookup`、DoH、`SRV` 服务发现、IPv4/IPv6 双栈分流 | 已确认（非故障） | [2026-08-20-nxdomain-game-connectable.md](./2026-08-20-nxdomain-game-connectable.md) |
| 2026-09-14 | 反向代理管理后台白屏：`Host` 改写与 Vite `crossorigin` 同源 `Origin` 校验冲突 | `curl` 逐头二分、无头 Chrome `netlog`、`Origin` vs `Host` | 已解决 | [2026-09-14-lucky-reverse-proxy-blank-screen.md](./2026-09-14-lucky-reverse-proxy-blank-screen.md) |
| 2026-11-09 | `raw.githubusercontent.com` 被上游 DNS 污染导致拉取失败 | `dnsmasq`、`local=/.../`、UCI `hostrecord`、AAAA 污染抑制 | 已解决 | [2026-11-09-github-raw-dns.md](./2026-11-09-github-raw-dns.md) |
| 2026-09-14 | WebDAV 上传失败并残留 0 字节文件：后端路由器 `overlayfs` 写满触发 `ENOSPC` | `df`、`findmnt`、`dd`、WebDAV HTTP `405` 映射机制 | 已解决（50MB 另见遗留） | [2026-09-14-webdav-upload-failure.md](./2026-09-14-webdav-upload-failure.md) |

## 4. Linux 与嵌入式网关系统运维层

| 日期 (+08:00) | 故障现象与根因 | 关键工具 / 机制 | 状态 | 记录 |
|---|---|---|---|---|
| 2026-11-06 | 关机卡在 Docker `overlay` `umount`：等待窗口内断电导致 FAT/ext4 恢复 | `/etc/rc.d/K*`、关机审计日志、`overlayfs`、`dmesg` | 已定位加固 | [2026-11-06-shutdown-umount-hang.md](./2026-11-06-shutdown-umount-hang.md) |
| 2026-11-08 | EasyTier 配置与 `machine_id` 持久化落地，宿主机 `sqlite3-cli` 修复每日备份 | `docker inspect`、`sqlite3 .backup`、`pragma integrity_check`、`machine_id` | 已解决 | [2026-11-08-easytier-persistence-and-backup.md](./2026-11-08-easytier-persistence-and-backup.md) |
| 2026-11-12 | 数据盘写满导致配置保存失败：备份顺序「先写后清」自锁与悬空镜像堆积 | `df`、`docker system df`、`gzip -t`、轮转逻辑重构 | 已解决 | [2026-11-12-disk-full.md](./2026-11-12-disk-full.md) |
| 2026-11-26 | 守护进程自更新后消失：`init.d` `stop_service` 的 `pgrep -f` 误杀升级 worker | `ubus service list`、`jsonfilter`、`procd`、`md5sum` | 已修复 | [2026-11-26-lucky-self-update-kill.md](./2026-11-26-lucky-self-update-kill.md) |
| 2026-11-30 | 低内存嵌入式网关治理：清理 `/tmp` 垃圾使 `MemAvailable` 与 `Swap` 回落 | `/proc/meminfo`、`tmpfs`/`Shmem`、`ss -lntup` 对照 | 已缓解 | [2026-11-30-memory-reduction.md](./2026-11-30-memory-reduction.md) |

- 返回总览：[../README.md](../README.md) ｜ 架构设计：[../architecture.md](../architecture.md)
