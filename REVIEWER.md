# Review guide: .github

## What this is
The public defaults repository of the NETIX-AI-OSS organization: contribution guide, code of conduct, security policy, pull request template, issue forms and the profile page. Nothing is deployed; a merge takes effect at once in every repository that has no version of its own.
It also holds the `uv-dependency-submission` action, which other repositories call from a pinned commit to publish dependency snapshots. A mistake there can hide vulnerable dependencies, because a submitted snapshot takes precedence over GitHub's own.

## Map
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` organization defaults
- `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/` default pull request body and issue forms
- `profile/README.md` the organization's page on GitHub; `README.md` describes this repository
- `actions/uv-dependency-submission/` the action: `action.yml`, `snapshot.py`, its tests and `README.md`
- `.github/workflows/uv-dependency-submission-tests.yml` the only CI
- Generated or vendored: none

## Invariants
- INV-1 Nothing here names a customer, a host, an internal process or a private repository beyond what the profile page already links, and no credential appears. Why: this repository is public, and its text is shown in every repository of the organization. Check: read every added line as an outsider would.
- INV-2 Wording in `.github/` stays generic enough for every repository: no language, framework, service or team is assumed. Why: a template here applies to every repository that lacks its own. Check: added instructions that only some repositories could follow.
- INV-3 `.github/pull_request_template.md` keeps exactly three sections, Summary, Evidence and Merge danger, and the field names Door, Blast radius and Revert cannot restore. Why: agent guides across the organization tell authors to write these sections, so a renamed one no longer matches what they produce. Check: the headings and the three bold labels.
- INV-4 Each file in `.github/ISSUE_TEMPLATE/` other than `config.yml` has `name`, `description` and a `body` with at least one input field, each `id` is unique in its file, and every field has a label. Why: GitHub does not offer a form with invalid syntax, and it would vanish from every repository at once. Check: read the YAML of a changed form in full.
- INV-5 `.github/ISSUE_TEMPLATE/config.yml` keeps `blank_issues_enabled: true`. Why: a report that fits no form must still have a way in. Check: that line.
- INV-6 Every issue form keeps the required checkbox stating that the issue contains no customer name, host name, credential or internal detail. Why: issues here are public the moment they are opened. Check: the `public_safe` field with `required: true` in each form.
- INV-7 `SECURITY.md` keeps telling reporters not to use public issues for a vulnerability and gives a private way to report. Why: a public report exposes users before a fix exists. Check: any diff of that file, and no issue form that invites security reports.
- INV-8 The action publishes only when `submit` is `'true'`; the default stays `'false'`. Why: `actions/uv-dependency-submission/README.md` calls a one-off snapshot unsafe, because it overrides the native graph. Check: `inputs.submit` in `actions/uv-dependency-submission/action.yml`.
- INV-9 The detector name and `CORRELATOR` in `actions/uv-dependency-submission/snapshot.py` do not change without a migration plan. Why: a new value starts a second stream, and the old dependency set stays authoritative. Check: `rg -n "CORRELATOR|netix-uv-lock" actions/uv-dependency-submission/snapshot.py`.
- INV-10 The guards stay: only push, schedule and manual events are accepted, and the event commit, the checkout and the live default branch must match before and after generation and again before the POST. `action.yml` itself checks out `github.sha` with `persist-credentials: false`, and uploads the snapshot and receipt even after a failure. Why: otherwise a stale run or a pull request could publish a false dependency list, and callers have no such steps of their own. Check: guard code and its tests in `actions/uv-dependency-submission/test_snapshot.py`, and the first and last steps of `action.yml`.
- INV-11 An unsupported lock version, source or missing node fails the run; it is never skipped. Why: a silently dropped package is a vulnerability nobody is told about. Check: a `raise` replaced by `continue`, a default or a warning.
- INV-12 Workflows here keep the condition that stops pull requests from forks reaching the self-hosted runners. Why: anyone can open one, and its code would run on our machines. Check: the job's `if:` in `.github/workflows/`.

## Quality checks
- Q-1 Template guidance is in HTML comments, one line each, so it does not appear in the finished pull request.
- Q-2 The pull request template stays under 30 lines.
- Q-3 A field is required only when an issue is useless without it. Bug reporters are not asked for a solution.
- Q-4 A new label in a form is one the repositories have; say in the pull request where it was created.
- Q-5 Text uses plain words and explains a term where it first appears.
- Q-6 Actions are pinned to a full commit with the version in a comment, as `.github/dependabot.yml` expects.
- Q-7 A change to `snapshot.py` has a test, and the action adds no dependency beyond the standard library and git.
- Q-8 A new default file is added to the table in `README.md`.

## Cross-repo contracts
- Every repository in the organization without its own version uses these files. Four repositories ship their own pull request template and are not affected by a change here; two of them also ship their own issue templates.
- Callers of the action pin a commit. An input or output removed from `action.yml` breaks them when they move the pin, so say so in the pull request.
- The other NETIX organization keeps its own copy of the templates. A change to the three sections or to the form fields belongs in both, except that the ticket form here has no Parent field and the bug form no Source field: a ticket here must make sense from the code alone.

## Verify
- `python3 -m unittest discover -s actions/uv-dependency-submission -v` the action's graph, identity and guard tests; mocked, never posts
- Templates and policies: no runnable checks. Read a changed form's YAML in full, then its preview on GitHub.

## Do not flag
- Emoji and badges in existing pages, unless the diff touches them.
- Choices separated by a vertical bar in the pull request template: the author keeps one.
- The action's tests running on every pull request, even one that only edits a template.
