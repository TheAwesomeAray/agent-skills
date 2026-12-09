---
name: model-experiment
description: Runs the same agent task on the same input with two different models, keeping everything else equal, then compares the two results item by item and walks the person through every disagreement, so they can judge which model suits that agent. Use it when the person asks to compare, try out, or "see how two models differ" on a real task (an audit, a review, a plan, an implementation), or before changing the model an agent is tuned for. It's a single paired, qualitative comparison; for repeated trials, cost and time statistics, or a scored report across many configurations, use the benchmark skill instead.
---

# Model experiment

One question: **for this agent and this kind of input, how do two models differ?** You run the same task twice, once per model, with nothing else changed, then compare the results with the person. The experiment changes nothing by itself. Adopting a model is the person's separate decision, and an agent's instructions are tuned to the model that runs them, so switching models means re-evaluating the agent, not just swapping a name.

The task can run anywhere: an agent harness's workflow (for example a software factory run), a subagent, or a plain session with a prompt. The steps below hold for all of them.

## 1. Set up with the person

Agree on these and write them down before starting anything:

- **The question:** which agent or task, which two models (full model ids), and what "better" means here. For example, for a test audit: grades that match the code, verdicts the person agrees with, actions worth taking.
- **The task and its input:** one set of instructions and one input, used **unchanged** by both runs.
- **Names** for the two runs, short, e.g. `<topic>-<model>`. If the harness turns names into folder names, keep them very short.
- **Where the comparison is saved** (see step 4).

## 2. Keep it fair: only the model differs

- **The same instructions and input,** byte for byte.
- **The same starting state:** the same commit, data, and files. Start both runs back to back and record the commit each started from; if they differ, restart the later one.
- **The same settings:** thinking or reasoning level, tools, permissions, and harness version. Don't change the harness between the two starts.
- **The same answers:** if either run asks the person something, give both the same answer in the same words.
- **The model really reaches the agent under test.** Check how the harness picks models: a per-run model option may not override an agent that names its own model, and may change other agents in the same run. If you can't make only the agent under test differ, stop and tell the person.

## 3. Run

Start both runs. Tell the person what's running, roughly how long it takes, and what it may cost. Don't accept, approve, or act on either run's output while the comparison is open.

## 4. Compare

Read both outputs in full, and the material they cite (code, documents, data). Write the comparison to a Markdown file the person agreed on, by default next to the runs' own records as `experiments/<date>-<topic>.md`:

- **Setup:** the question, the two runs, models, starting commit, settings, and where the instructions and input are.
- **Totals:** outcome, cost, duration, and the number of items each run covered. An item is whatever the agent judges or produces: a test, a finding, a criterion, a unit of a plan.
- **Coverage:** items only one run covered.
- **Agreement:** items both judged the same way.
- **Disagreements:** every item the runs judged differently, with both judgments and your own reading of the source: which is right, citing the location (e.g. `path:line`), or "can't tell". Never settle a disagreement by which model is supposed to be stronger.
- **Errors:** claims either run made that the source contradicts.
- **Usefulness:** briefly, what made one output easier or harder to act on.
- **What it suggests,** in two or three sentences. The person decides.

## 5. Review with the person

Present the totals first, then the disagreements **one at a time**, each with your reading and a recommendation, and say up front how many there are. Record the person's call on each in the comparison file, and end with their conclusion, also recorded.

## 6. Close

- Ask whether either run's output should be used for real. If so, finish that run normally; stop or discard the other.
- Otherwise stop or discard both.
- Commit the comparison file wherever the runs' records live.
