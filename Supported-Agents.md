hypr-computer works with any agent that speaks MCP and can pass images to its model.

The installer sets up **Claude Code, Codex, opencode, Gemini CLI and Cursor** for you. For anything else, add the snippet for your client from [Connecting your agent](https://github.com/malik-na/hypr-computer/blob/main/docs/clients.md).

| Agent | Set up by the installer | Passes screenshots to the model |
| --- | --- | --- |
| Claude Code | Yes, or as a plugin | Yes |
| Gemini CLI | Yes | Yes |
| Cursor | Yes | Yes |
| Codex CLI | Yes | Not documented |
| opencode | Yes | Not documented (reported unreliable) |
| VS Code (Copilot) | No | Not documented |
| Zed | No | Not documented |
| Goose | No | Not documented |
| Cline | No | Not documented |
| Windsurf | No | Not documented |

"Not documented" means the client's own docs don't say. Try it: ask the agent to take a screenshot and describe it.

## Any other MCP client

Register a **stdio** server named `hypr-computer`. Its command is:

```
/home/USER/.local/lib/hypr-computer/hypr-computer-shim
```

Use your real home directory. It takes no arguments and no environment. Settings belong to the background service: see [Recipes](Recipes#use-a-different-browser).

## Claude Code as a plugin

```sh
curl -fsSL malik-na.github.io/hypr-computer | bash -s -- --clients=none
claude plugin marketplace add malik-na/hypr-computer
claude plugin install hypr-computer@hypr-computer
```

Use the plugin or `claude mcp add`, not both.

## Got it working with another agent?

Tell us in [Discussions](https://github.com/malik-na/hypr-computer/discussions), so we can add it here.
