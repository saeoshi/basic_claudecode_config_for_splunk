# Splunk App Development

## Project Overview
Working environment for Splunk app, custom command, and dashboard development.

## App Directory Structure
```
apps/<app_name>/
├── appserver/static/        # JS/CSS assets
├── bin/                     # Python custom commands
├── default/
│   ├── app.conf             # App metadata
│   ├── commands.conf        # Custom command definitions
│   ├── props.conf
│   ├── transforms.conf
│   └── data/ui/
│       ├── nav/default.xml
│       └── views/           # Dashboards (SimpleXML or JSON)
├── lookups/
├── metadata/
│   ├── default.meta         # MUST scope to app, never global
│   └── local.meta
└── README
```

## Critical Rules
@.claude/rules/splunk-permissions.md
@.claude/rules/coding.md
@.claude/rules/security.md
@.claude/rules/naming.md

## Build & Verification Commands
- Python syntax check: `python3 -m py_compile <file>`
- Splunk conf lint: `btool check` (if Splunk CLI available)
- Custom command test: `python3 bin/<command>.py __GETINFO__`

## Context & Library Lookup
- Always use Context7 MCP to retrieve the latest library/API information
