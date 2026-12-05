# EasyTier 配置持久化与备份失效：数据目录已迁真实盘，备份脚本仍依赖已消失的 istorepanel

> 时间：2026-11-08 起；备份失败集中在 2026-11-29 至 2026-12-01（依据：et-*.db 文件 mtime、logread 12-01 04:15 的 FAILED integrity、容器挂载）；2026-12-05 14:44 UTC+8 已修复并验证通过
> 主机：main-gw / OpenWrt 24.10.8 / Docker 27.3.1 ｜ 影响：EasyTier 配置持久化与每日备份 ｜ 状态：已解决（2026-12-05 已修复宿主机 sqlite3 备份并补齐 machine_id 持久化）

EasyTier 的配置曾经随容器重建丢失，后来把数据目录迁到 /mnt/data 的宿主机持久化数据路径并挂载到 /data，持久化才算落地。但每日备份脚本 /etc/easytier-backup.sh 仍然通过 docker exec istorepanel sqlite3 执行，而 istorepanel 容器早已不存在；结果是 11-28 之后没有新备份，12-01 的定时任务直接报 FAILED integrity。持久化与备份是两条链路，前者已修，后者未修，不能因为目录里还有旧文件就认为备份正常。

## 现象

- 强制重启或容器重建后，EasyTier 的配置会丢失，需要重新配置；这是迁移前的核心问题。
- 迁移后 easytier-web 挂载 /mnt/data/apps/easytier-web/data 到容器 /data；et.db 当前 4096 字节，mtime 2026-11-06。
- 备份目录 /mnt/data/backups/easytier 里最近成功文件是 et-20261128.db（77824 字节）；11-29、11-30、12-01 没有新文件。
- logread 在 2026-12-01 04:15 报 et-backup: FAILED integrity；cron 条目仍为 15 4 * * * /etc/easytier-backup.sh。

## 排查与定位

### 确认数据目录真的在真实盘

排查意图是排除“容器重建后数据又回到容器层”的可能。

~~~sh
docker inspect easytier-web | grep -A4 -E 'Source|Destination'
ls -l /mnt/data/apps/easytier-web/data
find /mnt/data/apps/easytier-web/data -maxdepth 1 -type f -printf '%f %s %TY-%Tm-%Td %TH:%TM\n'
~~~

回显显示 Source 是 /mnt/data/apps/easytier-web/data，Destination 是 /data，RW 为 true；et.db 在真实盘上，mtime 11-06。持久化路径正确，问题不在挂载。

### 检查备份脚本依赖

排查意图是确认备份失败是 sqlite 语法问题、权限问题，还是依赖的容器不存在。

~~~sh
sed -n '1,200p' /etc/easytier-backup.sh
docker ps -a | grep -i istorepanel
command -v sqlite3 || echo 'host sqlite3 missing'
crontab -l | grep easytier
~~~

脚本里的关键命令是 docker exec istorepanel sqlite3 ...；docker ps -a 没有 istorepanel；宿主机也没有 sqlite3。依赖容器消失后，脚本在第一步就失败，后面的 integrity 检查自然不可能通过。

### 对比数据库与备份文件

排查意图是判断“旧备份还有没有用”，以及为什么 et.db 只有 4096 字节而备份是 77824 字节。

~~~sh
ls -l /mnt/data/backups/easytier | tail -10
file /mnt/data/backups/easytier/et-20261128.db
sqlite3 /mnt/data/backups/easytier/et-20261128.db 'pragma integrity_check;' 2>&1 || true
~~~

旧备份是完整的 SQLite 文件，但当前 et.db 只有 4096 字节，说明直接 cp 主库与 sqlite3 .backup 的产物并不等价；如果数据库处于 WAL 模式，主库文件还可能不含最新事务。备份是否成功不能只看“文件存在”，要看 integrity_check 与时间戳。

### 读定时任务日志

排查意图是确认失败从哪一天开始、是否每天重复。

~~~sh
logread -e et-backup | tail -20
ls -lt /mnt/data/backups/easytier | head
~~~

logread 在 12-01 04:15 给出 FAILED integrity；备份目录最新文件停在 11-28。两者一致：11-29 起没有成功产物，12-01 是最近一次失败。

## 根因机理

- 持久化修复：把容器 /data 从容器层迁到 /mnt/data 的 bind mount 后，容器重建不会丢数据；这是 11-08 之后的主要修复。
- 备份失效：脚本仍假设 istorepanel 容器存在，并用它里面的 sqlite3 执行备份；istorepanel 被移除后，docker exec 直接失败，脚本没有降级路径。
- 完整性失败：脚本可能把失败退出码与“文件已生成”混在一起，或者在复制后才做 integrity_check；没有 sqlite3 的环境无法完成一致性备份。
- 为什么 et.db 与备份大小差很多：SQLite 的主库、WAL 与 .backup 产物不是同一层面的文件；直接 cp 正在写的 db 可能得到不一致快照，不能拿文件大小当完整性判据。

## 处理方案

| 方案 | 做法 | 代价 | 长期稳定性 | 结论 |
|---|---|---|---|---|
| 宿主机安装 sqlite3 + .backup | 在 main-gw 安装 sqlite3，脚本改为 sqlite3 源库 .backup 目标 | 需要装包 | 推荐，改动小 | 已落地（2026-12-05） |
| 临时 sqlite3 容器 | 用一次性容器挂载数据目录执行 .backup | 需要拉镜像/维护命令 | 可行 | 备选 |
| 直接 cp db + WAL | cp 主库与 -wal/-shm | 容易不一致 | 风险高 | 不采用 |
| 继续用 istorepanel | 恢复容器再备份 | 依赖已消失的组件 | 不可行 | 排除 |

2026-12-05 闭环修复（已全部落地）：

1. 在 `main-gw` 通过 `opkg update && opkg install sqlite3-cli` 安装宿主机 `sqlite3`（`3.53.1`）。
2. 备份原脚本为 `/etc/easytier-backup.sh.bak.20261205`，将 `/etc/easytier-backup.sh` 中所有 `docker exec istorepanel sqlite3` 替换为宿主机 `sqlite3`，保留临时文件 `.backup`、`pragma integrity_check`、原子 `mv` 与 14 份轮转逻辑。
3. 同步补齐 `easytier-core` 容器 `machine_id` 持久化隐患：排查发现 OpenWrt 宿主机 `/etc/machine-id` 为空目录，原绑定挂载实际未生效，EasyTier 生成的真实 ID 落在容器可写层 `/root/.local/share/easytier/machine_id`。现已将该 ID 固化至 `/mnt/data/apps/easytier-web/data/machine_id`，在 `docker-compose.yml` 中显式挂载至 `/etc/machine-id:ro` 与 `/root/.local/share/easytier/machine_id:ro`，并在启动命令追加 `--machine-id <machine-id-uuid>`，确保重建容器后控制台节点标识不漂移。
4. 先对源库做一次 WAL checkpoint 并手工运行 `/etc/easytier-backup.sh`，确认 `integrity_check` 返回 `ok`。

回滚：恢复旧脚本或先停 cron，保留数据目录不动；不要为了回滚删除 et.db 或 WAL。备份修复前，旧文件仍可作为历史参考，但不能当作最新可恢复点。

## 验证与复核

~~~sh
docker inspect easytier-web | grep -A3 -E 'Source|Destination'
ls -lt /mnt/data/backups/easytier | head
logread -e et-backup | tail
sqlite3 /mnt/data/backups/easytier/et-20261128.db 'pragma integrity_check;'
~~~

复核结果：

- 2026-12-01 基线：挂载路径正确；备份停留在 et-20261128.db，11-29 起缺失并报 FAILED integrity。
- 2026-12-05 修复后实测：安装 `sqlite3-cli` 并更新 `/etc/easytier-backup.sh` 后手工执行，退出码 `0`；`logread -e et-backup` 记录 `OK /mnt/data/backups/easytier/et-20261205.db bytes=77824 users=3`；对生成文件执行 `sqlite3 /mnt/data/backups/easytier/et-20261205.db 'pragma integrity_check;'` 返回 `ok`。
- `easytier-core` 重建容器后，虚拟 IP（`10.126.126.1/24`）与 `easytier-web` 注册关联保持不变，无漂移。

## 排除项与可复用经验

- 配置丢失不是 EasyTier 本身的 bug，而是早期数据目录在容器层；迁到真实盘后已解决。
- 备份失败不是磁盘满：/mnt/data 仍有充足空间；直接原因是 istorepanel 容器不存在。
- 备份失败不等于数据丢失：et.db 仍在，但“没有新备份”意味着恢复点停在第 28 天。
- 不要直接 cp 正在写的 SQLite 主库；WAL 模式下尤其危险。
- 排查顺序：先看挂载 Source/Destination，再看脚本依赖的容器/二进制，最后看备份文件与 integrity_check；不要只看 cron 有没有跑。
- 修复前先做一次手工导出，避免在修脚本期间失去唯一可恢复点。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
