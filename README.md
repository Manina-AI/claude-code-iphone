<div align="center">

# claude-code-iphone

**Let Claude Code use a real iPhone.** Tap, type, swipe and run whole tasks in iPhone apps, through the [Manina](https://github.com/Manina-AI/manina) MCP server. No jailbreak, no Xcode, no Developer Mode.

English · [简体中文](README.zh-CN.md)

<img src="assets/demo.gif" width="100%" alt="Manina working out 12 × 34 in the Calculator on a real iPhone, its plan and each step beside the phone's screen">
<sub>Manina on our test iPhone: its plan and each step beside the phone. Claude Code calls the same model through the MCP tools below.</sub>

</div>

## Quick start

macOS or Linux, with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed:

```sh
curl -fsSL https://manina.ai/install.sh | sh && claude mcp add -s user manina -- manina mcp
```

Then, once, in a terminal: `manina login` (your Manina account) and `manina iphone pair` (pairs the iPhone over Bluetooth; it then mirrors its screen to the computer over AirPlay). `manina doctor` says what is still missing.

Now ask Claude Code:

```
Use the manina tools: open Settings on my iPhone and go to Wi-Fi.
```

## Or use this repo as the starter

```sh
git clone https://github.com/Manina-AI/claude-code-iphone && cd claude-code-iphone && claude
```

Claude Code finds [`.mcp.json`](.mcp.json) and asks once to allow the `manina` server. [`CLAUDE.md`](CLAUDE.md) tells it which tool to reach for first.

```json
{
  "mcpServers": {
    "manina": { "command": "manina", "args": ["mcp"] }
  }
}
```

## What Claude Code gets

| Tool | What it does |
|---|---|
| `run` | A whole goal in phone apps ("Open Settings > General > About"); Manina's phone model plans and acts until the end state |
| `find_tap` | Taps one thing described in words: "the blue Continue button" |
| `screen` | Where the phone is now, as text (and the picture when asked) |
| `type`, `swipe`, `back`, `home`, `wait` | Direct actions |
| `tap`, `press`, `drag` | At x, y, as a fallback |
| `push`, `devices`, `runs`, `stop` | A file onto the phone, the phones here, runs, stop a run |

The full list and every argument: [docs/mcp.md](https://github.com/Manina-AI/manina/blob/main/docs/mcp.md).

## Requirements

- iPhone X or later. A Mac (macOS 13 or later), or a Windows PC with Bluetooth: see [iphone-mcp-windows](https://github.com/Manina-AI/iphone-mcp-windows). The phone and the computer on the same Wi-Fi.
- AssistiveTouch on, then Control Centre → Screen Mirroring → Manina.
- Android phones work too, over adb; and a booted iOS Simulator on a Mac.
- Tasks run on Manina's own phone model, billed to your Manina account: [prices and a browser playground at manina.ai/llm](https://manina.ai/llm?utm_source=github&utm_medium=readme&utm_content=claude-code-iphone). Eligible new accounts get $0.10 signup credit.

## Other ways in

- Claude Code plugin, the MCP server and the skill together: `/plugin marketplace add Manina-AI/manina`, then `/plugin install manina@manina-ai`.
- The skill alone (Claude Code, Codex): `manina skill install`.
- Codex, Cursor and other MCP clients: [docs/mcp.md](https://github.com/Manina-AI/manina/blob/main/docs/mcp.md).

## Links

- Main repository: [Manina-AI/manina](https://github.com/Manina-AI/manina)
- Hosted model API: [manina.ai/llm](https://manina.ai/llm?utm_source=github&utm_medium=readme&utm_content=claude-code-iphone)
- Website: [manina.ai](https://manina.ai)

## License

[MIT](LICENSE)
