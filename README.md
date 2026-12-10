# Pukey Game MCP

《酒鬼女神的酒诡》的 Windows 本地 MCP 桥接。AI 通过结构化状态游玩，无需截图。支持原地交互、相框与灵魂选项、换酒和规则选择、出牌、查验后返回、选杯以及超限弃牌。

需要自行安装 Steam 版游戏。仓库提供桥接源码，启动脚本从 UE4SS 官方发行页下载并校验所需组件。

## 启动

需要已登录的 Steam、已安装的游戏，以及带 `py` 启动器和 Tkinter 的 Python 3.11 或更新版本。

```powershell
py -3 -m venv .venv
& .\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 换成 Steam「浏览本地文件」打开的目录
& .\outputs\start_pukey.ps1 -SteamGame 'D:\SteamLibrary\steamapps\common\PUKEY_GODDESS_SHOT_TRICK' -Visible -Width 1280 -Height 720
```

脚本在 `work/` 下创建游戏副本和本地通信目录。副本仍可能使用现有存档和 Steam 云存档，操作游戏时会按游戏规则保存。

## 连接 MCP 客户端

把下面两处路径换成自己的仓库绝对路径。

```json
{
  "mcpServers": {
    "pukey-game": {
      "command": "C:/path/to/pukey-game-mcp/.venv/Scripts/python.exe",
      "args": ["-X", "utf8", "C:/path/to/pukey-game-mcp/outputs/pukey_mcp.py", "mcp"]
    }
  }
}
```

先用 `get_strategy` 读取规则，再用 `get_state` 获取当前状态。把返回的 `revision` 和动作 ID 传给 `act`，操作后重新读取。换酒、出牌、选杯和弃牌等决策还需提交简短的 `reason`、`risk` 和 `expected`。游戏提供原生跳过按钮时会自动跳过片头和剧情。

换酒和换规则都有可能变差。策略会先比较当前选项的可行性，再决定是否值得重抽，免费更改也适用。
杯号按游戏画面从左到右编号。同一组酒在查验和饮用时沿用相同的杯号。

- `rules` 列出所有生效规则和效果，`proposed_rules` 列出当前可见提议中的规则。
- `coin_flip` 区分旋转和结果。按实际动作立即停止，或在游戏提供对应动作时等待正面或反面再停止。
- 平局后如果出现「返回吧台」，自动游玩会调用该动作并重新读取场景。
- 游戏浮层只显示操作说明。轮次继续通过 MCP 返回。

## 直接用 DeepSeek

```powershell
& .\.venv\Scripts\python.exe -X utf8 .\outputs\pukey_mcp.py play --steps 40 --goal '从当前存档继续酒局'
```

脚本读取环境变量 `DEEPSEEK_API_KEY`，未设置时会在终端隐藏输入。这种模式会向 DeepSeek API 发送结构化游戏状态。使用 MCP 时，由已连接的客户端决定使用哪个模型。

用 `py -3 -X utf8 .\outputs\pukey_mcp.py state` 可只读检查桥接状态。游戏后期和不同路线可能出现未适配的界面，`actions` 列出当前识别到的动作。
