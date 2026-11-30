# ssoft-ai marketplace

Plugins and skills for AI agents from the [ssoft-ai](https://github.com/ssoft-ai) projects,
listed in one place for Claude Code and Codex; another agent takes a plugin's skills from the
plugin's own repository.

## Plugins

| Plugin | What it gives | Repository |
|---|---|---|
| `sdlc` | software development life cycle skills after the industry standards, from the life cycle as a whole down to languages and tools | [ssoft-ai/sdlc](https://github.com/ssoft-ai/sdlc) |
| `skill-router` | a search over every installed skill source for the skills a request needs, including skills the session's skill list does not show | [ssoft-ai/skill-router](https://github.com/ssoft-ai/skill-router) |

| Plugin | Installed from |
|---|---|
| `sdlc` | the default branch of its repository |
| `skill-router` | its latest release tag |

## Installation in Claude Code

Add the marketplace once:

```sh
claude plugin marketplace add ssoft-ai/marketplace
```

Then install a plugin from it:

| Plugin | Command |
|---|---|
| `sdlc` | `claude plugin install sdlc@ssoft-ai` |
| `skill-router` | `claude plugin install skill-router@ssoft-ai` |

| Action | Command |
|---|---|
| refresh the list of plugins | `claude plugin marketplace update ssoft-ai` |
| update a plugin | `claude plugin update <plugin>` |
| remove a plugin | `claude plugin uninstall <plugin>` |

Auto-update is off for this marketplace until you turn it on, as
[Claude Code's documentation](https://code.claude.com/docs/en/discover-plugins#turn-auto-update-on-or-off-for-a-marketplace)
shows.

## Installation in Codex

Add the marketplace once:

```sh
codex plugin marketplace add ssoft-ai/marketplace
```

Then install a plugin from it:

| Plugin | Command |
|---|---|
| `sdlc` | `codex plugin add sdlc@ssoft-ai` |
| `skill-router` | `codex plugin add skill-router@ssoft-ai` |

## Licence

[MIT](LICENSE.md).
