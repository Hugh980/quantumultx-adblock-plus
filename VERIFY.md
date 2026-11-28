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
