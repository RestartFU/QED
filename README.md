# QED

QED is an experimental database with its own language for queries,
transactions and proofs. Applications can call it from any language through
a documented protocol. QED aims to let authors prove that transactions
preserve the rules of their data, including after a crash and a retry.

**Design stage.** This repository contains the [technical plan](PLAN.md).
There is no working engine or checked proof yet.

## One transfer, two attempts

Suppose Ada has 70 units and Ben has 30. Ada sends Ben 20. The database
commits the transfer, then the process crashes before Ada receives a reply.

| What happens | Ada | Ben | Durable transfer count |
| --- | ---: | ---: | ---: |
| Initial state | 70 | 30 | 0 |
| Transfer `17` commits | 50 | 50 | 1 |
| Recover and retry `17` with the same arguments | 50 | 50 | 1 |
| Reuse `17` with a different amount | 50 | 50 | 1 |

The retry should return the original receipt. Changing the amount should
produce a conflict. The total must stay at 100 throughout. A proof of the
total alone would still allow the same transfer to run twice, so QED needs
a separate proof about request identities.

## Design

An application declares its schema, invariants and named transactions in QED.
Each transaction definition includes a proof for the invariants it affects.
QED checks those proofs when installing a schema. Clients run reads and call
the installed transactions. The engine orders commands, records each decision
durably and reconstructs the state by replay.

The first experiment uses a single writer and a fixed-supply ledger on local
Linux storage. See the [worked transfer proof](PLAN.md#first-application),
[engine proof obligations](PLAN.md#proof-obligations) and
[milestones](PLAN.md#milestones).

## License

[Apache License 2.0](LICENSE)
