# QED

QED is an experimental database with its own language for queries,
transactions and proofs. Applications can call it from any language through
a documented protocol. QED aims to let authors prove that transactions
preserve the rules of their data, including after a crash and a retry.

QED starts with an in-memory ledger written in Rattle. The
[technical plan](PLAN.md) describes the language, protocol and storage that
will follow.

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

## Run the ledger prototype

The prototype takes a typed transfer definition with separate debit and
credit expressions of the form `units × amount + extra`. Installation
accepts exactly one unit of debit and credit per unit transferred, with
zero extra units.
The ledger has two indexed accounts and keeps up to 32 in-memory receipts.
Both accepted and rejected decisions can be replayed by request ID.

Use x86-64 Linux with AVX2 and Bazelisk. Fetch the pinned Rattle source
and follow the [upstream bootstrap instructions](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#building-from-source).

```sh
git init .toolchain/rattle
git -C .toolchain/rattle fetch --depth=1 https://github.com/anthropics/rattle.git 3237c1496bb7566637d2bacf51c67d8c984d4e56
git -C .toolchain/rattle checkout --detach FETCH_HEAD
(cd .toolchain/rattle/antt && rustup target add x86_64-unknown-linux-musl)
(cd .toolchain/rattle/rattle && ./bootstrap.sh)
.toolchain/rattle/rattle/build/cargo/release/antt check theory/Lib.antt
bazel test //:ledger_test
bazel run //examples/wallet
```

The example exits with status zero when it rejects a definition that credits
an extra unit, completes the transfer and returns the same receipt on retry.
The [AnTT model](theory/Lib.antt) states the conservation law for the two
balances. The proof that the executor implements that model is still open.
Parsing `.qed` files, storage and the client protocol are later milestones.

## License

[Apache License 2.0](LICENSE)
