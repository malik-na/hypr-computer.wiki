## Does my screen leave my machine?

Not through hypr-computer. It has no account, telemetry, analytics or crash reports. The agent only ever sees **its own screen**, never yours. Its screenshots go to your agent, which sends them to its model provider under that provider's terms. Installing and updating download releases from GitHub. [Privacy in detail](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md#privacy)

## Can the agent see or use my windows?

No. Each agent works on a separate screen that only it can click and type into. Your windows, workspace, focus and pointer are never touched. You see its screen, not the other way round.

## Can it reach my password manager?

No. 1Password, Bitwarden, KeePass, LastPass, Proton Pass, KWallet, polkit and other password prompts are never launched or shown on an agent's screen, whatever the limits say. A password manager under a name hypr-computer doesn't know isn't caught. [The full list](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md#password-managers)

## Is it a sandbox?

No. The agent's apps run as you, and the website limit covers only programs that use its proxy. If your agent has a shell of its own, it could run `hypr-computer allow` itself, so keep your agent's approval prompts on for commands.

## Can several agents work at once?

Yes. Each gets its own screen, and one crashing doesn't affect the others. You can watch up to four at once.

## Does it use my browser's logins?

No. Each agent's browser starts with a fresh profile that's deleted afterwards. To share a login, make a saved profile and sign in yourself. See [Recipes](Recipes#let-an-agent-use-a-site-youre-signed-in-to).

## Which desktops does it support?

The agent's screens work on any Linux with systemd. Watching and taking over need **Hyprland** for now. Other desktops could be added later.

## Which browsers?

Chromium-family browsers: Chromium, Google Chrome, Brave and others. Firefox isn't supported yet.

## Do X11 apps work?

Not on the agent's screen yet. Only Wayland apps run there.

## Does it need a GPU?

No. It uses the GPU when there is one, and renders in software when there isn't.

## How big is the agent's screen?

1280×800. That's small enough that models don't shrink the screenshots, so click positions stay accurate.

## Does it work on Apple Silicon Macs?

Yes, on Linux. It's built and tested on Apple Silicon MacBooks running Arch Linux ARM with Omarchy.

## What does it log?

Every tool call, for you only, for 3 days by default. Typed text is logged by length, never content, and web addresses by site only. Screenshots aren't kept unless you turn that on. [The action log](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md#the-action-log)

## How do I report a security problem?

Privately, through [GitHub's vulnerability reporting](https://github.com/malik-na/hypr-computer/security/advisories/new), not as an issue. See the [security policy](https://github.com/malik-na/hypr-computer/blob/main/SECURITY.md).
