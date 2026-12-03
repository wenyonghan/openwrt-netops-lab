# 域名直查 `NXDOMAIN` 但游戏可连（MC `_minecraft._tcp` SRV 机制）

> 时间：`2026-08-20 16:03 (+08:00)`（依据：原归档记录时间）
> 主机：OpenWrt + Win11（MC `26.2-Fabric 0.19.3`） ｜ 影响：4 个游戏域名直查 `NXDOMAIN`，但游戏正常进服 ｜ 状态：`已确认（非故障）`

## 现象

公告将 Minecraft 服务器（主服 + 镜像服，IPv4 / IPv6 双栈）地址统一更换为以下 4 个新域名，并承诺「本次更换之后不会再进行更换」：

| 用途 | 游戏内填写域名 |
|---|---|
| 主服 IPv6 | `ipv6.game.example.net` |
| 主服 IPv4 | `ipv4.game.example.net` |
| 镜像服 IPv6 | `ipv6m.game.example.net` |
| 镜像服 IPv4 | `ipv4m.game.example.net` |

更换地址后，使用 `nslookup` 及在线 DNS 查询工具检测这 4 个域名时全部返回 `NXDOMAIN`；但在停止旧自建 FRP（`frpc`）、排除本机 hosts 与自定义 DNS 干扰后，Minecraft `26.2-Fabric 0.19.3` 客户端依然可以正常连接并进入服务器。

**核心结论**：这不是 DNS 故障或劫持，而是标准的 **Minecraft SRV 服务发现架构设计**。4 个面向玩家的子域刻意不配置 `A`、`AAAA` 或 `CNAME` 记录（因此常规域名查询必然返回 `NXDOMAIN`），而是通过 `_minecraft._tcp.<域名>` 的 SRV 记录将 MC `1.20.2+` 客户端路由至实际入口；游戏内直连成功与命令行直查 `NXDOMAIN` 同时成立，互不矛盾。

## 排查与定位

### 1. 多解析器与权威节点交叉排查，排除缓存、污染与本地 DNS 覆写

当终端命令行查不到域名解析结果、但应用程序却能正常建连时，首要怀疑对象通常是本地 DNS 覆写（如本机 hosts 残留或路由器 `dnsmasq` 静态记录）、递归解析器缓存过期或公共 DNS 污染。为此，需要先查询根域权威名称服务器（NS）与 SOA 版本，再对 4 个子域的 `A` / `AAAA` 记录执行「权威直查 + 多公共递归 + 独立 DoH」交叉比对。

```sh
# 1. 查询权威 NS 与区域 SOA 版本
nslookup -type=NS game.example.net 8.8.8.8
nslookup -type=SOA game.example.net ns1.dns-provider.example.net

# 2. 直查权威节点的本体记录（A / AAAA）
nslookup ipv6.game.example.net ns1.dns-provider.example.net
nslookup -type=AAAA ipv6.game.example.net ns1.dns-provider.example.net

# 3. 多公共递归解析器交叉验证（排除缓存与污染）
for r in 223.5.5.5 119.29.29.29 8.8.8.8 1.1.1.1 114.114.114.114; do
  nslookup ipv6.game.example.net "$r"
done

# 4. 阿里 DoH 独立路径校验（观察 Status 字段）
curl -s "https://dns.alidns.com/resolve?name=ipv6.game.example.net&type=AAAA"
```

实测采集到的域名基础信息与各节点返回结果如下：

| 检查维度 | 实测对象 / 节点 | 返回结果与细节 |
|---|---|---|
| 权威 NS | `ns1.dns-provider.example.net` / `ns2.dns-provider.example.net`（云解析权威节点） | 4 个子域直查 `A`/`AAAA` 均返回 `NXDOMAIN` |
| Zone Serial | 云解析多权威节点 | 共存在 `2026011209` / `2026052809` / `2026060413` 三个版本，但 SRV 记录全节点一致 |
| 根域与 `www` | `game.example.net` / `www.game.example.net` | 仅存在 `AAAA` 记录（无 `A`），指向宽带动态前缀 `2001:db8:5f32:b600::/56` |
| 公共递归 DNS | `223.5.5.5`、`119.29.29.29`、`8.8.8.8`、`1.1.1.1`、`114.114.114.114`、`180.76.76.76`（百度）、`198.51.100.53`（本地运营商递归 DNS 示例） | 全部返回 `NXDOMAIN` |
| DoH 与本地网关 | 阿里 DoH（`dns.alidns.com`）、路由器 `dnsmasq`（`192.168.100.1`） | DoH 返回 `Status: 3`（即 `NXDOMAIN`），`dnsmasq` 返回 `NXDOMAIN` |

**推论**：权威服务器与 9 组不同路径的递归 / DoH 解析器完全一致地返回 `NXDOMAIN`，排除了缓存脏数据、DNS 污染及本地 DNS 覆写干扰，证明这 4 个子域确实没有任何 `A`、`AAAA` 或 `CNAME` 记录。

### 2. 定向查询 `_minecraft._tcp` SRV 记录，定位真实入口映射

在确认子域本体无记录后，需要排查游戏客户端是否通过服务定位记录（SRV）获取目标主机与端口。需要注意权威 DNS 对 `nslookup -type=ANY` 遵循 RFC 8482 策略拒绝枚举（仅返回 `HINFO CPU = RFC8482`），无法靠 `ANY` 一把拉全记录，必须按 Minecraft 协议规范显式指定 `-type=SRV` 与 `_minecraft._tcp.<域名>` 前缀查询。

```sh
# 查 MC SRV 记录（直查权威节点与 DoH）
nslookup -type=SRV _minecraft._tcp.ipv6.game.example.net ns1.dns-provider.example.net
nslookup -type=SRV _minecraft._tcp.ipv4.game.example.net ns1.dns-provider.example.net
curl -s "https://dns.alidns.com/resolve?name=_minecraft._tcp.ipv6.game.example.net&type=SRV"
```

针对 `_minecraft._tcp.ipv4.game.example.net` 的权威节点返回如下：

```text
_minecraft._tcp.ipv4.game.example.net  SRV service location:
      priority  = 0
      weight    = 5
      port      = 33815
      svr hostname = tunnel.example.net
```

逐一核对全部 4 个游戏子域，均存在完整的 `_minecraft._tcp` SRV 记录（统一配置 `priority = 0, weight = 5`），具体映射关系如下表：

| 游戏内地址 | SRV 目标（`_minecraft._tcp.<地址>`） | 最终解析入口 |
|---|---|---|
| `ipv6.game.example.net`（v6 主服） | `www.game.example.net` : `25565` | `2001:db8:5f32:b600::10`（远端宽带 IPv6 直连） |
| `ipv6m.game.example.net`（v6 镜像） | `www.game.example.net` : `25564` | 同上远端 IPv6，不同监听端口 |
| `ipv4.game.example.net`（v4 主服） | `tunnel.example.net` : `33815` | `198.51.100.95`（FRP 公网隧道节点示例） |
| `ipv4m.game.example.net`（v4 镜像） | `tunnel.example.net` : `62023` | `tunnel.example.net`（FRP 公网隧道） |

**推论**：4 个新域名全部通过 `_minecraft._tcp` SRV 记录分别导向远端直连 IPv6（`www.game.example.net`）与 FRP IPv4 隧道（`tunnel.example.net`），至此解释了客户端实际获取入口的来源。

### 3. 核对客户端配置与端到端 TCP 端口可达性

为排除客户端误用旧版服务器列表缓存（例如历史上残留的直连 IP 或旧 `mc.game.example.net`）导致的「假连通」，需进一步检查客户端实际读取的 `servers.dat` 配置，并在 Windows 侧直接对 4 组 SRV 目标及已停用的旧 IPv4 直连入口执行 TCP 端口探测。

在游戏端检查客户端版本隔离目录内的 `servers.dat`，确认列表内 4 条记录精确对应新域名：`v6-主服=ipv6.game.example.net`、`v4-主服=ipv4.game.example.net`、`v6-镜像=ipv6m.game.example.net`、`v4-镜像=ipv4m.game.example.net`。相比之下，老版本 `1.21.6` 客户端中保留的则是旧地址 `mc.game.example.net:25565/25564` 与 `www.game.example.net:25565`（旧自建 `frpc` 目录已删除、`mc.game.example.net` 记录已下线）。

使用 PowerShell 执行端到端端口连通性验证：

```powershell
Test-NetConnection -ComputerName 2001:db8:5f32:b600::10 -Port 25565 -WarningAction SilentlyContinue | Select-Object RemoteAddress,TcpTestSucceeded
Test-NetConnection -ComputerName www.game.example.net -Port 25564 -WarningAction SilentlyContinue | Select-Object RemoteAddress,TcpTestSucceeded
Test-NetConnection -ComputerName tunnel.example.net -Port 33815 -WarningAction SilentlyContinue | Select-Object RemoteAddress,TcpTestSucceeded
Test-NetConnection -ComputerName tunnel.example.net -Port 62023 -WarningAction SilentlyContinue | Select-Object RemoteAddress,TcpTestSucceeded
Test-NetConnection -ComputerName 203.0.113.173 -Port 25565 -WarningAction SilentlyContinue | Select-Object RemoteAddress,TcpTestSucceeded
```

实测结果：4 组 SRV 目标端口全部返回 `TcpTestSucceeded : True`，而旧 IPv4 直连地址 `203.0.113.173:25565`（及原 `203.0.113.173:7000` 自建 FRP 端口）均返回 `False`，确证客户端进服完全走的是新域名触发的 SRV 解析链路。

## 根因机理

该方案将「玩家记忆的地址」与「实际承载流量的后端入口」彻底解耦，并按协议栈将 IPv4 与 IPv6 流量分流至不同承载通道：

1. **客户端 SRV 回退行为**：`nslookup`、浏览器、`ping` 等常规工具默认仅查询 `A` / `AAAA` 记录，面对无主机记录的子域必然得到 `NXDOMAIN`。而 Minecraft `1.20.2+` 客户端内置标准服务发现逻辑——当目标域名的 `A` / `AAAA` 查询失败后，自动拼接 `_minecraft._tcp.<域名>` 发起 SRV 查询，再根据返回的 `target` 与 `port` 解析真实 IP 并建立 TCP 连接。
2. **双栈分流与 DDNS 解耦**：IPv6 玩家经由 `www.game.example.net` 的 `AAAA` 记录直连服务器宽带公网 IPv6（动态前缀 `2001:db8:5f32:b600::/56` 由远端 DDNS 持续刷新）；IPv4 玩家经由 `tunnel.example.net` 进入 FRP 隧道节点 `198.51.100.95`。后端服务器迁移或更换隧道端口时，管理员只需修改一条 SRV 记录，玩家侧域名永久不变。

```text
双栈流量路由架构：
  IPv6 玩家 ──> ipv6.game.example.net ──(A/AAAA NXDOMAIN)──> SRV 回退 ──> www.game.example.net:25565 ──AAAA──> 2001:db8:5f32:b600::10（远端宽带 IPv6 直连）
  IPv4 玩家 ──> ipv4.game.example.net ──(A/AAAA NXDOMAIN)──> SRV 回退 ──> tunnel.example.net:33815   ──A────> 198.51.100.95（FRP 公网隧道）

客户端单次解析决策流：
  客户端输入 ipv6.game.example.net
          │
          ├─ ① 查 A / AAAA ──────────────> NXDOMAIN（子域本体无记录，预期结果）
          │
          └─ ② 触发 SRV 回退：查 _minecraft._tcp.ipv6.game.example.net
                   │
                   └─> 命中 SRV ──> target = www.game.example.net, port = 25565
                            │
                            └─> 解析 www.game.example.net AAAA ──> 2001:db8:5f32:b600::10 ──> TCP 建连成功
```

## 处理方案

经完整取证，本次现象属于预期内的架构特性，**无需修改任何线上 DNS 解析配置**。为保障后续运维不破坏该解耦设计，明确以下操作规范与常规变更流程：

- **禁止补加直连记录**：严禁为 `ipv6`、`ipv4`、`ipv6m`、`ipv4m` 这 4 个子域添加 `A` 或 `AAAA` 记录。一旦子域本体可直接解析出 IP，Minecraft 客户端将跳过 SRV 回退流程并直接尝试连接默认 `25565` 端口，导致原本依赖端口映射与隧道转发的地址全部失效。
- **日常运维变更与回滚说明**：日常变更仅在云解析控制台（`game.example.net` → 记录列表筛选 `SRV` 类型）修改对应 SRV 的 `target` 或 `port`；若修改后短时间内不同递归节点结果不一致，需等待 **10 分钟**（与 SOA 默认 TTL `600s` 一致）待权威节点完成内部同步再复核。若误删或误改 SRV 记录，只需将目标记录恢复为原 `target`、`port`、`priority=0`、`weight=5` 即可回滚。

| 运维场景 | 标准操作 | 注意事项 |
|---|---|---|
| 更换 v6 后端服务器 | 修改 `_minecraft._tcp.ipv6.game.example.net` / `ipv6m` 的 SRV `target` 与 `port` | 保留子域无 `A`/`AAAA` 状态 |
| 更换 FRP 隧道（v4） | 修改 `_minecraft._tcp.ipv4.game.example.net` / `ipv4m` 的 SRV `target`（`tunnel.example.net`）与 `port` | 同步核对对应隧道端口可达性 |
| 宽带重拨 / IPv6 前缀变更 | 检查远端 DDNS 是否已将 `www.game.example.net` 的 `AAAA` 刷新为新前缀 | SRV `target` 依赖 `www` 的 `AAAA` 生效 |
| 玩家反馈无法进服排查 | 先查 `_minecraft._tcp.<域名>` SRV，再对返回目标 `target:port` 做 TCP 端口探测 | 老旧非 `1.20.2+` 或非 MC 工具不支持 SRV 回退 |

## 验证与复核

修复前即已处于预期稳态，全部 4 个线上入口及已停用旧入口的 DNS 与 TCP 可达性复核对照如下：

| 目标地址 | 本体 `A`/`AAAA` | SRV 记录解析目标 | 端到端 TCP 探测 | 实测结论 |
|---|---|---|---|---|
| `ipv6.game.example.net` | `NXDOMAIN` | `www.game.example.net:25565` | `2001:db8:5f32:b600::10:25565` (`True`) | 正常（v6 主服进服可用） |
| `ipv6m.game.example.net` | `NXDOMAIN` | `www.game.example.net:25564` | `www.game.example.net:25564` (`True`) | 正常（v6 镜像进服可用） |
| `ipv4.game.example.net` | `NXDOMAIN` | `tunnel.example.net:33815` | `tunnel.example.net:33815` (`True`) | 正常（v4 主服进服可用） |
| `ipv4m.game.example.net` | `NXDOMAIN` | `tunnel.example.net:62023` | `tunnel.example.net:62023` (`True`) | 正常（v4 镜像进服可用） |
| `203.0.113.173:25565` | 旧直连 IP（已停用） | 无 | `TcpTestSucceeded : False` | 正常下线（未误连旧入口） |

## 排除项与可复用经验

- **已排除的非根因项**：
  1. **权威节点 Serial 差异**：实测观测到 `2026011209` / `2026052809` / `2026060413` 三个 zone serial 并存，但所有节点的 SRV 记录完全一致，不影响线上使用（仅在刚改完记录时可能造成短暂的跨节点同步延迟）。
  2. **`nslookup -type=ANY` 返回 `HINFO`**：云解析按 RFC 8482 拒绝 `ANY` 枚举并固定返回 `HINFO CPU = RFC8482`，不能用来判断记录是否存在，必须指定具体记录类型。
  3. **本地 hosts 与旧自建 FRP 干扰**：排查时已核对本机 hosts 无残留、`frpc` 目录已删、`mc.game.example.net` 已清理、原 `203.0.113.173:7000` 不通，IPv4 入口目前仅保留 FRP 隧道。
  4. **老版本客户端或常规测速工具误报**：非 MC 工具（浏览器、`ping`）及不支持 SRV 回退的旧客户端查询这 4 个域名均会报 `NXDOMAIN`，属于正常机制差异。
- **同类「能连但域名查不到」问题标准排查顺序**：`A`/`AAAA` → `CNAME` → `SRV`（如 MC 的 `_minecraft._tcp`、通用服务的 `_service._tcp`）→ `TXT` → 权威直查对比递归 → 多解析器交叉验证 → 目标 `host:port` TCP 实测。
- **可复用诊断命令集**：

```sh
# 1. 查权威 NS 与 zone 版本
nslookup -type=NS game.example.net 8.8.8.8
nslookup -type=SOA game.example.net ns1.dns-provider.example.net

# 2. 查本体记录（A / AAAA）
nslookup ipv6.game.example.net ns1.dns-provider.example.net
nslookup -type=AAAA ipv6.game.example.net ns1.dns-provider.example.net

# 3. 查 MC SRV 记录
nslookup -type=SRV _minecraft._tcp.ipv6.game.example.net ns1.dns-provider.example.net
nslookup -type=SRV _minecraft._tcp.ipv4.game.example.net ns1.dns-provider.example.net

# 4. 多解析器交叉验证
for r in 223.5.5.5 119.29.29.29 8.8.8.8 1.1.1.1 114.114.114.114; do
  nslookup ipv6.game.example.net "$r"
done

# 5. 阿里 DoH 校验 SRV
curl -s "https://dns.alidns.com/resolve?name=_minecraft._tcp.ipv6.game.example.net&type=SRV"
```

```powershell
# 6. PowerShell 校验 SRV 解析后的真实入口端口
Test-NetConnection -ComputerName tunnel.example.net -Port 33815 -WarningAction SilentlyContinue | Select-Object RemoteAddress,TcpTestSucceeded | Format-List
```

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
