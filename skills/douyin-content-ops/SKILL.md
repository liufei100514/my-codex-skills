---
name: douyin-content-ops
description: 用抖音官方 CLI 做账号内容复盘与选题调研的实操口径。覆盖扫码登录的正确姿势（只能扫屏幕、10 分钟一轮、1 天过期）、本机安装位置（E 盘 + 4 个白名单坑）、可用命令矩阵（video 可用 / comment 已下线）、作品台账口径（赞评藏转原值）与复盘模板。当要复盘自己的抖音作品数据、调研对标账号、或把抖音数据接进内容生产链路时使用。
whenToUse: 用户说"复盘我的抖音作品""看看我账号数据""调研抖音对标账号/热点"；douyin-open-cli 登录报错、扫码扫不了、提示权限不足；要把抖音数据接进成本/内容分析流程。
---

# 抖音内容运营（基于官方 CLI）

> 2026-12-05 本机实测：CLI v1.0.10 装好、个人号授权成功（16 scope）、`video` 跑通、`comment` 官方已下线。

## 一、先记住三条硬限制

1. **登录只能"扫屏幕"**：官方文档明确用抖音「扫一扫」扫终端/图片窗口，**不支持相册识别**；只有一部手机又不在电脑前 = 无法登录（试过：相册扫码被拒、把 `verification_url` 发到手机也打不开，因为浏览器没有抖音登录态）。
2. **登录态 1 天过期**：过期后 `auth status` 报 `AUTH_REQUIRED`，重新 `auth login --begin --force` 再扫，别试图续期。
3. **只支持个人账号**，企业号/蓝V 用不了；一次请求 16 个 scope（作品/评论/粉丝/直播历史/分身），授权页会列出来。

## 二、本机安装与登录（可直接复制）

```powershell
# 安装：二进制度位 + Skill 都重定向，避开 C 盘
powershell.exe -NoProfile -ExecutionPolicy Bypass -File F:\tmp\douyin-open-cli-install.ps1 `
  -BinDir 'E:\tools\douyin-open-cli' -SkillsDir 'F:\tmp\dy-skill' -AddToPath

# 登录（Agent 用非阻塞三步，别用交互式 login）
$exe = 'E:\tools\douyin-open-cli\douyin-open-cli.exe'
& $exe auth status                     # logged_in / missing_scopes
$l = & $exe auth login --begin --force | ConvertFrom-Json
Start-Process $l.data.qr_image_path    # 屏幕上出码，让用户扫（有效期约 10 分钟）
& $exe auth login --complete           # 扫完轮询，status=success 才算成功
```

**Agent 侧纪律**：`pending` 不等于成功；轮询间隔按返回的 `retry_after_seconds`（实测 15s 一次够用）；二维码图片用完即删（曾临时上传飞书云盘做中转，用完 `drive +delete` 删掉）。

## 三、能力矩阵（2026-12-05 实测）

| 命令 | 状态 | 用途 / 坑 |
|---|---|---|
| `video list`（`--count 1..30`、`--type`、`--min-time/--max-time`） | ✅ | 作品台账：`ItemInfo.BaseInfo`（Id/CreateTime/ItemTitle/Caption）+ `StatisticsInfo`（DiggCountI64/CommentCountI64/CollectCount/ShareCountI64）+ `ShareInfo.Url` |
| `video get --video-id` / `video text` / `video parse` | ✅ | 单条详情与文案提取 |
| `comment list --video-id <id>` | ❌ **已下线** | `err_no=28001056 该能力API已下线，不再支持调用`——别把"自动回评论"排进计划 |
| `history` | 未测 | 观看/评论历史 |
| `user` | 未测 | 资料、收藏、喜欢、粉丝、关注 |
| `avatar` / `high-code-avatar` | 写操作 | AI 分身：人设、音色、自建代码包发布（默认不要碰） |

**其它坑**
- `comment list` 的参数是 `--video-id`（不是 `--item-id`）。
- `lark-cli drive +upload` 有路径白名单：只允许 **当前工作目录 / 账号临时目录 / `~/files`**，其它路径报 `unsafe file path`。
- Windows 不支持 CLI 自更新，升级用 `install.ps1 -Force`。

## 四、复盘口径（照这个出报告）

1. **台账**：日期 / 标题 / 赞 / 评 / 藏 / 转，六列齐全，按时间倒序，写清拉取时间与来源命令。
2. **三个必算结构指标**：收藏率（藏/赞）、评论率（评/赞）、发布连续性（最后一条距今多少天）。
3. **两条内容线分组**（生产/工艺 vs AI/工具），各自给"有没有杠杆"的判断。
4. **同题多发对比**：同一天同选题多版本时，逐条对比封面/开头对数据的影响。
5. **结论落在动作上**：栏目化、标题公式、发布节奏、单条改进点，每条可执行。

> 已成稿样例：`50-Codex协作/内容运营/抖音作品复盘-2026-12-05.md`（6 条作品、赞 42/评 7/藏 19，收藏率 93% 的那条是唯一有杠杆的线）。

## 五、与其它技能的接缝

| 场景 | 用谁 |
|---|---|
| 读别人的抖音/公众号链接（无需登录） | `social-link-reader` |
| 找"今天有什么新工具/新玩法"当选题 | `github-skill-radar` |
| 把选题做成 3D 循环短片/片头 | `perspective-illusion` |
| 复盘自己账号数据、拉作品台账 | **本技能** |
