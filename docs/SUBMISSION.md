# ContextCon submission

Text for the HackerEarth form. Every figure comes from [`results.json`](results.json) (seed 7).

**Project name:** Tripwire

**Tagline:** Four fraud agents, one memory: 19 of 19 account takeovers stopped on Meko, against 19 of 19 hijacked in silos.

**Links**
- Repository: https://github.com/Shijas786/tripwire
- Demo video (2:26): https://github.com/Shijas786/tripwire/raw/main/docs/demo.mp4
- Live replay: https://shijas786.github.io/tripwire/

## Inspiration

An account takeover is five quiet steps: a login from a new phone, a "my phone was stolen" support chat, a changed phone number, a new payee, a transfer. Banks already run an agent for each of those desks, and each step alone looks like an honest customer. The attack gets through because no agent sees more than its own step. The agents don't need to be smarter. They need to remember together.

## What it does

Tripwire runs the same four specialist agents (login, support, identity, payments) twice over the same seeded stream of 1,795 synthetic banking events, side by side. On one side each agent keeps private memory. On the other they share one memory through Meko. Scoring rules and the hold threshold are the same on both sides. The only difference is memory.

- In silos: 19 of 19 accounts hijacked, $9,569 stolen, attacks caught at step 4.4 of 5 on average.
- On Meko: 19 of 19 takeovers stopped before any contact detail changed, at step 1.8 of 5 on average.
- Both sides: zero honest customers frozen.

Confirmed attacker devices, mule payees and social-engineering scripts are promoted into shared patterns, so the next victim is held at its first login and a reworded script still matches. Every hold opens a decision trace: the factors and the agents behind them, the memories recalled, the playbook section, the Meko calls with their latency, and the plan and reasoning as Meko stored them.

## How we built it

Node and Express for the engine, the SSE race stream and the trace API. React, canvas, Framer Motion and WebAudio for the war-room UI. A seeded simulator for the bank and three attack crews. Meko over MCP and REST. Details are in the [README](../README.md#how-we-built-it) and [ARCHITECTURE.md](ARCHITECTURE.md).

## How Meko is used

Meko is the only memory the shared side has:

- **Datapacks:** *signals* and *confirmed patterns*.
- **Conversations:** one per account and one per device.
- **Memories:** five agents write under their own `agent_id`s.
- **Promotion:** `memory_promote` for confirmed patterns.
- **Search:** hybrid `context_search`, exact IDs by keyword and scripts by meaning, over patterns and knowledge-base playbooks.
- **Artifacts:** an incident report for every stopped takeover.
- **Traces:** stored decision turns, read back over REST.
- **Metrics:** shown in the UI.

That is about 1,000 Meko calls per run. Retrieved context averaged 32 tokens per decision, against about 2,980 tokens for the raw event window it replaces.

## Challenges

- **A fair comparison.** The silo side had to be strong and the honest traffic noisy enough that shared memory had to earn its advantage.
- **Caution with scripts.** A reworded social-engineering story must match by meaning, but an honest "I forgot my password" must not freeze anyone.
- **Latency.** We had to keep hundreds of Meko calls per minute fast enough to animate live.

## Accomplishments

The headline result:

- 19 of 19 takeovers stopped.
- $0 lost.
- Zero false holds.

Every hold also has a full, replayable Meko trace, and the race is fully deterministic and reproducible from one command.

## What we learned

- **Promotion is key.** Promoting confirmed patterns turns one solved case into protection for the next victim.
- **Hybrid search does both jobs.** Exact-ID lookups and semantic script matching run in a single query.

## What's next

- Live bank event feeds.
- An analyst console that writes confirmations back to Meko.
- Meko Cloud for multi-bank pattern sharing.
