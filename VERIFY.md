# VERIFY.md — 校验记录

校验日期：2026-11-28。校验对象：本包全部 QuantumultX/rewrite/*.qxrewrite、snippet/*.snippet、rules/FirstClassAdBlock.list。

## 1. 语法格式校验（脚本自动检查）

检查方法：逐行解析——非注释行必须匹配 `^pattern url <action> ...`、`hostname = ...` 或分流 `host,...` 格式；action 必须在 QuantumultX 已知集合内（reject / reject-200 / reject-img / reject-dict / reject-array / script-response-body / script-request-body / jsonjq-response-body / response-body / url-and-header 等）；pattern 用正则编译验证可编译性。

结果：**0 个错误**。
- AllInOne_FirstClass.qxrewrite：生效规则（` url ` 行）共 116 条（含量注释掉的源规则不计），hostname 仅 1 行、共 39 个主机名。
- FirstClassAdBlock.list：93 条分流规则，全部符合 `HOST|HOST-SUFFIX|HOST-KEYWORD,域名,REJECT` 格式（含量 UC 浏览器段）。

## 2. hostname 去重/冲突

- 单 APP 文件内：无重复 hostname。
- AllInOne：39 个 hostname 已去重合并为一行。跨 APP 无同一主机名被两个 APP 以不同规则重复声明的情况；注意以下共享/宽泛项：
  - 喜马拉雅用源规则的通配 `*.xima*.*`、`*.xmcdn.*`（ddgksf2013 原文如此），范围宽，已在 README 标注。
  - 菜鸟 hostname 含 `*.cainiao.com` 及阿里系 `guide-acs.m.taobao.com`，与闲鱼的 `acs.m.goofish.com` 不重叠，但菜鸟的 amdc 脚本与闲鱼的 amdc 处理都作用于阿里调度域名——同时启用两文件时 amdc 相关行可能重复匹配（闲鱼 ddg 版含 amdc 脚本行、菜鸟亦含），QuantumultX 取先匹配者，一般不报错；如遇阿里系 APP 异常，先停用其中一个。

## 3. 脚本 URL 可达性抽查（curl -I，2026-11-28）

全部返回 HTTP 200：

| 脚本 | 状态 |
|---|---|
| fmz200 Scripts/xiaohongshu/xiaohongshu.js | 200 |
| fmz200 Scripts/quark.js | 200 |
| fmz200 Scripts/youdao/dict-youdao-ad.js | 200 |
| fmz200 Scripts/cainiao/cainiao.js（备选源脚本，本包菜鸟采用 ddg 版，未直接引用） | 200 |
| fmz200 Scripts/xianyu/xianyu_ads.js（备选源脚本，未直接引用） | 200 |
| ddgksf2013 Scripts/ximalaya_json.js | 200 |
| ddgksf2013 Scripts/keepStyle.js | 200 |
| ddgksf2013 Scripts/cainiao_json.js | 200 |
| ddgksf2013 Scripts/amdc.js | 200 |
| app2smile js/qq-news.js | 200 |
| Maasea Script/WeRead/weread.js | 200 |
| ishowshu/qx script/goofish.js（fmz 闲鱼备选源引用） | 200 |

注：可达性只证明脚本文件在线，不证明其逻辑对当前最新版 APP 仍有效——APP 改版后规则失效是这类规则的常态，失效时按 README 的排查步骤单独停用对应文件。

## 4. 来源真实性校验

- 每个生效规则文件头部都写了来源仓库与原始文件路径，逐条 URL 见 SOURCES.md，均于 2026-11-28 实际抓取原文后提取。
- 已剔除的源文件瑕疵：fmz200 UCBrowser/MojiWeather snippet 末尾的占位 `hostname = this-is-an-example.com` 及示例规则行；fmz200 MojiWeather 中过宽的 `cdn.moji.com` 等分流条目未收录。
- 降级项复核：扫描全能王（只有会员解锁脚本）、微信读书（只有 Maasea 精简脚本）、WPS（只有 2 条 reject）——均未编造任何接口或脚本。
- RuCu6/QX 仓库经 GitHub API 核查不存在（404），未引用。

## 5. 未做的校验（诚实说明）

- 未在真机 QuantumultX + 最新版各 APP 上逐个实测（无设备环境），效果描述来自源作者注释与规则内容本身。
- Loon/Surge/Shadowrocket 文件为机械转换，未逐条在对应客户端实测；jsonjq 类规则在非 QX 客户端的兼容性已在文件头标注。

## 6. 2026-11-29 补充：Shadowrocket 单模块（Bilibili / Zhihu / Weibo）

- 转换方式：与第一类单模块相同，由本包 QX/Loon/Surge 版机械转换（QX `url reject(-dict|-200)` → `reject(-dict|-200) header`；QX `url script-response-body` → `[Script] http-response ... requires-body=true`），逐条数量已核对：
  - Bilibili.module：[Rule] 3 条（取自 Surge 版）+ [URL Rewrite] 5 条（取自 QX 版 reject-dict）+ [MITM] 3 个域名；脚本 0 条。
  - Zhihu.module：[Rule] 11 条（取自 Loon 版整段）+ [URL Rewrite] 14 条 + [Script] 12 条（取自 QX 版）+ [MITM] 4 个域名。
  - Weibo.module：[Script] 2 条 + [MITM] 3 个域名；无 [Rule]/[URL Rewrite]（原项目无独立微博分流）。
- 脚本可达性（2026-11-29 实测）：
  - blackmatrix7 zhihu.js（gist）200，2073 行完整脚本。
  - yichahucha wb_launch.js 200（49 行）、wb_ad.js 200（571 行）。
  - blackmatrix7 bilibili_plus.js 在原地址返回 404（browser.open 与真机浏览器两次核查一致），故 Bilibili.module 未含任何依赖该脚本的 7 条规则，仅保留域名 + 重写拦截；NobyDa 地区/1080P 3 条（非去广告）与 Surge 版 biliintl SEA 302 规则也未收录。脚本恢复后可再补。
- 未在真机 Shadowrocket 上实测这 3 个模块（与第 5 节相同口径）。

## 7. 2026-12-06 补充：菜鸟广告接口更名（guoguo.ads.*）

- 证据来源：用户真机 Shadowrocket 日志（2026-12-06），实测请求 `https://netflow-reply-mtop.cainiao.com/gw/mtop.cainiao.guoguo.ads.click.reply.cn/1.0?...`，证明新版菜鸟广告接口已由 `mtop.cainiao.guoguo.nbnetflow.ads.*` 更名为 `mtop.cainiao.guoguo.ads.*`，且网关主机出现 `netflow-reply-mtop.cainiao.com`（落在已有 MITM 通配 `*.cainiao.com` 内，无需改 hostname）。
- 本次修改：在 10 个文件的菜鸟段各新增 2 条 reject-200（cainiao.com / taobao.com 网关），旧 nbnetflow.ads 规则全部保留：
  - Shadowrocket：`module/FirstClassAdBlock.module`、`module/Cainiao.module`（`reject-200 header` 格式）
  - QuantumultX：`rewrite/AllInOne_FirstClass.qxrewrite`、`rewrite/Cainiao.qxrewrite`、`snippet/AllInOne_FirstClass.snippet`、`snippet/Cainiao.snippet`（`url reject-200` 格式；snippet 与 qxrewrite 内容一致，按 README 的同源约定同步）
  - Loon：`Plugin/FirstClassAdBlock.plugin`、`Plugin/Cainiao.plugin`（`reject-200` 格式）
  - Surge：`Module/FirstClassAdBlock.sgmodule`、`Module/Cainiao.sgmodule`（`- reject-200` 格式）
- 自检：逐文件回读菜鸟段，新增 2 条各出现 1 次、无重复行；[URL Rewrite]/[Rewrite]/[Script]/[MITM] 段结构完整，新增规则均位于菜鸟段内、紧随原 nbnetflow.ads.mshow 规则之后。
- 未实测：新规则尚未在真机验证拦截效果（需用户更新模块后打开菜鸟确认开屏/广告位变化），与第 5 节相同口径。

## 8. 2026-12-06 补充：聚合广告 SDK 缺口补拦（穿山甲备用域名 + 优量汇 QUIC）

- 证据来源：用户真机 Shadowrocket 全量日志（2026-12-06 20:53 菜鸟冷启动），同一秒内多个广告 SDK 并发请求，证开屏为聚合竞价下发。其中 `api-access.pangolin-sdk-toutiao1.com:443` 为 HTTPS 直连放行（现有重写模式仅匹配 `pangolin-sdk-toutiao.com`）；`sdkquic.e.qq.com`、`v3.gdt.qq.com`、`c3.gdt.qq.com` 为 UDP（QUIC）放行，`sdk.e.qq.com`、`mi.gdt.qq.com` 为 HTTPS 放行。同批日志中穿山甲主域名 api-access.pangolin-sdk-toutiao.com、zijieapi、pglstatp 及菜鸟 batch.show.v2/mshow 均已被现有规则拒绝。
- 本次修改：新增 6 条域名级 REJECT（DOMAIN-SUFFIX pangolin-sdk-toutiao1.com；DOMAIN sdk.e.qq.com、mi.gdt.qq.com、v3.gdt.qq.com、c3.gdt.qq.com、sdkquic.e.qq.com），落在 3 个文件：
  - Shadowrocket：`module/FirstClassAdBlock.module`（[Rule] 段）、`module/Cainiao.module`（新建 [Rule] 段）
  - QuantumultX：`rules/FirstClassAdBlock.list`（HOST/HOST-SUFFIX 等价格式）
  - Loon `Plugin/FirstClassAdBlock.plugin` 与 Surge `Module/FirstClassAdBlock.sgmodule` 合集均无 [Rule] 规则段（只有 Rewrite/Script/MITM），本次未同步，已在此注明。
  - 未加日志中出现的其他 SDK 域名（ssp.iytcdn.com、sdk.1rtb.net、ubix 系），不在本次用户同意范围。
- 自检：逐文件回读，6 条新规则各出现 1 次、无重复、未改动任何已有规则；Shadowrocket 两个模块段结构完整。
- 未实测：新规则尚未在真机验证（需用户更新模块后多次冷启动菜鸟观察开屏频率），与第 5 节相同口径。
