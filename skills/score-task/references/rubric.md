# Tempo assessment rubric - `assess-v1`

A shared, deterministic-facts-first rubric for `/tempo:assess`, `/tempo:how-am-i-doing`, and
`/tempo:score-task`. Pass `rubricVersion: "assess-v1"` to `record_analysis_run`.

The rubric turns Tempo's **facts** into a **judgement**. Tempo's dashboard shows only the facts;
this rubric is where the "how good" verdict is formed - always with citations and caveats, never
as a bare number pinned on a person.

## Dimensions
Score each dimension **Strong / Solid / Mixed / Thin** (a qualitative band, not a 0-100 number)
with a one-line finding and **at least one resolving citation** (a `sessionId` or PR URL).

1. **Focus & consistency** - attended focus hours and how evenly distributed. Long unbroken
   focus and steady day-to-day presence read well; erratic or near-zero attended focus reads
   thin. *Facts:* `org_summary.totals.focusHours`, `list_sessions` durations, attendance.
2. **Leverage** - agent-hours per focus-hour, and whether the parallelism was *reviewed*
   (subagent-heavy sessions with attended focus) rather than fire-and-forget. High leverage is
   context, not a virtue by itself. *Facts:* `totals.leverage`, `subagentHeavy` flag.
3. **Low rework / thrash** - few repeated rewrites of the same work, low interruption rate,
   sessions that converge. *Facts:* `interruptedCount`, turns-vs-outcome, transcript reading.
4. **Friction** - API errors, tool failures, and interruptions that signal unclear prompts or a
   flaky setup. High friction is a process signal, not a character flaw. *Facts:* `apiErrorCount`,
   `interruptedCount`.
5. **Alignment to priorities** - did the window's work advance the org's stated
   `get_vision_and_priorities`? This is usually the most important dimension. *Facts:* repos and
   session titles vs the priority list; PRs merged (via `gh`).

## Overall read
Synthesize the dimensions into a short **band** (e.g. *Excelling / On track / Needs support*) and
a 2-3 sentence summary. The band is a communication aid, **not** a stack-ranking score - never
render it as `X/100` and never compare people with a single number.

## Mandatory caveats (include the ones that apply)
- **Deterministic facts only.** Tempo measures usage, cost, focus and friction - not code
  quality, correctness, or difficulty. Any quality claim must come from the live `gh` read.
- **Consent tier.** Sessions below the full tier have no readable transcript; findings there are
  metrics-only.
- **Sample size / window.** A short window or few sessions makes any read provisional.
- **Cost ≠ value; leverage ≠ virtue.** High spend can be the right call; low spend can be
  under-use. Frame numbers, don't moralize them.
- **One person's slice.** You only see what your visibility scope allows; don't generalize beyond
  it.
