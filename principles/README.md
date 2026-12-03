# OpenWrt 边缘网络原理笔记

> 收录 5 篇围绕边缘网关实战沉淀的核心网络机制剖析，覆盖 NAT、DNS、IPv6 状态防火墙、UPnP 安全边界与 ARP/WOL 二层唤醒。

| 专题 | 核心机制与协议 | 解决的工程问题 | 文档 |
|---|---|---|---|
| **NAT 回流与 Split DNS** | DNAT + SNAT、三角路由、`dnsmasq` 双栈泛解析、IPv6 ULA RA | 消除内网访问公网域名的三角路由与双重 NAT 损耗 | [nat-hairpinning.md](./nat-hairpinning.md) |
| **IPv6 状态防火墙与穿透** | Conntrack 五元组状态表、UDP Hole Punching、Overlay / Relay | 无入站放行下的双向直连条件与降级路径 | [stateful-firewall.md](./stateful-firewall.md) |
| **长连接与长连接隧道** | TCP Keep-Alive、心跳保活周期、反向出站隧道（FRP / Tunnel） | 规避 CGNAT / 防火墙会话老化假死 | [persistent-connection-and-tunnel.md](./persistent-connection-and-tunnel.md) |
| **UPnP 与手动端口转发** | IGD 控制面、nftables DNAT、`WAN -> LAN` 放行与 ACL 限制 | 划定控制面自动开洞的安全边界与端口隔离 | [upnp-vs-port-forwarding.md](./upnp-vs-port-forwarding.md) |
| **WOL 端口转发与 ARP 老化** | UDP 9 DNAT、ARP 老化清空、`br-lan` 广播与 `permanent` 邻居表 | 解决主机关机数分钟后外网唤醒失效（现网已演进为 Lucky 内置 WOL 网关代发） | [wol-wan-udp9-firewall.md](./wol-wan-udp9-firewall.md) |

- 返回总览：[../README.md](../README.md) ｜ 架构设计：[../architecture.md](../architecture.md)
