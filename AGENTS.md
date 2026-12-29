# [Project Name] – Requests for Comments (RFCs)

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Project overview

A template for Requests for Comments (RFCs) — a method for proposing and
deciding architecturally significant technical decisions.

This repository is documentation, not code. There is nothing to build, lint,
or run.

## Project structure

- **`rfc/`** — The permanent, append-only archive of every RFC, including
  rejected ones. Each RFC is a directory (`rfc/<category>/<slug>/`) with a
  `README.md` file being the entry point. `INDEX.md` is the numbered catalog
  of implemented, rejected, and superseded RFCs. `TEMPLATE.md` is the starting
  point for a new RFC.

- **`docs/`** — General guidelines for humans and agents to get the most out
  of the RFC process.

## Lifecycle

`DRAFT` → `PROPOSED` → `ACCEPTED` → `IMPLEMENTED` → `SUPERSEDED`, or `PROPOSED`
→ `REJECTED`. No other transitions: never skip or reverse a state.

State is recorded in the document's `Status` field and, from `PROPOSED` on, as a
PR label (`#proposed`, `#accepted`, etc.), replacing the previous state's label.

## Workflow

1.  Branch off `latest/main` as `latest/rfc/<slug>`.

2.  Write `rfc/<category>/<slug>/README.md` from the template, where category is
    `architecture`, `process`, `technology`, or `tooling`.

3.  Commit and open a draft PR titled `create: <description>`, with the matching
    uppercase category label.

4.  Open a discussion thread, linked from the PR and `Discussion thread` field.

5.  When ready, mark the PR ready and label it `#proposed`. Gather feedback,
    revise, and call for final comments.

6.  On consensus, set `ACCEPTED` or `REJECTED`.

    - Rejected: squash-merge as `update: <description> - REJECTED`.

    - Accepted: keep the PR open during implementation, linking trackers under
      `Implementation trackers`. When tooling and infrastructure are in place,
      set `IMPLEMENTED` and squash-merge as
      `update: <description> - IMPLEMENTED`.

7.  Delete the branch, then add the RFC to `rfc/INDEX.md` with the next number,
    committing direct to `latest/main`.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- RFCs are for significant technical changes, typically ones affecting several
  stakeholders: architecture, data models, technology stack, infrastructure,
  major dependencies, interfaces, SLAs, dev and ops processes or tools, and
  coding standards. Trivial changes MAY skip the process.

- Write in American English, SHOULD be fairly informal.

- Each RFC SHOULD be one atomic decision in one category. Link related RFCs.

- Supporting artifacts MUST be referenced from the RFC's `README.md`.

- Discussion SHOULD happen in the thread, keeping PR comments about edits.

- Once `PROPOSED`, SHOULD NOT change materially except in response to feedback.

- In merged RFCs, only `Status`, `Last updated`, cross-references, and
  implementation trackers MAY change.

- Merged RFCs, including rejected ones, MUST NOT be deleted. Change a decision
  with a new RFC that supersedes it.

- The issue tracker MUST NOT be used to manage RFCs, only repository
  maintenance.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## Skills

The `.agents/skills/` directory provides on-demand skills for managing the
lifecycle of RFCs. See the `README` in that directory for descriptions of the
available skills and their triggers. It is RECOMMENDED to use these skills
to drive state transitions.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as needed for the task.

- [**TS-3: Design Docs**](https://kieranpotts.com/standards/003/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
