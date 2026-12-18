---
icon: material/source-pull
---

# Lab 3 — Ship a feature properly

!!! warning "Draft"

    This lab is still being reviewed and steps may change. The Code Blue assignment for this lab isn't open yet.

In Lab 2 the agent wrote a report and you checked three numbers afterwards. That's backwards for software: by the time the code exists, it's too late to decide what "right" means. Today you add one feature to a working app the way a professional team does it with an agent: spec, tests, small steps, a diff you've read, and a pull request someone else reviews. By the end of this lab you will have:

- [ ] turned a written spec into acceptance tests before any feature code exists
- [ ] had an agent build the feature in small commits on a branch, against your tests
- [ ] reviewed the diff yourself and found a defect
- [ ] opened a pull request, reviewed a teammate's, and merged yours
- [ ] explained your change to a TA and modified it, without AI (**Check-off 1**)

The app is **Summit Ridge Outfitters'** accounts payable inbox: a small Express and PostgreSQL API, the stack you used in IS 403. The feature is the duplicate-invoice rule from the purchasing policy you already know.

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up). Needs Docker and the Codex install from Lab 2. | 15 min |
    | **In class** | Parts [1](#part-1-read-before-you-build) to [5](#part-5-pull-request), then [Check-off 1](#check-off-1) | 75 min |
    | **Submit** | A merged pull request ([Part 5](#part-5-pull-request)) and `observations.md` | |

!!! tip "How to use this page"

    Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step.

---

## Part 0 — Set up

*Before class, about 15 minutes.*

You need Codex from Lab 2, Node 22 or newer, and Docker Desktop running. Clone the repo, replacing `YOUR-GITHUB-USERNAME`:

```bash
git clone https://github.com/BYU-IS-456/is456-2027-lab-3-feature-YOUR-GITHUB-USERNAME.git
cd is456-2027-lab-3-feature-YOUR-GITHUB-USERNAME
npm install
```

Create your `.env`, start the database and run the tests:

=== "macOS"

    ```bash
    cp .env.example .env
    docker compose up -d
    npm run db:reset
    npm test
    ```

=== "Windows"

    ```powershell
    copy .env.example .env
    docker compose up -d
    npm run db:reset
    npm test
    ```

=== "Linux"

    ```bash
    cp .env.example .env
    docker compose up -d
    npm run db:reset
    npm test
    ```

You should see `pass 12` and `fail 0`. Then:

```bash
npm run check
```

The last line of the check fails until you make a branch in Part 1. Everything above it should say `PASS`.

??? info "Details: what's in the repo"

    | File | What it is |
    |---|---|
    | `docs/spec-duplicate-check.md` | The feature you're adding |
    | `src/app.js`, `src/routes/invoices.js` | The API |
    | `src/lib/` | Helpers: comparing invoice numbers, validating input |
    | `src/db.js` | The database connection |
    | `db/schema.sql`, `db/seed.sql` | Tables and 12 seed invoices |
    | `test/` | The existing tests |
    | `AGENTS.md` | What the agent is told about this repo |
    | `compose.yaml` | Postgres in Docker |

??? info "Details: why Postgres is on port 5433"

    You probably have a Postgres from IS 403 listening on 5432. This one uses 5433 so the two can't collide. It lives entirely in a Docker container. `docker compose down -v` throws it away when you're finished with the lab.

---

## Part 1 — Read before you build

*About 10 minutes.*

### 1a. Read the spec

Open `docs/spec-duplicate-check.md` and read all of it. It's one page.

### 1b. Have the agent show you around

Start Codex read-only, so nothing can change yet:

```bash
codex --sandbox read-only
```

```text
Read AGENTS.md, then explain this app to me: what each file in src/ does, how a request to POST /invoices flows through it, and how the tests reset the database. Don't propose any changes.
```

Check two of its claims by opening the files it names.

### 1c. A branch, and your rules

Quit Codex. Make a branch for the feature:

```bash
git switch -c duplicate-check
```

Open `AGENTS.md`. It already describes the repo. Under **Working rules**, add the rules you want the agent to follow while it builds. At least these three, in your own words:

- It must not change or delete a test it didn't write in this session without asking.
- It works in small steps and stops after each one so you can read the diff and commit.
- It asks before changing how existing code behaves.

!!! question "Answer in `observations.md`"

    1. In two or three sentences, what does this app do, and where would a new route go?
    2. Which rules did you add to `AGENTS.md`, and what is each one protecting you from?
    3. Read the spec. Write down two things it doesn't decide. For each, what did you decide, and who at Summit Ridge should have decided it?

??? info "Details: why a branch"

    A branch is the cheapest undo there is. If the agent makes a mess, `main` still works, and you can throw the branch away. It's also what makes a pull request possible: the pull request is the difference between your branch and `main`, shown to another person before it becomes part of `main`.

---

## Part 2 — Tests first

*About 15 minutes.*

### 2a. Decide the cases yourself

In `observations.md` there's a table with columns **Given**, **When**, **Then**. Fill in at least eight rows from the spec, by hand, before any test code exists. Each row is one invoice being entered and what should happen to it.

Cover:

- each of the two rules being true,
- each rule being *almost* true (one condition missing),
- the three ways an invoice number can be "written differently",
- the things the spec says are **not** duplicates,
- the lookup endpoint, including an id that doesn't exist.

Look at `db/seed.sql` to see what's already stored. Your rows should name real seed invoices.

??? info "Details: where good cases come from"

    Read the spec one sentence at a time and ask "what input would show that this sentence was ignored?" A rule with three conditions needs one case where all three hold and three where exactly one fails. A phrase such as "punctuation, spaces or leading zeros" is three cases, not one. A sentence that says what is *not* a duplicate needs a case too, because a check that flags everything passes every "is a duplicate" test.

    This is the Lab 1 habit again. There it was 20 labelled invoices before you touched the prompt. Here it's eight rows before there's any code.

### 2b. Let the agent type them

Start Codex normally (`codex`) and hand it your table:

```text
Read docs/spec-duplicate-check.md and the acceptance cases in the table in observations.md. Write them as tests in a new file, test/duplicates.test.js, in the style of test/invoices.test.js and using test/helpers.js. One test per row, named after the row. Do not implement the feature and do not change any file in src/.
```

Read every test it wrote against the row it came from. Fix what doesn't match, yourself or by telling it.

### 2c. Watch them fail

```bash
npm test
```

Your new tests should fail, because the feature doesn't exist. The 12 old ones should still pass. Then commit, in your own terminal:

```bash
git add test/duplicates.test.js observations.md AGENTS.md
git commit -m "Acceptance tests for the duplicate check"
```

!!! question "Answer in `observations.md`"

    4. How many of your tests failed before the feature existed? Did any pass, and should it have?
    5. Read the test code the agent wrote from your table. Does each test check what its row says? Name one you had to correct.

!!! note

    A test that passes before the feature exists isn't testing the feature. Find out why before you go on.

---

## Part 3 — Build

*About 15 minutes.*

### 3a. Ask for a plan, not code

Type `/plan`, then:

```text
Plan how to implement docs/spec-duplicate-check.md so that test/duplicates.test.js passes. List the files you'll change and the order of the steps. Don't write code yet.
```

Read the plan. Check it against the spec's **Constraints** section. Push back on anything you don't want before you approve it.

### 3b. Build in steps

Let it build one step at a time.

!!! note "The agent will ask to leave the sandbox"

    The first time Codex runs `npm test`, every test that needs the database fails, with `EPERM` or a connection error on `127.0.0.1:5433`. The sandbox blocks network connections, and to the sandbox your local Postgres is the network. Codex will say so and ask to run the command again outside the sandbox.

    This is the wall from Lab 2 doing its job. Read the command it's asking to run. If it's `npm test`, approve it. If it's anything else, ask why first.

After each step:

1. Run `npm test` yourself. Don't take its word for it.
2. Read the change: `git diff`, or `/diff` inside Codex.
3. Commit it yourself with a message that says what the step did.

Stop when every test passes.

!!! question "Answer in `observations.md`"

    6. What plan did the agent propose? What did you change about it before saying yes?
    7. How many commits did you make, and what is in each?
    8. Did the agent try to change a test, add a package, or touch a file outside the plan? What did you do?

??? info "Details: when the agent says it's finished"

    "All tests pass" is a claim until you've run them. Agents do sometimes report success on tests they didn't run, or make a failing test pass by weakening the test. Your rule in `AGENTS.md` makes that less likely. Running `npm test` yourself and reading `git diff -- test/` is how you know.

??? info "Details: if it gets stuck or wanders"

    Say what you see, with the evidence: paste the failing test's output. If the session has gone in circles, `git stash` or `git restore .` back to your last commit and start a fresh session with `/new`. A fresh context with a clear instruction beats a long argument with a confused one.

---

## Part 4 — Review the diff

*About 15 minutes.*

The tests pass. That tells you the code does what *your tests* ask. Now read what was written.

### 4a. Your review first

```bash
git diff main...duplicate-check --stat
git diff main...duplicate-check
```

Go through the checklist table in `observations.md`, line by line through the diff. Open the changed files in your editor as well: a diff hides the code around the change, and the code around the change is where this lab's defect lives.

!!! danger "There is a defect in the starter"

    Code that your feature depends on has a bug that was there before you started. Depending on your eight cases, your tests may or may not have run into it. Find it. Question 9 asks you to quote the line.

### 4b. Then a second opinion

Only after your own review, start a new session and run:

```text
/review
```

Compare its findings with yours.

!!! question "Answer in `observations.md`"

    9. The starter had a defect in code your feature depends on. What was it? Quote the line. How did you find it: a failing test, reading the code, or the agent telling you?
    10. What did your change do about that defect, and what else in the app behaves differently because of it?
    11. What did you find in the agent's code that you changed or would change? If nothing, name the part you're least sure about.
    12. After your own review you asked the agent to review the same diff. What did it find that you missed, and what did you find that it missed?

If your review turned up something to fix, add a test for it first, then fix it, then commit.

??? info "Details: what generated code tends to get wrong"

    - **Silent failure.** A `try`/`catch` that returns an empty list, so a broken query looks like "no duplicates".
    - **Almost-right boundaries.** `<` where the spec means `<=`, or a date difference that is only checked in one direction.
    - **A second copy.** A new helper that does nearly what an existing one does, so the two can drift apart.
    - **Scope creep.** A tidy-up of a file the task didn't need to touch.
    - **Invented or unneeded dependencies.** A package that doesn't exist, or a 2 MB library for one function.
    - **Tests bent to fit.** An assertion loosened until it passes.

---

## Part 5 — Pull request

*About 10 minutes.*

### 5a. Open it

```bash
git push -u origin duplicate-check
```

Open a pull request from `duplicate-check` into `main` on GitHub. In the description write three short parts: what the change does, how you tested it, and what a reviewer should look at hardest. Put your answers to questions 9 and 10 in the third part.

### 5b. Review a teammate's

Trade links with a teammate. Read their diff on GitHub the way you read your own in Part 4. Leave at least two comments on specific lines: one question and one request. Approve only when you'd be willing to be paged about this code.

### 5c. Merge yours

Answer your teammate's comments with a commit or a reply. When they approve, merge the pull request on GitHub.

!!! question "Answer in `observations.md`"

    13. Link to your pull request.
    14. What did your teammate's review ask you to change? What did you ask them to change in theirs?
    15. "It runs" and "it is right" are different claims. Give one piece of evidence you have for each.

Finish the **delegation and verification note** at the bottom of `observations.md`, commit it, and push.

---

## Check-off 1

Any time after Part 4, raise your hand for a TA. With your laptop's AI tools closed, you'll be asked to:

1. open one part of your change and explain what each line does and why it's there, and
2. make one small change to it on the spot and show the tests.

You may use the spec, your tests, the Node and Postgres documentation, and your own head. The check-off is about whether the code in your pull request is yours.

!!! tip "For Tuesday"

    Class opens with this lab. Have these ready:

    - Your answer to question 4: how many tests failed before the feature existed.
    - One thing you found by reading the diff that your tests didn't catch. If you found nothing, be ready to say what you looked at.
    - What happened the first time Codex ran `npm test`, and what you did about it.

---

## Troubleshooting

??? failure "`npm test` hangs, or says `ECONNREFUSED 127.0.0.1:5433`"

    The database isn't up. Start Docker Desktop, run `docker compose up -d`, wait ten seconds and try again. `docker compose ps` should show `db` as healthy.

??? failure "`port is already allocated` when starting Docker"

    Something else is using 5433. Change the left-hand number in `compose.yaml` to `5434` and set `DATABASE_URL` in `.env` to match.

??? failure "Tests pass alone but fail together"

    A test is depending on data another test created. Every test file must call `beforeEach(resetDb)`. Check the top of `test/duplicates.test.js`.

??? failure "Codex can't reach the database when it runs the tests"

    You'll see `EPERM` on `connect` to `127.0.0.1:5433`. The sandbox blocks network connections, and to the sandbox the database is one. Approve the `npm test` command when it asks, or run the tests yourself and paste the output. It can't start Docker for you either: the database has to be up before you start Codex.

??? failure "The agent rewrote one of my tests"

    `git diff -- test/` shows what changed. `git restore test/duplicates.test.js` puts your version back. Then tell it what it did and point at your rule in `AGENTS.md`.

??? failure "I committed to `main` by mistake"

    Make the branch now with `git switch -c duplicate-check`; your commits come with you. Ask a TA before you try to tidy `main`.
