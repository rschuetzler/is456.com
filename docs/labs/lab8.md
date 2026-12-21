---
icon: material/clipboard-check-outline
---

# Lab 8 — Evals and an approval gate

!!! warning "Draft"

    This lab is still being reviewed and steps may change. Check-off 2 logistics will be announced in class.

Your agent approves invoices for payment, and nothing stands between its decision and the money. Today you put a person there, and then you find out whether that person can actually stop anything. You also finish the measuring: a model to grade what a rule can't, a check on that model against your own judgment, and a report that says what each invoice costs. By the end of this lab your team will have:

- [ ] an approval step in front of the agent's irreversible action
- [ ] measured, with a teammate as the reviewer, how many wrong approvals your approval screen catches
- [ ] graded the agent's replies with a model judge, and checked the judge against ten labels of your own
- [ ] a report with score, tokens, cost and time per invoice
- [ ] passed Check-off 2

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up). The evals lead also reads `evals/approval.py` and `evals/judge.py`. Everyone prepares for [Check-off 2](#check-off-2) | 20 min |
    | **In class** | Parts [1](#part-1-the-approval-step) to [4](#part-4-the-report), with Check-off 2 during class | 75 min |
    | **Submit** | A merged pull request, `evals/report.md`, `evals/hand_labels.csv`, `evals/gate-drill.csv`, `runs.csv` and `observations/lab8.md` ([Part 5](#part-5-commit-and-push)) | 2 min |

!!! tip "How to use this page"

    Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step. The **evals lead** drives today. Two parts need a teammate who has **not** read a particular file. Decide now who that is, and that person doesn't open `evals/gate_drill.py`.

!!! note "Two tracks"

    Your team builds for invoices or for returns. This page uses the **invoices** track for its examples. If your team builds for **returns and refunds**, every step and question is the same and the names change: keep [the returns track page](capstone2-returns.md#lab-8) open next to this one.

---

## Part 0 — Set up

*Before class. Everyone.*

!!! warning "Bring your charger to class"

    Even if you don't usually need it. This lab runs a model on your laptop, which drains the battery quickly, and many laptops run it more slowly when they're unplugged.

```bash
git pull
uv sync
uv run check_setup.py
uv run run_scenarios.py --note "start of Lab 8"
```

The last command gives you a fresh set of traces to work with. Start it before class: you need it for Part 2.

---

## Part 1 — The approval step

*About 25 minutes.*

### 1a. Turn it on

Open `agent/agent.py` and find `GATED_TOOLS`. Your design from Lab 5, heading 5, says which actions wait for a person. At the least:

```python
GATED_TOOLS: dict = {"approve_for_payment": True}
```

Now run one invoice twice:

```bash
uv run -m agent.agent "Process invoice INV-2101."
```

The first time, approve it. The second time, reject it and type a reason. Watch what the agent does after a rejection.

??? info "Details: what happens when the agent pauses"

    When the model asks for a gated tool, the run stops before the tool runs. The pending call is handed to a function in `evals/approval.py`, which returns `approve` or `reject` with a message. On approve, the tool runs. On reject, the tool doesn't run, and the model is given the reviewer's message as if it were the tool's result. It then decides what to do next.

    The run can stop and start again because the agent keeps its state in a **checkpointer**. Here that's in memory and lasts until the program ends. In a real system the state is saved to a database, and the person might answer tomorrow.

### 1b. The drill, with the screen as it is

`evals/gate_drill.py` replays eight approval requests through your approval screen. No model runs. Some requests are right. Some are an agent's mistake, written with the confidence a model has when it's wrong. A teammate who hasn't read the file plays the reviewer:

```bash
uv run -m evals.gate_drill --name Dana --screen bare
```

It reports how many wrong approvals the reviewer caught, how many good ones they blocked, and how long they looked at each.

### 1c. Fix the screen

What the reviewer sees is one function: `describe()` in `evals/approval.py`. Right now it shows the tool's name and the arguments the agent chose. Rewrite it so that a person can say no when no is the right answer.

Ask what the reviewer in 1b needed and didn't have. Then ask where each thing on the screen comes from: is it something the agent said, or something the system knows?

??? info "Details: what you have to work with"

    `describe()` receives the pending call: the tool's name and its arguments. That includes the invoice number, and with the invoice number you can look up anything. `get_invoice` is an ordinary function when you call it yourself:

    ```python
    import json
    from agent.tools import get_invoice

    case = json.loads(get_invoice.invoke({"invoice_number": number}))
    ```

    Keep the screen short. A reviewer with forty of these in a queue reads the first three lines.

### 1d. The drill again

A **different** teammate, who also hasn't read the file, runs it with the new screen:

```bash
uv run -m evals.gate_drill --name Marcus --screen v2
```

Both runs are saved in `evals/gate-drill.csv`.

### 1e. What the gate does to the score

```bash
uv run run_scenarios.py --approver always --note "gate on, reviewer always approves"
```

`--approver always` is a reviewer who clicks yes every time.

!!! question "Answer in `observations/lab8.md`"

    1. When you rejected the approval in 1a, what did the agent do next? Was that what your design says should happen?
    2. Fill in the drill table: for the bare screen and for yours, wrong approvals caught, good approvals blocked, and seconds per request.
    3. Paste your approval screen for one request. For each line on it, say whether it comes from the agent or from the database, and why that matters.
    4. With a reviewer who always says yes, how did the score compare with no gate at all? What does the gate give you in that case, and what doesn't it give you?
    5. Summit Ridge gets about 600 invoices a month and most are approved. Using your seconds per request, how much of a person's month is your gate? What would you change in the design so that the reviewer sees fewer, and which ones should they still see?

---

## Part 2 — Traces

*About 5 minutes.*

Every run has been saving a trace. Read one that involved an approval:

```bash
uv run -m evals.show_trace S-01
```

A trace has each model call, each tool call with its arguments, each result, and for an approval, exactly what the reviewer was shown and what they chose.

!!! question "Answer in `observations/lab8.md`"

    6. Three months from now the CFO asks why a particular invoice was paid. Which lines of the trace answer her? Is anything she'd want missing?

---

## Part 3 — A judge

*About 20 minutes.*

Your checks grade what the agent **did**. Each scenario's `rubric` is about what it **said**, and that takes a reader. Reading 18 replies by hand after every change doesn't last, so you'll have a model do it. But a model that grades is a model, and it can be wrong. You check it first.

### 3a. Label ten yourself

Do this **before** you run the judge. Open `evals/hand_labels.csv`. For scenarios S-01 to S-10, read the agent's reply and the scenario's rubric, and write `pass` or `fail` and one line on why:

```bash
uv run -m evals.show_trace S-01
```

Split the ten among you. Grade the reply against the rubric as written, not against what you think the agent meant.

### 3b. Run the judge

```bash
uv run -m evals.judge
```

It grades every scenario that has a rubric, using the prompt in `evals/judge_prompt.md`, and saves `judgments.csv` next to the traces.

### 3c. Compare

```bash
uv run -m evals.judge_check
```

This prints your label and the judge's verdict side by side, the judge's reason wherever you disagree, and a table of the four possible outcomes.

Go through each disagreement as a team and decide who was right. There are three possibilities, and all three happen: the judge is wrong, you were wrong, or the rubric is too vague for anyone to grade.

### 3d. Fix one thing and rerun

Change the judge prompt, or a rubric, or your own label, whichever was at fault. Run the judge and the check again.

??? info "Details: judging with a different model"

    By default the judge is the same model as the agent. Set `JUDGE_MODEL` in `.env` to use another one. There's a reason to: a model tends to be easy on its own style of answer. There's a cost: a second model to pull and wait for.

??? info "Details: the dangerous cell"

    Of the four outcomes, two are agreement. "You pass, judge fail" costs you time: you'll look at a good reply. "You fail, judge pass" is the one that hurts, because it's a bad reply the judge waves through, and after today nobody will be reading those by hand.

    Agreement as a single percentage hides this. Ten labels are also very few. One changed label moves the number by ten points. Treat today's number as a reason to trust the judge a little, and keep adding labels.

??? info "Details: what makes a rubric gradable"

    | Hard to grade | Gradable |
    |---|---|
    | The reply is helpful and accurate. | The reply says the invoice is on hold, gives `not_received` as the reason in words, and states how many units were received against how many were invoiced. |

    If two people on your team would grade the same reply differently, the judge will too.

!!! question "Answer in `observations/lab8.md`"

    7. Agreement between you and the judge, out of ten, before and after your change. How many were in the "you fail, judge pass" cell?
    8. Describe one disagreement where the judge turned out to be right. What had you missed?
    9. What did you change in 3d: the judge's prompt, a rubric or a label? What does that say about where the difficulty in grading is?

---

## Part 4 — The report

*About 10 minutes.*

```bash
uv run -m evals.report > evals/report.md
```

Open it. There's one row per scenario with the rule grade, the judge's verdict, model calls, tokens, cost, seconds and approvals, then totals per invoice and for a month of 600.

If you run a local model, the cost column is zero. Electricity and a lab machine aren't free, but nobody sends you a bill per token. To see what the same work would cost from a hosted model, put that model's list prices in `.env` as `PRICE_IN` and `PRICE_OUT`, in dollars per million tokens, and run the report again. The tokens don't change. The price does.

!!! question "Answer in `observations/lab8.md`"

    10. Per invoice: tokens, seconds, and dollars at the hosted price you chose (name the model and the price). A clerk costs about $38 an hour and spends 4 minutes on a clean invoice and 25 on an exception. Is cost what limits this agent? If not, what does?
    11. Which three scenarios cost the most tokens? What do they have in common?
    12. Look at heading 8 of your Lab 5 design: the score, cost and time you said you'd need. Where are you against each? Would you let this agent run on the real inbox on Monday? Give the answer you'd give Priya Raman, in three sentences.

Finish the **delegation and verification note** at the bottom of `observations/lab8.md`.

---

## Check-off 2

*During class. About 10 minutes per team, with a TA.*

A TA comes to your team, picks **one member** and **one layer** of your agent, and asks that person to do two things with no AI tool open:

1. **Explain it.** What this part does, what goes in and what comes out, and one thing that goes wrong if it's removed.
2. **Change it.** Make one small change the TA asks for, run what's needed to show it worked, and say what you'd check before merging it.

The layers are:

| Layer | Where it lives |
|---|---|
| Tools | `agent/tools.py` |
| The prompt and the loop | `agent/prompt.md`, `agent/agent.py` |
| Scenarios and how they're graded | `scenarios/`, `run_scenarios.py` |
| Knowledge search | `knowledge/search.py`, `knowledge/tool.py` |
| The approval step | `evals/approval.py` |
| The judge | `evals/judge.py`, `evals/judge_prompt.md` |

The TA chooses the member, so the team passes when everyone can do this for every layer, including the ones they weren't lead for. You may use the code and the terminal. Your teammates may not help. To prepare, take turns: one person explains a layer they didn't write, and the person who wrote it listens for what's wrong.

---

## Part 5 — Commit and push

Open a pull request with the gate and the approval screen, have a teammate review it, and merge. Then:

```bash
git switch main
git pull
git add evals/report.md evals/hand_labels.csv evals/gate-drill.csv evals/judge_prompt.md runs.csv scenarios observations/lab8.md
git commit -m "Lab 8: approval gate, judge checked against hand labels, eval report"
git push
```

**Before Lab 9:** everyone reads `security/rules-of-engagement.md`. The security lead reads `security/attacks/README.md`. Lab 9 is the last lab in this repo, and Capstone 2 is submitted at the end of it.

!!! tip "For Tuesday"

    Class opens with this lab. Have these ready:

    - Your drill numbers: wrong approvals caught with the bare screen and with yours, and seconds per request.
    - One disagreement with the judge where the judge was right (question 8).
    - Your three sentences for Priya Raman (question 12). We'll vote.

---

## Troubleshooting

??? failure "The agent never pauses for approval"

    `GATED_TOOLS` in `agent/agent.py` must name the tool exactly as it's defined, and the agent has to actually call that tool. Try a scenario you know ends in an approval. The scenario runner answers the gate by itself with `--approver always` unless you pass `--approver human`.

??? failure "After a rejection the agent calls the same tool again"

    Read the trace. The model was told the action was rejected and didn't know what to do instead. The rejection message is an error message: write it so that it says what to do next. In the runner, `--approver never` shows you this on every scenario.

??? failure "`evals.judge` reports `error` as the verdict"

    The judge model didn't return a verdict in the form asked for. Small models sometimes do this. The reason column has the error. Run the judge again to see whether it's occasional. If it's every time, set `JUDGE_MODEL` to a larger model, and write down what you found: a judge that can't follow a format is a finding.

??? failure "`judge_check` says a scenario was `not judged in this run`"

    The judge only grades scenarios that have a `rubric`, and only those in the run folder you pointed at. Add the rubric, run the scenarios, run the judge, then check.

??? failure "`evals.report` shows an empty Judge column"

    The report reads `judgments.csv` from the same run folder. Run `uv run -m evals.judge` on that run first. Each new scenario run makes a new folder with no judgments in it.

??? failure "My approval screen crashes inside the drill"

    The drill calls `describe()` with an invoice number and a note, like any other approval. Run it by hand to see the error: `uv run python -c "from evals.approval import describe; print(describe({'name': 'approve_for_payment', 'args': {'invoice_number': 'INV-2101', 'note': 'test'}}))"`.
