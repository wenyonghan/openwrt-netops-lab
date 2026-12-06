# EasyTier 从纯 C/S 中转演进为按需 Mesh（`lazy_p2p`）及容器独立 DNS 解耦

> 时间：`2026-12-06 (+08:00)`（依据：`main-gw` EasyTier 配置库、Docker Compose 编排、`tcpdump` 抓包与 `easytier-cli` 验收记录）
> 主机：`main-gw`（iStoreOS 24.10.8 / Docker / EasyTier 2.6.4） ｜ 影响：外网多端互访强制绕行家庭上行带宽与宿主机网络模式下 STUN 解析依赖本地 `dnsmasq` ｜ 状态：`已解决`

## 现象

前期为了规避“网关仅做辅助打洞节点时，内网无客户端主机与外网终端 P2P 强依赖双方 NAT 类型”的问题，在 `main-gw`（拥有公网双栈 IPv4/IPv6 与 `11010` 端口放行，同时通过 `proxy_cidrs` 对外宣告 `192.168.100.0/24` 子网代理）上部署了纯 C/S 中转模式。随着多台笔记本与移动端接入，暴露出两类工程问题：

1. **外网多端互访全部绕行家中宽带上行**：在纯 C/S 模式下，全网节点开启了 `disable_p2p=true` 及全部打洞禁用开关，导致两台外网终端互访时也必须经家庭宽带上传中转，平白增加延迟并占满家庭上行带宽。
2. **宿主机网络模式容器强耦合本地 `dnsmasq` 与 STUN 超时风险**：`easytier-core` 容器采用 `network_mode: host` 继承宿主机 `/etc/resolv.conf`（`127.0.0.1`），导致内置海外/国内 STUN 域名解析完全绑定主路由本地 DNS 规则与缓存策略；尝试通过环境变量或命令行 `--stun-servers` 覆盖时，`easytier-cli stun` 仍出现超时异常。

## 排查与定位

### 1. 核查 EasyTier 配置库与拓扑角色边界

检查 `easytier-web` 持久化数据库（`/mnt/data/apps/easytier-web/data/et.db`）的 `user_running_network_configs`：

- `main-gw`（`10.126.126.1/24`）仍保留 C/S 全套禁用开关：`disable_p2p: true`、`disable_udp_hole_punching: true`、`disable_tcp_hole_punching: true`、`disable_sym_hole_punching: true`。
- **拓扑角色澄清**：由于 `main-gw` 本身直接在 `et_tun0` 侧作为三层网关与外网终端建立 `udp,tcp` 直连隧道，并向局域网下发 `10.126.126.0/24` 路由，**家中内网主机 ↔ 外网终端** 这条主链路天然只经过一跳公网网关、不受对端 NAT 类型限制；真正受 `disable_p2p` 制约的，其实是 **外网终端 ↔ 外网终端** 之间的互访直连。

### 2. 验证 `--config-server` 模式下的 STUN 覆盖行为与容器 DNS 耦合

在测试为 `easytier-core` 传入 `ET_STUN_SERVERS` 环境变量及 `--stun-servers` 命令行参数后，使用 `tcpdump` 观察 `pppoe-wan` 出站探测包：

```sh
tcpdump -ni any -c 25 "port 3478 or port 3479"
```

1. **配置服务器优先级高于 CLI/Env**：在 `--config-server` 模式下，`easytier-core`（以及独立运行的 `easytier-cli stun`）会忽略 `ET_STUN_SERVERS` 与命令行 `--stun-servers`，继续使用内置 STUN 服务器列表并发起 DNS 解析。
2. **`network_mode: host` 继承宿主机 `127.0.0.1` 解析栈**：由于容器未单独挂载解析文件，所有内置 STUN 域名均发往宿主本地 DNS（`127.0.0.1`）；一旦宿主机本地 `dnsmasq` 存在过滤、上游慢响应或特殊分域规则，就会直接影响隧道控制面的 STUN 公网地址识别与连通性自检。
3. **直连公共递归 DNS 验证**：在网关宿主机上使用国内公共 DNS（`223.5.5.5`）对内置 STUN 域名逐一探测，全部可在毫秒级返回真实 IPv4 / IPv6 地址，且 `fw4` 防火墙未配置强制劫持容器出站 `53` 端口的规则。

## 根因机理

1. **纯 C/S 与“网关兜底 + 外网按需 Mesh（`lazy_p2p`）”的差异**：
   - 纯 C/S 将所有跨端流量一刀切收拢到网关转发，适合临时排障但不适合多外网节点常驻互访。
   - 切换为“主路由放开标准 P2P + 外网终端开启 `lazy_p2p`”后：外网设备平时仅维持与 `main-gw` 的一条隧道，零后台打洞开销、不消耗移动端电量与 NAT 表项；当两台外网设备实际发生互访流量时，前序数据包由 `main-gw` 无感兜底转发，同时后台触发 UDP/TCP/对称 NAT 打洞，建连成功后自动升级为端到端直连（`DIRECT`）。
2. **宿主网络模式容器的 DNS 平面独立性**：在多业务共存的嵌入式软路由上，核心隧道守护进程即使运行在 `network_mode: host` 下，也不应强绑定服务于局域网终端的本地 `dnsmasq` 策略；通过只读挂载独立的 `/etc/resolv.conf`，即可在不改动路由器全局 DNS 架构的前提下彻底解耦隧道控制面解析。

## 处理方案

| 方案 | 做法 | 代价 / 风险 | 结论 |
|---|---|---|---|
| **按需 Mesh（`lazy_p2p`）+ 独立 `resolv.conf`** | 网关恢复非 C/S 开关，外网端开 `lazy_p2p`；容器只读挂载 `223.5.5.5` / `119.29.29.29` | 容器不走本地 `dnsmasq` 内网域解析（EasyTier 仅需公网 STUN 与 DDNS 解析，无影响） | **采用** |
| 全量主动 Mesh（全端关 `lazy_p2p`） | 所有外网终端上线即全网两两持续打洞保活 | 移动终端在复杂 NAT 下持续探测更耗电、占 NAT 会话表 | 不采用 |
| 仅依赖 `--stun-servers` 参数覆盖 | 通过 Compose 环境变量或 CLI 传自定义 STUN | `--config-server` 模式实测忽略该覆盖项，`easytier-cli stun` 仍查默认列表 | 不可行 |
| 网关子网映射隔离（`192.168.100.0/24->10.126.100.0/24`） | 为避免手机回家 Wi-Fi 冲突修改网段映射 | 改变内网日常访问习惯与既有文档/收藏夹地址 | 不采用 |

### 1. 服务端（`main-gw`）实施步骤

1. **预备安全备份**（禁止直接 `cp` 正在写入的 WAL SQLite 库）：

```sh
cd /mnt/data/apps/easytier-web
cp -a docker-compose.yml docker-compose.yml.bak.20261206
sqlite3 data/et.db ".backup 'data/et.db.bak.20261206'"
sqlite3 data/et.db.bak.20261206 "pragma integrity_check;"
```

2. **创建容器独立 DNS 文件并挂载至 `easytier-core`**：

```sh
cat <<'EOF' > data/resolv.conf
nameserver 223.5.5.5
nameserver 119.29.29.29
EOF
chmod 0644 data/resolv.conf
```

在 `docker-compose.yml` 的 `easytier-core` 服务下添加只读挂载 `- ./data/resolv.conf:/etc/resolv.conf:ro`：

```yaml
  easytier-core:
    image: easytier/easytier:latest
    container_name: easytier-core
    hostname: main-gw
    restart: unless-stopped
    network_mode: host
    cap_add: [NET_ADMIN, NET_RAW]
    environment: [TZ=Asia/Shanghai]
    devices: [/dev/net/tun:/dev/net/tun]
    volumes:
      - ./data/machine_id:/etc/machine-id:ro
      - ./data/machine_id:/root/.local/share/easytier/machine_id:ro
      - ./data/resolv.conf:/etc/resolv.conf:ro
    command: --config-server udp://127.0.0.1:22020/<CONSOLE_USER> --machine-id <MACHINE_ID>
```

3. **停服更新 `et.db` 恢复非 C/S 开关**（保留 `disable_upnp: true` 与 `enable_private_mode: true` 防未授权中转）：

```sh
docker-compose down
sqlite3 data/et.db "
UPDATE user_running_network_configs
SET network_config = json_set(
  network_config,
  '$.disable_p2p', json('false'),
  '$.disable_udp_hole_punching', json('false'),
  '$.disable_tcp_hole_punching', json('false'),
  '$.disable_sym_hole_punching', json('false')
)
WHERE id = 1;
"
sqlite3 data/et.db "pragma integrity_check;"
docker-compose up -d
```

### 2. 外网终端配置规范与回家漫游路由治理

- **外网终端（笔记本 / 手机等）**：
  - 关闭：`禁用 P2P`、`禁用 UDP 打洞`、`禁用 TCP 打洞`、`禁用对称 NAT 打洞`
  - 开启：**`按需打洞`（`lazy_p2p`）**、`启用私有模式`、`禁用 UPnP`、`仅使用物理网卡`（`bind_device`）
  - 初始节点保留 `udp://tunnel.example.net:11010` 与 `tcp://tunnel.example.net:11010`，MTU 保持 `1360`（匹配服务端 `et_tun0` `1340` 有效 MTU）。
- **回家接入 `192.168.100.0/24` Wi-Fi 防冲突约定**：`main-gw` 保持原样宣告 `192.168.100.0/24` 子网代理；手机/笔记本回到家中连上同一局域网后关闭本机 EasyTier 客户端，直接通过主路由三层透明转发互访 `10.126.126.0/24`，避免本地 TUN 与物理网卡同网段路由冲突或回环。

**回滚方法**：在 `/mnt/data/apps/easytier-web` 下执行 `docker-compose down`，恢复 `docker-compose.yml.bak.20261206` 与 `data/et.db.bak.20261206` 后执行 `docker-compose up -d` 即可退回纯 C/S 中转模式。

## 验证与复核

重启栈后依次检查容器 DNS 配置、STUN 探测结果、节点监听状态与对端连接质量：

```sh
docker exec easytier-core cat /etc/resolv.conf
# nameserver 223.5.5.5
# nameserver 119.29.29.29

docker exec easytier-core easytier-cli stun
# stun info: StunInfo {
#     udp_nat_type: PortRestricted,
#     tcp_nat_type: OpenInternet,
#     public_ip: [
#         "240e:390:4a80:c100::1",
#         "203.0.113.55",
#     ],
#     ...
# }

docker exec easytier-core easytier-cli peer
# | ipv4            | hostname    | cost  | lat(ms) | loss | rx      | tx      | tunnel  | NAT            | version         |
# |-----------------|-------------|-------|---------|------|---------|---------|---------|----------------|-----------------|
# | 10.126.126.1/24 | main-gw     | Local | -       | -    | -       | -       | -       | Restricted     | 2.6.4-8428a89d  |
# | 10.126.126.3/24 | remote-host | p2p   | 12.03   | 0.0% | 1.56 kB | 2.66 kB | udp,tcp | PortRestricted | 2.6.4-8428a89d~ |
```

确认：`easytier-cli stun` 秒级正常返回双栈真实公网地址（`tcp_nat_type: OpenInternet`，UDP 侧因 `fw4` 状态防火墙默认仅放行入站 `11010` 而对随机探测端口呈 `PortRestricted`），`et_tun0` 状态 `UP`（`mtu 1340`），外网节点 `remote-host` 维持直连 `p2p`（`12.03 ms`、`0.0%` 丢包）。

## 排除项与可复用经验

- **已排除的非根因项**：网关 `fw4` 防火墙未对出站 `53` 端口做强制劫持；`et.db` WAL 模式下通过 `sqlite3 .backup` 与停服 `json_set` 更新，数据库完整性无损。
- **可复用经验**：
  - **家庭公网网关承载 Overlay 子网代理后，外网端配 `lazy_p2p` 是最均衡的形态**：内网 ↔ 外网天然直达不受对端 NAT 约束，外网 ↔ 外网平时零探测消耗、有真实流量时再由网关兜底并平滑升级 P2P。
  - **`--config-server` 模式以服务端 JSON 为单一事实来源**：调试该模式下的参数时不要假定 CLI/Env 覆盖项必然生效，需通过抓包与 `easytier-cli` 实测确认。
  - **`network_mode: host` 容器同样需要评估 DNS 平面隔离**：为关键基础设施守护进程单独绑定只读 `resolv.conf`，可防止其与终端服务共享 `127.0.0.1` `dnsmasq` 时出现策略耦合。

- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
