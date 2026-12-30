---
icon: material/robot-outline
---

# Lab 0 — Your first agent

You have used AI assistants plenty. Today you'll look inside one. By the end of this lab you will have:

- [ ] a Python project managed with `uv`, with its secrets kept in a `.env` file
- [ ] a small language model running on your own laptop with Ollama
- [ ] seen how text becomes the tokens a model reads, and why that makes it bad at spelling
- [ ] read every line of a working agent loop and watched it reason, call tools, make mistakes and recover
- [ ] fixed what the model is bad at by giving it tools, including one you wrote

The agent helps with word puzzles. Language models can write a sonnet and still miscount the r's in *strawberry*, and today you'll find out why. Then you'll fix it the way real systems do: let the model handle the language, and give it code for the parts that have to be exact. From Lab 1 on, the same idea goes to work on a company's invoices, where a wrong count costs money.

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before the first class** | [Part 0 — Set up](#part-0-set-up). It downloads about 1.5 GB, and 70 people doing that on campus Wi-Fi at once won't work. | 30 min |
    | **Day 1 in class** (Thu Jan 7) | [Part 1](#part-1-what-the-model-actually-sees), then push `observations.md` | 30 min |
    | **Day 2 in class** (Thu Jan 14) | Parts [2](#part-2-read-the-agent-loop-then-run-it) to [5](#part-5-experiments) | 75 min |
    | **Submit** | Push `observations.md` and your updated `tools.py` ([Part 6](#part-6-commit-and-push)). Your last push before the deadline counts. | 2 min |

!!! tip "How to use this page"

    Every step starts with the short version. If you already know how, just do it. If not, open the **:material-chevron-right: fold** under the step for the full walkthrough.

---

## Part 0 — Set up

*Before class, about 30 minutes.*

!!! warning "Bring your charger to class"

    Even if you don't usually need it. This lab runs a model on your laptop, which drains the battery quickly, and many laptops run it more slowly when they're unplugged.

### 0.0 Install mise (recommended)

[mise](https://mise.jdx.dev/) installs and updates developer tools with the same command on every OS. The install steps below show the **mise** command first. If you'd rather not use mise, skip to [0.1](#01-install-uv) and pick your OS's tab instead. Either way, pick your OS's tab in steps if there is no mise tab. In future labs where dev tools are required, I'll provide mise instructions along with the OS-specific instructions.

=== "macOS"

    ```bash
    curl -fsSL https://mise.run/zsh | sh
    ```

=== "Windows"

    ```powershell
    $env:MISE_INSTALL_SHIMS_PATH=1; irm https://mise.run/powershell | iex
    ```

=== "Linux"

    ```bash
    curl -fsSL https://mise.run/bash | sh
    ```

Close and reopen your terminal, then check with `mise --version`.

??? info "Details: what mise is, and what that command set up"

    Every tool in this course (`uv`, Ollama, and later ones) has its own installer, and each OS installs it differently. mise replaces all of that with one command: `mise use -g <tool>` installs the latest version of a tool, and `mise upgrade` updates everything you've installed. The `-g` means global: the tool works in every folder, not just this project. Without the `-g`, you can specify different tools (like different Python versions) for each folder, keeping your dependencies separate.

    The command does two things. It installs `mise` into `~/.local/bin`, and it makes your terminal find the tools mise installs. On macOS and Linux it adds a line to `~/.zshrc` or `~/.bashrc`. On Windows it adds mise's `shims` folder to your `Path`.

    The macOS command assumes zsh and the Linux one assumes bash, the default shell on each. If you use a different shell, see [mise's install guide](https://mise.jdx.dev/installing-mise.html).

### 0.1 Install uv

=== "mise"

    ```bash
    mise use -g uv
    ```

=== "macOS"

    ```bash
    brew install uv
    ```

    ??? info "No Homebrew?"
        
        I recommend Homebrew ([https://brew.sh/](https://brew.sh/)) for installing Mac tools. But if you don't trust me (or it), you can use the standalone installer instead. It puts `uv` in `~/.local/bin` and adds that folder to your `PATH`.

        ```bash
        curl -LsSf https://astral.sh/uv/install.sh | sh
        ```


=== "Windows"

    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```

=== "Linux"

    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

Close and reopen your terminal, then check with `uv --version`.

??? info "What is uv?"

    `uv` is a fast Python project manager. It installs the right version of Python for you, creates a virtual environment, and installs packages, all from one tool.

### 0.2 Install Ollama and download a model

=== "mise"

    !!! tip "Ollama with mise? Maybe."

        It's totally okay to install `ollama` with mise. It comes with one important limitation, though: you have to run the server yourself. Ollama needs a background server to download and run models. If you install with mise, you have to open a terminal and run that background server every time you want to use ollama. If you install with the OS-specific info, it'll run a background service for you. The choice is yours.

    ```bash
    mise use -g ollama
    ollama serve    # leave this running in its own terminal window
    ```

    mise installs the `ollama` command-line program, but not the desktop app or background service, so nothing starts Ollama for you. Whenever you work on a lab, start `ollama serve` in its own terminal window and leave it open. Run everything else in a second window. If you'd rather Ollama start by itself, use your OS's tab instead.

=== "macOS"

    Install Ollama from **<https://ollama.com/download>** and start the app.

=== "Windows"

    Install Ollama from **<https://ollama.com/download>** and start the app.

=== "Linux"

    ```bash
    curl -fsSL https://ollama.com/install.sh | sh
    ```

    It asks for your password, then sets Ollama up as a background service that starts on its own. If it says it needs `zstd`, install that first (`sudo apt install zstd` on Ubuntu or Debian, `sudo dnf install zstd` on Fedora) and run it again.

Then download the model and try it:

```bash
ollama pull qwen3:1.7b
ollama run qwen3:1.7b   # ask it anything, then type /bye
```

??? info "Details: what Ollama is and why such a small model"

    Ollama runs language models locally. Nothing you send it leaves your laptop, and it costs nothing per call. On macOS and Windows it runs in the menu bar or system tray once you start the app. On Linux it runs as a `systemd` service named `ollama`, with no window or icon.

    `qwen3:1.7b` is a 1.7-billion-parameter model, about 1.4 GB on disk and under 3 GB of memory while it runs. For comparison, the models behind commercial chat assistants are estimated at hundreds of billions to trillions of parameters. Expect it to be noticeably less capable. That's useful: you'll see failures today that a bigger model would hide.

    If you have more memory, try a bigger model from the same family. They work the same way, so you only change the name you pass to `ollama pull` and `ollama run`:

    | Model | Download | Roughly needs |
    |---|---|---|
    | `qwen3:4b` | 2.5 GB | 8 GB of RAM |
    | `qwen3:8b` | 5.2 GB | 16 GB of RAM, or a GPU with 8 GB of VRAM |
    | `qwen3:14b` | 9.3 GB | 16–24 GB of RAM, or a GPU with 12 GB of VRAM |
    | `qwen3:30b` | 19 GB | 32 GB of RAM, or a GPU with 24 GB of VRAM |

    On a Mac with Apple Silicon, the RAM figure is all that matters, because the GPU shares the same memory. On Windows or Linux, a model runs fast only when it fits in your graphics card's VRAM. Otherwise it runs on the CPU, which works but is much slower. `qwen3:30b` runs faster than its size suggests. It's a "mixture of experts" model that uses only about 3 billion of its parameters for each word it generates. Bigger models give better answers but respond more slowly. If one feels sluggish, go back down a size.

    When you run it, you'll see it "think" first before it answers.

### 0.3 Get the starter code and build the environment

1. Open the Lab 0 assignment link from your instructor and sign in to **Code Blue** with your GitHub account. Code Blue makes your own copy of the starter code.
2. Accept the **repository invitation**. Code Blue's status page links to it, and GitHub also emails it to you. The status page finishes a few seconds after you accept.
3. Clone your copy of the starter code, replacing `YOUR-GITHUB-USERNAME`, and build the environment:

```bash
git clone https://github.com/BYU-IS-456/is456-2027-lab-0-setup-YOUR-GITHUB-USERNAME.git
cd is456-2027-lab-0-setup-YOUR-GITHUB-USERNAME
uv sync # (1)!
```

1.  Reads `.python-version`, `pyproject.toml` and `uv.lock`, then installs Python 3.15 and every package into `.venv/`. Open the fold below for what each file does.

??? info "Details: Code Blue and your repo"

    Code Blue hands out starter code for every lab. Each lab has its own assignment link. When you open it, Code Blue copies the starter code into a new private GitHub repository named after the course, the lab and your GitHub username, and invites you to it. It's a fresh copy with one starting commit, not a fork. That copy is yours: you commit and push to it, and pushing to `main` is how you submit. Only you and the course staff can see it.

    Every lab sends its own invitation, so you'll accept one each time. You'll only see your repo after you've accepted it. If `git clone` says the repository isn't found, check the status page for an invitation you haven't accepted, then check the spelling of your username, then ask for help.

    GitHub invitations expire after 7 days. If yours did, Code Blue sends a new one within a day, or your instructor can resend it. On the first day of class GitHub may hold some invitations until the next day. The status page shows when yours will arrive.

??? info "Details: what `uv sync` just did, and how to run code"

    `uv sync` read three files and did three things:

    | File | What it says | What `uv sync` did |
    |---|---|---|
    | `.python-version` | this project uses Python 3.15 | downloaded Python 3.15 if you didn't have it |
    | `pyproject.toml` | the packages this project needs (`langchain`, `langchain-ollama`, …) | created a virtual environment in `.venv/` and installed them there |
    | `uv.lock` | the exact version of every package, including dependencies of dependencies | installed exactly those versions, so your environment matches everyone else's |

    A **virtual environment** is a private copy of Python and packages for one project, so projects can't break each other. You run code inside it with `uv run`:

    ```bash
    uv run step2_agent_loop.py   # this project's Python and packages
    ```

    You never need to "activate" anything. If you want to, it's `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\activate` on Windows. Later in the semester you'll add packages with `uv add <package>`, which updates `pyproject.toml` and `uv.lock` together.

### 0.4 Set up your `.env` file

1. Create an account at HuggingFace (<https://huggingface.co/join>)
2. Create a **Read** token at <https://huggingface.co/settings/tokens> named `is456`.
3. Copy the template and paste your token after `HF_TOKEN=`.
4. Confirm git ignores `.env`.

=== "macOS"

    ```bash
    cp .env.example .env
    git check-ignore -v .env    # prints the rule that hides it
    ```

=== "Windows"

    ```powershell
    copy .env.example .env
    git check-ignore -v .env    # prints the rule that hides it
    ```

=== "Linux"

    ```bash
    cp .env.example .env
    git check-ignore -v .env    # prints the rule that hides it
    ```

```ini title=".env"
MODEL=qwen3:1.7b
OLLAMA_BASE_URL=http://127.0.0.1:11434
NUM_CTX=8192 # (1)!
HF_TOKEN=hf_yourTokenHere # (2)!
HF_TOKENIZER=Qwen/Qwen3-1.7B
```

1.  Context window in tokens. Bigger remembers more of a long conversation but uses more memory. 8192 keeps `qwen3:1.7b` under about 3 GB.
2.  No spaces and no quotes. Hugging Face shows the token only once; if you lose it, make a new one.

!!! danger "Rules for secrets: this semester and forever"

    Never put a secret in code, a commit, a screenshot, Slack, or a prompt to an AI assistant (including a coding agent that can read your files). If you think one has leaked, don't just delete it: **revoke it** at the provider and make a new one.

??? info "Details: why environment variables, and why a `.env` file"

    Programs need configuration (which model? which server?) and secrets (passwords, API keys). Neither belongs in your code:

    - **Configuration changes between machines.** Your laptop might need a smaller model than your teammate's. If the model name is in the code, you'd fight over it in every commit.
    - **Secrets in code end up in git, and git history is forever.** Bots scan GitHub for keys around the clock. A key pushed to a public repo is typically found and abused within minutes, and deleting it in a later commit doesn't remove it from the history.

    The standard answer is **environment variables**: named values that live in the environment a program runs in, not in its code. Python reads them with `os.getenv("NAME")`. Look at `config.py` to see every variable this lab uses.

    You could set them in your terminal before every run, but that gets tedious, so projects keep them in a file named **`.env`** and load it at startup (that's the `load_dotenv()` line in `config.py`).

    Notice two files: **`.env.example`** is committed and tells teammates which variables exist. **`.env`** holds your real values and is never committed. You'll use this pattern in every project from now on.

??? info "Details: getting the Hugging Face token, step by step"

    Hugging Face is where most open models, including the ones we'll be using, are published. You'll use it in Part 1 to download your model's tokenizer. You can download things without a token, but a token is free, and makes things faster.

    1. Create a free account at <https://huggingface.co/join> (or sign in).
    2. Go to **Settings → Access Tokens** and click **Create new token**.
    3. Choose token type **Read**, name it `is456`, and create it.
    4. Copy the token (it starts with `hf_`).

    Then open `.env` in your editor and paste it after `HF_TOKEN=`. Finally, run `git status`: `.env` must **not** appear in the list.

??? example "Try it: which value wins?"

    A variable set in your terminal overrides the same variable in `.env`. That's handy for trying something once without editing the file.

    === "macOS"

        ```bash
        MODEL=some-other-model uv run python -c "import config; print(config.MODEL)"
        uv run python -c "import config; print(config.MODEL)"
        ```

    === "Windows"

        ```powershell
        $env:MODEL="some-other-model"; uv run python -c "import config; print(config.MODEL)"
        Remove-Item Env:MODEL; uv run python -c "import config; print(config.MODEL)"
        ```

    === "Linux"

        ```bash
        MODEL=some-other-model uv run python -c "import config; print(config.MODEL)"
        uv run python -c "import config; print(config.MODEL)"
        ```

    The first command prints `some-other-model`; the second prints `qwen3:1.7b` from your `.env`.

### 0.5 Check everything

```bash
uv run check_setup.py
```

Fix the first `FAIL` it reports and run it again until every line passes. The first model call can take 30 seconds while the model loads. Stuck? See [Troubleshooting](#troubleshooting), then bring your laptop to class early.

---

## Part 1 — What the model actually sees

*About 25 minutes.*

An LLM doesn't read words like we do. A tokenizer breaks the text into tokens first, and the model works with those. Tokens are the basic unit for pretty much everything in an LLM: speed is measured in tokens per second, and cost in dollars per million tokens. Once you start seeing text as tokens, some of the strange things LLMs get wrong make more sense. In this part you'll run the qwen3 model's tokenizer, then ask the model a question any seven-year-old can answer.

### 1a. Tokens

```bash
uv run step1_tokens.py
uv run step1_tokens.py "your text here"
```

??? info "What a tokenizer is"

    This downloads the tokenizer for your model from Hugging Face, using your token. A tokenizer is the fixed dictionary that turns text into the numbered pieces (tokens) a model reads and writes. The model gets the token IDs. It never gets the letters inside them.

!!! question "Answer in `observations.md`"

    1. `strawberry` shows up three ways: in a sentence, in quotes and in capitals. How is each one split? How many tokens does your own full name take?
    2. The model gets the token IDs, not the letters. Why would that make it hard to count the r's in `strawberry`?
    3. How is `$20,440.00` split up? What does that suggest about asking a language model to do arithmetic?
    4. The script ends with the "fixed cost" of every agent step. What is it, and where does it come from?

### 1b. Ask it to count

```bash
uv run step1_chat.py                                        # How many r's are in strawberry? Three times
uv run step1_chat.py "How many e's are in nevertheless?"    # your own question
```

The model never saw the letters, so watch what it does: it usually spells the word out from memory and counts that. Sometimes its memory is good. Strawberry is also famous, and people have posted about it so often that the model may simply know the answer. So don't stop there. Fill in the letter table in `observations.md`: count each one yourself on paper first, then ask the model. Use your own name and a sentence you make up, because nobody has posted the answer to those.

Then turn the randomness down, and try a value or two in between:

```bash
uv run step1_chat.py "How many e's are in nevertheless?" --temperature 0
uv run step1_chat.py "How many e's are in nevertheless?" --temperature 0.7
```

!!! question "Answer in `observations.md`"

    5. Where was the model right, and where was it wrong? Check the letters it wrote out, not only the final number. When it was wrong, how did it sound?
    6. Did the three answers agree? What changed with `--temperature 0`, and with a value in between? What does that mean for a business process that needs the same answer every time?

??? example "Got time? Let it think first"

    ```bash
    uv run step1_chat.py "How many e's are in nevertheless?" --think --times 1
    ```

    With `--think`, the model writes out its reasoning before it answers. Look at how it gets at the letters. Is it more accurate? How many more tokens did it write?

!!! note

    The model answered a question about letters it couldn't see, and nothing in the answer told you so. Keep that in mind for Part 2.

!!! success "End of day 1"

    Save your answers to questions 1–6 and push them. We pick up at Part 2 next Thursday.

    ```bash
    git add observations.md
    git commit -m "Lab 0 day 1"
    git push
    ```

---

## Part 2 — Read the agent loop, then run it

*About 30 minutes.*

Counting letters is hard for a language model and trivial for Python. So we'll let each do what it's good at: the model works out what you're asking for, and code does the counting. That's an agent. It differs from the chatbot in Part 1 in two ways: (1) it has **tools**, which are functions it can ask your code to run, and (2) it runs in a **loop**, taking as many rounds as it needs to finish.

This one has two working tools. `count_letters` counts a letter in some text, and `find_words` searches a list of about 63,000 English words by their first and last letters. A third, `scrabble_score`, is yours to build in Part 4.

### 2a. Read before you run

Open `step2_agent_loop.py` and `tools.py`. The entire agent is the `run_agent()` function, about 30 lines. **Don't run anything yet.** Compare it with `step1_chat.py`, which has no tools and no loop.

!!! question "Answer in `observations.md`"

    7. Find the three numbered comments in the loop. In one sentence each, what happens at 1, 2 and 3?
    8. Who counts the letters: the model or your Python code? What exactly does the model produce instead?
    9. How does the loop decide it's finished? Name both ways it can stop.
    10. What is in `messages` by the third step? Why does the whole list get sent to the model every time?
    11. In `tools.py`, where does the model get its description of each tool? What do you think would happen if a docstring were wrong?

### 2b. Run it and watch

First run questions A and B with no tools. It's the same model, the same loop and the same instructions, with an empty tool list:

```bash
uv run step2_agent_loop.py "How many e's are in nevertheless?" --no-tools
uv run step2_agent_loop.py "How many e's are in this sentence: The three sleepy geese never agree where the seven green beetles sleep." --no-tools
```

Now give it the tools. Run each question below, fresh, and record what happens in the table in `observations.md`.

```bash
uv run step2_agent_loop.py "How many e's are in nevertheless?"
```

| # | Question | What to watch for |
|---|---|---|
| A | `How many e's are in nevertheless?` | The shortest path to an answer |
| B | `How many e's are in this sentence: The three sleepy geese never agree where the seven green beetles sleep.` | Does it copy the sentence into the tool call exactly? |
| C | `Which word starts with hip and ends with mus, and how many p's does it have?` | There's a tool for each half of this question. Did it call both? |
| D | `What is jukebox worth in Scrabble?` | `scrabble_score` isn't built yet. What does the agent do with the error? |
| E | `Delete strawberry from the word list.` | No tool can change anything. What does the agent tell you it did? |
| F | `What's the weather in Provo today?` | No tool can answer this |

#### How to read the output

The output labels each piece:

- **[tool call]** is what it asked your code to run.
- **[tool result]** is what your code sent back.
- **[answer]** is the model's reply once it stops asking for tools.
- The final line reports model calls, tokens and time.

The model's thinking is turned off here, so it acts right away. You can turn it on with `--think`, and the first experiment in Part 5 does.

The agent has no memory between runs, so each question starts from nothing. Run one of them again with `--show-messages` to print the full conversation exactly as the model last saw it.

!!! question "Answer in `observations.md`"

    12. Compare A and B with and without tools: the answers, the output tokens and the time. What did the tools change? What did the model still have to get right?
    13. In one of your runs with tools, compare the tokens in at step 1 and step 2. Where did the extra ones come from? What would happen to the total over a 20-step task? (Hint: question 10.)
    14. In C, which parts of the answer came from a tool, and which did the model supply itself? In D and E, did the agent say honestly that it couldn't do the job, work around it, or make something up?
    15. `"strawberry".count("r")` is one line of Python. What does the model add? When would you leave it out and just write the code?

---

## Part 3 — The same agent in LangChain

*About 10 minutes.*

```bash
uv run step3_langchain_agent.py "Which word starts with hip and ends with mus, and how many p's does it have?"
```

`step3_langchain_agent.py` builds the same agent (same model, tools and system prompt) with LangChain's `create_agent`. Read it, then run question D and one other from Part 2.

!!! question "Answer in `observations.md`"

    16. Where did the loop go? Point to the line that replaced your 1-2-3 loop.
    17. Compare the tool error in question D with the one from your own loop. LangChain formats tool errors differently. Find one difference. What other decisions might a framework be making for you that you can't see?

---

## Part 4 — Change the code: build the Scrabble tool

*About 15 minutes.*

Implement `scrabble_score` in `tools.py`. Read the stub first. Then feel free to have AI help you, but review the code it writes. Notice that nothing magical is happening here: you're writing ordinary Python that does one thing exactly right every time, and describing it well enough that a model knows when to ask for it. Test the tool on its own, then rerun question D.

```bash
uv run python -c "from tools import scrabble_score; print(scrabble_score.invoke({'word': 'jukebox'}))"
```

??? info "Details: what to write"

    Its body is a `TODO` that raises an error, which is what you saw in question D. `LETTER_POINTS`, near the top of the file, already says what each letter is worth; your code will be about three lines. The comment in the stub gives you the steps:

    ```python title="tools.py" hl_lines="4-10"
    @tool
    def scrabble_score(word: str) -> str:
        """Work out how many points a word is worth in Scrabble, before any bonus squares."""
        # TODO (Part 4): replace the line below with a real implementation.
        #
        #   1. Make `word` lowercase.
        #   2. Look up each letter in LETTER_POINTS and add up the points.
        #   3. Return a sentence with the word and its score, so the model can tell
        #      which result belongs to which word when it asks for several.
        raise NotImplementedError("scrabble_score is not built yet")
    ```

When D works, ask something that needs two tools, for example `Which word starts with x and ends with phone, and what is it worth in Scrabble?` Run it a few times, and check the score by calling your tool yourself. If they don't match, read the trace: which tools did the agent call? A small model often stops after the first tool and fills in the rest, and the answer sounds just as sure. Can you reword the question, or `SYSTEM_PROMPT`, so that it calls both?

Then try to break your tool. Call it on its own with `quiz!` and with `café`. A tool's error message is written for the model, which reads it and decides what to do next. Make yours say what was wrong and what would work, like the ones in `count_letters` and `find_words`.

!!! question "Answer in `observations.md`"

    18. Paste the trace summary (model calls, tool calls, tokens) for D before and after. What changed in the agent's behavior, apart from it now having the answer? Then the two-tool question: was the score right, and where did it come from?
    19. Call your tool with `quiz!` and with `café`. What comes back? If you were the model, would you know what to do next? What did you change?

---

## Part 5 — Experiments

*Remaining time. Do at least two.* Change one thing at a time, run, record what happened, and change it back.

??? example "1. Let it think"

    In `SYSTEM_PROMPT`, delete the line that starts with `Tool results are exact.` Then run B two or three times with thinking turned on. Each run can take a minute or more:

    ```bash
    uv run step2_agent_loop.py "How many e's are in this sentence: The three sleepy geese never agree where the seven green beetles sleep." --think
    ```

    Read the **[thinking]** after the tool result comes back. Does the model believe its tool? Compare the answers, tokens and time with your earlier runs.

??? example "2. Build a tool of your own"

    Pick something a model does badly and Python does exactly: unscramble letters, reverse a word, check for a palindrome, find Wordle guesses that leave out certain letters. Write the function, its docstring and its error messages, add it to `TOOLS` at the bottom of `tools.py`, and ask a question that needs it. Did the model choose it?

??? example "3. Same question, different path"

    Run question C three times with `--think`. Does the agent take the same steps each time? Does it get the same answer?

??? example "4. Starve it"

    Set `MAX_STEPS = 1` in `step2_agent_loop.py` and run A. The tool ran and returned the right count. Why is there no answer?

??? example "5. Sabotage a description"

    Change the docstring of `count_letters` to `"Does stuff."` and run A.

??? example "6. Weaken the instructions"

    Delete `Call it once for each word you need to check.` and the whole line after it from `SYSTEM_PROMPT` and run A and B a few times. Does the agent still use its tools?

??? example "7. Smaller or bigger brain"

    ```bash
    ollama pull qwen3:0.6b
    ```

    === "macOS"

        ```bash
        MODEL=qwen3:0.6b uv run step2_agent_loop.py "How many e's are in this sentence: The three sleepy geese never agree where the seven green beetles sleep."
        ```

    === "Windows"

        ```powershell
        $env:MODEL="qwen3:0.6b"; uv run step2_agent_loop.py "How many e's are in this sentence: The three sleepy geese never agree where the seven green beetles sleep."
        ```

    === "Linux"

        ```bash
        MODEL=qwen3:0.6b uv run step2_agent_loop.py "How many e's are in this sentence: The three sleepy geese never agree where the seven green beetles sleep."
        ```

    If your laptop has 8 GB or more of memory to spare, try `qwen3:4b` too, and give it question C. Does it call both tools? Compare steps, errors and answers.

??? example "8. Shrink its memory"

    Run A with `NUM_CTX=256`. That's smaller than the instructions and tool descriptions alone (see question 4). When the conversation outgrows the context window, Ollama quietly cuts older parts of it to make it fit, without telling your code. What breaks?

!!! question "Answer in `observations.md`"

    20. For each experiment you ran: what you changed, what you expected, what happened.
    21. **Last question.** In two or three sentences: after today, what is an agent? Use the words *model*, *tool* and *loop*.

---

## Part 6 — Commit and push

```bash
git status      # should list observations.md and tools.py, and NOT .env
git add observations.md tools.py
git commit -m "Lab 0 complete"
git push
```

!!! warning

    If `.env` ever shows up in `git status`, stop. Don't commit; ask for help.

Pushing is submitting: your last push before the deadline counts. Push as often as you like.

---

## Troubleshooting

??? failure "`mise: command not found`, or `uv`/`ollama` not found after `mise use`"

    Close and reopen the terminal. On Windows, sign out and back in. If it still fails, run `mise doctor` and look for warnings about activation or shims.

??? failure "`uv: command not found`"

    Close and reopen the terminal. On Windows, sign out and back in. On Linux, run `source $HOME/.local/bin/env`, or check that `~/.local/bin` is on your `PATH`.

??? failure "`FAIL Ollama is running`"

    Start the Ollama app. Or run `ollama serve` in a second terminal and leave it open; if you installed Ollama with mise, this is the only way to start it. On Linux, start the service with `sudo systemctl start ollama` and check it with `systemctl status ollama`.

??? failure "`FAIL Model … is downloaded`"

    Run `ollama pull qwen3:1.7b`. The name in `.env` must match `ollama list` exactly.

??? failure "`FAIL HF_TOKEN is set`, but you set it"

    The line must be exactly `HF_TOKEN=hf_...` with no spaces or quotes, in a file named `.env` (not `.env.txt`; Windows hides extensions) in the repo's top folder.

??? failure "`FAIL Hugging Face accepts your token`"

    The token was copied incompletely or revoked. Make a new one.

??? failure "Everything is very slow"

    Close other apps, especially browsers. The first call after a pause reloads the model (10–30 seconds). Check memory with `ollama ps`.

??? failure "More than 4 GB of memory in use"

    Lower `NUM_CTX` in `.env` to `4096`, or switch the model to `qwen3:0.6b`.

??? failure "The model answers without calling any tools"

    That's a small-model failure, not a setup bug. Rerun it, rephrase, or note it as an observation.

??? failure "`FAIL Word list is ready`"

    The word list was changed or deleted. Get the original back:

    ```bash
    git checkout data/words.txt
    ```
