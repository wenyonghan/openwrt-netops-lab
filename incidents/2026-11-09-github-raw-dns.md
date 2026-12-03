# `raw.githubusercontent.com` 被 DNS 污染导致插件市场读取失败

> 时间：`2026-11-09 15:37 (+08:00)`（发现时间未精确记录；依据：`/etc/dnsmasq.conf` mtime `2026-11-09 15:37`）
> 主机：`main-gw`（后端 Web/API 网关容器） ｜ 影响：插件市场 GitHub 源可检索 353 个仓库但全部读取失败 ｜ 状态：`已解决`

## 现象

后端 Web/API 网关服务的插件市场列表虽能检索到 **353 个仓库**，但打开任意仓库或读取其元数据（如请求 `https://raw.githubusercontent.com/example-org/auth-export-plugin/main/package.json`）均立即失败并报错：

```text
dial tcp 0.0.0.0:443: connect: connection refused
```

该故障的直接原因为宿主机上游 ISP DNS 对 `raw.githubusercontent.com` 返回污染地址 `0.0.0.0` 与 `::`，导致容器继承宿主机 DNS 后建连本地回环并被拒绝。

## 排查与定位

### 1. 探测宿主机 DNS 解析结果

报错目标地址指向 `0.0.0.0:443` 而非公网超时，属于典型的 DNS 返回空洞地址症状。在 `main-gw` 上直接向本机 `dnsmasq` 发起解析验证：

```sh
nslookup raw.githubusercontent.com 127.0.0.1
# 返回 A 记录 0.0.0.0，以及 AAAA 记录 ::
```

由此确认污染发生在本机 `dnsmasq` 向上游递归的解析环节。

### 2. 追踪上游污染来源与容器传播路径

检查 OpenWrt WAN 侧 DNS 配置，`dnsmasq` 默认将域名转发至上游 ISP DNS（`198.51.100.53`），拿到被篡改的 `0.0.0.0` 与 `::` 后原样返还给宿主机与继承宿主机 DNS 的业务容器，因此容器内部同样解析失败。

### 3. 比对同类出网依赖划定边界

- 同步测试 `github.com`，表现为「可解析但 TCP 连不通」，与 `raw.githubusercontent.com` 属于同一类上游出网受限问题。
- 验证插件安装与更新流程依赖的 `npmjs` 源，全程解析和拉取均正常，未受该污染影响。

## 根因机理

上游 ISP DNS（`198.51.100.53`）针对 `raw.githubusercontent.com` 下发污染应答：IPv4 A 记录返回 `0.0.0.0`（导致 Go HTTP 客户端立即向本机回环发起 `443` 端口建连并收到 `connection refused`），IPv6 AAAA 记录返回 `::`（导致双栈探测的 IPv6 路径同样必然失败）。

在 OpenWrt 环境中，如果仅靠 UCI `hostrecord` 为该域名绑定静态 IPv4，而不同时在 `dnsmasq` 中截断向上游转发的查询请求，客户端发起的 AAAA 记录查询仍会被转发给 `198.51.100.53` 并取回污染的 `::` 地址。因此必须在本地固定可用 A 记录的同时，通过域名级 `local=/raw.githubusercontent.com/` 阻断该域名向上游转发查询。

## 处理方案

在修改 OpenWrt DHCP / DNS 配置时，需注意 UCI 配置转换机制的语法陷阱，两种写法对比如下：

| 配置方式 | `dnsmasq` 实际生成内容 | 影响与选型结论 |
|---|---|---|
| 将第二个 `local=` 写入 UCI `dhcp.@dnsmasq[0].local` 列表 | `local=/lan/ /raw.githubusercontent.com/` | OpenWrt 会拼接出带空格的非法格式，导致 `dnsmasq` 启动直接失败，**造成全内网断 DNS**（严禁使用） |
| **UCI `hostrecord` + `/etc/dnsmasq.conf` 单独追加一行（采纳）** | 保持 UCI 默认 `local` 不变，`/etc/dnsmasq.conf` 单独写入 `local=/raw.githubusercontent.com/` | 语法安全可控，同时实现固定 IPv4 解析与抑制上游污染 AAAA |

**实施步骤（改前备份 `/etc/dnsmasq.conf` 并记录 `uci show dhcp` 输出）**：

1. 通过 UCI 为 `raw.githubusercontent.com` 配置当时实测可用的 IPv4 `hostrecord`：

```sh
uci show dhcp | grep hostrecord
# dhcp.@hostrecord[0]=hostrecord
# dhcp.@hostrecord[0].name='raw.githubusercontent.com'
# dhcp.@hostrecord[0].ip='<当前可用 IP>'
```

2. 在 `/etc/dnsmasq.conf` **单独追加一行**抑制上游错误 AAAA 转发：

```text
local=/raw.githubusercontent.com/
```

3. 重启 `dnsmasq` 服务（`/etc/init.d/dnsmasq restart`）使配置生效。

**回滚方法**：删除 UCI 中新增的 `@hostrecord` 条目，恢复 `/etc/dnsmasq.conf` 备份并重启 `dnsmasq` 即可还原。

## 验证与复核

- 宿主机 `main-gw` 与业务容器内重新执行 `nslookup raw.githubusercontent.com`，均返回正确的可用 IPv4 地址，不再出现 `0.0.0.0` 与 `::`。
- 在容器内实测拉取插件仓库 `package.json`，返回 HTTP `200`：

```sh
docker exec app-gateway curl -sS -o /dev/null -w '%{http_code}\n' \
  https://raw.githubusercontent.com/example-org/auth-export-plugin/main/package.json
# 200
```

- 返回插件页重新搜索并加载详情，353 个 GitHub 仓库均恢复正常读取；插件通过 `npmjs` 的安装与更新保持畅通。

## 排除项与可复用经验

- **已排除的非根因项**：插件市场索引抓取逻辑故障（列表已成功检索 353 个仓库）及 `npmjs` 注册表异常（全程正常可用）。
- **可复用避坑要点**：
  - **严禁将多个域名塞入 UCI `dhcp.@dnsmasq[0].local` 列表**：在 OpenWrt 下自定义域名级 `local=` 规则必须逐行独立写入 `/etc/dnsmasq.conf`。
  - GitHub `raw` 域名解析走 CDN，静态绑定的 A 记录 IP 未来可能失效；若再次无法读取，需重新探测可用边缘 IP 并更新 `hostrecord`。
  - UCI `hostrecord` 与 `/etc/dnsmasq.conf` **不在应用反代配置备份范围内**，OpenWrt 固件升级或重刷恢复配置后务必主动复查这两处配置。
- 架构设计：[../architecture.md](../architecture.md) ｜ 索引：[./README.md](./README.md)
