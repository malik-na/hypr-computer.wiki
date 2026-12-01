This walks you through installing hypr-computer, giving an agent its first task, watching it, and taking over.

## 1. Check what you need

- Linux on **x86-64 or ARM64**, with systemd's user manager
- **Hyprland**, to watch agents live (tested on 0.56 and 0.57). Agents still get their own screens without it, but you can't watch them.
- A **Chromium-family browser** on your `PATH` (`chromium`, `chromium-browser`, `google-chrome-stable` or `google-chrome`), so agents can open web pages
- An agent whose model can read images. Claude Code, Gemini CLI and Cursor do. See [Supported agents](Supported-Agents).

You don't need Rust, Python or sudo.

## 2. Install

```sh
curl -fsSL malik-na.github.io/hypr-computer | bash
```

The installer shows its plan and asks before it changes anything. It:

1. downloads the prebuilt binaries into `~/.local/lib/hypr-computer`
2. sets up a systemd user socket, so the background service starts when an agent first needs it
3. registers hypr-computer with Claude Code, Codex, opencode, Gemini CLI and Cursor, if you have them
4. runs a self-check, which ends with **hypr-computer is ready.**

Want to see the plan without changing anything? Add `--dry-run`:

```sh
curl -fsSL malik-na.github.io/hypr-computer | bash -s -- --dry-run
```

To register only some agents, use `--clients=claude,codex`. All the installer options are in the [Reference](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md#installing).

## 3. Give your agent a task

Restart your agent so it picks up the new tools. Then ask it something like:

> Open github.com in a private window and tell me what's trending.

The agent works on **a screen of its own** (1280×800). Your windows, workspace, focus and pointer are left alone, so you can keep working.

A notification tells you an agent has started, and where to watch it.

## 4. Watch it

Press **Super+0**, or run:

```sh
hypr-computer watch
```

Each agent's screen shows as a window on workspace 10, labelled with its name, for example `claude-code (session 1)`. Up to four are shown at once. Views are watch-only, so nothing you do there reaches the agent by accident.

## 5. Take over, and hand back

Sometimes an agent needs you, for a login, a captcha or a 2FA code. **Click into its view.** A blue frame appears, and your mouse and keys now go to the agent's screen. The agent's tool calls wait until you're done.

To hand back, press **Escape twice** in the view, or run `hypr-computer give`.

While you have the screen, your clipboard is shared with it so you can paste a code. When you hand back, the screen's clipboard is emptied.

## 6. Stop everything

```sh
hypr-computer stop      # stop every agent, instantly
hypr-computer resume    # let them carry on
```

A stopped agent's screen stays, so you can look at it. To stop just one agent, give its name or session number: `hypr-computer stop claude-code`.

## 7. See what it did

```sh
hypr-computer log claude-code
```

Every action is logged for you only, and kept for 3 days. Typed text is logged by length, never by content.

## Next

- [Recipes](Recipes): limits, saved logins, a stop key and more
- [Troubleshooting](Troubleshooting): if something didn't work
