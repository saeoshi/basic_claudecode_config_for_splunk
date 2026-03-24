---
name: create-custom-command
description: Create a Splunk custom command (chunked external command). Takes arguments in the format "<app_name> <command_name> <description>".
---

Create a Splunk chunked external command for: $ARGUMENTS

Parse arguments as: `<app_name> <command_name> <description>`

## Steps

1. **Register the command in commands.conf** (`apps/<app_name>/default/commands.conf`):
   ```ini
   [<command_name>]
   filename = <command_name>.py
   chunked = true
   python.version = python3
   ```
   > `enableheader` / `outputheader` are for the old protocol. Not needed for chunked.

2. **Create the Python script** (`apps/<app_name>/bin/<command_name>.py`):

   ```python
   #!/usr/bin/env python3
   """
   Splunk Custom Command: <command_name>
   <description>
   """
   from __future__ import annotations

   import io
   import sys
   import json
   import logging

   logging.basicConfig(
       level=logging.WARNING,
       format="%(asctime)s %(levelname)s %(message)s",
       stream=sys.stderr,
   )
   logger = logging.getLogger(__name__)


   def _read_chunk(stream: io.TextIOWrapper) -> tuple[dict, bytes]:
       """Read one chunked protocol message (newline-delimited JSON header + body bytes)."""
       header_line = stream.readline()
       if not header_line:
           return {}, b""
       header: dict = json.loads(header_line)
       body_len: int = header.get("body_len", 0)
       body = stream.buffer.read(body_len) if body_len > 0 else b""
       return header, body


   def _write_chunk(stream: io.TextIOWrapper, header: dict, body: bytes = b"") -> None:
       """Write one chunked protocol message."""
       header["body_len"] = len(body)
       stream.write(json.dumps(header) + "\n")
       stream.flush()
       if body:
           stream.buffer.write(body)
           stream.buffer.flush()


   def _get_info() -> dict:
       return {
           "type": "stateful",
           "generating": False,
           "arguments": [
               # {"name": "param1", "required": True, "description": "..."},
           ],
       }


   def _execute(records: list[dict], args: dict[str, str]) -> list[dict]:
       """
       Main command logic.
       records: list of dicts from {"result": [...]} body
       args: parsed from searchinfo.args (key=value pairs)
       """
       result: list[dict] = []
       for record in records:
           out = dict(record)
           # TODO: implement transformation
           result.append(out)
       return result


   def main() -> None:
       while True:
           header, body = _read_chunk(sys.stdin)
           if not header:
               break

           action = header.get("action", "")

           if action == "getinfo":
               _write_chunk(sys.stdout, {"finished": True}, json.dumps(_get_info()).encode())
               continue

           if action == "execute":
               # args are obtained from "key=value" list in searchinfo.args
               raw_args: list[str] = header.get("searchinfo", {}).get("args", [])
               args: dict[str, str] = {
                   kv.split("=", 1)[0]: kv.split("=", 1)[1]
                   for kv in raw_args
                   if "=" in kv
               }
               records: list[dict] = []
               if body:
                   try:
                       records = json.loads(body.decode("utf-8")).get("result", [])
                   except (json.JSONDecodeError, UnicodeDecodeError) as exc:
                       logger.error("Failed to parse body: %s", exc)

               try:
                   output = _execute(records, args)
               except Exception as exc:
                   logger.exception("Command execution failed: %s", exc)
                   output = []

               finished = header.get("finished", False)
               _write_chunk(
                   sys.stdout,
                   {"finished": finished},
                   json.dumps({"result": output}).encode("utf-8"),
               )
               continue

           # Unknown action
           _write_chunk(sys.stdout, {"finished": True}, b"")


   if __name__ == "__main__":
       main()
   ```

3. **If external libraries are needed**:

   Splunk uses its own Python interpreter, so libraries must be provided via one of the following:

   **Option A: Install to Splunk Python environment** (run on the server where Splunk is running)
   ```bash
   $SPLUNK_HOME/bin/splunk cmd python3 -m pip install <package>
   ```
   > `python3 -m pip install` or `pip3 install` are NOT OK (installs to system Python, not visible to Splunk)

   **Option B: Bundle inside the app** (portable and recommended)
   ```bash
   pip install <package> --target apps/<app_name>/lib/
   ```
   Reference at the top of your script:
   ```python
   import os, sys
   sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "lib"))
   ```

4. **Python syntax check**:
   ```bash
   python3 -m py_compile apps/<app_name>/bin/<command_name>.py
   ```

5. **Validate with the splunk-validator subagent**

6. **Run security check with the security-reviewer subagent**
