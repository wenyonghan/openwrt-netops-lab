# UPnP 关闭后 PCDN 仍可打洞：控制面与 fullcone 数据面要分开治理

> 时间：2026-10-25 23:36（依据：会话记录中的排查时间；nft/leases 现场回显未保留原始文件）
> 主机：main-gw / OpenWrt 24.10.8 ｜ 影响：PCDN 终端与全屋上行；UPnP 已关闭，PCDN 未限流 ｜ 状态：UPnP 已关闭并清链；PCDN 仍可通过 fullcone/IPv6 建立连接

UPnP 只是端口映射的控制面。把 LuCI 里的 UPnP 开关关掉，只能阻止新的映射协商，不能阻止已经建立的 PCDN 连接，也不能阻止 fullcone NAT 与 IPv6 直连打洞。现场在关闭 UPnP 后仍然看到 conntrack 条目增长与持续上行，这就是“控制面已关、数据面仍在”的典型表现。本文保留 2026-10-25 的 31 条 leases、84 条历史映射与 5 天后复核数据，用来区分“UPnP 没关干净”和“PCDN 根本不依赖 UPnP”。

## 现象

- LuCI 的 UPnP 页面只显示 9 行映射，但 leases 文件里有 31 条；两者口径不同，不能只看页面判断映射数量。
- 其中 `client-mobile-01` 一台设备占 15 条映射、14 个唯一端口；84 条历史映射由 50 条 live-*、15 条 vod*、17 条 tv-client-* 组成，全部为 UDP，没有 TCP，也没有管理端口。
- 关闭 LuCI 中三个 UPnP 相关开关后，nft 里仍能看到 19+19 条规则；需要显式 flush 才消失。
- 5 天后复核：UPnP 链为空、leases 为空、8567-8568 端口 0 条；但 conntrack 仍有 385 条，20 秒内字节计数增加 1,682,383。说明 PCDN 流量没有随 UPnP 关闭而停止。

## 排查与定位

### 先量化映射，不靠页面行数

排查意图是确认“9 行”是不是全部映射，以及哪些客户端在占用端口。

~~~sh
cat /var/run/miniupnpd.leases 2>/dev/null | wc -l
cat /var/run/miniupnpd.leases 2>/dev/null | awk '{print $1}' | sort | uniq -c | sort -nr | head
nft list ruleset | grep -c 'upnp'
~~~

leases 的 31 条与页面的 9 行不是同一口径；按客户端聚合后，`client-mobile-01` 的 15 条/14 个唯一端口最显眼。历史映射里 50 条 live-* 是直播类，15 条 vod* 是点播类，17 条 tv-client-* 是电视类；全部 UDP，没有 TCP 管理端口。

### 关闭 UPnP 后为什么还有 nft 规则

排查意图是确认开关是否真正落到 nft，以及旧规则是否残留。

~~~sh
uci show upnpd | grep -E 'enabled|enable_upnp|enable_natpmp'
nft list ruleset | grep -E 'upnp|8567|8568' | head
nft list chain inet fw4 input_wan
~~~

关闭三个开关后，upnpd 不再新增映射，但 nft 里仍有 19+19 条旧规则；这些规则需要 flush 或等 upnpd 重载才会消失。页面开关、upnpd 进程状态与 nft 规则是三层，不能只看一层。

### 用 conntrack 与字节计数确认数据面仍在

排查意图是区分“UPnP 关闭后没有新连接”与“PCDN 仍通过 fullcone/IPv6 保持流量”。

~~~sh
conntrack -L 2>/dev/null | wc -l
cat /proc/net/nf_conntrack 2>/dev/null | wc -l
nft list ruleset | grep -E '8567|8568'
sleep 20
cat /proc/net/nf_conntrack 2>/dev/null | wc -l
~~~

5 天后复核：UPnP 链为空、leases 为空、8567-8568 为 0 条；但 conntrack 仍有 385 条，20 秒字节计数增加 1,682,383。这个组合说明 UPnP 控制面已经关闭，PCDN 仍通过 fullcone NAT 或 IPv6 直连维持数据面。

### 检查 fullcone 与 IPv6

排查意图是确认 PCDN 不依赖 UPnP 的底层条件。

~~~sh
uci show firewall | grep -E 'fullcone|synflood'
ip -6 addr show br-lan
ip -6 route show default
~~~

fw4 的 fullcone=2 仍然开启；br-lan 同时有公网 IPv6。fullcone 允许外部主动发起连接，IPv6 则可能让终端直接拥有公网地址；两者都不需要 UPnP 协商。关闭 UPnP 只关闭了“请求映射”的通道。

## 根因机理

- UPnP 是控制面：终端通过 SSDP/IGD 请求路由器建立端口映射，upnpd 把映射写入 nft 与 leases；关掉 upnpd 后不再有新协商，但已有 conntrack 与已建立的 PCDN 连接不受影响。
- fullcone NAT 是数据面：即使没有 UPnP 映射，外部也可以向 fullcone 映射后的端口发起连接；PCDN 可以利用这一点维持双向流量。
- IPv6 直连是另一条数据面：终端拿到公网 IPv6 后，不再需要 NAT 映射；PCDN 可以直接与对端通信。
- 因此“UPnP 页面显示已关闭”不等于“PCDN 已停止”；要看 conntrack、接口字节计数与终端侧连接，而不是只看 UPnP 页面。

## 处理方案

| 方案 | 做法 | 代价 | 长期稳定性 | 结论 |
|---|---|---|---|---|
| 保持 UPnP 关闭 + fullcone 开启 | 清掉旧 nft 映射，保留 fullcone | PCDN 仍可打洞 | 现状，需终端侧限速 | 本次维持，但不算治理完成 |
| 关闭 fullcone | 把 fullcone 设为 0 | 游戏、WebRTC、部分 P2P 受影响 | 能减少打洞面 | 不选，副作用大 |
| 按 8567/8568 限速与并发上限 | 在 PCDN 主机或上游做 QoS | 需要终端配合 | 针对性强 | 计划未执行 |
| 关闭 IPv6 | 全屋禁用 IPv6 | 破坏双栈与部分服务 | 过度 | 不选 |

本次实际做的是：关闭 UPnP 三个开关，flush 旧 nft 映射，保留 fullcone 与 IPv6，观察 5 天。结果是 UPnP 控制面清空，但 PCDN 数据面仍在；所以状态写“UPnP 已关闭并清链；PCDN 未限流”，不写“PCDN 已解决”。

回滚：重新启用 upnpd 并 reload 防火墙，旧的 leases 不会自动恢复，需要终端重新协商；如果只是回滚 nft 规则，注意 upnpd 重载会重新生成链。回滚前先记录当前 conntrack 与端口，避免把“旧映射恢复”误当成“新映射”。

## 验证与复核

| 指标 | 关闭 UPnP 前 | 关闭并 flush 后 | 5 天后 |
|---|---|---|---|
| LuCI 页面 | 9 行 | 0 行 | 0 行 |
| leases | 31 条 | 0 条 | 0 条 |
| nft upnp 规则 | 19+19 条 | 0 条 | 0 条 |
| 8567-8568 | 有映射 | 0 条 | 0 条 |
| conntrack | 大量 | 385 条 | 385 条 |
| 20 秒字节增量 | 未记录 | 1,682,383 | 仍在增长 |

复核结论：UPnP 控制面已经关闭，但 conntrack 与字节计数证明 PCDN 仍活跃。这个结果不是“关闭失败”，而是“关闭的层面不对”；治理要下沉到 PCDN 终端或上游限速。

## 排除项与可复用经验

- 页面 9 行与 leases 31 条不是矛盾，而是 UI 分页/聚合与底层 leases 的口径差异；排查映射数量以 leases 与 nft 为准。
- 84 条历史映射全部 UDP，没有 TCP 与管理端口；这降低了“管理面被直接暴露”的担心，但不能证明没有数据面滥用。
- 关闭 UPnP 后 nft 仍有 19+19 条，是旧规则残留，不是开关失效；需要 flush 或重载。
- fullcone 不是 UPnP；关闭 UPnP 不会自动关闭 fullcone，反之亦然。
- 5 天后 8567-8568 为 0 条，说明端口映射确实清掉了；conntrack 与字节增长说明 PCDN 换了路径，不是“没有流量”。
- 可复用的一行诊断：同时看 leases 数量、nft 规则数量、conntrack 数量与 20 秒字节增量，四者一起才能判断控制面与数据面。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
