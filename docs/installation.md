# Installation

## Install

Use the [Vercel Skills CLI](https://github.com/vercel-labs/skills) with Node.js 22.20 or
later and npm. You can run each command directly from your terminal.

Install the whole collection for Codex, Claude Code and Google Antigravity at user scope (for your user account).

```bash
npx skills add paulocoutinhox/skills -g -a codex claude-code antigravity -s '*'
```

Keep only the agent IDs you need to install for selected clients. Pick a skill by name and choose a target client. Run this example from your project root. Add
`-g` to install at user scope.

```bash
npx skills add paulocoutinhox/skills -a claude-code -s code-review
```

| Client | User scope | Project scope |
| --- | --- | --- |
| Codex (`codex`) | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code (`claude-code`) | `~/.claude/skills/` | `.claude/skills/` |
| Google Antigravity (`antigravity`) | `~/.gemini/config/skills/` | `.agents/skills/` |

A project install records the source and revision in `skills-lock.json`. Clients that read a
shared skills directory can find the same install.

After you install, use `npx skills list -g` for user scope or `npx skills list` for
project scope. Installing a skill can replace a package with the same name in that scope.

## Other config folders and multiple accounts

Account authentication is separate from skill installation. Use different configuration directories when you need to stay signed in to more than one account.

### Codex

The `CODEX_HOME` variable changes the Codex state directory, which defaults to `~/.codex/`. Create the directory before launching Codex. Use file-based credential storage for separate account credentials instead of relying on a shared system credential store.

```bash
mkdir -p "$HOME/.codex-account-2"
CODEX_HOME="$HOME/.codex-account-2" codex -c 'cli_auth_credentials_store="file"' login
CODEX_HOME="$HOME/.codex-account-2" codex -c 'cli_auth_credentials_store="file"'
```

Repeat for each account directory and sign in with the intended ChatGPT account. Treat the resulting `auth.json` as a secret. The Skills CLI still installs global Codex skills in `~/.agents/skills/`, regardless of `CODEX_HOME`.

See [Codex environment variables](https://learn.chatgpt.com/docs/config-file/environment-variables) and [authentication](https://learn.chatgpt.com/docs/auth).

### Claude Code

The `CLAUDE_CONFIG_DIR` environment variable changes the configuration directory, allowing separate Claude account logins and settings. Launch the client and sign in for each account directory.

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-account-2" claude
```

The Skills CLI follows the same variable and installs user skills into `$CLAUDE_CONFIG_DIR/skills/`. Run the install once for each folder. The `-y` flag skips confirmation prompts.

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-account-2" npx skills add paulocoutinhox/skills -g -a claude-code -s '*' -y
```

Use the same variable with `list`, `update` and `remove` to manage that folder.

```bash
CLAUDE_CONFIG_DIR="$HOME/.claude-account-2" npx skills update -g
```

Separate directories do not isolate two Claude Console sign-ins without API keys. See the [Claude Code authentication guide](https://code.claude.com/docs/en/authentication).

### Google Antigravity

Antigravity shares the local Google account session across its app, CLI and IDE integrations. There is no documented environment variable equivalent to `CODEX_HOME` or `CLAUDE_CONFIG_DIR` for separate Google account sessions. To switch accounts in the CLI, use `/logout` and sign in again. The Skills CLI uses the fixed global skills directory `~/.gemini/config/skills/`.

See [Google Antigravity authentication](https://antigravity.google/docs/install/).

## Update installed skills

Update the whole Paulo Skills collection at user scope. This runs the install command again. It
refreshes every installed copy and also installs skills added to the collection since the last
install. Back up any local edits to the installed copies first.

```bash
npx skills add paulocoutinhox/skills -g -a codex claude-code antigravity -s '*'
```

Update every skill the CLI manages at user scope, including skills from other collections.

```bash
npx skills update -g
```

Update only some skills by passing their names.

```bash
npx skills update code-review git -g
```

Use `-p` instead of `-g` for a project install, and run the install command without `-g` from the
project root. The CLI cannot filter updates by source. Use the install command to refresh only this
collection. Remove skills that are no longer in the collection yourself, by name.

## Remove installed skills

Remove the skills that came from this collection at user scope.

```bash
npx skills remove paulocoutinhox/skills -g
```

Leave out `-g` and run from the project root to remove a project install. To remove one skill, use
its installed name in place of `paulocoutinhox/skills`. [Skills CLI command reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
