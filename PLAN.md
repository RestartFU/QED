# QED technical plan

**Status.** The in-memory ledger prototype exercises a typed transfer
definition, balance updates and receipt replay. The QED language examples,
protocol and storage design remain proposals.

QED is a database with its own language for queries, transactions and proofs.
The first release should demonstrate that QED can check an application
invariant before installing a transaction and preserve that invariant across
commits, crashes, recovery and retries.

## Scope

Build the single-node engine in Rattle and use AnTT to check proofs about
the engine. Expose a documented protocol so clients can use QED from any
language. QED definitions and proof scripts are portable across engine
implementations that follow the same versioned semantics.

One process owns a database directory on a local Linux filesystem. One writer
serializes commands. Reads use the same serialization boundary. The full state
and request history must fit in memory for this experiment.

Start with a fixed-supply ledger. A transfer touches two accounts, has an
observable result and can be retried. This makes partial writes, duplicate
execution and stale reads easy to detect. A second application, an ownership
registry, must reuse the storage engine before its general interface is frozen.

The first release uses a small SQL-like query syntax, named transactions, a
loopback protocol and one immutable schema per database. Checked offline
upgrades follow once commit, recovery and receipt replay work. Full SQL
compatibility, remote multi-tenant operation, replication, concurrent writers
and online schema changes are later work.

## The QED language

An application definition declares tables, types, keys, invariants and named
transactions. A schema version fixes the meaning of those declarations.
Start with keyed tables and scalar types, including checked unsigned 64-bit
integers. Publish a grammar and precise semantics for lookups, expressions,
guards, updates, results and errors.

### Reads

Support parameterized `SELECT` with projections, equality filters and
ordered limits. Every query reads one committed state and returns its
sequence number. Require an explicit ordering with a unique tie-breaker
when limiting rows. Use the straightforward table-scan semantics as the
reference for any later index.

```sql
SELECT id, balance FROM accounts WHERE id = $account_id;

SELECT id, balance FROM accounts
ORDER BY balance DESC, id ASC
LIMIT 10;
```

### Transactions and proofs

Clients call installed transactions by name. A transaction has typed
parameters, guards over the old state, a fixed sequence of update
declarations and a typed result. All right-hand sides read the old state.
The engine applies the resulting writes as one decision. The first false
guard in declaration order rejects the command with its declared error.
Reject schemas with ambiguous
write targets, including potentially overlapping rows unless their
disjointness follows from the guards.

Keep the first proof rules small. Proofs use the declared invariants, typed
parameters, successful guards and the formal meaning of the writes. The
checker derives the facts for each rule and validates each equality. In
particular, an author cannot claim that an arbitrary row stayed unchanged.
Proof arithmetic uses mathematical integers. Separate obligations show
that stored results fit their declared types and arithmetic is defined.

### First application

Use distinct account IDs, a fixed set of opening balances and positive
integer transfer amounts. Check the initial balances against the invariant
before publishing the database. This example sketches the transaction and
the proof an application author would write.

```sql
INVARIANT fixed_supply:
    SUM(accounts.balance) = opening_supply

TRANSACTION transfer(sender: AccountId, receiver: AccountId, amount: U64)
    REQUIRE EXISTS accounts[sender] AND EXISTS accounts[receiver]
        ELSE UnknownAccount
    REQUIRE sender <> receiver ELSE SameAccount
    REQUIRE 0 < amount ELSE InvalidAmount
    REQUIRE amount <= OLD.accounts[sender].balance ELSE InsufficientFunds
    REQUIRE amount <= U64_MAX - OLD.accounts[receiver].balance
        ELSE BalanceOverflow

    UPDATE accounts[sender]
        SET balance = OLD.accounts[sender].balance - amount
    UPDATE accounts[receiver]
        SET balance = OLD.accounts[receiver].balance + amount

    RETURN NEW.accounts[sender].balance AS sender_balance,
           NEW.accounts[receiver].balance AS receiver_balance

    PROOF PRESERVES fixed_supply
        LET s = OLD.accounts[sender].balance
        LET r = OLD.accounts[receiver].balance

        CALC SUM(NEW.accounts.balance)
           = SUM(OLD.accounts.balance) - (s + r)
               + ((s - amount) + (r + amount))  BY SUM_UPDATED_ROWS
           = SUM(OLD.accounts.balance)         BY ARITHMETIC
           = opening_supply                    BY OLD_INVARIANT
    END
END
```

- `SUM_UPDATED_ROWS` derives the old and new contributions from the
  two distinct update targets and preserves the contribution of every
  other row.
- `ARITHMETIC` validates the cancellation using the guard facts. Start
  with linear integer arithmetic and a checker that verifies each
  certificate, including certificates generated by an automated solver.
- `OLD_INVARIANT` rewrites the starting sum using the declared invariant.
  Reject an installation if any invariant-preservation obligation remains
  open or any step uses an assumption outside the defined rules.

An accepted transfer moves exactly the requested amount. A receipt records
the decision and, on success, both resulting balances. A retry returns
those historical values even after later transfers.

### Install and execute

Parse and type-check the definition, derive its obligations, and verify the
proofs before making the schema available. An unchanged-table proof can be
derived from the transaction's checked write set. A proof must cover every
invariant affected by the transaction, including any invariant that refers
to more than one table. Validate genesis separately because no previous state
exists at creation.

Execute the same typed representation the checker used to derive the
obligations. Bind genesis to a canonical definition, a digest and the
language semantics version. Load and recheck that definition on open
before replaying any commands. The first format uses one immutable
application definition per database. [Schema upgrades](#schema-versions-and-upgrades)
will install a new bundle through an offline transition. Queries and
transaction arguments cannot add axioms, install code or bypass the
installed write rules.

## Client protocol and transaction model

Use versioned JSON over loopback HTTP for the first release. Publish request
and response schemas and provide examples in Python and JavaScript. Support
query submission with bound parameters, named transaction calls and receipt
lookup. Encode unsigned 64-bit values and sequence numbers as decimal
strings so clients can round-trip them exactly. Parse wire values to typed
values before forming the canonical command bytes used for deduplication.
The transport carries requests and responses. The engine owns their
semantics.

For example, a client could send this body to `POST /v1/transactions`.

```json
{
  "transaction": "transfer",
  "request_id": "00000000000000000000000000000011",
  "arguments": { "sender": "ada", "receiver": "ben", "amount": "20" }
}
```

The following signatures describe the engine model.

```text
init(config)                -> State
decide(state, command)      -> Accept(next_state, result) | Reject(reason)
invariant(state)            -> Proposition

submit(request_id, command) -> Receipt | Conflict | Invalid | Unavailable | Unknown
lookup(request_id)          -> Receipt | Absent | Unavailable
query(select, parameters)   -> (sequence, rows) | Invalid | Unavailable
```

The engine owns sequence numbers, receipts, persistence and recovery.
The decision function depends only on the previous state and the typed
command. Capture any time, randomness or external input as command
parameters. The transaction language has no external side effects.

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
Genesis contains the format version, database identity, language semantics
and schema versions, the canonical application definition and its digest,
initial configuration and checksum. An interrupted creation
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
| Initialization and preservation | Validate genesis and prove that checking a QED proof implies that the transaction preserves the named invariant for every state satisfying the proof premises |
| Language semantics | Show that parsing, type checking and execution bind every accepted proof to the same transaction, update targets and arithmetic semantics |
| Reads | Show that results equal the reference query evaluated at the returned sequence, including limit and tie-breaker semantics |
| Exact effects | Prove sender, recipient and unrelated balances, rejection semantics and total supply |
| Retry safety | Prove stable receipts, conflict handling and at most one decision per ID |
| Representation | Prove round trips for legal encodings, bounded cursor operations and checked arithmetic |
| Replay | Prove equivalence of incremental execution and replay, including receipt lookup |
| Crash model | Prove the allowed prefixes at each persistence step, including crashes during recovery |
| Offline upgrades | Prove that a checked transition establishes the target invariants and preserves sequence numbers and receipt identity. Check that crash recovery selects one complete storage generation |
| Implementation | Connect the checker, executor and journal to their models. Record trusted components and remaining filesystem assumptions |

Application proofs and engine proofs have different scopes. A checked
application proof covers the effect of one legal transaction on a logical
state. The engine must establish that those are the effects it executes and
that the commit and recovery protocols preserve them on disk. Proving an
arithmetic equality alone establishes neither of those engine properties.

Keep each claim labelled **planned**, **tested**, **proved under listed
assumptions**, or **open**. Link checked claims to their theorem, build target
and engine version. Review specification changes independently of the
implementation. Require explicit review of weakened postconditions, stronger
preconditions, new axioms or unchecked modules. A successful memory-safety
check alone cannot establish the table above.

## Schema versions and upgrades

### One bundle per database

A project can split its schema, transaction definitions and proofs across
several `.qed` files. The project manifest lists the modules. The builder
resolves their imports, checks proofs across module boundaries and assembles
one immutable bundle for the database.

```toml
# db/qed.toml
modules = ["accounts.qed", "transfers.qed", "audit.qed"]
```

The release version is a label for people. A content digest identifies the
exact bundle and its language semantics. Build the same sources with the same
semantics into the same canonical bytes regardless of checkout path or file
enumeration order. Store the installed bundle and digest with the database.
Keep the release manifest alongside the bundle so the manifest can name the
target digest. Version the public wire protocol and transaction contracts
independently from schema releases.

### Checked transitions

Use immutable source and target schemas. A checked transition starts from
any valid source state, defines an output state and establishes the target
invariants. Built-in rules can derive simple transitions. For example, a new
`frozen BOOL DEFAULT false` column gives each old account a value while
preserving its key and balance. A conversion from dollars to cents needs an
explicit transform and proof that the values fit and retain their meaning.

Each transition names its exact source and target digests. A target bundle
can have several incoming transitions. If two different bundles were both
released as v12, the next release needs a checked transition for each
supported digest. A database can apply a chain of checked releases or use
a direct checked transition that covers its installed digest.

### CI and deployment

Developers change the `.qed` modules and write a transform when one is
required. CI resolves the upgrade base from the last successful deployment
record for the release channel and fetches that immutable bundle by digest.
CI generates the `from` and `to` fields. Projects that support multiple
deployed variants can declare which releases to cover. CI resolves each to
its digest and fails the release if any supported transition is missing.

For example, a wallet change adds `frozen` in `accounts.qed` and updates the
guard on `transfer` in `transfers.qed`. The proposed release commands are

```sh
set -eu
base=$(qed release current --channel production --format digest)
qed build db/qed.toml --upgrade-from "$base" --out dist/wallet.qedb
qed test-upgrades dist/wallet.qedb --cases db/upgrade-tests/
```

Keep the tested bundle and its generated transition metadata together as
an immutable release artifact. With digests abbreviated for readability,
CI would generate a manifest entry like this.

```json
{
  "from": "sha256:11ab…",
  "to": "sha256:12cd…",
  "transforms": [
    { "op": "add_column", "table": "accounts", "field": "frozen", "default": false }
  ]
}
```

Test each supported source with a fixture that has balances and receipts.
Verify that balances are preserved, old rows get `frozen = false`, the
new guard rejects frozen senders, and retries still return the old
receipts. The deploy job applies the exact tested artifact with
`qed upgrade ./wallet-data dist/wallet.qedb`.

| Situation | Result |
| --- | --- |
| Upstream `main` advanced while the change was under review | Check the combined code on the updated base before merging. The release build still resolves the last deployed digest for the transition. |
| The live digest matches a checked source | Apply the matching transition to the tested target. |
| The live digest matches neither a checked source nor the target | Stop before applying changes. Read the current live digest and build and test a transition from that bundle. |
| The live digest already matches the target | Verify the active generation is durable and report success without applying the transform again. This covers a deploy retry after activation. |

Serialize deployments per database. Update the deployment record after QED
confirms durable activation. If activation succeeded and recording the
deployment failed, retry and reconcile the record from the verified live
target. The database's active digest governs which transition can execute.

### Offline activation and recovery

Hold the stable database lock from the live digest check through activation.
Recover the source state and apply the checked transform to create a complete
target generation in the same filesystem. Carry forward the committed
sequence, historical receipts and their canonical versioned command
identities. A retry of an old command resolves to its original receipt
using the original argument encoding. A changed command with the same ID
still conflicts.

Sync the new generation's contents and directory entries before atomically
replacing the active-generation reference. Sync the directory holding that
reference before acknowledging activation. Keep the previous generation until
activation is durable. Recovery must open either the complete source or
the complete target under the journal's storage assumptions. Historical records
retain their source schema identity. An engine must never replay a record
using a different schema's transaction rules.

## Milestones

1. **Specify the language and checker.** Write the grammar, typed
   representation, reference semantics and proof rules. Implement the
   in-memory ledger by loading the example definition. Reject a version
   that credits one extra unit, removes the overflow guard or uses a proof
   that omits an additional write. Compare small histories exhaustively
   against the model.
2. **Exercise the client protocol.** Query balances, submit a transfer and
   retrieve its receipt from Python and JavaScript using the same engine.
   Include maximum-width integer values, retries and request ID conflicts.
   Check the exact transfer and retry properties. A deliberately duplicated
   transfer must fail the retry property even though it preserves total supply.
3. **Persistent journal.** Implement the codec, commit and recovery protocols.
   Demonstrate locking, short writes, file sync, rename and directory sync.
   Reproduce the README example in a separate consumer. Inject short writes,
   full disks, sync failures and interruptions at every persistence boundary.
   Test missing interior records, corrupt bytes, stale versions, a second
   opener and interrupted recovery. Compare every successful reopen with
   the set of legal prefixes.
4. **Reusable engine.** Add a second application with unique item ownership.
   Prove that a transfer preserves one owner per item and changes only the
   specified item. Install it using the same language and engine without
   application-specific code in the checker, executor or journal. Publish
   the proof inventory, assumptions and a repeatable test procedure.
5. **Checked offline upgrades.** Build a bundle from multiple modules and
   add the wallet's `frozen` column through a checked transition. Exercise
   CI base selection, a stale production digest, two bundles with the same
   release version, crashes around activation and a retry after activation.
   Verify that receipts survive every successful upgrade before expanding
   the set of built-in transforms.
6. **Measure and evolve.** Report p50 and p99 durable commit latency, cold
   replay time, disk bytes and memory per decision at increasing history
   sizes. Record hardware, filesystem and sync policy. Add snapshots only
   after proving that snapshot plus suffix replay preserves both state and
   receipts. Keep the original journal until that equivalence is established.
   Revisit log segmentation and batching using the measurements.

The first useful deliverable is a restartable ledger with a reproducible
crash experiment and an explicit list of checked claims. Production use
remains out of scope while engine verification and storage assumptions are
unresolved.

## References

- [VeriBetrKV and the verified BetrFS project](https://github.com/vmware-labs/verified-betrfs) for prior work on verified crash-safe storage
