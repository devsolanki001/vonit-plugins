---
description: Your threads in Vonit, from every agent - the same words everywhere - vonit threads lists them, vonit threads <words> searches, vonit open <number> opens one here, vonit open <number> codex opens it in Codex (/vonit:threads works too)
allowed-tools: Bash(vonit-connector thread open:*)
---

Vonit's prompt hook answers /vonit:threads before you are asked, with no model.
You are reading this only if that hook is not installed or the Connector is
older.

Do not run anything. Tell the person, in one line, to update the Vonit plugin
and the Connector (Windows `irm https://vonit.io/connect.ps1 | iex`, Mac or
Linux `curl -fsSL https://vonit.io/connect.sh | sh`), and that in a terminal
`vonit threads` and `vonit open <number>` list and open their threads.
