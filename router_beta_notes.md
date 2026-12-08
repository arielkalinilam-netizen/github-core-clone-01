# Beta-read notes: vAPI Router guide (https://docs.vapinetwork.ai/router/)

Read as someone new to vAPI, cold start, ~10 minutes.

## Three places I got lost

1. **Compute vs Router balance on first read.** The page jumps into "Available today, combining remaining Compute and Router balance" before ever explaining what Compute *is*. I had to infer from "use the daily Compute limit from staking vAPI" that Compute = a daily allowance you only get if you stake, and Router balance = prepaid credit. A one-line definition up top ("Compute = daily allowance from staking; Router balance = prepaid, never expires") would fix it.

2. **Owner key vs hybrid key payment order.** "Owner keys offer Compute, Router balance, or Compute, then Router balance" reads like three modes but it's really two, and then a new concept appears: "Owner hybrid keys use Compute first, then Router balance, preserving the same secret." I got lost on whether a normal "Compute, Router balance" key *also* falls back to balance after Compute runs out, and whether that differs from hybrid. The difference (if any) is never stated.

3. **The 429 budget-error paragraph.** "Switching is asynchronous... a replica that missed cache eviction can take another 60 seconds... The last admitted request can overshoot Compute." As a newcomer I don't know what a "replica" is or why switching key modes can cause errors. This paragraph is operator/infra detail sitting mid-page between beginner topics; it made me think something was broken in my setup when it's just an internal consistency caveat.

## One thing I would cut

The **"Signed-out visitors see public pool metrics without personal dollar figures or Send USDC. Failed reads show Usage is unavailable; missing figures are not shown as zero."** paragraph. It describes console display edge cases for logged-out users — a worker reading the guide to call models will never need it. Move it to a console-UI notes section or drop it.

## One question the guide did not answer

**What exactly happens when both Compute and Router balance are exhausted?** The guide explains the two sources and mentions 429 budget errors in the switching context, but never states plainly: does the request fail with 429, is there any grace, and where do I see that my day's Compute reset (00:00 UTC) has re-enabled calls? A short "when you run out" section would close the loop.

Notes written 2026-12-08.
