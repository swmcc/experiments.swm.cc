---
title: "Thrawn"
tagline: "Plan deeply, execute in parallel."
description: "A retired experiment in agentic development: a CLI that deep-planned a GitHub/GitLab ticket or a markdown brief, executed it as parallel agents in isolated git worktrees, and refused to ship anything until a human typed the code. Retired in November 2026: too slow and too heavy on usage for real work, and the platform shipped most of what it did."
status: "retired"
started: 2026-08-05
amended: 2026-11-22
retired: 2026-11-22
repo: "https://github.com/swmcc/agentic-development/tree/thrawn-archive/thrawn"
links:
  - label: "Essay: Retiring Thrawn"
    url: "https://swm.cc/writing/retiring-thrawn/"
  - label: "Talk: Getting Shit Done in Two Worlds (NIDC 2026)"
    url: "https://swm.cc/notes/nidc-2026-getting-shit-done-in-two-worlds/"
  - label: "Essay: The Platform Ate My Roadmap"
    url: "https://swm.cc/writing/the-platform-ate-my-roadmap/"
  - label: "Essay: Execution Stopped Being the Bottleneck"
    url: "https://swm.cc/writing/execution-stopped-being-the-bottleneck/"
  - label: "Essay: Your Architecture Is the Bottleneck, Not the Model"
    url: "https://swm.cc/writing/your-architecture-is-the-bottleneck/"
  - label: "How it was built: one Python file, no dependencies"
    url: "https://swm.cc/notes/building-thrawn-one-python-file/"
  - label: "Project page on swm.cc"
    url: "https://swm.cc/projects/building-thrawn/"
  - label: "Runner trial: method, scores and raw data"
    url: "https://github.com/swmcc/agentic-development/blob/thrawn-archive/thrawn/docs/runner-trial-14.md"
  - label: "The economics thread (issue #8)"
    url: "https://github.com/swmcc/agentic-development/issues/8"
tags: ["agents", "claude-code", "orchestration", "python", "herdr"]
cover: "/thrawn.jpg"
---

## Retired

Thrawn was retired on 22 November 2026, the day after I told a room at
[NIDC](https://nidevconf.com/) that my software factory had lost to a
markdown file. The code is deleted from main and frozen on the
[`thrawn-archive`](https://github.com/swmcc/agentic-development/tree/thrawn-archive/thrawn)
branch. The full story is
[Retiring Thrawn](https://swm.cc/writing/retiring-thrawn/); the short
version is below, and the rest of this page is the experiment as it
stood, kept on the record.

- **It was slow.** On curated tickets in August, five parallel agents
  finished in a couple of minutes. On real, ungroomed work the bits either
  side of execution dominated: recon, deep planning, the split, the
  integrator, the checks and the merge added up to the best part of an
  hour from ticket to green board. The same ticket done with a plain plan
  file and a coding agent fanning out its own subagents was usually merged
  in fifteen or twenty minutes.
- **It was heavy on usage.** The planning and integration passes alone ate
  a noticeable chunk of a five-hour window before a line of the actual
  work was written. The cheap-pool saving was real, but it was a saving on
  the cheapest part of the job.
- **The platform kept shipping.** Subagents with model overrides,
  per-agent worktrees, resumable workflows and review on demand. By the
  end of October the native tools covered nearly everything Thrawn did,
  and covered it faster.
- **The trial outlived the tool.** Phase 2 never reached its decision date
  with enough data to decide anything, because by then there was nothing
  left for it to decide. That's the honest result, and it's the one I
  promised I'd publish whichever way it went.

What replaced it is embarrassingly plain: **the plan** (one markdown file,
reviewed before anything runs), **the crew** (the coding agent fans the
plan out to subagents, one agent per worktree) and **the control room**
([Herdr](https://herdr.dev/), which was doing the panes job all along).

The one piece I kept is the **code gate**: nothing ships from my own work
until I've seen the green board and typed a one-time code. At work it
wasn't needed, because QA, design QA and product sign-off already do that
job. The gate moved to wherever accountability already sat.

The questions it was built to ask have been answered: one engineer can run
the work of a team, mostly, and the bottleneck moves to planning and
judging the output as soon as you do. I learned what I built it to learn,
and I'd build it again. I just wouldn't keep running it.

![The Thrawn agentic development workflow: intake, plan, execute in parallel, integrate, verify, ship](/thrawn.jpg)

## Who is Thrawn?

Grand Admiral Thrawn (Mitth'raw'nuruodo) is the Star Wars villain from Timothy
Zahn's *Heir to the Empire*, later canonised in *Rebels* and *Ahsoka*. He is
the only Imperial commander worth fearing because he doesn't rely on brute
force. He studies his enemy first, famously through their art, until he
understands how they think. Then he commits to a precise battle plan and
delegates the execution to his fleet. He wins through preparation and
orchestration, not firepower.

That's the pitch for this tool. It studies the repository read-only before
committing to anything, writes a battle plan, delegates the work to a fleet of
agents, and nothing ships without the admiral's sign-off. Naming it after a
tactician who occasionally loses spectacularly when his subordinates improvise
is, I admit, part of the joke.

## What this experiment is

This is an experiment in changing my workflow to be more *agentic*. Not
autocomplete, not pair-programming, but handing an entire ticket to a system
and judging what comes back. Thrawn is the orchestrator: give it one or more
GitHub or GitLab tickets, or just a markdown brief, and it:

1. **Deep-thinks** a plan with a strong model that explores the repo read-only
2. **Splits** the work into parallel tasks, each routed to the right
   model for its complexity (opus for design work, sonnet for ordinary
   implementation, haiku for mechanical edits, codex, pi or a local model
   where they fit)
3. **Spawns** one agent per task, each in an isolated git worktree
4. **Merges** the task branches, hands conflicts to an integrator agent, and
   runs the repo's real checks
5. **Gates** shipping behind a one-time code. Nothing is pushed until I've
   seen the green board and typed it

There is also a lightweight **swarm mode** (`thrawn swarm 36 37 38 39`): no
planner, no integrator, just one worktree and one agent per issue with a
human as the orchestrator. It has turned out to be the workhorse, and it is
what made the runner trial below possible.

It is tightly coupled to my [herdr](https://github.com/swmcc/agentic-development/tree/main/herdr)
setup, the terminal orchestration layer that gives every project a space and
every agent a home. When thrawn spawns tasks, **each task gets its own pane**,
so I can click through and watch exactly what each agent is doing rather than
trusting a black box: every file it reads, every command it runs, every excuse
it makes.

![herdr running my projects: spaces down the left, agents grouped below, and a tab per session across the top](/thrawn-herdr.png)

## Where the experiment has been

The [initial version of this page](/thrawn/2026-08-05-initial-page/) is
archived in full, including the original walkthrough and a deliberately
harsh self-assessment from three days in ("a parallel-agent orchestrator
whose median run spawns one agent is a very expensive way to run
`claude -p`"). That assessment produced the width gate, the approval gate
and the verdict ledger, and the first essay,
[Your Architecture Is the Bottleneck, Not the Model](https://swm.cc/writing/your-architecture-is-the-bottleneck/),
came out of what the ledger said next: roughly half my tickets don't
decompose at all, and the constraint is the shape of the codebase rather
than the model.

## What has happened since: the runner economics trial

A friend warned that headless Claude workers "will never benefit from
caching" and would blow the bank, and recommended
[pi](https://pi.dev/) driving a GPT model on subscription instead. That
became [issue #8](https://github.com/swmcc/agentic-development/issues/8),
an analysis with an experiment attached, which was then ticketed out
properly and run on 28 August. The write-up is
[Execution Stopped Being the Bottleneck](https://swm.cc/writing/execution-stopped-being-the-bottleneck/);
the numbers live in the
[trial document](https://github.com/swmcc/agentic-development/blob/thrawn-archive/thrawn/docs/runner-trial-14.md).

The short version. Before the trial could run, the machinery it needed was
built as its own tickets: a real pi runner
([#10](https://github.com/swmcc/agentic-development/issues/10)), pi event
parsing for the activity ticker and panes
([#11](https://github.com/swmcc/agentic-development/issues/11)) and
per-task token usage recorded in state.json
([#12](https://github.com/swmcc/agentic-development/issues/12)). Then the
same five issues on
[rails_love_letter](https://github.com/swmcc/rails_love_letter) were
dispatched twice with `thrawn swarm`, once per runner, and every branch
went up as a PR so CI could referee: codex arms
[#58](https://github.com/swmcc/rails_love_letter/pull/58),
[#59](https://github.com/swmcc/rails_love_letter/pull/59),
[#60](https://github.com/swmcc/rails_love_letter/pull/60),
[#61](https://github.com/swmcc/rails_love_letter/pull/61) and
[#62](https://github.com/swmcc/rails_love_letter/pull/62), pi arms
[#63](https://github.com/swmcc/rails_love_letter/pull/63) to
[#67](https://github.com/swmcc/rails_love_letter/pull/67).

Both harnesses shipped credible work on all five issues. codex ran the
checks unprompted and went five for five green; pi skipped linting on two
branches but produced the single best branch of the ten and was the only
harness whose usage thrawn could record automatically. 85 percent of pi's
token volume turned out to be server-side cache reads, which is the
original warning dissolving on contact. Four codex arms and one pi arm
were merged, all five issues closed, and the project's entire game engine
followed through the same machinery the next morning.

## And then the platform ate the roadmap

In late September I audited the whole setup against what Claude Code now
ships natively, and closed half of thrawn's open issues in a day.
Event-driven dispatch turned out to be scheduled routines with GitHub
triggers. Intake grooming is a `@claude` mention in an Action. The pre-ship
review stage is `/code-review` plus a persona file. Twelve open issues
became two, and the full reckoning is
[The Platform Ate My Roadmap](https://swm.cc/writing/the-platform-ate-my-roadmap/).
What survived is the moat: routing across subscription pools (which API
proxies structurally cannot do, because OAuth quota never touches a proxy),
the ship gate and the panes.

The same pass re-tiered the models. Planning dropped from the top-tier
model to opus, with the big brain one line of per-repo config away for
tickets that earn it. Recon surveys went to haiku. A sonnet runner landed
as the default mid-tier so opus only sees work that needs judgement. And
the persona system that shipped inert in August got its first character:
the skeptic, whose entire personality is refusing to believe a green board.

## Done

- Runner trial phase 1, scored and merged
  ([#14](https://github.com/swmcc/agentic-development/issues/14))
- pi as a first-class runner with readable panes and usage capture
  ([#10](https://github.com/swmcc/agentic-development/issues/10),
  [#11](https://github.com/swmcc/agentic-development/issues/11),
  [#12](https://github.com/swmcc/agentic-development/issues/12))
- Batch dispatch: `thrawn 42 43 45` becomes one run planned together
  ([#3](https://github.com/swmcc/agentic-development/issues/3))
- Warm retries: same-runner retries resume the failed attempt's session
  instead of starting cold
  ([#13](https://github.com/swmcc/agentic-development/issues/13))
- Abort keeps the evidence: per-task patches and head commits are
  snapshotted before branches are deleted, a lesson learned via `git fsck`
  ([#15](https://github.com/swmcc/agentic-development/issues/15))
- Integration liveness on the board, so a healthy run and a hung one look
  different ([#2](https://github.com/swmcc/agentic-development/issues/2))
- Executor and swarm prompts run the repo's checks before committing, so
  pi's lint discipline from phase 1 is fixed structurally
- Swarm workspace detection from outside a herdr pane, by matching the
  repo path against pane working directories
  ([#5](https://github.com/swmcc/agentic-development/issues/5))

## Doing, as it stood

Nothing. This is what was in flight when Thrawn was retired, and how it
ended.

- **Phase 2 of the runner trial**, live from 27 September: pi and codex
  sat in the planner's rotation for a fortnight of ordinary ungroomed
  work, with the routing verdict due around 11 October
  ([#14](https://github.com/swmcc/agentic-development/issues/14)). It
  managed a handful of proper runs, nowhere near enough for a verdict, and
  measuring stopped in November. The trial outlived the tool.
- Interactive agent sessions
  ([#7](https://github.com/swmcc/agentic-development/issues/7)), the one
  feature idea left standing after the audit. It leaned into the panes,
  and the panes turned out not to need Thrawn at all: Herdr does that job
  just as well for a plain coding agent.

## Status

Retired, 22 November 2026. The thesis sharpened three times while it ran:
from "which model" to "which architecture" to "who grooms the tickets and
who reviews the branches", and September added "which parts of this tool
can the platform never eat". November answered that last one. The panes
were already Herdr's, the routing needed a plan file far more than it
needed a router, and the gate was small enough to live on its own. A tool
shrunk down to its moat still has to justify itself against the plain
alternative every single day, and Thrawn couldn't.

It's in the drawer next to the web server that was worse than Apache.
