# SOURCES.md — 逐条来源

抓取日期：2026-11-28。以下 URL 均为实际抓取过的原始文件地址。本包的生效规则是从这些文件原文提取/合并的（仅做了：去掉各源的 `#!`/`// ==UserScript==` 头、把 `host/host-suffix` 行移入分流 list、合并 hostname）。凡标注「降级/无可靠来源」的，均未写成已验证规则。

## 仓库活跃度（抓取时 GitHub API pushed_at）

- fmz200/wool_scripts：2026-11-28 有推送，本包主力来源之一
- ddgksf2013/Rewrite（墨鱼）：2026-06-15 有推送（API 返回值），其 AdBlock conf 内版本日期 2024-04 至 2025-11 不等，已在下表注明
- app2smile/rules：2026-03-04 有推送（API 返回值）
- blackmatrix7/ios_rule_script：2026-10-27 有推送（API 返回值）；但其 `script/` 目录现仅剩少数条目，本次 12 组 APP 在该仓库**没有**找到可用的 QX 去广告脚本，故未作为来源引用（知乎等其他 APP 仍以该仓库为准，不在本包范围）
- RuCu6/QX：**该仓库不存在**（GitHub API 返回 404，RuCu6 账号下无 QX 仓库），任务清单中的这个来源无法使用，已用 fmz200/ddgksf2013 替代
- chengkongyiban：其 Quantumultx 仓库存在，但本次 12 组未从中取规则；实际对应这批 APP 的现行维护者是 ddgksf2013（墨鱼，原 chengkongyiban 时期规则的延续）与 fmz200

## 逐 APP 来源

### 小红书 Xiaohongshu
- 规则原文：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partX/Xiaohongshu.snippet
- 脚本：https://github.com/fmz200/wool_scripts/raw/main/Scripts/xiaohongshu/xiaohongshu.js

### 闲鱼 Xianyu
- 主来源（本包采用）：https://raw.githubusercontent.com/ddgksf2013/Rewrite/master/AdBlock/GoofishAds.conf （V1.0.11，2025-09-06）
- 备选：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partX/XianYu.snippet （含 ishowshu/qx 的 goofish.js 信息流脚本）

### 夸克/UC Quark
- 夸克：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partK/Quark.snippet
- 脚本：https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/quark.js
- UC浏览器：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partU/UCBrowser.snippet （只有 host/host-suffix 分流行，已移入 FirstClassAdBlock.list；其末尾 `hostname = this-is-an-example.com` 是源文件的占位符，已剔除）

### WPS Office（降级）
- https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partW/WPS.snippet （仅 2 条 reject）
- 未收录说明：搜索到的 WPS 脚本（如 yqc007 的 WPSuperVIP）均为会员解锁，不是去广告。

### 喜马拉雅 Ximalaya
- 主来源（本包采用）：https://raw.githubusercontent.com/ddgksf2013/Rewrite/master/AdBlock/Ximalaya.conf （V1.0.27，2024-04-13）
- 脚本：https://raw.githubusercontent.com/ddgksf2013/Scripts/refs/heads/master/ximalaya_json.js
- 备选：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partX/Ximalaya.snippet

### 微信读书 WeRead（降级：精简，非去广告）
- https://raw.githubusercontent.com/Maasea/sgmodule/master/WeRead.sgmodule
- 脚本：https://raw.githubusercontent.com/Maasea/sgmodule/master/Script/WeRead/weread.js
- 本包已把 Surge 的 `[Script]` 行改写为 QuantumultX 的 `url script-response-body` 格式，pattern 与脚本 URL 与原文一致。
- 未找到任何维护中的微信读书开屏/信息流去广告脚本，故不宣称去广告效果。

### 腾讯新闻/QQ浏览器 TencentNews
- 腾讯新闻主来源：https://raw.githubusercontent.com/app2smile/rules/master/module/qqnews.conf
- 脚本：https://raw.githubusercontent.com/app2smile/rules/master/js/qq-news.js
- 交叉来源：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partT/TencentNews.snippet （其中大部分行在源文件中已被作者注释掉，唯一生效行与 app2smile 脚本行相同）
- QQ浏览器：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partQ/QQBrowser.snippet （1 条）

### 网易新闻/有道词典 NetEaseNews
- 网易新闻：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partW/NetEaseNews.snippet （1 条）
- 有道词典：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partW/NetEaseYoudaoDictionary.snippet
- 脚本：https://raw.githubusercontent.com/fmz200/wool_scripts/main/Scripts/youdao/dict-youdao-ad.js
- 注：ddgksf2013 的 NeteaseAds.conf 是**网易云音乐**的，不是网易新闻，未混入。

### 墨迹天气 MojiWeather
- 主来源（本包采用）：https://raw.githubusercontent.com/ddgksf2013/Rewrite/master/AdBlock/MoJiWeatherAds.conf （V1.0.2，2025-11-03）
- 域名分流补充：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partM/MojiWeather.snippet （其 rewrite 部分是占位示例，已剔除；host 行已入 list。其中 `host-suffix, cdn.moji.com, reject` 等过宽条目**未**收录，避免误伤天气图资源）

### 扫描全能王 CamScanner（降级：无可靠去广告来源）
- 核查过的只有会员解锁脚本（均**未收录**）：NobyDa/Script 的 CamScanner.js、chxm1023/Rewrite 的 CamScanner.js、id77/QuantumultX 的 camscanner.js、langkhach270389 的 CamScaner.js——全部匹配 `purchase/cs/query_property` 做会员解锁，与去广告无关。
- fmz200、ddgksf2013、app2smile、blackmatrix7 四个仓库中均无 CamScanner 去广告条目（已查各自文件树）。
- 结论：本包该 APP 无生效规则；list 中一条注释掉的未验证尝试默认不启用。

### 菜鸟 Cainiao
- https://raw.githubusercontent.com/ddgksf2013/Rewrite/master/AdBlock/CainiaoAds.conf （V1.0.16，2025-10-07）
- 脚本：https://raw.githubusercontent.com/ddgksf2013/Scripts/refs/heads/master/cainiao_json.js 与 amdc.js

### Keep
- 主来源（本包采用）：https://raw.githubusercontent.com/ddgksf2013/Rewrite/master/AdBlock/KeepAds.conf （V1.0.10，2025-03-26）
- 脚本：https://raw.githubusercontent.com/ddgksf2013/Scripts/refs/heads/master/keepStyle.js
- 备选：https://raw.githubusercontent.com/fmz200/wool_scripts/main/QuantumultX/rewrite/split/partK/keep.snippet

## 底座规范来源
- 目录结构仿 https://github.com/zqzess/rule_for_quantumultX （QuantumultX/rewrite、snippet、rules + Loon/Plugin、Surge/Module、Shadowrocket/module），参考了其 FanQieNovel.qxrewrite 的单 APP 文件格式。

## 第二批（2026-11-28）：原项目成熟单项

| 文件 | 原始来源 |
|---|---|
| FanQieNovel.qxrewrite / .list / .snippet / .plugin / .sgmodule / .module | https://github.com/zqzess/rule_for_quantumultX 对应目录同名文件 |
| Bilibili.qxrewrite / Bilibili.plugin / Bilibili.sgmodule | 同上（bilibili.qxrewrite / bilibili.plugin / bilibili.sgmodule） |
| Zhihu.plugin / Zhihu.sgmodule | 同上（zhihu.plugin / zhihu.sgmodule）；Zhihu.qxrewrite 为其 Loon 版 [URL Rewrite]+[Script] 段的机械转换 |
| Weibo.qxrewrite | 同上 MyAdBlock.qxrewrite 微博段摘录（脚本源 yichahucha/surge） |

## 2026-12-19 开屏修复新增/更新的来源

以下为本次修复实际抓取并核对过的现行开源来源（抓取时间 2026-12-19）：

- **Bilibili**
  - `zqzess/rule_for_quantumultX`：`QuantumultX/rewrite/bilibili.qxrewrite`（NobyDa 番剧脚本、原基础重写）；`js/backup/bilibili_plus.js`（可用的 bilibili_plus 备份，替代 404 的 blackmatrix7 链接）。
  - `fmz200/wool_scripts`：`Surge/module/split/partB/bilibili.sgmodule`（2026-11-11）：`splash/(list|show|event/list2)`；feed/story/tab v2 的 jq 过滤思路。
  - `ZJ-zhangcn/Stash-AdBlock`：`Stash/Bilibili.stoverride`（2026-12-19，version 1.6.0）：9.22.0 真机 / 9.24.0 IPA 证据；品牌开屏/广告接口 `advertise/home`、`advertising_position`、`v2/splash/brand/config(/page)`；`app.biliapi.net` 备用域；splash/show 返回 `data.show` 数组。
  - `app2smile/rules`：`module/bilibili-qx.conf`、`js/bilibili-json.js`（feed/index、resource/show/tab/v2 的 JSON 过滤，HTTP 200）。
- **喜马拉雅**
  - `fmz200/wool_scripts`：`QuantumultX/rewrite/split/partX/Ximalaya.snippet` 与 `Surge/module/split/partX/Ximalaya.sgmodule`（2026-11-11）：9 条域名级 REJECT（adsehera、adse.wsa、adbehavior、adbehavior.wsa、ad、adse、adse-v2、open、upos-app）；显式 MITM 主机 `gslbali/search/searchwsa/mobile/mobilehera/mobwsa/m/mwsa`。
  - `ZJ-zhangcn/Stash-AdBlock`、`zhihao12/qx-rules` 的喜马拉雅合并版用于交叉核对域名列表与 MITM 主机（live/livewsa 为双端补充）。
- **菜鸟**
  - `fmz200/wool_scripts`：`Surge/module/split/partC/CaiNiaoGuoGuo.sgmodule`（2026-11-11）：`guide-acs.m.taobao.com/...nbnetflow.ads - reject`、`cn-acs.m.cainiao.com` 多条 Map Local / 脚本入口；`Scripts/cainiao/cainiao.js`（HTTP 200）。
  - `ZJ-zhangcn/Stash-AdBlock`：`Stash/CaiNiao.stoverride`、`plugins/CaiNiao.lpx`、`scripts/CaiNiao-response.js`（2026-12-18，version 2.0.0，移植自 githubdulong 2026-11-02 Loon 插件）：裸接口 `.../gw/mtop.cainiao.guoguo.nbnetflow.ads`（配置/开屏响应）、5 个现行 MTOP 网关主机（netflow-mtop / nbcps-mtop / cn-acs.m / e2e-mtop / longquan-mtop）。
  - `ag-jin/AD`：`README.md` 与 `adblock-rules.conf`（2026-12 更新）：穿山甲集群必须逐条列 `.com`/`1.com`/`2.com`/`-b.com`（`DOMAIN-SUFFIX` 不支持通配符）；素材域 `pglstatp-toutiao.com` 与拉广告的 `api-access.pangolin-sdk-toutiao*.com` 区分。
  - `deezertidal/shadowrocket-rules`：`modules/biliad.module` 等用于交叉验证 Shadowrocket URL Rewrite 的 `- reject-dict` / `- reject` 语法写法。
