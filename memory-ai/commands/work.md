---
description: Connect this project folder to your company in Memory AI (its sessions go to the company's Chats)
argument-hint: [your Memory AI email]
allowed-tools: Bash(/usr/bin/python3 ${CLAUDE_PLUGIN_ROOT}/scripts/memoryai.py:*)
---
Link this project folder to the user's company in Memory AI, so the Claude Code sessions in this folder show up in the company's Chats (and the rest of this Mac stays personal).

1. Run `/usr/bin/python3 ${CLAUDE_PLUGIN_ROOT}/scripts/memoryai.py connect work $ARGUMENTS`.
2. If it says an email is needed, ask the user for the email they sign in to Memory AI with and run step 1 again with it.
3. If the output has a `NUMBER:` line, tell the user that number in one short sentence, and that Memory AI on their phone now asks "Claude Code wants access to Memory AI": they open it, choose their company and pick that number. Do this before the next step.
4. Run `/usr/bin/python3 ${CLAUDE_PLUGIN_ROOT}/scripts/memoryai.py connect wait` with a 600000 ms timeout.
5. Tell the user the result in their language, in one or two sentences, from the script's output. Don't print the token or the config file. If the folder is now connected to a company, add one short sentence: colleagues can give the agent tasks with @ in a channel once they turn on `/memory-ai:tasks on`.
