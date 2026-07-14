# Estimation & Planning

## Planning Fallacy

**What it is:** The tendency to underestimate how long a task will take,
even when you know similar tasks have run long before.

**How it shows up:** A ticket is scoped as "should be a day, two tops" based
on the happy-path implementation, ignoring code review turnaround, flaky
CI, the migration script, and the inevitable edge case found in QA. The
estimate models the best case, not the likely case.

**Warning signs:**
- The estimate only accounts for "writing the code," not review, testing,
  deploy, and rollback risk.
- Nobody asks "how long did the last three tickets like this actually take?"
- The estimate hasn't moved even though scope has grown since it was set.

**Mitigation:**
- Estimate using reference class data: pull actual cycle times for the last
  5-10 similar tickets instead of reasoning from the task description alone.
- Explicitly budget time for review cycles, flaky tests, and one unplanned
  complication — don't leave it implicit.
- Have someone who isn't implementing the ticket sanity-check the estimate.

## Anchoring

**What it is:** Over-relying on the first number offered, even when it's
arbitrary, and adjusting insufficiently from there.

**How it shows up:** A PM says "we were thinking this could ship in a
week" before anyone has looked at the code. Every subsequent estimate
gets pulled toward that number, even after engineers discover the work
is closer to three weeks.

**Warning signs:**
- A deadline or estimate was mentioned before any technical scoping
  happened.
- Estimates cluster suspiciously close to a number that was floated early,
  despite different engineers estimating independently.
- Pushback on an estimate starts from "but we said X," not from the work.

**Mitigation:**
- Get independent estimates before any number is said out loud in the room
  (silent written estimation, then reveal together — similar to planning
  poker).
- If a target date exists, name it as a constraint to solve for, not an
  estimate to anchor to.
- Re-estimate from scratch after the first pass, ignoring the original
  number, and compare.

## Optimism Bias

**What it is:** Believing your own project is less likely to hit the
problems that hit other, similar projects.

**How it shows up:** "Our migration will be fine, we're more careful than
the last team" — with no specific reason to believe that's true beyond
general confidence.

**Warning signs:**
- Risk discussion is skipped or rushed because "we've got this."
- The plan has no fallback or rollback step because failure wasn't
  seriously considered.
- Confidence is based on team skill in general, not on anything specific to
  this task's risks.

**Mitigation:**
- Run a pre-mortem: assume the project failed, and write down the most
  plausible reasons why, before starting.
- Require a rollback or mitigation plan for any change with real blast
  radius, regardless of how confident the team is.
- Ask what specifically is different about this attempt vs. the ones that
  failed before — "we'll be more careful" doesn't count as an answer.

## Sunk Cost Fallacy

**What it is:** Continuing an approach because of the time already invested
in it, rather than because it's still the best path forward.

**How it shows up:** Three weeks into a custom framework build, evidence
mounts that an off-the-shelf library would've been faster and more
maintainable — but the team keeps going because "we're already this deep."

**Warning signs:**
- "We can't stop now, we've already put in X weeks" is used as an argument
  on its own merits.
- Nobody has re-evaluated the original decision since new information
  arrived.
- Switching costs are discussed, but the ongoing cost of *not* switching
  isn't.

**Mitigation:**
- Evaluate the path forward using only future cost and benefit — treat past
  investment as already spent regardless of choice.
- Set explicit checkpoints in any multi-week effort where continuing is a
  fresh decision, not a default.
- Ask "if we were starting today with what we now know, would we choose
  this approach?"
