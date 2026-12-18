# QED

An experimental embedded database in [Rattle](https://github.com/anthropics/rattle).
QED aims to let application authors prove that every transaction preserves
the rules of their data, including after a crash and a retry.

**Design stage.** This repository contains the [technical plan](docs/technical-plan.md).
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

An application defines its state, commands and invariants. QED orders the
commands, records each decision durably and reconstructs the state by replay.
The first experiment uses a single writer and a small fixed-supply ledger on
local x86-64 Linux storage.

The engine will use Rattle source and AnTT proofs. The project will track
which properties are proved, which are tested and what the filesystem must
guarantee. See the [proof obligations](docs/technical-plan.md#proof-obligations)
and [first milestones](docs/technical-plan.md#milestones).

Rattle is a [research preview](https://github.com/anthropics/rattle#security-considerations).
Use synthetic data for experiments.

## License

[Apache License 2.0](LICENSE)
