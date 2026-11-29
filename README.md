# Kick 弹幕 · Danmaku for kick.com

> 把 kick.com 直播间右侧刷屏的聊天，变成像 B 站那样从画面右往左飘过的弹幕。
> Turn the live chat of a kick.com stream into Bilibili-style scrolling comments over the video.

这是一个 Microsoft Edge 扩展（Chromium 内核浏览器通用）。本仓库只存放**商店页面与隐私政策**，扩展本体以商店包 / 分享包的形式分发。

- **商店安装 / Install from store**: <https://microsoftedge.microsoft.com/addons/detail/kick-弹幕/anooacfmoplankjfpphebjmabadjbkbk>
- 首页 / Landing page: <https://mkqla.github.io/kick-danmaku/>
- 离线包 / Release download: <https://github.com/MKQLA/kick-danmaku/releases/latest>
- 隐私政策 / Privacy policy: <https://mkqla.github.io/kick-danmaku/privacy.html>
- 当前版本 / Current version: **1.0.2**（已在 Microsoft Edge 加载项商店上架）

---

## 功能 / Features

**弹幕显示**
- 只画在真实画面内：按 `video` 的实际比例算出画面矩形，弹幕不会飞进 16:9 黑边
- 全屏、影院模式、窗口缩放自动跟随，无需重设
- 字号、速度、透明度、同屏上限、占屏高度可调
- 鼠标停在画面上时弹幕暂停，移开继续
- 换直播间自动清场，不残留上一条直播的弹幕

**挡住不想看的**
- 一键隐藏右侧聊天栏（聊天照常接收，弹幕不断流）
- 一键隐藏左侧频道栏，播放器自动铺满
- 屏蔽词：一行一条，`/正则/i` 形式按正则匹配
- 等级标签（如「等级 9」）在解析阶段就剔除，不会混进弹幕正文

**互动**
- 全屏时鼠标移到画面下方，唤出 Kick 原生聊天条，回车直接发言；移开自动收起
- 点任意一条弹幕，把它的文字填进聊天输入框（只帮打字，发送仍由你按回车）
- 点右侧聊天栏里的消息，同样填入输入框
- 右下角「弹」按钮可拖动，位置按视口比例记住，双击复位

**操作**
- `Alt + D` 开关弹幕，`Alt + S` 打开设置面板；也可点工具栏图标
- 设置跨标签页同步；面板里可「恢复默认」「复制诊断」

**边界**
- 只对 `kick.com` 生效，其他网站不注入
- 无网络请求、不收集数据、不使用远程代码（权限仅 `storage` 与 `https://kick.com/*`）
- 系统画中画（PiP）窗口里不显示弹幕（独立窗口，网页画不进去）
- 全屏时 Kick 自带的表情面板不会弹出（该面板挂在页面级浮层，全屏下不渲染）

---

## 安装 / Install

### 商店（推荐）
打开 [Microsoft Edge 加载项商店页面](https://microsoftedge.microsoft.com/addons/detail/kick-弹幕/anooacfmoplankjfpphebjmabadjbkbk)，点「获取」即可。Chrome 等 Chromium 浏览器也能在同一页面安装。

> 刚上架时商店**搜索**需要 1–2 天收录，用上面的直链可以直接打开。

### 手动加载（现在可用）
1. 打开 [Releases](https://github.com/MKQLA/kick-danmaku/releases/latest)，下载 `kick-danmaku-1.0.2-share.zip` 并解压；
2. 地址栏打开 `edge://extensions`，左下角开启「开发人员模式」；
3. 点「加载解压缩的扩展」，选择解压后**能直接看到 `manifest.json` 的那层文件夹**；
4. 打开任意直播间并刷新，右下角出现绿色「弹」按钮即生效。
5. 更新版本时：先在扩展页**移除**旧版，再加载新文件夹（不要覆盖同名目录）。

Chrome 用户同理，打开 `chrome://extensions` 即可。

---

## 版本历史 / Changelog

| 版本 | 说明 |
| --- | --- |
| 1.0.2 | 修复聊天消息偶发重复飘出（虚拟列表复用行节点被误判为新消息） |
| 1.0.1 | 第一版去重（用内容而非列表位置作为消息身份） |
| 1.0.0 | 正式版，功能冻结：弹幕渲染、隐藏栏、屏蔽词、全屏聊天条、点弹幕抄一句 |

更早的 0.1.0 – 0.3.8 属于迭代期，行为已被 1.0.0 覆盖。

---

## 隐私 / Privacy

扩展**不收集、不上传任何数据**：代码里没有任何 `fetch` / `XMLHttpRequest` / `WebSocket` / `sendBeacon`，也不加载远程脚本。所有设置只存在本机 `chrome.storage`。

完整说明见 [隐私政策](https://mkqla.github.io/kick-danmaku/privacy.html)。

权限用途：

| 权限 | 用途 |
| --- | --- |
| `storage` | 保存面板设置（字号/速度/透明度/屏蔽词/按钮位置） |
| `https://kick.com/*` | 读取聊天 DOM、绘制弹幕层、全屏时搬运 Kick 自己的聊天输入框 |

---

## 说明 / Notes

- 本项目是第三方工具，与 kick.com 无隶属关系；「Kick」为其权利人商标。
- 本仓库只包含商店页面（`index.html`）与隐私政策（`privacy.html`），不含扩展源码。
- 问题反馈：请通过商店详情页的联系方式，或在本仓库开 Issue。
