# claude-marketplace

My personal Claude Code plugin marketplace (`sven-bitters-plugins`).

## Install

Add the marketplace once per machine:

```
/plugin marketplace add sbitters/claude-marketplace
```

Then install plugins from it:

```
/plugin install help-me-compact@sven-bitters-plugins
```

Or in one step (Claude Code 2.1.275+):

```
/plugin install help-me-compact --marketplace sbitters/claude-marketplace
```

Pull updates later with `/plugin marketplace update sven-bitters-plugins`.

## Plugins

| Plugin | What it does | Invoke |
|---|---|---|
| `help-me-compact` | Says whether now is a good moment to `/compact` or `/clear`, and drafts the compact instruction. | `/help-me-compact:help-me-compact` |
| `deutsch-stil` | My German writing style: loads automatically whenever Claude writes German text for me. | `/deutsch-stil:deutsch-stil` |

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` and put skills in `plugins/<name>/skills/<skill>/SKILL.md`.
2. Add an entry to `.claude-plugin/marketplace.json`.
3. Bump the plugin's `version` in both files when you change it, so installs pick up the update.
4. Run `claude plugin validate .` before pushing.
