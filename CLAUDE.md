# is456.com

The lab site for IS 456 · Agentic AI in Business. See `README.md` for the dev server, the build and deployment.

**This repo is public.** Never put answer keys, solutions, grading notes or exam material in it, including `ideas/`.

## Where a lab lives

A lab is spread across up to four places. When you change one, check whether the others need the same change.

| What | Where |
|---|---|
| Student instructions | `docs/labs/labN.md` here, listed in the `nav` in `zensical.toml` |
| Starter code (template repo) | `BYU-IS-456/labN`, checked out at `~/code/is456-labN`. Capstone 2 (Labs 5–9): `capstone2-invoices` and `capstone2-returns` |
| Answers and instructor notes (private) | `BYU-IS-456/labN-key` at `~/code/is456-labN-key`. Capstone 2: `capstone2-key` |
| Lecture plans and the course map (private) | `BYU-IS-456/academy` at `~/code/is456-academy` |

n8n uses `lab-n8n` / `lab-n8n-key` instead of `labN`. Future lab ideas go in `ideas/`, one file each, indexed in `ideas/README.md`.

## How students get repos: Code Blue

Assignments are handed out with Code Blue (<https://code.blueforge.dev>), not GitHub Classroom or ClassMoji. The `codeblue` MCP server reads and changes the course: `is456-2027`.

- Each assignment copies a starter template into a private repo named `is456-2027-<repo prefix>-<github username>`. Team assignments use the team name in place of the username.
- The clone commands in the lab pages depend on those prefixes: `lab-0-setup`, `lab-1-evals`, `lab-2-coworker`, `lab-3-feature`, `lab-4-skills-mcp`, `lab-n8n`, and `capstone-2` for teams. If a prefix changes in Code Blue, change the lab page too, and the other way round.
- **Changing a starter repo reaches only students who haven't accepted yet.** Code Blue reads the template when it creates a student's repo. When you change a starter for a lab that's already open, say so to the user. Students who already have copies need to be told what to change.
- Every starter repo must be marked as a GitHub template repository and live in BYU-IS-456.
- Students are outside collaborators on their own repo only, with write access. They are never org members. Code Blue's access audit removes classmates added to another student's repo by hand. Peer access (Lab 3's PR review, Lab 9's cross-team repo) has to be granted through Code Blue.
- Grading runs on pushes to the default branch, so work on a PR branch counts once it's merged.

## Writing lab pages

Follow the shape of the existing labs: a Draft banner while a lab is unreviewed, the intro with the checklist, the "At a glance" table, numbered Parts, `!!! question "Answer in ..."` boxes, `??? info "Details: ..."` folds, a `!!! tip "For Tuesday"` hand-off, and Troubleshooting folds at the end. Tuesday's lecture debriefs the last lab and sets up the next one.

Design for a CPU-only laptop or lab machine. Use `127.0.0.1`, not `localhost`, for Ollama in anything students run.

Check that the site builds after an edit: `uv run zensical build --clean`.

## Committing

Commit and push straight to `main` here and in the starter repos. The instructor often has uncommitted edits open in the same files, so stage only your own changes.
