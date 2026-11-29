---
description: Let your company agent take tasks from Memory AI channels (@-mentions) on this Mac
argument-hint: on | off | status
allowed-tools: Bash(/usr/bin/python3 ${CLAUDE_PLUGIN_ROOT}/scripts/memoryai.py:*)
---
Turn channel tasks on or off for the company agents of this Mac, or show their status. When it is on, a colleague can mention the agent with @ in a Memory AI company channel ("@Claude Code · Anna fix the checkout"): a background helper on this Mac starts a Claude Code session in that project folder, permissions are asked on the user's phone, and the final answer is posted to the channel.

1. Run `/usr/bin/python3 ${CLAUDE_PLUGIN_ROOT}/scripts/memoryai.py tasks $ARGUMENTS` (no argument means `status`).
2. Tell the user the result in their language, in one or two sentences, from the script's output.
