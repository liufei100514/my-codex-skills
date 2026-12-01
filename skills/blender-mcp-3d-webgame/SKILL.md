---
name: blender-mcp-3d-webgame
description: 用 Blender + mcp-for-blender + Three.js 做 3D 网页游戏的可复制流程（本机 Windows 已打通实测）。覆盖：Blender 便携版装到 F 盘不写 C 盘、插件启用与 socket 9876 起服务、MCP 12 个工具双向控制（读场景 / execute_blender_code）、程序化生成 Q 版英雄与战场并导出 GLB、esbuild 打包 Three.js 页面（绕开 importmap 不生效问题）、手机局域网访问。当要做 3D 网页小游戏、把想法做成手机能玩的 3D 原型、或要给已有复刻项目换模型/加战斗循环时使用。
whenToUse: 说"做个 3D 游戏""3D 塔防""手机能玩的网页游戏""用 Blender 做模型接到网页""接 Blender MCP"；要给 `复刻-*` 项目换 3D 模型或加战斗循环；Blender MCP 连不上（9876 不监听 / addon 加载不到）时按本技能排错。
---

# Blender + MCP + Three.js 做 3D 网页游戏

> 2026-12-01 本机实测打通。成品在 `F:\2号机器人\Dsh\3d-td-demo`（截图 `shots/`）。
> 来源方法论：微信文章《我用WorkBuddy给孩子做了个3D塔防游戏》（微微辣Lad，2026-11-20）；安装与踩坑是本机实测补的。

## 一、先看结论：这套能做什么 / 不能做什么

| 能 | 不能 |
|---|---|
| 半天内从 0 做出「手机浏览器能玩」的 3D 原型（低多边形 Q 版） | 直接产出商业品质游戏 |
| AI 通过 MCP 在 Blender 里读场景、执行 Python，边看边改模型 | 无显卡/无图形会话时做实时预览 |
| 程序化生成 → GLB → 网页，全链路无外部素材、无版权风险 | 用《英雄联盟》《皇室战争》原素材对外发布（只能自用） |

## 二、安装（Windows，全部落 F 盘）

```powershell
# 1) Blender 便携版：官方站脚本下载会 403，走镜像
#    https://mirrors.aliyun.com/blender/release/Blender5.2/blender-5.2.5-windows-x64.zip
Expand-Archive -Path 'F:\tools\blender-5.2.5-windows-x64.zip' -DestinationPath 'F:\tools' -Force
# 结果：F:\tools\blender-5.2.5-windows-x64\blender.exe（5.2.5 LTS）

# 2) 让 Blender 的用户目录也落 F 盘（否则插件与配置写 C 盘）
$env:BLENDER_USER_CONFIG  = 'F:\tools\blender-config'
$env:BLENDER_USER_SCRIPTS = 'F:\tools\blender-scripts'

# 3) 装 blender-mcp 插件（仓库 ahujasid/mcp-for-blender，36.6k★，GPLv3）
#    把仓库根目录的 addon.py 放到 <BLENDER_USER_SCRIPTS>\addons\addon.py
New-Item -ItemType Directory -Force -Path 'F:\tools\blender-scripts\addons' | Out-Null

# 4) MCP 服务器装进 F 盘 venv
python -m venv F:\tools\venv-mcp-blender
& 'F:\tools\venv-mcp-blender\Scripts\python.exe' -m pip install mcp-for-blender   # 实测 2.4.1
```

## 三、把 MCP 桥拉起来（关键三步，少一步就不通）

1. **插件必须显式 enable**：只把 addon.py 放对位置不够，后台/前台启动都要先 `addon_utils.enable("addon")`。
2. **必须显式调用 `bpy.ops.blendermcp.start_server()`**：enable 不会自动开 socket。
3. **验证 9876 真的在听**：`Get-NetTCPConnection -LocalPort 9876 -State Listen`。

```python
# F:\tmp\blender_mcp_start.py —— 启动 Blender 时用 --python 加载
import addon_utils, bpy
addon_utils.enable("addon", default_set=True, persistent=True)
bpy.ops.blendermcp.start_server()
```

```powershell
Start-Process -FilePath "cmd.exe" -ArgumentList '/c',
  'set BLENDER_USER_CONFIG=F:\tools\blender-config&& set BLENDER_USER_SCRIPTS=F:\tools\blender-scripts&& start "" /min "F:\tools\blender-5.2.5-windows-x64\blender.exe" --python F:\tmp\blender_mcp_start.py'
```

**实测 MCP 能力（12 个工具）**：`get_addon_status` `disable_telemetry` `get_scene_info` `execute_blender_code` `record_trajectory_feedback` `look` `generate_3d` `generate_gaussian_world` `generate_image` `generate_video` `search_assets` `import_asset`

调用示例（Python MCP 客户端，脚本见 `F:\tmp\mcp_probe.py`）：

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
params = StdioServerParameters(command=r"F:\tools\venv-mcp-blender\Scripts\mcp-for-blender.exe", args=[])
async with stdio_client(params) as (r, w):
    async with ClientSession(r, w) as s:
        await s.initialize()
        await s.call_tool("get_scene_info", {})
        await s.call_tool("execute_blender_code", {"code": "import bpy; bpy.ops.mesh.primitive_monkey_add(location=(0,0,2))"})
```

返回 `EXEC_RESULT Code executed successfully: MCP_OK 5` = 双向打通（对象数 4→5）。

## 四、模型：程序化生成（首版最快）

`3d-td-demo\blender\gen_models.py`：只用 bpy 内置图元拼 Q 版角色与战场，导出 GLB + 元数据 JSON。

```powershell
& 'F:\tools\blender-5.2.5-windows-x64\blender.exe' --background `
  --python "<项目>\blender\gen_models.py" -- --out "<项目>\web\assets\arena.glb"
```

要点：
- 每个集合（Arena / Hero_Blue / Hero_Red）先 `join` 成一个对象，网页端才能整体移动；
- 导出参数 `export_format='GLB' export_apply=True export_yup=True`；
- 同时写一份 `arena.json`（塔位、河道、桥位、数值），前端不必猜坐标。

**要更精细的模型时**：让 AI 通过 `execute_blender_code` 逐步改（这才是文章里的用法），或 `generate_3d` / `search_assets` / `import_asset` 三个工具直接找现成资产。

## 五、网页端：Three.js 必须打包，别用 importmap

本机实测：裸模块 + importmap（`three` / `three/addons/`）在这个浏览器环境**不生效**，页面全黑、无报错。可行做法：

```powershell
npm install three esbuild --prefix <项目>     # three 0.187 / esbuild 2 个包
& "<项目>\node_modules\.bin\esbuild.cmd" "<项目>\web\main.js" --bundle --format=esm --target=es2020 --outfile="<项目>\web\bundle.js"
```

`index.html` 只留 `<script type="module" src="./bundle.js?v=N">`（N 递增破缓存）。
GLTFLoader / OrbitControls 都能被 esbuild 正常打包，不需要 vendor 目录。

**GLB 里取对象的正确姿势**：节点名（`Hero_Swordsman`）和 Mesh 名（`Cube`）不同，要按 **Object3D 名字**找，克隆后把 `position/rotation` 归零再挂到新的 Group 上。

## 六、分步推进（文章里最值钱的方法论）

1. 先定大方向（玩法参照 A，画风参照 B，角色换成 C），**不要一句话丢全需求**。
2. 先做 2–4 个角色验证风格，满意再批量扩。
3. 固定顺序：**捏人 → 造图 → 技能动作 → 战斗动作 → 填数值 → 组装开打**，每步确认再往下。
4. 报 bug 用「现象 + 我期望的解法」，不要自己改动画/渲染代码。
5. 素材让 AI 自己找（"相关素材自己从网络搜集即可"）。

可直接复用的提示词（原文摘录，改两个字就能用）：

```
请帮我安装下Blender，并使用GitHub项目mcp-for-blender链接mcp
我想使用 Blender + Three.js 制作一款类似《XX》的3D策略游戏…先制作A、B、C、D这4个角色的3D原型，
并展示效果供我确认，相关素材自己从网络搜集即可
你先扫描下《XX》的地图，看一下都有哪些元素，用模型都设计出来，模型尽量精致一点
填充下游戏相关的数值吧，移动速度、伤害、技能伤害、血量、防御墙血量等相关数值
开始构建游戏吧，就是我操作跟电脑对打，机制按照《XX》来；技能有冷却时间，本着有技能就放的原则
```

## 七、踩坑清单（照这个顺序排查）

| 阶段 | 现象 | 根因 / 解法 |
|---|---|---|
| 下载 | download.blender.org 403 | 用阿里云/清华/南大镜像的 `release/Blender5.x/` |
| 插件 | `Add-on not loaded: No module named 'addon'` | 设 `BLENDER_USER_SCRIPTS`，addon.py 放 `<该目录>\addons\` |
| 启用 | `preferences.addons` 为空 | 启动脚本里 `addon_utils.enable("addon")` |
| socket | 9876 不监听 | 必须显式 `bpy.ops.blendermcp.start_server()` |
| 前端 | 页面全黑、卡片没有、无报错 | 改 esbuild 打包，删掉 importmap |
| 缓存 | 改了 JS 没变化 | `bundle.js?v=N` 递增 |
| 模型 | 找不到英雄原型 | 按 Object3D 名字找，不按 Mesh 名 |
| 场景 | 塔显示两层 | GLB 已有塔，删掉 JS 里的 buildTowers |
| 服务 | 首页出现别的项目目录 | 端口被旧服务占；启动带 `--directory`，先杀占用 PID |
| 手机 | 手机打不开 | 服务必须 `--bind 0.0.0.0`，用 `Get-NetIPAddress` 的 IPv4（如 192.168.x.x），同 WLAN |

## 八、本机现状（2026-12-01）

| 项 | 值 |
|---|---|
| Blender | `F:\tools\blender-5.2.5-windows-x64\blender.exe`（5.2.5 LTS 便携） |
| 插件 | `F:\tools\blender-scripts\addons\addon.py`（BlenderMCP 2.1，协议 17） |
| MCP 服务器 | `F:\tools\venv-mcp-blender\Scripts\mcp-for-blender.exe` 2.4.1 |
| 验证项目 | `F:\2号机器人\Dsh\3d-td-demo`（GLB 310KB、bundle 1.38MB、手机地址 `http://192.168.48.26:8791/`） |
| 效果 | 双英雄出兵、过桥、自动战斗、血条与伤害飘字、塔血量判定、拖动转视角 |

## 九、边界

- 只用程序化几何或授权素材；《英雄联盟》《皇室战争》等原素材**仅限个人自用**，不对外分发、不商用。
- 文章作者的成品是「半天、能玩、离商业品质很远」，按这个预期管理工期。
- 显卡弱时把 `renderer.setPixelRatio` 压到 1，关阴影。
