# RFC format

A repository with built-in code review is RECOMMENDED for managing RFCs.
Contributors can use familiar tools to compare revisions and review a
proposal alongside its supporting files.

## From draft to decision

Create one branch per RFC. Copy the [template](../rfc/TEMPLATE.md) into
the relevant category and open a draft pull request. Use the linked
discussion for feedback on the proposal and PR comments for document edits.

Merge rejected RFCs once decided. Keep accepted RFCs open until implemented.
After merging, assign the next number in the [RFC index](../rfc/INDEX.md).

## Example layout

A project with a single tooling decision might start with these files.

```
.
├─ rfc/
│  ├─ INDEX.md
│  ├─ TEMPLATE.md
│  └─ tooling/
│     └─ git-for-version-control/
│        └─ README.md
└─ README.md
```

## Adapting the process

Start with the [review workflow](../CONTRIBUTING.md#workflow). Adjust the
level of review to the impact of the decision and the team's experience.
You can propose changes to the process in an RFC of its own.

Over time, you may find it necessary to introduce features such as taxonomies
and full-text searches. Other features to consider include integrations with
chatops and notification systems, fine-grained access controls, and document
versioning. Tools can be introduced to automate recurring steps of the RFC
process — the Rust project has its own [rfcbot](https://rfcbot.rs/) — but it is
recommended to keep it manual to start, then automate once the process has
settled into a regular pattern.

One potential downside of using a version control system for RFCs is that the
technical decision-making process will be less accessible to non-technical
stakeholders. It may be beneficial to have separate RFC-like systems for
higher-level business-oriented decisions and lower-level technical decisions.
