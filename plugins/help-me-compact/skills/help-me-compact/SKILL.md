---
name: help-me-compact
description: Ask whether now is a good moment to /compact (or /clear) the session, and get a ready-made compact instruction.
disable-model-invocation: true
---

Judge whether this is a good **seam** to compact: a point where the session's working state can be summarized without losing anything the next steps need. The user watches context size; judge only the state of the work.

- **Task state**: a seam sits between tasks or after a finished, verified step. Mid-edit, mid-debug, or with a hypothesis still being tested, the details in context are live, so it is a poor seam.
- **Fragile detail**: exact error text, decisions not yet written down, a plan the user hasn't confirmed, or file and line locations being worked on would be blurred by a summary.
- **Relevance**: if the work is done and nothing in the session bears on what comes next, a fresh start beats a summary.

Give one verdict with a one-sentence reason:

- **Compact now**, followed by the compact instruction below.
- **Finish X first, then compact**: name the concrete point (e.g. "after the failing test passes"). Include the compact instruction only if X is small.
- **Better not compact now**: name when compacting would become advisable if you can tell; otherwise just say not now.
- **Clear instead**: the session holds nothing the next task needs, so `/clear` beats `/compact`.

**Compact instruction**: a single code block holding `/compact <instructions>`, ready to paste. Write the instructions so the post-compact session can resume the work efficiently: the goal, what is done, what is next, decisions and their reasons, open questions, and the exact files, commands, or error text still in play. Leave out everything finished and irrelevant.

Keep the whole answer short. The user runs the command themselves.
