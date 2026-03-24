# Splunk App Development Environment

A Claude Code workspace for developing Splunk apps, custom commands, and dashboards.

## Features

- **App scaffolding** — generate a complete Splunk app directory structure
- **Custom commands** — build chunked external commands with proper protocol implementation
- **Dashboards** — create Dashboard Studio (JSON) dashboards
- **Automated validation** — subagents run structural and security checks after every change
- **Guard rails** — hooks detect prohibited permission scopes and hard-coded credentials on every file save

## Quick Start

```bash
# Create a new Splunk app
/create-splunk-app my_app

# Add a custom command to an existing app
/create-custom-command my_app my_command "Transforms search results by ..."

# Add a dashboard to an existing app
/create-dashboard my_app overview_dashboard "Overview of key metrics"
```

## Project Structure

```
splunk_claudecode/
├── apps/                        # Splunk apps (one subdirectory per app)
│   └── <app_name>/
│       ├── bin/                 # Python custom commands
│       ├── default/             # Configuration and dashboards
│       │   ├── app.conf
│       │   ├── commands.conf
│       │   └── data/ui/views/
│       ├── lookups/
│       └── metadata/
│           └── default.meta
├── .claude/
│   ├── agents/                  # Subagents (validator, security reviewer)
│   ├── rules/                   # Coding, security, naming, and permission rules
│   ├── skills/                  # Slash commands (/create-splunk-app, etc.)
│   └── settings.json            # MCP servers and hooks
├── CLAUDE.md                    # Project instructions for Claude Code
└── .gitignore
```

## Rules & Standards

| Rule file | Topic |
|-----------|-------|
| `.claude/rules/splunk-permissions.md` | App-scoped permissions, forbidden `sharing`/`export` values |
| `.claude/rules/coding.md` | Python standards, chunked protocol implementation |
| `.claude/rules/security.md` | Secrets, input validation, REST API safety |
| `.claude/rules/naming.md` | App ID and display name conventions |

## Key Constraints

- **Permission scope**: Always `export = none` in `metadata/default.meta`. Never use `sharing = global/system`.
- **Chunked protocol only**: Custom commands must use the chunked stdin/stdout protocol. `splunk.Intersplunk` is prohibited.
- **No hard-coded secrets**: Use Splunk's credential store or environment variables.
- **Python 3 only**: Type annotations required. `Any` type is prohibited.
- **Library installation**: Use `$SPLUNK_HOME/bin/splunk cmd python3 -m pip install` or bundle under `apps/<app>/lib/`.

## Automated Checks

Two subagents run automatically after app creation or modification:

- **splunk-validator** — checks app structure, conf files, and Python syntax
- **security-reviewer** — checks for credential leaks, injection risks, and permission issues

Hooks in `.claude/settings.json` also run on every file save to catch permission and credential issues immediately.

## Setup

### Requirements

- Claude Code CLI
- Node.js (for Context7 MCP server via `npx`)
- Python 3.x

### Context7 MCP

The workspace uses [Context7](https://github.com/upstash/context7) to fetch up-to-date library documentation. It starts automatically via the settings in `.claude/settings.json`.

### Local Settings

Machine-specific permissions are stored in `.claude/settings.local.json`, which is excluded from version control. Copy and adjust as needed:

```bash
cp .claude/settings.local.json.example .claude/settings.local.json
```
