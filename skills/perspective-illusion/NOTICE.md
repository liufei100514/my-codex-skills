> **来源与版本（本地记录，不改上游内容）**
> - 上游：`huzhengjing/perspective-illusion-zh`（★58，基于 `dotslashsimran/perspective-illusion` 的中文改版；**原版仓库已 404**）
> - 安装：`git clone --depth 1` → 复制 `SKILL.md / reference.md / README.md / 使用说明.md / templates/ / scripts/`（2026-12-02）
> - 更新：重新 clone 覆盖同名文件；本目录的上游文件**不要手改**，本地补充写在这里
> - 依赖：node ≥ 18、`three@0.170.0`、`playwright`、**ffmpeg**（合成与验片）
> - 本机依赖位置（已按"不落 C 盘"处理）：
>   - ffmpeg：`E:\tools\ffmpeg\bin\ffmpeg.exe`、`E:\tools\ffmpeg\bin\ffprobe.exe`
>   - playwright 浏览器：`PLAYWRIGHT_BROWSERS_PATH=E:\tools\ms-playwright`
> - 产物形态：**mp4 无缝循环短片**（不是网页）；10 秒正式画质约 30 分钟，`--preview` 半尺寸约 1.5 分钟
> - 中文触发词：透视错觉 / 视觉欺骗视频 / dolly zoom / 变焦推拉 / 平面变 3D / 等距插画风循环 / 日式循环短片 / 视频号片头
> - 工作目录约定：`E:\dsh-projects\perspective-demo\<日期>-<名字>\`（`stills/` 放静帧、`preview.mp4`、`final.mp4`）
> - 上游 SKILL.md 里的示例路径 `~/simcraft/skills/video/...` 是作者本机路径，本机对应 `F:\Codex专用知识库\50-Codex协作\Skills\perspective-illusion\`

## 本机实测（2026-12-02）

| 项 | 结果 |
|---|---|
| 环境 | Windows + node v24.14 / 系统 Chrome（`channel: "chrome"`）/ ffmpeg 9.0.2（imageio-ffmpeg 提供） |
| ffmpeg 来源 | `F:\tools\venv-mcp-blender\Lib\site-packages\imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v9.0.2.exe`（`pip install imageio-ffmpeg`，比官网/镜像下载快得多） |
| 浏览器 | **不用 playwright 内置 chromium**（下载慢），改用系统 Chrome：见工作区 `render_local.mjs` |
| 首条成片 | `scramble_night.html` 10 秒 960×540 预览：**300 帧，6.9 分钟，6.41 MB**，H.264 30fps，无缝循环 |
| 产物位置 | `E:\dsh-projects\perspective-demo\2026-12-02-test\`（`preview.mp4` + `stills/frame_*.png`） |

### 模板选型（重要，先读这条）

| 模板 | 自带渲染钩子 | 能否直接出片 |
|---|---|---|
| `scramble_night.html` | `window.probe` + `window.renderMany` + `window.READY` 全有 | ✅ **直接能渲**，首条成片就用它 |
| `street_plus.html` / `market_real.html` | 有 `probe` + `READY`，**没有 `renderMany`** | ❌ 直接跑会卡在 `waitForFunction` |
| `street.html` / `market.html` | 只有 `READY` | ❌ 它们只是"场景底稿"，要按 `renderMany` 的写法补钩子后才能渲 |

报错现象：`page.waitForFunction: Timeout 120000ms exceeded` → 99% 是模板缺 `window.renderMany`，不是环境问题。

### 本机适配脚本（不改上游）

`render_local.mjs`（放在渲染工作区里）与上游 `render_fast.mjs` 的差异只有两处：
1. `chromium.launch({ channel: "chrome" })` —— 用系统 Chrome，不下载 playwright chromium；
2. 去掉 macOS 专用的 `--use-angle=metal` 启动参数。

运行：

```powershell
$w = 'E:\dsh-projects\perspective-demo\2026-12-02-test'
$env:FFMPEG = 'F:\tools\venv-mcp-blender\Lib\site-packages\imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v9.0.2.exe'
cd $w; node render_local.mjs scramble_night.html preview.mp4 --preview
```

抽帧验收：

```powershell
& $env:FFMPEG -y -ss 4 -i preview.mp4 -frames:v 1 stills\frame_4.png
```

### 磁盘位置（2026-12-02 起）

F 盘空间紧张，渲染工作区与依赖工具统一放 E 盘：`E:\dsh-projects\`、`E:\tools\`、`E:\git-mirrors\`、`E:\tmp\`。技能实体仍在 Obsidian（F 盘），通过 junction 给四端使用。
