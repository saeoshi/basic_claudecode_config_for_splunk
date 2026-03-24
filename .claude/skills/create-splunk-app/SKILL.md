---
name: create-splunk-app
description: Create a Splunk app scaffold. Takes the app name as an argument.
---

Create a new Splunk app with the proper structure for: $ARGUMENTS

## Steps

1. **Determine app name and directory**
   - App name: `$ARGUMENTS` (convert spaces to underscores)
   - Target directory: `apps/<app_name>/`

2. **Create directory structure**
   ```
   apps/<app_name>/
   ├── appserver/static/
   ├── bin/
   ├── default/
   │   ├── app.conf
   │   ├── commands.conf (if custom commands exist)
   │   └── data/ui/
   │       ├── nav/default.xml
   │       └── views/
   ├── lookups/
   ├── metadata/
   │   └── default.meta
   └── README
   ```

3. **Create required files**

   **metadata/default.meta** (restrict permission scope to app):
   ```ini
   []
   access = read : [ * ], write : [ admin ]
   export = none
   ```

   **default/app.conf**:
   ```ini
   [launcher]
   author=<author>
   description=<description>
   version=1.0.0

   [id]
   name=<app_name>
   version=1.0.0
   build=1

   [ui]
   is_visible=true
   label=<Display Name>

   [package]
   id=<app_name>
   check_for_updates=false
   ```

   **default/data/ui/nav/default.xml**:
   ```xml
   <nav search_view="search">
     <view name="search" default="true"/>
   </nav>
   ```

4. **Create `.gitignore`**
   ```
   local/
   metadata/local.meta
   *.pyc
   __pycache__/
   .DS_Store
   ```

5. **Validate app structure with the splunk-validator subagent**

6. **Run security check with the security-reviewer subagent**
