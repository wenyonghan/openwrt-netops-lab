# Moonlight 跨 EasyTier Overlay 隧道 MTU 分片与突发丢帧调优

> 时间：`2026-12-05 (+08:00)`（依据：`Moonlight` 客户端串流日志、`main-gw` EasyTier TUN 参数与 `easytier-cli` 验收记录）
> 主机：`main-gw`（iStoreOS 24.10.8 / EasyTier 2.6.4）+ `lan-client`（Windows / Moonlight V+ 6.5.11） ｜ 影响：跨 Overlay 隧道高帧率串流突发连续丢帧与音频断续 ｜ 状态：`已解决`

## 现象

局域网客户端 `lan-client`（`192.168.100.182`）经主路由 `main-gw`（EasyTier `10.126.126.1/24`）向远端 `remote-host`（`10.126.126.3/24`，Sunshine 宿主机）发起 `1920x1200@144Hz / 15 Mbps` 串流时，出现明显与基础链路延迟不匹配的网络抖动：

- **基础隧道质量正常**：主路由与远端节点建立直连 `p2p` 隧道，RTT 稳定在 `13–15 ms` 左右，空载丢包率 `0.0%`。
- **高带宽画面运动时突发丢帧**：串流期间反复出现每次连续丢失 `16–44` 帧甚至百帧级的突发卡顿，伴随音频序列号跳变及 `Sunshine ABR feedback failed: Request timed out` 超时警告。

## 排查与定位

### 1. 检查客户端串流日志定位大包判定

读取 `lan-client` 本地 `Moonlight-*.log`，发现初始化阶段识别到的接口 MTU 与出现突发丢帧的时间段特征如下：

```text
00:08:22 - Qt Info: Interface MTU: 1492
00:10:15 - SDL Info (0): Network dropped 16 frames (frames 4893 to 4908)
00:10:15 - SDL Info (0): Network dropped audio data (expected 7554, but received 7624)
00:10:16 - SDL Info (0): Network dropped 39 frames (frames 4913 to 4951)
00:10:18 - Qt Warning: Aborting timed out JSON request for "https://10.126.126.3:47984/api/abr/feedback"
00:10:18 - Qt Warning: Sunshine ABR feedback failed: Request timed out
```

日志中 `Interface MTU: 1492` 表明 Moonlight 直接沿用了 `lan-client` 到公网宽带同级物理链路大小的假定，未识别出中间经过了低 MTU 的 EasyTier Overlay 虚拟网卡。

### 2. 核查 Moonlight V+ 图形界面与 Windows 注册表配置

在 Moonlight V+ 6.5.11 的设置界面中并未暴露「视频分片大小（Packet Size）」调整项。进一步查询 Windows 注册表项 `HKCU:\Software\Moonlight Game Streaming Project\Moonlight`：

```powershell
$k = Get-Item 'HKCU:\Software\Moonlight Game Streaming Project\Moonlight'
"Value: $($k.GetValue('packetsize')), Kind: $($k.GetValueKind('packetsize'))"
# Value: 0, Kind: DWord
```

同时核对客户端程序内部 RTSP 协商字段（`x-nv-video[0].packetSize`）可知：`packetsize=0` 为自动模式；当目标是私网地址段且本地物理网卡 MTU 充足时，客户端默认采用 `1392` 字节的 LAN 视频载荷分片，而仅在判定为公网远程目标时才主动收紧为 `1024` 字节。

### 3. 核查网关侧 EasyTier TUN MTU 与链路承载

在 `main-gw` 上核查 EasyTier 虚拟网卡 `et_tun0`、节点配置及公网入站监听器：

```sh
ip link show et_tun0
# mtu 1340 qdisc fq_codel state UNKNOWN ...

docker exec easytier-core easytier-cli node
# Virtual IP: 10.126.126.1/24
# Proxy CIDRs: 192.168.100.0/24
# Listener 1-4: udp://0.0.0.0:11010, tcp://0.0.0.0:11010, tcp://[::]:11010, udp://[::]:11010

nft list chain inet fw4 input_wan | grep 11010
# tcp dport 11010 ... accept comment "!fw4: Allow-EasyTier-11010"
# udp dport 11010 ... accept comment "!fw4: Allow-EasyTier-11010"
```

结果显示：

1. EasyTier 容器在配置端设置 `mtu=1360`，`et_tun0` 实际生效 MTU 为 **`1340`**；
2. 主路由双栈（IPv4 + IPv6）`UDP/TCP 11010` 均已在 `fw4` 的 `input_wan` 链直通放行，外层以裸 UDP 承载数据面（TCP 兜底），排除了中继绕行或端口阻断问题。

## 根因机理

![Moonlight 跨 EasyTier Overlay 隧道 MTU 链路与分片演进拓扑](../topology/moonlight-easytier-mtu.svg)

1. **私网目标误触发 LAN 大包策略**：`10.126.126.3` 属于 RFC 1918 私网地址段，Moonlight 将其判定为局域网串流并读取物理网卡 `Interface MTU: 1492`，按默认 **`1392` 字节**视频包长向 Sunshine 发起 RTSP 协商。
2. **Overlay TUN MTU 失配引发持续 IP 分片**：单个视频 UDP 包载荷 `1392B` 加上外层 IP/UDP/RTP 及加密开销（合计约 `108B`）后总长接近 `1500B`，显著超出 `et_tun0` 的 **`1340B`** MTU 上限，导致每一个全尺寸视频数据包在进入隧道前就被强制分片。
3. **分片放大效应与协议选择**：
   - 在公网裸 UDP 链路下，同一大包的任意一个 IP 分片丢失或乱序，都会导致接收端重组失败、整包作废，进而在 I 帧/高码率切片期间表现为连续几十帧丢帧，并拥塞控制面 HTTP ABR 反馈超时。
   - 根据 `et_tun0` 实际 MTU 反推无分片视频载荷上限：`1340 - 108 = 1232B`。选取接近上限且按 16 字节对齐的 **`1200B`**，既能留出足够头部安全余量保证零分片，相比直接降到 `1024B` 还可减少约 15% 的 PPS（每秒发包数），在跨公网裸 UDP 传输下综合表现最优。

## 处理方案

| 方案 | 做法 | 代价 | 效果评估 | 结论 |
|---|---|---|---|---|
| **调整 Moonlight `packetsize=1200` + 裸 UDP** | 修改 Windows 注册表 `packetsize` 为十进制 `1200`，由主路由双栈裸 UDP 承载 | 略微增加包头占比（低于 `1024B` 方案） | 彻底消除 TUN IP 分片，同时兼顾较低 PPS | **采用** |
| 保守调整 `packetsize=1024` | 强制采用传统公网小包上限 `1024` | 相同码率下 PPS 增加约 15%，小包转发开销更高 | 同样零分片，但对突发高帧率余量不如 `1200` | 备选 |
| 修改 Windows 物理网卡 MTU | 在 `lan-client` 全局把以太网适配器 MTU 降到 `1340` | 影响全部内网 LAN/SMB/NAS 吞吐，且与 `main-gw` 本地通信降速 | 副作用过大，不合理 | 不采用 |
| 强行调大 `et_tun0` MTU 至 `1500` | 在 EasyTier 中强制增大 TUN MTU | 外层走 PPPoE（MTU `1492`）叠加 UDP/加密封装必然二次分片 | 把分片从 TUN 推迟到公网 WAN，反而更差 | 不可行 |

### 实施步骤

1. **完全退出 Moonlight V+**（右键系统托盘图标确认彻底退出，防止程序关闭时回写覆盖注册表配置）。
2. **在 `lan-client` 通过 PowerShell 写入 `packetsize=1200`**（Sunshine 宿主机无需改动，握手时会自动遵循客户端 RTSP `x-nv-video[0].packetSize` 参数）：

```powershell
Set-ItemProperty -Path 'HKCU:\Software\Moonlight Game Streaming Project\Moonlight' `
  -Name 'packetsize' -Type DWord -Value 1200
```

3. **网关侧确认主路由双栈裸 UDP 承载**：`main-gw` 上保留双栈 `UDP 11010`（主力）与 `TCP 11010`（兜底）入站 `ACCEPT` 规则，确保跨网段 P2P 隧道直接以最小封装头传输。

**回滚方法**：若后续切回纯粹千兆有线局域网（不经过 Overlay 隧道）需要恢复默认自动包长，退出 Moonlight 后执行以下命令即可：

```powershell
Set-ItemProperty -Path 'HKCU:\Software\Moonlight Game Streaming Project\Moonlight' `
  -Name 'packetsize' -Type DWord -Value 0
```

## 验证与复核

1. **客户端日志确认参数生效与丢帧消除**：

重启 Moonlight V+ 复测 `1920x1200@144Hz / 15 Mbps` 串流，日志打印明确生效记录，原本成片 16–44 帧丢帧与 ABR 反馈超时彻底消失：

```text
00:05:45 - SDL Info (0): Video bitrate: 15000 kbps
00:05:59 - SDL Warn (0): Using custom packet size: 1200 bytes
00:06:04 - SDL Info (0): Received first video packet after 3966 ms
00:06:31 - SDL Info (0): Network dropped 3 frames (frames 2786 to 2788)
```

2. **主路由网关监听与对端链路复核**：

```sh
docker exec easytier-core easytier-cli peer
# | ipv4            | hostname    | cost | lat(ms) | loss | rx        | tx      | tunnel  | NAT            | version        |
# | 10.126.126.1/24 | main-gw     | Local| -       | -    | -         | -       | -       | NoPAT          | 2.6.4-8428a89d |
# | 10.126.126.3/24 | remote-host | p2p  | 13.05   | 0.0% | 160.33 MB | 6.36 MB | udp,tcp | PortRestricted | 2.6.4-8428a89d~|
```

累计传输超过 `160 MB` 串流数据期间延迟稳定在 `13.05 ms`、丢包率 `0.0%`。

## 排除项与可复用经验

- **已排除的非根因项**：基础链路 RTT 劣化、Sunshine 编码器算力瓶颈及隧道端口阻断。
- **可复用经验**：
  - 跨 WireGuard / EasyTier / Tailscale 等虚拟私网段串流时，Moonlight 会因目标地址属于 RFC 1918 私网而套用 LAN 大包逻辑（`1392B`），**不要被日志里物理网卡的 `Interface MTU: 1492` 误导**。
  - Moonlight V+ 图形界面未暴露包长参数时，可直接通过注册表 `packetsize` 显式约束；实际取值应按 `TUN_MTU - 封装头余量`（常见隧道约为 `1184`–`1200`）调优，在「零分片」与「尽量降低 PPS」之间取平衡点，避免无脑降到过小分片增加包速率负担。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
