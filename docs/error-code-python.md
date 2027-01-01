---
title: Look up an appliance error code with Python
---
# Look up an appliance error code with Python

This script asks RepairBot what an error code means. It needs Python 3 and nothing else.

Save it as `error_code.py`:

```python
import json
import sys
import urllib.request

URL = "https://repairbot.org/mcp"
session = None


def call(method, params):
    global session
    headers = {
        "Content-Type": "application/json",
        "Accept": "application/json, text/event-stream",
        "User-Agent": "repairbot-example/1.0",
    }
    if session:
        headers["Mcp-Session-Id"] = session
    body = json.dumps({"jsonrpc": "2.0", "id": 1, "method": method, "params": params})
    request = urllib.request.Request(URL, body.encode(), headers)
    with urllib.request.urlopen(request, timeout=30) as r:
        session = r.headers.get("Mcp-Session-Id") or session
        text = r.read().decode()
    if "data: " in text:  # the answer can come as an event stream
        text = text.split("data: ", 1)[1].split("\n")[0]
    return json.loads(text)["result"]


call("initialize", {
    "protocolVersion": "2025-03-26",
    "capabilities": {},
    "clientInfo": {"name": "repairbot-example", "version": "1.0"},
})

brand, appliance, code = sys.argv[1:4]
result = call("tools/call", {
    "name": "repair_help",
    "arguments": {"brand": brand, "appliance": appliance, "error_code": code},
})
answer = json.loads(result["content"][0]["text"])

if not answer.get("error_codes"):
    print("RepairBot does not know this code. Check the maker's manual.")
items = answer.get("error_codes", [])
for warning in {i["safety_warning"] for i in items if i.get("safety_warning")}:
    print("WARNING:", warning)
for item in items:
    print()
    print("Meaning:", item["meaning"])
    for step in item.get("safe_checks", []):
        print(" -", step)
    if item.get("call_technician_when"):
        print("Call a technician:", " ".join(item["call_technician_when"]))
    print(item["url"])
```

Run it with the brand, the appliance and the code from the display:

```shell
python3 error_code.py LG washer OE
```

It prints the safety warnings first, then the meaning, the checks a person can do and a link to the page.

## If you use it in an app

- Stay under 20 lookups a minute and 200 a day.
- Write the code exactly as the display shows it. Some makers use `E18`, others `E:18`.
- Read [how to show a repair answer safely](safe-answers.md) before you publish anything.

[Back to the start](index.md)
