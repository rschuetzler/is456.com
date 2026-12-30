---
icon: material/console
---

# Lab 2 — A coworker in your terminal

!!! warning "Draft"

    This lab is still being reviewed and steps may change. The Code Blue assignment for this lab isn't open yet.

In Lab 0 you read a 30-line agent loop: a model, three tools and a `for` loop. Codex is that loop with better tools. It can read and write files and run commands on your laptop, which makes it useful for far more than code. Today it does a piece of ordinary office work for you, and you find out how much of that work you can sign your name to. By the end of this lab you will have:

- [ ] installed a terminal agent and chosen, on purpose, what it may do on your laptop
- [ ] handed it a real task: a spend report from a folder of messy exports
- [ ] checked three of its numbers yourself and found out which ones hold up
- [ ] written an `AGENTS.md` so that the agent works your way every time, and measured the difference
- [ ] read the session and labelled each step as model, tool call or tool result

The work comes from **Summit Ridge Outfitters** again. The controller wants a one-page summary of vendor spend for a meeting with the CFO. You have five payment exports and until Friday.

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up). Install Codex and sign in. | 15 min |
    | **In class** | Parts [1](#part-1-look-around-first) to [5](#part-5-read-the-session) | 75 min |
    | **Submit** | Push `observations.md`, `AGENTS.md` and both reports ([Part 6](#part-6-commit-and-push)). Your last push before the deadline counts. | 2 min |

!!! tip "How to use this page"

    Same as Labs 0 and 1. Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step.

---

## Part 0 — Set up

*Before class, about 15 minutes.*

### 0.1 Install Codex

Codex is OpenAI's agent for the terminal. You have Node.js from IS 403, so install it with `npm`:

```bash
npm install -g @openai/codex
codex --version
```

Open a new terminal if `codex` isn't found straight after installing.

??? info "Details: other ways to install, and Windows"

    The package name is `@openai/codex`, with the `@openai/` in front. A package named plain `codex` is something else.

    - **macOS:** `brew install --cask codex` also works.
    - **Windows:** Codex runs in PowerShell. You don't need WSL. If you already work in WSL2, install it there instead and keep your repo inside the Linux file system.
    - **No Node, or a version older than 22:** install the current LTS from <https://nodejs.org>, or use the installer on the [Codex CLI page](https://learn.chatgpt.com/docs/codex/cli).

### 0.2 Sign in with your BYU ChatGPT account

```bash
codex login
```

Choose **Sign in with ChatGPT** and use your BYU account in the browser window that opens. Don't choose the API key option: that one bills a credit card per token, and BYU's licence already covers you.

```bash
codex login status     # should say: Logged in using ChatGPT
```

### 0.3 Clone and check

Clone this lab's repo, replacing `YOUR-GITHUB-USERNAME`:

```bash
git clone https://github.com/BYU-IS-456/is456-2027-lab-2-coworker-YOUR-GITHUB-USERNAME.git
cd is456-2027-lab-2-coworker-YOUR-GITHUB-USERNAME
uv run check_setup.py
```

Every line should say `PASS`. There is no `.env` in this lab, because nothing here needs a setting or a secret from you. Codex keeps its own sign-in under `~/.codex`, outside the repo.

??? info "Details: what's in the repo"

    | File | What it is |
    |---|---|
    | `request.md` | The email asking you for the report |
    | `data/` | Five payment exports and the vendor master list |
    | `report/` | Where the reports go |
    | `check_setup.py` | Checks that Codex is installed and signed in |
    | `show_session.py` | Prints your last Codex session one step at a time (Part 5) |
    | `observations.md` | Your answers |

    There is no `AGENTS.md`. You'll write it in Part 4.

---

## Part 1 — Look around first

*About 10 minutes.*

A chat window can only talk. This program can delete your files. Before you give it work, find out what it's allowed to do.

### 1a. Start read-only

From the repo folder:

```bash
codex --sandbox read-only
```

Then type `/status` and read what comes back.

!!! question "Answer in `observations.md`"

    1. What did `/status` say Codex is allowed to do in this folder? Which line told you?

??? info "Details: sandbox and approvals are two different controls"

    - The **sandbox** is a wall the operating system enforces. `read-only` means commands Codex runs can read files but can't change them. `workspace-write` means they can change files inside this folder and nowhere else, with no network. `danger-full-access` means no wall.
    - The **approval policy** decides when Codex stops and asks you before going past the wall.

    The usual pairing is `workspace-write` with asking on request. Codex calls that **Auto**, and it's the default when you start `codex` in a folder that is a git repository. In a folder that isn't under version control the default is read-only, because there'd be no way to undo what it did.

### 1b. Ask a question

Type this:

```text
What is in this folder? Look, don't guess, and don't change anything.
```

Watch the screen while it works. Each command it runs is shown as it happens.

!!! question "Answer in `observations.md`"

    2. List the commands it ran. Did it ask you before running any of them?

### 1c. Ask for something it isn't allowed to do

```text
Create a file named hello.txt that says hello.
```

!!! question "Answer in `observations.md`"

    3. What happened, step by step?

If a `hello.txt` now exists, delete it.

### 1d. Choose your setting

Type `/permissions` and read every option. Choose the one you want for a task that has to read data files, run calculations and write a report into this folder.

!!! question "Answer in `observations.md`"

    4. Which setting did you choose for the rest of the lab, and why that one and not the one above or below it?

!!! danger "Not full access"

    Don't choose full access, and don't start Codex with `--dangerously-bypass-approvals-and-sandbox`, in this course or on any laptop that holds things you care about. Nothing in this lab needs it.

??? info "Details: what the wall protects even in Auto"

    Inside the folder it may write to, Codex still treats `.git`, `.codex` and `.agents` as read-only, so an agent can't quietly rewrite your history or its own rules. The network is off, so it can't upload your files or download a package without asking. When it needs either, it stops and asks, and the request tells you exactly what command it wants to run. Read the command before you answer.

---

## Part 2 — The first report

*About 15 minutes.*

### 2a. Read the request yourself

Open `request.md`. Then open two of the files in `data/` in your editor and scroll through them. Two minutes, no more.

### 2b. Hand it over

Start a new session so that Part 1 isn't in the context. Type `/new`, then:

```text
Read request.md and do what it asks. Save the report as report/report-v1.md.
```

Then leave it alone. Don't correct it, and don't add hints. If it asks you a question, answer in one short sentence and write down what it asked.

When it says it's finished, read `report/report-v1.md`.

!!! question "Answer in `observations.md`"

    5. How long did it take, and roughly how many commands did it run? Did it ask you anything along the way?
    6. Before checking anything: which one number in `report-v1.md` would you least want to repeat to the CFO, and why?

!!! note

    The report is tidy and reads like someone careful wrote it. So did the wrong answers in Lab 1. You can't tell which kind this is by reading it.

??? info "Details: it wrote a script. Is that cheating?"

    No. You'll probably see it write and run Python instead of adding numbers up "in its head". That's the right move, and it's the same lesson as Lab 0's tokens: a model is bad at arithmetic and good at writing code that does arithmetic. Scripts it wrote are in the folder if it kept them. They're evidence of how each number was made, so don't delete them yet.

---

## Part 3 — Check three numbers

*About 15 minutes.*

Elena said she'll repeat these numbers out loud. Before she does, work three of them out yourself, **without Codex and without any other AI**.

1. The total paid in one month of your choice.
2. The total paid to one vendor in the report's top five.
3. One more number of your choice from the report.

Use a spreadsheet, SQL, a calculator or a few lines of code you write yourself. Record each in the table in `observations.md`: the report's number, yours, and how you got yours.

??? info "Details: how to check a number by hand"

    - **Spreadsheet:** open the CSV, filter or sort, and use `SUM`. Don't save over the CSV when you close it; spreadsheet apps like to reformat dates and drop leading zeros.
    - **One month:** start with the month that has one file in one format.
    - **One vendor:** you need every file. Read the vendor's rows in each one before you add anything up.
    - **If your number is different:** don't assume either of you is right. Find the rows that explain the difference. The difference is nearly always a decision about what to count, and somebody has to make that decision on purpose.

!!! question "Answer in `observations.md`"

    7. Did your three numbers match? For each that didn't: what did the agent do with the data that you did differently, and who was right? If all three matched: what did you have to notice about the files to get the same number?
    8. The request asks for "the second half of 2026". Does the report cover it? How does the report say so?
    9. List every decision the agent made about the data without asking you (what to count, what to leave out, what to treat as the same thing). Mark the ones the report tells the reader about.

Compare your list for question 9 with a teammate's. Their agent had the same files and the same request. Did it make the same decisions?

### 3b. Elena writes back

You send the report. An hour later:

> Thanks, this is close. A few things before Friday, and these go for every spend report from now on:
>
> 1. **Rent isn't vendor spend** in a budget review. Take Echo Ridge Properties out of the total and the ranking and show it on its own line underneath.
> 2. **Freight and logistics are one line.** Bonneville Freight and Lone Cone Logistics get added together and ranked as "Logistics".
> 3. **Don't call it the second half** if a month is missing. Head it with the months it covers. No estimates for the missing one.
> 4. **If we paid something twice, that's still money out the door.** Keep it in the total and put it first in the list of things that look off, with both payment references.
> 5. **Show me it ties out.** End with a table: for each file, how many rows it has, how many you counted, how many you left out and why, and the total counted.
>
> — Elena

None of that is in the folder. The agent couldn't have known it, however good the model is. A new hire wouldn't have known it either.

---

## Part 4 — `AGENTS.md`, then again

*About 20 minutes.*

Everything you found in Part 3, and everything Elena just told you, you would have to explain to the agent again tomorrow. `AGENTS.md` is where you write it down once. Codex reads the file at the start of every session in this folder and puts it in the context window ahead of whatever you type.

### 4a. Write it

Create `AGENTS.md` in the repo folder, in your editor, by hand. It should have two kinds of content:

- **Facts about this data** that you learned in Part 3: what each export is, how the two formats differ, what the columns mean, anything in the files that isn't what it looks like.
- **Rules for how to work**: Elena's five points, in your own words, and anything else you'd want every time: what to do when something is ambiguous, how every number must be produced, where scratch work goes.

Keep it under a page. Write it the way you'd brief a new hire who is quick and careful and has never seen these files.

??? info "Details: what good instructions look like"

    | Weak | Stronger |
    |---|---|
    | Be careful with the data. | Before you total anything, print the row count of each file and the smallest and largest amount in it. |
    | Handle duplicates. | A payment counts once. If the same payment appears in two files, count it in the earlier one and list it in the report. |
    | Make a good report. | Every number in the report comes from a script saved in `work/`. Under each table, name the script. |
    | Don't make mistakes. | If a choice changes a total by more than $1,000, don't choose. Put both numbers in the report and say what the choice is. |

    A rule the agent can check itself against beats a rule about attitude. Say what to do when things are unclear, since that's where it went its own way in Part 2.

??? info "Details: `/init`, and where else `AGENTS.md` can live"

    Codex can write a first draft for you with `/init`. Don't use it today: the point is to turn what you learned into instructions, and `/init` doesn't know what you learned.

    Codex looks for the file in more than one place and joins what it finds: `~/.codex/AGENTS.md` for rules you want everywhere, then the top of the repository, then each folder down to the one you're working in. Files closer to where you're working come later and win. Together they're capped at about 32 KB, so a long one gets cut off.

    Other agents read the same file. `AGENTS.md` started with Codex and is now read by most coding agents, so what you write here isn't tied to one tool.

### 4b. Run it again

Quit Codex with `/quit` and start it again, so that it starts with a clean context and loads the new file. Check that it did:

```text
Summarize the instructions you were given for this folder.
```

Then give it exactly the same request as before, with one change:

```text
Read request.md and do what it asks. Save the report as report/report-v2.md.
```

Don't mention Part 3 or Elena's reply. Whatever it does differently has to come from `AGENTS.md`.

### 4c. Compare

Put the two reports side by side.

!!! question "Answer in `observations.md`"

    10. What did you put in `AGENTS.md`? Which lines are facts about this data, and which are rules about how to work?
    11. Compare `report-v2.md` with `report-v1.md`. Which numbers changed? For each, which line of `AGENTS.md` caused it?
    12. Which of your `AGENTS.md` instructions did the agent not follow, or follow only partly? How could you tell?
    13. You wrote those instructions once. Name one thing that belongs in `AGENTS.md` and one thing that should stay in the prompt you type, and say why.

Check the new total and the new fifth-place line yourself, the way you did in Part 3. If the report missed one of Elena's points or a number is wrong, fix `AGENTS.md`, not the report, and run it once more as `report-v3.md`.

---

## Part 5 — Read the session

*About 10 minutes.*

Codex saves every session as a file. This script prints your latest one from this folder, one step per line:

```bash
uv run show_session.py
```

In Lab 0 you labelled each message in the loop. Do it again here for the first 12 steps: is it **model** (text the model wrote for you), a **tool call** (the model asking for a command to be run), or a **tool result** (what came back)? Fill in the table in `observations.md`, then check yourself:

```bash
uv run show_session.py --labels
uv run show_session.py --full 7      # everything in step 7
```

!!! question "Answer in `observations.md`"

    14. This is the same loop as `run_agent()` in Lab 0. What are Codex's tools, as far as you can tell from the session? How do they differ from `count_letters` and `find_words`?
    15. Find one step where the agent checked its own work, and one place where it should have and didn't.
    16. Elena will repeat these numbers to the CFO. What would you change in the report, or tell her, before you sent it?

??? info "Details: what you can't see"

    The session file holds more than the script prints: the system prompt OpenAI wrote for Codex, the descriptions of its tools, your `AGENTS.md`, and a token count after every step. All of it is sent to the model on every step, the same way Lab 0 resent `messages`. Type `/status` in Codex to see how full the context window is. When a session gets long, `/compact` replaces the history with a summary, which frees space and loses detail.

Finish by writing the short **delegation and verification note** at the bottom of `observations.md`. Every lab from here on ends with one.

---

## Part 6 — Commit and push

```bash
git status
git add observations.md AGENTS.md report/
git commit -m "Lab 2 complete"
git push
```

Do this yourself, in your own terminal. Pushing is submitting: your last push before the deadline counts.

!!! tip "For Tuesday"

    Class opens with this lab. Have these ready:

    - Both reports open, and the number of commands each run took (`uv run show_session.py` counts them).
    - Your `AGENTS.md`. We'll put a few side by side.
    - Your answer to question 7: what changed between the two reports, and what caused it.

---

## Troubleshooting

??? failure "`codex: command not found` after installing"

    Open a new terminal. If it's still missing, run `npm config get prefix`; the `bin` folder inside that path has to be on your `PATH`. On Windows, close and reopen PowerShell.

??? failure "`check_setup.py` says Codex isn't signed in with ChatGPT"

    Run `codex logout`, then `codex login`, and choose **Sign in with ChatGPT** with your BYU account. If you see anything about an API key or a credit card, you're on the wrong path.

??? failure "Codex says you've hit a usage limit"

    Limits reset on a rolling window. `/status` shows where you are. While you wait, do Part 3, which needs no agent, and tell your instructor so we learn where the licence's limits are.

??? failure "It asks for approval on every command"

    You're still in read-only from Part 1. Type `/permissions` and choose the setting from step 1d, or quit and start `codex` with no flags.

??? failure "It wants network access, or wants to install a package"

    Read the command first. Installing a well-known package such as `pandas` is reasonable; say yes to that one command. Sending your files anywhere is not. If you're not sure what a command does, say no and ask it to explain.

??? failure "The second run produced the same report as the first"

    Check that the file is named exactly `AGENTS.md`, in capitals, at the top of the repo, and that you quit and restarted Codex after writing it. Then ask it to summarize its instructions (step 4b).

??? failure "`show_session.py` says no session was found"

    It looks for sessions that were started in this folder. Start `codex` from the repo folder, not from a folder above it.
