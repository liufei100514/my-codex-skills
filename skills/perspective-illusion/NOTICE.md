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
