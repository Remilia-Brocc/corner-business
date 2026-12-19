# 街角生意 · 商业模拟实验室

一个用“经营柠檬水小摊”来学习定价、库存、广告、竞争、现金流和复式记账的轻量模拟游戏。

## 直接开始

- **在线游玩（浏览器 / iPhone / iPad）**：https://remilia-brocc.github.io/corner-business/
- **Android 安装包**：[Releases · Remilia-Brocc/corner-business](https://github.com/Remilia-Brocc/corner-business/releases)
- **全部版本**：[Releases](https://github.com/Remilia-Brocc/corner-business/releases)
- **游玩反馈**：[问卷星](https://v.wjx.cn/vm/PLlHDDC.aspx#)

## 当前版本：v0.3.0

v0.3 是“分级经营”版本：

- **入门 / 进阶两种模式**：
  - 入门保留 v0.1 核心，初始资金 ¥10,000；市况、竞争、损耗、安全库存助手可以按需打开，没有真实弹性、授信和扩店。
  - 进阶强制打开市况、竞争、真实弹性和损耗，初始资金收紧到 ¥8,000；授信、扩店和安全库存助手可以自由开关。
- **逐项规则开关**：开始界面可自己决定哪些进阶规则打开。
- **3 个教学关卡**：价格与广告、备货与缺货、市况/竞争/损耗。
- **每个决策点的实时反馈**：库存、售价、广告和扩店输入框下方都会解释预计影响。
- **每日需求拆解**：日报会说明广告、缺货、竞争、市况、摊位、真实弹性和随机波动分别影响多少杯。
- **网页 / PWA**：iPhone Safari 可以添加到主屏幕。
- **旧存档迁移**：v0.1 和 v0.2 存档会自动迁移到 v0.3。

## 怎么玩

### 浏览器

直接打开：

**https://remilia-brocc.github.io/corner-business/**

电脑、Android 手机、iPhone、iPad 的浏览器都可以。进度保存在当前浏览器里，没有云端账号。

### iPhone / iPad

1. 用 **Safari** 打开上面的在线地址；
2. 点 Safari 的分享按钮；
3. 选择 **“添加到主屏幕”**；
4. 之后从主屏幕图标以独立窗口打开。

这是一个 **PWA 主屏幕安装版**，不是 App Store 应用，也不是原生 `.ipa`。它需要网络；原生 iOS `.ipa` 需要 macOS/Xcode 和 Apple 签名，本项目暂未提供。

### Android

1. 打开 [Releases](https://github.com/Remilia-Brocc/corner-business/releases)；
2. 下载当前版本的 APK（v0.3.0）；
3. 按系统提示允许“安装未知来源应用”。

APK 使用调试签名；同包名覆盖安装可以保留本机存档，**不要先卸载**。如果只想快速体验，也可以直接用浏览器打开在线地址。

## 版本记录

| 版本 | 内容 | 下载 |
|---|---|---|
| **v0.3.0** | 入门/进阶、逐项开关、3 个教学关卡、实时反馈、需求拆解、iOS PWA | [Releases](https://github.com/Remilia-Brocc/corner-business/releases/tag/v0.3.0) |
| **v0.2.0** | 每日市况、隔壁竞争、真实弹性、损耗、银行授信、扩店、复盘 | [Releases](https://github.com/Remilia-Brocc/corner-business/releases/tag/v0.2.0) |
| **v0.1.0** | 单店日结 MVP：进货、售价、广告、租金、利润和复式记账 | [Releases](https://github.com/Remilia-Brocc/corner-business/releases/tag/v0.1.0) |

当前线上版本是 v0.3.0；v0.1.0 和 v0.2.0 可以通过对应 Release 的 Android APK 体验。

## 存档与数据

- 没有账号、后端或自动埋点；进度只保存在当前浏览器/设备的本地存储中。
- 游戏内右上角“存档”可以导出 JSON 备份，也可以重新导入。
- v0.1、v0.2 的旧存档会在第一次打开 v0.3 时自动迁移；旧日报会标记为旧版记录。
- 网页版、APK、不同浏览器之间的存档不互通；需要迁移时使用导出/导入 JSON。

## 隐私与数据说明
- 本游戏仅用于学习与娱乐，不构成投资建议；
- 游戏进度保存在本机，提交反馈会跳转到第三方问卷平台；
- 问卷中自愿填写的联系方式仅供反馈沟通，游戏和隐私数据不会公开。

## 反馈

- 游戏内顶栏和复盘页有“提交反馈”入口；
- 也可以直接填写：[问卷星](https://v.wjx.cn/vm/PLlHDDC.aspx#)；
- 复盘页可以一键“复制复盘摘要”，再粘贴到反馈表里，不需要手动记数字。
- QQ交流群：1140922165

## 关于这个仓库

这个仓库用于发布网页/PWA 构建和 Android 安装包：

- 根目录：在线网页/PWA 文件；
- [Releases](https://github.com/Remilia-Brocc/corner-business/releases)：各版本 Android APK，以及可选的离线 HTML；
- 当前网页由 GitHub Pages 提供，地址是 https://remilia-brocc.github.io/corner-business/。
