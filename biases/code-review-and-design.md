# Code Review & Design

## Confirmation Bias

**What it is:** Looking for evidence that confirms what you already believe
about a design or piece of code, and glossing over evidence against it.

**How it shows up:** A reviewer who proposed the original architecture
reviews a PR that follows it, and reads the code looking for reasons it's
fine, rather than actively probing for the reasons it might not be.

**Warning signs:**
- The reviewer approves quickly when the code matches their own prior
  suggestion, and scrutinizes hard when it doesn't.
- Test cases only cover the scenarios the author already expected to work.
- A bug report is dismissed because "that shouldn't be possible given how
  we built it" without reproducing it first.

**Mitigation:**
- When reviewing your own idea's implementation, explicitly look for the
  strongest case *against* it before approving.
- Assign at least one reviewer who wasn't involved in the original design
  discussion.
- Write the test for the case you expect to fail, not just the case you
  expect to pass.

## Not Invented Here

**What it is:** Undervaluing an existing solution — a library, a pattern,
another team's service — for no reason other than that it wasn't built by
you or your team.

**How it shows up:** A team builds an internal retry/backoff utility from
scratch despite three well-maintained libraries already doing exactly that,
citing vague concerns about "our specific needs" that are never made
concrete.

**Warning signs:**
- The stated reasons for building in-house are generic ("more control,"
  "better fit") rather than tied to a specific, documented gap in the
  existing option.
- Nobody actually trialed the external option before rejecting it.
- The in-house version ends up re-implementing most of the external
  option's feature set anyway, more slowly.

**Mitigation:**
- Require a written list of specific, concrete gaps in the existing option
  before approving a build-from-scratch decision.
- Time-box a trial of the existing solution before committing to building
  one.
- Separate "not invented here, and that's fine because of X" from "not
  invented here, and that's the only reason."

## IKEA Effect

**What it is:** Overvaluing something because you built it yourself, out of
proportion to its actual quality or fit.

**How it shows up:** An engineer defends a homegrown internal tool long
after it's clearly become a maintenance burden, because they built it and
it represents real effort and pride, not because it's still the right
choice.

**Warning signs:**
- Attachment to a tool or approach is defended in terms of effort spent
  ("I built this over months") rather than current value delivered.
- Proposals to replace or retire something meet resistance mainly from
  whoever originally built it.
- The tool's problems are described as "rough edges to smooth out" long
  after the pattern of problems has become chronic.

**Mitigation:**
- Evaluate homegrown tools against the same bar you'd apply to adopting
  someone else's: would you choose this today, from scratch?
- Ask someone who didn't build the tool to assess it independently.
- Separate the discussion of "was this worth building" (sunk, not
  relevant) from "is this worth continuing to maintain" (the actual
  question).

## Bikeshedding (Law of Triviality)

**What it is:** Spending disproportionate time debating a trivial,
easy-to-have-an-opinion-about detail while a much more consequential
decision gets rubber-stamped.

**How it shows up:** A design doc's choice of a critical, hard-to-reverse
data model gets approved in one comment, while the PR implementing it
accumulates 40 comments about variable naming and import ordering.

**Warning signs:**
- Review comment volume is inversely related to the actual stakes of the
  decision.
- Everyone has an opinion on the topic being debated — that's usually a
  sign it's easy to have an opinion on, not that it's important.
- The consequential decision was approved fastest, with the least
  discussion.

**Mitigation:**
- Flag high-stakes, hard-to-reverse decisions explicitly in the PR/doc
  description so reviewers spend attention there first.
- Move style nitpicks to an automated linter/formatter so they never
  consume review discussion at all.
- If a thread on a minor point exceeds a handful of comments, take it out
  of the PR and resolve it separately.
