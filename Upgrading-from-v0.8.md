v1.0 is a rewrite in Rust. The Python server is gone, and each agent now works on **a screen of its own** instead of a corner of your desktop.

## How to upgrade

```sh
hypr-computer update
```

Then restart your agents. The update replaces v0.8 only after the new version passes its self-check. If anything fails, v0.8 is kept as it was.

## What stays

- Your **saved browser profiles** in `~/.local/share/hypr-computer/profiles`
- Your agents' registrations, now pointed at the new install. Other servers and settings in those files are left alone.

## What changed

| v0.8 | v1.0 |
| --- | --- |
| The agent worked on your desktop, sharing your pointer and focus | Each agent has its own screen. Yours is never touched |
| Clicks were refused while you used the mouse | The agent's clicks always land on its own screen |
| Agents could get in each other's way | Each agent is separate, and one crashing doesn't affect the others |
| Python server, one per agent | One background service per login, plus a tiny shim per agent |
| `target="user"` to act on your screen | Gone for good |
| Settings in `HYPR_COMPUTER_*` variables | Most are gone. See below |

## Settings that no longer do anything

`HYPR_COMPUTER_DENY`, `_MAX_EDGE`, `_SETTLE_MS`, `_WORKSPACE`, `_VIEW_WORKSPACE`, `_TOOLS`, `_FILE_URLS`, `_RECORD_DIR` and `_SANDBOX`.

Their replacements:

- **Which apps and sites agents may use:** `hypr-computer allow`. See [Recipes](Recipes#keep-agents-to-certain-apps).
- **Recording:** `screenshots = true` in the log settings. See [Recipes](Recipes#keep-screenshots-in-the-log).
- **Where to watch:** always workspace 10 (**Super+0**).

The settings that still apply are in the [Reference](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md#settings).

