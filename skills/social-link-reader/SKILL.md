---
name: social-link-reader
description: 用真实浏览器直读抖音、微信公众号及同类平台的分享链接，提取标题、作者、发布时间、互动数据、正文要点与高赞评论，输出结构化摘要和可行动项。不依赖任何第三方解析库，不要登录即可拿到公开内容。当用户丢来 v.douyin.com 短链、mp.weixin.qq.com 文章、或说"看看这个视频/这篇公众号""这个链接讲了什么"时使用。
whenToUse: 收到抖音/快手/视频号/公众号/小红书类分享链接要读内容；web_fetch 报 captcha 或 cross-origin redirect；要提取"视频文案 + 评论洞察 + 数据"而不只是标题；要判断某个博主推荐的工具/插件是否靠谱。
---

# 链接直读：抖音 / 公众号 / 同类平台

> 2026-12-02 实测：抖音视频 7712504121672191258、公众号两篇文章（DeepInfer、WorkBuddy 3D 塔防、Three.js 宝库）全部读通。

## 一、先记住两条铁律

1. **`web_fetch` 读不了这两类页面**：
   - 抖音短链 → `Error: cross-origin redirect to https://www.iesdouyin.com`；
   - 公众号 → 返回「环境异常，完成验证后即可继续访问」的验证页。
2. **必须走真实浏览器**：`pilot_navigate`（会自动跟完跳转）→ `pilot_snapshot`（一次就能拿到正文+评论）。不要试图用 curl / Invoke-WebRequest 绕。

## 二、抖音：三步拿全

```
1) pilot_navigate  { action: "goto", url: "https://v.douyin.com/XXXXXX/", newTab: true }
   → 返回的 title 里已经带完整文案（抖音把 caption 放进 <title>）
   → 返回的 URL 会变成 https://www.douyin.com/video/<aweme_id>
2) pilot_snapshot
   → 抓 h1（完整文案 + 话题标签）、互动数字、评论区前几条
3) 需要更多评论：pilot_act click 评论区的「展开 N 条回复」再 snapshot
```

**snapshot 里怎么找东西**

| 要什么 | 位置 |
|---|---|
| 文案全文 + 话题 | `heading [level=1]` 下的文本（含 `#dsh #deepseek` 这类标签） |
| 作者 / 粉丝 | 右侧作者卡：`粉丝7509获赞4.6万` |
| 发布时间 | 文案区末尾 `发布时间：2026-11-26 23:35` |
| 互动数据 | 四个数字按钮，顺序是 **点赞 / 评论 / 收藏 / 分享**（例：1.5万 / 394 / 1.1万 / 5072） |
| 高赞评论 | 评论列表每条的赞数，`展开 N 条回复` 可点开 |
| 噪声（要跳过） | 「大家都在搜」「推荐视频」列表、作者声明、页脚备案信息 |

**坑**
- tab 上限 8：`Error: tab limit reached (8)` → 先 `pilot_close` 关掉旧标签。
- 抖音页面默认静音，**音轨不转写**；只有画面+文案+评论。
- 未登录看不到全部评论，只能拿到前若干条（足够判断风向）。
- 部分视频文案极长，snapshot 可能被截断（`page tree exceeds the snapshot budget`）——此时截断点通常在「推荐视频」，正文已经拿到。

## 三、公众号：两步拿全

```
1) pilot_navigate { action: "goto", url: "https://mp.weixin.qq.com/s/XXXX", newTab: true }
2) pilot_snapshot
```

- 标题在 `heading [level=1]`，作者与发布地在紧邻的元信息块（`原创` / 公众号名 / `2026年11月20日 22:42` / `山东`）。
- 正文按 `paragraph` 顺序给全；**带图的段落会显示 `img "图片" [ref=...]`**，图里的字读不到，需要时 `pilot_screenshot` 后 `read_image`。
- 视频位置显示 `button "播放视频 ，时长 00:38"`，只有时长没有内容——要画面就截图或让用户自己看。

## 四、输出模板（每次照这个出）

```markdown
**内容**：<平台> · <作者> · <发布日> · <数据：赞/评/藏/转>
**一句话**：<这条到底在说什么>
**正文要点**：3–6 条，按原文顺序，能引原话就引
**评论区信号**：挑 1–3 条有信息量的（抱怨、纠错、真实使用反馈），标注赞数
**对我们的用处**：值不值得跟 / 要不要落地 / 提醒风险
```

## 五、判断"值不值得跟"的三问

1. **是不是营销稿**：正文里链接、安装命令、"关注我"密度过高，且评论多是"穿搭好稳"这类无关吹捧 → 只取事实，别信结论。
2. **有没有可复现的坐标**：给没给仓库地址 / 版本号 / 命令；给了就能自己验证（本次抖音那条给了 `github.com/liangmianya/dsh-synapse`，可查 996★、MIT、DSH ≥0.1.7-rc.2）。
3. **评论区的反对意见**：抱怨往往比正文真实（本次那条「装了一个月，打开地图找不到要找的地方」直接命中该插件痛点）。

## 六、本机案例（可对照）

| 链接类型 | 结果 |
|---|---|
| `v.douyin.com/pG89sQhCvUw/` | 跳转 `douyin.com/video/7712504121672191258`，读到 dsh-synapse 3.0 全文 + 1.5万赞/394评 + 两条关键评论 |
| `mp.weixin.qq.com/s/...`（DeepInfer） | 读到开源地址与昇腾性能数字，后续用 GitHub API 核实 26,695★ |
| `mp.weixin.qq.com/s/...`（3D 塔防） | 读到 9 段提示词序列，后来直接复现了整条流程 |
| `mp.weixin.qq.com/s/...`（Three.js 宝库） | 读到 `MengTo/threeui`（7,559★ MIT）与 `perspective-illusion`（原版已 404，中文改版可用） |

## 七、延伸

- 读到开源项目/插件后，**立刻用 GitHub API 核实**（stars / license / 最近推送 / 依赖版本要求），不要只信文案。
- 需要把视频画面变成可分析的图：`pilot_screenshot` + `read_image`（本机对 3D 塔防、透视错觉短片都这么验过）。
- 微信聊天里的链接（不是分享到浏览器的）：走 `wechat-chat-reader` 技能。
