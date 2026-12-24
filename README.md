# VI-MOD · VI 系列游戏增强

> 原生风格字幕 · 中文与双语 · 自定义车载电台 · 统一 MOD 设置 · 真实品牌名称  
> Native-style subtitles, custom radio stations, unified settings and real-world brand labels.

[下载 Alpha.3](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.3) · [历史 Alpha.2](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.2) · [历史 Alpha.1](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.1) · [全部版本](https://github.com/neversaywanan/VI-MOD/releases) · [问题反馈](https://github.com/neversaywanan/VI-MOD/issues)

**当前版本：1.0 Alpha.3 / VISE 0.9.10**。这是非官方 GTA VI 社区 MOD 套件的 Windows x64 预发布版本，提供已构建的运行包，不是稳定版。仅适用于下方列明的测试环境。

## 01 · 项目介绍

VI-MOD 希望让游戏的字幕、音乐和设置融入原生界面，而不是额外打开一个播放器或单独的设置窗口。

- **字幕增强**：保留原生文字风格，支持电台对白、音乐歌词、路人对白、警情通报，允许单语／双语及独立的字号、颜色、位置配置。
- **自定义电台**：把网易云、QQ 音乐和酷狗音乐接入原生电台轮盘与游戏混音器；使用本人账号有完整播放权限的歌曲。
- **统一配置入口**：在游戏原生设置里的 MOD 标签页管理组件；支持手柄与键盘操作。
- **轻量化品牌映射**：以名称替换为主，不替换车辆模型、纹理、物理或游戏经济。

> 下方为 2026 年 12 月 23 日 Alpha.1 前后历史实机演示截图，部分文案和布局可能与当前版本有差异；酷狗及新版预览的独立实机截图待补。展示效果不代表所有场景必然命中，也不构成性能保证。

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

主包包含开源兼容字体；字幕数据库及配套字体可按下方资源导入说明单独准备。警情数据库不包含在资源附件中。

### VI-Netease-Radio · 网易云

手机扫码登录本人账号，在游戏中选择每日推荐、我的最爱及其他可用歌单。支持原生电台混音、歌曲预加载、播放模式、音质及本地缓存设置。

<p align="center">
  <img src="docs/screenshots/01-netease-radio-wheel.jpg" width="72%" alt="网易云接入原生车载电台轮盘" />
</p>

### VI-QQ-Radio · QQ 音乐

支持 QQ 或微信扫码登录、我喜欢与今日推荐；原生电台轮盘切换、混音、缓存及歌词联动。目前 QQ 音质仅验证标准档，当前账号没有完整播放权限的曲目会跳过。

<p align="center">
  <img src="docs/screenshots/02-qq-radio-wheel.jpg" width="72%" alt="QQ 音乐接入原生车载电台轮盘" />
</p>

### VI-KG-Radio · 酷狗音乐（新加入，实验性）

手机扫码登录本人酷狗账号，通过每日推荐、用户自建与收藏歌单使用原生电台轮盘、游戏混音、缓存及 VI-Sub 歌词联动。无完整播放权限或不符合授权音源校验的歌曲自动跳过；当前为实验组件，首曲准备、歌单刷新、切台与下车后的连续性仍需实机验证。

*酷狗电台独立实机截图待补，不使用其他平台画面冒充。*

### VI-Radio-Manager · 统一电台管理

三家音乐平台共用电台注册、切台、PCM 混音管理及 VI-Sub 联动。模拟车载模式下，电台力求延续播放进度而非每次从歌单开头开始；快速切台与暂停恢复仍需实机回归。

*统一管理器负责上述原生电台轮盘的注册与切换；它不单独提供游戏 UI。*

VI-Radio-Manager 是三家电台的公共依赖，安装电台时不要单独移除。

### VI-Native-Settings · 原生设置

在原生设置页添加 MOD 标签，集中管理字幕和三台电台设置，无需额外常驻配置窗口。三平台统一扫码和登录状态提示；二维码无额外标题。颜色与位置共 22 个选项提供 HUD 图片预览，其余使用文字说明。菜单二维码与 HUD 预览统一跟随 VI-Sub 的「兼容性渲染」：关闭使用 DX12，开启使用独立 D3D11，实时切换且同一时刻只用一条路径。

<p align="center">
  <img src="docs/screenshots/06-native-settings-subtitles.jpg" width="88%" alt="MOD 原生标签与字幕设置" />
</p>

### VI-Real-Brand · 真实品牌名称

依据社区公开资料与游戏内对照，为部分车辆、服装、珠宝、武器等提供真实品牌名称映射；不修改模型、纹理、性能参数、价格或存档。它是社区映射，不代表相关商标权利人的官方授权，也不保证每项对应均准确。

*该模组独立实机截图待补充，不使用其他车辆画面冒充品牌名映射展示。*

> Alpha.3 包含以上七个 VI 组件与必要运行依赖。Alpha.1 历史版本只有六组件，不含酷狗。

### 组件依赖与必装／选装说明

Alpha.3 推荐使用随包中文 BAT 一键安装，默认安装整套组件并保留回滚备份。不再提供 GUI 安装器；不要手动拆除共享目录。

| 组件／依赖 | 安装属性 | 依赖或作用 |
| --- | --- | --- |
| VISE + ViceHook + Luau 运行组件 | **必装基础** | 提供脚本、原生 API、加载与 UI 支持；发行包锁定的底层文件不可随意更换 |
| VI-Native-Settings | **使用游戏内 MOD 配置及扫码的必装组件** | 依赖 VISE；统一管理 VI-Sub、网易云、QQ 音乐与酷狗，不是音频播放器 |
| VI-Sub | 功能选装（建议保留） | 依赖 VISE/Luau；原版四路字幕需要配套数据库，显示外部电台歌词也需要它；不依赖自定义电台 |
| VI-Radio-Manager | **任一自定义电台的必装依赖** | 依赖 VISE／原生接口；提供共享电台注册、混音与播放状态；只用字幕或品牌时无需电台功能 |
| VI-Netease-Radio | 平台选装 | 依赖 RadioManager、独立联网连接器与后台运行时；通过 Native Settings 扫码和设置 |
| VI-QQ-Radio | 平台选装 | 依赖 RadioManager、独立联网连接器与后台运行时；通过 Native Settings 扫码和设置 |
| VI-KG-Radio | 平台选装（实验性） | 依赖 RadioManager、独立酷狗连接器及运行依赖（含共享 `VI-Radio/VI-QQ-Radio` 下的解码／二维码运行文件）；通过 Native Settings 扫码和设置 |
| VI-Real-Brand | 功能选装 | 独立 Luau 名称映射脚本，只依赖基础 VISE/Luau，不依赖字幕或自定义电台 |

**共享运行依赖：** 酷狗复用发行包 `VI-Radio/VI-QQ-Radio` 目录中的部分解码和扫码模块；该目录名不代表只供 QQ 使用。即使不启用 QQ 音乐电台，也不得手动删除这些共享文件。

三家电台向 VI-Sub 提供可选的歌词快照，播放链路由 RadioManager 承担，不把 VI-Sub 作为混音依赖。整套七组件的安装、旧版迁移、重复安装及回滚通过隔离测试；对移除 VI-Sub 等选装组合不承诺全面实机验收。

```text
VISE / ViceHook / Luau 运行组件（基础）
├─ VI-Native-Settings（统一 MOD 配置与扫码入口）
├─ VI-Sub（四路字幕，可选外部电台歌词联动）
├─ VI-Radio-Manager（安装任一电台时必需）
│  ├─ VI-Netease-Radio（网易云独立后端）
│  ├─ VI-QQ-Radio（QQ 音乐独立后端）
│  └─ VI-KG-Radio（酷狗独立后端）
└─ VI-Real-Brand（独立名称映射）
```

## 03 · 下载、安装与使用

**当前版本：Alpha.3（VISE 0.9.10）** · Windows x64 · 游戏 Build 1.0.2.1

| 测试环境 | 验证状态 |
| --- | --- |
| VODKA Launcher 0.9.2 | 已定位旧 A3 安装后 MOD 页缺失原因；新版 BAT 隔离安装、旧版迁移、重复安装与回滚通过，待完整实机验收 |
| LMB Launcher 0.8.1 | 前序版本实机测试及安装验证通过；A3 修复包完整实机验收待完成 |
| 其他核心或游戏版本 | 未验证 |

### 下载

前往 [Alpha.3 发布页](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.3)：

- [VI-MOD 主包](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.3/VI-Series-1.0-alpha.3-vise0.9.10-BAT-Hotfix.zip)（约 147 MiB）：包含七个 MOD、配套 VISE 和运行环境。
- [resources.zip](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.3/resources.zip)（约 25 MiB）：字幕及字体资源，**不含警情数据库**。
- [对应源码包](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.3/VI-Series-1.0-alpha.3-Corresponding-Source-BAT-Hotfix.zip)（约 60 MiB）：仅供开发者，不需要下载即可玩。

### 1. 一键安装（推荐）

1. 正常退出游戏及核心启动器，将主包完整解压至任意独立文件夹。
2. 双击 `Install.bat`，按中文提示输入**目标核心目录**：
   - VODKA：包含 `vodka.exe` 的目录，例如 `runtime\vodka`。
   - LMB：包含 `larp.exe` 的目录，例如 `runtime\LMB\bin`。
3. 输入 `Y` 确认即可。工具自动处理旧版 VI 文件、备份与安装，无需自行安装 Python。

如需撤销，退出游戏后运行 `Rollback.bat`，输入安装时显示的备份目录。

### 2. 手动安装

适合熟悉文件管理的用户。先退出游戏及启动器，备份旧文件；目标目录仍然是上面指定的**核心 EXE 所在目录**，不是启动器总目录。把主包内以下内容直接复制到目标核心目录，保持原有层级：

| 主包内容 | 复制位置及用途 |
| --- | --- |
| `ViceHook.dll`、`vise_core.dll`、`xinput1_4.dll`、`vise-bundle.json` | 核心根目录，配套 VISE 基础环境 |
| `vise.ini` | 核心根目录；已有配置时先备份，保留原有有效配置 |
| `profiles/` | 核心根目录，合并游戏版本及原生接口配置 |
| `plugins/` | 核心根目录，合并六个 VI ASI、VISE Luau 插件及所需辅助文件 |
| `scripts/` | 核心根目录，合并 HUD、真实品牌等 Luau 脚本及库 |
| `VISub/`、`LeonidaSubEnhance/` | 核心根目录，字幕组件及运行依赖 |
| `VI-Radio/`、`VI-QQ-Radio/`、`VI-KG-Radio/` | 核心根目录，三平台电台及共享运行依赖 |
| `licenses/`、`NOTICE.md`、`LICENSE.txt`、`COPYING` | 保留随包许可与声明 |

安装后的目录结构如下（以 VODKA 为例，LMB 的目标为 `runtime\LMB\bin`）：

```text
runtime/vodka/
├── vodka.exe                   （用户原有文件）
├── ViceHook.dll
├── vise_core.dll
├── xinput1_4.dll
├── vise.ini
├── vise-bundle.json
├── profiles/
├── plugins/
├── scripts/
├── VISub/
├── LeonidaSubEnhance/
├── VI-Radio/
├── VI-QQ-Radio/
└── VI-KG-Radio/
```

**旧版升级注意：** 如存在旧 A3 的 `packages/VI-MODS/`，推荐使用 BAT 自动迁移并备份；不要让旧 package 与新插件同时加载，也不要直接删除其中的账号、配置和字幕资源。不要覆盖不明第三方 DLL 或删除其他 MOD。不要把主包整体放进 `packages/`（VISE 的单包文件数量限制会导致 MOD 页无法加载）。

### 3. 资源导入

下载 [resources.zip](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.3/resources.zip) 并解压。打开解压后的 `resources/` 文件夹，将里面的 **`VISub/` 文件夹**复制到目标核心目录，与主包的 `VISub/` 合并：

- VODKA：`runtime\vodka\VISub\`
- LMB：`runtime\LMB\bin\VISub\`

不要把外层 `resources/` 整个复制进去。正确目录示例：

```text
目标核心目录/
└── VISub/
    ├── fonts/
    └── leonida-db/
        ├── music/
        ├── npc/
        ├── radio/
        └── police/
```

资源附件包含配套字体及音乐歌词、路人、电台字幕数据，**不含警情数据库**。

如需警情字幕，请从 [Veyra-LocalizationPlus 原始警情数据库下载页](https://github.com/liusihang/Veyra-LocalizationPlus/releases/tag/localizationplus-db-2026.12.7) 下载 `LocalizationPlus-Database-Police-2026.12.7.zip`，按上游说明解压并将所需数据库放入：

- VODKA：`runtime\vodka\VISub\leonida-db\police\`
- LMB：`runtime\LMB\bin\VISub\leonida-db\police\`

确认 `unified.subtitles.zh-Hans.sqlite` 位于此目录内；`police-metadata.sqlite` 为可选的增强元数据。缺少警情数据库时，其他组件仍可独立使用。

> 资源受原权利人保护，遵循上游许可与使用范围。请仅导入有权使用的资源；GPL 代码许可证不授予对第三方字体、游戏字幕、音乐或商标的权利。

安装并导入资源后，正常启动游戏，进入 **设置 → MOD**，按需配置字幕、扫码登录电台并选择歌单。自定义电台仅使用账号有完整播放权限的音源。

## 04 · 上游参考及致谢

VI 系列基于社区工具、字幕数据库准备流程及实现思路持续开发，感谢各上游贡献者。下列区分运行依赖与技术参考：

| 项目 | 在 VI 系列中的角色 |
| --- | --- |
| [VISE](https://github.com/letilav0/VISE) | MOD 运行框架、原生 UI 与 SDK（发行包运行时 0.9.10；MIT） |
| [ViceHook](https://github.com/0x000NULL/vicehook) | 游戏原生接口与兼容层参考（MIT） |
| [LeonidaSub](https://github.com/Rakanrkk/LeonidaSub) | 字幕系统与数据库准备上游（MIT） |
| [Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus) · [GameSub Overlay](https://github.com/jimokulou2-ops/gamesub-overlay) · [GTAVI-Radio-ZH](https://github.com/liusihang/GTAVI-Radio-ZH) | 字幕资源、原始翻译及 HUD 实现的贡献；资源遵守各自许可，警情数据库从上游单独获取 |
| [GTA-VI-Spotify-Radio](https://github.com/c4k3ss/GTA-VI-Spotify-Radio) | 原生电台接入、播放架构参考；网易云实现源自其 v0.3.3（MIT） |
| [NeteaseCloudMusicApiEnhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) | 网易云连接器依赖（包内 4.34.3，MIT） |
| [qq-music-api](https://github.com/yakult-green-tea/qq-music-api) | QQ 音乐连接器依赖（包内 3.3.6，MIT） |
| [QQMusicApi-rs](https://github.com/jinzhongjia/QQMusicApi-rs) · [QQMusicApi](https://github.com/L-1124/QQMusicApi) | QQ 音乐界面与服务分离、业务模型等技术参考，不等同于账号或音源授权 |
| [gta6-carnames](https://github.com/haki6661/gta6-carnames) | 车辆名称映射数据与参考（MIT，许可范围见随包文件） |
| [kugouMusic-api-cpplayer](https://github.com/Aurora-Nasa-1/kugouMusic-api-cpplayer) | 酷狗原生连接器参考及 SDK（运行 DLL v0.6.0 / C ABI v1，MIT；构建依赖许可随包） |
| Noto Sans SC | SIL Open Font License 1.1 开源兼容字体；授权文件和署名随包，非游戏原字体 |



VI-MOD 自有代码采用 GPL-3.0-only；第三方组件仍遵循各自原许可。对应源码按许可要求单独提供，具体下载文件见 Release 资产。上游许可证与署名见发布包内 `licenses/`、对应依赖附带的许可证以及 `LeonidaSub-NOTICE.md`。代码许可证不等于游戏内容、字幕、音乐及商标的使用权；不同资源受各自权利人及平台许可约束。本项目非 Rockstar Games、网易云音乐、QQ 音乐、酷狗音乐官方产品，不代表其关联或认可。

## 05 · 已知问题（Alpha.3）

| 模块 | 仍需内测反馈的情况 |
| --- | --- |
| VI-Sub 警情 | 0 星可能漏报、晚报或显示周边后台事件；高星与收队语音需进一步验证 |
| VI-Sub 歌词与 NPC | 重复歌词、长间奏、字幕同步与 3D 跟踪存在边界；已收到路人或音乐字幕开启后卡顿的反馈，仍待实机确认优化 |
| 自定义电台 | 首曲缓冲较长、网络慢、快速切台、暂停恢复、歌曲交接偶发无声或异常；酷狗为新增实验组件，需单独验收 |
| 登录与权限 | 二维码可能过期或刷新失败；会员账号不代表所有歌曲可播，无完整授权的音源会跳过 |
| Native Settings / FG | 核心升级、不同分辨率／语言、其他 MOD 或补帧叠加可能造成菜单消失、按键穿透、布局或 HUD 闪烁；A3 BAT 修复旧 package 文件数量超限导致的 MOD 页完全缺失；渲染与完整游戏回归仍待验收 |
| 性能与稳定性 | 可能出现长帧、音频断续、兼容性或稳定性问题，尚无全量实机回归 |

### 反馈与支持

在 [GitHub Issues](https://github.com/neversaywanan/VI-MOD/issues) 提交问题，也可在小黑盒私聊作者。请附核心与版本、VI 版本、复现时间和步骤、实际／期望表现、截图；性能问题尽量提供同场景开启／关闭 MOD 的基础 FPS 与 1% Low 对照。

日志仅提交相关脱敏片段：`vise.log`、`plugins/LeonidaSubEnhance.probe.log`、`plugins/vi-radio-netease.log`。**请勿上传二维码、Cookie、登录凭据、播放链接、个人歌单、存档或其他隐私数据。**

---

### English summary

VI-MOD is an unofficial Windows x64 community enhancement suite for GTA VI. Alpha.3 bundles VISE 0.9.10 and seven components. The recommended installation is to extract the main archive, run Install.bat, and select the folder containing vodka.exe or larp.exe. Manual installation must preserve the root folder layout above. Extract resources.zip and merge its inner VISub folder into the core directory; police subtitles require the separate upstream database linked above. Install and rollback were tested in isolation; full gameplay validation remains pending. Play only tracks available to your own authorized account. Third-party resources remain subject to their respective rights and licenses.

[Releases](https://github.com/neversaywanan/VI-MOD/releases) · [Issues](https://github.com/neversaywanan/VI-MOD/issues)
