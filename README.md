# Muse.Loon.rule

专为 iOS/tvOS **Loon** 设计的 **Meta Muse (`muse.ai`)** 独立分流规则仓库，解决通用 AI 规则合集浪费昂贵住宅 IP 流量及跨业务连坐污染问题。

## 一、Loon 远程规则直链（Raw）

### 1. 主力推荐版（零连坐，仅含 Muse 核心 4 域）
- **Raw 链接**：
  https://raw.githubusercontent.com/qq2292228620-svg/Muse.Loon.rule/main/Muse.list
- **包含域名**：`muse.ai`、`metaaivm.com`（云端 VM）、`metaaiusercontent.com`（用户附件/产物）、`meta.ai`（含 `hatch-api.meta.ai` 后端 API）。
- **适用场景**：日常长期使用。不劫持 `stripe.com`、`accountscenter.meta.com` 与 `auth.meta.com`，不影响全网支付与其他 Meta 产品（Quest / Instagram / Ray-Ban）。

### 2. 含 Meta 鉴权可选版（仅限无其他 Meta 产品冲突时选用）
- **Raw 链接**：
  https://raw.githubusercontent.com/qq2292228620-svg/Muse.Loon.rule/main/Muse_WithAuth.list
- **额外包含**：`auth.meta.com`、`accountscenter.meta.com`、`meta.graph.meta.com`、`ar.graph.meta.com`、`graph.facebook.com`、`b-graph.facebook.com`、`www.facebook.com`。

---

## 二、导入 Loon 步骤

### 方式 A：Loon App 图形界面导入
1. 新建或确认你的目标策略组（例如 `Muse`，绑定固定的美国或新加坡原生住宅节点）。
2. 进入 Loon **配置 -> 规则 -> 远程规则 -> 右上角 `+`**。
3. 粘贴上方 `Muse.list` 的 Raw 链接，**策略**选择你指定的策略组，开启启用开关并保存。
4. **关键排序**：在远程规则列表中，将 `Muse` 规则**拖动至所有通用 `AI`、`OverseasAI`、`Facebook`、`Proxy` 规则的上方**，确保优先命中你的指定策略组。

### 方式 B：配置文件 `[Remote Rule]` 导入
将下方 `Muse` 替换为你的实际策略组名称，置于 `[Remote Rule]` 顶部：

```ini
[Remote Rule]
https://raw.githubusercontent.com/qq2292228620-svg/Muse.Loon.rule/main/Muse.list, policy=Muse, tag=MetaMuse, enabled=true
```

---

## 三、Loon 防排队与防泄漏配套底座（Loon 3.2.3+）

仅靠分流规则无法防止 IPv6 / UDP QUIC / WebRTC 穿透暴露真实 IP，建议在 Loon 主配置中核对以下参数：

```ini
[General]
ip-mode = v4-only
# 若 5G/原生 IPv6 环境下实测 ipleak.net 仍有 IPv6 逃逸，请改为 always
ipv6-vif = off
disable-stun = true
udp-fallback-mode = REJECT
disconnect-on-policy-change = true
sni-sniffing = true
# 本地直连 DoH（仅用于解析国内直连域与代理节点域名；代理域名自动由远端节点解析）
doh-server = https://dns.alidns.com/dns-query, https://doh.pub/dns-query

[Rule]
# 阻断 QUIC（UDP:443），强制 HTTP/3 降级为 TCP 走代理（Loon 3.1.7+）
# 如需放行国内直连 App 的 QUIC，可将此条移至国内直连规则之后、代理规则之前
AND,((PROTOCOL,UDP),(DEST-PORT,443)),REJECT
```

### 使用铁律
- **注册与 1 美元验卡期**：切 Loon **全局代理（Global）** 锁死唯一住宅节点，关闭 iOS `iCloud 专用代理`，访问 https://ipleak.net 四项全绿后再打开 https://muse.ai 注册。
- **日常使用期**：切回 **规则分流（Rule-Based）**，仅由本规则将 Muse 精准分流至你指定的策略组；若遇 Token 过期重登，临时切 2 分钟全局代理完成登录即可。
