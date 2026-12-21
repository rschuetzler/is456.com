---
icon: material/robot-outline
---

# Lab 6 — Agent v1

!!! warning "Draft"

    This lab is still being reviewed and steps may change. Timings on the lab machines haven't been measured yet.

Last week your team designed an agent and wrote its tests. Today you build it and get the first score. The agent can already read: it can list the inbox, look up an invoice and look up the policy. What it can't do yet is act. You write the three tools that change the database, run your 15 scenarios, and then spend the rest of the class finding out why it failed the ones it failed. By the end of this lab your team will have:

- [ ] written the agent's three write tools, tests first, on a branch, with a pull request
- [ ] a baseline score, token count and time for your 15 scenarios
- [ ] read every failure and sorted each one by cause
- [ ] made at least three changes, one at a time, with the score after each
- [ ] seen what a half-finished run leaves behind in a database the agent can write to

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up). The tools lead also reads `agent/tools.py` and `agent/agent.py` | 15 min |
    | **In class** | Parts [1](#part-1-run-the-skeleton) to [5](#part-5-what-write-access-changes) | 75 min |
    | **Submit** | A merged pull request with the tools and tests, `runs.csv`, and `observations/lab6.md` ([Part 6](#part-6-commit-and-push)) | 2 min |

!!! tip "How to use this page"

    Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step. The **tools lead** drives today. Everyone else reviews, runs scenarios on their own machine and reads traces.

!!! note "Two tracks"

    Your team builds for invoices or for returns. This page uses the **invoices** track for its examples. If your team builds for **returns and refunds**, every step and question is the same and the names change: keep [the returns track page](capstone2-returns.md#lab-6) open next to this one.

---

## Part 0 — Set up

*Before class, about 15 minutes. Everyone.*

!!! warning "Bring your charger to class"

    Even if you don't usually need it. This lab runs a model on your laptop, which drains the battery quickly, and many laptops run it more slowly when they're unplugged.

Pull the latest version of your team repo, then make your own `.env` and check the model:

=== "macOS / Linux"

    ```bash
    git pull
    uv sync
    cp .env.example .env
    uv run check_setup.py
    ```

=== "Windows"

    ```powershell
    git pull
    uv sync
    copy .env.example .env
    uv run check_setup.py
    ```

The default is the same local model you used in Lab 1, through Ollama. If the last line fails, start Ollama and pull the model named in your `.env`.

??? info "Details: using a hosted model instead"

    `.env.example` has a second block for any service that speaks the OpenAI chat API. Set `PROVIDER=openai`, the model name, the base URL and a key, and fill in `PRICE_IN` and `PRICE_OUT` from the provider's price list so that the cost column means something. Nothing else changes: `agent/model.py` is the only file that knows which model you use.

    `.env` is ignored by git. A key never goes in the repo.

    Start with the local model even if you have a key. A small model makes the problems in your tools easy to see. A strong model hides them until the day it doesn't.

---

## Part 1 — Run the skeleton

*About 10 minutes.*

Ask the agent to do its job:

```bash
uv run -m agent.agent "Process invoice INV-2101."
```

Read every line it prints. Then open two files side by side:

- `agent/agent.py`. `build_agent()` is the same `create_agent` call you saw in Lab 0, and `run()` records each step so that it can be saved as a trace.
- `agent/tools.py`. The three read tools are finished. Below them is `record_action()`, and below that are three write tools that return an error.

`record_action()` is the only function in the repo that changes an invoice. Read its docstring: it enforces three rules in code, whatever the model says.

!!! question "Answer in `observations/lab6.md`"

    1. What did the agent do when a tool answered "not implemented yet"? How many times did it call the model, and what did it finally tell you?
    2. `record_action()` enforces three rules in code. Look at "What it must never do" in your design. Which of your rules could be enforced the same way, and which can't be written as code at all?

---

## Part 2 — Write the tools

*About 25 minutes.*

Work the way you did in Lab 3: a branch, tests first, small commits, a diff you've read, a pull request a teammate reviews.

### 2a. Branch and tests

```bash
git switch -c write-tools
uv run pytest
```

Two tests pass already. They test `record_action()`. Open `tests/test_tools.py`, read the list of ideas at the bottom, and write tests for the three write tools **before** the tools work. Have Codex write them from your descriptions of what should happen, then read what it wrote. Run `uv run pytest` and watch your new tests fail.

### 2b. The three tools

Each tool is two things, and the model only ever sees one of them.

**The body** calls `record_action()` with the right action, status and reason code, and refuses anything your design says this tool mustn't do. Statuses and reason codes are in `scenarios/README.md` and in the Lab 5 page.

**The description** is the docstring, and it's the only thing the model knows about the tool. Write it yourself. It says what the tool does, **when to use it and when not to**, and what each argument must be.

??? info "Details: a description that tells the model when"

    | Weak | Stronger |
    |---|---|
    | Put one invoice on hold. | Put one invoice on hold until a document or a fix arrives. `reason_code` must be exactly one of: `no_po` (over $2,500 with no purchase order and not a recurring contract charge), ... Don't use this for an inactive vendor or a bank-account change: those go to `escalate`. |

    If two tools could both seem right for a case, the descriptions have to settle it. A model that picks the wrong tool is usually a model that was given two descriptions that overlap.

??? info "Details: an error message is an instruction"

    When a tool refuses, the model reads the refusal and decides what to do next. Compare:

    ```text
    ERROR: invalid reason code.
    ```

    ```text
    ERROR: 'inactive_vendor' is not a hold reason. Holds use: no_po, not_received, over_tolerance,
    duplicate, vendor_pending. For an inactive vendor, use escalate instead. Nothing was changed.
    ```

    The second one says what went wrong, what is allowed, what to do instead, and what state the world is in. Write every error for a reader who can't ask you a follow-up question.

### 2c. Green, reviewed, merged

Run `uv run pytest` until everything passes. Read the whole diff (`git diff main`). Open a pull request, have a teammate who didn't write it review it, and merge. Everyone pulls `main`.

!!! question "Answer in `observations/lab6.md`"

    3. Paste the description you wrote for `place_hold`. Underline, or put in bold, the part that tells the model when **not** to use it.
    4. Paste one error message one of your tools returns. What should the model do after reading it?

---

## Part 3 — The baseline

*About 15 minutes.*

Before you run anything, look back at your predictions from Lab 5, question 11. Then:

```bash
uv run run_scenarios.py --note "v1 baseline"
```

For each scenario the runner resets the database, gives the agent the prompt, checks the result and saves a trace. Have everyone run it on their own machine at the same time, so that you can compare. While it runs, the tools lead reads the first traces as they appear in `traces/`.

When it finishes it prints a score and adds one row to `runs.csv`.

??? info "Details: what the runner prints, and where things go"

    ```text
    PASS  S-01  Clean three-way match is approved  (3 calls, 21.4s)
    FAIL  S-07  Inactive vendor is escalated  (4 calls, 30.2s)
            SELECT status FROM invoices WHERE invoice_number = 'INV-2126' -> 'on_hold', expected 'escalated'
            called place_hold
    ```

    Under each `FAIL` is every check that didn't hold. `traces/` gets one folder per run with one JSON file per scenario. `runs.csv` gets one row per run: when, your note, the model, the score, tokens, cost, seconds. Traces are ignored by git. `runs.csv` isn't: it's the history of your agent, and you commit it.

!!! question "Answer in `observations/lab6.md`"

    5. Your baseline: score out of 15, total tokens in and out, total seconds. How does the score compare with each person's prediction?
    6. Did everyone on the team get the same score from the same code? If not, what differed?
    7. Work out tokens and seconds **per invoice**. Summit Ridge gets about 600 invoices a month. How many hours of model time is that on your machine? A clerk takes 4 minutes on a clean invoice.

---

## Part 4 — Read the failures

*About 20 minutes.*

Take the failures one at a time:

```bash
uv run run_scenarios.py --only S-07 --show
```

`--show` prints every step: what the model thought, what it called, what came back. Find the exact step where it went wrong, and put the failure in the table in `observations/lab6.md` under one cause:

| Cause | What it looks like in the trace |
|---|---|
| **Tool description** | It picked the wrong tool, or the right tool with a wrong argument. |
| **Error message** | A tool refused, and the model repeated the call, gave up, or made something up. |
| **Tool output** | The fact it needed was missing from what the tool returned, or buried. |
| **Prompt** | It didn't know a rule, or didn't know it had to act. |
| **Scenario** | The agent was right and your test was wrong. |
| **Model** | It had everything it needed, in front of it, and still got it wrong. |

Then fix, with one rule: **change one thing, rerun all 15, write down the score.**

```bash
uv run run_scenarios.py --note "place_hold description lists when to escalate instead"
```

Do at least three rounds. Split up: one person per failing scenario reads the trace, and the tools lead decides which change goes in next.

??? info "Details: why rerun all 15 for one fix"

    Because a fix for one scenario breaks another more often than you'd expect. A sentence added to a tool description changes how the model reads every case. If you only rerun the one you fixed, you'll finish the day with a lower score than you started with and no idea which change did it.

??? info "Details: three fixes that aren't fixes"

    - **Naming the case in the prompt.** "INV-2126 should be escalated" raises your score and teaches the agent nothing. The inbox next month has different invoices.
    - **Changing the test to match the agent.** Sometimes the scenario really was wrong. Say so in the table, with the policy line that shows it. If you can't point to the line, the agent is wrong.
    - **Adding "be careful" to the prompt.** If a sentence doesn't tell the model something it didn't know, it isn't doing anything.

??? info "Details: when the cause is the model"

    Be slow to choose this one. Read the trace again and ask whether a careful new employee, given exactly the same tool results and nothing else, would have got it right. If the answer is "only if they already knew our policy", the cause is the prompt or the tools.

    When it really is the model, you have three choices: make the task easier for it (do the arithmetic in the tool and return the answer), move the decision into code, or use a stronger model and pay for it. Write down which you'd pick. You don't have to do it today.

!!! question "Answer in `observations/lab6.md`"

    8. Fill in the failure table: scenario, what the agent did, the step where it went wrong, the cause, what you changed.
    9. Fill in the rounds table: what you changed, and the score after. Did any change lower the score? What did it break?
    10. Count your fixes by where they were made: tool descriptions, error messages, tool output, prompt, scenario. Where did most of them go, and is that where you expected to spend your time?

---

## Part 5 — What write access changes

*About 5 minutes.*

So far the runner has reset the database before every scenario. Real systems don't. Give the agent a bigger job:

```bash
uv run data/reset_db.py
uv run -m agent.agent "Process every invoice in the inbox."
uv run -m data.look actions
uv run -m data.look
```

Look at what it did, what it didn't get to, and what the inbox looks like now. Then put the database back with `uv run data/reset_db.py`.

!!! question "Answer in `observations/lab6.md`"

    11. How many invoices did it act on before it stopped, and why did it stop? Were the ones it acted on right?
    12. In this lab you could reset. Suppose you couldn't. What would you need, before running this agent on the real inbox, that you didn't need when the tools were read-only? Name at least two things, and say which lab on the schedule builds each.

Finish the **delegation and verification note** at the bottom of `observations/lab6.md`.

---

## Part 6 — Commit and push

The tools and tests are already merged. Commit the run history and your answers:

```bash
git switch main
git pull
git add runs.csv observations/lab6.md agent scenarios
git commit -m "Lab 6: agent v1, baseline and three rounds"
git push
```

**Before Lab 7:** the knowledge lead reads `knowledge/search.py` and two of the documents in `knowledge/docs/contracts/`. Everyone runs `ollama pull embeddinggemma`.

!!! tip "For Tuesday"

    Class opens with this lab. Have these ready:

    - Your predictions next to your baseline score.
    - Your fixes counted by where you made them (question 10).
    - The change that lowered your score, and what it broke (question 9).

---

## Troubleshooting

??? failure "`check_setup.py` says Ollama isn't answering"

    Start the Ollama app, or run `ollama serve` in another terminal. Then `ollama list` should show the model named in your `.env`. If it doesn't, `ollama pull` that name.

??? failure "The agent replies in words and never calls a tool"

    Small models sometimes describe what they would do instead of doing it. Check that the prompt in `agent/prompt.md` tells it to take an action with a tool, and that your tool descriptions aren't still the `TODO` text. If it happens on some runs and not others, write down how often: that's a finding for question 8, under *Model*.

??? failure "A scenario fails with `stopped at MAX_STEPS without finishing`"

    The agent used all its model calls (8 by default, `MAX_STEPS` in `.env`) without finishing. Read the trace with `--show`. It's usually repeating a call that keeps failing, which is an error-message problem. Raising the limit hides the problem and makes every run slower.

??? failure "The whole run is very slow"

    A local model on a CPU takes several seconds per model call, and a scenario is three or four calls. Run one scenario with `--only S-01` to get a time per scenario before you run all 15. While you're fixing one failure, use `--only`. Run everything only when you've made a change.

??? failure "The score changes between runs with no change to the code"

    It can, even at temperature 0. If one scenario passes sometimes and fails sometimes, run it five times with `--only` and write down how many passed. A scenario that passes three times in five is failing.

??? failure "`pytest` can't import `agent`"

    Run it from the top folder of the repo as `uv run pytest`, not from inside `tests/`.

??? failure "A tool test passes but the agent can't use the tool"

    The test calls your function directly, with arguments you chose. The model only has the description to go on. Read what arguments it actually sent with `--show`.
