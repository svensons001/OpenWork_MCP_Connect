# OpenWork_MCP_Connect

Connect **OpenClaw** to an **OpenWork** desktop instance through MCP — over SSH stdio, with no open ports on either side.

This is the "OpenClaw controls OpenWork" direction of a two-way agent bridge. The companion repository [OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect) provides the reverse direction (OpenWork's agent uses OpenClaw tools).

## How it works

```
┌──────────────┐   MCP stdio    ┌─────────────────┐   HTTP loopback   ┌──────────────────┐
│   OpenClaw   │ ─────────────► │ openwork-ui-mcp │ ────────────────► │ OpenWork desktop │
│  (gateway)   │      SSH       │  (on OpenWork   │   bearer token    │  (Electron app)  │
└──────────────┘                │     host)       │                   └──────────────────┘
                                └─────────────────┘
```

- OpenClaw spawns `openwork-ui-mcp` **on the OpenWork host** via SSH (stdio transport).
- The MCP server reads OpenWork's local discovery file (`openwork-ui-control.json` under the app's config directory) and proxies tool calls to the desktop bridge.
- The bridge listens on a **random loopback port**, protected by a bearer token. Nothing is exposed to the LAN; SSH is the only network path.

## Requirements

- OpenWork desktop installed and **running** on the target host (the UI-control bridge ships with the desktop app; the headless web server alone does not provide it).
- Node.js with `npx` on the target host (the MCP server is fetched on demand via `npx -y openwork-ui-mcp`).
- SSH key-based login from the OpenClaw gateway host to the OpenWork host (BatchMode-capable, no interactive prompts).

## Setup

Add the MCP server to OpenClaw:

```bash
openclaw mcp add openwork-ui \
  --command ssh \
  --arg user@openwork-host \
  --arg npx --arg -y --arg openwork-ui-mcp

openclaw mcp doctor openwork-ui --probe
```

Or write the definition directly into the OpenClaw config (see [`config/openclaw-mcp-server.json5`](config/openclaw-mcp-server.json5)):

```json5
{
  mcp: {
    servers: {
      "openwork-ui": {
        command: "ssh",
        args: ["user@openwork-host", "npx", "-y", "openwork-ui-mcp"],
        enabled: true,
      },
    },
  },
}
```

Replace `user@openwork-host` with your SSH target. Use a dedicated SSH key and consider `-o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/your_key` in the args for non-interactive, key-pinned operation.

## Tools

| Tool | Purpose |
| --- | --- |
| `ui_status` | Check that OpenWork is running and the bridge is reachable |
| `ui_snapshot` | Current route, status, narration, and visible actions |
| `ui_list_actions` | All available UI actions with argument metadata |
| `ui_execute_action` | Run an action by id (e.g. `session.list_sessions`, `composer.set_text`) |

Newer versions of `openwork-ui-mcp` additionally expose `ui_context`, `ui_query`, and `ui_command` (semantic context, side-effect-free queries, and revision-guarded commands, including headless `session.read` / `session.send`).

Action categories include session management (list/open/read/rename/pin/archive/groups/model binding), workspace management, composer control, transcript reading, built-in browser control, navigation, and settings panels.

## Behavior notes

- **Control mode** is idle ("off") until the first action executes; it enables automatically. There is no toggle to flip.
- **Destructive actions** (e.g. `session.delete`) require `confirmed: true` and additionally trigger a confirmation dialog in the desktop app — a human at the OpenWork host must approve.
- The composer is **focus-bound**: `composer.set_text` / `composer.send` target whichever pane is focused. To message a specific session without touching the UI, use the headless session actions (newer package versions).
- The bridge port is random per app launch; the discovery file handles it. If OpenWork restarts, the MCP server re-discovers automatically.

## Verify

```bash
# From the OpenClaw gateway host:
openclaw mcp doctor openwork-ui --probe

# Or run a raw MCP handshake through the same SSH path:
./scripts/probe-mcp.sh user@openwork-host
```

The probe sends `initialize` → `notifications/initialized` → `tools/list` and prints the server's answers.

## Security

- Keep the bridge loopback-only (default). Never port-forward it to untrusted networks.
- Use a dedicated SSH key for this integration; restrict it on the server side if possible.
- Treat the OpenWork host as a machine whose UI an agent can drive: authorize folders in OpenWork deliberately, and review destructive-action prompts.

## License

Dual-licensed — choose either:

- [PolyForm Noncommercial License 1.0.0](LICENSE) — free for noncommercial use; commercial use requires separate permission from the copyright holder.
- [MIT License](LICENSE-MIT) — permissive alternative.

Copyright (c) 2026 Sven Hotzkow