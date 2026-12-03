# 关机卡在 Docker overlay umount：等待窗口内断电导致 FAT/ext4 恢复

> 时间：2026-11-06 10:40:05 至 11:04:31（依据：/mnt/data/logs/shutdown-audit.log 的 K89/K90 行与上电时间；发现时间未精确记录）
> 主机：main-gw / OpenWrt 24.10.8 / kernel 6.6.144 ｜ 影响：关机流程、sda1/sda4 文件系统 ｜ 状态：已定位并加固；未做第二次关机复现

2026-11-06 的关机没有在用户等待窗口内完成，用户在约 11:04 断电，随后开机看到 FAT sda1 未正常卸载、ext4 sda4 进入 recovery。日志能证明的是：Docker 容器在 10:40:05 被 K89isos_stop 停掉，K90sysfixtime/K90umount 在 10:40:12 出现，之后到 11:04:31 没有任何写入；不能仅凭这段日志断言内核死锁。更准确的结论是：关机流程停在 umount 阶段未完成，用户在流程结束前断电，文件系统因此需要恢复。同日关闭 EEE 是链路稳定性治理，不是关机根因。

## 现象

- 在 LuCI/SSH 触发关机后，终端与 Web 很快不可用，但设备风扇/电源状态没有立刻结束；用户等待约 24 分钟后断电。
- 开机时串口/系统日志出现 FAT sda1 not properly unmounted、ext4 sda4 recovery 一类提示；sda4 是 /mnt/data 的主数据盘，sda1 是 FAT 分区。
- shutdown-audit.log 的时间线：10:40:05 K89isos_stop 停止 10 个容器；10:40:12 K90sysfixtime 与 K90umount 出现；10:40:12 至 11:04:31 零写入；11:04:31 上电。

## 排查与定位

### 先读关机审计，不靠“感觉卡住”

排查意图是把“Web 不可用”“SSH 断开”“电源未断”分开，确认关机流程到底走到哪一步。

~~~sh
tail -n 80 /mnt/data/logs/shutdown-audit.log
grep -E 'K89|K90|umount|shutdown|power' /mnt/data/logs/shutdown-audit.log | tail -40
~~~

关键行显示：10:40:05 K89isos_stop 停 10 个容器；10:40:12 K90sysfixtime/K90umount；之后没有新的日志。这个顺序说明容器停止阶段已经执行，问题集中在 umount/关机收尾，而不是容器启动失败或网络断开。

### 确认 overlay 挂载数量与 Docker 停止行为

排查意图是确认 Docker 的 overlay 挂载是否是 umount 等待链的一部分。

~~~sh
mount | grep -c overlay
mount | grep overlay | head
docker ps --format 'table {{.Names}}	{{.Status}}'
docker info | grep -E 'Storage Driver|Docker Root Dir'
~~~

当时有 10 个 overlay 挂载，Docker 数据与容器层都在 /mnt/data。K89isos_stop 停容器后，K90umount 需要把这些挂载与数据盘一起卸载；只要有一个 overlay 仍被占用，umount 就会等待或失败。日志停在 K90umount 之后，符合“收尾阶段未完成”的表现。

### 检查 init 顺序与关机脚本

排查意图是确认是不是某个服务在关机阶段阻塞，或者脚本顺序导致等待。

~~~sh
ls -l /etc/rc.d/K* /etc/rc.d/S* | grep -E 'docker|umount|sysfixtime|shutdown'
cat /etc/init.d/zz-shutdown-audit 2>/dev/null
cat /etc/rc.local
~~~

init 的字母序决定 K 脚本执行顺序；K89isos_stop 先停容器，K90sysfixtime/K90umount 再做时间与卸载。关机审计脚本本身只记录，不阻塞；真正耗时的是 Docker 容器的优雅停止与 overlay/数据盘卸载。

### 同日 EEE 改动与 grub 尝试

排查意图是排除“EEE 关闭导致关机卡住”与“grub 参数已生效”的误判。

~~~sh
cat /etc/init.d/eeeoff 2>/dev/null
swconfig dev switch0 show | grep -i -B2 -A2 eee
cat /etc/config/grub 2>/dev/null
~~~

EEE 关闭发生在同一天，但它影响的是链路协商与丢包，不会让 umount 等待；把 EEE 当关机根因是错误关联。曾经尝试的 grub 参数没有生效，不能作为修复依据；现场也没有第二次关机复现来证明某个参数解决了问题。

## 根因机理

- 直接触发点：用户在关机流程未完成时断电。日志在 10:40:12 之后为零写入，11:04:31 才上电，说明等待窗口内系统没有完成收尾。
- 底层机制：Docker 的 overlay 挂载与 /mnt/data 数据盘在关机阶段需要按顺序卸载；K89isos_stop 停容器后，K90umount 仍可能因为挂载占用、容器残留或内核回写而等待。日志只能证明“停在 umount 阶段”，不能证明“内核死锁”或“硬件故障”。
- 文件系统后果：FAT sda1 未正常卸载、ext4 sda4 需要 recovery，是断电时仍有未落盘数据的结果；这不是 sda4 硬件损坏的证据。
- EEE 的关联：EEE 关闭是链路稳定性治理，与关机 umount 没有因果关系；把两者写在一起只是因为同一天操作，容易造成误判。

## 处理方案

| 方案 | 做法 | 代价 | 长期稳定性 | 结论 |
|---|---|---|---|---|
| 等待关机完成后再断电 | 观察电源/风扇/串口，至少等 2-3 分钟 | 需要人工耐心 | 最直接 | 本次采用 |
| 关机前手工 docker stop + sync | 先停容器，再 sync，再关机 | 多一步操作 | 降低 umount 等待 | 未实施，建议纳入关机流程 |
| 禁用 Docker 自启 | 关机前不启动 Docker | 影响所有容器服务 | 副作用大 | 不选 |
| 继续调 grub/内核参数 | 尝试关机相关参数 | 需要重启验证 | 证据不足 | 不采用；本次 grub 未生效 |

加固动作：

- 保留 /mnt/data/logs/shutdown-audit.log 与 zz-shutdown-audit 脚本，下次关机能继续取证。
- 关机前如条件允许，先执行 docker stop 与 sync；不要在看门狗/备份任务运行时关机。
- EEE 关闭脚本与 rc.local 的持久化保留在 2026-11-12 的 10M 篇中说明，不与关机根因混写。
- 不做“强制断电 + fsck”的常规流程；fsck 只在确认文件系统错误时按需执行。

回滚：EEE 关闭可删除 /etc/init.d/eeeoff 并把 enable_eee 恢复为 1；关机审计脚本可停用；grub 若曾改动，按原配置恢复。回滚不会修复已经发生的文件系统 recovery，下一次关机仍应按“等待完成”执行。

## 验证与复核

~~~sh
grep -E 'K89|K90|umount' /mnt/data/logs/shutdown-audit.log | tail -20
dmesg | grep -i -E 'ext4|fat|recovery|unmounted' | tail -20
mount | grep -E 'sda1|sda4|overlay' | head
~~~

复核结果：审计日志能还原 10:40:05 停容器、10:40:12 进入 K90、10:40:12-11:04:31 零写入、11:04:31 上电；开机日志有 FAT/ext4 recovery 提示。没有做第二次关机复现，因此“加固后关机一定在 2-3 分钟内完成”尚未验证；当前只能确认根因方向与等待策略。

## 排除项与可复用经验

- 不是硬件死机：日志在关机阶段仍有 K89/K90 记录，且上电后系统正常启动；硬件故障需要更多证据。
- 不是 EEE 导致：EEE 影响链路，不影响 umount；同日操作不等于因果。
- 不是 10M 链路问题：10M 是端口协商问题，另篇记录；不要把它当关机根因。
- grub 参数未生效：没有重启验证的“修复”不能写进结论。
- 关机排查先看 shutdown-audit.log 的 K 脚本顺序与最后写入时间，再看 mount/overlay 与 dmesg；不要只凭“Web 打不开”判断卡在哪。
- 断电不是修复；等待窗口内未完成时，优先保留日志、下一次提前停容器与 sync。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
