# VERIFY.md — 校验记录

> 历史记录说明：第 6/7/8 节写于 2026-11-29～12-06，其中“Bilibili.module 不存在/无脚本”“Loon/Surge 合集无 [Rule]”“Surge 使用 - reject-200 格式”等均为当时状态；这些遗留问题已在第 9 节（2026-12-19）修复并重新校验。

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

## 9. 2026-12-19 补充：喜马拉雅/菜鸟/Bilibili 开屏修复校验

### 9.1 根因证据

- **Bilibili**
  - 原 `QuantumultX/rewrite/Bilibili.qxrewrite` 的 hostname 为 `ap?.bilibili.com, ap?.biliapi.net, ...`，不包含 `app.bilibili.com`，导致所有匹配 `https://app.bilibili.com/...` 的开屏/推荐/我的规则从未进入 MITM。Loon/Surge 的 `Bilibili` 模块 hostname 已有 `app.bilibili.com`，但 QX 版没有。
  - 原规则引用的 `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/script/bilibili/bilibili_plus.js` 实测 404（2026-11-29、2026-12-19 两次）。
  - 实时探测（2026-12-19，无登录参数）验证接口存在与响应结构：
    - `https://app.bilibili.com/x/v2/splash/list?...` → `{"code":0,"data":{...,"splash_request_id":...}}`
    - `https://app.bilibili.com/x/v2/splash/show?...` → `{"code":0,"data":{"show":[],"splash_request_id":...}}`
    - `https://app.bilibili.com/x/v2/splash/event/list2?...` → `{"code":0,"data":{"event_list":[],"account":{}}}`
  - 现行 `splash/show` 返回 `data.show` 数组（而不是旧脚本只 `delete body.data.show` 的单一对象），需同时处理 `splash/list`、`splash/show`、`splash/event/list2`；另据 ZJ-zhangcn 2026-12-19 `Stash-AdBlock`（iPhone 9.22.0 真机 + 9.24.0 IPA）证据，9.22+ 新增品牌开屏/广告接口 `advertise/home`、`advertising_position`、`v2/splash/brand/config(/page)`，备用域 `app.biliapi.net`。
  - 修复：QX 开屏三接口用 `jsonjq-response-body` 清空 `data.list/data.show/data.event_list`、保留 max_time 等字段（不依赖脚本）；Loon/Shadowrocket 用 `reject-dict` 返回空 JSON；Surge 的 URL Rewrite 按官方手册只支持 header/302/307/reject，改用 `[Body Rewrite] http-response-jq` 清空三数组（保留 max_time 等字段）；独立品牌接口 QX/Loon/Shadowrocket 用 `reject-dict`，Surge 用 `_ reject`；QX MITM 补 `app.bilibili.com`、`app.biliapi.net`、`grpc.biliapi.net`；feed/tab v2 改用 app2smile `bilibili-json.js`，story/旧 tab/mine/动态/追番/直播改用 zqzess 备份 `bilibili_plus.js`；新建 `Shadowrocket/module/Bilibili.module`。
- **喜马拉雅**
  - 原域名级 REJECT 只存在于 QX 分流 list 与 Shadowrocket 模块；Loon `Ximalaya.plugin`、Surge `Ximalaya.sgmodule` 及其两个 FirstClass 合集没有 `[Rule]` 段，只依赖 MITM URL Rewrite，QUIC/UDP 或未 MITM 时直接放行。
  - 原名单缺 fmz200 2026-11-11 版的 `open.ximalaya.com`、`upos-app.ximalaya.com`。
  - 修复：Loon/Surge/Shadowrocket 的 Ximalaya 单文件与 FirstClassAdBlock 合集全部补 11 条域名级 REJECT（adsehera/adse.wsa/adbehavior/adbehavior.wsa/ad.ximalaya.com/adse.ximalaya.com/adse-v2.ximalaya.com/open/upos-app/location/xdcs-collector）；QX 分流 list 补 open/upos-app；QX/QX 合集 rewrite 的兜底正则补 adse-v2/adsehera/adbehavior.wsa/open/upos-app；MITM 显式补 gslbali/search/searchwsa/mobile/mobilehera/mobwsa/m/mwsa/live/livewsa 与 `*.xmcdn.com`（保留 `*.xima*.*` 兼容旧脚本 rewrite）。
- **菜鸟**
  - 原通用规则 `nbnetflow\.ads\.` 要求 `ads` 后必须有点，无法匹配无后缀配置/开屏接口 `.../gw/mtop.cainiao.guoguo.nbnetflow.ads`（ZJ-zhangcn 2026-12-18 实测；fmz200 2026-11-11 Surge 也单独写了 `guide-acs...nbnetflow.ads - reject`）。
  - 聚合 SDK 域名拦截此前只在 QX list + Shadowrocket 模块；Loon/Surge 的 Cainiao 单文件与合集没有 `[Rule]`，且穿山甲只列了 `1.com` 一个集群。
  - 修复：QX/AllInOne、Loon、Shadowrocket 的 Cainiao 段在通用规则前加 `cainiao.com` 与 `taobao.com` 网关两条 nbnetflow.ads 裸接口 `reject-dict`，Surge 按官方手册用 `_ reject`；Loon/Surge 单文件及合集补贴 SDK 域名级 REJECT；QX list 同步。穿山甲按已知四集群逐条：`pangolin-sdk-toutiao.com`、`pangolin-sdk-toutiao1.com`、`pangolin-sdk-toutiao2.com`、`pangolin-sdk-toutiao-b.com`，另加素材域 `pglstatp-toutiao.com`；优量汇用 `gdt.qq.com` 后缀 + `sdk.e.qq.com`、`sdkquic.e.qq.com`，不动 `qq.com` 主域。

### 9.2 自动校验（2026-12-19）

- 目标 QX 文件（Bilibili/Cainiao/Ximalaya/AllInOne 的 rewrite 与 snippet）：逐行解析生效规则，正则可编译、动作合法、每个文件 hostname 仅 1 行；4 个 rewrite 与同名 snippet 内容完全一致；目标文件已无 blackmatrix7 404 链接。
- QX 分流 list：逐行格式合法；新增域名均存在且唯一。
- 12 个目标模块文件（Loon/Surge/Shadowrocket × Bilibili/Cainiao/Ximalaya/FirstClass 合集）：段结构完整；目标 [Rule]/URL Rewrite 规则存在；MITM 含所需显式主机；Shadowrocket 目标文件 URL Rewrite 均为社区验证的 `- reject...` 形式（无残留 `reject... header`）；Surge 目标文件 URL Rewrite 只使用官方支持的 `_ reject` 类型，Bilibili 开屏另有 `[Body Rewrite] http-response-jq`；Loon 目标 Rewrite 均用原生无占位符语法与 `reject-dict/reject`。
- 语义回归（用 QX 规则正则匹配样例 URL）：
  - Bilibili（QX 规则）：`splash/list|show|event/list2` 在 `app.bilibili.com` 与 `app.biliapi.net` 上首条命中 `jsonjq-response-body`；`advertise/home`、`advertising_position`、`v2/splash/brand/config(/page)` 在同一对域名上首条命中 `reject-dict`；`feed/index/story` 不被 `feed/index` 抢匹配、`tab/v2` 不被旧 `tab` 抢匹配。QX 与 Surge 的 jq 表达式相同，已用 jq 1.7 对 `{data:{max_time,min_interval,list:[..],show:[..],event_list:[..],splash_request_id}}` 测试：三个数组被清空，`max_time/min_interval/splash_request_id` 保留、完整 JSON 有效。
  - 菜鸟：无后缀 `nbnetflow.ads`（cainiao.com/taobao.com）首条命中 `reject-dict`；`nbnetflow.ads.index.cn` 与 `guoguo.ads.click.reply.cn` 命中旧/新通用 `reject-200`。
  - 喜马拉雅：adse、adse-v2、adse.wsa、adsehera、adbehavior、adbehavior.wsa、ad、open、upos-app、xdcs-collector 均命中 `reject`；正常 `mobile.ximalaya.com/discovery-feed/v1/mix` 仍走脚本。
- 合计 1396 项断言（含 Loon/Surge/Shadowrocket 语法、Surge jq 实跑、QX 规则样例匹配），0 错误。

### 9.3 脚本可达性（curl -L，2026-12-19）

全部 HTTP 200：

| 脚本 | 状态 |
|---|---|
| NobyDa Bili_Auto_Regions.js | 200 |
| zqzess backup bilifj.js | 200 |
| zqzess backup bilibili_plus.js | 200 |
| app2smile bilibili-json.js | 200 |
| ddgksf2013 ximalaya_json.js | 200 |
| ddgksf2013 cainiao_json.js | 200 |
| ddgksf2013 amdc.js | 200 |

### 9.4 未做 / 使用注意

- 仍未在真机 iOS + 最新版各 APP 上实测（无设备环境）。开屏广告有预缓存：更新规则后必须强杀 APP、清缓存或卸载重装后再测；首次冷启动若仍有已缓存素材，属预期，第二轮应消失。
- Bilibili 的 QX `jsonjq` / Loon/Shadowrocket `reject-dict` / Surge `[Body Rewrite]` 方案均依赖 MITM 证书信任与 `hostname` 含 `app.bilibili.com`、`app.biliapi.net`；若 App 启用了证书固定（当前版本未发现），需改用官方/原厂方案。
- Shadowrocket 的脚本行语法沿用项目原风格；若你的 Shadowrocket 版本对 `[Script]` 行解析有差异，请优先用原厂模块（fmz200/app2smile）验证，开屏的 `[URL Rewrite] - reject-dict` 与 `[Rule]` 域名拦截不依赖脚本。
- 聚合广告 SDK 会换备用域名，域名拦截需持续观察日志补充；`gdt.qq.com` 后缀只覆盖腾讯广告域，不影响 `qq.com` 主域。

- 2026-12-19 追加：查阅 Surge 官方手册（manual.nssurge.com/http/url-rewrite.html 与 http/body-rewrite.html）：Surge `[URL Rewrite]` 只有 header/302/307/reject 四类，Reject 模式占位符为 `_`；原项目 Surge 模块里机械转换的 `- reject-200`/`- reject-dict` 并不是合法 URL Rewrite 类型。已把 Surge 的 Bilibili/Cainiao/Ximalaya/FirstClass 四个目标模块的 URL Rewrite 统一修为 `_ reject`；Bilibili 开屏改用 Surge 官方 `[Body Rewrite] http-response-jq`（iOS 5.14+ / Mac 5.9+）。Loon 官方文档确认 `[Rewrite]` 原生支持 `reject-dict`（返回 200 `{}`），Loon Bilibili 已从 Surge 风格 `[URL Rewrite]` 改为 Loon 原生 `[Rewrite]`。
