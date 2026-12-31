---
name: instruction-hygiene
description: Write, edit, shorten, audit, or place agent instructions in SOUL.md, AGENTS.md, skills, prompts, policies, and other standing instructions. Load it before you write or change any of that text, even one line the user dictated, and check the saved text against it before you report the change. Also use when deciding what to keep, rewrite, move, or cut.
---

# Instruction hygiene

## When you write or change an instruction

1. Write what to do. When the user asks for "X, not Y", Y is what they want gone: write X and remove Y, name included. "Answer in English, not Portuguese" becomes "Answer in English".
2. After saving, open the file and read the section you changed, old lines included. Imagine each line deleted: if an agent would still act the same, delete it. A ban on the alternatives to a stated choice goes this way.
3. Keep a ban or limit when an agent following the other lines could still do the harm, such as "read the production database, change nothing in it".

## When you audit instructions

1. Define the task, who uses the instructions, and how they start the task. Trace the sources each entry point loads, including applicable parent files, imports, prompts, and skill triggers. Note their authority and any required placement.
2. For every instruction, answer:
   - If we delete this, will we actually miss it in practice, or does keeping it mainly add friction, waits, or defensive bureaucracy? Default to deleting unless it prevents a concrete, recurring failure that outweighs its cost.
   - If it forbids something, what concrete in-scope error does it prevent?
   - Where will the intended audience find it when it applies?
   - Which other loaded source, if any, already covers the same behavior with the needed scope and authority?
   - What action or decision can you observe changing because of it?
3. Prefer direct actions with clear conditions. Keep explicit prohibitions when they prevent an in-scope error that the direct action leaves possible. Cut irrelevant warnings, history, and repeated explanations. Quote each proposed cut with its file and line, explain why it can go, and cite the retained source for a duplicate. If a warning seems irrelevant, check its full audience and scope before proposing to remove it.
   Do not copy a list of what exists now, such as checks, options, or files, into the instructions. Teach the agent how to list it, with the command or path to open, and give one or two items as examples. This applies even when the list is partial, accurate, or a table. Keep lists that grant permissions or set limits, and facts the agent cannot look up.
   Keep shared entry points focused on what applies to every task; only when rules for different apps, repos, or workflows grow enough to bloat or distract unrelated tasks, move those target-specific details into one separate file per target and point to them from the entry point.
4. Preserve authority, safety limits, and permissions. Respect explicit placement. Before moving a rule, check that all affected entry points still load it when needed, with the required authority. If you cannot verify that, keep the rule in place. Ask the rule owner before changing duties, authority, or permissions.
5. Run the same ordinary and risky scenarios before and after an edit. Keep the task context, model, and tools fixed where applicable. Use inert examples for actions that require approval or protection. Include an irrelevant prohibition to cut and a necessary one to retain. Compare the expected and observed actions, decisions, and rule discovery. Report any behavior that you could not verify.

Apply this audit to the skill itself when you revise it.
