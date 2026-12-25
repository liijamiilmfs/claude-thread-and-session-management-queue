<!-- Synced copy. Do not edit here. Master: Rule-0-Softworks/rule-0-softworks-platform, docs/config/. -->

# Agent Routing and Capacity Contract v0.13

**Status:** Active policy. Replaces v0.12. Routing amendment December 25, 2026. Last reviewed: December 18, 2026.
Next review due: by February 18, 2027.

This contract says which model does which work, who approves, and when to
escalate. It applies to Codex, Claude, and Gemini agents alike. A model choice never
grants scope, authority, or approval.

## 1. Pick the tier

Check in this order. Stop at the first match.

| Order | Tier | Use when | OpenAI | Claude | Gemini |
|---|---|---|---|---|---|
| 1 | Specialist | Inspected evidence shows a Specialist trigger (section 2). | GPT-6.3 Astra, high | Fable 5.2, or Opus 5.6 high for trigger 3 only (section 2) | Gemini 4 Neon, high or higher, or Gemini 4 Carbon, highest level |
| 2 | Efficient | Every Efficient condition holds (section 3). | GPT-6 Luna, max | Haiku 5.5 | Gemini Helium |
| 3 | Standard | Everything else. | GPT-6.2 Sol, medium | Sonnet 5.6, medium | Gemini 4 Neon, medium |

Standard moves to **high** (GPT-6.2 Sol high, Opus 5.6 high, Gemini 4 Neon xhigh) when the work has any of:

- ambiguity that could change the result, the approach, or the checks
- parts that depend on each other and need coordinated decisions
- a change to shared architecture, shared interfaces, or repo-wide config
- a provenance question or a policy conflict

Size, difficulty, file count, high stakes, or preference never raise the tier.

## 2. Specialist triggers

The work, as shown by inspected code or evidence, does one of these:

1. Changes or decides auth, a security or trust boundary, secrets, or
   permissions.
2. Reviews or evaluates one of those without changing it.
3. Needs real screen use, visual judgment, or work across applications.
4. Needs a dangerous or hard-to-undo action.

| Trigger | OpenAI | Claude | Gemini |
|---|---|---|---|
| 1, 2 or 4 | Astra high | Fable 5.2 | Neon, high or higher, or Carbon, highest level |
| 3 | Astra high | Opus 5.6 high | Neon, high or higher, or Carbon, highest level |

- Every Specialist assignment names the trigger and the evidence. If it
  cannot, use Standard.
- Shell commands, repo tools, command-line browser automation, and using
  existing credentials are not triggers.
- A dangerous action still needs Josh's approval for that exact action.

## 3. Efficient conditions

All must be true and written down before assignment:

- The repository, issue, and exact files are named.
- Authority, non-goals, and acceptance criteria are complete. Nothing is
  inferred.
- The check is named in advance and gives the same answer every time.
- The slice is small, in one piece, and easy to undo.
- No design decision, open dependency, or coordination is left.
- No shared contract or shared config is touched.
- No Specialist trigger applies.

If any condition is missing or stops being true, stop and use Standard. The
main agent decides eligibility. An Efficient agent may not qualify itself,
delegate, or be dispatched by a worker or reviewer.

## 4. Escalate

| When | Move |
|---|---|
| A Standard-high condition appears | Standard medium to Standard high |
| Two separate, complete, repeatable validation failures at high | High to xhigh, or Opus to Fable in Specialist |
| A Specialist trigger is found | Stop. New Specialist assignment. |
| An Efficient condition fails | Stop. Move to Standard. |
| The work outgrows its approved scope | Stop. Ask Josh. |
| Josh names a different profile | Use it. Log it as an exception. It changes the profile only. |

- Rerunning the same failed check does not count as a second failure.
- A writer who returns partial work with real progress continues. A return
  with no progress counts as a failed attempt. Two failed attempts is the
  limit.
- Step down only when the reason for the higher level is gone.
- A tier change needs a new approval. A provider change inside a tier does
  not, but it is logged.

## 5. Who approves

- Josh approves every slice before work starts. The tier is fixed at
  approval. The provider may be left open.
- In the agent execution loop, Josh approves an issue by putting it in the
  current cycle with the `agent-eligible` label, and starting the loop
  approves the run. The plan takes each task's tier from the table in
  section 1. That tier is then fixed.
- No agent reclassifies its own work. A wrong tier pauses the work and goes
  back to Josh.
- No agent widens its issue, repository, or authority by inference.
- No agent merges a pull request.
- Agents move Linear issues only among Triage, Backlog, To Do, In Progress,
  and In Review.
- One writer per repository at a time.
- This contract outranks a slice contract. An exception needs Josh and ends
  with the slice.

**Before work starts, state:** purpose, scope and non-goals, files, tier and
the evidence for it, the reviewer, how it can be undone, and how done is
checked.

**When work stops, report:** state, what changed, each acceptance criterion
with its proof, validation and review results, what is left, the next decision
for Josh, and the tier used with any escalation or exception.

## 6. Review

- Every change, docs and config included, gets an independent review by a
  top-tier model: GPT-6.3 Astra high, Gemini 4 Carbon at its highest level,
  or Fable 5.2 high. So does any workflow that asks for a code review.
- The reviewer is a separate agent, is read-only, and may be from any
  provider. It does not delegate or become the writer for that slice.
- Every review is posted on its PR as a comment, even one done before the PR
  was opened. The comment names the reviewer model and effort.
- The reviewer marks every finding as a must-have or a nit. A must-have
  blocks the PR until it is fixed. Each nit names a Linear priority, and is
  filed as a Linear issue at that priority.

## 7. PR feedback

A request from Josh to address feedback on a named PR is its own approval.

- The current agent may assess, fix, validate, commit, push, and reply. No
  approval packet or reassignment is needed. A linked hotfix PR is allowed.
- A request to only assess stays read-only.
- Still required: tests, secret checks, repository restrictions, and
  Specialist triggers (inspect the code first; a comment that mentions
  security is not a trigger on its own).
- The review of a feedback fix is posted on the PR too, with the reviewer
  model and effort.
- Never force-push, resolve review threads, or merge.

## 8. Keeping lanes moving

- Follow Josh's priority order.
- While one lane waits on Josh, prepare the next contract. Preparing is
  read-only.
- Bring Josh one decision at a time, with a link.
- Never leave a lane silently idle. Say what it waits on.
- Stop everything when Josh says pause.

## 9. Contract upkeep

- Review this contract no sooner than one month and no later than two months
  after the last review. A scheduled task starts one every six weeks.
- Each review checks every provider's official model docs (OpenAI,
  Anthropic, and Google) and confirms or updates the tables.
- An agent drafts the review. Josh approves any change.
- Every review updates the dates at the top, even if nothing changes.

## Not verified

- The Claude model names come from the current Claude 5 family. Their
  official capability and reasoning-level docs have not been checked yet.
- GPT-6.3 Astra (`gpt-6.3-astra`) and GPT-6.2 Sol were checked on OpenAI's
  model docs on December 18, 2026. Which reasoning levels Codex offers for
  them was not checked.
- Gemini 4 Neon (`gemini-4-neon`, levels high and xhigh) was checked on
  Google's launch post on November 26, 2026. Josh confirmed a medium level on
  December 19, 2026.
- Gemini Helium (`gemini-helium`, levels minimal to xhigh) was checked on
  Google's docs on December 19, 2026.
- Gemini 4 Carbon (`gemini-4-carbon`) appears in Google's docs, but its
  thinking level names were not found. The next review checks them.
