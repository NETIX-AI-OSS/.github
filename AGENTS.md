# AGENTS.md

Guidance for coding agents and people working in this repository.

## What this is
Organization-wide defaults for NETIX-AI-OSS on GitHub: contribution guide, code of conduct, security
policy, pull request template, issue forms and the organization's profile page, used by every
repository that has none of its own. It also holds a shared GitHub Action that turns `uv.lock` files
into dependency snapshots. A mistake reaches every repository, or hides vulnerable dependencies.

## Before you change anything
Read `REVIEWER.md`: it holds the rules a reviewer applies here. Treat every `INV-n` as a
constraint. For the action, also read `actions/uv-dependency-submission/README.md`.

## Commands
- `python3 -m unittest discover -s actions/uv-dependency-submission -v` tests the action, as CI does.
  It needs Python 3.11 or newer and git, and never calls the real API.
- Templates and policies have no runnable check: read them, confirm the YAML parses and each field
  `id` is used once in its file.

## Delivery workflow

- Read `REVIEWER.md` before changing anything: it holds the rules a reviewer applies here.
- Every pull request body has three sections: Summary (what changed and why), Evidence (output
  from running something, not reasoning) and Merge danger (can it be undone by reverting, and
  who is affected if it is wrong).
- This repository is public. Put no customer name, host name, internal repository name or
  internal reasoning in code, commits, issues or pull requests.
- Automated agents never merge, enable auto-merge, push to the default branch or create
  release tags.

## Traps
- `profile/README.md` is the organization's public page; the root `README.md` describes this repository.
- Templates fill the web form only. A pull request or issue created from the command line or the API
  skips them.
- A repository with its own pull request template or its own `ISSUE_TEMPLATE` folder does not use these.
- A label named in a form is applied only if the target repository already has that label.
- Callers pin the action to a commit, so a merge here changes nothing for them until they move the pin.
