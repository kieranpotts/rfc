# Scope of RFCs

RFCs are most commonly used to record critical choices made in the _design_ of
an IT system. In this regard, RFCs are conceptually equivalent to key design
decisions (KDDs) and architectural decision records (ADRs).

Use an RFC when a choice affects several teams, constrains future decisions,
or would be costly to reverse. Common examples include the following.

- Adoption of design patterns and coding conventions.
- Choices of languages, frameworks, and libraries.
- Development and operations processes, and related automation tools (eg.
  CI/CD).
- Policies such as branching-and-merging strategies and test-and-release plans.
- Project management practices and ways of working.

Agree on a direction before implementation, while reviewers can still
compare options without the cost of reworking the code.

Large IT functions will benefit from a centralized RFC system for standardizing
tools and methods across the organization, and for reaching agreement on how to
implement changes that will impact multiple work streams. Meanwhile, individual
teams may have their own internal RFC systems for making decisions over which
they have autonomy.

## Who should review a proposal?

Keep each RFC focused on one decision. Invite reviewers in proportion to
the impact. A change confined to one module may need just a few reviewers.
Replacing a language or introducing a new delivery tool may affect every
contributor. Include product owners if the change could affect service
commitments or business goals.

## Where do product decisions belong?

For a library, the developers reviewing an RFC may also be its users.
For an application, the people deciding which capabilities to offer may
work on different teams from those choosing the implementation. Use the
[software requirements specification](https://github.com/kieranpotts/specs)
to propose product changes and an RFC to discuss significant technical
choices.
