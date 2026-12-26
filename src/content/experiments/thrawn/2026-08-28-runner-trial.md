---
title: "Runner trial: codex vs pi on five real tickets"
pubDate: 2026-08-28T00:00:00.000Z
tags: ["trial", "economics"]
---

A friend warned that headless Claude workers would blow the bank and
recommended pi driving a GPT model on subscription instead. That became
an analysis ([#8](https://github.com/swmcc/agentic-development/issues/8)),
then machinery (a real pi runner, event parsing for the panes, per-task
usage capture), then a trial: the same five issues on
[rails_love_letter](https://github.com/swmcc/rails_love_letter)
dispatched twice with `thrawn swarm`, once per runner, every branch put
up as a PR so CI could referee.

Both harnesses shipped credible work on all five. codex ran the checks
unprompted and went five for five green. pi skipped linting twice but
produced the single best branch of the ten, and 85 percent of its token
volume turned out to be server-side cache reads, which is the original
warning dissolving on contact. Four codex arms and one pi arm merged.

The write-up is
[Execution Stopped Being the Bottleneck](https://swm.cc/writing/execution-stopped-being-the-bottleneck/);
the raw scores live in the
[trial document](https://github.com/swmcc/agentic-development/blob/thrawn-archive/thrawn/docs/runner-trial-14.md).
