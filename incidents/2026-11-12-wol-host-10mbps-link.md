# WOL 主机链路只协商到 10Mb/s：对端只通告 10baseT，EEE 不是根因

> 时间：2026-11-12 19:25（依据：当时的 ethtool/swconfig 输出与会话记录；发现时间未精确到秒）
> 主机：lan-bridge / QWRT R24.5.20 / kernel 4.4.60 ｜ 影响：WOL 主机有线链路速率 ｜ 状态：观察中；当前 Port5 10baseT、eth1 NO-CARRIER，端口归属待现场确认

WOL 主机的有线链路在 2026-11-12 只协商到 10Mb/s，但链路是 Up 的，能通、只是慢。ethtool 显示对端只通告 10baseT/Half 与 10baseT/Full，没有 100baseT/1000baseT；这不是 EEE 导致的降速，而是对端 PHY 的能力/协商结果把速率锁在 10M。EEE 在 Port4/Port5 已关闭，dmesg 里 1000M 一次都没出现，错误计数器也全为 0，说明问题不在 EEE，也不像典型的线缆误码；但“零错误”不能单独排除线缆，仍需换线复测。

## 现象

- `ethtool eth1` 显示 Speed 10Mb/s、Duplex Full、Link detected yes；主机能联网，但吞吐明显偏低。
- 对端（WOL 主机网卡）通告的 link modes 只有 10baseT/Half 与 10baseT/Full；本地支持的 100/1000M 无法与对端协商成功。
- 6 天 dmesg 统计：1000 出现 0 次、100 出现 7 次、10 出现 4 次、link down 11 次；carrier_changes 为 40，说明链路有过反复。
- RxFcsErr、AlignErr、Runt、Fragment 全为 0；15 秒 RxGoodByte 增加约 3.1MB，折合约 1.7Mbps，符合 10M 链路的低速传输，而不是千兆链路的正常吞吐。
- 当前复核：Port4 1000baseT full、Port5 10baseT full、Port3 down、eth1 NO-CARRIER；2026-11-12 的 MAC 在 Port3，当前端口归属已变化，不能把 Port3 与 Port5 当成同一个口。

## 排查与定位

### 先看协商结果，不看“能不能通”

排查意图是确认链路是“完全断”还是“降速协商”，避免用 ping 通就判断正常。

~~~sh
ethtool eth1
ethtool -a eth1 2>/dev/null
cat /sys/class/net/eth1/speed 2>/dev/null
cat /sys/class/net/eth1/duplex 2>/dev/null
~~~

回显的关键不是 Link detected yes，而是 Speed 10Mb/s 与 Supported/Advertised link modes 的对比。对端只通告 10baseT，意味着自协商能达成的最高速率就是 10M；本地单方面强制 1000M 不会让对端获得千兆能力。

### 看交换端口与 EEE

排查意图是排除“交换口配置/EEE 导致降速”的常见误判。

~~~sh
swconfig dev switch0 show | grep -E 'Port[0-9]|link|speed|duplex|eee'
cat /etc/config/network | grep -n -E 'eth1|port|eee' | head -40
~~~

复核时 Port4/Port5 的 enable_eee 都是 0，Port5 仍是 10baseT；EEE 关闭没有把速率拉回千兆。EEE 影响的是低功耗空闲态与唤醒，不是 PHY 的能力通告；把 10M 归因于 EEE 与回显不符。

### 统计链路事件与错误

排查意图是判断是否存在反复重协商或物理层误码。

~~~sh
dmesg | grep -i -E 'eth1|link|1000|100base|10base' | tail -60
cat /sys/class/net/eth1/carrier_changes
ip -s link show eth1
~~~

6 天里 1000M 出现 0 次、100M 7 次、10M 4 次、link down 11 次；carrier_changes 40。这个分布说明链路曾在 100M/10M 之间波动，最终停在 10M；错误计数器全 0 只能说明没有抓到 FCS/对齐错误，不能证明线缆一定没问题。

### 换线、换口与对端诊断

排查意图是把“本机交换口”“线缆”“对端网卡”三个变量分开。

~~~sh
# 每次只改一个变量，改完重新看 ethtool 与 carrier_changes
ethtool eth1 | grep -E 'Speed|Duplex|Link detected'
swconfig dev switch0 show | grep -E 'Port[0-9]|link|speed|duplex'
~~~

现场做过换线/换口/对端 PC 诊断，但没有得到“稳定千兆”的结果；对端只通告 10baseT 这一条证据始终存在。只要对端网卡/驱动/节能设置仍只报 10baseT，换本机端口只能改变链路经过的 PHY，不能改变对端能力。

### 吞吐复核

排查意图是用实际字节数验证“10M 不是错觉”。

~~~sh
R1=$(cat /sys/class/net/eth1/statistics/rx_bytes); sleep 15; R2=$(cat /sys/class/net/eth1/statistics/rx_bytes); echo $((R2-R1))
~~~

15 秒增加约 3.1MB，约 1.7Mbps；这个数字与 10M 链路的可用吞吐同量级，但与千兆/百兆的正常吞吐不符。吞吐测试只作为佐证，根因仍以协商结果为准。

## 根因机理

- 以太网自协商取双方共同支持的最高能力；对端只通告 10baseT/Half 与 10baseT/Full，本地无法单方面协商出 100M/1000M，最终落在 10baseT Full。
- EEE 是节能特性，不改变 PHY 的能力通告；关闭 EEE 后仍是 10M，说明 EEE 不是根因。
- 链路曾在 100M/10M 间波动，可能是对端网卡驱动、节能设置、线缆质量或端口接触问题，但当前决定性证据是对端只报 10baseT；在换线/换口后仍复现，应优先检查对端网卡的高级设置（Speed & Duplex、Green Ethernet、EEE）与驱动。
- 错误计数器全 0 不支持“严重误码导致降速”的判断，但也不能替代换线实验；物理层问题可能表现为协商失败而不是 FCS 错误。

## 处理方案

| 方案 | 做法 | 代价 | 长期稳定性 | 结论 |
|---|---|---|---|---|
| 换线 | 用已知良好的 Cat5e/6 线复测 | 需要现场操作 | 若线缆故障则解决 | 已尝试，未稳定千兆 |
| 换交换口 | 换到 Port4/Port2 等千兆口 | 需要重新确认端口归属 | 可排除本机口故障 | 已尝试，仍受对端限制 |
| 强制速度/双工 | ethtool -s 强制 1000/Full | 对端不支持会直接断链 | 不推荐 | 未采用 |
| 修对端网卡设置 | 关闭节能/EEE，固定 Speed & Duplex 为 Auto 或 1G | 需要到 WOL 主机上操作 | 最可能根治 | 待执行 |
| 关闭 EEE | 已在 Port4/Port5 关闭 | 无 | 不是根因 | 已做，未解决 |

后续步骤：在对端主机上确认网卡型号、驱动与 Speed & Duplex 设置；关闭 Green Ethernet/EEE/节能唤醒；换一根已知良好的线；每次只改一个变量，记录 ethtool 的 Speed、Duplex、Advertised link modes 与 carrier_changes。若对端仍只报 10baseT，考虑更换网卡或使用支持千兆的 USB/PCIe 网卡。

回滚：强制速度/双工若导致断链，恢复 Auto 协商；EEE 关闭可恢复 enable_eee=1，但这不是修复 10M 的手段。不要为了“看起来是千兆”而强制本地 1000M，对端不支持时只会更不稳定。

## 验证与复核

~~~sh
ethtool eth1 | grep -E 'Speed|Duplex|Link detected|Advertised link modes'
swconfig dev switch0 show | grep -E 'Port[0-9]|link|speed|duplex'
cat /sys/class/net/eth1/carrier_changes
dmesg | grep -i -E 'eth1|link|1000|100base|10base' | tail -30
~~~

复核结果：当前 Port5 仍是 10baseT full，eth1 为 NO-CARRIER，Port3 down；没有恢复到稳定千兆。2026-11-12 的 10M 结论仍成立，但“最终修复”未完成；端口归属与对端网卡设置需要现场确认后再更新本文。

## 排除项与可复用经验

- 不是 EEE：关闭后仍 10M，且 EEE 不决定对端能力通告。
- 不是“链路断了”：Link detected yes、能通，只是速率被锁在 10M。
- 不是单纯的本机交换口故障：换口后仍受对端 10baseT 限制。
- 不能只凭错误计数器为 0 排除线缆；物理层问题可能不表现为 FCS 错误。
- 先看 Advertised link modes，再看本机端口与线缆；对端只报 10baseT 时，本机怎么换口都只能到 10M。
- 端口编号会随现场接线变化；记录 MAC/端口归属时要用 swconfig 与 ethtool 同时取证，不要把历史 Port3 当成当前 Port5。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
