# VI-MOD · VI 系列游戏增强

> 原生风格字幕 · 中文与双语 · 自定义车载电台 · 统一 MOD 设置 · 真实品牌名称  
> Native-style subtitles, custom radio stations, unified settings and real-world brand labels.

[下载 Alpha.2](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.2) · [历史 Alpha.1](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.1) · [全部版本](https://github.com/neversaywanan/VI-MOD/releases) · [问题反馈](https://github.com/neversaywanan/VI-MOD/issues)

**当前版本：1.0 Alpha.2 / VISE 0.9.9**。这是非官方 GTA VI 社区 MOD 套件的 Windows x64 预发布版本，提供已构建的运行包，不是稳定版。仅适用于下方列明的测试环境。

## 01 · 项目介绍

VI-MOD 希望让游戏的字幕、音乐和设置融入原生界面，而不是额外打开一个播放器或单独的设置窗口。

- **字幕增强**：保留原生文字风格，支持电台对白、音乐歌词、路人对白、警情通报，允许单语／双语及独立的字号、颜色、位置配置。
- **自定义电台**：把网易云、QQ 音乐和酷狗音乐接入原生电台轮盘与游戏混音器；使用本人账号有完整播放权限的歌曲。
- **统一配置入口**：在游戏原生设置里的 MOD 标签页管理组件；支持手柄与键盘操作。
- **轻量化品牌映射**：以名称替换为主，不替换车辆模型、纹理、物理或游戏经济。

> 下方为 2026 年 12 月 23 日 Alpha.1 前后历史实机演示截图，部分文案和布局可能与 Alpha.2 有差异；酷狗及新版预览的独立实机截图待补。展示效果不代表所有场景必然命中，也不构成性能保证。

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

Alpha.2 包含许可允许再分发的字体，原版游戏字幕数据库与游戏原字体不随包分发，支持通过随包本地导入工具准备兼容数据库，见安装章节。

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

> Alpha.2 包含以上七个 VI 组件与必要运行依赖。Alpha.1 历史版本只有六组件，不含酷狗。

### 组件依赖与必装／选装说明

Alpha.2 的一键安装器按发行清单完整安装和回滚，默认启用整套组件。独立图形更新器可在安装后启停可选组件并联动电台依赖，不删除共享资源；不要手动拆除共享目录。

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

三家电台向 VI-Sub 提供可选的歌词快照，播放链路由 RadioManager 承担，不把 VI-Sub 作为混音依赖。整套七组件安装、重复安装及回滚通过隔离测试；对移除 VI-Sub 等选装组合不承诺全面实机验收。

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

### 支持范围

| 安装环境 | Alpha.2 当前测试状态 |
| --- | --- |
| Windows 11 x64 · VODKA Launcher 0.9.2 | 七组件独立目录安装、重复安装、5856 文件哈希与回滚通过；FG 下四 HUD 恢复效果尚需实际验收 |
| Windows 11 x64 · LMB Launcher 0.8.1 | 七组件独立目录安装、重复安装、5856 文件哈希与回滚通过；完整新包实机回归尚待 |
| VISE 0.9.9 | 运行时锁定版本；核心文件哈希核验、原生设置双路径离线回归通过 |
| 其他核心、游戏版本、操作系统 | 未验证，不建议直接安装 |

历史 [Alpha.1](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.1) 面向 VODKA 0.9.1、LMB 0.8.1、VISE 0.9.8 六组件；当时前序实机测试、安装和回滚校验通过，未完成全量实机回归。上述 Alpha.2 开发目标不能反向认定为 Alpha.1 已兼容。

酷狗启动标记已补齐（其实际接口编译目标 `0.9.8`，不是运行时 VISE 0.9.9）；三台电台启动标记精确字节校验通过。另有 9 项合成字幕数据库导入测试、酷狗 SDK C ABI 装载及三 ZIP 完整性检查通过。对应源码独立构建验证：6 个 ASI、7 个辅助 EXE、酷狗 SDK 均实际编译成功；VI-Real-Brand 构建产物逐字节一致。源码包 1304 文件逐项 SHA-256 校验通过，附 215 个 Cargo 依赖原始源码包、393 份原许可证、345 个精确依赖 URL 和校验值及可移植构建脚本。单项构建命令已验证；未一次性执行整个脚本，不承诺所有二进制逐字节复现。

**隔离离线测试不等于整套新包实机验收。**

目标游戏 Build：1.0.2.1。包内文件名代表实际编译 ABI 或运行目标，不要自行重命名。不同硬件和驱动可能影响效果。

### 下载（Alpha.2）

| 文件 | 用途与大小 |
| --- | --- |
| [主包](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-Series-1.0-alpha.2-vise0.9.9-public-20261224-r3.zip) · [SHA-256](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-Series-1.0-alpha.2-vise0.9.9-public-20261224-r3.zip.sha256) | 七组件＋合法开源字体、运行时依赖、安装／回滚／本地导入工具，约 146.0 MiB |
| [资源附件](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-Series-1.0-alpha.2-Resources-OFL-local-import.zip) · [SHA-256](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-Series-1.0-alpha.2-Resources-OFL-local-import.zip.sha256) | 同一 OFL 字体及其许可、本地导入说明与空目录，约 6.0 MiB；不包含原版游戏字幕数据库 |
| [对应源码包](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-Series-1.0-alpha.2-Corresponding-Source-r3.zip) · [SHA-256](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-Series-1.0-alpha.2-Corresponding-Source-r3.zip.sha256) | GPL 对应源码、构建脚本、依赖原始源码包及许可证，约 59.4 MiB；开发者使用，不用于日常安装 |

<details>
<summary>SHA-256 校验值（点击展开）</summary>

更新器：`F524ACE1DAE97BFA6DC6E8133722495A41E2159C7056BEEB0E40D35BC5386008`

- 主包：`A80FCA170A379C924274C014BF1A1A616FD9947BD14461D44AB1D224EC5D8574`
- 对应源码包：`E1439BDE089C1D25A9BE2D94944C6AC86D1967A8D2DC73E31CD0AA8D58A79A27`
- 资源附件：`7A000CE14E32ABAE5A8C3AFDEA36C8837D69D8E26B0F161EEBC17A6DAAD61B8E`

</details>

[Alpha.1 → Alpha.2 完整更新日志](CHANGELOG.md)

### GUI 图形更新器（可选）

[更新器](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-MOD-Updater-1.0-alpha.2-win64.zip) · [SHA-256](https://github.com/neversaywanan/VI-MOD/releases/download/v1.0.0-alpha.2/VI-MOD-Updater-1.0-alpha.2-win64.zip.sha256)（约 53 KiB，含可执行文件、源码、构建脚本和 GPL 许可）。解压后运行 EXE，选 VODKA 或 LMB，检查同一 Releases 的最新公开版本，勾选可选组件，下载和校验后安装。必要依赖自动联动；支持本地 ZIP。独立工具无需放入游戏目录，不在游戏后台常驻。双端隔离安装与禁用／恢复验证通过，实际游戏功能仍需内测。

### 一键安装（新手推荐）

1. 确保已有可正常运行的合法游戏与受支持核心，**正常退出游戏及启动器**。
2. 在 [Alpha.2 Releases](https://github.com/neversaywanan/VI-MOD/releases/tag/v1.0.0-alpha.2) 下载主包 ZIP 和对应 SHA-256 校验文件，将压缩包完整解压至短路径，例如 `D:\VI-Series-Alpha`，先阅读包内 `README.zh-CN.md`。
3. 找到对应核心实际执行文件所在目录：
   - **VODKA**：包含 `vodka.exe` 的目录。
   - **LMB**：包含 `larp.exe` 的 **bin** 目录，而非外层启动器目录。
4. 双击 `Install.cmd`，按提示填写核心目录。先检查安装预览和冲突提示；确认无误后输入 `YES`。
5. 安装器会保存旧文件并校验写入结果。请记下备份目录，便于回滚。两套核心需要分别安装。

> 安装器检测到旧版重复插件或底层文件冲突时，请停止并联系作者；不要手动覆盖未知 DLL、删除原目录或关闭安全防护。包内附 `AI-Auto-Install.zh-CN.md`、`TEST-RESULTS.zh-CN.md`。

### 字体与原版字幕数据库

Alpha.2 主包随附并安装 **Noto Sans SC Regular（400，SIL Open Font License 1.1）** 静态兼容字体和运行时依赖，但不能替代游戏内容和受版权保护的字幕数据库。**原版四路数据库不直接随包分发。**

双击主包内的 `Import-Subtitle-Resources.cmd`，按提示选择你已有合法来源且版本兼容的 LeonidaSub 数据库目录和游戏核心目录。工具按明确 SQLite 文件清单本地导入，不联网、不覆盖内容不同的文件。资源附件用于字体与本地导入说明的补充维护，主包已含同一字体与导入工具，一般无需另行下载。已有兼容数据库可以按安装说明重用；没有时，请参考 [LeonidaSub 官方 Releases](https://github.com/Rakanrkk/LeonidaSub/releases) 上游说明，在独立目录中准备有权使用的资源并通过本地导入工具使用。不要把原版 LeonidaSub 插件或其 Hook 复制到游戏目录。

如缺少字幕数据库，原版电台对白、音乐、路人及警情对应功能可能不可用；不会伪造字幕。自定义电台歌词仍取决于当前授权歌曲的歌词源。无需游戏原字体，也不得擅自分发原版字体。



### 进入游戏

1. 正常进入存档，打开 **设置 → MOD**。
2. 在字幕增强中选择语言、字号与颜色；3D 字幕按需开启。
3. 在网易云／QQ 音乐／酷狗音乐中使用自己的手机扫码登录，确认授权后选歌单；进入车辆，打开原生电台轮盘，切换至对应平台。
4. 初次缓冲可能需要等待。可按需要调整播放模式、音质及缓存；三平台边下边播默认开启；首次加载仍可能受缓存和网络影响。
5. 如需卸载，正常退出后双击 `Rollback.cmd`，输入安装时的备份路径并确认。不要整目录删除游戏或核心。

本发行包不包含游戏本体、核心启动器、原版游戏字体、原版版权字幕数据库、歌曲、个人账号、存档或着色器缓存，不提供破解或解锁无权限音乐；仅支持账号实际具备完整播放权限的歌曲。

## 04 · 上游参考及致谢

VI 系列基于社区工具、字幕数据库准备流程及实现思路持续开发，感谢各上游贡献者。下列区分运行依赖与技术参考：

| 项目 | 在 VI 系列中的角色 |
| --- | --- |
| [VISE](https://github.com/letilav0/VISE) | MOD 运行框架、原生 UI 与 SDK（发行包目标 0.9.9；MIT） |
| [ViceHook](https://github.com/0x000NULL/vicehook) | 游戏原生接口与兼容层参考（MIT） |
| [LeonidaSub](https://github.com/Rakanrkk/LeonidaSub) | 字幕系统与数据库准备上游（MIT） |
| [Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus) · [GameSub Overlay](https://github.com/jimokulou2-ops/gamesub-overlay) · [GTAVI-Radio-ZH](https://github.com/liusihang/GTAVI-Radio-ZH) | 字幕资源、原始翻译及 HUD 实现的贡献；资料不随本包分发，遵守各自许可 |
| [GTA-VI-Spotify-Radio](https://github.com/c4k3ss/GTA-VI-Spotify-Radio) | 原生电台接入、播放架构参考；网易云实现源自其 v0.3.3（MIT） |
| [NeteaseCloudMusicApiEnhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) | 网易云连接器依赖（包内 4.34.3，MIT） |
| [qq-music-api](https://github.com/yakult-green-tea/qq-music-api) | QQ 音乐连接器依赖（包内 3.3.6，MIT） |
| [QQMusicApi-rs](https://github.com/jinzhongjia/QQMusicApi-rs) · [QQMusicApi](https://github.com/L-1124/QQMusicApi) | QQ 音乐界面与服务分离、业务模型等技术参考，不等同于账号或音源授权 |
| [gta6-carnames](https://github.com/haki6661/gta6-carnames) | 车辆名称映射数据与参考（MIT，许可范围见随包文件） |
| [kugouMusic-api-cpplayer](https://github.com/Aurora-Nasa-1/kugouMusic-api-cpplayer) | 酷狗原生连接器参考及 SDK（运行 DLL v0.6.0 / C ABI v1，MIT；构建依赖许可随包） |
| Noto Sans SC | SIL Open Font License 1.1 开源兼容字体；授权文件和署名随包，非游戏原字体 |



VI-MOD 自有代码采用 GPL-3.0-only；第三方组件仍遵循各自原许可。对应源码按许可要求单独提供，具体下载文件见 Release 资产。上游许可证与署名见发布包内 `licenses/`、对应依赖附带的许可证以及 `LeonidaSub-NOTICE.md`。代码许可证不等于游戏内容、字幕、音乐及商标的使用权；不同资源受各自权利人及平台许可约束。本项目非 Rockstar Games、网易云音乐、QQ 音乐、酷狗音乐官方产品，不代表其关联或认可。

## 05 · 已知问题（Alpha.2）

| 模块 | 仍需内测反馈的情况 |
| --- | --- |
| VI-Sub 警情 | 0 星可能漏报、晚报或显示周边后台事件；高星与收队语音需进一步验证 |
| VI-Sub 歌词与 NPC | 重复歌词、长间奏、字幕同步与 3D 跟踪存在边界；缺少数据库或使用系统字体时显示效果可能不同 |
| 自定义电台 | 首曲缓冲较长、网络慢、快速切台、暂停恢复、歌曲交接偶发无声或异常；酷狗为新增实验组件，需单独验收 |
| 登录与权限 | 二维码可能过期或刷新失败；会员账号不代表所有歌曲可播，无完整授权的音源会跳过 |
| Native Settings / FG | 核心升级、不同分辨率／语言、其他 MOD 或补帧叠加可能造成菜单消失、按键穿透、布局或 HUD 闪烁；VODKA 四 HUD 消失已定位为 VISE FG 安全模式的回调判定，候选恢复真实 DX12 回调入口，尚待实机验收 |
| 性能与稳定性 | 可能出现长帧、音频断续、兼容性或稳定性问题，尚无全量实机回归 |

### 反馈与支持

在 [GitHub Issues](https://github.com/neversaywanan/VI-MOD/issues) 提交问题，也可在小黑盒私聊作者。请附核心与版本、VI 版本、复现时间和步骤、实际／期望表现、截图；性能问题尽量提供同场景开启／关闭 MOD 的基础 FPS 与 1% Low 对照。

日志仅提交相关脱敏片段：`vise.log`、`plugins/LeonidaSubEnhance.probe.log`、`plugins/vi-radio-netease.log`。**请勿上传二维码、Cookie、登录凭据、播放链接、个人歌单、存档或其他隐私数据。**

---

### English summary

VI-MOD is an unofficial Windows x64 community enhancement suite for GTA VI. Alpha.2 targets seven components, including the new experimental Kugou station alongside NetEase and QQ Radio, VI-Sub, Radio Manager, Native Settings and Real Brand labels. The isolated installer, integrity and rollback tests passed for VODKA Launcher 0.9.2 and LMB Launcher 0.8.1 with VISE 0.9.9 (5,856 files per core); full gameplay regression is pending. The optional standalone updater is available in the same Release. Alpha.1 remains available separately. Download the release and checksum, quit the game and launcher, extract the ZIP and follow the included installation guide. The SIL OFL 1.1 Noto Sans SC compatible font and runtime dependencies are bundled, but game content, proprietary subtitle databases, original game fonts, songs and personal account data are not distributed. Use Import-Subtitle-Resources.cmd with locally obtained resources you have permission to use. Play only tracks available to your own authorized account.

[Releases](https://github.com/neversaywanan/VI-MOD/releases) · [Issues](https://github.com/neversaywanan/VI-MOD/issues)
