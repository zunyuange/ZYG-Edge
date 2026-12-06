# ZYG-Edge · 隐私与极客浏览器

**一个把隐私控制权和极客工具同时放进手机的本地方案：不联云、不要账号、不接广告 SDK。**

[![Google Play](https://img.shields.io/badge/Google%20Play-立即下载-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=zunyuang.zyg.edge)
[![Version](https://img.shields.io/badge/version-1.0.3-4F46E5)](#版本更新)
[![Platform](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](#)
[![Permissions](https://img.shields.io/badge/权限-仅 4 项-2E7D32)](#它要哪些权限)
[![Languages](https://img.shields.io/badge/语言-9 种-6A7387)](#多语言)

<img src="assets/feature-graphic.png" alt="ZYG-Edge" width="100%">

---

## 下载

**Google Play（推荐，自动更新）**

https://play.google.com/store/apps/details?id=zunyuang.zyg.edge

包名 `zunyuang.zyg.edge` · 当前版本 1.0.3 · Android 7.0 及以上

---

## 它是什么

手机浏览器现在几乎只剩两种：一种把书签、密码、历史全往云上搬；另一种把功能砍到只剩一个地址栏，稍微想改点东西就束手无策。

ZYG-Edge 走第三条路——**所有能力都在本机跑完**：

- 流量想走自己的服务器，就在应用内起一个只接管本浏览器的**本地网关**，不改系统全局、不要 VPN 权限、不影响别的 App。
- 想改页面，就用手工标记的广告规则、用户脚本、开发者面板，而不是等某个扩展商店上架。
- 想确认"这个站到底是谁、证书是谁签的"，菜单里直接看 **SSL / WHOIS / Ping**，不用另装工具。
- 下载完的文件（压缩包、PDF、APK、视频）不用跳出去，应用内就能看、能解、能播。

---

## 截图

<table>
<tr>
<td align="center"><img src="assets/01-home.png" width="230" alt="起始页"><br><sub>起始页 · 快捷瓦片与网关状态</sub></td>
<td align="center"><img src="assets/02-browser.png" width="230" alt="浏览"><br><sub>浏览 · 地址栏与底部导航</sub></td>
<td align="center"><img src="assets/03-menu.png" width="230" alt="菜单"><br><sub>菜单 · 工具与设置入口</sub></td>
</tr>
<tr>
<td align="center"><img src="assets/04-tabs.png" width="230" alt="标签总览"><br><sub>标签总览 · 三种卡片样式</sub></td>
<td align="center"><img src="assets/05-siteinfo.png" width="230" alt="站点信息"><br><sub>站点信息 · SSL / WHOIS / Ping</sub></td>
<td align="center"><img src="assets/06-settings.png" width="230" alt="设置"><br><sub>设置 · 七组分区</sub></td>
</tr>
</table>

<p align="center"><img src="assets/07-about.png" width="230" alt="关于"><br><sub>关于页 · 版本 1.0.3 · 构建号 5</sub></p>

---

## 功能

### 浏览

- 单 Activity 多标签，上限 20 个；标签总览支持**叠放 / 平铺 / 列表**三种样式，卡片带真实页面截图预览。
- 起始页：搜索框 + 搜索引擎切换 + 快捷瓦片（长按改名删除、拖拽排序、双页横滑）+ 网关状态卡片。
- 页内查找、字号 80%–150%、夜间模式、无图模式、按站点记忆桌面版 UA、无痕标签、阅读模式、全屏。
- 长按链接 / 图片 / 空白处弹上下文菜单：新标签打开、复制、下载、分享、检查元素。
- 正文选区使用系统原生渲染，手柄拖到屏幕边缘会跟随页面滚动。

### 25 个搜索引擎

中文（百度、搜狗、360、神马、夸克…）、国际（Google、Bing、Yahoo、Yandex、Naver…）、隐私（DuckDuckGo、Brave、Startpage、Qwant、Ecosia、Mojeek…）、AI（Perplexity、You、Wolfram、Kagi）。支持自定义 `%s` 模板。

### 翻译

- **整页翻译**：百度、Google、Yandex、Bing，可添加自定义网页型渠道。
- **文本翻译**：自动回退链 / Bing / Google / Yandex / MyMemory，可添加自定义 API 渠道（端点、参数模板、密钥、响应解析路径）。
- 18 项目标语言；长文本按句分块（单块上限 1200 字符）；结果本地缓存 200 条。
- 只在你主动点击时发生，后台不批量上传。

### 开发者与页面改造

| 能力 | 说明 |
| --- | --- |
| 开发者面板 | 元素审查、控制台执行 JS、网络时序、localStorage / Cookie、源代码、页面信息 |
| 广告元素标记 | 在页面上手选元素，规则按站点保存并注入隐藏；支持批量屏蔽（单次 24 条） |
| 用户脚本 | 粘贴新建或从 `.user.js` 链接导入，通配匹配、独立启停 |
| 脚本编辑器 | JS 语法高亮、撤销重做、查找替换、符号栏、行列与字符数状态 |
| 站点信息 | SSL 证书、WHOIS（RDAP）、Ping 中位数、本站 JS / 图片开关 |
| Cookie 管理 | 按站点列出、单条删除、删完自动刷新 |

### 隐私与安全

- **WebRTC 默认禁用**，包含空白 iframe 内的构造入口，页面拿不到你的内网 / 公网地址。
- 页面的相机、麦克风请求默认拒绝；相机只用于你自己扫码添加服务器。
- 启用 TLS 校验，证书错误直接中止，不忽略 SSL 错误。
- 不集成广告、统计、崩溃上报 SDK；无账号体系；浏览数据全部落在应用私有目录。
- 下载目录默认 `Download/ZYG-Edge`，API 29+ 走 MediaStore，不申请存储权限。

### 本地网关与配置源

- 只监听 `127.0.0.1`，只接管本浏览器；不改系统全局网关，不申请 VPN 权限，退出即失效。
- 协议：SOCKS5（含 RFC1929 认证）、HTTP / HTTPS CONNECT、Shadowsocks AEAD、Trojan、VLESS、SSH、WebSocket（ws/wss）。
- 服务器：手动增删改、分享链接解析（`ss://` `trojan://` `vless://` `socks://` `ssh://`）、剪贴板粘贴、扫码添加、单条与批量延迟测试。
- 远程配置源：Base64 链接列表、JSON、YAML；周期同步，重启后恢复。
- 可选 **Tor 隐私路由**：叠加在平台服务器之上；设备端只运行客户端，不运营中继、不记录浏览内容。

### 下载与文件

- 走网关自身传输，支持 Range 断点续传、暂停恢复；失败会显示原因（如"服务器返回 HTTP 403"）。
- 分类筛选、搜索、容量统计、批量操作，可勾选"同时删除本地文件"。
- 内置查看器：图片缩放切换、媒体播放器（多引擎择优 / 0.5x–2x 倍速 / 画中画 / 在线 m3u8、HLS）、文本、PDF、压缩包（zip / 7z / rar / tar.* / gz）、APK 信息（含签名证书 SHA-256）、十六进制。
- 下载目录管理支持多选打包成 ZIP / 7Z / TAR / TAR.GZ / TAR.BZ2 / TAR.XZ / GZ / BZ2 / XZ 九种格式。

### 外观

- 主题：跟随系统 / 浅色 / 深色；主题包：默认、墨玉、宣纸、夜航、自定义。
- **自定义主题包是双面的**：一份配置同时保存深色、浅色各 15 个色键，日夜自动换面。
- **主题包设计器**：分深/浅两页编辑 15 个色键，改色即时预览，可保存应用、复制配置。

---

## 它要哪些权限

Google Play 版实测只有四项：

| 权限 | 用途 |
| --- | --- |
| `INTERNET` | 访问网络 |
| `ACCESS_NETWORK_STATE` | 判断当前网络状态 |
| `CAMERA` | 仅用于扫二维码添加服务器 |
| `RECEIVE_BOOT_COMPLETED` | 重启后恢复配置源定时同步 |

没有存储权限（下载走 MediaStore）、没有定位、没有通讯录、没有 VPN 服务权限、没有读取已安装应用列表。

依赖清单中无广告、统计、崩溃上报 SDK。

---

## 常见问题

**Q：本地网关会不会影响其他 App 上网？**
不会。它只在 `127.0.0.1` 起一个代理，供应用自身的 WebView 与下载器使用。不注册 VPN 服务、不改系统代理，退出应用即失效。

**Q：需要账号吗？有云端后台吗？**
没有账号，也没有开发者云端后台。服务器参数、密钥、书签、历史、脚本全部加密保存在应用私有目录，卸载即清。

**Q：Tor 是内置回路吗？**
不是。应用只运行 Tor 客户端，不运营中继、不运营目录服务器，不记录浏览内容；它是可选叠加层，关掉即回直连。

**Q：为什么有的站点图标显示成首字母块？**
站点自己给不出图标时会退化。取图顺序是本地缓存 → 站点 `favicon.ico` 等四条路径 → 首页 `<link rel="icon">` → 第三方兜底源。抓取失败只记 10 分钟过期标记，到期自动重试，不会永久记死。

**Q：数据会发给第三方吗？**
只有你主动触发的动作会：翻译（发给所选翻译服务商）、站点信息（RDAP 查询域名注册信息）、图标兜底（把域名发给图标服务）、Tor 状态检查。

**Q：支持哪些语言？**
简体中文、繁體中文、English、日本語、한국어、Deutsch、Français、Español、Русский，共 9 种，切换立即生效。

---

## 版本更新

**1.0.3（versionCode 5）**

- 自定义主题包双面化：一份配置同时保存深色、浅色两套色板，日夜自动换面。
- 新增主题包设计器：深/浅分页调色、实时预览、保存即应用。
- 主题包列表收敛为默认 / 墨玉 / 宣纸 / 夜航 / 自定义；老用户原有的 NOIR 偏好仍按日夜给出对应色板，不会被重置。
- 站点信息面板重做：自绘面板，SSL / WHOIS / Ping / 站点权限四分区，高度上限 0.56 屏高可滚动。
- 管理 Cookie 面板重做：按站点列出、单条删除、删完自动刷新。
- 浅色界面去掉深色复古 HUD 装饰（丝印编号、点阵、刻度）。
- 点底栏主页时自动暂停页面内的音视频，声音不再从后台漏出。
- 网站图标抓取失败可自动重试，并新增兜底取图源。

---

## 反馈

- 邮件：zunyuang@gmail.com
- 合作：zunyuang@qq.com

---

## English

**ZYG-Edge is a privacy-first Android browser that keeps everything local.**

No account, no cloud backend, no ad or analytics SDK. It ships with a loopback-only gateway that proxies *just this browser* (SOCKS5 / HTTP / Shadowsocks / Trojan / VLESS / SSH / WebSocket, optional Tor overlay), a built-in devtools panel, userscripts, per-site ad-element blocking, and in-app viewers for images, video, PDF, archives, APKs and hex dumps.

Only four permissions are requested: internet, network state, camera (QR scanning only) and boot-completed (restore config sync). Available on [Google Play](https://play.google.com/store/apps/details?id=zunyuang.zyg.edge).

---

<sub>ZYG-Edge 1.0.3 · versionCode 5 · `zunyuang.zyg.edge` · Android 7.0+ · 9 languages</sub>