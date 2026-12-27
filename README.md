<p align="center">
  <img src="assets/readme-banner-1.7.0.svg" alt="清晏 PureFeed · 让信息更干净，让画面更纯粹" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/xuni288/QingYan/releases/latest"><img src="https://img.shields.io/github/v/release/xuni288/QingYan?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=2563eb" alt="GitHub release"></a>
  <img src="https://img.shields.io/badge/%E5%8F%91%E8%A1%8C%E5%BD%A2%E5%BC%8F-%E7%8B%AC%E7%AB%8B%20APK-1d4ed8" alt="distribution">
  <img src="https://img.shields.io/badge/%E9%80%82%E7%94%A8%E5%AE%BF%E4%B8%BB-%E6%8A%96%E9%9F%B3-0ea5e9" alt="target">
  <img src="https://img.shields.io/badge/%E7%B2%BE%E9%80%89%E8%AE%BE%E7%BD%AE-113%20%E9%A1%B9-3b82f6" alt="features">
</p>

# 清晏 1.7.0（PureFeed）

面向抖音的内容过滤与交互增强模块，基于 Xposed 框架接口开发。核心思路是：**用明确的作品字段做精准过滤，用干净通透的界面定制减少干扰，所有配置与统计均保存在本机**。

**[下载独立模块 APK（v1.7.0）](https://github.com/xuni288/QingYan/releases/latest)** · [安装与使用](#安装与使用) · [更新日志](CHANGELOG.md) · [问题反馈](https://github.com/xuni288/QingYan/issues)

> **本仓库托管范围说明**
> 本仓库为公开项目主页，仅包含**项目介绍、使用文档、实机脱敏截图与发行记录**，不含任何 Java 源码或 Gradle 工程文件。Releases 仅提供自研的**独立模块安装包** `QingYan-1.7.0-module-38.apk`（169,352 字节）。
>
> **边界声明：** 不在仓库或 Release 中托管抖音官方安装包、重打包/重签名的宿主客户端，也不包含任何签名私钥或设备日志。如需免 Root 内嵌使用，请自行从官方渠道获取原版抖音并按 LSPatch 标准流程合成。

---

## 1.7.0 本版核心更新

1. **登录兼容核心档 2 加密保护**：针对 LSPatch 免 Root 环境的登录兼容组件，采用「字符串密文化 + 内层 DEX 单独 R8 混淆 + AES-256-CTR 整体加密 + C 原生 `.so` 解密 + 内存 DEX 加载」组合保护：
   - 内层类内字符串字面量全部密文化存储、运行时按需解码；外层主 DEX 不含登录兼容类名及敏感特征字符串。
   - 每次构建生成独立随机密钥与 IV，密钥以双份掩码数组存储在原生库中，运行时拼装还原；C 层运行时动态生成 AES S 盒，JNI 函数动态注册，原生库仅导出最小入口符号。
   - 解密后的 DEX 通过 `InMemoryDexClassLoader` **在内存中直接加载**，不在设备磁盘生成明文 DEX 文件。
2. **液态玻璃 + 石墨蓝面板体验完整保留**：Android 12+ 支持系统硬件实时玻璃模糊（低版本自动回退高对比半透色板），深/浅双主题、贴底玻璃抽屉、无遮罩「透视」画面微调与全部次级弹窗底部玻璃卡片一应俱全，纯 Android Framework View 构建，零第三方 UI 依赖。
3. **113 项精选设置与空槽编号**：保持 9 个分组共 113 项功能设置，删除项以空槽保留编号零漂移；支持按名称或编号实时搜索、标签流编辑与配置导入导出向下兼容。

---

## 核心功能一览

- **视频字段级精准过滤**：覆盖广告、开屏、直播与预览、单图/多图图文、商品店铺推广、带货营销、音乐推广、短剧推荐卡与剧集作品等；覆盖推荐流、关注流与多列瀑布流，并带软硬分流防白屏保护。
- **已隐藏顶部标签彻底打不开（#139）**：隐藏顶部频道后，切向隐藏频道的滑动/跳转会被改道回推荐视频流，正常刷视频不受影响；「推荐」文字标签本身也可隐藏。
- **模块入口随你选（#140）**：开启时把「清晏设置」卡片放进侧边栏（自动跟随宿主侧边栏明暗，实时展示净化条数与版本号）并隐藏悬浮气泡；关闭时恢复可拖动、可调透明度的悬浮气泡。
- **下载保存与评论工具**：评论图片/视频与实况照片保存、格式与编码选择、按作者分目录、下载进度与链接净化、评论区主题与外观实时预览、双击/长按/分享快捷动作自定义等。

## 界面预览（1.7.0 实机实拍，仅模块面板区域）

![清晏 1.7.0 液态玻璃与石墨蓝界面：浅色概览、深色概览与模块管理](docs/images/showcase-1.7.0.png)

<details>
<summary>查看各界面单独大图（浅色概览 / 深色概览 / 模块管理 / 自检报告）</summary>

| 浅色概览 · 快捷概览 | 深色概览 · 石墨蓝玻璃 | 模块管理与检查更新 | 功能生效自检（`1.7.0`） |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/settings-overview-light-1.7.0.png" width="220"> | <img src="docs/images/settings-overview-dark-1.7.0.png" width="220"> | <img src="docs/images/settings-manage-1.7.0.png" width="220"> | <img src="docs/images/self-check-1.7.0.png" width="220"> |

> 截图均来自真实设备上的清晏设置面板，严格只裁切模块弹窗卡片区域，不含状态栏、宿主消息列表、个人账号或通知内容，也不包含任何设备品牌与型号信息。

</details>

---

## 环境与适配

| 项目 | 说明 |
| :--- | :--- |
| 模块版本 | `1.7.0`（`versionName`）/ `38`（`versionCode`），模块标签「清晏」 |
| 模块包名 / 作用域 | `dev.local.fusion` / 抖音 `com.ss.android.ugc.aweme` |
| 已实测宿主版本 | 抖音 **41.7.0**（`versionCode = 1400300`）；其他版本未保证兼容，未匹配或缺失的方法按独立组件降级跳过 |
| 框架形态 | 实测为 **免 Root LSPatch 内嵌（`sigBypassLevel=2`）** + 传统 Xposed API 82；Root LSPosed 独立加载环境未专项实测 |
| 系统环境 | **Android 17** 实机回归验收通过（覆盖内嵌模块加载与登录兼容全链路）；模块声明 `minSdk 26` / `targetSdk 34`，兼容 Android 15 等主流系统（Android 12+ 启用硬件玻璃模糊，低版本回退半透色板） |
| 形态适配 | 手机竖屏贴底抽屉与平板自适应分栏布局自动切换 |

---

## 安装与使用

### 方式一：已有 Xposed / LSPatch 环境（推荐）

1. 在 [Releases](https://github.com/xuni288/QingYan/releases/latest) 下载 `QingYan-1.7.0-module-38.apk`。
2. 安装 APK；在 LSPosed / LSPatch 管理界面中启用 **清晏**，作用域**只勾选抖音**（`com.ss.android.ugc.aweme`）。
3. 完全退出抖音（在系统应用管理中「强行停止」）后重新打开。
4. 打开清晏设置面板的入口：
   - **侧边栏入口（#140 默认开启）**：左上角「三」菜单 → 点击侧边栏中的 **「清晏设置」** 卡片；
   - **悬浮气泡（#140 关闭时）**：点击屏幕上的 `Q` / `清晏` 胶囊气泡；
   - **抖音设置页**：进入抖音「我 → 右上角菜单 → 设置」中的「清晏设置」入口。

### 方式二：免 Root LSPatch 内嵌（自行合成）

本仓库不提供内嵌宿主包。如需免 Root 使用，请：

1. 准备从官方渠道获取的抖音原包与 Release 中的 `QingYan-1.7.0-module-38.apk`。
2. 使用 LSPatch 标准流程将模块嵌入抖音（外层 `versionCode` 与原安装保持一致方可 `install -r` 覆盖保数据升级；不同外层版本代码覆盖会清除应用数据）。
3. **关于登录兼容与重新登录**：模块内置的登录兼容组件用于在 LSPatch 内嵌（存在官方 `origin.apk` 的场景）下兼容非官方签名环境的登录与会话校验。已处于登录态的包覆盖升级可直接保留登录；若遇登录态过期，请保留带登录兼容的同一包内完成登录，不要换用无兼容组件的包登录，以免触发设备/签名证明风控（如 `error_code=1049`）。

> 升级与回退：模块设置保存在抖音私有 `SharedPreferences`（保留项的 `feature_*` 键名跨版本不变），同外层版本代码覆盖升级可保留原配置与登录态。模块内置「检查更新」（版本胶囊或模块管理页点击）可直接查询本仓库最新 Release。

---

## 仓库内容与发行校验

- `README.md`：功能介绍、环境适配、安装与升级说明及 1.7.0 实机效果展示。
- `CHANGELOG.md`：1.7.0 更新记录与发行包 SHA-256 校验值。
- `assets/`、`docs/images/`：横幅与 1.7.0 纯面板实拍图。
- **Releases**：仅提供自研独立模块 APK（`QingYan-1.7.0-module-38.apk`）。

## 免责声明

本项目为个人学习与自用工具，仅供技术交流。使用任何第三方模块、框架注入或重签名客户端均可能带来账号风控与安全风险，请自行评估后谨慎使用。请勿用于商业售卖或二次打包冒充分发。所有商标与宿主程序版权归其各自权利人所有。
