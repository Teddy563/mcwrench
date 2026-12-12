---
name: learn-minecraft-ops
description: >-
  Turns what actually tripped you up during a live Minecraft server session into
  durable, verified notes so the next session skips the rediscovery. Use at the
  end of any server ops session, and whenever the user asks "note what you
  struggled with", "did you run into issues", "capture the gotchas", "learn from
  this session", "write down the lessons", or why a task took so long. Also use
  the moment a command fails and a second approach works: panel console verbs,
  plugin delete/reset commands, player-data locations, reload behaviour, silent
  no-ops. Appends a friction log beside the server tree, dedupes existing notes,
  records the exact command and evidence, and keeps secrets out.
argument-hint: "[lessons-file-or-repo]"
allowed-tools: Bash, Read, Write, Edit, Grep
license: MIT
---

# Learn Minecraft Ops

Every hard-won operational fact dies with the session unless it is written where the next
session looks. This skill collects the session's **friction** — anything that took more than
one attempt, a wrong turn, a guessed path, or a read of source to find out — verifies it, and
appends it to the project's lessons file.

The output is not a diary. A lesson is a fact the next agent would otherwise rediscover the
slow way.

## When to run

- End of a session that touched a live server: panel console, plugin data reset, file edits, permissions.
- The moment a command fails and a different one succeeds — record it then, while the error text is still in context.
- On request: "what did you struggle with", "note the issues", "learn from this".

## Procedure

1. **Harvest the friction.** Walk the session and list every point where the first approach
   did not work: wrong command, wrong argument shape, wrong path, wrong store (file vs
   database vs cache), tool failure, silent no-op, success message that hid a miss. Keep the
   exact error text.
2. **Verify before writing.** Record only what you saw work in this session or read in the
   plugin/server source. Drop inferred facts — a wrong lesson costs more than a missing one.
3. **Locate the lessons file.** First that fits:
   - the path the user gave;
   - the project's existing lessons doc (`LESSONS.md`, `sab-lessons.md`, `docs/lessons.md`,
     or a "Lessons" section in its ops doc);
   - otherwise create `LESSONS.md` at the repo root beside the server tree.
   Live-only work with no repo: ask for the destination.
4. **Dedupe.** Grep for the tool, command, and symptom. Leave a correct existing entry; correct
   a stale one in place — one source of truth.
5. **Append one entry per distinct friction**, newest last, in the format below.
6. **Link it.** Add the lessons file to the repo's docs index (README table, `AGENTS.md` pointer)
   if it is not already reachable. A file nobody links to is not a lesson.
7. **Promote cross-server lessons.** If the fact is true for any server, offer the matching
   mcwrench skill reference one line plus this entry as the citation.

## Entry format

```markdown
## 2026-12-12 — `lp user <name> delete` is not a command in LuckPerms 5.5

- Symptom: `[LP] Command not recognised.`
- Cause: v5 removed the subcommand; the record-clear verb is `clear`.
- Fix: `lp user <name> clear`, then `lp user <name> info` to confirm 0 nodes and primary `default`.
- Evidence: console output on `SAB_Skyblock01`; the subcommand list printed by `lp user`.
- Scope: LuckPerms 5.5.59, Paper 26.2.
```

Five lines is the target. Add only when they carry new information:
`- Gotcha:` a behaviour that will bite again; `- Why it cost time:` one line;
`- Source:` `file:line` when the answer came from source.

## Rules

- **Observed beats remembered.** Quote the failing line and the command that worked.
- **One fact per entry.** Two fixes in one paragraph cannot be found by grep.
- **Say which store.** File, SQLite, MySQL table, in-memory cache, or panel config — that is the part that costs the time.
- **Secrets stay out.** Name the key and the file; never the value.
- **Short enough to scan.** A lesson that needs a paragraph is a doc, not a lesson.

## Done means

- Every failed-first approach in the session has an entry, or is named as a one-off with a reason.
- Every entry has symptom, cause, exact fix, evidence, scope.
- No duplicate and no stale entry left behind.
- The lessons file is linked from the repo docs index.
- Cross-server facts have been offered to the matching skill reference.
