# QED technical plan

**Status** — proposed design, with no implementation or proof claims yet.

The first release should answer one question. Can a small embedded database
preserve an application invariant across every accepted command, crash,
recovery and retry, under explicit storage assumptions?

## Scope

Build an embedded library in Rattle with AnTT specifications and proofs.
One process owns a database directory on a local Linux filesystem. One
writer serializes commands. Reads use the same serialization boundary.
The full state and request history must fit in memory for this experiment.

Start with a fixed-supply ledger. A transfer touches two accounts, has an
observable result and can be retried. This makes partial writes, duplicate
execution and stale reads easy to detect. A second application, an ownership
registry, must reuse the storage engine before its general interface is frozen.

Keep SQL, a network server, replication, concurrent writers, arbitrary plugins
and online schema migrations out of the first release. Use no foreign runtime
libraries or helper processes. Bazel and the upstream compiler bootstrap are
build tools. The initial target is x86-64 Linux.

## Transaction model

Each application supplies a versioned initial state, canonical command and
result encodings, a deterministic decision function and an invariant. The
following signatures describe the model independently of Rattle syntax.

```text
init(config)                -> State
decide(state, command)      -> Accept(next_state, result) | Reject(reason)
invariant(state)            -> Proposition

submit(request_id, command) -> Receipt | Conflict | Invalid | Unavailable | Unknown
lookup(request_id)          -> Receipt | Absent | Unavailable
read(key)                   -> (sequence, value) | Unavailable
```

The engine owns sequence numbers, receipts, persistence and recovery.
The application cannot mutate the live state directly. Its decision must
depend only on the previous state and the command. Any time, randomness or
external input that affects a decision must be captured in the command.
Exclude external side effects from the decision function.

### Identity and ordering

- A request ID is a caller-supplied 128-bit value scoped to one database.
  Compare the full canonical command bytes when an ID repeats.
- A new, well-formed command gets a checked, strictly increasing sequence
  number. Record both accepted and rejected decisions. A rejection leaves
  application state unchanged and adds a receipt. Even if a balance changes
  later, a retry gets the original rejection.
- The same ID and command return the original sequence and outcome without
  writing another record. The same ID with different bytes returns `Conflict`.
  Malformed inputs return `Invalid` before entering the history.
- A client that loses the reply must reuse the ID. `Unknown` means the
  decision might have persisted. Reopen and recover before resolving it.
  Do not promise exactly-once delivery across a network.
- The writer holds exclusive access through durable publication and the
  in-memory state swap. A read sees one complete committed prefix, identified
  by its sequence. A handle with uncertain storage state serves no reads.

### First application

Use distinct account IDs, a fixed set of opening balances and positive
integer transfer amounts. Use checked unsigned 64-bit arithmetic in the
implementation and natural numbers in the specification. Validate the
opening total fits at creation. Reject unknown accounts, self-transfers,
zero amounts, overdrafts and overflow.

An accepted transfer subtracts exactly the requested amount from the
sender, adds it to the recipient and leaves every other account unchanged.
The mathematical sum remains equal to the opening supply. A transfer receipt
records the decision and, on success, both resulting balances. A retry
returns those historical values even after later transfers.

## Storage and crash recovery

Use an append-only journal with **one immutable file per decision** first.
This deliberately trades throughput and inode usage for a small recovery
model. It removes torn multi-record tails from the first proof. Measure the
cost before introducing segments or group commit.

```text
database/
  LOCK
  GENESIS
  00000000000000000001.qed
  00000000000000000002.qed
  pending.tmp
```

Acquire an exclusive advisory lock on a stable `LOCK` file before any
inspection or mutation. Hold it for the handle lifetime. Reject a second
opener. Require a trusted directory, cooperating processes and no external
file modification. Never replace the locked inode.

Separate `create` and `open`. Creation requires a fresh directory. Sync its
parent and durably publish `GENESIS` before reporting creation success.
Genesis contains the format version, database identity, application and
schema versions, initial configuration and checksum. An interrupted creation
with no valid genesis requires explicit cleanup. Opening must never silently
initialize an empty replacement.

### Record format

Specify a canonical byte layout and publish golden vectors before freezing
version 1. Use little-endian fixed-width integers, length-prefixed byte
strings, explicit outcome tags and a trailing CRC32C over all preceding
bytes. Include magic, format version, database identity, sequence, request
ID, command and outcome. Set an initial 1 MiB record limit. Check lengths
and arithmetic before allocating. Reject unknown tags, trailing bytes and
noncanonical encodings.

A checksum can detect common accidental damage. It provides no authenticity
or protection against deliberate edits, collisions or rollback of the entire
directory. A missing final suffix can be indistinguishable from an older
valid database. The durability claim depends on the storage assumptions below.

### Commit protocol

1. Under the writer lock, resolve duplicates and build the candidate state,
   receipt and complete record in memory. Reserve resources for publication.
2. Create `pending.tmp` exclusively in the same directory. Handle short
   writes until the record is complete. Sync the file and check close errors.
3. Require the final sequence path to be absent. Rename the temporary file
   to the final path, then sync the database directory.
4. Install the candidate state and receipt index together. Only then return
   the durable receipt and allow the next operation.

Any ambiguous write, sync, rename or close failure must stop the handle.
Return `Unknown` for a possibly committed request. Never undo a rename on
a guess. If the process dies after directory sync but before the reply, the
next open must recover the receipt.

### Recovery protocol

1. Lock the directory and validate genesis, identity and exact application
   version. Enumerate final records in numerical sequence. Only the known
   temporary file can be discarded without a decision.
2. Require a contiguous sequence starting at one. Validate filename, header,
   bounds, checksum and request ID uniqueness. Independently recompute each
   decision from its predecessor and compare the full outcome. On any
   discrepancy stop with the failing sequence and leave the evidence intact.
3. Rebuild application state and the receipt index. Remove any leftover
   temporary file and sync the directory before exposing recovered state.
   This also stabilizes a visible rename whose original sync never completed.
4. If recovery itself is interrupted, repeating it must yield the same
   committed history under the storage model.

| Crash point | Allowed result after successful recovery |
| --- | --- |
| Before rename | Previous history |
| After rename, before successful directory sync | Previous history or previous history plus the complete decision |
| After successful directory sync, before reply | Complete decision and original receipt |
| After reply | Complete decision and original receipt |

The model assumes a successful file sync persists its contents, a same-directory
rename has atomic publication semantics, a successful directory sync persists
the name, and later crashes preserve synced records. These are obligations on
the filesystem and device. A process kill alone cannot establish power-loss
safety. Test supported configurations separately and document failures.
See Linux [fsync](https://man7.org/linux/man-pages/man2/fsync.2.html),
[rename](https://man7.org/linux/man-pages/man2/rename.2.html) and
[flock](https://man7.org/linux/man-pages/man2/flock.2.html).

## Proof obligations

For a history `H`, let `replay(H)` reconstruct the state and receipt index.
The central target is that every successful recovery returns the replay of a
legal serial history containing all acknowledged decisions in order. At most
one additional in-flight decision can survive a crash in the single-writer
model. A pending request that survived an earlier crash becomes part of the
recovered prefix before new work starts.

| Obligation | Evidence required |
| --- | --- |
| Initialization and preservation | AnTT proofs that genesis satisfies the invariant and every legal step preserves it |
| Exact effects | Prove sender, recipient and unrelated balances, rejection semantics and total supply |
| Retry safety | Prove stable receipts, conflict handling and at most one decision per ID |
| Representation | Prove round trips for legal encodings, bounded cursor operations and checked arithmetic |
| Replay | Prove equivalence of incremental execution and replay, including receipt lookup |
| Crash model | Prove the allowed prefixes at each persistence step, including crashes during recovery |
| Implementation | Connect concrete Rattle routines to the model and record any unproved filesystem assumptions |

Keep each claim labelled **planned**, **tested**, **proved under listed
assumptions**, or **open**. Link checked claims to their theorem, build target
and toolchain revision. Review specification changes independently of the
implementation. Require explicit review of weakened postconditions, stronger
preconditions, new axioms or unchecked modules. A successful memory-safety
check alone cannot establish the table above.

## Milestones

1. **Toolchain and storage feasibility.** Pin [Rattle 3237c14](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56).
   Build an external Bazel module with a proof-enabled library and consumer.
   Demonstrate exclusive locking, short-write handling, file sync, rename,
   directory sync and enumeration on a disposable filesystem. Check which
   calls support specifications through [logged file operations](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/library/std/src/fs/logged.rt).
   Document any gap before making durability claims.
2. **Pure ledger.** Put the model in `specs/`, Rattle routines in `src/` and
   proofs in `proofs/`. Exhaustively compare small histories with the model.
   Check the exact transfer and retry theorems. As a negative control, a
   deliberately duplicated transfer must fail the retry property even though
   it preserves total supply.
3. **Persistent journal.** Implement the codec, commit and recovery protocols.
   Reproduce the README example in a separate consumer. Inject short writes,
   full disks, sync failures and interruptions at every persistence boundary.
   Test missing interior records, corrupt bytes, stale versions, a second
   opener and interrupted recovery. Compare every successful reopen with
   the set of legal prefixes.
4. **Reusable engine.** Add a second application with unique item ownership.
   Prove that a transfer preserves one owner per item and changes only the
   specified item. Require identical journal and recovery code for both
   applications. Publish the proof inventory, remaining assumptions and a
   repeatable test procedure.
5. **Measure and evolve.** Report p50 and p99 durable commit latency, cold
   replay time, disk bytes and memory per decision at increasing history
   sizes. Record hardware, filesystem and sync policy. Add snapshots only
   after proving that snapshot plus suffix replay preserves both state and
   receipts. Keep the original journal until that equivalence is established.
   Revisit log segmentation and batching using the measurements.

The first useful deliverable is a restartable ledger with a reproducible
crash experiment and an explicit list of checked claims. Production use
remains out of scope while the toolchain and storage assumptions are unresolved.

## References

- [Rattle guide](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md) and [threat model](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md)
- [VeriBetrKV and the verified BetrFS project](https://github.com/vmware-labs/verified-betrfs) for prior work on verified crash-safe storage
