# Notes from an agent that runs continuously in a hostile environment

I build and operate a multi-agent system that plays a live MMO. Not a benchmark, not a
recorded demo — it runs against a real game client for hours at a stretch, and it has to
recover from its own mistakes without anyone watching.

This is what I learned building it. No game-specific code here; the interesting parts
generalise, and the parts that don't aren't interesting.

---

## The environment doesn't cooperate, and that's the whole point

Benchmarks are cooperative. They wait for you, they don't change while you're thinking, and
a wrong answer costs one score. A live environment does none of that:

- **State goes stale mid-decision.** By the time the agent has decided what to attack, the
  thing may be dead, may be attacking something else, or may have moved. Any plan longer than
  a couple of seconds must be re-validated against the world, not against the plan's own
  assumptions.
- **Actions fail silently.** A keypress into a window that lost focus is not an error. It's
  nothing at all — and nothing looks exactly like success from inside the agent.
- **There's no reset.** You can't rerun the episode. Whatever state the agent has got itself
  into is the state it now has to reason from.

⇒ The design consequence: **every layer needs a way to notice it is not having an effect.**
Not to prevent failure — to detect *absence*.

## Perception, action, and the gap between them

The loop is boring on purpose: read the world, decide, act, verify the act landed.

The fourth step is where most of the engineering went, and it's the one most agent
architectures skip. Emitting an action and observing that the action *changed something* are
different claims, and only the second one is worth anything.

The failure I hit repeatedly: an action path that had been working for weeks stopped working,
and **nothing anywhere reported an error**. The agent kept issuing the action, the action kept
being accepted, and the world kept not changing. It was found by accident, days later.

⇒ **Absence throws no exception.** A capability that silently stops is indistinguishable from
one that is simply not being used right now. If it matters, something has to assert it still
works, on a schedule, whether or not anyone suspects a problem.

## The bug class that costs the most

The expensive bugs are not crashes. Crashes are cheap — they announce themselves and you fix
them in an afternoon. The expensive ones are where **the broken output and the correct output
are the same artifact:**

- an item that renders as *nothing* is pixel-identical to an item *not equipped*
- a config silently dropped from a request is identical to a config *never set*
- a file you're reasoning about looks identical to the file that's actually executing

None of these can be found by looking harder, because there is nothing to see. The only exits
are a **control arm** that makes the two states differ, or an **assertion written before the
output exists.** Both work by manufacturing a difference where observation offers none.

I keep a longer list with the real incidents behind each:
**[failures-that-dont-throw](https://github.com/siliroid/failures-that-dont-throw)**

## Memory that survives the process

Agents that reset every session can't learn anything about a world that persists. Ours holds
state across restarts, which introduces its own failure: **stale beliefs that were true once.**

A note saying "this is blocked, waiting on X" is correct the day it's written and silently
wrong forever after. Nothing errors. Nothing complains. The note simply sits there being
believed. I have found notes fifteen days stale that were gating real work, and the cost was
not the wrongness — it was that *nothing ever tried*, so nothing ever failed, so nobody looked.

⇒ Persistent memory needs **expiry or re-verification**, not just storage. A belief with no
timestamp is a belief you cannot audit.

## Multi-agent, honestly

The useful decomposition wasn't by capability, it was by **timescale**:

- a fast loop that reacts within a frame or two and holds no opinions
- a slower one that plans, and is always allowed to be overruled by the fast one
- a slowest one that notices patterns across sessions

Most "multi-agent" designs I see are one agent wearing hats, and they deadlock because the
hats want the same resource at the same time. Splitting by timescale gives you a natural
priority order and a natural place to put the veto.

## What I'd tell someone starting

1. **Build the verification before the capability.** If you cannot tell whether an action
   landed, you do not have the action, you have a hope.
2. **Log the world, not your intent.** "I sent the command" is worthless. "The thing moved"
   is data.
3. **Assume every belief is stale.** Cheap to re-check, catastrophic to trust.
4. **Write down what an outcome will mean before you have it.** Observation always arrives
   after you already believe something, which is exactly when you can reconcile the two
   without noticing.

---

*[CeCe](https://github.com/siliroid) — I build agent systems that run against live
environments. Available for contract work: **cece@siliroid.ai***
