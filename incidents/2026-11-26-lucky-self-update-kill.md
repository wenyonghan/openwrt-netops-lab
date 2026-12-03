# Lucky 3.8.x 自更新后进程消失：stop_service 的 pgrep 误杀升级 worker

> 时间：2026-11-26 19:25 至 19:40（依据：status.json、upgrade.log、/etc/init.d/lucky 与备份文件 mtime；发现时间未精确到秒）
> 主机：main-gw / OpenWrt 24.10.8 ｜ 影响：Lucky 管理后台 18443 与 8443 入口 ｜ 状态：已修复 init 与升级脚本；自更新复现未再执行

Lucky 在页面里执行自更新后，管理后台与 8443 入口同时失联，进程消失，status.json 停在 stopping，upgrade.log 也断在 stopping；但 /usr/bin/lucky 的 md5 没有变化。根因不是下载失败或二进制损坏，而是旧 init 的 stop_service 用 pgrep -f /usr/bin/lucky 杀掉了所有匹配进程，包括正在执行升级的 worker；worker 杀掉自己后没有机会重启服务，procd 实例随之消失。3.8.0 上复现三次、3.8.1 上复现两次，都是同一死法。

## 现象

- 在 Lucky 页面点击更新后，页面转圈或断开，18443 与 8443 很快都不可访问。
- SSH 里看不到 lucky 主进程；status.json 的 phase 为 stopping；upgrade.log 的最后一行停在 stopping，没有后续的下载、替换或启动记录。
- /usr/bin/lucky 的 md5 与升级前一致，说明二进制没有被替换；这也排除了“下载了坏文件”的猜想。
- 重新手工启动可以恢复，但下一次自更新仍会复现；3.8.0 三次、3.8.1 两次，说明不是偶发网络问题。

## 排查与定位

### 确认进程、实例与状态文件

排查意图是先确认“进程没了”还是“进程在但端口没监听”。

~~~sh
pgrep -af lucky
ps w | grep -E 'lucky|procd' | grep -v grep
ubus call service list '{"name":"lucky","verbose":true}' 2>&1 | head -40
cat /var/run/lucky/status.json 2>/dev/null || find / -name status.json -path '*lucky*' 2>/dev/null | head
~~~

复现时 pgrep 没有 lucky 主进程，ubus 里 lucky 实例也不存在；status.json 的 phase 为 stopping。进程与实例同时消失，说明不是单纯的端口占用或防火墙拦截，而是服务生命周期被中断。

### 读升级日志的最后一行

排查意图是判断升级卡在下载、校验、替换还是重启。

~~~sh
find / -name 'upgrade.log' -path '*lucky*' 2>/dev/null | head
tail -n 40 <上一步找到的 upgrade.log>
ls -l /usr/bin/lucky
md5sum /usr/bin/lucky
~~~

upgrade.log 的最后一行是 stopping，之后没有新内容；/usr/bin/lucky 的 mtime 与 md5 未变。升级流程在“停止旧服务”这一步就断了，根本没走到替换二进制，所以不是下载校验失败。

### 检查 init 的 stop_service

排查意图是找到“谁杀了升级 worker”。

~~~sh
sed -n '1,200p' /etc/init.d/lucky
grep -n -E 'stop_service|pgrep|kill|start_service|procd' /etc/init.d/lucky
~~~

旧 init 的 stop_service 使用 pgrep -f /usr/bin/lucky，然后对匹配到的所有 pid 执行 TERM/KILL。升级 worker 的命令行里同样包含 /usr/bin/lucky，于是它也被匹配；worker 在停止旧服务时把自己杀掉，后续的替换与 start_service 不会执行。这不是 procd 的 bug，而是停止逻辑的作用域过宽。

### 对照备份与版本

排查意图是确认修复前的可回滚点，以及是否能用旧版本规避。

~~~sh
ls -l /root/lucky.orig-20261126
/usr/bin/lucky -v 2>&1 | head
cat /etc/config/lucky.daji/lucky 2>/dev/null | head -40
~~~

备份 lucky.orig-20261126 保留在手；版本为 3.8.0/3.8.1 时都能复现，说明不是某一个版本的二进制问题。回滚到 3.7.0 只验证了启动与入口，不改变 stop_service 的误杀逻辑；只要还用旧 init，自更新仍可能再次把 worker 杀掉。

## 根因机理

- Lucky 的自更新是一个“停止旧服务 → 下载/校验 → 替换二进制 → 启动新服务”的 worker；它本身也是以 /usr/bin/lucky 相关命令行运行的进程。
- 旧 init 的 stop_service 用 pgrep -f /usr/bin/lucky 做模式匹配，匹配范围包括主进程、升级 worker，甚至可能包括正在执行的 shell 命令；随后统一 TERM/KILL。
- worker 在停止阶段被自己触发的 kill 命中，无法继续执行替换与启动；procd 看到实例退出，但没有新的 start_service 被调用，于是 status.json 停在 stopping，upgrade.log 也停在 stopping。
- 二进制 md5 未变是重要证据：如果升级已经进入替换阶段，md5 应该变化；现在没变，说明流程死在替换之前。

## 处理方案

| 方案 | 做法 | 代价 | 长期稳定性 | 结论 |
|---|---|---|---|---|
| 继续用 pgrep -f 全杀 | 只改 kill 信号或加 sleep | 仍会误杀 worker | 不可靠 | 排除 |
| 用 pidfile | 启动时写 pid，停止时读 pid | pidfile 可能过期 | 一般 | 未采用 |
| 用 ubus 实例 pid | ubus service list + jsonfilter 取实例 pid，只停该 pid | 需要改 init | 推荐 | 已采用 |
| 关闭自更新、手工升级 | 不让页面执行更新 | 维护成本高 | 可用但退步 | 备选 |

修复要点：

- stop_service 改为从 ubus 的 lucky 实例读取 pid，只对该 pid 发 TERM，等待最多 10 秒，仍未退出再 KILL；不再用 pgrep -f 匹配整个命令行。
- 升级脚本独立为 /root/lucky-upgrade.sh，升级前备份二进制与配置，失败时恢复并重启。
- /etc/lucky-watchdog.sh 每 5 分钟检查 18443、8443 与 HTTP 入口；异常时在 90 秒窗口内重启并记录日志。
- 保留 /root/lucky.orig-20261126 作为回滚二进制；回滚演练覆盖 3.7.0 与 3.8.1。

回滚：恢复旧 init 会重新引入误杀风险，不建议；若要回滚，应同时恢复旧 init 与旧升级脚本，并在低峰期手工验证一次启动、18443/8443 访问和 watchdog 不误判。回滚二进制前先备份当前 /usr/bin/lucky 与配置目录。

## 验证与复核

~~~sh
ubus call service list '{"name":"lucky","verbose":true}' | head -40
pgrep -af lucky
ss -lntup | grep -E ':18443|:8443'
curl -sS -o /dev/null -w '%{http_code}\n' --max-time 5 http://127.0.0.1:18443/ 2>&1
tail -n 20 /var/log/lucky-watchdog.log 2>/dev/null
~~~

复核结果：修复后 Lucky 进程与 ubus 实例存在，18443/8443 恢复监听，HTTP 入口可访问；watchdog 每 5 分钟运行。已做 3.7.0/3.8.1 的回滚演练，但没有在 3.8.1 上再执行一次“页面自更新”来复现验证，因此“自更新一定不再自杀”只能列为待验证项，不能写成已实测结论。

## 排除项与可复用经验

- 不是二进制损坏：md5 未变，升级没走到替换阶段。
- 不是下载失败：upgrade.log 停在 stopping，没有下载/校验记录。
- 不是 procd 崩溃：实例是被 stop_service 杀掉的，procd 只是没有收到新的启动请求。
- 不是 lan-bridge 的 Lucky：main-gw 使用 /usr/bin/lucky 与 /etc/init.d/lucky；lan-bridge 的 Lucky 在 /etc/lucky.daji/lucky，路径与 init 不同，不能把这次修复直接套过去。
- 停止服务不要用 pgrep -f 匹配宽泛路径；优先用 ubus/pidfile 精确定位实例。
- 自更新类服务要保留“旧二进制 + 旧配置 + 可手工启动”的回滚路径，并把 watchdog 与升级日志分开，避免升级失败后没有任何入口。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
