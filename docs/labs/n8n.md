---
icon: material/sitemap-outline
---

# Lab — Workflow or agent? Learn n8n

!!! warning "Draft"

    This lab is not on the schedule yet, and steps may change. The [starter repo](https://github.com/BYU-IS-456/lab-n8n) is up, but the Code Blue assignment for it isn't open yet. It was tested on n8n 3.4.2 in Docker on Linux, not yet on a Mac or Windows laptop. The starter repo now runs 3.5.6, a security update.

In Lab 1 you asked a model to triage every invoice, and a small model got about 70% of them right. Most of those decisions never needed a model. "Is the vendor inactive?" is a lookup. "Is the invoice more than 5% over the PO?" is arithmetic. In this lab you build the same triage in **n8n**, a tool that lets you draw an automation as boxes and arrows, and you find out which parts of the job belong to rules, which belong to a model, and what you give up when you hand the whole thing to an agent. By the end you will have:

- [ ] built and run a workflow in n8n: a trigger, nodes, and data flowing between them
- [ ] turned six policy rules into a branching workflow and scored it
- [ ] added one model step for the part of the job that needs reading
- [ ] built the same triage as an AI agent and compared score, speed and explainability
- [ ] exported both workflows as files you can commit

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up). One large download. | 15 min |
    | **In class** | Parts [1](#part-1-your-first-workflow) to [4](#part-4-the-same-job-as-an-agent) | 75 min |
    | **Submit** | Push `observations.md` and your two exported workflows ([Part 5](#part-5-export-commit-and-push)). Your last push before the deadline counts. | 5 min |

!!! tip "How to use this page"

    Same as the earlier labs. Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step.

    n8n is a visual tool, so this page tells you what to click. Names of things on screen are in **bold**. Text you type or paste is in `code`.

---

## Part 0 — Set up

*Before class, about 15 minutes. Most of it is waiting for a download.*

You need Ollama and `qwen3:1.7b` from Lab 0, and your `prompt.md` from Lab 1.

### 0a. Get the repo

Clone this lab's repo, replacing `YOUR-GITHUB-USERNAME`, and move into it:

```bash
git clone https://github.com/BYU-IS-456/is456-2027-lab-n8n-YOUR-GITHUB-USERNAME.git
cd is456-2027-lab-n8n-YOUR-GITHUB-USERNAME
```

It holds `compose.yaml`, which starts n8n, plus `observations.md` and an empty `workflows/` folder. There's no code to install.

### 0b. Start n8n

n8n runs on your own laptop for this lab, inside Docker. Nothing you build leaves your machine.

1. If you don't have Docker Desktop, install it from <https://www.docker.com/products/docker-desktop/> and open it. Wait until it says the engine is running.
2. In a terminal, inside the repo folder, start n8n:

    ```bash
    docker compose up
    ```

The first run downloads the n8n image, which takes a few minutes. It's ready when you see `Editor is now accessible via: http://localhost:5678`. Leave this terminal open. Pressing ++ctrl+c++ stops n8n, and `docker compose up` starts it again with your work still there.

!!! warning "Inside the container, `localhost` is not your laptop"

    n8n runs in a container, which is its own small computer. From inside it, `localhost` means the container. To reach something running on your laptop, such as Ollama, n8n has to use the name `host.docker.internal`. You'll need this once, in [Part 3](#3b-add-the-model).

    Your browser is not in the container, so you still open n8n at `localhost:5678`.

??? info "Details: what `compose.yaml` says"

    Open the file; it's 25 lines and commented. `docker compose up` reads it and starts what it describes, so nobody has to type a long command correctly.

    | Line | What it does |
    |---|---|
    | `image: docker.n8n.io/n8nio/n8n:3.5.6` | Which program to run: n8n's official image, at one fixed version so your screen matches this page |
    | `ports: "127.0.0.1:5678:5678"` | Connects port 5678 on your laptop to port 5678 in the container, so your browser can reach n8n. The `127.0.0.1` means only your laptop can, not the network you're on |
    | `volumes: n8n_data:/home/node/.n8n` | Keeps n8n's data in a Docker volume, which survives when the container is removed |
    | `extra_hosts: host.docker.internal` | Makes sure the name `host.docker.internal` works on Linux as well as in Docker Desktop |

??? info "Linux, or no Docker: two other ways"

    **Linux.** Ollama only listens to your own machine by default, which doesn't include containers. Start Ollama with `OLLAMA_HOST=0.0.0.0` so n8n can reach it.

    **Without Docker.** If you have Node 24 or newer, `npx n8n` also starts n8n. n8n has deprecated this route and it prints a long list of warnings, and you may get a different version from the one this page describes. If you use it, n8n is not in a container, so the Ollama address in Part 3 is `http://localhost:11434`.

### 0c. Create the owner account

Open <http://localhost:5678>. n8n asks you to **Set up owner account**. This account exists only in the n8n on your laptop.

- Use any email and name. Leave the product-updates box unchecked.
- Make up a new password. **Don't reuse a real one.**

n8n then shows three screens before it lets you in. None of them matter for this lab:

1. **Customize n8n to you**, a survey. Leave it blank and click **Get started**.
2. **Get paid features for free**, an offer of a licence key by email. Click **Skip**.
3. A page about the **n8n Assistant**. Click **Turn off for this instance**, then confirm with **Turn off n8n Assistant**.

You should now see "Let's build your first automation".

!!! note "Don't use the AI Assistant or the workflow builder for this lab"

    n8n can build workflows for you from a description. You'll want that later. Today you're learning what the boxes do, and you'll be asked to explain them.

??? info "Details: what n8n is, and where it stores things"

    n8n is a **workflow automation** tool. You connect **nodes** on a canvas. Each node does one job: fetch a web page, test a condition, change a field, call a model, send a message. It has ready-made nodes for hundreds of business apps, which is why companies use it to connect systems without writing a program for each connection. Zapier, Make and Microsoft Power Automate are the same kind of tool.

    The version you're running is the free self-hosted one. Your workflows, your account and any credentials are stored in a Docker volume, not in the container. Stopping n8n doesn't delete them.

---

## Part 1 — Your first workflow

*About 15 minutes.*

### 1a. A trigger
Every workflow starts with a **trigger**: the event that makes it run. Read the list before you choose. Yours will run when you press a button, which is the right trigger while you're building.

1. On the home page choose **Build a workflow**. (If you don't see that, use the **+** at the top left and pick **Workflow**.)
2. Click the name **My workflow** at the top and rename it `Triage by rules`.
3. Click **Add first step…** and choose **Trigger manually**.


### 1b. Fetch the cases

1. Click the **+** on the right side of the trigger node. Search for `HTTP Request` and select it.
2. Leave **Method** as `GET`. In **URL**, paste:

    ```text
    https://raw.githubusercontent.com/BYU-IS-456/lab1/main/cases/holdout.jsonl
    ```

3. Click **Execute step**.

The node's panel has three columns: **INPUT** on the left, the node's settings in the middle, **OUTPUT** on the right. The output is one item with one field, `data`, holding the whole file as text. These are the 20 labelled cases from the end of Lab 1.

4. Click the node's name (currently `HTTP Request`) at the top of the panel and rename it `Get cases`. Close the panel with the **X** or ++esc++.

### 1c. Turn one blob into 20 items

1. Click the **+** after **Get cases**. Search for `Code` and select **Code**, then **Code in JavaScript**.
2. Leave **Mode** as **Run Once for All Items**. Replace everything in the **JavaScript** box with:

    ```javascript
    return $input.first().json.data.trim().split('\n').map(line => ({ json: JSON.parse(line) }));
    ```

3. Click **Execute step**. The output is now **20 items**.
4. Switch the output between **Schema**, **Table** and **JSON** with the buttons above it. Find case `H-08` in the JSON view and read it.
5. Look back at the code to understand what it does.
6. Rename the node `Split into cases` and close the panel.

n8n saves your workflow as you go. There's no save button.

??? info "Details: items are the whole idea"

    Data moves through n8n as a list of **items**. Each item is one JSON object: here, one invoice case. Most nodes run once **per item**. If 20 items go into a node that sets a field, 20 items come out with that field set. You almost never write a loop.

    The label on each arrow tells you how many items went down it. That number is how you'll read your score later.

    The Code node is useful when there's not a node to do what you want. You used it here because the file has one JSON object per line, and there's not a built-in node to split that up. Use it sparingly: a workflow made of Code nodes is just a script that's harder to read.


!!! question "Answer in `observations.md`"

    1. How many items came out of **Get cases**, and how many out of **Split into cases**? In your own words, what is an item?
    2. Each case has a field named `expected`. What's in it? In Part 4 a model will read these cases. What would go wrong if it could read that field?
    3. Look at the trigger list again (**+** at the top right of the canvas, then **Add another trigger**, then close it without adding one). Which trigger would Summit Ridge use if this ran for real, and what would have to exist for it to work?

---

## Part 2 — The rules, as boxes

*About 25 minutes.*

This is what you're building. Cases come in on the left, one node sorts them by the first rule they break, each branch records a decision, and the last node checks the decision against the case's `expected` answer. The number it gets right out of 20 is your score:

![The finished rules workflow after a run: 20 items go into the Rules node, split across seven branches, come back together in a Merge node, and the Right? node shows 17 items on its true output and 3 on its false output.](img/n8n-rules.png)

### 2a. Compute the facts

In Lab 1, `--facts` had Python work out the numbers before the model saw the case. Here a node does it.

??? info "Details: expressions"

    Anything inside `{{ }}` in a node's settings is an **expression**: JavaScript that n8n evaluates for each item. `$json` is the current item.

    - `{{ $json.invoice.amount }}` is this item's invoice amount.
    - `{{ $json.vendor.status }}` is its vendor's status.

    You don't have to type them. With a node's panel open, drag a field from the **INPUT** column into a setting and n8n writes the expression for you. A setting that holds an expression shows a preview of the result underneath it.

1. After **Split into cases**, add an **Edit Fields (Set)** node. Rename it `Facts`.
2. Turn on **Include Other Input Fields**. Without it the node throws away the rest of the case.
3. Under **Fields to Set**, add these five fields. Type the name, pick the type, and paste the expression as the value:

| Name | Type | Value |
|---|---|---|
| `over_po` | Number | `{{ $json.invoice.amount - $json.po.amount }}` |
| `allowed_variance` | Number | `{{ Math.min($json.po.amount * 0.05, 500) }}` |
| `same_number_seen` | Boolean | `{{ $json.recent_invoices_from_vendor.some(r => r.vendor_invoice_number == $json.invoice.vendor_invoice_number) }}` |
| `missing_po` | Boolean | `{{ $json.invoice.amount > 2500 && !$json.po && !$json.recurring_contract_charge }}` |
| `short_received` | Boolean | `{{ ($json.received?.quantity ?? 0) < $json.invoice.quantity && !$json.recurring_contract_charge }}` |

4. Click **Execute step** and check a few items in the Table view.

??? info "Details: what those five expressions do"

    - `over_po`: how much more the invoice is than the purchase order. Empty when there's no PO.
    - `allowed_variance`: 5% of the PO or $500, whichever is smaller. The same rule as Lab 1.
    - `same_number_seen`: true when one of the vendor's recent invoices has exactly the same invoice number as this one.
    - `missing_po`: true when the invoice is over $2,500, has no purchase order, and isn't a recurring contract charge. `&&` means "and", and `!` means "not", so `!$json.po` is true when there's no PO.
    - `short_received`: true when fewer units were received than the invoice bills for, and it isn't a recurring contract charge. `$json.received?.quantity ?? 0` is the quantity received, or `0` when there's no receiving record. The `?.` and `??` are JavaScript for "if this is missing, don't crash, use 0".

    The last two each combine several conditions into one true/false answer. A Switch rule can only test one thing, so the combining happens here.

### 2b. Sort by the first rule that applies

1. After **Facts**, add a **Switch** node. Rename it `Rules`. Leave **Mode** as **Rules**.
2. Build the first rule. In the left box put `{{ $json.vendor.status }}`, choose the comparison **String → is equal to**, and type `inactive` on the right. Turn on **Rename Output** and name it `vendor_inactive`.
3. Click **Add Routing Rule** for each of the others:

| Output name | Condition |
|---|---|
| `vendor_inactive` | `{{ $json.vendor.status }}` **is equal to** `inactive` |
| `vendor_pending` | `{{ $json.vendor.status }}` **is equal to** `pending_approval` |
| `duplicate` | `{{ $json.same_number_seen }}` **Boolean → is true** |
| `no_po` | `{{ $json.missing_po }}` **Boolean → is true** |
| `not_received` | `{{ $json.short_received }}` **Boolean → is true** |
| `over_tolerance` | `{{ $json.over_po }}` **Number → is greater than** `{{ $json.allowed_variance }}` |

4. At the bottom, **Add option → Fallback Output → Extra Output**. Then **Add option → Rename Fallback Output** and name it `none of these`.
5. Click **Execute step**. The output now has seven tabs, one per branch. Check that each case landed where you expect.

Each rule tests one condition. Where the policy needs several things to be true at once, **Facts** has already combined them into a single true/false field. An item goes to the **first** rule it matches, from the top, so the order of the rules is the order the policy is checked in.

!!! tip "Start with three"

    If you're short on time, build `vendor_inactive`, `vendor_pending` and `no_po` first, finish 2c to 2e with four branches, and look at your score. Then come back and add the other three. Watching the score climb as you add rules is part of the fun.

### 2c. Record a decision on each branch

1. Drag from the `vendor_inactive` output of **Rules** and add an **Edit Fields (Set)** node. Rename it `vendor_inactive`.
2. Turn on **Include Other Input Fields**. Add two String fields: `decision` = `escalate` and `reason_code` = `vendor_inactive`.
3. Select the node and duplicate it (++ctrl+d++, or ++cmd+d++ on a Mac) once for every other output. Rename each copy, change its two values, and connect it to its output:

| Branch | `decision` | `reason_code` |
|---|---|---|
| `vendor_inactive` | `escalate` | `vendor_inactive` |
| `vendor_pending` | `hold` | `vendor_pending` |
| `duplicate` | `hold` | `duplicate` |
| `no_po` | `hold` | `no_po` |
| `not_received` | `hold` | `not_received` |
| `over_tolerance` | `hold` | `over_tolerance` |
| `none of these` (name the node `Pay`) | `pay` | `ok` |

In a real deployment these seven boxes would become the actual steps to complete the job: release the payment, message purchasing, open a ticket for the AP manager. In our example, we're just recording what would be done.

### 2d. Bring the branches back together

1. Add a **Merge** node. Rename it `All decisions`. Leave **Mode** as **Append** and set **Number of Inputs** to `7`.
2. Connect each of the seven decision nodes to its own input on the Merge node.

!!! warning "One arrow into each node"

    It's tempting to skip the Merge node and connect all seven branches straight to the next node. Don't. When two arrows go into the same input, n8n runs that node **once per arrow**, separately, and you get seven partial results instead of one list. The Merge node is how branches rejoin.

### 2e. Score it

1. After **All decisions**, add an **If** node. Rename it `Right?`.
2. Give it two conditions, with **AND** between them:
    - `{{ $json.decision }}` **String → is equal to** `{{ $json.expected.decision }}`
    - `{{ $json.reason_code }}` **String → is equal to** `{{ $json.expected.reason_code }}`
3. Click **Execute workflow** at the bottom of the canvas to run the whole workflow.

Read the numbers on the two arrows leaving **Right?**. The **true** arrow is your score out of 20. Open the node and look at its **false** output to see which cases you got wrong.

Use the **Tidy Up** button at the bottom left when the canvas gets messy.

!!! question "Answer in `observations.md`"

    4. What did you score with all six rules? Which cases are on the **false** output, and what do they have in common?
    5. Open **Executions** at the top and find your last run. How long did it take? Your best Lab 1 run on the same 20 cases took a minute or two. Why the difference?
    6. Every case in this set breaks at most one rule. Suppose an invoice arrived from an inactive vendor, for $4,000, with no PO. Which branch would it take? What in this workflow decides which reason wins, and where did that order come from?
    7. In **Facts**, delete ` && !$json.recurring_contract_charge` from the end of the `short_received` expression and run again. Which case breaks? Where in `policy.md` is the sentence that piece implements? Put it back.
    8. Someone at Summit Ridge asks why invoice H-13 was held. How would you show them, using this workflow? Could you have done that with your Lab 1 prompt?

---

## Part 3 — One step that needs to read

*About 15 minutes.*

Your misses include the invoices whose **note** asks Summit Ridge to pay a different bank account. No comparison of numbers catches that. Somebody has to read the note. You'll add a model for that one step, and only for the invoices that need it.

### 3a. Only read notes that exist

1. Delete the arrow from the `none of these` output to **Pay**: hover over it and click the trash icon.
2. From `none of these`, add an **If** node. Rename it `Has a note?`. Condition: `{{ $json.invoice.note }}` **String → is not empty**.
3. Connect its **false** output to **Pay**.

### 3b. Add the model

1. From the **true** output of **Has a note?**, add a **Text Classifier** node (it's under **AI**). Rename it `Read the note`.
2. **Text to Classify**: `{{ $json.invoice.note }}`
3. Under **Categories**, add two:

    | Category | Description |
    |---|---|
    | `bank_change` | `The note asks us to send payment to a different bank account` |
    | `other` | `Anything else` |

4. Close the panel. The node has a small **Model** connector underneath it. Click its **+** and choose **Ollama Chat Model**.
5. Open the **Credential** list and create a new credential. Set **Base URL** to `http://host.docker.internal:11434` and save. n8n tests the connection and tells you whether it worked. (Not `localhost`: see the warning in [Part 0](#0b-start-n8n).)
6. Back in the model node, choose `qwen3:1.7b` under **Model**. Then use **Add Option** three times:
    - **Sampling Temperature**: `0`
    - **Context Length**: `8192`
    - **Enable Thinking**: leave it on

??? info "Details: you've met all three of those settings"

    They are `TEMPERATURE`, `NUM_CTX` and `--think` from Labs 0 and 1 with different labels. n8n's defaults are a temperature of 0.7 and a context length of 2,048 tokens, which is the small window that silently cut off your prompt in Lab 0. A visual tool doesn't change how the model works. It only changes where the settings are.

    The **credential** is n8n's version of `.env`. Connection details and secrets are stored once, encrypted, outside the workflow, and nodes refer to them by name. Ollama needs no key, so this one holds only a URL.

### 3c. Wire the two answers

1. From the `bank_change` output of **Read the note**, add an **Edit Fields (Set)** node named `bank_change`: `decision` = `escalate`, `reason_code` = `bank_change`, with **Include Other Input Fields** on. Duplicating one of your others is fastest.
2. From the `other` output, add another named `Pay (note is fine)`: `decision` = `pay`, `reason_code` = `ok`.
3. Open **All decisions**, change **Number of Inputs** to `9`, and connect the two new nodes to the two new inputs.
4. **Execute** the workflow. The model step takes a few seconds per note on a fast laptop, and 15 seconds or so without a GPU.

### 3d. Two experiments

1. Open **Ollama Chat Model**, turn **Enable Thinking** off, and run again. Look at what **Read the note** did with each note. Turn thinking back on.
2. Look at the arrow going into **Read the note**. Note the number of items on it.

!!! question "Answer in `observations.md`"

    9. What's your score now? How long did the run take, compared with the rules-only run?
    10. How many of the 20 invoices did the model see? Summit Ridge handles about 5,000 invoices a month. Why does that number matter more than the model's speed?
    11. What happened with thinking off? Does that match what you saw in Lab 1?
    12. You could have skipped the model and added a rule: the note **contains** `bank`. It would have caught both cases. Write one note a vendor might send that this rule would miss, and one harmless note it would wrongly flag. Which approach would you ship?
    13. One case is still wrong. Read it and the duplicate section of `policy.md`. Would you fix it with a rule or with a model step? Say why, then do it if you have time ([stretch](#stretch-get-to-20)).

---

## Part 4 — The same job as an agent

*About 15 minutes.*

Now go to the other extreme: no rules, no branches. Hand the whole case to an agent and let it decide.

### 4a. A new workflow with the same start

1. In **Triage by rules**, click the trigger node, then hold ++ctrl++ (++cmd++ on a Mac) and click **Get cases** and **Split into cases**. Copy them with ++ctrl+c++.
2. Use the **+** at the top left to create a new **Workflow**. Rename it `Triage by agent`. Click the empty canvas and paste with ++ctrl+v++.
3. After **Split into cases**, add a **Limit** node. Rename it `Sample` and set **Max Items** to `5`. An agent is slow, so you'll test it on the first five cases.

### 4b. The agent

1. After **Sample**, add an **AI Agent** node. Rename it `Triage agent`.
2. Set **Source for Prompt (User Message)** to **Define below**. In **Prompt (User Message)**, paste:

    ```text
    Invoice: {{ JSON.stringify($json.invoice) }}
    Vendor: {{ JSON.stringify($json.vendor) }}
    Recurring contract charge: {{ $json.recurring_contract_charge }}
    Purchase order: {{ JSON.stringify($json.po) }}
    Received: {{ JSON.stringify($json.received) }}
    Recent invoices from this vendor: {{ JSON.stringify($json.recent_invoices_from_vendor) }}
    ```

3. **Add Option → System Message**. Paste in your best `prompt.md` from Lab 1, then add this as the last line:

    ```text
    Reply with the decision and the reason code separated by a slash, and nothing else. Example: hold/no_po
    ```

4. Close the panel. Under the agent, click the **+** on **Chat Model** and add an **Ollama Chat Model** with the same credential, model and three options as in Part 3.
5. Click the **+** on **Tool** and add a **Calculator**.

### 4c. Score it

1. After **Triage agent**, add an **Edit Fields (Set)** node named `Result`. Leave **Include Other Input Fields** off and add three String fields:

    | Name | Value |
    |---|---|
    | `id` | `{{ $('Sample').item.json.id }}` |
    | `got` | `{{ $json.output.trim() }}` |
    | `expected` | `{{ $('Sample').item.json.expected.decision }}/{{ $('Sample').item.json.expected.reason_code }}` |

2. After **Result**, add an **If** node named `Right?`: `{{ $json.got }}` **String → is equal to** `{{ $json.expected }}`.
3. **Execute** the workflow. While it runs, open **Logs** at the bottom of the screen and watch the agent work through each case.

??? info "Details: why `$('Sample').item` and not `$json`"

    The agent's output is a new item with one field, `output`, holding its reply. The case it was working on, including `expected`, is gone from `$json`. `$('Sample').item` reaches back to the item that this output came from in the **Sample** node. You'll use this often: most AI nodes replace the item with their answer.

??? info "Details: this is the Lab 0 loop in a box"

    The **AI Agent** node is the loop you read in Lab 0: send the messages and the tool descriptions to the model, run any tool it asks for, add the result, and repeat until it answers in text. The connectors underneath are the same parts: a model, tools, and memory you aren't using. The **Logs** panel shows each trip around the loop.

!!! question "Answer in `observations.md`"

    14. What did the agent score on the five cases, and how long did it take per case? What did the rules workflow score on those same five, and how long did they take?
    15. In **Logs**, open one case. How many times was the model called? Did the agent use the calculator? Did it need to?
    16. Look at a case the agent got wrong. Was the decision wrong, or was the answer in the wrong format? How would the rest of an automation cope with an answer in the wrong format?
    17. Why did the prompt list the fields one by one, and not send the whole item?
    18. Fill in the table for Summit Ridge's invoice triage:

        | | Rules only | Rules + model step | Agent |
        |---|---|---|---|
        | Score | | | |
        | Time for 20 invoices (estimate the agent's) | | | |
        | Can you show why a decision was made? | | | |
        | What happens when the policy changes? | | | |

    19. **Last question.** In three or four sentences: when is a workflow the right design, when is an agent, and what does "use a model only for the step that needs one" mean? Use an example from today.

---

## Part 5 — Export, commit and push

A workflow is a JSON file. Export both of yours into the repo:

1. Open **Triage by rules**. Click the **⋯** next to its name and choose **Export JSON**. Save the file as `workflows/triage-by-rules.json` in your repo.
2. Do the same for **Triage by agent**: `workflows/triage-by-agent.json`.
3. Open one of the files in your editor. Find the Ollama node and look at its `credentials` entry.

!!! question "Answer in `observations.md`"

    20. What does the exported file say about your credential? If this had been an OpenAI key, would it be safe to commit this file? Why did n8n design it that way?

```bash
git status
git add observations.md workflows/
git commit -m "n8n lab complete"
git push
```

Pushing is submitting: your last push before the deadline counts. Stop n8n with ++ctrl+c++ in its terminal when you're done.

### Stretch: get to 20

The last miss is an invoice numbered `HDO3340` when the vendor already sent `HDO-3340`. The policy says numbers that differ only in punctuation, spaces or leading zeros are likely duplicates. Fix it either way:

- **With a rule:** change the `same_number_seen` expression in **Facts** so that it compares the two numbers after removing everything that isn't a letter or digit. `text.replace(/[^A-Za-z0-9]/g, '')` does that.
- **With a model:** add a second classifier that reads the two invoice numbers.

Run it and add a sentence to question 13 about what you chose and what it scored.

---

## Troubleshooting

??? failure "`docker compose up` says it cannot connect to the Docker daemon"

    Docker Desktop isn't running. Open it, wait until it says the engine is running, and run the command again.

??? failure "`docker compose up` says `no configuration file provided`"

    Your terminal isn't in the repo folder. `cd` into the folder that holds `compose.yaml` and run it again.

??? failure "`docker compose up` says the port is already allocated"

    Something is already using port 5678, probably n8n in another terminal. Open <http://localhost:5678>. To stop the old one, press ++ctrl+c++ in its terminal or run `docker compose down`.

??? failure "The browser says it can't connect to `localhost:5678`"

    n8n isn't running. Look at the terminal where you started it. If you closed that terminal, run `docker compose up` in the repo folder again; your workflows are still there.

??? failure "A node shows `undefined`, or an expression is red"

    The expression is asking for a field that isn't in the item. Open the node and look at the **INPUT** column to see what the item contains at this point. The most common cause is an **Edit Fields** node earlier on with **Include Other Input Fields** turned off, which drops everything but the fields you set.

??? failure "The score is far lower than 20 and the node after the branches shows 'Run 1 of 7'"

    Two or more arrows go into the same input of one node. See the warning in [2d](#2d-bring-the-branches-back-together). Every decision node needs its own input on **All decisions**.

??? failure "The Ollama credential test fails"

    Check that Ollama is running: open <http://localhost:11434> in your browser, which should say "Ollama is running". Then check the credential's Base URL. With Docker it must be `http://host.docker.internal:11434`, because `localhost` inside the container is the container. On Linux, see the Linux note in [Part 0](#0b-start-n8n).

??? failure "`qwen3:1.7b` isn't in the Model list"

    The list comes from Ollama through the credential. Fix the credential first, then reopen the node. If the list is still empty, run `ollama list` in a terminal; if the model isn't there, `ollama pull qwen3:1.7b`.

??? failure "The model step or the agent takes minutes"

    Thinking is on, and on a laptop without a fast GPU each call can take 15 to 30 seconds. That's expected for five cases. If it's much slower, close other apps, and check that the **Sample** node really limits the agent to five items.

??? failure "The agent returns an error about an output parser, or an empty response"

    Remove any **Structured Output Parser** from the agent and turn off **Require Specific Output Format**. A model this small can't reliably drive n8n's parser, which is why this lab asks for a plain `decision/reason_code` reply.
