## Hi, I'm Ryan Sun 👋

I build open-source tools that let AI agents do real work on your own machine, and let you undo it when they get it wrong.

- **Rollback first** — every agent action goes into a write-ahead action ledger with checkpoints, so broken changes can be rolled back.
- **Small context, many tools** — three meta-tools (discover, execute, run a local script) instead of loading hundreds of tool schemas.
- **Real apps** — files, Git, terminals, browsers, Blender, Unity, ComfyUI and Windows UI Automation, limited to the workspaces you authorize.
- **Any AI, local or web** — MCP clients such as Claude Code, Codex, OpenCode and Cursor connect locally; ChatGPT through OpenAI's MCP tunnel; web AIs through a browser extension.

### Projects

| Project | What it does |
| --- | --- |
| [Nexus](https://github.com/ysunyang4/Nexus) | Local runtime for AI agents: 330 tools behind three meta-tools, checkpoint rollback, persistent tasks and memory, scoped access tokens. |
| [WebAgent](https://github.com/ysunyang4/webagent) | Browser extension that connects DeepSeek, Gemini, AI Studio, Kimi, Qwen, Z.ai and Duck.ai to a local Nexus, with a Run / Reject check before each tool call by default. |
| [Nexus Memory MCP](https://github.com/ysunyang4/Nexus-Memory-MCP) | Standalone local SQLite memory and session-handoff MCP server for any MCP client, with secret masking and handoffs capped at 800 tokens. |

### Links

- **Blog & tutorials:** https://blog.ycu.de5.net/
- **X / Twitter:** [@yngstein](https://x.com/yngstein)
- **LINUX DO:** [yang_sunny](https://linux.do/u/yang_sunny/summary)
- **Support:** [Ko-fi](https://ko-fi.com/ryansun) · [Afdian](https://afdian.com/a/ysunyang4)
- **Commercial licensing and inquiries:** [ysunyang4@gmail.com](mailto:ysunyang4@gmail.com)

Nexus is AGPL-3.0 with a commercial license available. Bug reports and technical feedback are welcome in each repo's issues.
