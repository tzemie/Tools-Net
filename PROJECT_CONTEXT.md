# 项目上下文

更新时间：2026-10-21

## Purpose and canonical source

- Repository: [tzemie/Tool](https://github.com/tzemie/Tool). Canonical shared branch: `main`.
- Maintain VPN client configurations, routing rules, utility scripts, and documentation suitable for public sharing.
- The local working directory maps directly to the repository root. Keep the specific machine path in the local environment.
- The repository is public. Private connection details and personal context do not belong in this document.

## File index

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Maintenance instructions; read before editing |
| `PROJECT_CONTEXT.md` | Confirmed decisions, implementation status, and next steps |
| `CHATGPT_PROJECT_INSTRUCTIONS.md` | Instructions that can be copied into the ChatGPT project |
| `Loon/` | Loon configurations and routing lists under `Rules/` |
| `Loon/REVIEW.md` | Review of custom rules, local rewrites, and remote plugin declarations |
| `ClashForMihomo/` | Router-oriented Mihomo configuration; policy mapping and verification limits are in its `README.md` |
| `Quantumultx/` | Quantumult X configurations |

## 已确认决定

- 使用现有 `tzemie/Tool` 仓库共享规则、脚本和适合公开的讨论结论。
- 保留现有客户端目录和公开文件路径；新增工具按其用途单独组织。
- 维护约定集中在 `AGENTS.md`；ChatGPT 项目指令引用规则来源，避免再维护一整份重复规则。
- 每次形成有用结论后，将已确认内容整理到此文档；脚本变更在本地实施并完成相应检查。
- 同步采用显式读取、Git 提交和推送。两端产生不同修改时先比较和合并。

## 当前状态与验证边界

- 已核验仓库存在，默认分支为 `main`，当前可见性为公开。
- 本地工作目录已获取仓库现有 8 个文件，并关联 `origin/main`。
- 已准备维护规则、上下文、ChatGPT 项目指令文本和 Git 忽略规则。
- 本次接入保留原有配置与规则内容；没有对其连接效果、客户端兼容性或全部敏感信息作出验证结论。
- 文档的最新远端版本以实际成功推送的提交为准；本文件不作为 ChatGPT 项目已连接或已配置的证明。
- 本流程不提供后台实时同步，也不会自动把聊天记录转成仓库文件。

## 使用流程

1. 开始工作时读取 `AGENTS.md`、本文件和相关配置，确认所用分支及版本。
2. 将讨论中的已确认要求与未决建议分开；只有适合公开的内容进入仓库。
3. 在本地完成修改和相应检查，更新实施状态与验证结果。
4. 检查差异和待提交文件，提交并推送；核对远端提交是否一致。
5. ChatGPT 下次处理相关工作时重新读取仓库文件；使用上传副本时，单独更新副本。

## 待办

- 在目标 ChatGPT 项目中配置指向本仓库的指令，并从该项目实际读取这些文件以验证可用性。
- 根据具体需求逐项维护现有客户端配置与工具。

## 结论记录

### 2026-10-21 Loon：Tailscale 域名的分流

- 问题：Loon 本地 `[Rule]` 将 `tailscale.com`、`ts.net`、`tailscale.io` 交给 `Final Proxy`，`Loon/Rules/Direct.list` 又将同样三个域名列为直连，两处相互矛盾。
- 已确认决定：这三个域名只在 Loon 本地 `[Rule]` 维护，走 `Final Proxy`；`Direct.list` 删除这三条，保留 `IP-CIDR,100.64.0.0/10,no-resolve`。
- 依据：Loon 规则来源优先级为本地 > 插件 > 远程，`Direct.list` 中的这三条原本不生效。iOS 同一时间只运行一个 VPN，Loon 开启时 Tailscale 隧道不经过 Loon，这三条只影响 Loon 开启期间访问 Tailscale 网站和管理后台。
- 实施状态：已修改 `Loon/Rules/Direct.list`。
- 验证结果：提交前已逐行检查差异；未在设备上做连接测试。
- 待办：运行 Tailscale 的其他设备，其直连或代理在该设备所在网络的代理层另行决定。

### 2026-10-21 公开配置不再携带 MitM 证书

- 问题：Loon 与 Quantumult X 配置中带有 MitM 证书（p12）及其密码，不符合 `AGENTS.md` 第 3 节。
- 已确认决定：公开配置中的证书与密码字段留空，证书在各客户端内自行生成。
- 实施状态：已清空 `Loon/Config_kelee.conf`、`Loon/LOON_sooyaaabo`、`Quantumultx/Quan_config.conf`、`Quantumultx/Quanx.conf`、`Quantumultx/Ted_nice.conf` 中的证书与密码。
- 验证结果：提交前已检查差异并扫描全仓库，确认不再含证书内容；客户端加载未测试。
- 待办：使用这些配置的设备在客户端内重新生成并信任证书。

### 2026-12-08 Quantumult X ad-blocking subscription overlap

- The published AWAvenue Quantumult X list had 997 active entries. AdvertisingLite covered 421 of them after normalizing rule-type aliases and checking exact, suffix, keyword, and IP network matches. [AWAvenue](https://github.com/TG-Twilight/AWAvenue-Ads-Rule/blob/b70d71b65b83e0c152641bb6bb4dcf5375e286b7/Filters/AWAvenue-Ads-Rule-QuantumultX.list) · [AdvertisingLite](https://github.com/blackmatrix7/ios_rule_script/blob/0b6897dc17e0c513d25449c935a9694818e32f0c/rule/QuantumultX/AdvertisingLite/AdvertisingLite.list)
- Blackmatrix7 documents AdvertisingLite as part of its full Advertising list and recommends using each list on its own. [Advertising documentation](https://github.com/blackmatrix7/ios_rule_script/blob/master/rule/QuantumultX/Advertising/README.md#子规则排除规则)
- StartUpAds shares specific URL matches with the Baidu Maps, Baidu Netdisk, and Goofish rewrites. The specialist rewrites also define distinct URL matches. Verification used upstream files and static rule comparison. Client behavior remains unverified. [StartUpAds](https://ddgksf2013.top/rewrite/StartUpAds.conf) · [Baidu Maps](https://ddgksf2013.top/scripts/bdmap.ads.js) · [Baidu Netdisk](https://ddgksf2013.top/scripts/bdpan.ads.js) · [Goofish](https://github.com/ddgksf2013/Rewrite/blob/master/AdBlock/GoofishAds.conf)

## 后续结论记录格式

每项结论简要记录：日期、问题、已确认决定、实施状态、验证结果、待办。不要粘贴完整聊天或私人连接信息。
