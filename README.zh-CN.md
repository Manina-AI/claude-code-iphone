<div align="center">

# claude-code-iphone

**让 Claude Code 操作一台真 iPhone。** 通过 [Manina](https://github.com/Manina-AI/manina) MCP 服务器，在 iPhone 的 App 里点击、输入、滑动，或一句话跑完整个任务。无需越狱、Xcode 或开发者模式。

[English](README.md) · 简体中文

<img src="assets/demo.gif" width="100%" alt="Manina 在真 iPhone 的计算器里算 12 × 34，计划和每一步显示在手机画面旁边">
<sub>Manina 在我们的测试 iPhone 上运行：计划和每一步在手机画面旁边。Claude Code 通过下面的 MCP 工具调用的是同一个模型。</sub>

</div>

## 快速上手

macOS 或 Linux，已安装 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)：

```sh
curl -fsSL https://manina.ai/install.sh | sh && claude mcp add -s user manina -- manina mcp
```

然后在终端里做一次：`manina login`（登录 Manina 账号）和 `manina iphone pair`（通过蓝牙配对 iPhone，之后它用 AirPlay 把屏幕镜像到电脑）。`manina doctor` 会告诉你还缺什么。

现在对 Claude Code 说：

```
Use the manina tools: open Settings on my iPhone and go to Wi-Fi.
```

## 或者直接用这个仓库起步

```sh
git clone https://github.com/Manina-AI/claude-code-iphone && cd claude-code-iphone && claude
```

Claude Code 会读到 [`.mcp.json`](.mcp.json)，第一次询问是否允许 `manina` 服务器。[`CLAUDE.md`](CLAUDE.md) 告诉它优先用哪个工具。

```json
{
  "mcpServers": {
    "manina": { "command": "manina", "args": ["mcp"] }
  }
}
```

## Claude Code 能用的工具

| 工具 | 作用 |
|---|---|
| `run` | 在手机 App 里完成一个目标（"Open Settings > General > About"），Manina 的手机模型自己规划并操作到最终状态 |
| `find_tap` | 用文字描述点一个东西："the blue Continue button" |
| `screen` | 手机当前在哪个页面，以文字返回（需要时附截图） |
| `type`、`swipe`、`back`、`home`、`wait` | 直接操作 |
| `tap`、`press`、`drag` | 按坐标操作，作为兜底 |
| `push`、`devices`、`runs`、`stop` | 把文件传到手机、列出手机、查看运行、停止运行 |

完整列表和每个参数：[docs/mcp.md](https://github.com/Manina-AI/manina/blob/main/docs/mcp.md)。

## 需要什么

- iPhone X 或更新机型。一台 Mac（macOS 13 或更新），或一台带蓝牙的 Windows 电脑：见 [iphone-mcp-windows](https://github.com/Manina-AI/iphone-mcp-windows)。手机和电脑连同一个 Wi-Fi。
- 打开辅助触控（AssistiveTouch），再在控制中心 → 屏幕镜像 → 选 Manina。
- 也支持安卓手机（adb），以及 Mac 上已启动的 iOS 模拟器。
- 任务跑在 Manina 自己的手机模型上，费用记在你的 Manina 账号：[价格和浏览器试用见 manina.ai/llm](https://manina.ai/llm?utm_source=github&utm_medium=readme&utm_content=claude-code-iphone-zh)。符合条件的新账号有 $0.10 注册额度。

## 其他接入方式

- Claude Code 插件（MCP 服务器和 skill 一起）：`/plugin marketplace add Manina-AI/manina`，然后 `/plugin install manina@manina-ai`。
- 只装 skill（Claude Code、Codex）：`manina skill install`。
- Codex、Cursor 和其他 MCP 客户端：[docs/mcp.md](https://github.com/Manina-AI/manina/blob/main/docs/mcp.md)。

## 链接

- 主仓库：[Manina-AI/manina](https://github.com/Manina-AI/manina)
- 托管模型 API：[manina.ai/llm](https://manina.ai/llm?utm_source=github&utm_medium=readme&utm_content=claude-code-iphone-zh)
- 官网：[manina.ai](https://manina.ai)

## 许可

[MIT](LICENSE)
