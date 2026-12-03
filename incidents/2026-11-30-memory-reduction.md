# 低内存主机的内存治理：/tmp 垃圾清理与 swap 回落，约 39MB 未归因

> 时间：2026-11-30（依据：free/meminfo 与会话记录；具体时刻未精确记录）
> 主机：lan-bridge / QWRT R24.5.20 / kernel 4.4.60 ｜ 影响：可用内存、swap、/tmp ｜ 状态：已缓解；未重启验证

lan-bridge 的可用内存一度只有约 123MB，swap 已用约 289MB；清理 /tmp 下约 202MiB 的 gzip 垃圾归档并释放可回收内存后，MemAvailable 升到约 154MB（峰值 157MB），Swap used 降到约 103MB，Shmem 从 20MB 降到 4MB，/tmp 从 203.1M 降到 1.0M。23 个监听端口前后一致，说明没有靠停服务换取内存。但仍有约 39MB swap 未能归因，且没有重启整机，因此这是一次缓解，不是“内存问题已彻底解决”。

## 现象

- `free` 显示 MemAvailable 约 123408KB；Swap 已用约 296352KB，Swap 总量 524284KB。
- `/tmp` 使用约 203.1M，而它是 128M 的 tmpfs 配置；实际占用与挂载上限的矛盾说明有文件/目录统计口径或挂载变化，需要以 `df -h /tmp` 与 `du -sh /tmp` 同时核对。
- Shmem 约 20656KB；清理后降到约 4216KB。
- 治理后 MemAvailable 154472KB（峰值 157652KB），Swap used 105824KB，/tmp 1.0M；23 个监听端口与治理前一致。
- 约 39MB 的 swap 占用无法用进程 RSS 解释，来源未确认。

## 排查与定位

### 先量化内存与 swap

排查意图是区分“真的没内存”与“缓存/共享内存占着但可回收”。

~~~sh
free -m
cat /proc/meminfo | grep -E 'MemTotal|MemFree|MemAvailable|Buffers|Cached|SwapTotal|SwapFree|Shmem|Slab'
cat /proc/swaps
~~~

关键指标是 MemAvailable 而不是 MemFree；MemFree 低但 MemAvailable 高，说明大部分是页缓存。Swap used 高则说明有匿名页被换出，不能只看“还有多少 free”。

### 找 /tmp 的大文件

排查意图是确认 tmpfs 里的垃圾是否在吞内存。

~~~sh
df -h /tmp
du -sh /tmp
find /tmp -xdev -type f -size +1M -printf '%s %p\n' 2>/dev/null | sort -nr | head -20
~~~

现场发现约 202MiB 的 gzip 垃圾归档；这类文件放在 tmpfs 会直接占用内存（Shmem），清理后 MemAvailable 与 Shmem 同步改善。清理前先确认文件不属于正在运行的服务，不要按扩展名盲删。

### 对照进程与监听端口

排查意图是证明“内存变好不是靠停服务”。

~~~sh
ps w | sort -k4 -nr | head -20
ss -lntup | wc -l
ss -lntup | sort
~~~

治理前后监听端口都是 23 个，说明媒体流容器服务、Lucky、ttyd 等入口没有被关掉。进程 RSS 总和仍无法解释约 39MB 的 swap；这部分可能来自内核、已退出进程的残留页、tmpfs 或统计口径，不能强行归因。

### 检查 /tmp 挂载与 rc.local

排查意图是确认重启后 /tmp 的行为是否会变。

~~~sh
mount | grep ' /tmp '
grep -n -E 'tmp|mount' /etc/rc.local
cat /etc/config/fstab | grep -A4 -B2 tmp
~~~

/tmp 是 128M tmpfs；rc.local 里有挂载相关行。重启后这些行是否仍生效没有实测，因此不能把“当前 /tmp 1.0M”当成重启后的稳态。

## 根因机理

- 直接占用：/tmp 下的 202MiB gzip 归档存放在 tmpfs，计入 Shmem，直接挤压 MemAvailable；清理后这部分内存释放。
- swap 回落：清理 tmpfs 与可回收缓存后，部分匿名页不再需要留在 swap，Swap used 从 296352KB 降到 105824KB；没有重启整机，所以不是“重启重置”。
- 约 39MB 未归因：进程 RSS、Shmem、Cached 的账对不上，可能来自内核 slab、已退出进程、swap 缓存或统计时点差异；没有足够证据把它归给某一个服务。
- 这不是“内存泄漏已修复”：媒体流容器服务的 Go 内存限制、Lucky、Docker 与内核仍会在低内存主机上竞争；清理只是把水位降下来。

## 处理方案

| 方案 | 做法 | 代价 | 长期稳定性 | 结论 |
|---|---|---|---|---|
| 清理 /tmp 垃圾 | 删除确认无用的 gzip 归档 | 需要人工确认 | 立即释放 | 已执行 |
| 重启整机 | 重启释放所有缓存/swap | 会中断服务 | 短期有效 | 未采用；自启未验证 |
| 增加 swap | 扩大 swapfile/分区 | 占用存储、治标 | 不解决根因 | 不推荐 |
| 限制媒体流容器服务 | mem_limit/GOMEMLIMIT | 可能影响扫描 | 保护性 | 已配置 |
| drop_caches | 写 /proc/sys/vm/drop_caches | 只清页缓存、可能伤性能 | 临时 | 不作为常规手段 |

后续建议：给 /tmp 加定期清理（只删确认的日志/归档）；给媒体流容器服务的扫描与备份错峰；监控 MemAvailable 与 Swap used 的趋势，而不是单次 free；若要彻底归因 39MB，需要在低峰期做一次前后对照（记录 /proc/meminfo、slabtop、进程 RSS、/proc/swaps），不要用重启掩盖。

回滚：误删 /tmp 文件无法恢复；清理前应确认不是正在写的日志/套接字。若清理导致服务异常，重启对应服务而不是整机；整机重启前先确认媒体流容器服务/Lucky/ttyd 的自启。

## 验证与复核

~~~sh
free -m
cat /proc/meminfo | grep -E 'MemAvailable|SwapFree|Shmem'
df -h /tmp
du -sh /tmp
ss -lntup | wc -l
~~~

复核结果：MemAvailable 154472KB（峰值 157652KB），Swap used 105824KB，Shmem 4216KB，/tmp 1.0M，监听端口 23 个。约 39MB swap 仍未归因；没有重启，因此重启后的内存与自启行为未验证。

## 排除项与可复用经验

- 不是“内存耗尽导致宕机”：系统仍在运行，入口仍可用；问题是可用内存低、swap 压力大。
- 不是靠停服务换来的：23 个监听端口前后一致。
- 不是 Swap 总量不足：524284KB 的 swap 仍在，已用从 296352KB 降到 105824KB。
- 不是已彻底解决：约 39MB 未归因，且未重启验证。
- 低内存主机先看 MemAvailable、Shmem、Swap used 与 /tmp，再看进程 RSS；tmpfs 里的垃圾会直接吃内存。
- 不要用 drop_caches 或重启当作“修复”；先找占用源，再做可回滚的清理。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
