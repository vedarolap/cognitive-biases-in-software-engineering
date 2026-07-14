# Debugging & Incidents

## Availability Heuristic

**What it is:** Judging a cause as more likely simply because it's easy to
recall — usually because it caused a problem recently or memorably.

**How it shows up:** After a memory leak took down a service last month,
every new instance of high memory usage gets diagnosed as "probably another
leak" before anyone checks the actual metrics, even when the pattern looks
completely different.

**Warning signs:**
- The first hypothesis raised is always the most recent past incident,
  regardless of how well the symptoms actually match.
- Nobody has looked at current metrics/logs yet, but a cause is already
  being discussed with confidence.
- "This happened before" is treated as evidence, without checking whether
  this time is actually the same.

**Mitigation:**
- Look at the actual current evidence (logs, metrics, traces) before
  proposing a cause, not after.
- When a recent incident is invoked as an explanation, explicitly check
  whether the symptom signature actually matches it.
- Keep a running list of past incident root causes so the team can check
  against the full list, not just whatever's most memorable.

## Hindsight Bias

**What it is:** After learning the outcome, believing it was more
predictable beforehand than it actually was — "obviously that was going to
break."

**How it shows up:** A postmortem concludes "we should have known this
config change was risky" when, at the time, nothing distinguished it from
dozens of similar changes that had gone fine.

**Warning signs:**
- Postmortem language uses "obviously" or "should have known" without
  identifying a specific signal that was available and ignored at the time.
- The action items focus on blaming judgment rather than fixing the gap
  in information, tooling, or process that made the outcome hard to
  foresee.
- People who didn't predict the outcome beforehand now say they "had a bad
  feeling about it."

**Mitigation:**
- In postmortems, reconstruct exactly what information was available at
  the decision point — not what's known now.
- Replace "should have known" with "what signal, if we'd had it, would have
  changed the decision" — and then go build that signal.
- If nobody flagged the risk beforehand, treat that as data about the
  detection gap, not about individual judgment.

## Curse of Knowledge

**What it is:** Once you understand something, it becomes hard to imagine
what it's like *not* to understand it — making it hard to explain clearly
or to guess where someone else will get stuck.

**How it shows up:** A senior engineer writes a runbook step as "restart
the service the normal way," which is unambiguous to them and useless to
whoever's on call at 3 a.m. without that context.

**Warning signs:**
- Documentation uses "obviously," "just," or "simply" before a step that
  isn't obvious to someone without the author's background.
- A runbook or doc has never actually been followed step-by-step by someone
  unfamiliar with the system.
- Explanations skip the step that seems "too basic to mention" — which is
  often exactly the step someone gets stuck on.

**Mitigation:**
- Have someone outside the system's core maintainers try to follow the
  runbook/doc literally, and fix every point they hesitate at.
- Replace vague verbs ("just restart it") with the exact command or link.
- Write incident docs assuming the reader is competent but has zero
  context on this specific system.

## Fundamental Attribution Error

**What it is:** Attributing someone else's mistake to their character or
carelessness, while attributing your own mistakes to circumstances.

**How it shows up:** "They pushed straight to prod without testing" (read
as carelessness) vs. "I skipped the test run because the deploy window was
closing" (read as a reasonable response to pressure) — for the same class
of action.

**Warning signs:**
- Incident writeups describe what a person did ("engineer deployed without
  review") more than what the system allowed or encouraged them to do.
- Different tone is used for "our" mistakes ("under time pressure, we...")
  vs. "their" mistakes ("they didn't...").
- Action items are about a specific person doing better next time, rather
  than about the process or system that made the mistake easy to make.

**Mitigation:**
- In postmortems, default to blameless language: describe the situation
  and system, not the person's judgment or character.
- Ask "would a careful, competent person in this exact situation have been
  likely to make the same choice?" — if yes, it's a systems problem.
- Fix the system (guardrails, defaults, checks) before or instead of
  relying on individuals being more careful.
