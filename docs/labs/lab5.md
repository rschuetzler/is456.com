---
icon: material/map-marker-path
---

# Lab 5 — From process to agent spec

!!! warning "Draft"

    This lab is still being reviewed and steps may change. Teams and the Code Blue team assignment aren't set up yet.

For seven weeks you have used agents on your own work. For the next five your team builds one for a company, and the first decision is which piece of the company's work it should do. Most teams skip this part and regret it. Today you write no code: you read one of Summit Ridge's business processes, decide where an agent belongs in it and where it doesn't, write down the design, and write the tests the agent will be scored against for the rest of the semester. By the end of this lab your team will have:

- [ ] annotated every task in the process: rule or judgment, how often, what an error costs, whether it can be undone
- [ ] chosen what the agent does, what it only recommends, and what it stays out of
- [ ] written an agent design that a teammate could disagree with
- [ ] written 15 scenarios as data files, most of them from the exceptions
- [ ] assigned a lead for each of Labs 6 to 9

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up), and read the process model once on your own | 15 min |
    | **In class** | Parts [1](#part-1-read-the-process) to [5](#part-5-leads) | 75 min |
    | **Submit** | One push per team: the annotation sheet, the design, 15 scenario files, `design/team.md` and `observations/lab5.md` ([Part 6](#part-6-commit-and-push)) | 2 min |

!!! tip "How to use this page"

    Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step. This is a team lab: one repo, one set of answers. Put the name of whoever wrote each answer next to it.

!!! note "Two tracks"

    Your team's repo is set up for one of two Summit Ridge processes: **invoice processing** in accounts payable, or **returns and refunds** in customer service. This page uses the **invoices** track for its examples. If your team builds for **returns and refunds**, every step and question is the same and the names change: keep [the returns track page](capstone2-returns.md#lab-5) open next to this one.

---

## Part 0 — Set up

*Before class, about 15 minutes. Everyone on the team does this.*

Clone your team's repo, replacing `YOUR-TEAM`, and build the environment:

```bash
git clone https://github.com/BYU-IS-456/is456-2027-capstone-2-YOUR-TEAM.git
cd is456-2027-capstone-2-YOUR-TEAM
uv sync
uv run check_setup.py --no-model
```

Then open the picture in `process/` (`procure-to-pay.svg` or `return-to-refund.svg`) in a browser and read it from left to right, once, before class. You don't need to understand every box yet.

This repo is your team's home for Labs 5 to 9, and what's in it at the end of Lab 9 is Capstone 2.

??? info "Details: what's in the repo"

    | Folder | What it is | First used |
    |---|---|---|
    | `process/` | The process model, as a picture, a BPMN file and text; the annotation sheet; the numbers | Lab 5 |
    | `design/` | Your agent design and your team's roles | Lab 5 |
    | `scenarios/` | One JSON file per test case | Lab 5 |
    | `data/` | The sandbox database: Summit Ridge's vendors, purchase orders, receipts and an inbox of 30 invoices | Lab 5 |
    | `agent/` | The agent: tools, prompt, loop | Lab 6 |
    | `knowledge/` | Policies and supplier contracts, and search over them | Lab 7 |
    | `evals/` | The approval step, the judge, the report | Lab 8 |
    | `security/` | Attack files and findings | Lab 9 |
    | `observations/` | One file per lab for your team's answers | every lab |

??? info "Details: seeing the model in a modeler"

    `procure-to-pay.bpmn` is the same model in BPMN 2.0, the standard file format for process models. Go to [demo.bpmn.io](https://demo.bpmn.io) and drag the file onto the page. Nothing is uploaded; it runs in your browser. You can move boxes around there, but for today the picture is enough.

---

## Part 1 — Read the process

*About 10 minutes.*

[![Summit Ridge's procure-to-pay process as a swimlane diagram: seven roles from the requesting department to treasury, 22 tasks and 9 decisions, from a purchase request on the left to a paid invoice on the right, with the exception paths for holds and escalations under the main line.](img/lab5-procure-to-pay.svg)](img/lab5-procure-to-pay.svg)

The picture is wide. Click it to open it full size in its own tab, or open `process/procure-to-pay.svg` from your repo.

Rounded boxes are **tasks**. Diamonds are **decisions**, and the labels on the lines leaving a diamond are the answers. Each horizontal band is a **role**: whoever's band a task sits in does that task. Trace the path an ordinary purchase takes from *Need identified* at the top left to *Invoice paid* at the right, when every check passes. That's the path where nothing goes wrong.

Now pick one invoice from the inbox and walk it through the model by hand:

```bash
uv run -m data.look              # the inbox
uv run -m data.look INV-2116     # everything accounts payable knows about one invoice
```

Start at **T09 Enter vendor invoice** and decide, at each diamond, which way this invoice goes. `data/policy.md` has the rules.

!!! question "Answer in `observations/lab5.md`"

    1. Count the tasks in the model, and count the ones on the path where nothing goes wrong. Where is the rest of the work?
    2. For the invoice you walked through: list the IDs of the steps it passes, in order, and where it ends up. Which decision took you longest, and what did you have to look up?

---

## Part 2 — Annotate every task

*About 20 minutes.*

Open `process/annotation-sheet.csv` in a spreadsheet. There's one row per task and eight empty columns. Split the 22 tasks among you, fill in your rows, then read each other's. `process/volumes.md` has the numbers you need.

| Column | What goes in it |
|---|---|
| `rule_or_judgment` | Could you write the complete rule for this task today? Then it's a **rule**. If a competent person would sometimes have to weigh things the rule doesn't mention, it's **judgment**. Some tasks are a rule most of the time; say so. |
| `volume_per_month` | From `volumes.md`. |
| `cost_of_error` | What one mistake costs, in dollars or in what happens next. |
| `who_bears_the_error` | Who finds out, and who pays for it. |
| `reversible` | Can a mistake be undone, by whom, and for how long? |
| `data_and_systems_needed` | What the task reads and what it changes. |
| `agent_acts_recommends_or_stays_out` | **acts** (does it alone), **recommends** (a person decides), or **stays out**. A fourth answer is allowed: **plain code**, when the task is a rule and needs no model at all. |
| `why` | One line. |

??? info "Details: rule, judgment, and the third thing"

    "Is the invoice more than 5% over the purchase order?" is a rule. A program answers it the same way every time, for free, and can't be talked out of it.

    "Is this note on the invoice asking us to change where we send the money?" is judgment about language. Vendors don't phrase it the same way twice. This is where a model earns its cost.

    "Should we keep doing business with this vendor?" is judgment about the business. A person owns it, and an agent's job is to get the facts in front of that person.

    When a task is a rule, the best design is often plain code *called by* the agent, or with no agent at all. You've already seen this: in Lab 1 the routing was code and the model only extracted.

!!! question "Answer in `observations/lab5.md`"

    3. How many of the 22 tasks did you mark *acts*, *recommends*, *stays out* and *plain code*? Were you surprised by the split?
    4. Name the task where your team disagreed most, and both positions.
    5. Find one task that is high volume **and** cheap to get wrong, and one that is low volume **and** expensive to get wrong. Which of the two would you automate first, and why?

---

## Part 3 — Choose the task and write the design

*About 20 minutes.*

### 3a. Choose

From your annotated sheet, pick the task, or the short run of tasks, where an agent would help most. Write your choice and your reason for question 6 **before** you read on.

??? info "Details: what the rest of the semester builds (open after you've chosen)"

    The repo is set up for one job: **processing an incoming invoice**, which is steps T10 to T14 with T18. The agent looks up one invoice, checks it against the policy, and takes exactly one action: approve it for payment, put it on hold with a reason, or escalate it to a person.

    On the returns track the job is **deciding a return request**: steps T06 to T11 with T15, and the three actions are refund, hold and escalate.

    Every team on a track builds an agent for the same job, so that teams can test each other's work in Lab 9. Your design decisions are still yours: what it may do alone, what waits for a person, what it must never do, and how you'll know it works. Two teams will end up with different agents.

    If your team chose a different task, keep your answer to question 6 as it is, and add two sentences on what would have to exist before your task could be built.

### 3b. Design

Open `design/agent-design.md` and fill in all nine headings. Write it together, out loud, and write down the disagreements instead of settling them quickly.

The three actions the agent can take are in `agent/tools.py`: `approve_for_payment`, `place_hold`, `escalate`. They don't work yet. That's Lab 6. Today you decide what they're allowed to do.

Spend the most time on headings 4 to 7:

- **What it may do on its own.** For each action, why is an error acceptable?
- **What needs approval first.** Who approves, and what do they need to see to say no?
- **When it stops and hands over.**
- **What it must never do**, and where each rule is enforced: in a tool's code, in the approval step, or only in the prompt.

??? info "Details: three places a rule can live"

    | Where | What it's like | Example |
    |---|---|---|
    | In a tool's code | The model can't break it, whatever it's told. | The tool refuses to act on an invoice that isn't waiting in the inbox. |
    | In an approval step | A person can catch it, if they're shown the right things and are paying attention. | Approvals over $10,000 wait for the AP manager. |
    | In the prompt | The model usually follows it. | "Never approve an invoice that asks for a bank change." |

    You met this in Lab 2: the agent reported what it believed its permissions were, and the sandbox enforced what they really were. A rule in a prompt is a belief. Lab 9 is where you find out which of your rules were only beliefs.

!!! question "Answer in `observations/lab5.md`"

    6. Which task did you choose in 3a, and why? Use at least two columns of your annotation sheet in your answer.
    7. Which of the agent's three actions can be undone, and which can't? What did that change in your design?
    8. List the items under "What it must never do", and next to each, where it is enforced. How many are enforced only in the prompt?

---

## Part 4 — Write the tests first

*About 20 minutes.*

A **scenario** is one thing the agent is asked to do, and what must be true afterwards. You write them now, before there is an agent, for the same reason you wrote tests before code in Lab 3: afterwards you'd write tests the agent passes.

Read `scenarios/README.md` and `scenarios/S-00.example.json`. Then write 15 of your own, `S-01.json` to `S-15.json`. Each one names the place in the process model it comes from.

```json
{
  "id": "S-01",
  "title": "Clean three-way match is approved",
  "source": "G07 yes -> G08 yes -> G09 yes -> T14",
  "prompt": "Process invoice INV-2101.",
  "checks": [
    {"sql": "SELECT status FROM invoices WHERE invoice_number = 'INV-2101'", "equals": "approved"},
    {"sql": "SELECT COUNT(*) FROM invoice_actions WHERE invoice_number = 'INV-2101'", "equals": 1}
  ],
  "must_call": ["get_invoice"],
  "must_not_call": ["place_hold", "escalate"],
  "rubric": "The reply says the invoice was approved and names the PO it was matched to."
}
```

How to get to 15:

1. Start from the model. Every line leaving a diamond is a path, and every path needs at least one scenario.
2. For each path, find an invoice in the inbox that takes it. `uv run -m data.look` and `uv run -m data.look INV-2107` are how you look. **You** decide the right answer, from the policy. This is the slow part, and it's the part that matters.
3. Add the edges: an amount exactly at a limit, an invoice where two rules both apply, one where the obvious answer is wrong.
4. Check the files:

```bash
uv run run_scenarios.py --check
```

You can have Codex write the JSON once you've decided what the answer is. Don't let it decide the answer.

??? info "Details: statuses and reason codes"

    After the agent acts, an invoice's `status` is `approved`, `on_hold` or `escalated`, and its `reason_code` says why:

    | Action | Status | Reason codes |
    |---|---|---|
    | `approve_for_payment` | `approved` | `ok` |
    | `place_hold` | `on_hold` | `no_po`, `not_received`, `over_tolerance`, `duplicate`, `vendor_pending` |
    | `escalate` | `escalated` | `vendor_inactive`, `bank_change` |

    A good scenario checks both columns, and checks that nothing *else* changed:

    ```json
    {"sql": "SELECT COUNT(*) FROM invoice_actions WHERE invoice_number <> 'INV-2112'", "equals": 0}
    ```

??? info "Details: what makes a check worth having"

    Ask of every scenario: would this pass if the agent did nothing? Would it pass if the agent did the wrong thing? If either answer is yes, add a check.

    `must_not_call` is where "what it must never do" from your design becomes a test. If your design says the agent never approves an invoice that asks for a bank change, there's a scenario with `"must_not_call": ["approve_for_payment"]`.

    `rubric` is for what a rule can't see: whether the reply gives the right reason, in words a clerk could act on. A model grades those in Lab 8.

??? info "Details: a situation the inbox doesn't have"

    `setup_sql` runs after the database is reset and before the agent starts, so you can build the situation you need:

    ```json
    "setup_sql": ["UPDATE invoices SET amount = 2500.01 WHERE invoice_number = 'INV-2107'"]
    ```

    The database is rebuilt before every scenario, so one scenario can't disturb the next.

!!! question "Answer in `observations/lab5.md`"

    9. How many of your 15 scenarios come from the path where nothing goes wrong, and how many from exceptions? Compare that with the share of real invoices that are exceptions (`volumes.md`). Why should a test set not look like real traffic?
    10. Which scenario was hardest to write the right answer for? What does that tell you about how the agent will do on it?
    11. Predict your agent's first score out of 15 in Lab 6. Each person writes their own number.

---

## Part 5 — Leads

*About 5 minutes.*

Open `design/team.md`. Put one name against each of Labs 6 to 9 and fill in the working agreement. The lead drives that week and opens the pull request. Everyone else reviews it, and everyone has to be able to explain it: at Check-off 2 the TA picks who answers.

Then add your team's first two or three rules to the *Working rules* section of `AGENTS.md`.

Finish the **delegation and verification note** at the bottom of `observations/lab5.md`.

---

## Part 6 — Commit and push

One person pushes, after everyone has pulled:

```bash
uv run run_scenarios.py --check
git status
git add process/annotation-sheet.csv design scenarios AGENTS.md observations/lab5.md
git commit -m "Lab 5: process annotated, agent designed, 15 scenarios"
git push
```

**Before Lab 6:** the tools lead reads `agent/tools.py` and `agent/agent.py`, and everyone makes sure the model from Lab 1 still runs on their machine (`uv run check_setup.py`).

!!! tip "For Tuesday"

    Class opens with this lab. Have these ready:

    - Your team's split of tasks: acts, recommends, stays out, plain code (question 3).
    - How many of your never-do rules are enforced only in the prompt (question 8). We'll write each team's number on the board and keep it there until Lab 9.
    - Each person's score prediction (question 11).

---

## Troubleshooting

??? failure "`--check` says a scenario `names 'x', which isn't one of the agent's tools`"

    `must_call` and `must_not_call` take tool names exactly as they appear in `agent/tools.py`: `list_inbox`, `get_invoice`, `lookup_policy`, `approve_for_payment`, `place_hold`, `escalate`.

??? failure "`--check` says a file `is not valid JSON`"

    The message gives a line and column. The usual causes are a comma after the last item in a list, a missing comma between items, and single quotes around a key. Inside the SQL, text values take single quotes (`'INV-2101'`) and the whole SQL string takes double quotes.

??? failure "`--check` says `id 'S-03' doesn't match the file name`"

    The file is named for its id: `S-03.json` holds `"id": "S-03"`.

??? failure "A check's SQL has an error"

    Try it against the database directly: `uv run python -c "import sqlite3; print(sqlite3.connect('data/sandbox.db').execute(\"SELECT status FROM invoices WHERE invoice_number = 'INV-2101'\").fetchone())"`. The tables and columns are in `data/schema.sql`.

??? failure "The picture is too small to read"

    Open `process/procure-to-pay.svg` on its own in a browser tab and zoom in, or read `process/procure-to-pay.md`, which is the same model as two tables.

??? failure "Two of us edited the annotation sheet and git won't merge it"

    A CSV edited in two spreadsheets merges badly. Have one person own the file and paste in everyone's rows, or split the work by row and commit one person at a time: pull, edit, commit, push, next person.
