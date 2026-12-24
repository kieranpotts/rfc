Copy the "Summary" section from the RFC document here.

- Discussion thread: [Link] (REQUIRED)

> [!IMPORTANT]
> Discuss the decision in the linked thread. Use PR comments for edits
> to the documents.

----

## Checklist

RFC authors MUST keep this checklist current. They MUST NOT merge until
the RFC is `IMPLEMENTED` or `REJECTED`. See the
[RFC lifecycle](../CONTRIBUTING.md#lifecycle).

### Open a draft PR

- [ ] Add one category label: `ARCHITECTURE`, `PROCESS`, `TECHNOLOGY`, or
      `TOOLING`.
- [ ] Open a discussion thread. Link to it above.
- [ ] Update the RFC document with links to this PR and the discussion.
- [ ] Set the RFC document's `Status` to `DRAFT`.

### Request comments (`DRAFT` → `PROPOSED`)

- [ ] The proposal is complete enough to invite stakeholder review.
- [ ] There is no placeholder text remaining in the proposal document.
- [ ] The RFC document's `Status` is updated to `PROPOSED`.
- [ ] The PR is marked "ready for review" (taken out of draft status).
- [ ] The `#proposed` label is applied to the PR.

### Record the decision (`ACCEPTED` or `REJECTED`)

- [ ] Feedback is gathered from all relevant stakeholders.
- [ ] The main points of contention are resolved.
- [ ] All stakeholders are aligned on the outcome.
- [ ] The proposed solution has stabilized.
- [ ] Final comments have been solicited for at least ___ days.
- [ ] The RFC has not materially changed during this time.
- [ ] The RFC document's `Status` is `ACCEPTED` or `REJECTED`.
- [ ] The `#proposed` label is removed from the PR.
- [ ] Either the `#accepted` or `#rejected` label is applied to the PR.

### For accepted RFCs, verify implementation before merging

- [ ] Blocking RFCs (`Depends on`) are resolved.
- [ ] Implementation trackers are created and referenced, if applicable.
- [ ] The tooling and infrastructure the decision calls for are in place.
- [ ] The RFC document reflects the decision as actually carried out.
- [ ] The RFC document's `Status` is updated to `IMPLEMENTED`.
- [ ] The `#accepted` label is removed and `#implemented` applied.

### Merge an implemented or rejected RFC

- [ ] Squash-merge the PR, with a message of the form `update: <description> -
      IMPLEMENTED|REJECTED`.
- [ ] Close the discussion thread.

### After merging

- [ ] Add the RFC to `rfc/INDEX.md`, with the next sequential number.
