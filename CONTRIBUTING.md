# Contributing

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

Anyone with write access can submit a request for comments (RFC). Use this
guide to take a proposal from draft through review and implementation.
See the [RFC guide](./docs/) for help deciding when to write an RFC and
what to include.

See also [TS-3](https://kieranpotts.com/standards/003)
for the technical standard that underpins this process.

> [!IMPORTANT]
> The terms REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD, SHOULD NOT,
> OPTIONAL, and MAY have the meanings defined in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Lifecycle

Record the current state in the document's `Status` field. From the first
review onward, keep the pull request (PR) label in sync with that field.
Replace the previous state label at each transition. When a later change
supersedes an earlier one, update the original, merged PR.

- `DRAFT`: The RFC is being written.

- `PROPOSED`: The RFC is complete and open for feedback, formally reviewed and
  negotiated with relevant stakeholders.

- `ACCEPTED`: The proposal has been approved, and the RFC document and
  supporting artifacts are updated to reflect the final agreed design and its
  rationale.

- `IMPLEMENTED`: All the changes to tooling and infrastructure that the decision
  calls for are now in place.

- `REJECTED`: The proposal will not be taken forward.

- `SUPERSEDED`: The decision, previously implemented, is no longer in effect
  because it has been replaced by a later RFC.

The diagram and table show all permitted transitions.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> DRAFT
  DRAFT --> PROPOSED
  PROPOSED --> ACCEPTED
  PROPOSED --> REJECTED
  ACCEPTED --> IMPLEMENTED
  IMPLEMENTED --> SUPERSEDED
  REJECTED --> [*]
  SUPERSEDED --> [*]
```

| From         | To          | Condition                              |
| ------------ | ----------- | -------------------------------------- |
| _(new RFC)_  | DRAFT       | Scaffolding. Proposal being written.   |
| DRAFT        | PROPOSED    | RFC complete. Feedback solicited.      |
| PROPOSED     | ACCEPTED    | Final comments concluded. Accepted.    |
| PROPOSED     | REJECTED    | Final comments concluded. Rejected.    |
| ACCEPTED     | IMPLEMENTED | Tooling and infrastructure in place.   |
| IMPLEMENTED  | SUPERSEDED  | Replaced by a newer, implemented RFC.  |

Transitions not listed above are not permitted. An RFC MUST NOT move
backwards and MUST NOT skip states.

## Workflow

> [!TIP]
> [Agent skills](./.agents/skills/) are available to help automate some steps in
> this workflow. Using agents for state transitions is RECOMMENDED.

As the RFC author, gather feedback, build consensus, and record the decision
and its rationale. If the team accepts the proposal, keep the PR open until
the decision has been implemented.

1.  Branch off `latest/main` using the naming convention `latest/rfc/<slug>`,
    where `<slug>` is a short, hyphen-delimited description of the proposal, eg.
    `latest/rfc/event-sourcing-for-audit-log`.

2.  Change to the new branch. Copy the [template](./rfc/TEMPLATE.md) to
    `rfc/<category>/<slug>/README.md`, where `<category>` is the lowercase
    category directory: "architecture", "process", "technology", or "tooling".

3.  Draft the RFC. See the [RFC index](./rfc/INDEX.md) for examples.

4.  Supporting files are OPTIONAL. Store diagrams, benchmarks, and other
    evidence alongside the RFC and link to each file from `README.md`.

5.  Commit your changes and open a pull request titled `create: <description>`,
    initially as a draft. Apply one category label to the pull request:

    - `ARCHITECTURE`: A decision about system design, structure, or
      implementation patterns.

    - `PROCESS`: A decision about the development or operations lifecycle – how
      contributors work.

    - `TECHNOLOGY`: A decision about the production technology stack or
      infrastructure.

    - `TOOLING`: A decision about automation tools or DevOps
      infrastructure.

6.  You MAY invite early feedback from a small group while drafting.

7.  Open a discussion thread. Link it from the PR and the RFC's
    `Discussion thread` field.

8.  When the proposal is ready for review, set `Status` to `PROPOSED`,
    mark the PR ready, and apply `#proposed`.

9.  Invite comments from the people affected. Revise the proposal in
    response to feedback. Once the solution is stable and stakeholders
    agree on the outcome, call for final comments.

10.  After the comment period, record the consensus in the RFC. Replace
     `#proposed` with the label that matches the decision.

     - **Rejected.** Set `REJECTED` and apply `#rejected`. Squash-merge
       with `update: <description> - REJECTED`. Continue at step 12.
     - **Accepted.** Set `ACCEPTED` and apply `#accepted`. Keep the PR open.
       Link the relevant issues and pull requests under
       `Implementation trackers`.

11.  Once the decision is in effect, including any required tooling and
     infrastructure, confirm the RFC matches the implementation. Set
     `IMPLEMENTED`, replace `#accepted` with `#implemented`, and squash-merge
     with `update: <description> - IMPLEMENTED`.

12.  Close the discussion and delete the branch. Add the RFC to the
     [index](./rfc/INDEX.md) with the next sequential number and commit
     the index change directly to `latest/main`.

13.  If a later implemented RFC replaces this decision, link both RFCs by
     index number using `Supersedes` and `Superseded by`. Mark the original
     RFC `SUPERSEDED`, update its `Last updated` date and index row, and
     replace `#implemented` with `#superseded` on its merged PR.

## Rules

- Not all technical decisions require an RFC. An RFC is a proposal for a
  _significant_ technical change; trivial changes – bug fixes, documentation
  tweaks, routine refactors – MAY be handled through the normal pull-request
  workflow on the relevant code repositories instead. As a rule of thumb, a
  change that will impact multiple technical stakeholders SHOULD go through an
  RFC to build consensus before implementation.

- Changes that typically warrant an RFC SHOULD include:

  - Changes to the system architecture and data models, or any other
    significant deviations from established implementation patterns.

  - Changes to the technology stack, production infrastructure, or major
    dependencies.

  - Changes to interfaces – graphical, command-line, or programmatic – or
    anything with significant downstream impact.

  - Changes that may affect service level agreements, for example changes to
    the security model that carry performance or availability risks.

  - Changes to development or operations tools and lifecycle processes, or
    anything else that will affect how contributors do their work.

  - Noteworthy changes to coding conventions and other technical standards.

- All artifacts MUST be written in American English.

- RFCs SHOULD be written in a fairly informal style – they are proposals, not
  specifications.

- Each RFC MUST have one main Markdown file, named `README.md`. Other artifacts
  in the directory MUST be referenced from it – if it's not referenced, it's
  not part of the RFC.

- Each RFC SHOULD be focused on a single atomic decision that can be reviewed,
  decided, and merged independently of any other. For a chain of interdependent
  proposals, open multiple pull requests and link them as related RFCs.

- Each RFC SHOULD be focused on one of these categories: system architecture,
  process, technology, or tooling.

- Reviewers SHOULD discuss the decision in the linked thread and use PR
  comments for edits to the RFC.

- Once an RFC is `PROPOSED`, the author SHOULD NOT make further material
  changes to it except in response to reviewer feedback.

- The [`rfc/`](./rfc/) directory MUST be treated as an append-only log. Once an
  RFC is merged into `latest/main`, its document is immutable – only the
  `Status` field, `Last updated` date, cross-references, and implementation
  trackers MAY change thereafter. Users and agents MUST NOT edit other details
  of a merged RFC, especially the problem, the settled solution, and its
  rationale.

- RFC documents in the `latest/main` branch, including `REJECTED` ones, MUST NOT
  be deleted. To change a past decision, open a new RFC that supersedes it –
  this preserves institutional memory of every past decision.

- The issue tracker MUST NOT be used for managing RFCs; it is reserved for
  maintenance work on this repository itself.

## Tools

### Pre-commit hooks

The [pre-commit](https://pre-commit.com) framework is RECOMMENDED for
local validation. Install it once for your user account.

```bash
pipx install pre-commit
```

Run the following command in each repository where you want to enable checks.

```bash
pre-commit install
```

This installs the `pre-commit` and `commit-msg` hooks. To change which checks
run, edit [the pre-commit configuration](./.pre-commit-config.yaml).

## Contributor license agreement

<!-- Delete this for closed source projects. -->

By opening a pull request to this repository, you accept and agree to the
following terms and conditions:

- You agree that your contribution may be distributed under the terms of the
  [CC0 1.0 Universal license](./LICENSE.txt), effectively releasing it to the
  public domain.

- You certify that your contribution is either created in whole by you and you
  have the right to distribute it under the designated license, or is based on a
  previous work with a compatible license that permits distribution and
  modification under the designated license.

- You understand and agree that your contribution is public and that a record of
  it, including all personal information you submit with it, is maintained
  indefinitely and may be redistributed consistent with the designated license.
