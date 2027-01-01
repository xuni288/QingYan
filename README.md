<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark-1.7.4.svg">
    <img src="assets/hero-light-1.7.4.svg" alt="清晏 PureFeed — 让信息更干净，让画面更纯粹" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/xuni288/QingYan/releases/latest"><strong>下载独立模块</strong></a>
  &nbsp;·&nbsp; <a href="#功能亮点">功能亮点</a>
  &nbsp;·&nbsp; <a href="#界面预览">界面预览</a>
  &nbsp;·&nbsp; <a href="#适配环境">适配环境</a>
  &nbsp;·&nbsp; <a href="#安装与使用">安装指南</a>
  &nbsp;·&nbsp; <a href="#常见问题">常见问题</a>
  &nbsp;·&nbsp; <a href="CHANGELOG.md">更新日志</a>
</p>

<br>

> [!NOTE]
> **仓库说明**：本仓库用于展示清晏的功能介绍、使用文档与实机界面，仅通过 [Releases](https://github.com/xuni288/QingYan/releases/latest) 发布自研的**独立模块安装包**（不含抖音官方安装包或内嵌宿主）。免 Root 内嵌使用可按下方教程用官方原包自行合成。

## 功能亮点

清晏是一款面向抖音的 Xposed 内容过滤与交互增强模块：用明确的作品字段做过滤，用干净通透的液态玻璃面板定制界面。所有配置与净化统计均保存在本机，纯系统 View 构建，轻量不臃肿。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/icons/filter.svg" width="40" alt="精准视频过滤">
      <br><strong>精准视频过滤</strong>
      <p>按作品字段过滤广告、直播预览、单/多图图文、商品店铺、带货与音乐推广、短剧推荐卡等；覆盖推荐、关注与多列瀑布流，带防白屏分流保护。</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/icons/tabs.svg" width="40" alt="纯刷与标签锁定">
      <br><strong>纯刷模式与标签锁定</strong>
      <p>隐藏顶部频道后，滑向隐藏频道会自动改道回推荐视频流，真正打不开隐藏页；「推荐」文字也可隐藏，只留纯粹播放画面。</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/icons/glass.svg" width="40" alt="液态玻璃面板">
      <br><strong>液态玻璃交互面板</strong>
      <p>液态玻璃搭配石墨蓝与冰蓝水滴徽标，支持深浅双主题、手机贴底抽屉、平板自适应分栏与无遮罩「透视」微调。</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/icons/save.svg" width="40" alt="下载与评论增强">
      <br><strong>下载与评论增强</strong>
      <p>保存评论图片/视频与实况照片、按作者分目录归档、链接净化、评论区主题与字号实时预览，以及双击与长按快捷手势。</p>
    </td>
  </tr>
</table>

**1.7.4 更新摘要**：双击手势覆盖屏幕全范围（含两侧边缘，横竖屏一致），左右两侧双击不再误触点赞，同时保护搜索、评论、分享等按钮的原生单击；分享面板下载入口注入更稳定、即开即现，支持相同内容自动去重并计入导出记录，新增慢线路自动切换与更多下载端口兼容；修复部分合集样式详情页双击无法打开评论的问题；配置导出导入补齐双击模式与时长角标项；移除无效的「退出时保留后台」项，精选设置调整为 **112 项**（其余编号保持不变）。完整记录见 [CHANGELOG.md](CHANGELOG.md)。

<details>
<summary><strong>查看 112 项功能分组总览（9 个分组）</strong></summary>

| 分组 | 数量 | 主要内容 |
| :--- | :---: | :--- |
| 快捷概览 | — | 高频开关汇总、净化条数统计、深浅色主题、显示编号开关、常用工具直达 |
| 首页净化 | 20 | 顶部/底部导航标签隐藏、右栏头像/点赞/评论/收藏/唱片入口、昵称文案与贴纸 |
| 透明与沉浸 | 11 | 顶栏/底栏/右栏与文案实时透明度、状态栏/导航栏透明、清爽模式 |
| 视频过滤 | 23 | 广告、开屏、直播/预览、图文、推荐卡、商品、带货、音乐与标签流关键词类型 |
| 高级过滤 | 7 | 作者黑白名单、关键词白名单、短剧推荐卡与剧集作品区分、过滤统计 |
| 播放控制 | 12 | 自动连播与延迟、5 档倍速、返回保持进度、防误触刷新、时长角标 |
| 手势操作 | 9 | 双击屏幕动作（四选一）、长按上下半屏、快捷菜单自定义、误触确认 |
| 下载保存 | 12 | 评论媒体保存、GIF/MP4 格式、实况照片、编码与目录设置、进度通知 |
| 评论与其他 | 6 | 评论区主题外观实时预览、评论快捷操作、弹窗关键词屏蔽 |
| 模块管理 | 12 | 抖音设置页入口、功能自检、诊断报告、配置导入导出、`#139–#144` 入口与更新 |

</details>

## 界面预览

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/showcase-dark-1.7.1.png">
    <img src="docs/images/showcase-light-1.7.1.png" alt="清晏 1.7.1 液态玻璃界面实机展示" width="100%">
  </picture>
</p>

<p align="center"><sub>随系统主题自动切换浅色 / 深色预览 · 截图仅裁切模块面板区域，不含账号与设备信息</sub></p>

<details>
<summary>查看单独大图（浅色概览 / 深色概览 / 模块管理 / 功能自检）</summary>
<br>

| 浅色概览 | 深色概览 | 模块管理 | 功能自检 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/settings-overview-light-1.7.1.png" width="210" alt="浅色概览"> | <img src="docs/images/settings-overview-dark-1.7.1.png" width="210" alt="深色概览"> | <img src="docs/images/settings-manage-1.7.1.png" width="210" alt="模块管理"> | <img src="docs/images/self-check-1.7.1.png" width="210" alt="功能自检"> |

</details>

## 适配环境

| 项目 | 说明 |
| :--- | :--- |
| 当前版本 | `1.7.4`（`versionName`）/ `42`（`versionCode`），模块标签「清晏」 |
| 模块包名 / 作用域 | `dev.local.fusion` / 抖音 `com.ss.android.ugc.aweme`（启用时只勾选抖音） |
| 适配宿主 | 抖音 **41.7.0**（`versionCode = 1400300`）；其他版本按独立组件降级跳过未匹配项 |
| 运行形态 | 实测为 **免 Root LSPatch 内嵌（`sigBypassLevel=2`）**；Root LSPosed 独立加载环境未专项实测 |
| 系统要求 | `minSdk 26`（Android 8.0）/ `targetSdk 34`；**Android 17** 平板与 **Android 15** 手机实机验证通过 |
| 屏幕形态 | 手机竖屏贴底抽屉与平板自适应分栏自动切换，手机/平板屏幕宽度 `<540dp` 为手机布局 |

## 安装与使用

> [!TIP]
> **三种方式打开清晏面板**：
> 1. 侧边栏卡片（默认开启 `#140`）：抖音左上角「三」菜单 → 点击 **「清晏设置」** 卡片；
> 2. 悬浮气泡：在模块管理里关闭侧边栏入口后，视频页会出现可拖动、可调透明度的 `Q` 气泡；
> 3. 抖音设置页：「我 → 右上角菜单 → 设置」中找到 **清晏设置** 入口。

### 方式一：已有 LSPatch / 框架环境（推荐）

1. 前往 [Releases](https://github.com/xuni288/QingYan/releases/latest) 下载 `QingYan-1.7.4-module-42.apk`。
2. 在 LSPatch 管理器中导入该模块并启用，作用域**只勾选抖音**（`com.ss.android.ugc.aweme`）。
3. 在系统应用信息中**强行停止**抖音，再重新打开即可生效。

### 方式二：免 Root 自行内嵌合成

<details>
<summary><strong>展开 LSPatch 自行合成步骤与覆盖升级注意事项</strong></summary>
<br>

1. 从官方渠道获取抖音原版安装包，并下载本仓库 Release 的 `QingYan-1.7.4-module-42.apk`。
2. 使用 LSPatch 标准流程（嵌入模块模式）将模块打进官方包。
3. 安装合成后的包（若手机已装同签名同版本代码的抖音，可直接覆盖安装保留数据）。

</details>

> [!IMPORTANT]
> **覆盖升级与登录态保留**：外层 `versionCode` 必须与当前已装版本一致（本适配为 `1400300`）才能用 `adb install -r` 保数据覆盖；版本代码不一致的覆盖会清除抖音全部本地数据。如需重新登录，请保留同一内嵌包完成登录，不要随意更换不同签名的宿主包。

## 常见问题

<details>
<summary><strong>隐藏了顶部标签，左滑还是进了别的页面？</strong></summary>

请确认模块管理中的「禁止滑入已隐藏顶部标签页」（`#139`）已开启，并在首页净化中勾选了对应标签。开启后隐藏频道已锁定改道回推荐页，左滑不会再进入这些频道。

</details>

<details>
<summary><strong>清晏面板开了深色，为什么侧边栏的「清晏设置」卡片还是浅色？</strong></summary>

这是刻意设计：侧边栏卡片会自动读取抖音侧边栏本身的明暗来决定外观，与面板内「面板外观」的深浅色开关互不影响。想看深色玻璃面板，只需在「快捷概览 → 面板外观」切到深色即可。

</details>

<details>
<summary><strong>换设备或重装后，以前的过滤配置能带过去吗？</strong></summary>

可以。在「模块管理 → 配置导入与导出」导出配置到剪贴板或文件，在新设备的同一页面粘贴导入即可。保留项的设置键名跨版本不变，同外层版本覆盖升级也会自动保留配置。

</details>

## 声明与反馈

- 过滤判据基于公开作品字段匹配，抖音更新字段或规则变动可能造成个别误判，可在「过滤配置」中微调或按作者白名单保护。
- 本项目为个人学习与技术交流用途，使用第三方模块修改客户端存在账号异常风险，请自行评估后谨慎使用。请勿用于商业售卖或冒充分发；相关商标与宿主版权归各自权利人所有。
- 遇到问题或有功能建议，欢迎到 [Issues](https://github.com/xuni288/QingYan/issues) 反馈。

---

<p align="center"><sub>清晏 PureFeed · 让信息更干净，让画面更纯粹</sub></p>
