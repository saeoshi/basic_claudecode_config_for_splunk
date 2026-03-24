# Splunk App Naming Rules

> Reference: https://dev.splunk.com/enterprise/docs/releaseapps/splunkbase/namingguidelines

## App Display Name (label / Splunkbase display name)

### Naming Pattern

```
[DEPRECATED|ARCHIVED] <Company|Brand|Author> [solution name] <App|Add-on|Connector> [for <3rd-party tech>]
```

### Rules

- **Must start with company name, brand name, or author name**
- Starting with `"Splunk"` is prohibited (except for official Splunk products)
  - NOT OK: `"Splunk Monitor App"` `"My App for Splunk"`
  - OK: `"Acme Network App"` `"Acme Add-on for Splunk Enterprise"` (only OK in description text)
- Must explicitly indicate type: one of `App` / `Add-on` / `Connector`
- When indicating integration with third-party technology: `[Brand] [tech] App for [3rd-party]`
  - Example: `"Hurricane Labs Add-on for Automox"`
- Prefix deprecated or archived apps with `DEPRECATED` or `ARCHIVED`
- **The `label` setting value must exactly match the Splunkbase display name** (in the `[launcher]` section of app.conf)

## App ID (folder name / app.conf `[id] name`)

- Allowed characters: **lowercase letters, numbers, and underscores** only
- Must start with a **letter**
- Spaces, hyphens, and uppercase letters are prohibited
- Must be a **unique name** that does not conflict with other apps
- Format: `snake_case`
  - OK: `my_network_app` `acme_add_on_for_aws`
  - NOT OK: `MyApp` `my-app` `splunk_app`

## app.conf Correspondence

```ini
[launcher]
author = YourCompany
description = Description text
version = 1.0.0

[id]
name = your_app_id          # App ID (must match folder name)
version = 1.0.0

[package]
id = your_app_id            # Same as App ID
check_for_updates = false

[ui]
label = YourCompany Solution App   # Must match Splunkbase display name
```

## Version Numbers

- Semantic versioning: `MAJOR.MINOR.PATCH` (e.g., `1.0.0`)
- Record the same version in both `[launcher]` and `[id]`

## Checklist

- [ ] App ID uses only lowercase letters and underscores
- [ ] `label` follows `<Brand> ... App/Add-on/Connector ...` format
- [ ] `label` matches the Splunkbase display name
- [ ] Name does not start with `"Splunk"`
- [ ] App ID does not conflict with other apps
- [ ] Version follows `MAJOR.MINOR.PATCH` format
