> **来源与版本（本地记录，不改上游内容）**
> - 官方：抖音开放平台「抖音 CLI / AI 分身 CLI / 兴趣卡 CLI」，2026-12-04 上线（[公告](https://developer.open-douyin.com/forum/synthesize/post/6b11b48ad8bbe09fad62690b)）
> - 安装：官方 `install.ps1`（见 `douyin-open-cli-installation-guide.md`），本机命令：
>   `powershell.exe -NoProfile -ExecutionPolicy Bypass -File install.ps1 -BinDir E:\tools\douyin-open-cli -SkillsDir <本目录父级> -AddToPath`
> - 本机版本：**1.0.10**（windows/amd64），二进制 `E:\tools\douyin-open-cli\douyin-open-cli.exe`（已加入用户 PATH）
> - 更新：`install.ps1 -Force`（Windows 不支持自更新）
>
> ## 使用前提（三条硬限制）
> 1. **必须用抖音「扫一扫」扫描屏幕上的二维码**——官方文档明确不支持相册识别/图片识别，只有一部手机且不在电脑前时无法登录。
> 2. **登录态有效期 1 天**，过期要重新扫码（`auth login --begin`）。
> 3. **仅支持抖音个人账号**，不支持企业号。
>
> ## 登录与验证
> ```powershell
> $exe = 'E:\tools\douyin-open-cli\douyin-open-cli.exe'
> & $exe auth status                         # logged_in / missing_scopes
> $login = & $exe auth login --begin --force | ConvertFrom-Json
> Start-Process $login.data.qr_image_path     # 在电脑屏幕上显示，用抖音扫
> & $exe auth login --complete                # 扫完轮询一次，status=success 才算成功
> ```
> 二维码约 10 分钟过期；`pending` 不等于成功。
>
> ## 能力清单（实践口径）
> | 命令 | 用途 |
> |---|---|
> | `video` | 作品列表与文本（标题/封面/时长/BGM/数据）→ 复盘 |
> | `comment` | 评论与回复查询、按意图筛选 |
> | `history` | 观看/评论历史 |
> | `user` | 资料、收藏、喜欢、粉丝与关注 |
> | `avatar` / `high-code-avatar` | AI 分身：创建、场景、人设、音色、自建代码包与发布 |
>
> ## 本机进度（2026-12-04）
> - CLI ✅ 已装（E 盘）｜Skill ✅ 已入库本目录并挂四端 junction
> - **登录 ❌ 未完成**：用户当时不在电脑前，扫码失败；下次在电脑前执行 `auth login --begin` 并在屏幕上扫码即可（约 20 秒）
> - 首次登录会请求 16 个 scope（作品、评论、粉丝、直播历史、AI 分身等），确认页会列出
> - 二维码等相关图片用完即删（曾临时上传到飞书云盘，已删除）
