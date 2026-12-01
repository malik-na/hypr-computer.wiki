Bug reports, docs fixes and code are all welcome.

- **Found a bug?** [Open a bug report](https://github.com/malik-na/hypr-computer/issues/new?template=bug_report.yml).
- **Have an idea or a question?** Start a [discussion](https://github.com/malik-na/hypr-computer/discussions).
- **Something hard to use with your setup?** [Report an accessibility barrier](https://github.com/malik-na/hypr-computer/issues/new?template=accessibility.yml).
- **A security problem?** Report it [privately](https://github.com/malik-na/hypr-computer/blob/main/SECURITY.md), not as an issue.

## Working on the code

Start with [CONTRIBUTING.md](https://github.com/malik-na/hypr-computer/blob/main/CONTRIBUTING.md). It covers setup, the checks to run and how pull requests work. [AGENTS.md](https://github.com/malik-na/hypr-computer/blob/main/AGENTS.md) is the full guide to the code: the crate layout, the rules CI enforces, and how to add a tool.

The ground rules:

- **Tests come first, from a different author.** For each ticket, tests are written from the spec on a `tests/<ticket>` branch. Implementation pull requests may not change tests, and a required check enforces this.
- **Every part with states has a TLA+ spec** in `specs/` that fails first on a real past bug.
- **No `unsafe`, `unwrap`, `expect` or `panic`** outside tests.
- **No network** in the daemon outside its proxy.

## Running a build of your own

```sh
cd rust && cargo build --release --locked
scripts/dev-install.sh --from=rust/target/release
```

This puts your build in `~/.local/lib/hypr-computer`, in place of the release binaries, and registers no agent. Load `~/.local/lib/hypr-computer/mcp.json` by hand, for example `claude --mcp-config ~/.local/lib/hypr-computer/mcp.json`. `scripts/dev-install.sh --uninstall` removes it. [Developer install](https://github.com/malik-na/hypr-computer/blob/main/docs/reference.md#developer-install)

## Improving this wiki

Collaborators can edit these pages. If you find something wrong, [open an issue](https://github.com/malik-na/hypr-computer/issues/new/choose).
