# Claude Code team setup

One install that adds 12 plugins (with their skills, agents, commands and hooks) and the Inspo MCP server.

## Before you start
Install Claude Code, Git and Node.js, then run `claude` once and sign in with your own account.

## Install
Run these in a terminal, in this order:

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin marketplace add https://github.com/affaan-m/ECC.git
claude plugin marketplace add https://github.com/clay-run/agent-plugins.git
claude plugin marketplace add RajClms/claude-team-marketplace
claude plugin install team-setup@team-marketplace
```

If a marketplace is already added, carry on with the next command.
Restart Claude Code, then check with `/plugin` and sign in to services with `/mcp`.

## Sign-ins
Use your own accounts. Figma, Context7 and Hugging Face ask for sign-in under `/mcp`.
The GitHub plugin needs a `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable.

## Optional extras
Add these from `/plugin` or claude.ai if your plan offers them: sales, marketing, small-business,
seo-audit, seo-aeo-geo-ultimate, seo-gsc-wizard, marketing-psychology, n8n-knowledge, instagram.
Connectors such as Microsoft 365 and Adobe are connected per account on claude.ai.

## Good to know
- The `ecc` plugin adds hooks that run automatically and can pause commands.
- During install, `ecc` may report that its packages were not installed. Parts of it may not work.

## Updating (for the maintainer)
Edit `plugins/team-setup/.claude-plugin/plugin.json`, add any new marketplace to
`allowCrossMarketplaceDependenciesOn`, raise `version`, then commit and push.
Users run `claude plugin marketplace update team-marketplace` and then `claude plugin update team-setup@team-marketplace`.
