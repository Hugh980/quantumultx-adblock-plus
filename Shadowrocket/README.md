# Shadowrocket 安装 / 更新说明（iOS）

适用于：iPhone 已安装 Shadowrocket，并已按之前的教程完成 HTTPS 解密证书安装与信任（例如之前装过 zqzess 的 `FanQieNovel.module`）。

> 本仓库的模块是 Shadowrocket 原生 `.module` 文件，与已安装的 `FanQieNovel.module` 可以共存；不要重复启用同一份规则。

## 1. 装哪些模块

### 方案 A（推荐，省事）
保留你已有的 `FanQieNovel.module`，再添加这两个：

| 模块 | Raw 链接 | 作用 |
|---|---|---|
| 第一类 APP 合集 | `https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/Shadowrocket/module/FirstClassAdBlock.module` | 喜马拉雅、菜鸟等 12 组；含 `[Rule]` 域名级拦截（不依赖脚本） |
| 哔哩哔哩 | `https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/Shadowrocket/module/Bilibili.module` | B站开屏/信息流/动态/直播；2026-12-19 重建，含脚本与新版开屏接口 |

启用后列表里应有：`FanQieNovel`（已有）、`FirstClassAdBlock`、`Bilibili`，左侧都打勾。

### 方案 B（只装三个 APP）
保留 `FanQieNovel.module`，只添加下面三个，**不要**再启用 `FirstClassAdBlock.module`：

- `https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/Shadowrocket/module/Cainiao.module`
- `https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/Shadowrocket/module/Ximalaya.module`
- `https://raw.githubusercontent.com/Hugh980/quantumultx-adblock-plus/main/Shadowrocket/module/Bilibili.module`

> 不要同时启用 `FirstClassAdBlock.module` 和单 APP 模块（Cainiao / Ximalaya 等），会重复匹配。也不要再额外添加本仓库的 `FanQieNovel.module`，因为你已有 zqzess 原版。

### 如果 raw.githubusercontent.com 下载失败
国内网络有时打不开 raw，可改用 jsDelivr 镜像（模块内容相同）：

- `https://cdn.jsdelivr.net/gh/Hugh980/quantumultx-adblock-plus@main/Shadowrocket/module/FirstClassAdBlock.module`
- `https://cdn.jsdelivr.net/gh/Hugh980/quantumultx-adblock-plus@main/Shadowrocket/module/Bilibili.module`
- `https://cdn.jsdelivr.net/gh/Hugh980/quantumultx-adblock-plus@main/Shadowrocket/module/Cainiao.module`
- `https://cdn.jsdelivr.net/gh/Hugh980/quantumultx-adblock-plus@main/Shadowrocket/module/Ximalaya.module`

模块内的脚本仍引用 `raw.githubusercontent.com`；如果模块能下载但脚本不生效，请先确认 Shadowrocket 当前网络可用/代理正常，或改用文末的原厂模块。

## 2. 导入并启用模块

1. 打开 Shadowrocket → 底部 **配置** → 找到 **模块** → 点右上角 **+**。
2. 粘贴上面的 Raw 链接 → 点 **下载**。
3. 下载完成后回到模块列表，勾选启用：
   - `FirstClassAdBlock`
   - `Bilibili`
   - 原有的 `FanQieNovel` 保持勾选
4. 如果你之前已经添加过本仓库的旧版模块：在模块列表里对对应模块左滑删除，再按上面步骤重新粘贴下载；或者下拉刷新模块列表。必须保证 `FirstClassAdBlock.module` 与 `Bilibili.module` 是 **2026-12-19 之后**的版本。

## 3. HTTPS 解密与证书（复用你现有的证书即可）

你之前安装番茄小说规则时已经做过截图中的第 3、4 步，通常不需要重做，只要确认：

1. **配置** → 当前配置文件（如 `default.conf`）右侧 **i** → **HTTPS 解密** → 开关为开启状态，证书存在。
2. iOS **设置 → 通用 → 关于本机 → 证书信任设置** → 找到 Shadowrocket 根证书 → 右侧开关为 **绿色开启**。
3. 如果换过手机或重置过系统：按原教程重新“生成新的 CA 证书 → 安装描述文件 → 在证书信任设置里开启完全信任”。

新模块的 `[MITM] hostname` 会自动追加 `app.bilibili.com`、`app.biliapi.net`、`netflow-mtop.cainiao.com`、`mobile.ximalaya.com` 等现行主机；不需要手动改配置文件。证书只需要安装/信任一次。

## 4. 路由模式与开关

- 回到 Shadowrocket 首页（首页/连接页）。
- **全局路由** 选 **配置**（不要选“直连”或“代理”）。
- 顶部连接开关保持开启。

## 5. 更新规则后必须清缓存/重装

开屏广告会被 APP 预缓存，规则生效后也需要清一次本地缓存：

| APP | 操作 |
|---|---|
| 菜鸟裹裹 | **卸载重装**（ddg 原规则明确要求）；保持模块已启用，重装后首次打开前不要退出 Shadowrocket |
| 喜马拉雅 | 从多任务后台彻底划掉；仍出现开屏时删除 APP 重装（或APP内清缓存）后再打开 |
| 哔哩哔哩 | 从多任务后台彻底划掉，冷启动 1–2 次；仍有残留则清缓存/重装 |
| 番茄小说 | 保持原有规则；如残留，在其“我的 → 设置”清理缓存后重启 |

冷启动第一轮若还看到旧素材，属于已经下载到本地的缓存，第二轮应消失。

## 6. 验证是否生效

1. Shadowrocket → 日志/请求记录，搜索以下关键字应能看到被处理/拦截：
   - `app.bilibili.com/x/v2/splash/show`（或 `splash/list`、`splash/event/list2`）
   - `netflow-mtop.cainiao.com/gw/mtop.cainiao.guoguo.nbnetflow.ads`
   - `adse.ximalaya.com` / `adse-v2.ximalaya.com` / `open.ximalaya.com`
2. 实际打开 APP：开屏广告不再出现，且 APP 能正常使用（无证书报错/白屏）。
3. 若模块列表显示已启用但请求未命中：确认该模块左侧已打勾、HTTPS 解密已开启、根证书已信任、模块已删除重加为新版。

## 7. 冲突排查

- **不要**同时启用 `FirstClassAdBlock.module` 与 `Cainiao.module` / `Ximalaya.module` 等单 APP 模块。
- **不要**同时启用两个不同来源的 `FanQieNovel` 模块。
- 某个 APP 异常（白屏/加载失败/登录异常）：在模块列表只关闭该模块 → 强杀 APP 重开 → 确认是否恢复；再逐段注释排查。
- `FirstClassAdBlock.module` 中 QX 专属的闲鱼 `jsonjq` 规则在 Shadowrocket 不生效，闲鱼只有开屏/域名拦截生效，属已知限制。
- 聚合广告 SDK 会轮换备用域名；如果以后开屏恢复，先用日志找出新的 SDK 域名再补 `[Rule]`。
