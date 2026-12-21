<h1 align="center">
  <p align="right">
    <img src="https://dev.sumr.co/sumr-docs.svg?v=1" alt="SUMR" width="200" />
  </p>
</h1>

# SUMR Claude Code Plugin Marketplace

This repository is a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
that packages the AI guidance shipped with the [`@sumrco/cli`](https://www.npmjs.com/package/@sumrco/cli)
modules (Playbook, Kontract, Mission) as installable Claude Code plugins.

A marketplace is a git repo with a `.claude-plugin/marketplace.json` catalog,
and the committed repo content **is** the distribution. Users add this repo as
a marketplace (`sumr`) and install plugins from it. Every SUMR plugin for
Claude Code installs from this one marketplace. A smaller edition, built only
for the Claude plugin directory and not listed in the marketplace, lives in
`directory/`; see [Claude directory listing](#claude-directory-listing).

## Install

```text
/plugin marketplace add SUMRco/claude
/plugin install sumr
```

(`sumr@sumr` is the fully-qualified form — only needed if another registered
marketplace also ships a plugin named `sumr`.)

Or preconfigure in a repo's `.claude/settings.json` so teammates get a one-tap
install prompt:

```json
{
    "extraKnownMarketplaces": {
        "sumr": {
            "source": {
                "source": "github",
                "repo": "SUMRco/claude"
            }
        }
    },
    "enabledPlugins": {
        "sumr@sumr": true
    }
}
```

> The plugins guide Claude when working with SUMR tooling; the commands they
> reference require the `sumr` CLI (`npm i -g @sumrco/cli`).

## The `sumr` plugin

One plugin carries the guidance for every public SUMR CLI module:

| Module | Contents |
|---|---|
| `playbook` | Playbook authoring skill + technical-writer agent |
| `kontract` | Kontract usage, authoring, design-profile skills + spec-author agent + spec-change command |
| `mission` | Mission workflow + task-transfer authorization skills + 8 delivery agents + 7 flow commands |

The plugin version tracks the `@sumrco/cli` version the content was generated
from, so users receive plugin updates when the CLI releases new bundled
resources.

## How it works

This repo is a small Bun/TypeScript workspace on top of the published
`@sumrco/cli`. No sibling checkouts are needed — the CLI bundles every public
module's AI resources:

```text
@sumrco/cli (npm, bundled ai/modules/{playbook,kontract,mission}/resources)
        │  sumr playbook sync --channel claude       (runs here, in this repo)
        ▼
.claude/{skills,agents,commands}/sumr-*              (untracked intermediate)
        │  scripts/import.ts                          (copy, strip `sumr-` prefix, adapt)
        ▼
dist/{.claude-plugin/plugin.json,skills,agents,commands}   (committed = the plugin)
directory/                                           (committed directory edition)
.claude-plugin/marketplace.json                      (committed catalog)
```

`.claude/` output stays untracked (Playbook manages those `.gitignore`
entries). `dist/` is the plugin root and — unlike other SUMR repos — is
**committed**, because the marketplace serves this repo's git content; there
is no separate publish/upload step.

Inside the plugin every artifact drops the redundant `sumr-` prefix (the
plugin already namespaces): skills surface as `sumr:kontract-usage`, commands
as `/sumr:mission-cycle`, agents as `sumr:kontract-spec-author`, and internal
cross-references are rewritten to match. The import also adapts what a plugin
needs and a repository channel does not:

- Prose and `subagent_type` mentions of an agent carry the plugin namespace
  (`sumr:mission-planner`), the only name the Agent tool resolves.
- Relative links in agents and commands are anchored to
  `${CLAUDE_PLUGIN_ROOT}`, because nothing tells the model where an installed
  plugin lives. Skills keep relative links: a loaded skill comes with its base
  directory.
- `agents-md` blocks, which Playbook moves out of skills into `AGENTS.md`, are
  put back under their headings, since a plugin ships no `AGENTS.md`.

### One-time machine setup

```bash
bun install
bunx sumr kontract init      # activates kontract AI resources for this workspace
bunx sumr mission init --yes # activates mission AI resources
```

Activation state lives in the user profile, so each machine (and CI) runs the
two `init` commands once. `sumr.yaml` (committed) keeps the Playbook channel
config: Claude only, no local doc sources, AGENTS.md assembly off.

> ⚠️ **Always build through the repo-local CLI** (`bun run build` /
> `bun run sync`) — never the globally installed/dev-linked `sumr` in this
> repo. A different CLI version resolves different bundled content and a
> different managed-output marker, so `sumr playbook sync` from the global
> binary fails with `OUTPUT_OWNERSHIP_CONFLICT` (and would drift the content
> if it didn't). `bun run …` resolves `node_modules/.bin/sumr` first.

### Update workflow

Fully automated — [release.yml](.github/workflows/release.yml) runs daily (and
on manual dispatch or a `sumr-cli-released` repository_dispatch from the CLI
release pipeline): it bumps `@sumrco/cli`, activates the modules, rebuilds
`dist/` and `directory/`, validates strictly, and pushes only when content changed. Users pick
up changes via `/plugin marketplace update sumr` (or automatic refresh).

The same flow works locally when needed:

```bash
bun update @sumrco/cli   # pick up a new CLI release (content source)
bun run build            # sync → build dist/ + directory/ → regenerate manifests → validate
```

`scripts/import.ts` flags: `--no-sync` (reuse existing `.claude/`),
`--no-validate` (skip `claude plugin validate`).

### What is intentionally excluded

- Internal engineering resources (devkit standards, Team module) — not part of
  the public CLI bundle.
- This repo's own docs — `sumr.yaml` declares no local Playbook sources, so
  only bundled module resources are rendered.
- Hooks — the Mission module generates SessionStart and PreToolUse hooks,
  which `sumr playbook sync` wires into a project's `.claude/settings.json`.
  Neither plugin ships them yet: they would need adapting to
  `hooks/hooks.json` with `${CLAUDE_PLUGIN_ROOT}` paths (plugins cannot use
  `$CLAUDE_PROJECT_DIR` settings.json wiring).

## Publishing checklist

- [ ] This GitHub repo is **public** (or every consumer has git access to it).
- [ ] `bun run import` is clean and `claude plugin validate . --strict` passes
      (CI enforces validation + freshness on every push/PR).
- [ ] Marketplace name `sumr` is stable — users install as
      `<plugin>@sumr`, and renaming the marketplace breaks installs.

## Repository layout

```text
.claude-plugin/
  marketplace.json          # generated catalog (name: sumr, source: ./dist)
directory/                  # directory edition (committed, not in marketplace.json)
dist/                       # THE plugin (committed): .claude-plugin/plugin.json
  skills/ agents/ commands/ #   + prefix-stripped generated content
  LICENSE                   #   + LICENSE; .claude-plugin/icon.png = listing icon
assets/icon.png             # Claude directory listing icon (512×512 SUMR app icon)
assets/README.sumr-mission.md # directory edition README (its listing description)
scripts/
  import.ts                 # sync + build dist/ and directory/ + adapt + validate
import.config.json          # plugin metadata (name, description, prefixes, icon, license,
                            #   and per plugin: outDir, readme, author, marketplace)
sumr.yaml                   # Playbook channel config (claude only) + kontract profile
docs/                       # empty on purpose (Playbook requires a sources dir)
```

## Claude directory listing

CI validates `dist/` and `directory/` with
`claude plugin validate <folder> --profile directory --strict`, and keeps
`directory/` under 500 KiB of text.

Until the SUMRco organization is Verified, the directory limits a submission to
500 KiB of text and refuses names it finds close to existing listings. The full
plugin is over that limit, so `directory/` holds a smaller **directory edition**
(`sumr-mission`: Mission + Playbook, no Kontract) built by the same script and
kept out of `marketplace.json`. Its README, which the directory shows as the
listing description, comes from `assets/README.sumr-mission.md`. Submit `https://github.com/SUMRco/claude/tree/main/directory`
at https://claude.ai/directory/manage. Once verified, submit `dist/` instead.
Installing from this marketplace is unaffected: `/plugin install sumr`.

## License

Proprietary: see [LICENSE](LICENSE) (`LicenseRef-SUMR`).
