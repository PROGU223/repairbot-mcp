<img src="assets/logo.svg" alt="RepairBot logo" width="96">

# RepairBot MCP

RepairBot by [ProductGuru](https://myproduct.guru) is a read-only MCP server for broken household appliances. It lets an AI assistant look up an error code, find the maker's manual, find a repair shop and check official recall notices. Website: https://repairbot.org

**Endpoint:** `https://repairbot.org/mcp` (Streamable HTTP, no key, no account)

This server is hosted by ProductGuru. **The server code is not open source.** This repository holds only the documentation, a skill and the configuration needed to connect.

## RepairBot or ProductGuru?

Two servers for two moments. Use **RepairBot** when an appliance is broken: codes, symptoms, manuals, repair shops. Use [ProductGuru](https://github.com/PROGU223/productguru-mcp) when you have a barcode and want to know what the product is and whether it was recalled.

## Tools

| Tool | What it does |
|---|---|
| `repair_help` | Meaning of an appliance error code, safe checks and when to call a technician. With no code, a how-to page for the symptom (English, German, Czech, Polish). |
| `manual_lookup` | The maker's own manual or support page, by brand and model code; give a country code for that country's page where known. Links only. |
| `repair_nearby` | Repair shops near a town or postcode in the 27 EU countries (OpenStreetMap and ADEME data). |
| `recall_search` | Official recall notices by brand, category, issuing country or date. |
| `energy_label` | EU energy label data for a brand and model code, from a copy of the European Commission's EPREL register, with a link to the official page. |

All five only read. An unknown code is reported as unknown.

## Limits and safety

- Error code explanations are AI-assisted from makers' public manuals and support pages. A meaning can differ between models. Check your own manual.
- RepairBot is not made, approved or endorsed by any appliance maker. Brand names belong to their owners.
- Never bypass, bridge or reset a safety part and never remove a casing panel. Gas and mains-electrical faults need a qualified technician.
- An empty recall result is not a safety guarantee. Coverage follows what each authority published.
- Energy label values are the supplier's own entries in the EU register. The label on the product and the official EPREL page decide.
- Repair shop entries are not endorsements.
- Fair use: up to 20 lookups a minute (then a short pause) and 200 a day per client on this server.

## Example answers

Real answers from the server, shortened (`...`). Results change as the data changes.

**"My LG washer shows OE."** `repair_help {"brand":"LG","error_code":"OE","appliance":"washer"}`

```json
{"error_codes": [{"brand": "LG", "appliance": "washer", "code": "OE",
  "meaning": "The washer is not draining, or draining too slowly",
  "safety_warning": "Stop if it smells of burning or you feel an electric shock or tingle. ... With this code there is usually water still standing in the drum, and after a hot wash it can scald: let it cool first. ...",
  "safe_checks": ["Check that the drain hose is not kinked, pinched or clogged.",
    "Check that the end of the drain hose is not placed too high.", "..."],
  "call_technician_when": ["Contact service if the code returns after the hose and filter are clear."],
  "url": "https://repairbot.org/lg/washer/oe/?utm_source=repairbot_mcp&utm_medium=repair_help",
  "basis": "AI-extracted from appliance manuals; ... not checked by a person. Your model may differ."}, "..."]}
```

`safe_checks` is left empty on purpose for codes where the answer is "close the tap" or "call a technician" (leak protection, gas, microwaves). Always show `safety_warning` first.

**"Washing machine not draining, no code."** `repair_help {"appliance":"washing machine","problem":"not draining"}`

```json
{"message": "A RepairBot how-to page covers this symptom. Follow the maker's manual and never bypass safety parts.",
 "url": "https://repairbot.org/fix/washing-machine/not-draining/?utm_source=repairbot_mcp&utm_medium=repair_help",
 "find_repairer": "Use repair_nearby with a city."}
```

**"Where is the manual for my De'Longhi ECAM22.110.B?"** `manual_lookup {"brand":"De'Longhi","model":"ECAM22.110.B"}`

```json
{"status": "exact", "brand": "De'Longhi", "model": "ECAM22.110.B",
 "where_printed": "the rating label on the base, rear, or behind the water tank",
 "official_model_page": "https://www.delonghi.com/en-ie/s/ECAM22.110.B",
 "note": "Links open the manufacturer's own pages; ProductGuru hosts no manuals. Check the code on your rating plate.", "...": "..."}
```

Links returned by the server carry `utm_source=repairbot_mcp` so that visits from assistants can be counted.

## Connect

Menu names change; follow the vendor's page if yours differs.

### Claude ([vendor docs](https://claude.com/docs/connectors/custom/remote-mcp))
Free, Pro, Max: open [Connectors](https://claude.ai/customize/connectors), **Add**, **Add custom connector**, enter `https://repairbot.org/mcp`, choose no sign-in, **Add**. On Team and Enterprise an Owner adds it under Organization settings, Connectors.

### ChatGPT ([vendor docs](https://developers.openai.com/api/docs/guides/developer-mode))
Open [chatgpt.com/plugins](https://chatgpt.com/plugins), select **+**, **Add custom MCP server**, enter a name and the server URL, no authentication, accept the risk notice, **Create as a plugin**, then install it. This is a developer mode feature; availability depends on your plan and workspace settings.

### Le Chat ([vendor docs](https://docs.mistral.ai/le-chat/knowledge-integrations/connectors/mcp-connectors))
Administrator only (on Free, Pro and Max that is the account owner). **Connectors**, **+ Add Connector**, **Custom MCP Connector**; name `RepairBot` (no spaces), server URL `https://repairbot.org/mcp`, **Connect**.

### Cursor ([vendor docs](https://cursor.com/docs/mcp))
In `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{"mcpServers": {"repairbot": {"url": "https://repairbot.org/mcp"}}}
```

### VS Code ([vendor docs](https://code.visualstudio.com/docs/agents/reference/mcp-configuration))
Run **MCP: Add Server** from the Command Palette and choose HTTP, or add to `.mcp.json` in the workspace:

```json
{"mcpServers": {"repairbot": {"type": "http", "url": "https://repairbot.org/mcp", "tools": ["*"]}}}
```

### Claude Code
As a plugin (server and a safety-first skill):

```
/plugin marketplace add PROGU223/repairbot-mcp
/plugin install repairbot@repairbot
```

Or only the server: `claude mcp add --transport http repairbot https://repairbot.org/mcp`

### Gemini CLI
`gemini extensions install https://github.com/PROGU223/repairbot-mcp`

### Cline
See [`llms-install.md`](llms-install.md).

## Privacy

The tools take what the assistant sends: a brand, code, model, symptom or place. No account is needed. Repair shop coordinates are rounded to about 1 km before use. The server keeps a technical call log (hashed client id, tool name, outcome, timing) without the text you asked, next to ordinary web server logs. Privacy policy: https://myproduct.guru/privacy

## Licence

The text and configuration files in this repository are under the MIT licence (see `LICENSE`). The licence does not cover the hosted service, its data, the server code, or the RepairBot name and logo.
