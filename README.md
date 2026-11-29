# claude-marketplace

My personal Claude Code plugin marketplace (`personal-plugins`).

1. Create `plugins/<name>/.claude-plugin/plugin.json` and put skills in `plugins/<name>/skills/<skill>/SKILL.md`.
2. Add an entry to `.claude-plugin/marketplace.json`.
3. Bump the plugin's `version` in both files when you change it, so installs pick up the update.
4. Run `claude plugin validate .` before pushing.
