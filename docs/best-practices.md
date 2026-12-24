# Best practices

## Focus on one decision

Write one main document per proposal. Use the [template](../rfc/TEMPLATE.md)
so readers can find the problem, alternatives, and trade-offs in the same
place in every RFC. Include diagrams, tables, mock-ups, or prototypes when
they help readers compare options.

Write as if you were talking through the idea with a new developer. Explain
the context they need and define unfamiliar terms. Keep the proposal short
enough to review, with enough detail to make the decision.

## Review the design early

When an implementation would change a public interface or introduce a major
dependency, compare options before writing the code. Link the implementation
issues to the RFC so code reviewers can check the work against the agreed
design.

RFCs should record conceptual choices as well as concrete details. "We elected
to implement a loosely coupled monolith because…" describes the rationale for
one aspect of a system's conceptual architecture. "We decided to use the
Hibernate ORM for DB abstraction because…" describes the rationale for a
concrete implementation of a specific component of that system. In the grand
scheme of a software project, the first example has the farthest-reaching
consequences.

## Match the review to the risk

Allow more time for comments when a change affects several teams or would
be expensive to reverse. A prototype can help reviewers test a risky
assumption. A small, low-risk change may need only a code review.

## Invite different perspectives

Invite feedback from people who build, use, and operate the system.
Someone new to the team may spot an assumption that experienced contributors
take for granted.

If the proposal affects business commitments, ask product owners to review
those effects. Describe technical trade-offs in terms they can assess, such
as the cost of downtime or a delay to a planned release.

Encourage people to question assumptions and suggest alternatives. The team
shares responsibility for the decision, including unexpected consequences.

## Decide how to resolve disagreements

Agree on who can make the final decision if the group cannot reach consensus.
Explain when and how to escalate unresolved questions. A technical lead or
architect may take that role. Record the decision and its reasoning so that
contributors can understand the outcome even if they preferred another option.
