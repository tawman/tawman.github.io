---
layout: single
title: "From One Agent to a Team: Why I Run an OpenRig"
date: 2026-12-16 12:15:00 -0600
categories: ai development
tags: ai claude openrig agents series-openrig
permalink: /:year/:month/:title/
---

A year ago my AI workflow was one terminal and one agent. I'd describe a change, watch Claude Code
work through it, approve its commands, and review what came back. It was a huge step up from
writing every line myself, and I wrote about the small things that made it better, like
[getting clipboard images into Claude Code](/2026/01/clipboard-images-in-claude-code-cli/).

By the summer that single agent had helped me
[rebuild a legacy HOA platform in under three weeks](/2026/06/the-hoa-reimagined-rebuilding-a-legacy-platform-with-ai/).
My day job is a different world: a payments platform with production systems that move money, a
compliance bar that doesn't bend, a cloud estate, a backlog, reviews, alerts, and a team of humans.
One agent in one terminal wasn't enough. I was the bottleneck: too many tabs, too many approval
prompts, and every context reset meant re-explaining where we were.

So in October I stopped running *an agent* and started running *a team*.

## What OpenRig is

[OpenRig](https://www.openrig.dev) runs a standing team of coding agents, each in its own terminal,
each with a durable role. A **rig** is a team assembled for a purpose. A **seat** is a position on
that team (a developer, a reviewer, an ops engineer) with an address and a history that outlive any
single session. Work moves between seats through a **queue**, so nothing important lives only in
someone's (or something's) head. A human sits at the decision points.

That last part is the whole point. The agents do the routing, remembering, building and checking.
I do the part only a person should do: decide what's worth building, and say yes or no.

## My timeline

![My timeline: from Linux in 1996 to a team of agents in 2026](/assets/images/openrig/timeline.svg)

Some context on my background:

- **1996:** my first Linux install: Red Hat on a Gateway 2000. At my day job at Cummins Engine, we used X terminals to connect to Sun workstations, and my Linux desktop at home matched my work desktop exactly.
<figure style="max-width:420px;margin:0 0 1.2em 2em;">
  <img src="/assets/images/openrig/gateway-2000-p5-166.jpg" alt="Gateway 2000 P5-166 tower with a Red Hat sticker on top">
  <figcaption>The machine itself: my Gateway 2000 P5-166, Red Hat sticker and all. It still lives in my house.</figcaption>
</figure>

- **2011-2021:** a decade on macOS as my development environment, with Windows on iron or in a VM
  when the work needed it.
- **Fall 2025:** I start using Claude, and Claude Code soon becomes my daily pair. One agent, one terminal.
- **June 2026:** the HOA rebuild proves what one agent can do on a greenfield project.
- **September 2026:** I move my main workstation to **Omarchy**. More on that below.
- **October 2026:** the first rig. An always-on "kernel" (an advisor I talk to, an operator that runs
  the machinery, a queue worker), then a development rig, an operations rig and a personal-assistant
  rig. A private repo of rig specs, shared agent definitions and guard-rail tools starts on October 9th.
- **October 13, 2026:** a second machine joins. My Omarchy workstation is **Ender**; an Ubuntu
  GPU VM is **Mazer**. Two days later, Mazer takes over development work from Ender for the first time.
  Today the team is more than two dozen agents across both, working together in parallel.

## What changed for me

The obvious change is velocity: bug fixes and features that once took weeks or months now ship in
hours or days. The deeper change is where my attention goes.

- **I talk to one agent.** My advisor turns what I want into work for the right seats, and comes back
  with a recommendation and a one-line decision for me. Most of my input is "yes", "no" or "not yet".
- **Nothing important waits on my memory.** Findings, decisions and handoffs land in a queue that
  survives restarts, context resets and holidays.
- **Every change gets checked.** Code is written by one agent and reviewed by another, on a different
  model. Anything that touches production goes through a compliance seat and lands as a script I run
  myself, with built-in checks and a rollback.
- **The mistakes became rules.** Every time something went wrong, it became a guard rail. Those
  stories are some of the best ones in this series.

After 35 years as a hands-on software developer and architect, I can't imagine going back to living
inside an IDE. DHH put it almost exactly the way I would in a
[recent sit-down conversation](https://youtu.be/AabK-NTWK5s). What kept me in this career was never
the typing. It was the ideas: conceptualizing a problem, working through the design, and seeing the
implementation come together. I won't deny the satisfaction of going from File → New to a large,
complex production system, one component at a time, and wondering whether I'd have started at all if
I'd known how much code it would take. That took weeks and months of hand coding, copying templates,
editing, testing and debugging. Still, it scratched a creative itch.

Today I still get to bring decades of lessons to the same design problems and the same
production-scale challenges. What I get to skip is the drudgery: File → New, the boilerplate, the
testing, the debugging, running everything locally by hand. My team of agents does that work while I
set the guard rails, the boundaries and the acceptance criteria. Across our developers, each
person's rig reviews the others' work, on more than one frontier model, so we checksum each other.

## What this series is (and isn't)

This is a practical series about running AI agents as a team on real, regulated work. It's about
patterns and best practices: how decisions flow, how the guard rails work, how to keep a team of
agents fed, documented and out of trouble. It isn't about any one company, and there's nothing
proprietary in it.

## The roadmap

A new post every few days:

1. **From one agent to a team** (this post)
2. **Anatomy of a rig:** rigs, pods, seats, and why the terminal is the wire
3. **A day in the life:** what I actually type, from the morning brief to the evening wrap
4. **Decision management:** I only say yes or no
5. **Guard rails:** how to let agents near production
6. **Match rigor to stakes:** fast on low-risk work, careful with money movement
7. **Feeding the team:** subscriptions, models and budgets
8. **Memory and documentation:** what survives a context reset
9. **Two workstations, one team:** Ender and Mazer
10. **Rigs that work together:** when every developer has a team of agents

## A parallel thread: Omarchy

All of this runs on a Linux desktop, and that deserves its own thread. I've used Linux since 1996.
I spent a decade on the Mac and years on Windows. **Omarchy is the first Linux distro in all those
years that got it right the first time**, and I don't expect to boot into Windows or need a Mac again.
A short Omarchy post follows each OpenRig post by a day, starting tomorrow with why it's my daily driver.

Follow along here, on [X](https://x.com/itoddwood) and on [LinkedIn](https://www.linkedin.com/in/toddawood). If you'd like me to go deeper
into any part of this, tell me. The order of the later posts is open.
