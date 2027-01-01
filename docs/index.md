---
title: RepairBot for developers
---
# RepairBot for developers

RepairBot helps an AI assistant answer one kind of question well: "My appliance shows this code, what now?" It is a free MCP server. You need no key and no account.

```
https://repairbot.org/mcp
```

Transport: Streamable HTTP. All tools only read.

## What it can answer

| Question | Tool |
|---|---|
| My LG washer shows OE. What does it mean? | `repair_help` |
| Where is the maker's manual for this model? | `manual_lookup` |
| Who repairs washing machines near Brno? | `repair_nearby` |
| Was this brand recalled lately? | `recall_search` |
| What is the energy class of this fridge? | `energy_label` |

## Start here

- [Look up an error code with Python](error-code-python.md): one short script, no packages to install.
- [Show a repair answer safely](safe-answers.md): what must always stay in the answer.

To connect Claude, ChatGPT, Cursor or another assistant, follow the [steps in the repository](https://github.com/PROGU223/repairbot-mcp#connect).

## For people without an assistant

The same explanations are on the website: [error codes by brand](https://repairbot.org/codes/), in English, [German](https://repairbot.org/de/), Czech and Polish.

## Who runs it

RepairBot is a project of [ProductGuru](https://myproduct.guru/), run by CEA Product Guru s.r.o., Brno, Czech Republic. If you build software that checks products against recall notices, see [ProductGuru for developers](https://progu223.github.io/productguru-mcp/).

No appliance maker has made, approved or endorsed RepairBot.
