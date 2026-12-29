# Overview of the RFC process

The RFC format [originated in
1969](https://www.nytimes.com/2009/04/07/opinion/07crocker.html) in the ARPANET
project, the forerunner of the Internet. RFCs remain in use to this day, most
notably at the [Internet Engineering Task
Force](https://www.rfc-editor.org/rfc/rfc2026.txt) where RFCs facilitate
technical standardization efforts across the whole IT industry.

RFCs are also widely used in open source projects – examples include
[Ember](https://github.com/emberjs/rfcs),
[ESLint](https://github.com/eslint/rfcs),
[React](https://github.com/reactjs/rfcs), [Vue](https://github.com/vuejs/rfcs),
[Yarn](https://github.com/yarnpkg/rfcs), [Rust
RFCs](https://rust-lang.github.io/rfcs/) and [Major Change
Proposals](https://forge.rust-lang.org/compiler/mcp.html), and [Java
Specification Requests](https://www.jcp.org/en/jsr/overview).

The RFC format is also closely related to the concept of key design decisions
(KDDs) and
[Michael Nygard’s architectural decision records (ADRs)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions.html)
framework. The
[ADRs for HashiCorp's unified web docs project](https://github.com/hashicorp/web-unified-docs/tree/main/docs/decisions)
are a good example.

## How this project uses RFCs

An RFC proposes one significant technical decision. The author explains the
problem, compares alternatives, and invites comments. Reviewers can challenge
assumptions while the design is still open to change.

Record the agreed outcome and the reasons for it. Merge rejected proposals
when the decision is made. For accepted proposals, wait until implementation
is complete so the final document describes what the team actually did.

The [RFC index](../rfc/INDEX.md) preserves both outcomes. If a later RFC
replaces a decision, link the two records and mark the earlier one
`SUPERSEDED`. See the [contributing guide](../CONTRIBUTING.md) for the full
workflow.

For more background on the RFC process, follow the [related
links](./related-links.md).
