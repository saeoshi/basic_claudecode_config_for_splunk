# Coding Standards

## Python (Custom Commands / Scripts)
- Use Python 3.x only. Python 2 syntax is prohibited
- Type annotations are required (`def func(arg: str) -> list[dict]:`)
- `Any` type is prohibited (same as the TypeScript `any` ban rule)
- Hard-coded values are prohibited. Read configuration from `app.conf` `[credentials]` or environment variables

### Chunked External Command Protocol
Always implement the chunked protocol for custom commands.

**Important:** `splunk.Intersplunk` is the old non-chunked method and must not be used. The chunked protocol communicates via newline-delimited JSON + binary body over stdin/stdout.

```python
import io, sys, json, logging

def _read_chunk(stream: io.TextIOWrapper) -> tuple[dict, bytes]:
    header_line = stream.readline()
    if not header_line:
        return {}, b""
    header: dict = json.loads(header_line)
    body_len: int = header.get("body_len", 0)
    body = stream.buffer.read(body_len) if body_len > 0 else b""
    return header, body

def _write_chunk(stream: io.TextIOWrapper, header: dict, body: bytes = b"") -> None:
    header["body_len"] = len(body)
    stream.write(json.dumps(header) + "\n")
    stream.flush()
    if body:
        stream.buffer.write(body)
        stream.buffer.flush()

def main() -> None:
    while True:
        header, body = _read_chunk(sys.stdin)
        if not header:
            break
        action = header.get("action", "")
        if action == "getinfo":
            info = {"type": "stateful", "generating": False, "arguments": []}
            _write_chunk(sys.stdout, {"finished": True}, json.dumps(info).encode())
            continue
        if action == "execute":
            # args are obtained from "key=value" list in searchinfo.args
            raw_args: list[str] = header.get("searchinfo", {}).get("args", [])
            args = {kv.split("=", 1)[0]: kv.split("=", 1)[1] for kv in raw_args if "=" in kv}
            records: list[dict] = json.loads(body.decode()).get("result", []) if body else []
            output = records  # TODO: implement
            finished = header.get("finished", False)
            _write_chunk(sys.stdout, {"finished": finished}, json.dumps({"result": output}).encode())
            continue
        _write_chunk(sys.stdout, {"finished": True}, b"")
```

**Body format:** Both input and output must be wrapped as `{"result": [...]}`. Do not use `Any` type.

### Installing External Libraries
Splunk uses its own Python interpreter, so libraries installed with the system `pip` are not visible to Splunk.
Always install to Splunk's Python environment:

```bash
$SPLUNK_HOME/bin/splunk cmd python3 -m pip install <package>
```

- `python3 -m pip install` or `pip3 install` are **NOT OK** (installs to system Python, not visible to Splunk)
- To bundle a library, place it under `apps/<app_name>/lib/` and reference it with `sys.path.insert(0, ...)` (portable and recommended)

## SimpleXML / Dashboard Studio
- Dashboard Studio (JSON format) is recommended (Splunk 8.2+)
- SimpleXML should only be used when compatibility with existing apps is required
- Control `<earliest>` / `<latest>` dynamically with tokens

## File Naming
- Python files: `snake_case.py`
- Dashboards: `snake_case.xml` or `snake_case.json`
- Lookups: `snake_case.csv` / `snake_case.kmz`
