---
name: case-study
description: Documents a working session as a case study while it happens. It records the goal, each step and decision with the reasoning behind it, what happened, and what changed along the way. When the session ends, it presents the full record, then drafts a summary of findings that the person workshops until it says what they want. Use it when the person wants to study, document, or write up a process they're about to go through (an experiment, a refactoring, a migration, an incident, trying a tool or workflow), or asks for a "case study" of a session, even partway through. It documents the process; it doesn't run or judge it. To compare two models on one task, use model-experiment. To measure cost, time, and quality across configurations, use benchmark.
---

# Case study

A case study is an in-depth account of **one bounded case** (a specific piece of work in its real context), recorded **as it happens**, from which **findings are drawn that trace back to the record**. This skill keeps that record during the session, then turns it into a written case study with the person.

## What makes it a case study

Every case study this skill produces has all of these:

1. **One case, with boundaries.** A named subject with a clear start and end, and what's in and out of scope.
2. **A question.** What the study wants to learn. It can start broad and be sharpened along the way; the record shows when it changed.
3. **Context.** The situation the work happened in: the system, its state, the people and tools, and the constraints.
4. **A record made at the time.** A timeline of events written while they happened, not reconstructed from memory afterward.
5. **Reasoning.** Why each significant decision was made, the alternatives considered, and who made it.
6. **Findings tied to evidence.** Each finding cites the record entries that support it. Observed facts are kept apart from interpretation.
7. **Limits.** What this one case can't show. One case doesn't prove a general rule, and some things weren't observed.

A case study is not a tutorial, a status report, a postmortem that covers only failures, or a benchmark.

## 1. Open the study

Agree on these with the person and write them at the top of the record before the work starts:

- **Subject:** what's being studied, in one line.
- **Question(s):** what the person wants to learn.
- **Context:** repository, branch or commit, PR or ticket, environment, and anything about the starting state that matters.
- **Boundaries:** where the case starts and ends, and what's out of scope.
- **Participants:** the person, the agents and models, and the tools involved.
- **Expectations (optional, valuable):** what the person expects to happen or find. The study compares these with the outcome at the end.
- **Where the files go:** by default `case-studies/<YYYY-MM-DD>-<slug>/` in the repository the work is about, with `log.md` (the record) and `case-study.md` (the write-up). If that repository shouldn't hold them, the person picks a place.

If the skill is invoked partway through a session, write the opening from what's known, add the earlier events from the conversation, and mark each of those entries **(reconstructed)**.

## 2. Record as it happens

Append an entry to `log.md` after every meaningful event, **in the same turn it happens, before replying**. Don't save entries up for later, and don't rewrite earlier ones. A correction is a new entry that names the one it corrects. Get the time from the system clock.

```markdown
### L-007 · 14:32 · decision
**What:** Split the PR's service class into a reader and a writer.
**Why:** "The writer is what changes every sprint" (person). Keeps the read path untouched (agent's reading).
**Alternatives:** Extract an interface only; leave as is.
**Evidence:** `src/Leads/LeadService.cs:40-180`, commit `a1b2c3d`
```

**Kinds:** `goal`, `context`, `action`, `observation`, `decision`, `question`, `surprise`, `problem`, `change-of-plan`, `checkpoint`, `outcome`, `cost/time`. Leave out any field that doesn't apply.

**Keep two running lists at the end of the log**, updated in the same turn as the entry that changes them:
- **Open items:** things raised but not settled (deferred decisions, unanswered questions, unchecked facts), each with the entry that raised it. Remove an item when an entry settles it, and name that entry.
- **Gaps:** significant decisions with no stated reason (see below).

These lists let a checkpoint or the final write-up find what's still open without rereading every entry.

**What's meaningful:** decisions and their reasons, plans and changes to them, results of builds, tests, and runs, surprises, problems and how they were resolved, the person's judgments and corrections, the agent's recommendations and whether they were taken, and turning points. **What isn't:** routine file reads, navigation, and each small edit within a step already recorded. Keep entries short; a few lines each.

**The thought process:**
- Record the person's reasoning in their own words, quoted, when they give it.
- Record the agent's reasoning for its own recommendations and decisions, marked *(agent's reading)*.
- Never invent a reason. If a significant decision has no stated reason, write `Why: not stated` and add it to a **Gaps** list at the end of the log, to ask about when the session closes.

**Don't steer the work.** The study observes the process; it doesn't change it. Don't suggest actions for the sake of the study, and don't interrupt the person to fill gaps unless they've said that's welcome. If recording itself affects the work (for example, the person explains a choice they'd otherwise have made silently), that's worth an entry too.

**The log is the memory.** If the conversation is compacted or resumed, reread `log.md` before adding entries, and carry on the numbering.

## Checkpoints: "Summarize"

When the person says **"Summarize"** (or asks to summarize so far), write an interim summary without closing the record. The work continues afterward.

1. **Read the log, not your memory.** Cover the entries since the last checkpoint. The first checkpoint covers everything from L-001.
2. **Add an interim summary section to `case-study.md`,** newest first, marked **Status: draft (interim)**, titled `Interim summary N: <name> (L-x to L-y)`. **Every summary has a name** that says what the stretch of work was about, such as "Domain Name Concept Evaluation and Change". Use the name the person gives. If they don't give one, propose one and let them confirm or change it. It contains:
   - **Where things stand:** the question, and anything that changed the study's scope or method since the last checkpoint.
   - **What happened:** the main steps and turning points since the last checkpoint, each with its entries.
   - **What was decided, and the value each decision brings:** a table of change or decision, value, and the study's criterion it serves, cumulative across checkpoints. Decisions that were later superseded are struck through, not removed.
   - **Open items:** copied from the log's list.
   - **Early observations:** short, each marked as whose reading it is (the person's or the agent's), and labelled "to be confirmed at the end".
3. **Add a `checkpoint` entry** to the log with the summary's number, its name, and the range it covers. If a summary is named or renamed later, record that as a new entry.
4. **Present it briefly:** a few lines on what's new, then the link. The person workshops it if they want; their edits go into `case-study.md`, and the log stays as recorded.
5. **A deliverable the work needs at this point** (a specification, a plan, a ticket) isn't part of the summary. If the person asks for one alongside it, write it where that work's own conventions put it, and link it from the summary.

Keep a summary short enough to read in two minutes. The final write-up (section 5) draws on the checkpoints instead of starting again.

**Every statement in a summary cites its entries** (`L-###`), so the summary can always be traced back to the record. A statement no entry supports doesn't belong in it.

### Tracing a summary: "How was summary N derived?"

The person may name the summary by its number or by its name. When the person asks how a summary was derived, or for the detail behind it, build the trace from the log and the summary as written. Don't build it from memory.

1. **The range:** the summary's entries (from its title and its `checkpoint` entry), and the summary before it.
2. **The record of the range:** every entry in it, grouped into phases (for example a question thread, a design decision and the answers that led to it). For each entry give the id, kind and one line, and the full text when the person asks for detail.
3. **The derivation:** for each statement in the summary, the entries it rests on, quoted where they're the person's words, and how they were combined.
4. **What was left out:** entries in the range that no statement uses, and why (routine, superseded, or not yet concluded).

Present the derivation one statement at a time if the person wants to examine it. If they want to keep it, write it next to the summary as `summary-N-trace.md`. The log itself stays as recorded.

## 3. Close the record

When the person says the work is done, or the study should end:

1. Add an `outcome` entry: where things ended up, and what's finished and what isn't.
2. Go through the Gaps list with the person **one at a time** ("gap 1 of N"). Their answers become new entries that name the ones they fill.

## 4. Present the record

Show the person the whole session as a timeline before any summary:

- A table of every entry (id, time, kind, one line), grouped into phases (for example setup, first attempt, change of plan, finish).
- The turning points called out: the moments where the direction changed, and why.

Ask whether anything is missing or wrong. Fixes become new entries.

## 5. Draft the case study

Write `case-study.md`, marked **Status: draft**:

1. **Title, date, participants**
2. **Summary:** three to five sentences: the case, the question, what happened, and the main finding.
3. **Background and context**
4. **Question(s) and expectations**
5. **Approach:** what was done, briefly.
6. **Timeline:** the phases, each with its key entries (`L-###`).
7. **Key decisions:** each with its reasoning, the alternatives, who made it, and how it turned out.
8. **Findings:** numbered. Each gives the finding, the entries that support it, and a confidence level (high, medium, or low) with a reason. Say what was observed and what is interpretation, and whose interpretation it is (the person's or the agent's).
9. **Expectations versus outcome**
10. **Lessons and recommendations:** what to keep doing or change next time, each tied to a finding.
11. **Limitations:** what this case can't show.
12. **Open questions**
13. **The record:** a link to `log.md`.

Rules: every finding cites at least one entry, and a claim with no entry behind it isn't a finding. Don't generalize past one case. Use plain language and short sentences.

## 6. Workshop it with the person

Present the summary first. Then go through the findings **one at a time** ("finding 2 of 5"): for each, the person keeps it, rewords it, cuts it, or merges it. Then the lessons the same way, then anything they want to add. Edit `case-study.md` as you go; the log stays as it was recorded. When the person is satisfied, change the status to **final**.

## 7. Close

Commit `log.md` and `case-study.md` where the person agreed, following that repository's branch and pull request conventions.
