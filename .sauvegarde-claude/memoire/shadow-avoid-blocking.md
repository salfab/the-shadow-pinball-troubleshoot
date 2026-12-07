---
name: shadow-avoid-blocking
description: "The user reads long \"Running a command\" waits as being stuck. Answer in text first, then do housekeeping; avoid commands outside the repo and image sends that are not needed"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 67a0b140-c89f-4ca5-be8f-b924fa2c867f
  modified: 2026-11-06T18:36:33.485Z
---

On 2026-11-06 the user said « je crois que tu as souvent des soucis avec les images, et ça bloque », then « tu restes souvent bloqué sur Running a command : il faut qu'on évite ça ».

What stalled on 2026-11-05/06:
- a SendUserFile of a schematic;
- a Bash command that read Claude Code settings outside the repo (`~/.claude`);
- image annotation and crop reads.

The user rejected or interrupted each of these after a long wait. Whether a permission prompt or slowness caused it was not confirmed. Bash and python edits of repo files ran fine.

**Why:** the user works at the bench, often from another device. A silent wait looks like a hang, so the user interrupts. When the answer came after the tools, it was lost with the interruption.

**How to apply:**
- Write the answer as text BEFORE any tool call: the verdict, then the next single manipulation.
- Then update the journal and shopping list in one repo-local command at the end.
- Run no commands outside the project folder unless the user asks.
- Send images only when they truly help locate something, after the text, in one attempt. Otherwise describe the location with landmarks.
  - This refines the image rule in [[shadow-diagnostic-method]].
- If a tool may wait for approval, say so in the text first.
