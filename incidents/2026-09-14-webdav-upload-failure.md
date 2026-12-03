# WebDAV 上传失败并残留 0 字节文件（路由器 `overlayfs` 写满）

> 时间：`2026-09-14 23:12 (+08:00)`（依据：原归档记录时间；`config.bin` 时间戳 `22:09:23`）
> 主机：iStoreOS aarch64 / Linux 4.4.60（`192.168.100.188:18080`）+ 主网关 Lucky#1（`192.168.100.1`） ｜ 影响：WebDAV 上传写入失败 ｜ 状态：`已解决（50MB 另见遗留）`

## 现象

在 Windows 客户端将本地目录拖入已挂载的 WebDAV 驱动器（`\\home.example.com@SSL@18080\DavWWWRoot`）时，文件拷贝反复弹出错误并中断。整个批次中仅有最后一个小文件 `config.bin`（`12460` 字节，服务器端修改时间戳 `2026/09/14 22:09:23`，与本机目录修改时间完全一致）写入成功，其余文件在服务端全部变成了 **0 字节空壳**；此外目录内还存有早前的 0 字节残留文件 `/网盘/ip2region-3.18.0.zip`（`Sep 14 09:52`）。

本故障涉及双层 Lucky 架构（主网关后台 `admin1.home.example.com:8443`、存储端后台 `admin2.home.example.com:8443`），实际流量拓扑如下：

```text
客户端 ──公网 203.0.113.41:18080──▶ 主网关 Lucky#1 (192.168.100.1)
                                        │ 反向代理，明文 HTTP 回源
                                        ▼
                                   Lucky#2 = iStoreOS 路由器 (192.168.100.188):18080
                                        └── WebDAV 模块，根目录映射到本地路径 /网盘
```

**核心结论**：根本原因是承载 WebDAV 根目录 `/网盘` 的 iStoreOS 路由器系统分区 `overlayfs:/overlay`（仅 `1.9 GB`）**已被此前存放的数据写满，剩余可用空间 0 字节**；与 Windows WebClient、反向代理配置、Host 头或 WebDAV 用户权限均无关系。

## 排查与定位

### 1. 核对反代链路、WebDAV 权限与 HTTP 方法响应

由于客户端反复报错且 Windows 属性面板仍显示该网络驱动器有 `21.5 GB` 剩余空间，初步容易怀疑是反代网关拦截了写入方法（如 Host 头改写、WAF 拦截、缓存或只读权限）。因此先分别检查 `Lucky#1` 转发规则、`Lucky#2` 用户权限，并使用命令行校验 WebDAV 方法支持。

```powershell
# 从 Windows 侧验证 WebDAV 方法支持与响应头
curl.exe -k -u <用户>:<密码> -X OPTIONS https://<域名>:18080/ -D -
```

核查发现：

1. 主网关 `Lucky#1` 上 `18080` 反代规则配置为 `CacheEnabled=false`、`CorazaWAF=false`，且该规则字段内根本不存在「使用目标地址Host」开关；主网关对 `DELETE`、`MOVE`、`PROPFIND`、`GET` 的转发全部正常。
2. 后端 `Lucky#2` 的 WebDAV 用户配置为 `Writable: true` 与 `Modify: true`，并未被设为只读。
3. 抓包与响应对比显示：`PUT` 写入返回 HTTP `405` 且响应体为后端 WebDAV 原文 `Method Not Allowed`（`MKCOL` 同样 `405`、`COPY` 返回 `500`），说明拒绝动作发生在后端存储写入阶段而非网关反代层。

**推论**：排除反代策略与 WebDAV 只读权限限制，问题定位至后端机器 `192.168.100.188` 的本地目录写入能力。

### 2. 登录后端 iStoreOS 检查分区挂载与真实可用空间

既然问题发生在后端落地写入阶段，而 Windows 端显示的 `21.5 GB` 剩余空间与报错高度矛盾，必须登录运行 `Lucky#2` 的主机（iStoreOS aarch64 / Linux 4.4.60 / BusyBox）直接核查 `/网盘` 实际对应的底层块设备与真实容量。

```sh
df -h
findmnt -T /网盘
```

`df -h` 关键返回如下：

```text
Filesystem                Size      Used Available Use% Mounted on
/dev/root                78.0M     78.0M         0 100% /rom
/dev/loop0                1.9G      1.8G         0 100% /overlay
overlayfs:/overlay        1.9G      1.8G         0 100% /                # ← /网盘 位于此 1.9G 根分区，可用空间为 0
/dev/mmcblk0p27         109.4G     12.5G     91.4G  12% /mnt/mmcblk0p27  # ← 109G 大容量分区几乎闲置
```

**推论**：所谓「网盘」目录 `/网盘` 既不是外接存储也不是独立的 109 GB 分区挂载点，而是直接建在 `1.9G` 系统分区 `overlayfs:/overlay` 上的普通目录；`Available` 已彻底归零（Windows 报告的 `21.5 GB` 为失真显示）。

### 3. 本地 `dd` 写入实测与 1.8 GB 空间占用溯源

为复现并验证「只留 0 字节空壳」的底层表现，直接在路由器终端对 `/网盘` 执行 64 KB 小文件写入测试，同时统计究竟是哪些文件耗尽了 `/overlay` 空间。

```sh
dd if=/dev/zero of=/网盘/.__wtest bs=1k count=64
```

决定性回显如下：

```text
dd: writing '/网盘/.__wtest': No space left on device
1+0 records in
0+0 records out
-rw-r--r-- 1 root root 0 ... /网盘/.__wtest      # ← inode/目录项创建成功，数据块 1 个字节都写不进
```

同时排查 `/网盘` 内既有文件，定位到占用约 **`1.8 GB`** 系统分区的元凶清单：

| 占用目录 / 文件 | 占用大小 |
|---|---|
| `portable_tool_bundle` | `743.6M` |
| `win11_theme_pack` | `211.5M` |
| `download_manager` | `186.7M` |
| `desktop_assets_pack` | `146.8M` |
| `desktop_client_setup.exe` | `126.3M` |
| `screen_recording.mp4` | `94.1M` |
| `media_app_arm.apk` | `54.6M` |

**推论**：系统分区 `overlayfs` 被上述 7 个历史存放项塞满至 100%，导致任何需要分配新数据块的写入都会在创建 0 字节文件节点后触发 `ENOSPC`。

## 根因机理

在 Linux `overlayfs` 文件系统与 Lucky WebDAV 实现的交互下，磁盘满载被逐层映射为一套极具迷惑性的 HTTP 现象：

1. **为什么「能建空文件、能删改名、写不进内容」**：创建文件目录项（`open`/`O_CREAT`）仅需占用少量元数据空间；当随后的 `write()` 系统调用试图分配数据块时，内核返回 `ENOSPC`（`No space left on device`），导致文件以 `0` 字节状态遗留在目录中。Lucky WebDAV 服务捕获写失败异常后统一返回 HTTP `405`（或 `500`），而 `DELETE` / `MOVE` / `PROPFIND` / `GET` 不需要新分配数据块，因而保持完全正常。

| 客户端操作 / HTTP 方法 | 实测表现 | 底层机理 |
|---|---|---|
| `PUT`（上传文件） | 返回 `405`，残留 0 字节空壳 | 建目录项成功，写文件内容触发 `ENOSPC`，被 Lucky 映射为 `405` |
| `MKCOL` / `COPY` | `MKCOL` 报 `405` / `COPY` 报 `500` | 均涉及新数据或新目录块落盘，遭遇空间不足 |
| `DELETE` / `MOVE` / `PROPFIND` / `GET` | 全部正常 | 仅读取或调整现有元数据，不消耗新空间 |
| 仅 `config.bin` 上传成功 | 完整写入 `12460` 字节 | 资源管理器逐个文件复制，该小文件于 `22:09:23` 刚好挤进最后残余空隙，随后可用空间彻底归零 |

2. **路由器的额外风险**：`overlayfs` 分区 100% 占满不仅阻断 WebDAV，还会直接导致路由器无法保存新配置、无法安装插件以及固件升级失败，严禁将用户网盘数据存放在系统根分区下。

## 处理方案

因为 `/mnt/mmcblk0p27` 尚有 `91.4G` 空闲空间，唯一合理且长期稳定的方案是将 `/网盘` 数据完整迁移至大容量分区，并修正 `Lucky#2` 的 WebDAV 本地挂载路径：

1. **备份/前置核对**：迁移前确认 `/mnt/mmcblk0p27` 可用容量充足（`91.4G`），并记录原 WebDAV 用户的挂载配置，避免误删尚未验证的 0 字节异常占位文件以外的数据。
2. **搬迁数据至 `109 GB` 大容量分区**：在 `Lucky#2`（`admin2.home.example.com:8443`）Web 终端执行迁移并验证 `/overlay` 释放状态：

```sh
mkdir -p /mnt/mmcblk0p27/网盘
mv /网盘/* /mnt/mmcblk0p27/网盘/
df -h /
```

3. **更新 WebDAV 挂载点路径**：进入 `Lucky#2` 后台 → WebDAV → 编辑对应账号 → 将挂载点 `网盘` 的本地路径由 `/网盘` 修改为 `/mnt/mmcblk0p27/网盘` → 保存配置。

**回滚方法**：若需回退挂载配置，仅需在 `Lucky#2` WebDAV 用户设置中将本地路径改回 `/网盘` 并保存（注意：**切勿将 1.8 GB 数据移回 `/overlay`**，以免再次写满系统分区）。

### 独立遗留问题：`>= 50 MB` 大文件仍受 Windows WebClient 限制

存储空间恢复后，客户端侧仍有两项 Windows 资源管理器 / WebClient 固有约束需注意（与本次 `overlayfs` 写满相互独立）：

- **单文件 50 MB 上限**：Windows WebDAV 重定向器（WebClient 服务）默认注册表限额如下，导致多个超过 `50 MB` 的视频与固件包（`74.6M` 至 `157M`）无法直接通过映射盘拖入：

```text
HKLM\SYSTEM\CurrentControlSet\Services\WebClient\Parameters
  FileSizeLimitInBytes = 50000000   (约 47.68 MiB)
```

- **改进与替代传输建议**：管理员权限调大 `FileSizeLimitInBytes` 并重启 `WebClient` 服务可缓解，但 WebClient 协议本身永远无法处理 `> 4 GB` 的文件；且 Windows 资源管理器在 WebDAV 根目录无法直接新建文件夹（`MKCOL` 路径受限），需先建好目录再传。针对大文件场景，更推荐改用 `rclone` 或启用 Lucky 内置的 FTP / FileBrowser 模块（这两个模块当前均处于关闭状态）。

## 验证与复核

| 验证项目 | 修复前状态 | 修复后状态 |
|---|---|---|
| 路由器根分区 `overlayfs:/overlay` | 已用 `1.8G / 1.9G`（`100%`，可用 `0`） | 迁移后空间释放，可用容量恢复正常 |
| 挂载目标分区写入实测 | `dd` 报 `No space left on device` | `dd if=/dev/zero of=/mnt/mmcblk0p27/网盘/.__wtest bs=1k count=64 && rm -f /mnt/mmcblk0p27/网盘/.__wtest` 正常完成 |
| WebDAV 小文件上传 | 返回 `405` 并残留 0 字节文件 | 上传正常落盘，不再产生 `405` 与 0 字节空壳 |

## 排除项与可复用经验

- **排查过程中已排除的猜想**：

| 排查猜想 | 排除依据 |
|---|---|
| Windows WebClient 的 50 MB 限制 | 该限制确实存在，但属于独立的第二个问题；本次故障下小至 100 字节的文件也全部变 0 字节，与单文件大小无关 |
| 反代 Host 头 /「使用目标地址Host」 | 主网关对 `DELETE`/`MOVE`/`PROPFIND` 转发正常，`405` 响应体 `Method Not Allowed` 为后端 WebDAV 原文，且 `18080` 规则全字段中根本没有该开关 |
| WebDAV 只读权限 | 后端用户配置明确为 `Writable: true` + `Modify: true`，Lucky 未置为不可写 |
| 反代缓存 / CorazaWAF | 主网关该条规则 `CacheEnabled=false`、`CorazaWAF=false` |
| Windows 显示的 `21.5 GB` 剩余空间 | 属于 WebDAV 客户端失真汇报，以路由器本地 `df -h` 为准（实际可用 `0`） |
| 挂载点缓存 / 重新挂载 | 客户端重新挂载前后写入失败行为完全一致 |

- **可复用核心排障原则**：遇到 WebDAV「能建空文件、能删能改名、就是写不进内容」时，第一件事就是登录宿主机执行 `df -h` 与 `findmnt -T <路径>`，切勿相信 WebDAV 客户端报出的剩余空间，更不要把网盘目录直接挂在路由器 `overlayfs` 上。
- **快速诊断命令集**：

```sh
# 1. 在存储宿主机上核对真实磁盘余量与挂载分区
df -h
findmnt -T /网盘

# 2. 直接验证存储层写入（测试后清理临时文件）
dd if=/dev/zero of=/网盘/.__wtest bs=1k count=64 && rm -f /网盘/.__wtest
```

```powershell
# 3. 从 Windows 侧对比协议层 OPTIONS 与写入方法支持情况
curl.exe -k -u <用户>:<密码> -X OPTIONS https://<域名>:18080/ -D -
```

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
