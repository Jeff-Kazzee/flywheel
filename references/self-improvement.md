# Self-Improvement

Three procedures for turning what just happened into durable improvement: the bug-risk playbook (self-healing), the third-strike skill rule (skill extraction), and the workflow-plugin packaging procedure (scripts + hooks + automations).

## A. Bug-risk playbook (self-healing)

When a bug, mistake, or class of failure appears more than once, capture it in `docs/sops/bug-risk-playbook.md` so the next agent prevents it.

### When to add an entry

- The same kind of bug fires twice (not the same instance — the same class).
- A handoff confused two agents in a way that's likely to repeat.
- An assumption turned out wrong in a way that affects more than one task.

Don't add entries for one-off mistakes. The playbook is for patterns.

### Entry shape

A row in the playbook table:

| Bug | Likely Cause | Prevention |

Each cell is one line. The Prevention column is concrete — a test, a check, a rule, a tool — not "be more careful."

### Procedure

1. Identify the class of bug, not the instance. ("Snapshots mutate after later ticks" not "the test on line 47 failed.")
2. State the likely cause in one line.
3. State the prevention as something runnable or checkable — a test name, a config setting, a startup check.
4. Append to the table in `docs/sops/bug-risk-playbook.md`.
5. If the bug also revealed a contract gap, update the relevant spec doc too.

### What this is NOT

It is not a six-place ritual where every test failure spawns updates to six different files. That would be overhead theater. The playbook gets a new row when the **class** of bug has bitten more than once. Most test failures get fixed and forgotten — that's correct.

## B. Third-strike skill rule (skill extraction)

A workflow earns a skill on its **third occurrence**, not the first or second.

- First time = exploration. Don't generalize from one example.
- Second time = coincidence. Watch it.
- Third time = pattern. Promote it.

### Detection

Scan the last 30 days of `memory/<date>.md` for sequences sharing three or more of:

- Same starting trigger (e.g. "user asks for a campaign brief")
- Same intermediate steps in roughly the same order
- Same output shape (a file, a report, a decision, a handoff)

Don't require word-for-word match. The shape is what counts.

### Scaffolding the SKILL.md

Once the third occurrence is detected and the user agrees to extract:

1. Pick a name — lowercase slug, action-led when possible (`extract-something`, `setup-something`, `triage`, `diagnose`). Match the conventions of skills already in this workspace.
2. Write the description — third person, what it does, "Use when..." with the specific triggering keywords/contexts the user actually says.
3. Body sections (use what fits, skip what doesn't):
   - **Purpose** — one paragraph, why this skill exists
   - **Process** or **Phases** — numbered or named
   - **Boundaries** — what the skill won't do
   - **Done means** — checklist
4. Use 90% signal, 10% readability. No filler.
5. Reference docs at one level deep — `references/<topic>.md` — when content exceeds ~150 lines.
6. Bundle utility scripts at `scripts/` only when the operation is deterministic (validation, formatting, file generation).
7. Test it on the next real instance of the underlying workflow. If it doesn't trigger or feels wrong, edit the skill, don't work around it.

### Scope: project or global

Default project-scoped (`.agents/skills/<skill>/`). Promote to global only when:

- More than one project has used it
- Behavior doesn't depend on a specific project's files
- No risk of being misused by the wrong agent in the wrong workspace

When in doubt, project-scope it. Easy to promote later. Hard to demote.

### Mirror rule

Once a skill exists, the skill is the source of truth. Prompts and memory mirror the skill, not duplicate its content. If a workflow rule appears in three places (skill + prompt + memory), it will drift. Centralize.

### Demotion / retirement

A skill should be retired when:

- It hasn't been invoked in 60+ days
- The workflow it captured is no longer how you do the work
- A newer skill subsumes it

Path: global → project-scoped → archived → deleted. Don't skip steps.

## C. Workflow-plugin packaging

A **plugin** is a skill plus the deterministic infrastructure that makes it self-enforcing: scripts, hooks, commands, and (optionally) scheduled automations bundled together.

### When a workflow earns a plugin (not just a skill)

All three must be true:

1. The workflow has fired more than three times.
2. It coordinates multiple files, tools, or agents (a single linear procedure isn't enough — that's just a skill).
3. It would benefit from deterministic scripts (saving tokens) or hooks (enforcing an invariant automatically that the agent shouldn't have to remember every time).

If only criterion #1 is true, write a skill. Plugins are heavier.

### Plugin layout

```
.agents/plugins/<plugin-name>/
├── SKILL.md                     # the orchestrating instructions
├── scripts/                     # deterministic operations
│   └── <operation>.{sh,ps1,py,js}
├── hooks/                       # invariants enforced automatically
│   └── <hook>.{sh,ps1,json}     # format depends on runtime
├── commands/                    # slash-command specs (if runtime supports them)
│   └── <command>.md
├── references/                  # supporting docs
│   └── <topic>.md
└── README.md                    # what this plugin is, how to install, what it owns
```

If the runtime doesn't support hooks (Zo doesn't; Claude Code does; Codex CLI partially does), omit the `hooks/` folder. Same for commands.

### Bundling procedure

1. Identify the existing skill (or scaffold one first via the third-strike procedure above).
2. List the deterministic operations the skill currently asks the agent to perform — anything that's the same every time. Convert each to a script.
3. List the invariants the skill expects the agent to remember. If any are safety-critical or frequently forgotten, write them as hooks (runtime-dependent).
4. List any slash commands the user could invoke to trigger parts of the workflow. Write specs.
5. Write the plugin `README.md` — what the plugin is for, how to install in this runtime, what files it owns, what hooks it enforces, what slash commands it adds.
6. Update the original skill's `SKILL.md` to reference the bundled scripts/hooks/commands, or move/refactor the skill into the plugin folder.
7. Test the full plugin on the next real instance. If a script fails, fix the script not the skill that calls it.
8. Add an entry to `MEMORY.md`: "Plugin <name> packaged on YYYY-MM-DD from <skill-name> + <N> scripts + <N> hooks."

### Plugin promotion to a marketplace

If the plugin is genuinely useful beyond this workspace:

1. Move to a separate repo.
2. Add a clear LICENSE.
3. Document the runtime(s) it works in.
4. Submit to the relevant plugin marketplace (Cowork plugins, Claude Code marketplace, agentskills.io) — only after using it locally for a few weeks so its rough edges are sanded.

Don't publish speculative plugins. Publish ones with a track record.

## What this is NOT

This file is not a prescription that every session should produce a playbook entry, a skill, or a plugin. Most sessions produce none. The thresholds (twice for playbook, three times for skill, three times + multi-tool for plugin) exist so the workspace doesn't fill with speculative scaffolding.

If a session produces real lessons, capture them. If it produces a clean slice with no surprises, just close it out.
