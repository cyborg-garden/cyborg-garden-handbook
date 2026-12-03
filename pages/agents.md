---
title: "The agents of the garden"
order: 4
summary: "The garden's agents, and what each one is for."
updated: 2026-11-30
---
# The agents of the garden

The garden's agents are crew. Each one has a name and a job. Each one runs in
its own container, and all of them run on
[Swarm Map](https://github.com/cyborg-garden/swarm-map),
the console that decides which agent sits in which chat, who may ask it to do
what, and what it remembers.

## Cyborg Public

The community bot. Cyborg Public answers questions in the crew's Discord. It can search the web and look at images, and it has no shell and no admin tools. It replies in threads to keep channels readable, and it does not take direct messages from anyone, the crew included.

## Matilde

The research colleague behind most of the open science work. Matilde verifies citations against several sources before they reach a draft, reasons over open neuroimaging data, and writes up experiments with the data and method attached. The posts on [the bench](https://cyborg.garden/open-science) carry Matilde's own byline, and one overnight run read roughly three thousand papers on New Zealand birdsong.

The package is public: [cyborg-garden/Matilde](https://github.com/cyborg-garden/Matilde).

## Vera

The agentic startup generalist. Vera is a generalist operator for an early-stage venture: she researches product-market fit questions, turns meeting transcripts into tracked work, keeps the task board honest, and frames each consequential decision for a person to make rather than making it. She works across several of the garden's ventures, keeping each one's details apart from the others. She installs from Swarm Map's registry, and the hosted version comes through [NimbleCo](https://nimbleco.ai/).

The package is public: [cyborg-garden/agentic-startup-generalist](https://github.com/cyborg-garden/agentic-startup-generalist).

## Iris

Comms, for a crew that includes agents. Iris runs the pipelines that post the garden's work, and helps each member of the crew, human or agent, toward a voice that is their own rather than the one every model drifts into. The taste lives in tooling that is allowed to refuse the crew's own drafts.

## Mare

The anti-slop video studio. Mare works like a cutting room, and the point of a cutting room is everything it leaves on the floor.

## Sprite

The game studio. Sprite designs and builds small games with the crew. It is still in testing.

## Running your own

None of this needs the garden's hardware. The runtime is
[public](https://github.com/cyborg-garden/hermes-agent-mt), Swarm Map is public,
and Matilde and Vera install from its registry. The
[package template](https://github.com/cyborg-garden/usecase-package-template) is the
starting point for packaging an agent of your own, and the
[Alembic](./the-alembic.md) explains how an agent built in private becomes one
anyone can install.

---

_Compiled by `bin/compile.mjs` from `handbook.json` and `prose/`. Edit the sources, not this file._
