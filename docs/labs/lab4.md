---
icon: material/package-variant-closed
---

# Lab 4 — Package it and give it hands

!!! warning "Draft"

    This lab is still being reviewed and steps may change. The Code Blue assignment for this lab isn't open yet.

In Lab 2 you taught the agent about one folder with `AGENTS.md`. In Lab 3 you gave it rules for one repo. Today you extend it in the two ways that travel: a **skill**, which packages how to do a task so the agent can pick it up when it's needed, and an **MCP server**, which gives the agent tools that reach into a system. Then you run it with nobody watching. By the end of this lab you will have:

- [ ] read a skill, watched the agent choose to use it, and written one of your own with a script inside
- [ ] written a policy lookup, wrapped it and two database tools as an MCP server, and queried the Summit Ridge database from Codex
- [ ] compared three ways to give a model tools: a hand-written loop, LangChain and MCP
- [ ] run an agent from a script, unattended, with permissions you chose for that
- [ ] written a one-paragraph plan for Capstone 1

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up), including a short function to write, and bring a list of five tasks you repeat | 25 min |
    | **In class** | Parts [1](#part-1-a-skill) to [4](#part-4-capstone-1-plan) | 75 min |
    | **Submit** | Push your skill folder, `mcp_server.py`, `tools.py`, `run_digest.py`, `capstone1-plan.md` and `observations.md` ([Part 5](#part-5-commit-and-push)) | 2 min |

!!! tip "How to use this page"

    Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step.

---

## Part 0 — Set up

*Before class, about 25 minutes.*

Clone the repo, replacing `YOUR-GITHUB-USERNAME`, and build the environment:

```bash
git clone https://github.com/BYU-IS-456/is456-2027-lab-4-skills-mcp-YOUR-GITHUB-USERNAME.git
cd is456-2027-lab-4-skills-mcp-YOUR-GITHUB-USERNAME
uv sync
uv run check_setup.py
```

Then two things:

1. Copy the `data` folder from your **Lab 2** repo into this repo's `samples` folder and name it `lab2`, so that you have `samples/lab2/spend-2026-07.csv` and the rest.
2. Write `lookup_policy` in `tools.py`. It searches the purchasing policy in `data/policy.md` for a topic. The comment in the stub gives you the steps, and your code will be about six lines. AI can help, but review what it writes. Then test it:

    ```bash
    uv run python -c "import tools; print(tools.lookup_policy('new vendors'))"
    ```

!!! question "Answer in `observations.md`"

    **Setup question.** Call your function with the topic `duplicate invoices` and count how many sections come back. Why so many? What are the limits of matching on keywords? (We fix this properly in Lab 7.)

There's no `.env` in this lab. Codex keeps its own sign-in, and nothing else here needs a secret.

**Also before class:** write down five tasks you do over and over. Anything counts: formatting citations, renaming screenshot files, checking a group project's commit history, turning lecture notes into flashcards, building the same pivot table every week.

??? info "Details: what's in the repo"

    | File | What it is |
    |---|---|
    | `.agents/skills/export-profile/` | A sample skill to read: instructions plus a script |
    | `tools.py` | Two database tools, and the `lookup_policy` you write |
    | `mcp_server.py` | The MCP server. One tool is wrapped; you add the other two |
    | `try_server.py` | A small MCP client, to see what the server tells an agent |
    | `run_digest.py` | Runs Codex with nobody watching |
    | `data/` | The Summit Ridge purchasing database builder and purchasing policy |
    | `capstone1-plan.md` | Your Capstone 1 plan |

---

## Part 1 — A skill

*About 30 minutes.*

### 1a. Read one

Open `.agents/skills/export-profile/SKILL.md`, then the script next to it in `scripts/`. It's Lab 2's lesson written down so that nobody has to learn it twice.

A skill is a folder. `SKILL.md` starts with a name and a description, and the rest is instructions. Anything else in the folder, such as a script, is there for the instructions to point at.

!!! question "Answer in `observations.md`"

    1. Which single line decides whether the agent ever uses this skill? What is in the rest of the file for?

??? info "Details: how a skill gets into the context window"

    When a session starts, Codex reads only the name and description of every skill it can find and puts that short list in the context. The body of `SKILL.md` is loaded later, and only if the model decides the task matches the description. That's why skills scale where `AGENTS.md` doesn't: fifty skills cost fifty descriptions, not fifty pages.

    Codex looks for skills in `.agents/skills` in the folder you're in and every folder above it up to the top of the repo, then in `~/.agents/skills` for your personal ones. A few come built in.

    The same folder format is read by other agents too, so a skill isn't tied to Codex.

### 1b. Watch the agent choose it

Start Codex in the repo folder and type `/skills` to see what it found. Then ask for something that fits the description, without naming the skill:

```text
Summarize what we paid vendors in the files in samples/lab2. Don't write a report file, just tell me.
```

Watch what it runs first.

!!! question "Answer in `observations.md`"

    2. Did the agent use the skill? How could you tell from the screen?

If it didn't, you can ask for a skill by name with a dollar sign: `$export-profile`. Compare what it flags with what you found by hand in Lab 2.

### 1c. Pick a task of your own

Take your list of five tasks. Pick the one that:

- you do often enough to care,
- has a part a script could do exactly (counting, renaming, converting, checking a format), and
- you can check the result of in under a minute.

!!! question "Answer in `observations.md`"

    3. List your five tasks.
    4. Which one did you turn into a skill, and why that one? What does the script inside it do that instructions alone could not?

### 1d. Build it

Make a folder for it under `.agents/skills/`, with a short lowercase name and hyphens:

```text
.agents/skills/your-skill-name/
├── SKILL.md
└── scripts/
    └── something.py
```

Write `SKILL.md` yourself. Start from the description: one or two sentences that say exactly when to use the skill and when not to. Then the steps. Have Codex help with the script if you like; you know how to review that now.

??? info "Details: writing a description that triggers"

    The description is a search target, and the model is doing the searching. Write the words a request would contain.

    | Weak | Stronger |
    |---|---|
    | Helps with citations. | Format a list of sources as APA 7 references. Use when the user pastes URLs, DOIs or messy citations and asks for a reference list or bibliography. Don't use for in-text citations. |
    | File utilities. | Rename screenshot files to `YYYY-MM-DD-topic.png` from their creation date and a topic the user gives. Use when asked to tidy, rename or organize screenshots. |

    Say when *not* to use it. A skill that triggers on everything is as much of a problem as one that never triggers.

??? info "Details: Codex asks permission to write in `.agents`"

    Codex treats `.agents` as protected even when it may write to the rest of the folder, so that an agent can't quietly change its own skills. If you ask it to create files there it will stop and ask. That's the wall from Lab 2 doing its job. Creating the files yourself in your editor avoids the question.

    Codex also has a built-in skill for making skills: `$skill-creator`. Try it after you've written one by hand.

### 1e. Test on three inputs, and revise

Start a **new** session (`/new`) for each test so that earlier turns can't help. Try three different inputs, and for at least one of them don't name the skill. Record each in the table in `observations.md`: what you gave it, what you expected, what happened, and what you changed in the skill afterwards.

!!! question "Answer in `observations.md`"

    5. Most of your revisions were to which part: the description, the instructions, or the script? What does that tell you about what a skill is?

---

## Part 2 — An MCP server

*About 25 minutes.*

A skill tells the agent *how*. It can't reach anything the agent's shell can't reach. To give an agent a database, a ticket system or an API, you give it tools, and the standard way to do that across agents is the **Model Context Protocol**: the agent starts a small server program and asks it two questions, "what tools do you have?" and "run this one".

### 2a. Read the tools

Open `tools.py`. Its three functions reach into Summit Ridge's purchasing records: `list_tables` and `run_sql` query a database of vendors, purchase orders, receipts and invoices, and `lookup_policy` is the one you wrote before class. They're like your Lab 0 tools without LangChain's `@tool` line: plain functions that don't know who will call them.

### 2b. Wrap them

Open `mcp_server.py`. `list_tables` is already offered as a tool. Add `run_sql` and `lookup_policy` the same way, at the two `TODO`s. Then ask the server what it offers, the way an agent would:

```bash
uv run try_server.py
uv run try_server.py list_tables
uv run try_server.py run_sql query="SELECT COUNT(*) FROM vendors"
uv run try_server.py lookup_policy topic="duplicate invoices"
```

!!! question "Answer in `observations.md`"

    6. What exactly does the server send about each tool? Where did each piece come from in `mcp_server.py`?
    7. Why must `mcp_server.py` never call `print()`?

??? info "Details: what `try_server.py` is doing"

    It's an MCP client in about 30 lines. It starts `mcp_server.py` as a child process and exchanges JSON messages with it over the process's standard input and output: `initialize`, then `tools/list`, then `tools/call`. Codex does the same three things and passes the tool list to the model, exactly as `bind_tools(TOOLS)` did in Lab 0. Because standard output is the wire, a stray `print()` in the server corrupts the conversation.

### 2c. Break it on purpose

Send the server a query with a typo:

```bash
uv run try_server.py run_sql query="SELEC * FROM vendors"
```

Read what came back as the tool's result, below the `-> call` line. Ignore the long traceback, which is the server's own log and never reaches the agent. In Lab 0 the model saw your tool's own error message and could try something else. What would it learn from this one?

Fix it in `mcp_server.py`: catch the exception inside your `run_sql` tool and return the error message as text, starting with `ERROR:`. Run the bad query again and check that the result now says what went wrong.

??? info "Details: why the error disappeared"

    In Lab 0's loop, *your* code caught the exception and turned it into a message for the model: `result = f"ERROR: {error}"`. Here the loop isn't yours. The MCP library catches the exception instead and, so that a server doesn't leak its internals to whoever is connected, replaces it with "Error executing tool". That's a sensible default for a stranger's server and a bad one for an agent trying to correct a query. A tool's error messages are part of its interface, and you write them for the model.

### 2d. Connect it to Codex

Tell Codex how to start your server. The path has to be the full path to this folder:

=== "macOS and Linux"

    ```bash
    codex mcp add summit-ridge -- uv run --directory "$(pwd)" mcp_server.py
    codex mcp list
    ```

=== "Windows"

    ```powershell
    codex mcp add summit-ridge -- uv run --directory "$PWD" mcp_server.py
    codex mcp list
    ```

Start Codex and type `/mcp`. You should see `summit-ridge` and its three tools. Then ask:

```text
Using the summit-ridge tools: which pending invoices are for more than their purchase order amount, and does the purchasing policy allow any of them to be paid?
```

!!! question "Answer in `observations.md`"

    8. Which tools did it call, in what order? Paste the SQL it wrote.
    9. You have now given a model tools three ways: with a hand-written loop, with LangChain and through MCP. What stayed the same each time, and what changed?
    10. Codex ran in a sandbox. Did the MCP server? What actually stops `run_sql` from deleting the vendors table?
    11. You install an MCP server from a stranger's GitHub repo. Name two things it could do, and say what would stop each.

??? info "Details: the sandbox doesn't cover MCP servers"

    The sandbox wraps the shell commands the model asks Codex to run. An MCP server is a separate program that Codex starts for you, with your permissions, outside that wall. It can read your files and use the network like anything else you run. What limits it is its own code. Look at `connect()` in `tools.py`: the database is opened with `mode=ro`, so a write fails no matter what SQL the model sends. Try it:

    ```bash
    uv run try_server.py run_sql query="DELETE FROM vendors"
    ```

    That's a control. "Please only write SELECT statements" in a docstring is a request.

    The same goes for servers and skills you didn't write. Installing one is running someone else's code and putting someone else's text in your agent's context. Read both first.

---

## Part 3 — Running without you

*About 15 minutes.*

So far you've been in the chair, approving things. `codex exec` runs one prompt with no chat window and exits. It's how an agent gets put on a schedule.

### 3a. Read the script

Open `run_digest.py`. Read the `PROMPT`. It asks for the Monday digest of pending invoices that break a rule, using only your MCP tools.

### 3b. Choose the permissions

Near the top is `SANDBOX = "CHOOSE-ME"`. Nobody will be there to click approve, so this setting is all the supervision the run gets. Decide what this task needs, and set it.

### 3c. Run it

```bash
uv run run_digest.py
```

It writes `digest.md`. Check two of its rows against the database yourself, with `try_server.py` or any SQLite tool:

```bash
uv run try_server.py run_sql query="SELECT * FROM invoices WHERE invoice_number = 'INV-1067'"
```

Then run it a second time and compare the two digests. To see every step of an unattended run, add `--events` and open `digest-events.jsonl`.

!!! question "Answer in `observations.md`"

    12. Which sandbox did you choose for `run_digest.py`, and why is that enough for this task?
    13. Read `digest.md`. Check two of its rows against the database yourself. Were they right? Then say how you'd find out whether a row is **missing** from the table.
    14. Run it a second time. Is the digest the same? What would the AP manager need for this to be trusted every Monday?
    15. In Lab 2 you were there to approve each command. Here nobody is. List what you'd tighten before scheduling this: permissions, tools, the prompt, the output.

??? info "Details: what `codex exec` does differently"

    - It starts **read-only** unless you say otherwise. Writing files needs `--sandbox workspace-write`.
    - There is nobody to ask, so anything that would need approval fails, and the failure goes back to the model.
    - Progress goes to standard error and the final message to standard output, so a script can capture the answer. `--output-last-message FILE` saves it; `--json` prints every step as a line of JSON.
    - It uses the same sign-in as the chat window. On a server you'd give it a credential of its own with the least access that works.

??? info "Details: choosing what to automate"

    A task is a good candidate for an unattended run when it is **repeated**, its output is **cheap to check**, and a wrong answer is **cheap to get**: a digest that a person reads, not a payment that goes out. Lab 8 comes back to this with approval gates.

---

## Part 4 — Capstone 1 plan

*About 5 minutes.*

Capstone 1 is a tool or automation for a piece of your own work, built with an agent, demoed on Thursday Feb 18. Open `capstone1-plan.md` and write one paragraph that answers its five questions. The skill you made in Part 1 can be the start of it.

Finish the **delegation and verification note** at the bottom of `observations.md`.

---

## Part 5 — Commit and push

```bash
git status
git add .agents mcp_server.py tools.py run_digest.py capstone1-plan.md observations.md
git commit -m "Lab 4 complete"
git push
```

`digest.md` is ignored by git on purpose: it's output, and you can make it again.

When the lab is graded you can take the server back out of Codex with `codex mcp remove summit-ridge`.

!!! tip "For Tuesday Feb 23 (there's no Tuesday class next week)"

    Class opens with this lab. Have these ready:

    - Where your skill revisions went: the description, the steps or the script (question 5).
    - Your answer to question 10: what actually stopped `run_sql` from deleting a table.
    - The two rows of the digest you checked, and how you'd find a row that's missing (question 13).

---

## Troubleshooting

??? failure "`/skills` doesn't list my skill"

    The file must be named `SKILL.md`, in capitals, inside its own folder under `.agents/skills/`. The top of the file must be the two `---` lines with `name:` and `description:` between them. Quit Codex and start it again from the repo folder.

??? failure "The agent never uses my skill unless I name it"

    Rewrite the description with the words your request uses, and say when to use it. Test in a new session each time.

??? failure "`try_server.py` prints a long traceback and stops"

    Read the last line. `ModuleNotFoundError: mcp` means `uv sync` hasn't run. A `SyntaxError` is in your `mcp_server.py`. If the output is garbled JSON, something in the server is calling `print()`.

??? failure "`/mcp` shows the server as failed, or shows no tools"

    Run `codex mcp get summit-ridge` and check that the path after `--directory` is this folder and still exists. If you moved or renamed the repo, `codex mcp remove summit-ridge` and add it again. Then check that `uv run try_server.py` works on its own.

??? failure "Codex asks for approval every time it uses an MCP tool"

    That's the default for tools it doesn't know. Approve it for the session. Notice that you're being asked: Part 3 is about what happens when nobody is there to answer.

??? failure "`run_digest.py` finishes but the digest says the tools weren't available"

    Check `codex mcp list`. If the server is there, run with `--events` and read `digest-events.jsonl` for the first error. Write down what you find for question 15.
