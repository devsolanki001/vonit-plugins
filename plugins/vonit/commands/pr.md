---
description: How this change was made, on this branch's pull request - /vonit:pr shows it, /vonit:pr post posts it (through your own gh), /vonit:pr <number> for another thread
allowed-tools: Bash(vonit-connector thread pr:*)
---

Vonit's prompt hook answers /vonit:pr before you are asked, with no model.
You are reading this only if that hook is not installed or the Connector is
older.

Do not run anything. Tell the person, in one line, to update the Vonit plugin
and the Connector (Windows `irm https://vonit.io/connect.ps1 | iex`, Mac or
Linux `curl -fsSL https://vonit.io/connect.sh | sh`), and that in a terminal
`vonit-connector thread pr` shows it and `vonit-connector thread pr --post` posts it.
