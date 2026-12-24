# 💬 Requests for Comments (RFCs)

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for managing technical decisions** via version control.

Use a request for comments (RFC) to propose a significant technical change
to [Project Name], discuss the options, and record the decision. The archive
includes rejected proposals so future readers can see why the team ruled
out an option.

The [software requirements specification](https://github.com/kieranpotts/specs)
defines what the system must do. RFCs explain how the team decided to build
it. The [design docs](https://github.com/kieranpotts/design) describe the
architecture in production.

> [!NOTE]
> See also [TS-3](https://kieranpotts.com/standards/003),
> a technical standard covering design docs, RFCs, and architecture audits.
> This repository is its reference implementation for RFCs.

## Contents

- [**RFCs**](./rfc/) \
  The permanent archive of every technical decision, including those that were
  ultimately rejected.

  - The [`INDEX`](./rfc/INDEX.md) lists all implemented, rejected, and
    superseded RFCs. See [open RFCs](https://github.com/kieranpotts/rfc/pulls)
    for proposals under review or in implementation.

  - The [`TEMPLATE`](./rfc/TEMPLATE.md) is the starting point for a new RFC.

- [**Contributing**](./CONTRIBUTING.md) \
  Step-by-step instructions to pitch technical proposals, and to shepherd them
  through the RFC process.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) \
  Guidance and reusable workflows for coding agents.

- [**Documentation**](./docs/) \
  Further guidance on how to get the most out of the RFC process.

## Ecosystem

Use these six repositories to answer different questions about the same system.

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs) \
  What does the system do today? What changes have been proposed?

- [**📐 Design Docs**](https://github.com/kieranpotts/design) \
  How is the production system structured, and how do its parts interact?

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) \
  Which tasks depend on each other, and what will ship next?

- [**💬 Requests for Comments (RFCs)**](https://github.com/kieranpotts/rfc) (this repository) \
  Which technical options did the team consider, and why did it choose one?

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) \
  What structural problems did reviewers find in the code and data?

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) \
  Which security and privacy risks remain, and how are they being managed?

The [**✨ Agent Skills**](https://github.com/kieranpotts/skills) collection
helps automate workflows across these repositories.

Separate repositories are useful when several teams or codebases share the
same documentation. For a standalone project, such as a small library, you
can keep the documentation alongside the code.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
