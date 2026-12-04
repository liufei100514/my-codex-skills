# 评论查询

- [comment list](#comment-list)
- [comment reply-list](#comment-reply-list)

## 原始输入与结果约定

本文件包含各命令的用法、快捷参数、完整请求字段及结果处理。`--data` 支持 JSON、`@文件`、`-` stdin：单个 UTF-8 对象，最大 1 MiB，不允许重复键；使用真实 wire 字段名，保留嵌套结构与整数精度，不补快捷默认值。与业务字段 flags 互斥；认证配置由 CLI 管理，header/cookie/path 表是契约说明，不是原始 JSON 字段。隐藏字段及子树、隐藏枚举已排除，未隐藏不代表已获权。

`--dry-run` 只做本地预览，不证明远端成功。失败也检查服务端 `data`、详细错误及 LogID。

## comment list

查询作品评论。

```sh
douyin-open-cli comment list --video-id ID --page-size 20 --page-token 0
```

页大小 1-50，游标是非负数字字符串。使用实际作品 ID，不根据昵称或相似文案猜测目标。串行翻页，仅获取完成任务所需结果；保留实际评论 ID、正文及回复关系供后续确认。

这是查询，不发布评论。空列表不代表未授权；错误按服务端原文与 LogID 处理，不自动重登。原始 JSON 字段及完整结构见本文件下方。

<!-- BEGIN GENERATED PARAMETERS comment.list -->

### 命令参数

| 参数 | 类型 | 默认值 | 要求与用途 |
| --- | --- | --- | --- |
| `--output` | `string` | json | Output format (json) |
| `--dry-run` | `boolean` | false | Preview without sending |
| `--yes` | `boolean` | false | Confirm write operation |
| `--video-id` | `string` | 空字符串 | Video ID |
| `--data` | `string` | 空字符串 | Complete OpenAPI parameters (JSON, @FILE or -) |
| `--page-size` | `integer` | 20 | Items per page (1-50) |
| `--page-token` | `string` | 0 | Numeric pagination cursor |

### 完整公开请求字段

字段可用性以实际授权及接口响应为准。

`POST /dy_open_api/v1/doubao/comment/comment_list/`；CLI scope：`user.video.list.info`。

#### body

| 字段路径 | 类型 | 要求 | 开放状态 | 说明 |
| --- | --- | --- | --- | --- |
| `Count` | `i64` | 必填 | 公开 | 获取条数（一次不能超过50条 |
| `Cursor` | `i64` | 必填 | 公开 | 偏移 |
| `ItemId` | `i64` | 必填 | 公开 | 视频id |

#### header

| 字段路径 | 类型 | 要求 | 开放状态 | 说明 |
| --- | --- | --- | --- | --- |
| `content-type` | `string` | 必填 | 公开 | 固定值"application/json" |

<!-- END GENERATED PARAMETERS comment.list -->

## comment reply-list

查询评论的回复。

```sh
douyin-open-cli comment reply-list --video-id ID --comment-id ID --page-size 20 --page-token 0
```

作品和父评论必须来自真实查询或用户明确提供的信息，不猜 ID。页大小 1-50，游标为非负数字字符串，按返回分页。向用户展示相关回复及层级，不擅自发布或回复。

<!-- BEGIN GENERATED PARAMETERS comment.reply-list -->

### 命令参数

| 参数 | 类型 | 默认值 | 要求与用途 |
| --- | --- | --- | --- |
| `--output` | `string` | json | Output format (json) |
| `--dry-run` | `boolean` | false | Preview without sending |
| `--yes` | `boolean` | false | Confirm write operation |
| `--video-id` | `string` | 空字符串 | Video ID |
| `--data` | `string` | 空字符串 | Complete OpenAPI parameters (JSON, @FILE or -) |
| `--comment-id` | `string` | 空字符串 | Comment ID |
| `--page-size` | `integer` | 20 | Items per page (1-50) |
| `--page-token` | `string` | 0 | Numeric pagination cursor |

### 完整公开请求字段

字段可用性以实际授权及接口响应为准。

`POST /dy_open_api/v1/doubao/comment/reply_list/`；CLI scope：`user.video.list.info`。

#### body

| 字段路径 | 类型 | 要求 | 开放状态 | 说明 |
| --- | --- | --- | --- | --- |
| `CommentId` | `i64` | 必填 | 公开 | CommentId |
| `Count` | `i64` | 必填 | 公开 |  |
| `Cursor` | `i64` | 必填 | 公开 |  |
| `ItemId` | `i64` | 必填 | 公开 | ItemId |

#### header

| 字段路径 | 类型 | 要求 | 开放状态 | 说明 |
| --- | --- | --- | --- | --- |
| `content-type` | `string` | 必填 | 公开 | 固定值"application/json" |

<!-- END GENERATED PARAMETERS comment.reply-list -->
