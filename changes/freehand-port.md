---
author: eduffd
---

pstack ships a skills-only FreeHand build: [`plugins/pstack/skills/poteto-mode/references/freehand-tools.md`](../plugins/pstack/skills/poteto-mode/references/freehand-tools.md) translates Claude Code tool names, skill invocation, subagent dispatch (fresh `freehand -p` headless children from `bash`, with the child's brief naming the skills it must read), and model dispatch (`freehand models`, `freehand --model <id> --effort <level> -p "<brief>"`), and names where FreeHand keeps sessions (`~/.freehand/sessions/<id>/`). Routing rides on the person's `~/.freehand/AGENTS.md` or an explicit ask for `poteto-mode`, because FreeHand ships no routing hook for an installed plugin to read. `npx open-pstack --only freehand` links each skills-only skill into `~/.freehand/skills/` (or `$FREEHAND_HOME/skills`), as the shared skills directory install does; nothing else is installed. Agent dispatch, real-model compliance, and full playbook compliance remain unverified.
