# NAT 回流（NAT Hairpinning）与 Split DNS 对比

> 更新：`2026-09-07 (+08:00)` ｜ 分类：`OpenWrt` ｜ 标签：`NAT, Split DNS, IPv6 ULA`

## 核心结论

NAT 回流（NAT Hairpinning，又称 NAT 环回或端口回流）通过在网关对“内网访问公网入口”的流量同时执行 DNAT 与 SNAT，消除内网直回导致的「三角路由」丢包问题，从而允许内网设备使用公网 IP 或域名访问同一内网中的服务器。然而，NAT 回流本质上属于补丁型兼容方案，会带来双重 NAT 性能开销与后端日志源 IP 失真；**在可控内网 DNS 的前提下，应首选 Split DNS（分流解析，内网直解内网 IPv4 与 IPv6 ULA）**，仅在无法部署内网 DNS 时才将 NAT 回流作为备选兜底。

## 原理与机制剖析

### 1. 概念与典型场景设定

NAT 回流描述的数据流向如同一只“发夹”：数据包从内部网络发出，到达 NAT 网关（防火墙/路由器）后，并非继续向公网转发，而是在网关内部完成地址转换后“拐弯”折返回同一个内部网络。

以典型的内网域名访问业务为例，设定拓扑参数如下：
- **内网服务器（`Server`）**：`192.168.1.10:80`
- **防火墙 / 路由器**：公网 IP `203.0.113.5`，内网接口 IP `192.168.1.1`，已配置端口映射将 `203.0.113.5:80` 转发至 `192.168.1.10:80`
- **内网主机（`PC`）**：`192.168.1.100`，通过域名 `www.example.com`（公网 DNS 解析为 `203.0.113.5`）访问内部服务

### 2. 未开启 NAT 回流：三角路由成因（4 步推演）

1. **PC 发起请求**：PC（`192.168.1.100`）访问公网地址 `203.0.113.5:80`，报文经默认网关发往防火墙：
   - `源 IP: 192.168.1.100` -> `目的 IP: 203.0.113.5`
2. **防火墙仅执行 DNAT**：防火墙匹配端口映射规则，将目的 IP 改写为服务器内网地址 `192.168.1.10`，但**未修改源 IP**：
   - `源 IP: 192.168.1.100` -> `目的 IP: 192.168.1.10`
3. **服务器二层直连回包**：服务器收到报文后，判断源 IP `192.168.1.100` 与自己处于同一内网网段，因此按直连路由将响应包**直接发给 PC，完全绕过防火墙**：
   - `源 IP: 192.168.1.10` -> `目的 IP: 192.168.1.100`
4. **PC 丢弃陌生响应包**：PC 协议栈等待的是来自 `203.0.113.5` 的回包，收到源 IP 为 `192.168.1.10` 的报文后因会话五元组不匹配而直接丢弃，最终连接超时失败。

**根本原因**：防火墙只做了目的地址转换（DNAT）而未做源地址转换（SNAT），导致请求路径（PC -> 防火墙 -> Server）与响应路径（Server -> PC）不对称，形成**三角路由（Triangle Routing）**。

### 3. 开启 NAT 回流：DNAT + SNAT 链路闭环（4 步推演）

开启 NAT 回流后，防火墙在执行 DNAT 的同时追加一步关键的 **SNAT**，强迫回程流量回到防火墙完成会话还原：

1. **PC 发起请求**：PC 照常访问公网入口 `203.0.113.5:80`：
   - `源 IP: 192.168.1.100` -> `目的 IP: 203.0.113.5`
2. **防火墙同时执行 DNAT + SNAT**：
   - **DNAT**：将目的 IP 从 `203.0.113.5` 改为服务器内网 IP `192.168.1.10`。
   - **SNAT**：将源 IP 从 PC 的 `192.168.1.100` 改为防火墙自身内网接口 IP `192.168.1.1`，并写入状态会话表。
   - 转发至服务器时的报文：`源 IP: 192.168.1.1` -> `目的 IP: 192.168.1.10`
3. **服务器回包给防火墙**：服务器看到请求来自网关 `192.168.1.1`，于是将响应发回防火墙：
   - `源 IP: 192.168.1.10` -> `目的 IP: 192.168.1.1`
4. **防火墙依据会话表双向还原并转发**：防火墙匹配先前记录的会话表，将目的 IP 还原为 `192.168.1.100`（反向 SNAT），同时将源 IP 还原为公网入口 `203.0.113.5`（反向 DNAT），再转回 PC：
   - `源 IP: 203.0.113.5` -> `目的 IP: 192.168.1.100`

PC 收到的响应源地址与原请求目的地址完全一致，通信链路实现闭环。

### 4. NAT 回流优缺点与 Split DNS 架构对比

NAT 回流虽然配置简单、无需改动 DNS 即可让内外网共用同一公网域名或 IP，但存在三类显著代价：
- **性能瓶颈**：所有内网互访流量都要绕行防火墙做双重 NAT（DNAT + SNAT），消耗网关 CPU 并增加转发延迟。
- **日志与审计失真**：后端服务器看到的客户端源 IP 全部变成网关内网 IP（如 `192.168.1.1`），无法追溯真实客户端（如 `192.168.1.100`），影响安全审计、限流与故障排查。
- **设备兼容性差异**：部分家用或简化固件路由器不提供或默认关闭 Hairpin NAT 开关。

相比之下，**Split DNS（分流解析）** 在内网 DNS 服务器直接将业务域名解析为服务器的内网 IP，使流量全程直达内网宿主机，根本不触及防火墙 NAT，在性能、可观测性与协议简洁度上全面占优：

| 对比维度 | NAT 回流（NAT Hairpinning） | Split DNS（IPv4 私有地址） | Split DNS（IPv6 ULA） |
|---|---|---|---|
| **典型地址** | 复用公网 IP（如 `203.0.113.5`） | `192.168.100.1` | `fd00:db8:100::1` |
| **转发路径** | 客户端 -> 网关（DNAT+SNAT）-> 服务器 | 内网二/三层直达，不经过 WAN NAT | 纯路由转发，天然无 NAT 开销 |
| **依赖前提** | 网关支持且开启回流规则 | 设备已配置正确内网 IP 与网关 DNS | **路由器须通过 RA 下发同前缀 ULA 路由** |
| **性能与日志** | 双重 NAT 损耗；日志全为网关 IP | 零 NAT 损耗；保留客户端真实内网 IP | 零 NAT 损耗；保留客户端真实 ULA |
| **回环问题** | 通过 SNAT 补丁兜底解决 | 从根源上回避三角路由 | **天然不存在**（无 NAT 即无回流） |
| **稳定性与定位** | 仅作无内网 DNS 时的兼容备选 | **首选方案** | **首选方案**（与 IPv4 双栈并存互不冲突） |

## 实战与验证

### 1. OpenWrt / iStoreOS 配置 Split DNS（dnsmasq 泛解析）

在 OpenWrt / iStoreOS 管理后台进入 **网络 → DHCP/DNS → 地址 (Addresses)**，填入泛域名解析规则使内网访问业务域名时同时下发内网 IPv4 与 IPv6 ULA 地址：

```text
/.home.example.com/192.168.100.1
/.home.example.com/fd00:db8:100::1
```

配置要点：
- **域名前缀加 `.`**：表示匹配该域名本身及其全部子域名（如 `home.example.com` 及任意前缀子域均生效）。
- **切勿添加 `*`**：直接以点开头即可，不要写成 `/*.home.example.com/...`。
- **双栈并存**：IPv4 与 IPv6 ULA 两条记录互不冲突，客户端将按自身双栈协议栈优先级自动择路。

对应的 UCI `/etc/config/dhcp` 持久化配置片段如下：

```sh
uci add_list dhcp.@dnsmasq[0].address='/.home.example.com/192.168.100.1'
uci add_list dhcp.@dnsmasq[0].address='/.home.example.com/fd00:db8:100::1'
uci commit dhcp
/etc/init.d/dnsmasq reload
```

若 Web UI 保存时因格式校验拦截报错，可将原始指令写入 **附加选项** 或通过 SSH 追加到 `/etc/dnsmasq.conf`：

```text
address=/.home.example.com/192.168.100.1
address=/.home.example.com/fd00:db8:100::1
```

### 2. Windows 客户端闭环验证

配置保存并生效后，在内网 Windows 客户端依次执行 DNS 解析、延迟测试与 HTTP 访问验证，确认流量未绕行公网且业务响应正常（以下为精简并加注的实测输出，域名与 ULA 前缀已脱敏）：

```powershell
# 1. 验证主域与随机子域均返回内网 IPv4 与 IPv6 ULA
PS> nslookup home.example.com
服务器:  OpenWrt.lan
Address:  192.168.100.1

名称:    home.example.com
Addresses:  fd00:db8:100::1                        # 内网 IPv6 ULA 地址
          192.168.100.1                            # 内网 IPv4 地址

PS> nslookup test-sub.home.example.com
服务器:  OpenWrt.lan
Address:  192.168.100.1

名称:    test-sub.home.example.com
Addresses:  fd00:db8:100::1                        # 泛解析对任意子域生效
          192.168.100.1

# 2. 验证内网直达延迟（1–2ms，证明未绕行公网）
PS> ping home.example.com
正在 Ping home.example.com [192.168.100.1] 具有 32 字节的数据:
来自 192.168.100.1 的回复: 字节=32 时间=2ms TTL=64
来自 192.168.100.1 的回复: 字节=32 时间=2ms TTL=64
来自 192.168.100.1 的回复: 字节=32 时间=1ms TTL=64
来自 192.168.100.1 的回复: 字节=32 时间=1ms TTL=64
Ping 统计: 已发送 = 4，已接收 = 4，丢失 = 0 (0% 丢失)，最短 = 1ms，最长 = 2ms，平均 = 1ms

# 3. 验证 Web 业务可达（PowerShell 中 curl 为 Invoke-WebRequest 别名，脚本中建议加 -UseBasicParsing）
PS> curl -v home.example.com
详细信息: GET with 0-byte payload
详细信息: received 664-byte response of content type text/html
StatusCode        : 200
StatusDescription : OK
RawContent        : HTTP/1.1 200 OK
                    Connection: keep-alive
                    Content-Length: 664
                    Content-Type: text/html
                    Date: Mon, 07 Sep 2026 10:54:19 GMT
Links             : {@{innerText=LuCI - Lua Configuration Interface; href=cgi-bin/luci/}}
```

**验证结论**：`nslookup` 精准返回 `192.168.100.1` 与 `fd00:db8:100::/64` 网段地址，`ping` 平均延迟稳定在 `1ms`（绝无公网绕行所需的数十毫秒延迟），HTTP 请求直接返回 `200 OK` 与本地 LuCI 管理页面，证明内外网统一域名下的内网直达链路已建立，且服务端可记录真实客户端内网 IP。

## 易错点与避坑

- **Web 界面校验报错切换写法**：部分固件版本在 LuCI 的“地址”输入框中对 `/域名/IP` 语法校验严格，保存失败时应改在 **附加选项** 或 `/etc/dnsmasq.conf` 中使用标准 `address=/.域名/IP` 格式。
- **IPv6 ULA 必须配合 RA 路由下发**：仅配置 DNS 解析到 ULA 地址远远不够，路由器必须已通过 **RA（路由通告）** 向内网终端通告同一 ULA 前缀（如 `fd00:db8:100::/64`）；可通过 Windows `ipconfig` 或 Linux `ifconfig` 确认客户端网卡已获取同前缀地址。
- **客户端 DNS 缓存延迟生效**：更新规则后若解析仍指向公网 IP，需手动刷新客户端缓存（Windows 执行 `ipconfig /flushdns`，Linux 执行 `sudo systemctl restart systemd-resolved`），并排查浏览器独立 DoH（DNS over HTTPS）是否绕过了本地 dnsmasq。
- **宿主机入站防火墙放行**：确保目标服务器（包括作为网关本机的路由器）在 LAN 区域放行业务端口（如 `80` / `443`）的入站流量，否则 DNS 解析正确仍会在 TCP 建连阶段超时。
