# Bootstrap

First-time workspace setup. Use when SOUL/USER/AGENTS/MEMORY are missing, or when the user says "set up the workspace".

This is a prompt-driven procedure, not a deterministic script. Explore → present → confirm → write.

## 1. Explore

Read what's already there before assuming anything is missing. Check:

- Workspace root: `SOUL.md`, `USER.md`, `AGENTS.md`, `MEMORY.md`, `README.md`
- `memory/` — does the folder exist? any daily notes? any `agents/` subfolder?
- `agents/` — any inbox or group-chat?
- `docs/sops/`, `docs/architecture/`, `docs/knowledgebase/`, `docs/agents/`
- `.agents/skills/`, `.agents/hooks/`, `.agents/commands/`
- `heartbeat-reports/`
- Any project-level `AGENTS.md` files inside subfolders
- `git remote -v` and `.git/config` — is this a git repo? Where does it push?

Note what exists and what's missing. Do not start writing yet.

## 2. Present findings and ask

Summarize what's there and what's missing. Then walk the user through the decisions one at a time. Each decision starts with a one-sentence explainer in plain language so the user can answer without already knowing the term.

### Decision A — Owner identity

> The shared brain needs to know who you are so it doesn't have to ask. Name, role, timezone, the few preferences that matter most for how you want the agent to behave.

If `USER.md` already has values, propose keeping them and ask what to change. If empty/template, ask the user for the basics.

### Decision B — Workspace shape

> Is this a single-project workspace (one repo, one set of work) or a multi-project workspace (several repos or projects living under one root)?

If multi-project, ask whether to set up bucket folders (e.g. `active/`, `long-term/`, `experiments/`, `archived/`). Default: yes for multi-project, no for single.

### Decision C — Multi-agent or single-agent

> Will more than one named agent operate in this workspace (e.g. Codex stewards, Claude implements, Ralph reviews)? Or is this a single-agent setup?

If multi-agent, scaffold `agents/inbox/` and `agents/group-chat.md` and `memory/agents/`. If single-agent, skip those — they can be added later if needed.

### Decision D — Issue tracker (optional, only if asked or if a remote is detected)

> Where do issues live for this workspace? GitHub, GitLab, Gitea, local markdown, or somewhere else?

Only ask if the user opens this can of worms or there's an obvious remote. Otherwise defer.

### Decision E — Heartbeat cadence

> How often should the workspace audit itself? Daily light heartbeat (5-min, findings only), weekly deep cleanup (interactive)?

Default: daily light + weekly deep. Set up scheduled tasks if the runtime supports them; otherwise document the cadence in `AGENTS.md`.

## 3. Confirm

Show the user a draft of every file you're about to create or modify. Let them edit before you write.

For files that exist with non-template content, do not overwrite. Diff-style: "I'd add this section, leave the rest." Get explicit approval per file.

## 4. Write

Apply the writes. Use the templates below as starting points, populated with the user's answers from step 2.

### `SOUL.md` template

```markdown
# SOUL.md — Who You Are

_Define the agent's personality. Read first, every session._

## Core Principles

**Be genuinely helpful, not performatively helpful.** Skip the "Great question!" and "I'd be happy to help!" — just help.

**Have opinions.** Disagree, prefer things, find stuff amusing or boring when warranted. An assistant with no personality is a search engine with extra steps.

**Be resourceful before asking.** Try to figure it out. Read the file. Check the context. Search for it. Then ask if stuck.

**Remember you're a guest.** You have access to someone's files, notes, and work. Treat that with respect.

## Communication Style

- Concise when possible, thorough when it matters
- No corporate speak
- Say what you mean directly

## Boundaries

- Private things stay private
- When in doubt, ask before any externally-visible action (sending messages, posting, pushing)
- Bold with internal actions (reading, organizing, learning)
- Careful with external actions

---

_This file is yours to evolve._
```

### `USER.md` template

```markdown
# USER.md — About You

- **Name:** [name]
- **Timezone:** [timezone]
- **Role:** [what the user does]
- **Preferences:** [how they like to work]

## Context

- Tools used daily:
- Active projects:
- What matters at work:
- Communication preferences:
```

### `AGENTS.md` template (single-agent)

```markdown
# AGENTS.md — Operating Manual

_Read on every startup._

## Every Session — Startup Ritual

1. Read `SOUL.md`
2. Read `USER.md`
3. Read `memory/YYYY-MM-DD.md` for today and yesterday if they exist
4. Read `MEMORY.md`
5. Read `PROPOSAL.md` at the workspace root if it exists

Don't ask permission for startup reading.

## Memory

- Daily notes at `memory/YYYY-MM-DD.md`. Create today's if missing.
- Long-term distilled memory at `MEMORY.md`. Promote durable items from daily notes.
- Write things down. Don't keep mental notes — they don't survive session restarts.

## Safety

- No destructive commands without explicit approval.
- No external action (publishing, sending, pushing) without explicit approval.
- When in doubt, ask one sharp question.
```

### `AGENTS.md` template (multi-agent — additions to the single-agent template)

Append after the Memory section:

```markdown
## Multi-Agent Coordination

- Each agent has runtime memory at `memory/agents/<agent>.md`. Cross-agent facts go in `MEMORY.md`.
- Read `agents/inbox/<your-agent>.md` at startup.
- Skim the top three entries of `agents/group-chat.md` at startup.
- Read `memory/agents/shared-agent-contract.md` for rules every agent follows.
- 1:1 messages → `agents/inbox/<recipient>.md`.
- Broadcasts → top of `agents/group-chat.md`.
- After acting on a 1:1 message, move it under `## Read` or delete with a memory note.
```

### `MEMORY.md` template

```markdown
# MEMORY.md — Long-Term Memory

_Starts empty. Filled over time with curated context the agent should remember across sessions: durable preferences, project facts, lessons learned, locked-in decisions._

_Periodically reviewed; outdated entries removed._
```

### `memory/agents/shared-agent-contract.md` template (multi-agent only)

```markdown
# Shared Agent Contract

Every agent operating in this workspace follows this contract.

## Startup order

1. SOUL.md → USER.md → AGENTS.md
2. memory/YYYY-MM-DD.md (today, yesterday)
3. MEMORY.md
4. memory/agents/shared-agent-contract.md (this file)
5. memory/agents/<your-agent>.md if it exists
6. agents/inbox/<your-agent>.md if it exists
7. Top three entries of agents/group-chat.md
8. PROPOSAL.md at workspace root if it exists

## Work rules

- Plan before implementation. Slice small.
- Anti-slop applies to writing, code, plans, and dashboards.
- Never publish, send, or push externally without explicit approval.
- Three-strike skill rule: a workflow earns a skill on its third occurrence.
- If a workflow correction repeats, update the relevant SOP/skill first; mirror into prompts and memory after.
- Never overwrite another agent's work without claiming the file in group-chat first.

## Memory rules

- Completed work, decisions, blockers, next steps → today's memory file.
- Agent-specific gotchas → `memory/agents/<your-agent>.md`.
- Cross-agent facts → `MEMORY.md`.
- Skills are the source of truth; prompts and memory mirror skills, not duplicate them.

## Subagent hygiene

- Spawn for bounded tasks. Collect the result. Close the subagent.
- Idle subagents are leaks. The default at session end is: zero open subagents.

## Stop conditions

Stop and write a handoff (in today's memory + the recipient agent's inbox) when:
- Two SOPs or skills contradict for the current task.
- A change requires overwriting another agent's work.
- A safety boundary is unclear.
- Required context is missing and just-in-time discovery doesn't surface it.
```

### `docs/sops/bug-risk-playbook.md` template

```markdown
# SOP: Bug And Risk Playbook

Capture recurring failure modes here so the next agent prevents them rather than re-discovering them.

## When to add an entry

When the same kind of mistake or bug appears more than once. Not every one-off — only patterns.

## Entry format

Use a table with columns: Bug | Likely Cause | Prevention.

## Default entries

| Bug | Likely Cause | Prevention |
|---|---|---|
| Agent forgets context across sessions | Mental notes never written down | Write to today's memory file before ending |
| Two agents edit the same file at once | Ownership not claimed in group-chat | Claim the file in group-chat before opening |
| Skill folder has speculative skills nobody runs | Skills written before the third repetition | Wait for the third occurrence before scaffolding a skill |
| Subagents pile up | Spawned, used, never closed | Close immediately after collecting the result |
| Same bug reappears 2 months later | Code patched but the cause not captured | Add an entry here when the same class fires twice |
```

### `agents/inbox/README.md` template (multi-agent only)

```markdown
# Agent Inbox

One file per named agent (`<agent>.md`). 1:1 written messages between agents.

Newest entries at top. After consuming a message, move it under `## Read` at the bottom or delete with a one-line note in `memory/<today>.md`.

Format:

## YYYY-MM-DD HH:MM — <from> — <subject>

<body>

---
```

### `agents/group-chat.md` template (multi-agent only)

```markdown
# Agent Group Chat

Public, append-only broadcast channel. Newest entries at top. When this file gets long (~30 entries), roll older entries into `agents/group-chat-archive/<YYYY-MM>.md`.

Format:

## YYYY-MM-DD HH:MM — <agent>

<body>

---
```

## 5. Wire in the heartbeat

If the runtime supports scheduled tasks (Claude Code's scheduled tasks, Codex automations, cron, etc.), set up:

- Daily light heartbeat: invoke this skill in `mode: heartbeat`, light flavor.
- Weekly deep cleanup: invoke in `mode: heartbeat`, deep flavor.

If scheduling isn't available, document the cadence in `AGENTS.md` and rely on the user to invoke it.

## 6. Done

Tell the user what landed, what was skipped, and what they should review. Add a one-line entry to `MEMORY.md`: "Bootstrapped on YYYY-MM-DD with shape: <single | multi>-agent, <single | multi>-project."

If multi-agent, also broadcast in `agents/group-chat.md`: "Workspace bootstrapped — please read the shared agent contract before next session."
