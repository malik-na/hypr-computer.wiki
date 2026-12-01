Short answers to "how do I…". Each links to the [Reference](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md) for the details.

## Let an agent use a site you're signed in to

By default each agent's browser starts fresh, with none of your logins. To let it use an account, make a **saved profile** and sign in once yourself.

1. Make the profile:
   ```sh
   hypr-computer profile new work
   ```
2. Ask the agent to open the site with it: *"Open mail.example.com using the profile work."*
3. When the sign-in page shows, take over (click into its view), sign in, then press **Escape twice** to hand back.

The profile keeps the login for next time. Only one agent can use a profile at a time. A private window (`private`) never has the profile's logins. [More on profiles](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md#saved-profiles)

## Keep agents to certain apps

```sh
hypr-computer allow foot browser --for 30m
```

Agents may now only launch, and type into, `foot` and the browser that `open_url` starts, for 30 minutes. Leave out `browser` and agents can't open web pages at all. Each `allow` replaces the limits before it.

## Keep the browser to certain sites

```sh
hypr-computer allow --sites github.com,docs.rs
```

Subdomains count, and so do redirects: a page that lands on another site is blocked. You can combine apps and sites: `hypr-computer allow foot browser --sites docs.rs`.

This covers the agent's browser and programs that use the proxy settings. A program that makes its own connections isn't limited. It's a guard rail, not a sandbox.

## Let an agent look but not touch

```sh
hypr-computer allow --read-only
```

Only `screenshot` works. Every other tool is refused, and the agent is told to ask you.

## See and lift limits

```sh
hypr-computer allow --list
hypr-computer allow --off
```

Limits end when you log out, or when a `--for` time runs out.

## Stop agents with a key

Add this to your Hyprland Lua config:

```lua
hl.bind("SUPER + CTRL + ESCAPE", hl.dsp.exec_cmd("hypr-computer stop"))
```

## Keep screenshots in the log

Create `~/.config/hypr-computer/config.toml`:

```toml
[log]
days = 7
screenshots = true
```

Then restart the service: `systemctl --user stop hypr-computer.service`. It starts again with the next agent. This ends any running agent's session.

## Use a different browser

```sh
systemctl --user edit hypr-computer.service
```

Add under `[Service]`:

```ini
Environment=HYPR_COMPUTER_BROWSER=/full/path/to/the/browser
```

Then `systemctl --user stop hypr-computer.service`. It must be a Chromium-family browser.

## Force software or GPU rendering

Same steps as above, with `Environment=HYPR_COMPUTER_RENDERER=pixman` (software) or `gles` (GPU only). The default, `auto`, uses the GPU when there is one. `journalctl --user -u hypr-computer` shows which one each screen picked, and why.

## Install a specific version, or go back

```sh
hypr-computer update --ref=v1.0.1
```

## Uninstall

```sh
hypr-computer uninstall
```

It lists what it will remove and asks first. Your saved browser profiles, the action log and your settings stay. It tells you where they are.
