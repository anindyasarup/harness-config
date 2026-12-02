---
name: memo
description: Find, add, update or delete my reminders, to-dos, admin and weekly recurring work in Memos.
disable-model-invocation: true
---

# Memo

Memos runs locally and holds my reminders, to-dos, admin work and weekly
recurring work. Reach it only through the Memos MCP server's tools. When none
are loaded, stop and tell me the Memos MCP server isn't connected.

## Steps

1. **Find.** Search by path tag, stacked with a flat tag when that narrows it.
   For a lookup, this step ends the run: reply with the matches.
2. **Delete.** For a deletion, confirm the found memo with me unless it's
   under `#agent/`, then delete it and reply with what was deleted. This step
   ends the run.
3. **Tag.** List the tags Memos already has and choose the memo's tags from
   them, following [Tags](#tags). Done when every tag is chosen and each new
   one is named for the reply.
4. **Match.** Search the path tag for a memo with the same content. A match is
   updated in place; the run creates a memo only when nothing matches.
5. **Write.** Draft the memo text, then run its prose through the `humanizer`
   skill. Tags, checkboxes and the `due` line stay as written.
6. **Save** the memo as private.
7. **Reply** with the memo, its tags and any new tags.

## Tags

- Every memo has exactly one path tag shaped `area/project/topic`, topic
  optional: `#work/a1626-01/duty-designator`, `#personal/harness-config/mcp`.
- Everything else is a flat tag: a type such as `#idea` or `#question`, a
  state such as `#backlog` or `#active`, a cadence such as `#weekly`.
- Tags are lowercase kebab-case.
- The vocabulary is open and lives in Memos. Reuse the closest existing tag;
  create one when none fits.
- A filter on a parent path matches its children, so a cross-cutting view
  stacks the full path with a flat tag: `#work/a1626-01` + `#question`.

## Memo content

- To-dos are checkbox lists. A finished memo is archived.
- A recurring memo is a checkbox list that is unticked and reused each cycle.
- Due dates go in the text as `due YYYY-MM-DD`.

## Ownership

- My memos change when I ask. Deleting one needs my explicit go-ahead for that
  memo.
- Agent memos live under `#agent/<repo>/<topic>`, where an agent tracks things
  for itself. Agents create, update, archive and delete them freely.
