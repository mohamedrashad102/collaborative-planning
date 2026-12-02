# Collaborative Planning

An agent skill that makes your assistant plan *with* you instead of dumping a
finished plan at you.

[![skills.sh](https://skills.sh/b/mohamedrashad102/collaborative-planning)](https://skills.sh/mohamedrashad102/collaborative-planning)

![Four panels: a customer orders a sandwich, the chef assumes the missing details, a real conversation asks one question at a time, and the finished sandwich matches what was asked](assets/collaborative-planning-explainer.png)

## The one rule

**Discuss → agree → document → next section.**

Every planning section goes through the same gate: talk it through, reach
explicit agreement, write *only that section* to the plan file, then move on.

The failure it prevents is the one you have seen: you ask for help planning a
feature, get a confident twelve-section document in one message, and spend longer
correcting its assumptions than you would have spent writing it yourself. By the
time you find the wrong assumption, three sections have been built on top of it.

This skill makes the wrong assumption show up in turn two, while it is still
cheap.

It also enforces the boundary at the other end: approving section four is not
approval of the whole plan, and "finish the plan" is not permission to start
coding.

## Install

The skill is a single `SKILL.md`, packaged in the standard
[Agent Skills](https://agentskills.io) layout. Every supported agent reads the
same file — there are no per-tool variants to keep in sync.

### Any agent, via the skills CLI

```bash
npx skills add mohamedrashad102/collaborative-planning
```

Add `-g` to install for every project instead of the current one.

### Claude Code

```bash
git clone --depth 1 https://github.com/mohamedrashad102/collaborative-planning.git /tmp/cp
cp -r /tmp/cp/skills/collaborative-planning ~/.claude/skills/
```

Use `.claude/skills/` inside a project instead of `~/.claude/skills/` to share it
with everyone who works in that repository.

### OpenCode

```bash
cp -r /tmp/cp/skills/collaborative-planning ~/.config/opencode/skills/
```

OpenCode also reads `~/.claude/skills/` and `.agents/skills/` as compatibility
sources, so an existing install in any of those is picked up.

### Cursor

```bash
cp -r /tmp/cp/skills/collaborative-planning ~/.cursor/skills/
```

`~/.agents/skills/` works too and is the one directory read by both the agents
window and the terminal UI. Inside a repository, `.agents/skills/` or
`.cursor/skills/` are picked up automatically.

### Everything else

Codex, Copilot, Gemini CLI, Windsurf, Cline and the rest of the
[Agent Skills ecosystem](https://skills.sh) install from `.agents/skills/`; check
your agent's own docs for its path.

## What it does

- Restates your goal and inspects the repo before proposing anything.
- Proposes a short **outline** of planning sections and waits for your approval
  before filling any of them in.
- Discusses one decision at a time, with a recommendation rather than a menu of
  equally-weighted options.
- Treats "you decide" as a decision, and records the rationale.
- Writes the plan into **your** project under `docs/plans/`, at a location agreed
  with you first.
- Keeps the plan internally consistent when a later decision invalidates an
  earlier one.
- Stops at the plan and asks for explicit approval of the whole thing before any
  implementation.

## The rhythm, in practice

**Without it** — you ask for a plan for offline sync, and get back a full
document that assumes last-write-wins conflict resolution, a background sync
worker, and a schema change. You wanted none of those.

**With it** —

> *"Offline sync for the notes app."*
> — Restates the goal, reads the existing storage layer, notes that notes are
> currently written straight to the server.
>
> *"Before sections, does a note edited offline need to merge with a server edit,
> or is last-write-wins acceptable?"*
>
> *"Last write wins."*
> — Records that decision, then proposes the section outline: scope, conflict
> rules, local queue, failure handling, testing.

The expensive question got asked while the answer was still free.

## When it won't activate

It is explicitly scoped away from bug diagnosis, incident response, quick
single-file edits, and questions that want an answer rather than a plan. If you
are debugging, it should stay out of the way.

## Layout

```
skills/collaborative-planning/SKILL.md
```

One skill, one file. The README, license and git plumbing are for publishing;
the skill itself has no dependencies and no build step.

## License

MIT © 2026 Mohamed Rashad
