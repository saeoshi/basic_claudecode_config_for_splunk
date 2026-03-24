# Splunk Permission Scoping Rules

## CRITICAL: App-Scoped Permissions Only

### metadata/default.meta
Always use the format below. Never use `export = system` or `export = global`:

```ini
# metadata/default.meta
[]
access = read : [ * ], write : [ admin ]
export = none

[views]
access = read : [ * ], write : [ admin ]
export = none

[lookups]
access = read : [ * ], write : [ admin ]
export = none
```

### .conf Files (transforms.conf, props.conf, etc.)
- `sharing = global` is prohibited — affects other apps
- `sharing = system` is prohibited — affects the entire system
- Only `sharing = app` is allowed (default value, no need to specify explicitly)
- `export = system` is prohibited

### commands.conf
```ini
[<command_name>]
filename = <command>.py
chunked = true          # Required: use chunked protocol
python.version = python3
```

### app.conf
```ini
[id]
name = <app_name>       # Use a unique name that does not conflict with other apps

[package]
id = <app_name>
check_for_updates = false
```

## Why This Matters
- `sharing = global` makes lookups in transforms.conf etc. accessible from all apps, causing name conflicts and unexpected overwrites
- `export = system` leaves settings in other apps even after Splunk restarts
- Keeping app-specific settings within the app is fundamental for maintainability and safety
