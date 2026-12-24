# VI-MOD · VI 系列游戏增强

> 原生风格字幕 · 中文与双语 · 自定义车载电台 · 统一 MOD 设置 · 真实品牌名称  
> Native-style subtitles, custom radio stations, unified settings and real-world brand labels.

[下载 Alpha.1](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.1) · [全部版本](https://github.com/neversaywanan/VI-MOD/releases) · [问题反馈](https://github.com/neversaywanan/VI-MOD/issues)

**当前公开发行：1.0 Alpha.1 / VISE 0.9.8**。这是非官方 GTA VI 社区 MOD 套件的 Windows x64 预发布版本，提供已构建的运行包，不是稳定版。仅适用于下方列明的测试环境。

## 01 · 项目介绍

VI-MOD 希望让游戏的字幕、音乐和设置融入原生界面，而不是额外打开一个播放器或单独的设置窗口。

- **字幕增强**：保留原生文字风格，支持电台对白、音乐歌词、路人对白、警情通报，允许单语／双语及独立的字号、颜色、位置配置。
- **自定义电台**：把网易云、QQ 音乐接入原生电台轮盘与游戏混音器；使用本人账号有完整播放权限的歌曲。
- **统一配置入口**：在游戏原生设置里的 MOD 标签页管理组件；支持手柄与键盘操作。
- **轻量化品牌映射**：以名称替换为主，不替换车辆模型、纹理、物理或游戏经济。

> 下方为 2026 年 12 月 23 日的历史实机演示截图，部分文案和布局可能与发行版本略有差异。展示效果不代表所有场景必然命中，也不构成性能保证。

## 02 · 模组与实机截图

### VI-Sub · 字幕增强

四路独立字幕：电台、音乐、路人、警情。音乐支持多行歌词与 KTV 逐字高亮（取决于歌词源）；路人支持实验性的 3D 头顶字幕。支持中文、英文、双语，以及字号、颜色、透明度与位置配置。

<p align="center">
  <img src="docs/screenshots/03-vi-sub-bilingual-lyrics.jpg" width="49%" alt="VI-Sub 双语歌词与 KTV 高亮（历史实机）" />
  <img src="docs/screenshots/04-vi-sub-3d-npc.jpg" width="49%" alt="VI-Sub 路人 3D 字幕（历史实机）" />
</p>
<p align="center">
  <img src="docs/screenshots/05-vi-sub-dispatch.jpg" width="72%" alt="VI-Sub 双语警情通报（历史实机）" />
</p>

原版游戏字幕数据库与游戏原字体不随包分发，资源准备说明见安装章节。

### VI-Netease-Radio · 网易云

手机扫码登录本人账号，在游戏中选择每日推荐、我的最爱及其他可用歌单。支持原生电台混音、歌曲预加载、播放模式、音质及本地缓存设置。

<p align="center">
  <img src="docs/screenshots/01-netease-radio-wheel.jpg" width="72%" alt="网易云接入原生车载电台轮盘" />
</p>

### VI-QQ-Radio · QQ 音乐

支持 QQ 或微信扫码登录、我喜欢与今日推荐；原生电台轮盘切换、混音、缓存及歌词联动。Alpha.1 的 QQ 音质仅验证标准档，当前账号没有完整播放权限的曲目会跳过。

<p align="center">
  <img src="docs/screenshots/02-qq-radio-wheel.jpg" width="72%" alt="QQ 音乐接入原生车载电台轮盘" />
</p>

### VI-Radio-Manager · 统一电台管理

两家音乐平台共用电台注册、切台、PCM 混音管理及 VI-Sub 联动。模拟车载模式下，电台力求延续播放进度而非每次从歌单开头开始；快速切台与暂停恢复仍需实机回归。

*统一管理器负责上述网易云与 QQ 音乐原生电台轮盘的注册与切换；它不单独提供游戏 UI。*

VI-Radio-Manager 是两家电台的公共依赖，安装电台时不要单独移除。

### VI-Native-Settings · 原生设置

在原生设置页添加 MOD 标签，集中管理字幕和电台设置，无需额外常驻配置窗口。

<p align="center">
  <img src="docs/screenshots/06-native-settings-subtitles.jpg" width="88%" alt="MOD 原生标签与字幕设置" />
</p>

### VI-Real-Brand · 真实品牌名称

依据社区公开资料与游戏内对照，为部分车辆、服装、珠宝、武器等提供真实品牌名称映射；不修改模型、纹理、性能参数、价格或存档。它是社区映射，不代表相关商标权利人的官方授权，也不保证每项对应均准确。

*该模组独立实机截图待补充，不使用其他车辆画面冒充品牌名映射展示。*

> Alpha.1 公开包只包含以上六个 VI 组件及必要运行依赖；酷狗电台（VI-KG-Radio）仍在开发测试中，不包含在本发行版。

### 组件依赖与必装／选装说明

Alpha.1 的一键安装器按发行清单完整安装和回滚，**默认启用整套组件，不提供按模块拆装的勾选器**。下表用于理解依赖与日后的手动选装，不建议自行删除共享文件；需要精简安装请先联系作者。

| 组件／依赖 | 安装属性 | 依赖或作用 |
| --- | --- | --- |
| VISE + ViceHook + Luau 运行组件 | **必装基础** | 提供脚本、原生 API、加载与 UI 支持；发行包锁定的底层文件不可随意更换 |
| VI-Native-Settings | **使用游戏内 MOD 配置及扫码的必装组件** | 依赖 VISE；统一管理 VI-Sub、网易云与 QQ 音乐，不是音频播放器 |
| VI-Sub | 功能选装（建议保留） | 依赖 VISE/Luau；原版四路字幕需要配套数据库，显示外部电台歌词也需要它；不依赖自定义电台 |
| VI-Radio-Manager | **任一自定义电台的必装依赖** | 依赖 VISE／原生接口；提供共享电台注册、混音与播放状态；只用字幕或品牌时无需电台功能 |
| VI-Netease-Radio | 平台选装 | 依赖 RadioManager、独立联网连接器与后台运行时；通过 Native Settings 扫码和设置 |
| VI-QQ-Radio | 平台选装 | 依赖 RadioManager、独立联网连接器与后台运行时；通过 Native Settings 扫码和设置 |
| VI-Real-Brand | 功能选装 | 独立 Luau 名称映射脚本，只依赖基础 VISE/Luau，不依赖字幕或自定义电台 |

两家电台向 VI-Sub 提供可选的歌词快照，播放链路由 RadioManager 承担，不把 VI-Sub 作为混音依赖。Alpha.1 一键安装组合通过离线验证；对移除 VI-Sub 等单独选装组合尚未做全面实机验收。

```text
VISE / ViceHook / Luau 运行组件（基础）
├─ VI-Native-Settings（统一 MOD 配置与扫码入口）
├─ VI-Sub（四路字幕，可选外部电台歌词联动）
├─ VI-Radio-Manager（安装任一电台时必需）
│  ├─ VI-Netease-Radio（网易云独立后端）
│  └─ VI-QQ-Radio（QQ 音乐独立后端）
└─ VI-Real-Brand（独立名称映射）
```

## 03 · 下载、安装与使用

### 支持范围

| 环境 | 当前测试情况 |
| --- | --- |
| Windows 11 x64 · VODKA 0.9.1 | 前序 VI 版本实机测试；Alpha.1 安装、校验与回滚通过 |
| Windows 11 x64 · LMB 0.8.1 | 同上 |
| VISE 0.9.8 | 核心文件校验、必要菜单兼容性离线验证 |
| 其他核心、游戏版本、操作系统 | 未验证，不建议直接安装 |

**开发中、尚未公开发版（2026-12-24）：** 开发机 VODKA Launcher 0.9.2、LMB Launcher 0.8.1，两个运行环境的 VISE 0.9.9；仅表示当前开发环境，不代表上述 Alpha.1 兼容性已经扩展或新组合完成全面实机回归。

后续 Alpha 发行将以**解压、校验、一键安装、直接使用**为交付标准：在许可允许的范围内，自带必要字体、实际所需字幕数据库与运行时依赖，让用户无需自行拼凑；无法合法再分发的资源不擅自打包，并明确标注限制。当前 Alpha.1 为较早快照，字幕资源仍按下文独立准备。

目标游戏 Build：1.0.2.1。包内部分组件文件名标有 `vise0.9.7`，代表实际编译目标（ABI 1.10），不是误装，请勿自行重命名。不同硬件和驱动可能影响效果；当前发行组合尚未完成全面实机回归。

### 一键安装（新手推荐）

1. 确保已有可正常运行的合法游戏与受支持核心，**正常退出游戏及启动器**。
2. 在 [Releases](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.1) 下载 ZIP 和 SHA-256 校验文件，将压缩包完整解压至短路径，例如 `D:\VI-Series-Alpha`，先阅读包内 `README.zh-CN.md`。
3. 找到对应核心实际执行文件所在目录：
   - **VODKA**：包含 `vodka.exe` 的目录。
   - **LMB**：包含 `larp.exe` 的 **bin** 目录，而非外层启动器目录。
4. 双击 `Install.cmd`，按提示填写核心目录。先检查安装预览和冲突提示；确认无误后输入 `YES`。
5. 安装器会保存旧文件并校验写入结果。请记下备份目录，便于回滚。两套核心需要分别安装。

> 安装器检测到旧版重复插件或底层文件冲突时，请停止并联系作者；不要手动覆盖未知 DLL、删除原目录或关闭安全防护。包内附 `AI-Auto-Install.zh-CN.md`、`TEST-RESULTS.zh-CN.md`。

### Alpha.1 特有的资源准备（后续发行将尽量取消这一步）

因为本发行包不附原版游戏字幕数据库、音频或原字体，请使用自己有权使用的上游资源。

- 从 [LeonidaSub 官方 Releases](https://github.com/Rakanrkk/LeonidaSub/releases) 选择与数据库相容的 0.2.0 资源准备工具，在独立临时目录执行其资源准备流程。
- 把生成的数据库目录中 `music`、`radio`、`npc`、`police` 四个子目录复制到核心目录的 `VISub/leonida-db/`。不要把原版 LeonidaSub 插件、配置或 Hook 一起复制到游戏环境。
- 已有兼容数据库可以按包内说明重用，缺少资源时对应原版字幕可能不显示。路径异常时参考 `README.zh-CN.md`。外部音乐平台的歌词随授权歌曲提供，视歌词源而定。

### 进入游戏

1. 正常进入存档，打开 **设置 → MOD**。
2. 在字幕增强中选择语言、字号与颜色；3D 字幕按需开启。
3. 在网易云／QQ 音乐中使用自己的手机扫码登录，确认授权后选歌单；进入车辆，打开原生电台轮盘，切换至对应平台。
4. 初次缓冲可能需要等待。可按需要调整播放模式、音质及缓存；Alpha.1 的边下边播为实验选项，出现异常可先关闭排查。
5. 如需卸载，正常退出后双击 `Rollback.cmd`，输入安装时的备份路径并确认。不要整目录删除游戏或核心。

本发行包不包含游戏本体、核心启动器、游戏字体、歌曲、个人账号、存档或着色器缓存，不提供破解或解锁无权限音乐；仅支持账号实际具备完整播放权限的歌曲。

## 04 · 上游参考及致谢

VI 系列基于社区工具、字幕数据库准备流程及实现思路持续开发，感谢各上游贡献者。下列区分运行依赖与技术参考：

| 项目 | 在 VI 系列中的角色 |
| --- | --- |
| [VISE](https://github.com/letilav0/VISE) | MOD 运行框架、原生 UI 与 SDK（发行包 0.9.8；MIT） |
| [ViceHook](https://github.com/0x000NULL/vicehook) | 游戏原生接口与兼容层参考（MIT） |
| [LeonidaSub](https://github.com/Rakanrkk/LeonidaSub) | 字幕系统与数据库准备上游（MIT） |
| [Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus) · [GameSub Overlay](https://github.com/jimokulou2-ops/gamesub-overlay) · [GTAVI-Radio-ZH](https://github.com/liusihang/GTAVI-Radio-ZH) | 字幕资源、原始翻译及 HUD 实现的贡献；资料不随本包分发，遵守各自许可 |
| [GTA-VI-Spotify-Radio](https://github.com/c4k3ss/GTA-VI-Spotify-Radio) | 原生电台接入、播放架构参考；网易云实现源自其 v0.3.3（MIT） |
| [NeteaseCloudMusicApiEnhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) | 网易云连接器依赖（包内 4.34.3，MIT） |
| [qq-music-api](https://github.com/yakult-green-tea/qq-music-api) | QQ 音乐连接器依赖（包内 3.3.6，MIT） |
| [QQMusicApi-rs](https://github.com/jinzhongjia/QQMusicApi-rs) · [QQMusicApi](https://github.com/L-1124/QQMusicApi) | QQ 音乐界面与服务分离、业务模型等技术参考，不等同于账号或音源授权 |
| [gta6-carnames](https://github.com/haki6661/gta6-carnames) | 车辆名称映射数据与参考（MIT，许可范围见随包文件） |

上游许可证与署名见发布包内 `licenses/`、对应依赖附带的许可证以及 `LeonidaSub-NOTICE.md`。代码许可证不等于游戏内容、字幕、音乐及商标的使用权；不同资源受各自权利人及平台许可约束。本项目非 Rockstar Games、网易云音乐、QQ 音乐官方产品，不代表其关联或认可。

## 05 · 已知问题（Alpha.1）

| 模块 | 仍需内测反馈的情况 |
| --- | --- |
| VI-Sub 警情 | 0 星可能漏报、晚报或显示周边后台事件；高星与收队语音需进一步验证 |
| VI-Sub 歌词与 NPC | 重复歌词、长间奏、字幕同步与 3D 跟踪存在边界；缺少数据库或使用系统字体时显示效果可能不同 |
| 自定义电台 | 首曲缓冲较长、网络慢、快速切台、暂停恢复、歌曲交接偶发无声或异常 |
| 登录与权限 | 二维码可能过期或刷新失败；会员账号不代表所有歌曲可播，无完整授权的音源会跳过 |
| Native Settings | 核心升级、不同分辨率／语言、其他 MOD 或补帧叠加可能造成菜单消失、按键穿透、布局与显示异常 |
| 性能与稳定性 | 可能出现长帧、音频断续、兼容性或稳定性问题，尚无全量实机回归 |

### 反馈与支持

在 [GitHub Issues](https://github.com/neversaywanan/VI-MOD/issues) 提交问题，也可在小黑盒私聊作者。请附核心与版本、VI 版本、复现时间和步骤、实际／期望表现、截图；性能问题尽量提供同场景开启／关闭 MOD 的基础 FPS 与 1% Low 对照。

日志仅提交相关脱敏片段：`vise.log`、`plugins/LeonidaSubEnhance.probe.log`、`plugins/vi-radio-netease.log`。**请勿上传二维码、Cookie、登录凭据、播放链接、个人歌单、存档或其他隐私数据。**

---

### English summary

VI-MOD is an unofficial Windows x64 community enhancement suite for GTA VI. Alpha.1 includes VI-Sub, NetEase and QQ Radio, Radio Manager, Native Settings and Real Brand labels. Only the VODKA 0.9.1 and LMB 0.8.1 environments are listed as tested; full gameplay regression is pending. Download the release and checksum, quit the game and launcher, extract the ZIP and follow the included installation guide. The core, game, subtitle databases, original fonts, songs and personal account data are not distributed in this release. Play only tracks available to your own authorized account.

[Releases](https://github.com/neversaywanan/VI-MOD/releases) · [Issues](https://github.com/neversaywanan/VI-MOD/issues)
