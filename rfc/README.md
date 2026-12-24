# RFCs

This directory is the permanent archive of every major technical decision
proposed for this project, including those that were ultimately rejected.

Browse the [RFC index](./INDEX.md) for implemented, rejected, and
superseded decisions. Retain the original rationale so future readers
can understand why the team chose or ruled out an option. The
[contributing guide](../CONTRIBUTING.md#rules) lists the fields you can
update after merging.

## Layout

Each RFC is a directory, grouped by category:

```
rfc/
├── INDEX.md          # The catalog of every RFC, with its number.
├── TEMPLATE.md       # The starting point for a new RFC.
├── architecture/
├── process/
├── technology/
└── tooling/
    └── <slug>/       # Root directory for one RFC.
        ├── README.md # The RFC's main document.
        └── …         # Diagrams or other supporting artifacts.
```

An RFC's directory holds its `README.md` – the proposal itself, copied from
[`TEMPLATE.md`](./TEMPLATE.md) – plus any supporting artifacts — diagrams, data,
prototypes.

See the [contributing guidelines](../CONTRIBUTING.md) for details of the process
to create new RFCs, and the [agent skills](../.agents/skills/) that can be used
to automate this process.
