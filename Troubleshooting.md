Start with the self-check. It clicks nothing, types nothing and doesn't touch your desktop:

```sh
hypr-computer check
```

It prints one **PASS**, **WARN** or **FAIL** line per check, and each FAIL names its fix. For anything else, the service's output usually says what went wrong:

```sh
journalctl --user -u hypr-computer -e
```

## The agent has no hypr-computer tools

- **Restart the agent.** Agents load their tools when they start.
- Run `hypr-computer check`.
- If your agent isn't Claude Code, Codex, opencode, Gemini CLI or Cursor, the installer didn't register it. Add it by hand: see [Supported agents](Supported-Agents).
- In Claude Code, use either the plugin or `claude mcp add`, not both, or the tools show up twice.
- A project's own `.mcp.json` with a `hypr-computer` entry overrides yours. The installer never edits it, but tells you it's there.

## The agent says it can't see the screen

The screenshot is an image. Both the agent and its model have to accept images in tool results. Claude Code, Gemini CLI and Cursor do. For the others it isn't documented, so ask the model whether it can see the screenshot. [Which agents pass images](https://github.com/malik-na/hypr-computer/blob/main/docs/clients.md#configuration-snippets)

## You can't see what the agent is doing

- Press **Super+0** or run `hypr-computer watch`. It also reopens a view you closed.
- Live views need **Hyprland**. On other desktops agents still work, but there's nothing to watch.
- At most 4 views are shown at once. `watch` says how many aren't shown.
- If you start Hyprland with `HYPRLAND_NO_SD_VARS` set, systemd never learns about your desktop, so no views open.

## "No agent is working"

`watch`, `stop`, `take`, `give` and `log` talk to the background service, which only starts once an agent connects. Start your agent first.

## Every action says "Stopped by the user"

Someone (probably you) ran `hypr-computer stop`, or pressed **Stop agent** on the notice. Run:

```sh
hypr-computer resume
```

## Actions are refused because of a limit

```sh
hypr-computer allow --list   # see what's in force
hypr-computer allow --off    # lift it
```

If you limit apps, remember to include `browser`, or `open_url` is refused. If `allow --list` says the limits file is damaged, everything is treated as read-only until you run `allow --off` or set new limits.

## open_url says there is no browser

Install Chromium (or another Chromium-family browser), or point `HYPR_COMPUTER_BROWSER` at one. See [Recipes](Recipes#use-a-different-browser). Firefox isn't supported yet.

## launch_app refuses a browser or password manager

That's on purpose. Browsers must go through `open_url`, so that they use the site filter. Password managers and password prompts are never launched or shown on an agent's screen.

## An app won't start on the agent's screen

- Only **Wayland** apps run there. X11-only apps don't.
- `launch_app` returns what the program printed if it exits at once.
- If it shows no window within 10 seconds, the agent is told. It can take a screenshot to check again.

## "still starting"

The agent's screen wasn't ready yet. The agent can simply call again.

## A saved profile is "in use"

Only one agent can use a profile at a time. If the agent that had it has ended, its browser may still be closing. Wait a moment. If a crashed service left the browser running, close that browser.

## hypr-computer: command not found

Add `~/.local/bin` to your `PATH`.

## An update failed

`hypr-computer update` puts everything back as it was if the new version fails its self-check or is interrupted, so your old version still works. Run `hypr-computer check` to see what failed.

## Still stuck?

[Open a bug report](https://github.com/malik-na/hypr-computer/issues/new?template=bug_report.yml), with the output of `hypr-computer check` and `hyprctl version | head -1`.
