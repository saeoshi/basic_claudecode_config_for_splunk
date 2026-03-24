---
name: create-dashboard
description: Create a Splunk Dashboard Studio (JSON format) dashboard. Takes arguments in the format "<app_name> <dashboard_name> <description>".
---

Create a Splunk Dashboard Studio dashboard for: $ARGUMENTS

Parse arguments as: `<app_name> <dashboard_name> <description>`

## Steps

1. **Create the dashboard file** (`apps/<app_name>/default/data/ui/views/<dashboard_name>.json`):

   Use Dashboard Studio (JSON) format:
   ```json
   {
     "visualizations": {},
     "dataSources": {},
     "inputs": {},
     "layout": {
       "type": "absolute",
       "options": {
         "display": "auto-scale"
       },
       "structure": [],
       "globalInputs": []
     },
     "title": "<Dashboard Title>",
     "description": "<description>",
     "defaults": {
       "dataSources": {
         "ds.search": {
           "options": {
             "queryParameters": {
               "earliest": "$earliest$",
               "latest": "$latest$"
             }
           }
         }
       }
     }
   }
   ```

2. **Add to navigation** (`apps/<app_name>/default/data/ui/nav/default.xml`):
   ```xml
   <nav search_view="search">
     <view name="<dashboard_name>"/>
     <view name="search" default="true"/>
   </nav>
   ```

3. **Add permissions to metadata/default.meta**:
   ```ini
   [views/<dashboard_name>]
   access = read : [ * ], write : [ admin ]
   export = none
   ```

4. **Design considerations**:
   - Always control time range with tokens (`$earliest$`, `$latest$`)
   - Define input filters in the `inputs` section
   - Define data sources in `dataSources` for reuse
   - Maintain `export = none` (do not allow references from other apps)

5. **Validate with the splunk-validator subagent**
