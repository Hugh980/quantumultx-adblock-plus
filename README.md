# QuantumultX 第一类 APP 广告规则增量包 (FirstClass)

基于 [zqzess/rule_for_quantumultX](https://github.com/zqzess/rule_for_quantumultX) 的目录规范制作的增量包，覆盖第一类 12 组 APP。所有生效规则均来自现行维护的开源仓库，逐条来源见 `SOURCES.md`，校验记录见 `VERIFY.md`。整理日期：2026-11-28；最近修复：2026-12-19（喜马拉雅/菜鸟/Bilibili 开屏仍出现）。

> 重要：没有可靠开源脚本来源的 APP 已降级处理并明确标注（扫描全能王、微信读书、WPS），没有编造接口。详见效果表。

## 目录

```
QuantumultX/rewrite/<App>.qxrewrite   每 APP 一个文件
QuantumultX/rewrite/AllInOne_FirstClass.qxrewrite  合并版（与单文件二选一）
QuantumultX/snippet/                  同名 snippet（内容与 qxrewrite 相同，供 snippet 导入方式）
QuantumultX/rules/FirstClassAdBlock.list  域名分流补充（REJECT）
Loon/Plugin/  Surge/Module/  Shadowrocket/module/  合集 + 单 APP 转换版（见下方说明）
README.md / SOURCES.md / VERIFY.md
```

## QuantumultX 导入步骤

方式 A（推荐，单 APP 可控）：
1. 把 `QuantumultX/rewrite/` 下需要的 `<App>.qxrewrite` 文件内容作为重写订阅添加：QuantumultX → 设置 → 重写 → 添加远程重写，填该文件的 raw 链接（把本包推到你自己的 GitHub/Gist 后）或直接把文件内容粘贴到本地重写。
2. 分流：设置 → 分流 → 添加远程分流，导入 `QuantumultX/rules/FirstClassAdBlock.list`，策略选 `reject`。
3. MITM：设置 → MITM → 生成证书并信任；把每个 qxrewrite 文件末尾 `hostname = ...` 的主机名合并进你的 `[mitm] hostname`（用合并版时直接用 AllInOne 文件末尾那一行，共 39 个）。
4. 打开 MITM 开关和重写开关。
5. **清缓存**：多数 APP（闲鱼、菜鸟、腾讯新闻开屏）需清除 APP 缓存，墨鱼源甚至要求卸载重装后首次打开前就挂好规则，否则开屏已缓存、看不到效果。

方式 B（省事）：只导入 `AllInOne_FirstClass.qxrewrite` 一个文件 + 上面的分流 list。**不要**同时启用 AllInOne 和单 APP 文件，会重复匹配。

Loon / Surge / Shadowrocket：分别导入 `Loon/Plugin/FirstClassAdBlock.plugin`、`Surge/Module/FirstClassAdBlock.sgmodule`、`Shadowrocket/module/FirstClassAdBlock.module`，或按 APP 导入同目录单文件。注意：这三份是**由 QuantumultX 版机械转换**的，QuantumultX 专属的 `jsonjq-response-body` 等语法在其他客户端兼容有限；转换版失效时，请优先使用 SOURCES.md 中原厂对应模块（fmz200 和 ddgksf2013 均提供各客户端原生版本）。

## 每 APP 效果表

| APP | 文件 | 开屏 | 信息流/首页 | 弹窗 | 来源 | 风险/备注 |
|---|---|---|---|---|---|---|
| 小红书 | Xiaohongshu | ✅ 脚本 splash_config | ✅ homefeed/videofeed 脚本 + guide reject | ✅ 惊喜盒子 reject | fmz200 | 脚本同时去图片/视频水印；评论区两条为源作者标注的实验功能；开 MITM 后如出现笔记加载异常先关此文件排查 |
| 闲鱼 | Xianyu | ✅ splash reject-200 | ✅ 首页信息流 jsonjq 过滤 | — | ddgksf2013 (Goofish) | 源要求先卸载重装；jsonjq 会裁剪首页 sections，只保留商品类，推荐流变化属预期 |
| 夸克 | Quark | △ 仅 open-cms 一条脚本 | △ 同左 | — | fmz200 | 夸克规则本身就薄，不要期待全量净化 |
| UC浏览器 | (在 rules 里) | △ 域名分流 | △ 域名分流 | — | fmz200 | 无重写规则，只有 FirstClassAdBlock.list 中的 UC 域名段 |
| WPS Office | WPS | ❌ 无 | △ feeds_ad 图片 reject-200 | △ 广告统计 reject | fmz200 | **降级**：源仅 2 条；网传 WPS 脚本均为会员解锁、非去广告，未收录 |
| 喜马拉雅 | Ximalaya | ✅ 域名级 REJECT（adse/adse-v2/adsehera/adse.wsa/adbehavior/open/upos-app）+ 兜底 rewrite | ✅ 首页横幅/动态脚本 | ✅ gif 弹窗 reject | ddgksf2013 + fmz200 | 2026-12-19：域名拦截已同步到 Loon/Surge/Shadowrocket 单文件与合集；QX + 其他客户端 MITM 补显式主机；仍需清缓存/重装后验证 |
| 微信读书 | WeRead | ❌ 无 | ❌ 无 | △ 去红点/圈子提示 | Maasea | **降级**：这是界面精简不是去广告；源测试条件：关微信读书通知、禁止其获取微信好友权限；会影响阅读页评论/分享数字显示 |
| 腾讯新闻 | TencentNews | ✅ 需清缓存/全新安装 | ✅ 列表脚本 qq-news.js | — | app2smile | 与 QQ浏览器同文件 |
| QQ浏览器 | TencentNews | △ 仅 1 条 exapp reject | — | — | fmz200 | 规则薄，效果有限 |
| 网易新闻 | NetEaseNews | △ c.m.163.com/nc/gl/ reject-200 | △ 同左 | — | fmz200 | 仅 1 条，不要高估 |
| 网易有道词典 | NetEaseNews | ✅ 启动弹窗 reject | ✅ 首页/学习 Tab 脚本净化 | ✅ 多条弹窗 reject | fmz200 | 与网易新闻同文件；commonsearch 被 reject 后搜索联想可能变弱 |
| 墨迹天气 | MojiWeather | ✅ adlaunch.moji.com 分流 | ✅ 浮窗/商品推广 reject-200 | ✅ 我的页面净化 jsonjq | ddgksf2013 | **功能裁剪**：源规则同时屏蔽时景/发现页(forum)与关注流，不想要此裁剪就删那两行 |
| 扫描全能王 | CamScanner | ❌ | ❌ | ❌ | 无可靠来源 | **降级-无规则**：可查脚本全是会员解锁（非去广告），本包不收录；文件为空说明，list 里有一条默认注释的未验证尝试 |
| 菜鸟 | Cainiao | ✅ SDK 域名级 REJECT（穿山甲 .com/1.com/2.com/-b.com + GDT/QUIC）+ 裸接口 nbnetflow.ads（QX/Loon/Shadowrocket reject-dict；Surge `_ reject`） | ✅ 首页推广/好物推荐脚本+reject | ✅ 问卷/角标 reject | ddgksf2013 + fmz200 + ZJ-zhangcn + ag-jin/AD | 源要求先卸载重装；含支付宝小程序内菜鸟广告拦截；amdc 脚本影响阿里系调度，异常先关此文件；2026-12-19 补开屏裸接口 nbnetflow.ads、SDK 多集群域名规则并同步 Loon/Surge [Rule] |
| Keep | Keep | ✅ kad/hc-ssp reject | ✅ 首页信息流脚本 | ✅ 应用内弹窗 reject | ddgksf2013 | 脚本同时做底部栏/我的页面净化，界面变化属预期 |

✅=源中有对应规则 △=部分/尝试 ❌=无可靠规则

## 冲突排查

1. 先确认只启用了 AllInOne **或** 单 APP 文件，不要叠加；也不要与 zqzess 原 `MyRewrite.conf` 中同 APP 段落叠加（原包没有这 12 组，但 fmz/ddg 的其他合集可能重复）。
2. 某 APP 异常（白屏、加载不出、登录异常）：在重写列表里单独停用该 APP 文件 → 强杀 APP 重开 → 恢复说明是该文件的问题，再逐段注释定位。
3. 开屏还在：清 APP 缓存或卸载重装（闲鱼/菜鸟/腾讯新闻尤其如此），并确认 MITM 证书已信任、hostname 已包含该 APP 的主机名。
4. 脚本类规则不生效：检查 QuantumultX 的脚本/重写开关，以及脚本 URL 能否打开（VERIFY.md 有抽查结果）。

## 单独禁用方法

- QuantumultX：重写订阅列表里关掉对应 `<App>` 那一条；用 AllInOne 时，把对应 `# ===== APP =====` 段落整段注释（行首加 `#`）或删除，并从 `[mitm] hostname` 删掉该 APP 主机名。
- 分流：在 `FirstClassAdBlock.list` 中注释对应 APP 段落。
- Loon/Surge/Shadowrocket：停用对应单 APP 插件/模块即可（这也是推荐按单文件导入的原因）。

## 原项目成熟单项（2026-11-28 第二批搬入）

以下 4 项来自原 zqzess 项目已有的成熟单项，单独成文件，**不并入 AllInOne_FirstClass**，按需订阅：

| APP | QuantumultX | 其他客户端 | 说明 |
|---|---|---|---|
| 番茄小说/番茄听书 | `QuantumultX/rewrite/FanQieNovel.qxrewrite` + `QuantumultX/rules/FanQieNovel.list`（必须配合） | Loon `FanQieNovel.plugin` / Surge `FanQieNovel.sgmodule` / Shadowrocket `FanQieNovel.module`（只需模块一个） | 原项目 v3.0；QX 只加分流或只加重写都无效 |
| 哔哩哔哩 | `QuantumultX/rewrite/Bilibili.qxrewrite` | Loon `Bilibili.plugin` / Surge `Bilibili.sgmodule` / Shadowrocket `Bilibili.module`（2026-12-19 补建） | 2026-12-19 修复：补 `app.bilibili.com`/`app.biliapi.net` MITM；开屏改为覆盖 `splash/list|show|event/list2`（含备用域 `app.biliapi.net`）和新版 `advertise/home|advertising_position|splash/brand/config`（QX 用 `jsonjq-response-body` 清空 `data.list/data.show/data.event_list`；Loon/Shadowrocket 用 `reject-dict`；Surge 用官方支持的 `[Body Rewrite] http-response-jq` 清空三数组并保留其他字段，品牌接口被 `_ reject`）；替换 404 的 blackmatrix7 脚本为 app2smile JSON + zqzess 备份脚本；各客户端均已同步。文件前 3 条是 NobyDa 番剧地区切换与 1080P+，非去广告，不需要可删 |
| 知乎 | `QuantumultX/rewrite/Zhihu.qxrewrite`（由原 Loon 版转换） | Loon `Zhihu.plugin` / Surge `Zhihu.sgmodule`（含完整分流，优先用原版）/ Shadowrocket `Zhihu.module`（已含 Loon 分流 + 12 条脚本，脚本 2026-11-29 实测在线） | blackmatrix7 zhihu.js：信息流/回答/评论/热榜去广告；QX 版只有重写段，分流域名见文件头注释 |
| 微博 | `QuantumultX/rewrite/Weibo.qxrewrite` | 原项目无独立 Loon/Surge 微博模块（在 MyRewrite/MyAdBlock 大杂烩内）/ Shadowrocket `Weibo.module`（脚本版，2026-11-29 实测在线） | yichahucha 脚本（开屏+信息流），多年未更新，新版微博可能部分失效 |

番茄 raw 订阅示例：
- 重写：`https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/QuantumultX/rewrite/FanQieNovel.qxrewrite`
- 分流：`https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/QuantumultX/rules/FanQieNovel.list`

## Shadowrocket 用户说明（2026-11-28 补充，2026-12-19 更新）

> iOS Shadowrocket 的完整导入/更新步骤、模块组合（与已有番茄小说规则共存）和缓存清理方法，见 [`Shadowrocket/README.md`](Shadowrocket/README.md)。

- Shadowrocket **不要**导入 QuantumultX 的 `AllInOne_FirstClass.qxrewrite` 和 `FirstClassAdBlock.list`，那是 QX 语法。
- Shadowrocket 只加模块：`Shadowrocket/module/FirstClassAdBlock.module`（合集，一个链接即可）。该模块已包含 [Rule]（由 FirstClassAdBlock.list 转换的 93 条域名拦截）+ [URL Rewrite] + [Script] + [MITM] 四段，对应第一类 12 组 APP 的全部规则。
- raw 链接：`https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/Shadowrocket/module/FirstClassAdBlock.module`
- 番茄小说另加 `Shadowrocket/module/FanQieNovel.module`（同样是 Rule+Rewrite+MITM 一体）。
- 哔哩哔哩、知乎、微博另加 `Shadowrocket/module/Bilibili.module`、`Zhihu.module`、`Weibo.module`（2026-11-29 新增；Bilibili.module 于 2026-12-19 重建为带脚本的完整版，见上表说明）。
- 注意：QX 专属的 jsonjq 规则（如闲鱼信息流过滤）在模块里被注释为未转换，Shadowrocket 下闲鱼只有开屏等 reject 规则生效，信息流过滤无效，属已知限制。

## 修复记录
- 2026-11-28 喜马拉雅开屏：实测仍有开屏（携程广告）。原因：原 ddg 规则只有 MITM 后才触发的 URL Rewrite，且开屏素材会被 APP 预缓存。已给 Shadowrocket 合集/喜马拉雅单模块和 QX 分流 list 补上 fmz200（2026-11-11 版）的域名级拦截：adse/adse-v2/ad/adbehavior/location.ximalaya.com 等，不依赖 MITM。**用户侧必须清喜马拉雅缓存或卸载重装**，否则已缓存的开屏还会播完本轮。
- 2026-12-06 菜鸟广告接口更名：真机日志实测新版菜鸟把广告接口从 `mtop.cainiao.guoguo.nbnetflow.ads.*` 更名为 `mtop.cainiao.guoguo.ads.*`（如 `ads.click.reply.cn`，主机 `netflow-reply-mtop.cainiao.com`），旧规则会漏拦。已在 Shadowrocket 合集/菜鸟单模块、QX 菜鸟单文件/AllInOne 合并版（含同源 snippet）、Loon 与 Surge 的菜鸟单文件/合集共 10 个文件中各补 2 条新家族规则（cainiao.com 与 taobao.com 网关各一），旧 nbnetflow 规则保留兼容。
- 2026-12-06 聚合广告 SDK 缺口补拦：真机全量日志实测菜鸟开屏为聚合竞价下发，两个缺口放行——穿山甲备用域名 `api-access.pangolin-sdk-toutiao1.com`（现有重写只匹配 `pangolin-sdk-toutiao.com`，多一个“1”即逃逸）；腾讯优量汇 GDT 走 QUIC/UDP（`sdkquic.e.qq.com`、`v3.gdt.qq.com`、`c3.gdt.qq.com` 等，URL 重写管不着 UDP）。已在 Shadowrocket 合集模块、菜鸟单模块的 [Rule] 段和 QX 分流 list 各补 6 条域名级 REJECT（只封确切主机/后缀，不动 qq.com 大域，不影响微信/QQ 正常功能）；Loon/Surge 合集无 [Rule] 规则段，未同步。聚合 SDK 仍有备用域名轮换机制，效果以真机观察为准。
- 2026-12-19 喜马拉雅开屏仍出现：原 11-28 的域名级 REJECT 只加进 QX 分流 list 和 Shadowrocket 模块，**Loon/Surge 的 Ximalaya 单文件与合集完全没有 [Rule] 段**，只会走 MITM rewrite；并且名单缺 fmz200 2026-11-11 版的 `open.ximalaya.com`、`upos-app.ximalaya.com`。本次给 Loon/Surge/Shadowrocket 的 Ximalaya 单文件与 FirstClassAdBlock 合集全部补齐 11 条域名级 REJECT，QX 分流 list 补 2 个缺失域，QX rewrite 兜底正则补 adse-v2/adsehera/adbehavior.wsa/open/upos-app，MITM 主机名改为显式列表（保留 `*.xima*.*` 兼容旧规则）。**仍需清缓存/重装**。
- 2026-12-19 菜鸟开屏仍出现：旧规则 `nbnetflow.ads\.` 要求 `ads` 后面必须有点，漏掉了无后缀的配置/开屏接口 `.../gw/mtop.cainiao.guoguo.nbnetflow.ads`（ZJ-zhangcn 2026-12-18 实测）。本次在 QX/AllInOne、Loon、Shadowrocket 的 Cainiao 段补 `cainiao.com` 与 `taobao.com` 网关两条 `reject-dict`（Surge URL Rewrite 不支持 `reject-dict`，按官方手册改成 `_ reject`）；把菜鸟聚合 SDK 域名拦截从只存在于 QX list + Shadowrocket 扩展到 Loon/Surge 的 Cainiao 单文件与合集 [Rule]；穿山甲按集群补全 `.com/1.com/2.com/-b.com` + `pglstatp-toutiao.com`，优量汇改用 `gdt.qq.com` 后缀 + `sdk.e.qq.com`/`sdkquic.e.qq.com`（不动 qq.com 主域）。
- 2026-12-19 Bilibili 开屏仍出现（三个明确根因）：① QX `Bilibili.qxrewrite` 的 `hostname` 只写 `ap?.bilibili.com`，从未包含 `app.bilibili.com`，所有 `app.bilibili.com` 开屏/推荐规则根本没有被 MITM 命中；② 引用的 `blackmatrix7/ios_rule_script/master/script/bilibili/bilibili_plus.js` 已 404（2026-11-29 记录过但未替换）；③ 开屏只写 `splash/list`，漏了现在真正下发的 `splash/show`、`splash/event/list2`，以及 9.22+/9.24 的 `advertise/home`、`advertising_position`、`v2/splash/brand/config(/page)`（ZJ-zhangcn 2026-12-19 真机/IPA 证据）。本次重写 QX `Bilibili.qxrewrite` 与同名 snippet：MITM 补 `app.bilibili.com`、`app.biliapi.net`、`grpc.biliapi.net`；开屏接口按客户端能力处理：QX 用 `jsonjq-response-body` 清空 `data.list/data.show/data.event_list`；Loon/Shadowrocket 用 `reject-dict`（HTTP 200 空 JSON，无脚本依赖）；Surge 不支持 URL Rewrite 的 reject-dict/reject-200，改为官方支持的 `[Body Rewrite] http-response-jq` 清空三数组、保留 `max_time` 等字段；独立的品牌广告接口四处均用 `reject-dict`（Surge 用 `_ reject`）；保留 NobyDa 番剧规则；把 404 的 feed/tab/mine/动态/追番/直播脚本替换为可用的 app2smile `bilibili-json.js`（feed、tab v2）与 zqzess 备份 `bilibili_plus.js`（story、旧 tab、mine、动态、追番、直播）；同步更新 Loon/Surge `Bilibili` 模块并新建缺失的 `Shadowrocket/module/Bilibili.module`；QX 分流 list 增补 `cm.bilibili.com`。Shadowrocket 目标模块的 `reject... header` 改写为社区验证的 `- reject...` 语法；Surge 目标模块里由 QX 机械转换来、Surge 官方 URL Rewrite 不支持的 `reject-200/reject-dict` 动作统一改为 `_ reject`（URL Rewrite 在 Surge 只支持 header/302/307/reject），并禁用一条会导致整份合集解析失败的 Xiaohongshu 乱码转换行。
- 2026-12-19 校验：QX rewrite/snippet 目标文件逐行正则可编译、动作合法、hostname 仅 1 行、单文件与 snippet 完全一致；分流 list 行格式合法；各模块段结构完整；对 `splash/list|show|event/list2`、品牌开屏、菜鸟裸 `nbnetflow.ads`、喜马拉雅 8 个广告域名等样例 URL 做正则匹配回归全部通过。未在真机/客户端实测（本机无 iOS 设备），实际效果需更新订阅、清缓存/重装后验证。
