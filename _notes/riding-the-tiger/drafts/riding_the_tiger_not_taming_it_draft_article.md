---
title: "Riding the Tiger, Not Taming It: Seeing Less Code, Imagining More"
date: 2026-12-09
categories: [AI, Engineering]
tags: [ai-coding, agents, testing, specifications, ai-jaggedness]
---

When AI coding enters a team's workflow, the first reflex almost everyone reaches for is *more review*. Read every line. Check every diff. Add another checkpoint, another guard rail, another heavy weight to keep the machine from running off the cliff.

On the surface, that sounds like responsible engineering. In practice, it often feels like trying to steer a ferocious wild tiger at full sprint by pulling on nose reins and dragging a heavy weight tied to its legs.

<!-- Contrasting image: middle-aged man getting battered while trying to restrain the charging tiger -->

The tiger does not become calm because you pulled harder. It just gets desperate, thrashing around while you get battered trying to force a wild, high-speed force into a familiar harness.

### See Less Code, or None at All

If we spend our best energy line-by-line auditing every generated function, we are fighting the speed that makes AI coding interesting in the first place. The real leverage is not staring harder at the output after the fact—it is seeing less and less of the raw code, or sometimes not looking at it directly at all, while investing heavily in what happens before and around it.

That shift changes where human skill actually lives:

- **Imagining the requirement vividly:** Can you picture the real behavior, edge cases, user friction, and failure modes clearly enough that the intent is unmistakable? Vague wishes produce vague or tangled code; vivid mental models give direction to the speed.
- **Crafting crucial test cases:** When you cannot—or choose not to—inspect every line by hand, sharp, meaningful tests become your real grip on reality. They verify whether the system actually does what matters, rather than whether the syntax looks neat to your eyes.

### Mindless Care Only Slows the Beast

Adding endless restrictions and mindless ritual out of fear usually just slows the beast down. You end up paying the friction of heavy ceremony while still dealing with jagged AI behavior.

Instead of trying to chain the tiger in place, use the speed and adapt your footing to it. Hold on, read the curve ahead, rig your next ski mid-motion, and keep moving with the momentum rather than getting dragged behind it.

<!-- Primary image: boy holding the tiger's tail while skiing and rigging a second ski mid-motion -->

We still carry the responsibility for understanding what we are building and why it works. We just don't have to earn that understanding by squinting at every generated line like a reluctant proofreader. Build vivid specifications, write tests that bite where it counts, and learn to ride the speed.