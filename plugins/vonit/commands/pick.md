---
description: Your threads with Claude Code and Codex on this computer - /vonit:pick lists this folder's, /vonit:pick all every folder's, /vonit:pick <words> searches, /vonit:pick <number> opens one
allowed-tools: Bash(vonit-connector thread pick:*)
---

Vonit's prompt hook answers /vonit:pick before you are asked, with no model.
You are reading this only if that hook is not installed.

Do not run anything. Tell the person, in one line, to update the Vonit plugin
(or connect this computer: Windows `irm https://vonit.io/connect.ps1 | iex`,
Mac or Linux `curl -fsSL https://vonit.io/connect.sh | sh`), and that in a
terminal `vonit-connector thread pick` lists and opens their threads.
