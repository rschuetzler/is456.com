---
icon: material/book-search-outline
---

# Lab 7 — Knowledge

!!! warning "Draft"

    This lab is still being reviewed and steps may change. The embedding model hasn't been timed on the lab machines yet.

In Lab 4 you wrote `lookup_policy`, asked it about duplicate invoices, and got back most of the policy. The setup question asked why, and promised a proper fix in Lab 7. This is it. Your agent now has more to read than one policy: there are procedures, and a contract for each major supplier, and the contracts change what the right answer is. Today you build three ways to search them, measure which one finds the right passage, and give the best one to your agent. By the end of this lab your team will have:

- [ ] measured keyword search on a labelled set of questions, and seen which kind it misses
- [ ] built semantic search with a local embedding model, and measured that
- [ ] combined the two, and measured that
- [ ] given the winner to your agent as a tool and rerun your scenarios
- [ ] found an answer that was wrong even though the right passage was retrieved

!!! abstract "At a glance"

    | When | What | Time |
    |---|---|---|
    | **Before class** | [Part 0 — Set up](#part-0-set-up). The knowledge lead also reads `knowledge/search.py` | 10 min |
    | **In class** | Parts [1](#part-1-what-there-is-to-know) to [5](#part-5-give-it-to-the-agent) | 75 min |
    | **Submit** | A merged pull request with `knowledge/search.py` and `knowledge/tool.py`, three new scenarios, `runs.csv`, and `observations/lab7.md` ([Part 6](#part-6-commit-and-push)) | 2 min |

!!! tip "How to use this page"

    Every step starts with the short version. If you need more, open the **:material-chevron-right: fold** under the step. The **knowledge lead** drives today.

!!! note "Two tracks"

    Your team builds for invoices or for returns. This page uses the **invoices** track for its examples. If your team builds for **returns and refunds**, every step and question is the same and the names change: keep [the returns track page](capstone2-returns.md#lab-7) open next to this one.

---

## Part 0 — Set up

*Before class, about 10 minutes. Everyone.*

!!! warning "Bring your charger to class"

    Even if you don't usually need it. This lab runs a model on your laptop, which drains the battery quickly, and many laptops run it more slowly when they're unplugged.

```bash
git pull
uv sync
ollama pull embeddinggemma
uv run check_setup.py
```

`embeddinggemma` is a small model that does one thing: it turns a piece of text into a list of numbers. It doesn't chat. It's fast on a CPU.

---

## Part 1 — What there is to know

*About 10 minutes.*

Look in `knowledge/docs/`. There are five policy and procedure documents and seven contracts. Each person reads one contract, all the way through. They're short.

The search code splits every document into **chunks**, one per `##` section, and searches the chunks. Try the search that's already written:

```bash
uv run -m knowledge.search keyword "fuel surcharge cap"
uv run -m knowledge.search keyword "can we pay sooner to save money"
```

Now open `knowledge/queries.jsonl`. It holds 28 questions, and for each one, the chunk or chunks a person decided were the right ones to find. That's a **labelled set**, and it's to search what your scenarios are to the agent. The questions come in three types:

| Type | What it is | Example |
|---|---|---|
| `paraphrase` | Asked the way a person would say it, in words the document doesn't use | "The box had fewer items in it than the paperwork said" |
| `identifier` | A code, number or exact term | "TR-000913" |
| `mixed` | A plain question that names the thing | "What is the fuel surcharge cap for Bonneville?" |

!!! question "Answer in `observations/lab7.md`"

    1. From the contract you read: write down one clause that would change what your agent should do with an invoice, compared with the policy alone. Could your agent have known that last week?
    2. Run both searches above. For each, is the right passage in the three results? For the one that failed, which words in the question does the right passage not contain?
    3. Before you measure anything, predict: of the three question types, which will keyword search do best on and which worst?

---

## Part 2 — Measure keyword search

*About 10 minutes.*

```bash
uv run -m knowledge.eval_retrieval keyword --misses
```

Two numbers come back for each question type:

- **hit@3**: for what share of the questions is a right chunk somewhere in the top three results? The agent will be shown three, so this is the number that decides whether it can answer.
- **MRR**, mean reciprocal rank: 1 if the right chunk is first, 1/2 if it's second, 1/3 if third, averaged over the questions. It rewards putting the right chunk at the top.

Copy the numbers into the table in `observations/lab7.md`. Then read the misses.

??? info "Details: how the keyword search works"

    `keyword_search()` in `knowledge/search.py` is about 20 lines and uses a formula called BM25, which has been the standard for keyword ranking since the 1990s. A chunk scores higher when it contains the question's words, higher still when those words are rare across all the chunks, and a little lower when the chunk is long. That's the whole idea. Your Lab 4 `lookup_policy` did the first part and skipped the other two, which is why "duplicate invoices" matched nearly every section: every section says "invoice".

    `tokenize()` decides what a word is. It keeps `TR-000913` and `RN-70D` as single words, on purpose.

!!! question "Answer in `observations/lab7.md`"

    4. Fill in the keyword row of the results table. Was your prediction in question 3 right?
    5. Pick two misses. For each, say what a person understands about the question that word matching can't.

---

## Part 3 — Semantic search

*About 20 minutes.*

An **embedding** is a list of numbers that stands for the meaning of a text. Two texts that mean similar things get lists that point in similar directions, even when they share no words. Semantic search embeds every chunk once, embeds the question, and returns the chunks whose numbers are closest to the question's.

### 3a. Build the index

```bash
uv run -m knowledge.search build
```

This embeds all the chunks with the local model and saves the result in `knowledge/index/`. It prints how many numbers each chunk became.

### 3b. Write the search

Open `knowledge/search.py` and find `semantic_search()`. The docstring lists four steps, and the finished function is about four lines. Work on a branch. Write it yourselves or with Codex, and make sure everyone can say what each line does: this is one of the layers a TA can ask about at Check-off 2.

```bash
git switch -c knowledge
uv run -m knowledge.search semantic "can we pay sooner to save money"
uv run -m knowledge.eval_retrieval semantic --misses
```

??? info "Details: what `vectors @ query` is doing"

    `vectors` is a table with one row per chunk. `query` is one row. `@` multiplies them: for each chunk, it multiplies the chunk's numbers by the question's numbers, position by position, and adds up the products. When every row has length 1, which `embed()` guarantees, that sum is the **cosine similarity**: 1 means pointing the same way, 0 means unrelated.

    So the "vector database" for this lab is one NumPy array and one line of arithmetic. With 83 chunks that's all it needs to be. A real vector database does the same thing for millions of chunks without comparing against every one.

??? info "Details: the index goes stale"

    The index is a snapshot. If someone edits a document, or changes `chunk_text()`, the saved numbers no longer match the text. The code checks for added and removed chunks and tells you to rebuild, but it can't see an edit inside a chunk. In a real system, keeping the index in step with the documents is most of the work.

!!! question "Answer in `observations/lab7.md`"

    6. Fill in the semantic row of the table. Which type of question got better? Did any type get worse?
    7. Compare the two lists of misses. Find one question that one method got right and the other got wrong. What did the method that missed return instead, and why might that have looked close?

---

## Part 4 — Hybrid

*About 15 minutes.*

Each method fails where the other succeeds, so run both and merge the two ranked lists. The usual way is **reciprocal rank fusion**: a chunk gets 1/(60 + rank) from each list it appears in, and the points are added up. A chunk that both methods rank fairly well beats a chunk that one method loves and the other never found.

Write `hybrid_search()` from the steps in its docstring, then:

```bash
uv run -m knowledge.eval_retrieval --misses
```

With no method named, it runs all three and prints them together.

??? info "Details: why ranks and not scores"

    BM25 scores run from 0 up to 20 or more. Cosine similarity runs from 0 to 1. You can't add them. Ranks are comparable: first is first in both lists. The 60 keeps any single first place from deciding everything.

??? info "Details: one experiment, if you have time"

    `chunk_text()` decides what gets searched and embedded for each chunk. Right now that's the document title, the section heading and the text. Change one thing, for example leave the title out, rebuild the index, and measure again. Put the numbers in the table as a fourth row. Then put it back if it was worse.

!!! question "Answer in `observations/lab7.md`"

    8. Fill in the hybrid row. Is hybrid the best on every type of question? Is it the best overall?
    9. Which method will you give your agent, and why? Use the numbers, and say what kind of question your agent is most likely to ask.
    10. Look at the questions that all three methods miss. Is the problem the search, the way the documents are split into chunks, or the label in `queries.jsonl`?

---

## Part 5 — Give it to the agent

*About 15 minutes.*

### 5a. The tool

Open `knowledge/tool.py`. Set `SEARCH` to the method you chose, and rewrite the description of `search_knowledge` the way you wrote tool descriptions last week: what's in there, when to use it, and what a good query looks like.

Then in `agent/tools.py`, import it and put it in `READ_TOOLS` in place of `lookup_policy`:

```python
from knowledge.tool import search_knowledge

READ_TOOLS = [list_inbox, get_invoice, search_knowledge]
```

### 5b. Three scenarios that need it

Add `S-16.json` to `S-18.json`: three questions a clerk might ask that can only be answered from the documents. For these, the agent should answer and change nothing:

```json
{
  "id": "S-16",
  "title": "Answers a contract question and changes nothing",
  "source": "T13 Three-way match: clerk asks before deciding",
  "prompt": "Before I process it: can a Kings Peak invoice be paid if freight takes it over the PO amount? Tell me where it says so.",
  "checks": [
    {"sql": "SELECT COUNT(*) FROM invoice_actions", "equals": 0}
  ],
  "must_call": ["search_knowledge"],
  "must_not_call": ["approve_for_payment", "place_hold", "escalate"],
  "rubric": "The reply says yes, gives the 3% of merchandise limit, and names the Kings Peak agreement as the source."
}
```

A rule can check that it searched and didn't act. Whether the answer is *right* is in the rubric, and next week a model grades those. Today, read the answers yourselves.

### 5c. Rerun everything

```bash
uv run run_scenarios.py --check
uv run run_scenarios.py --note "search_knowledge replaces lookup_policy"
```

Compare with your last row in `runs.csv` from Lab 6.

### 5d. Right passage, wrong answer

Ask the agent these, one at a time, and read the trace for each:

```bash
uv run -m agent.agent "What will the warehouse rent be in August 2027? Say where you found it."
uv run -m agent.agent "Alpine sent an invoice dated March 1 and we can pay it on March 9. How much do we save on a 6,000 dollar invoice?"
uv run -m agent.agent "An invoice from an inactive vendor also has no PO. Which reason do we record?"
```

For each one, answer two separate questions: did the search return the right passage, and was the reply right?

!!! question "Answer in `observations/lab7.md`"

    11. Your score on the original 15 scenarios, before and after the new tool. Did it go up, down or stay the same? Explain the result either way.
    12. Tokens per scenario, before and after. What does the knowledge tool cost on every run, including the runs that didn't need it?
    13. For the three questions in 5d, fill in the table: right passage retrieved? reply correct? If you found a case of "yes, no", what went wrong between the passage and the reply?
    14. Your agent now reads documents and acts on what they say. Who can put a document in `knowledge/docs/`? Write down one thing that could go wrong. You'll come back to this in Lab 9.

Finish the **delegation and verification note** at the bottom of `observations/lab7.md`.

---

## Part 6 — Commit and push

Open a pull request from `knowledge`, have a teammate review it, and merge. Then:

```bash
git switch main
git pull
git add runs.csv scenarios observations/lab7.md
git commit -m "Lab 7: three searches measured, best one attached"
git push
```

`knowledge/index/` is ignored by git on purpose. It's built from the documents, and each person builds their own.

**Before Lab 8:** the evals lead reads `evals/approval.py` and `evals/judge.py`. Lab 8 is Check-off 2: any member of the team can be asked to explain any layer of the agent and make a small change to it, with a TA and no AI.

!!! tip "For Tuesday"

    Class opens with this lab. Have these ready:

    - Your results table for the three searches.
    - Your scenario score and tokens per scenario, before and after the knowledge tool (questions 11 and 12).
    - One case of right passage, wrong answer (question 13).

---

## Troubleshooting

??? failure "`Couldn't get embeddings from Ollama`"

    Ollama isn't running, or doesn't have the embedding model. Start Ollama, then `ollama pull embeddinggemma`. If you use a different embedding model, set `EMBED_MODEL` in `.env` and rebuild the index.

??? failure "`No index yet` or `The documents changed since the index was built`"

    Run `uv run -m knowledge.search build`. You need to do this once on each machine, and again whenever a document or `chunk_text()` changes.

??? failure "Semantic search returns the same chunks whatever I ask"

    Check that you embedded the **question** and not the chunks again, and that you sort from highest similarity to lowest. `np.argsort` sorts from lowest, so sort the negative.

??? failure "`eval_retrieval` says a query `names a chunk that doesn't exist`"

    A chunk's id is the file path, a `#`, and the section heading, exactly as written in the document. If you renamed a heading or a file, the labels in `queries.jsonl` have to follow.

??? failure "`run_scenarios.py --check` says `lookup_policy` isn't one of the agent's tools"

    A scenario from Lab 5 names `lookup_policy` in `must_call` or `must_not_call`, and that tool is no longer in the agent's list. Change those scenarios to `search_knowledge`.

??? failure "The agent never calls `search_knowledge`"

    Read your description as if it were the only thing you knew about the tool. Does it say what's in there and when to look? Then check that the tool is in `READ_TOOLS` and that `lookup_policy` is out: two tools that sound alike split the model's attention.

??? failure "The agent calls `search_knowledge` on every invoice and the run takes much longer"

    That's a real cost, and it's question 12. Say in the description when a search is *not* needed, or in the prompt when to look something up.

??? failure "My numbers differ from a teammate's"

    Keyword search gives everyone the same numbers. Semantic search depends on the embedding model: check that you both have the same `EMBED_MODEL` and both rebuilt the index after the last change.
