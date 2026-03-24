# Security Rules

## Secrets & Credentials
- Hard-coding passwords, tokens, and API keys is prohibited
- Use Splunk's credential store: `splunk.Intersplunk` + `storage/passwords`
- Do not write passwords in plain text in `.conf` files
- Always add the `local/` directory to `.gitignore`

## Input Validation (Custom Commands)
- Always validate and sanitize user input
- SPL injection prevention: do not embed external input directly into SPL
- When executing shell commands, use `shell=False` with `subprocess`

```python
# NOT OK
import subprocess
subprocess.run(f"command {user_input}", shell=True)

# OK
import subprocess
subprocess.run(["command", user_input], shell=False)
```

## Splunk REST API
- Always use an authentication token for requests to `/services/` endpoints
- Use `verify=True` for SSL connections (do not disable self-signed certificate verification)
- Do not output session tokens to logs

## File Operations
- Do not access parent directories (`../../`) from scripts under `bin/`
- Validate user-specified file paths with `os.path.abspath()` + whitelist check

## Dashboard Security
- Only use fixed values for external URLs in `<link>` tags (no dynamic generation from user input)
- XSS prevention: do not directly render user input in `<html>` panels
