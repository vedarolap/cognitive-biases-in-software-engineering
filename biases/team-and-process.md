# Team & Process

## Groupthink

**What it is:** A group converges on agreement to preserve harmony or
momentum, suppressing dissenting views that might have improved the
decision.

**How it shows up:** In an architecture review, one senior voice states a
preference early, and the rest of the discussion becomes everyone finding
reasons to agree, rather than independently stress-testing the idea.

**Warning signs:**
- Disagreement drops sharply after a senior or vocal person states a
  position.
- Meetings end in fast, unanimous agreement on decisions that are actually
  hard and consequential.
- Someone privately voices doubts after the meeting that they didn't raise
  in the room.

**Mitigation:**
- Collect opinions in writing before the discussion, so early spoken
  opinions can't anchor the group.
- Assign a rotating "designated dissenter" whose job is to argue the other
  side, regardless of their real opinion.
- Explicitly ask the quietest people in the room for their view before
  closing the decision.

## Bandwagon Effect

**What it is:** Adopting a tool, pattern, or opinion because it's popular
or trending, rather than because it's been evaluated against your actual
needs.

**How it shows up:** A team migrates to a new framework because "everyone's
using it now" and it's all over conference talks, without a concrete list
of problems the migration is meant to solve.

**Warning signs:**
- The stated justification references popularity or buzz ("it's what
  everyone's doing now") rather than a specific problem it solves for this
  team.
- Nobody can name the current pain point the new tool addresses, or the
  cost of not switching.
- Adoption timing tracks industry hype cycles more closely than internal
  need.

**Mitigation:**
- Require a written list of specific current pain points a new tool/pattern
  is meant to solve before adopting it.
- Separate "this is popular" from "this is a good fit for our constraints"
  as explicitly different questions.
- Let one team pilot and report back with real numbers before a
  wider rollout.

## Status Quo Bias

**What it is:** Preferring things to stay as they are, and treating the
current default as safer than it actually is, simply because it's already
in place.

**How it shows up:** A clearly outdated on-call rotation or deploy process
persists for years because "that's just how we do it here," even though
nobody would design it that way if starting fresh today.

**Warning signs:**
- The main justification for keeping a process is that it's the existing
  one, not that it's still the best option.
- Proposals to change it are met with friction disproportionate to the
  actual cost of trying the change.
- "If we were designing this today, would we choose it?" hasn't been asked
  in a long time.

**Mitigation:**
- Periodically (e.g. every 6-12 months) ask of core processes: "if we were
  starting from scratch, would we choose this?"
- Make the cost of the status quo explicit and visible (time spent,
  incidents caused), not just the cost of changing it.
- Run small, reversible trials of alternatives instead of treating change
  as all-or-nothing.

## Survivorship Bias

**What it is:** Drawing conclusions from the visible "survivors" of a
process while ignoring the failures that didn't make it into view.

**How it shows up:** "Our code review process works great" — based on
looking at the PRs that shipped cleanly, while ignoring the bugs that
reached production because the reviewer missed them, which never get
traced back to a review gap.

**Warning signs:**
- Success is measured only by looking at completed/shipped work, with no
  visibility into what was abandoned, rejected, or missed.
- A process is judged "working" using examples that were, by definition,
  selected for having gone well.
- Postmortems for production bugs rarely ask "did review have a chance to
  catch this, and why didn't it?"

**Mitigation:**
- When evaluating a process, deliberately look for the failures it didn't
  catch, not just the successes it's associated with.
- Trace production incidents back through the process (review, testing,
  staging) to find where they should have been caught but weren't.
- Ask what you'd see if the process were actually failing quietly — then
  check for that, rather than for evidence it's working.
