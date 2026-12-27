# Using the iPhone

The `manina` MCP server drives a real phone connected to this computer.

- For a goal on the phone, call `run` with the goal and its end state, e.g. "Open Settings and go to Wi-Fi".
- To tap one thing, call `find_tap` with words that pick it out, e.g. "the blue Continue button". Use `tap` at x, y only as a fallback.
- To see where the phone is, call `screen`.
- If a tool says the phone is not ready, call `wait` with `ready: true`.
- Signing in (`manina login`) and pairing an iPhone (`manina iphone pair`) happen in a terminal, not through these tools.
