# claude-marketplace

My personal Claude Code plugin marketplace (`personal-plugins`).

## Install

Add the marketplace once per machine (the repo is private, so git on that machine must be able to clone it, e.g. via `gh auth login` or an SSH key):

```
/plugin marketplace add sbitters/claude-marketplace
```

Then install plugins from it:

```
/plugin install help-me-compact@personal-plugins
```

Or in one step (Claude Code 2.1.275+):

```
/plugin install help-me-compact --marketplace sbitters/claude-marketplace
```

Pull updates later with `/plugin marketplace update personal-plugins`. For background auto-updates of a private repo, set `GITHUB_TOKEN` (or `GH_TOKEN`) in the environment.

## Plugins

| Plugin | What it does | Invoke |
|---|---|---|
| `help-me-compact` | Says whether now is a good moment to `/compact` or `/clear`, and drafts the compact instruction. | `/help-me-compact:help-me-compact` |

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` and put skills in `plugins/<name>/skills/<skill>/SKILL.md`.
2. Add an entry to `.claude-plugin/marketplace.json`.
3. Bump the plugin's `version` in both files when you change it, so installs pick up the update.
4. Run `claude plugin validate .` before pushing.
