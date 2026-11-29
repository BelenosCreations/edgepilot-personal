## v0.2.162 — Preserve preexisting quote history

Binding the owner paper ledger leaves existing observations in storage. The paper worker starts a new quote history for its bound account, and older observations are excluded from its strategy and retention queries.

## v0.2.161 — Owner-scoped stock paper worker

The owner dashboard uses a fresh worker heartbeat to report whether monitoring is active. The opt-in owner stock paper worker supports Auto and Micro sessions. Explicit Start verifies the selected Public portfolio, binds the paper ledger to that account and polls up to five configured equity symbols during the regular session. It pauses on account or credential changes and on restart. The existing global worker and broker order gates remain off for the owner deployment.

## v0.2.160 — 2026-11-29 America/New_York — Review owner paper results

The Android dashboard Overview shows virtual cash, unrealized net, open simulated positions, and the last 50 closed paper trades. Entries and exits show simulated prices, fees and net results. Repeating Start on a running engine leaves its session and start history intact.

The local owner flow uses fabricated Public responses through the normal authenticated routes and paper worker. It verifies account selection, dashboard data, a simulated entry and exit, the per-trade budget, pause, stop and review. Production paper activation and physical-phone acceptance remain pending.

## v0.2.159 — 2026-11-29 America/New_York — Rehearse generation evidence after restart

**Research** — Fresh guarded inventory reports ambiguity for unavailable, invalid, pending or replaced generation evidence. A separate explicit test writer can complete a serialized update after an earlier writer exits.

**Tests** — Twelve Linux cases cover terminal receipts and active checkpoints, preserve earlier record and marker generations, and verify that inventory leaves retained evidence intact. Independent location review still refuses an authentic earlier pin when its stage occupies another holding directory.

**Limits** — Generation markers assume cooperating serialized writers and unique generations. Durable independent custody, coordinated rollback, uncontrolled same-UID changes and power-loss consistency remain unresolved. See [generation evidence after writer exit](PAPER_GENERATION_RESTART_V02159.md).

## v0.2.158 — 2026-11-19 America/New_York — Rehearse a generation marker for inventory

**Research** — Reproduced a late replacement after record paths pass their final recheck. Added an optional test-only generation observation around inventory for serialized cooperating writers.

**Tests** — Six Linux cases demonstrate the sequential-read boundary and ambiguity after completed or pending generation updates for terminal receipts and active checkpoints. Stable guarded inventory also succeeds.

**Limits** — Writer cooperation, serialization and unique generations are assumptions. Marker reuse, coordinated rollback, uncontrolled same-UID changes and power-loss consistency remain unresolved. See [generation marker rehearsal](PAPER_INVENTORY_GENERATION_V02158.md).

## v0.2.157 — 2026-11-16 America/New_York — Detect changes during fresh pin inventory

**Research** — Fresh-process pin inventory rechecks retained record and digest observations before reporting a match. It reports ambiguous evidence when observed files change.

**Tests** — Eight Linux cases cover synchronized signed pair and pin replacement, including the interval between body and seal reads and replacement with identical bytes. Terminal receipt and active checkpoint fixtures retain both generations.

**Limits** — Sequential rechecks cannot provide an atomic snapshot. Independent custody, coordinated rollback, uncontrolled same-UID changes and cross-resource power-loss consistency remain unresolved. See [evidence changes during inventory](PAPER_RESTART_EVIDENCE_CHANGES_V02157.md).

## v0.2.156 — 2026-11-16 America/New_York — Report signed record evidence after restart

**Research** — Fresh-process pin inventory reports each signed record pair's condition and excludes unavailable, damaged or wrong-source candidates from authenticated digest matches.

**Tests** — Twelve new Linux cases cover missing and invalid evidence for terminal receipts and active checkpoints. Existing replacement cases also check that a pin can reference an authentic earlier record while independent review refuses the observed location mismatch.

**Limits** — Inventory reports evidence only. Independent custody, coordinated rollback, uncontrolled same-UID changes and cross-resource power-loss consistency remain unresolved. See [signed record evidence after restart](PAPER_RESTART_RECORD_EVIDENCE_V02156.md).

## v0.2.155 — 2026-11-16 America/New_York — Inventory location pins after restart

**Research** — A fresh Python process inventories retained pin files after the synthetic writer exits, checking complete digests against authenticated source-attributed records.

**Tests** — Twelve Linux cases cover conflicting and equal signed references, partial and malformed staged files, unmatched digests and an exit after replacement. The tests verify that review preserves the directory entries, link identities and record contents.

**Limits** — A signed record reference is a pin observation only. Independent custody, coordinated rollback, same-UID races and cross-resource power-loss consistency remain unresolved. See [pin inventory after restart](PAPER_RESTART_PIN_INVENTORY_V02155.md).

## v0.2.154 — 2026-11-16 America/New_York — Review location pin changes

**Research** — The offline parking fixture rechecks the pin's exact digest and file identity after record selection and again before returning a read-only observation. A pending pin update causes review to refuse.

**Tests** — Ten Linux cases cover changes while the record is open and before review returns, exit on both sides of pin replacement, and same-digest file replacement for terminal receipts and active checkpoints. Both signed records, the pins and the parked stage survive review.

**Limits** — The tests use local evidence and leave durable independent custody, coordinated rollback, uncontrolled same-UID races and cross-resource power-loss consistency unresolved. See [location pin changes](PAPER_LOCATION_PIN_CHANGE_V02154.md).

## v0.2.153 — 2026-11-16 America/New_York — Inventory ambiguous stage locations

**Research** — Added read-only inventory for interrupted parking when both or neither stage name is present. The rehearsal compares exact signed record bytes with a separately retained digest before reviewing the observed location.

**Tests** — Twelve Linux cases cover terminal receipts and active checkpoints. They preserve conflicting directory entries, a displaced stage, and genuinely earlier signed records. Review refuses to select a location when the current record or its independent pin is unavailable.

**Limits** — The rehearsal uses local test evidence. Durable independent custody, combined full-evidence rollback, uncontrolled same-UID races and cross-resource power-loss consistency remain unresolved. See [stage inventory and record pinning](PAPER_STAGE_INVENTORY_PIN_V02153.md).

## v0.2.152 — 2026-11-16 America/New_York — Review interrupted stage parking

**Research** — Rehearsed preparing a signed source-attributed record before parking a synthetic recovery stage. The reviewer checks the exact hard link, directory identities, signed receipt and independent evidence before describing where the stage was observed.

**Tests** — Twelve Linux process-exit cases cover absent and partial records, prepared and moved stages, conflicting valid signed records, and later independent evidence changes for both terminal receipts and active checkpoints.

**Limits** — Review retains all candidates and evidence. Cross-resource power-loss consistency, full-evidence rollback and uncontrolled same-UID races remain unresolved. See [interrupted stage parking](PAPER_INTERRUPTED_STAGE_PARKING_V02152.md).

## v0.2.151 — 2026-11-15 America/New_York — Read-only signed parked-stage review

**Research** — Added test-local source-attributed signed location records for offline Linux no-overwrite directory parking. Read-only review checks stage and holding inode identity, the exact published hard link, stored receipt/checkpoint source attribution and independently retained evidence.

**Tests** — Ten isolated terminal/checkpoint tests cover clean review, substituted holding directory, replaced parked name, tampered manifest and altered independent evidence. All adversarial cases refuse without deleting, retrying, or restoring candidates.

**Limits** — There is no atomic move-plus-manifest transaction, durable monotonic record authority, or safe destructive operation against an uncontrolled same-UID writer. Production recovery and execution are unchanged. See [parked-stage manifest notes](PAPER_PARKED_STAGE_MANIFEST_V02151.md).

## v0.2.150 — 2026-11-15 America/New_York — No-overwrite directory-parking research

**Research** — Introduced test-local descriptor-anchored Linux `renameat2(RENAME_NOREPLACE)` rehearsal for stage-directory parking and rollback. No recovery-engine or production API changes were made.

**Tests** — Ten synthetic terminal-receipt/checkpoint regressions cover uncontended roundtrip, late empty-directory and symlink holding collisions, source-directory replacement, and a competing rollback destination. The kernel no-overwrite operation rejects existing names (including symlinks and empty directories) without deleting their contents. A swapped source can still be parked before the post-operation inode mismatch is detected; automatic reversal remains forbidden.

**Limits** — No-overwrite protects only the destination name at the syscall boundary, not the integrity of an uncontrolled source, separate evidence custody, or the holding namespace. Ordinary same-UID filesystem interference is not resolved, and a parked directory vanishes from ordinary stage-prefix inventory until restored. Keep destructive production cleanup disabled under uncontrolled same-UID writers. Whole-evidence rollback and cross-resource power-loss consistency remain open.

## v0.2.149 — 2026-11-15 America/New_York — Reversible stage-parking prototype

**Research** — Tested operator-only parking of an entire synthetic terminal-receipt or active-checkpoint staging directory into a separately reserved holding location, preserving its hard link and unrelated stage notes. The helper exists **inside the tests only**, not the production engine or an exposed API.

**Tests** — Six offline regressions cover clean park-and-restore, source-directory substitution at the rename boundary and an occupied nonempty target reservation. Clean roundtrips preserve independent evidence, published bytes, and authenticated inventory. Replaced sources fail identity review but preserve both the displaced verified link and unreviewed replacement; occupied targets fail without overwriting evidence.

**Limits** — A same-user adversary can interfere with the source, destination or reservation. Regular rename can replace some destination types and cannot guarantee safe reversal after interference; renaming away a stage also temporarily removes it from the normal stage inventory. Do not use the test-local prototype on real stores, enable destructive cleanup, or equate it with an atomic protected retirement operation. Combined evidence rollback and cross-resource power-loss consistency remain open.

## v0.2.148 — 2026-11-15 America/New_York — Late-unlink boundary review

**Changed** — Clarified that post-unlink refusal is not proof of no side effects. The offline operator route remains read-only authenticated stage inventory when a noncooperating same-user writer cannot be excluded. CI now runs focused receipt/checkpoint recovery tests before the full regression suite.

**Tests** — Four synthetic terminal/checkpoint cases replace either the staging filename or staging directory **after** the final identity check and just before unlink. The tests document which name may be removed despite subsequent refusal, compare fresh authenticated inventory and verify unchanged independent evidence. This does not intentionally activate any production cleanup path.

**Limitations** — A pathname check cannot atomically condition unlink on inode identity; a same-UID adversary remains out of scope for safe destructive cleanup. Combined retained-evidence rollback and cross-resource power-loss consistency remain open.

## v0.2.147 — 2026-11-14 America/New_York — Stage-directory last-check review

**Changed** — Offline terminal-receipt and checkpoint cleanup recheck selected staging-directory identity after the final stage-file observation and immediately before unlink.

**Tests** — Synthetic noncooperating directory replacement at that boundary must refuse cleanup without unlinking the moved verified link or touching the replacement. Fresh authenticated inventory distinguishes the moved link from the unreviewed new candidate and confirms independent evidence unchanged.

**Limitations** — The last directory-name check and unlink are not one atomic operation against a hostile same-user writer. Do not infer authenticity from unlinked stages or automatically retry ambiguous cleanup. Combined evidence rollback and cross-resource power-loss consistency remain unresolved.

## v0.2.146 — 2026-11-14 America/New_York — Shared-evidence publisher exit readback

**Changed** — Added real-process synthetic receipt and checkpoint publication exit rehearsals against the same retained evidence locations as the reviewer, with fresh readback before and after exclusive linking.

**Tests** — An exit before the link leaves only unauthenticated stage inventory; an exit after the link reveals an authenticated publication and a verified surviving hard link. Explicit cleanup removes only the verified link, preserves the earlier unreviewed candidate and leaves independent evidence unchanged.

**Limitations** — The return values describe observed publication state, not an attestation of exactly where or why a process exited. Do not auto-retry or trust unlinked stage contents. Combined retained-evidence rollback and cross-resource power-loss consistency remain unresolved.

## v0.2.145 — 2026-11-14 America/New_York — Concurrent staging review

**Changed** — Missing-publication inventory takes a nonblocking shared lock while reading each eligible stage directory. The scan checks the name against the directory it opened.

**Tests** — Real synthetic publishers exercise a held staging lock and publication during an inventory scan. The rehearsal refuses a renamed stage or stale independent pin and preserves the staged contents. The Public history browser test verifies that an in-flight refresh blocks a duplicate request.

**Limitations** — Stage inventory is a point-in-time review of names and metadata. A filesystem writer can race after observation. Combined rollback of retained evidence, cross-resource power-loss consistency and owner-device Public history acceptance remain open.

## v0.2.144 — 2026-11-14 America/New_York — Inventory after publication interruption

**Changed** — Offline terminal receipt and active checkpoint readback can inventory staging directories with a missing destination using exact independent evidence. Cleanup checks the selected stage name again immediately before unlink.

**Tests** — Synthetic process exits before publication leave read-only inventory available. The rehearsal refuses late destinations, SQLite sidecars, missing evidence and a substituted stage file. Public history regression covers source attribution and clearing data when the session or selection changes.

**Limitations** — Inventory lists stage metadata. Cleanup requires an authenticated publication. Pathname verification and unlink remain separate filesystem operations. Combined rollback of all retained evidence, cross-resource power-loss consistency and owner-device Public history acceptance remain open.

## v0.2.143 — 2026-11-14 America/New_York — Preserved staging inventory

**Changed** — Offline receipt and checkpoint recovery retain their staging directories after cleanup and keep the candidate when exclusive publication loses a race. Authenticated readback can inventory the matching entries without following symlinks.

**Tests** — All 934 local tests passed, including 114 focused tests. Rehearsals preserve an empty same-name replacement, refuse a changing inventory, and verify fresh readback after parent sync interruptions. Synthetic Public history preserves the source bars and excludes provider gain/loss fields.

**Limitations** — Empty stages accumulate until manually reviewed. The inventory covers the matching direct children and requires a currently authenticated publication. Cross-resource power-loss consistency, combined rollback of all retained evidence, and owner-device Public history acceptance remain open.

## v0.2.142 — 2026-11-14 America/New_York — Staging-directory removal and sync

**Changed** — Offline terminal receipt and active checkpoint recovery remove the staging directory relative to the held destination directory. After successful removal, they sync that directory before final publication review.

**Tests** — All 934 local tests passed, including 114 focused tests. Rehearsals cover relocated staging and destination directories, a reused path with operator files, parent sync failure, and readback competing with cleanup retries after process exit. Synthetic Public history verifies read-only, session-only output.

**Limitations** — Same-parent name changes can still race a filesystem syscall. Owner-device Public history acceptance, combined rollback of all retained evidence and cross-resource power-loss consistency remain open.

## v0.2.141 — 2026-11-14 America/New_York — Staging-directory retirement review

**Changed** — Offline terminal receipt and active checkpoint publication recheck the exact destination and independent evidence after staging-directory retirement. Cleanup verifies the staging name after the sidecar check before unlink.

**Tests** — All 932 local tests passed, including 112 focused tests. Rehearsals cover replacement of the destination and staging directory, missing independent evidence, a new staging name, interrupted directory removal and competing cleanup. Synthetic weekly history refuses a response that only contains extended or overnight series.

**Limitations** — Filesystem operations retain small race windows. Owner-device Public history acceptance, combined rollback of all retained evidence and cross-resource power-loss consistency remain open.

## v0.2.140 — 2026-11-14 America/New_York — Publication cleanup readback

**Changed** — Offline terminal receipt and active checkpoint cleanup refuse a staging directory replaced while opening it. After staging unlink and directory sync, cleanup rechecks the published file, independent evidence, both directories and late staging names or SQLite sidecars.

**Tests** — All 932 local tests passed, including 112 focused tests. Rehearsals cover changes during unlink and sync, process exit after sync, and fresh authenticated readback. The synthetic owner history browser test retains source attribution and an expected count of zero and rejects responses marked as persisted.

**Limitations** — A refused result after unlink requires fresh review. Owner-device Public history acceptance, combined rollback of all retained evidence and cross-resource power-loss consistency remain open.

## v0.2.139 — 2026-11-14 America/New_York — Publication directory identity

**Changed** — Offline terminal receipt and active checkpoint publication verify that open directory descriptors still refer to the reviewed paths. Readback checks destination directory identity and permissions, and a losing publication rechecks independent evidence before retiring its stage.

**Tests** — All 930 local tests passed, including 109 focused tests. Rehearsals relocate or replace the staging and destination directories around the exclusive link, preserve a changed losing stage and unrelated files, and require exact evidence for fresh readback and cleanup. The synthetic weekly Public history regression checks the regular-hours request and session-only response.

**Limitations** — Publication uses Linux procfs. Combined rollback of all retained evidence, cross-resource power-loss consistency and owner-device Public history acceptance remain open.

## v0.2.138 — 2026-11-14 America/New_York — Verified staging publication

**Changed** — Offline terminal receipt and active checkpoint recovery recheck staging identity and SQLite sidecars, then publish the verified file through its open descriptor. A changed candidate is preserved for review.

**Tests** — All 927 local tests passed, including 114 focused tests. Both recovery paths refuse byte-identical replacement and late sidecars, allow fresh exact review, and preserve independent evidence and unrelated staging files. Synthetic Public history preserves a reported zero regular-series expected count.

**Limitations** — Publication uses Linux procfs. Owner-device Public history acceptance, combined rollback of all retained evidence, and cross-resource power-loss consistency remain open.

## v0.2.137 — 2026-11-14 America/New_York — Publication readback integrity

**Changed** — Terminal receipt and active checkpoint readback verify the published file identity and link count after checking independent evidence. Active checkpoint readback also refuses SQLite sidecars that appear during review.

**Tests** — All 925 local tests passed, including 113 focused tests. Readback refuses unlink, byte-identical replacement and staging link removal during review. Terminal and checkpoint cleanup preserve late-arriving sidecars at either path. Synthetic weekly Public history keeps the expected count tied to the regular series.

**Limitations** — Owner-device Public history acceptance, combined rollback of all retained evidence and cross-resource power-loss consistency remain open.

## v0.2.136 — 2026-11-14 America/New_York — Terminal publication review

**Changed** — Terminal handoff inspection, publication readback, and reviewed cleanup recheck SQLite sidecars after verifying the independent evidence.

**Tests** — All 921 local tests passed, including 109 focused tests. Two cooperating repairs converge on a single receipt. Publication interrupted after linking remains available for exact readback and reviewed cleanup. A late SQLite sidecar leaves the published receipt and staging link intact. Synthetic owner history preserves the regular-series expected count after excluding the chart lead-in.

**Limitations** — Real Public history acceptance on the owner's device, combined rollback of all retained evidence, and cross-resource power-loss consistency remain open.

## v0.2.135 — 2026-11-14 America/New_York — Terminal repair ordering

**Changed** — Offline handoff inspection checks whether the missing local receipt or a sidecar appeared after the independent evidence was rechecked. Staged publication checks for SQLite sidecars immediately before the exclusive link.

**Tests** — All 919 local tests passed, including 107 focused tests. Inspection waits for a cooperating local repair to commit or roll back. Target and sidecar arrivals during review are refused and retained. The synthetic owner history route verifies source counts and no-store responses.

**Limitations** — Real Public history acceptance on the owner's device, combined rollback of all retained evidence, and consistency across resources after power loss remain open.

## v0.2.134 — 2026-11-14 America/New_York — Terminal repair readback

**Changed** — Exact offline handoff inspection distinguishes a missing local receipt from an invalid receipt or ambiguous SQLite sidecars. A missing target remains eligible for exclusive staging under the independently retained terminal receipt and signed witness.

**Tests** — All 917 local tests passed, including 102 focused tests. Reopened stores verify a repair after process exit immediately after commit. A separate second-generation archive still requires its own pin and exact staging link after terminal repair. Synthetic Public history verifies a weekly entitlement refusal after a successful monthly refresh.

**Limitations** — Rollback of every retained copy, cross-resource power-loss consistency, and real Public history verification on the owner's device remain open.

## v0.2.133 — 2026-11-14 America/New_York — Terminal handoff readback

**Added** — Read-only offline handoff inspection reports whether an existing local receipt needs repair. It requires the exact independent receipt and signed terminal record and verifies that the local receipt belongs to that witness history.

**Changed** — Repair rechecks the existing local receipt, independent receipt, and signed witness after staging the update and before commit.

**Tests** — All 915 local tests passed, including 143 focused tests. Rehearsed process exit after independent retention, a local receipt replacement before repair commit, repeated exact repair, and an independent commit while active checkpoint inspection and cleanup wait. Preserved pinned archive readback and checked that monthly synthetic Public history refreshes with source attribution.

**Limitations** — Rollback of every retained copy, cross-resource power-loss consistency, and real Public history verification on the owner's device remain open.

## v0.2.132 — 2026-11-14 America/New_York — Interrupted receipt review

**Changed** — Offline terminal receipt retention rechecks the independent receipt and signed witness files after exact review and before committing the receipt. A replaced witness leaves the transaction uncommitted.

**Tests** — All 914 local tests passed, including 142 focused tests. Process exit after the witness commits leaves the local reservation frozen and the independent receipt at its original tip. Exact signed terminal review advances the independent receipt and repairs the local one. Active checkpoint readback and reviewed cleanup resume after an independent writer rolls back. Synthetic Public history excludes the chart lead-in without using the overall expected count for the regular series.

**Limitations** — Rollback of every retained copy, cross-resource power-loss consistency, and real Public history verification on the owner's device remain open.

## v0.2.131 — 2026-11-14 America/New_York — Independent checkpoint evidence

**Added** — Offline active checkpoint recovery, readback, and reviewed staging cleanup can take a separately retained receipt. This optional check holds the exact receipt through the operation and rechecks its file alongside local evidence.

**Tests** — All 913 local tests passed, including 141 focused tests. The rehearsal covers an interrupted quarantine acknowledgment, coordinated rollback of local evidence, replacement of the independent receipt during publication, and an authenticated preflight that sees older synthetic state after local rollback. It also checks exact tenant archive pins and source attribution for synthetic monthly Public history.

**Limitations** — The separately retained receipt must remain current. Rollback of all copies, cross-resource power-loss consistency, and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.130 — 2026-11-13 America/New_York — Recovery writer rollback

**Added** — Offline tests exercise signed witness and synthetic ledger writes that roll back while recovery holds verified read snapshots. The exact checkpoint stays readable, and fresh cleanup removes the reviewed staging link. Terminal receipt readback and cleanup wait for an independent receipt writer to release its transaction and then verify the original receipt.

**Tests** — All 909 local tests passed, including 131 focused tests. A busy second-generation restore refuses cleanup and permits repeated exact-pin readback after rollback. Synthetic Public history preserves source attribution and leaves the regular-series expected count absent when only the overall count is supplied.

**Limitations** — Combined rollback, power-loss consistency across resources, and real owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.129 — 2026-11-13 America/New_York — Recovery writer ordering

**Added** — Offline rehearsals confirm that old checkpoint inspection, publication, and cleanup refuse after a signed witness or ledger update commits. Process-exit tests cover a pending writer on each side of staging unlink and verify which link survives after the writer commits.

**Tests** — All 906 local regressions passed, including 128 focused tests. The exact second-generation archive pin still permits repeated readback, while cleanup refuses an unrelated candidate. An owner-history browser regression refuses a response with different source attribution.

**Limitations** — Combined rollback, power-loss consistency across resources, and real owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.128 — 2026-11-13 America/New_York — Staging directory recovery

**Fixed** — Offline terminal receipt and active checkpoint publication can succeed when unrelated files prevent removal of the staging directory after the published database and staging cleanup have been synced. Other directory-removal errors still require exact readback.

**Tests** — All 902 local tests passed, with 124 in the focused set. Coverage includes process exit before and after directory removal, a removal error, and witness and ledger writers that wait for the recovery snapshot to release before committing. After either commit, the previous evidence is refused. The second-generation archive preserves a neighboring staging candidate, and the browser discards late Public history after a symbol change.

**Limitations** — Combined rollback, power-loss consistency across resources, and real owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.127 — 2026-11-13 America/New_York — Publication cleanup and readback

**Changed** — Offline terminal receipt repair and active checkpoint recovery use the same staging cleanup checks during publication and operator review. Cleanup syncs the destination directory, checks the published and staged paths and recovery evidence, unlinks the selected staging name, and syncs the staging directory.

**Tests** — All 898 local regressions passed, with 120 tests in the focused set. They cover process exit and sync failure after unlink, writer contention, replaced publication paths, repeated second-generation archive readback at the exact pin, and fresh source-attributed owner history on repeat retrieval.

**Limitations** — Combined rollback, cross-resource power loss and real owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.126 — 2026-11-13 America/New_York — Active checkpoint publication

**Changed** — Offline active checkpoint and terminal receipt recovery share staged publication. Evidence is checked before linking and again after destination sync. Interrupted publication retains the staging link for explicit inspection and cleanup. Active checkpoint cleanup syncs the destination directory before unlink.

**Tests** — All 894 local tests passed, including 125 focused tests covering checkpoint evidence loss and replacement, concurrent publication and cleanup, second-generation archive readback, and a fresh synthetic Public history response.

**Limitations** — Combined rollback, cross-resource power loss and real owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.125 — 2026-11-13 America/New_York — Publication evidence

**Changed** — Terminal receipt publication checks the independent receipt and signed witness before linking and after destination sync. Checkpoint readback and cleanup recheck the local receipt, signed witness and ledger before accepting the result or removing a staging link.

**Tests** — Cover evidence loss or replacement during publication and readback, second-generation archive candidate replacement during audit, and synthetic Public history after logout. See [publication evidence](PAPER_PUBLICATION_EVIDENCE_V02125.md).

**Limitations** — Combined rollback, cross-resource power loss and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.124 — 2026-11-13 America/New_York — Recovery interruptions

**Fixed** — Terminal receipt cleanup refuses to unlink when either evidence file disappears or changes after verification. Readback also rechecks both evidence paths before returning.

**Added** — Regressions cover actual process exit on either side of unlink, competing cleanup attempts, evidence loss and witness rollback during cleanup, and missing or stale second-generation archive pins. A synthetic Public history test confirms a repeat request fetches its own source response.

**Tests** — All 890 local tests passed, including 119 focused tests.

**Limitations** — Combined rollback of all retained evidence, cross-resource power loss and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.123 — 2026-11-13 America/New_York — Terminal receipt staging cleanup

**Added** — Offline cleanup removes an operator-selected terminal receipt staging link only at the exact independent receipt and signed witness tip, with the same published inode and an inactive publisher.

**Changed** — Terminal publication holds a staging lock and retains both links when destination-directory sync fails. Synthetic tests repeat archive inspection after cleanup errors and verify source attribution and session-only handling for one-week and one-month Public history.

**Tests** — 887 local tests passed, including 106 focused tests.

**Limitations** — Combined rollback, cross-resource power-loss consistency and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.122 — 2026-11-13 America/New_York — Interrupted recovery publication

**Added** — Offline read-only inspection verifies a published terminal receipt against the independent receipt and signed witness. The response reports whether an additional hard link is present.

**Changed** — Second-generation restore tests inject directory sync errors before and after unlink. Synthetic Public history coverage verifies source attribution and the requested period in the HTTP response.

**Tests** — All 885 local tests passed, including 114 focused tests.

**Limitations** — Terminal receipt staging cleanup remains open. Combined rollback, cross-resource power loss and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.121 — 2026-11-13 America/New_York — Terminal quarantine readback

**Added** — Explicit terminal witness readback can advance the independent receipt after an interrupted local handoff. An exact terminal receipt and matching witness can repair a missing, stale or frozen local receipt.

**Changed** — Second-generation restore cleanup syncs the directory before and after removing the staging link. Public history route coverage verifies that a refused period returns no bars and is marked no-store.

**Tests** — All 884 local tests passed, including 113 focused tests.

**Limitations** — The recovery operations require explicit operator review. Combined rollback, cross-resource power loss and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.120 — 2026-11-13 America/New_York — Independent witness recovery receipt

**Added** — An offline receipt store can advance to an explicitly reviewed descendant and require an exact match during witness recovery. The terminal quarantine rehearsal covers simultaneous rollback of the witness and its local receipt after the promotion checkpoint is lost.

**Changed** — The second tenant restore rehearsal now interrupts publication and verifies that only the matching archive can authorize inspection and cleanup. Public history coverage now includes an account disabled during a provider request.

**Tests** — All 883 local tests passed, including 109 focused tests.

**Limitations** — Receipt advancement requires explicit review. Combined rollback of all retained evidence, cross-resource power loss, and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.119 — 2026-11-13 America/New_York — Recovery evidence across generations

**Added** — Rehearsed a process exit during a second promotion and verified that the advanced witness rejects the first signed export even with matching older local resources.

**Changed** — The second tenant restore rehearsal checks request digests and historical loss stops by account. Browser coverage checks that Public history clears on account changes and page exit.

**Tests** — All 880 local tests passed, including 95 focused tests.

**Limitations** — Combined rollback and cross-resource power loss remain open. Real Public history acceptance is pending on the owner's device. Production execution remains disabled.

## v0.2.118 — 2026-11-13 America/New_York — Repeated offline recovery rehearsal

**Added** — Regression coverage for interrupted and concurrent checkpoint cleanup, signed terminal quarantine, and a second pinned restore after synthetic tenant re-enrollment.

**Changed** — Owner history browser coverage checks that a late successful response stays hidden after a period change.

**Tests** — All 879 local tests passed, including 114 focused tests.

**Limitations** — Combined rollback, cross-resource power loss, and owner-device Public history acceptance remain open. Production execution remains disabled.

## v0.2.117 — 2026-11-13 America/New_York — Reviewed checkpoint staging cleanup

**Added** — Operator-selected cleanup of an orphan checkpoint staging link after exact signed receipt and inode verification.

**Changed** — The offline recovery publisher holds a staging-directory lock through publication and unlink.

**Fixed** — Cleanup refuses an active publisher and preserves unrelated staging files and the verified checkpoint.

**Tests** — 111 focused tests and all 876 local tests passed. Regressions cover concurrent publication, staging cleanup, explicit tenant re-enrollment, and in-flight Public history invalidation.

**Limitations** — Combined rollback and cross-resource power loss remain open. Real Public history acceptance is pending on the owner's device. Production execution remains disabled.

## v0.2.116 — 2026-11-13 America/New_York — Interrupted checkpoint publication

**Added** — Read-only inspection of a recovered promotion checkpoint against the exact signed export, witness and prepared ledger.

**Changed** — Recovery reads back a private staged checkpoint before publishing it exclusively.

**Fixed** — Interrupted initialization keeps partial data off the reviewed destination. Existing checkpoints and sidecars remain available for operator review.

**Tests** — 107 focused tests and all 872 local tests passed. Four new regressions cover interrupted staging and publication, partial or occupied paths, and rejected access through restored tenant entry points.

**Limitations** — Combined rollback and cross-resource power loss remain open. Real Public history acceptance is pending on the owner's device. Production execution remains disabled.

## v0.2.115 — 2026-11-13 America/New_York — Independent checkpoint recovery

**Added** — Authenticated checkpoint export and explicit recovery against the latest independently retained receipt, exact witness tip, signed approval and prepared ledger.

**Changed** — Pinned restore audits compare archived account, connection, passkey and identity state through publication and cleanup.

**Fixed** — Restore inspection now refuses rewritten passkey revocations and unlinked connection credentials.

**Tests** — 103 focused tests and all 868 local tests passed. Seven new regressions exercise lost checkpoints, stale or foreign evidence, terminal quarantine, restored security history and revoked owner sessions.

**Limitations** — Combined rollback and cross-resource power loss remain open. Real Public history acceptance is pending on the owner's device. Production execution remains disabled.

## v0.2.114 — 2026-11-13 America/New_York — Independent promotion checkpoint

**Added** — A separately keyed checkpoint can retain the exact signed promotion receipt before local retention.

**Changed** — The checkpoint rehearsal reaudits the exact prepared ledger and witness on readback after a process exit or local receipt rollback.

**Fixed** — The checkpoint path refuses stale witness or ledger copies even when a valid old receipt reservation is restored.

**Tests** — 81 focused tests and all 861 local tests passed. Seven regressions cover rollback combinations, process exit between evidence commits, concurrent and interrupted staging unlink, and unsupported Public history periods.

**Limitations** — Simultaneous rollback of all evidence and cross-resource power loss remain open. Real Public history acceptance is pending on the owner's device. Production execution remains disabled.

## v0.2.113 — 2026-11-13 America/New_York — Reviewed synthetic paper recovery

**Added** — Signed approval and independently reviewed receipt ancestry for promotion of an exact prepared ledger. Explicit cleanup of one verified orphan restore staging link.

**Changed** — The offline restore holds the staging lock through publication. Cleanup audits quarantined account bindings and paper history under an exclusive SQLite transaction.

**Fixed** — A lost promotion reply can be resolved after rechecking the exact target. Old ledgers, active publishers, sidecars and unrelated staging names are refused.

**Tests** — 74 focused tests and all 854 local tests passed. Eight new regressions cover signed promotion, process exit, stale evidence, cleanup safety and regular-session Public history selection.

**Limitations** — Combined rollback, cross-resource power loss, and real owner-device history acceptance remain open. Production execution remains disabled.

## v0.2.112 — 2026-11-13 America/New_York — Terminal quarantine and interrupted restore inspection

**Added** — Explicit signed terminal quarantine of a frozen receipt reservation, including exact readback after a lost response. Read-only inspection of an exact-pin synthetic tenant restore interrupted after the final link.

**Changed** — Rotation verifies that the original ledger and witness still occupy their paths after the receipt handoff.

**Fixed** — A restored candidate with changed archived request digests is refused. An interrupted restore candidate cannot be overwritten by replaying publication.

**Tests** — Four new regression cases cover stale and forged quarantine evidence, lost acknowledgment, file replacement, and process exit after publication. The full regression covers 846 tests.

**Limitations** — Prepared-target promotion through a frozen reservation, combined rollback protection, cross-resource power-loss consistency and real owner-device history acceptance remain open. Production execution remains disabled.

## v0.2.111 — 2026-11-13 America/New_York — Independent receipt handoff and pinned restore publication

**Added** — Separate authenticated receipt storage for offline synthetic Decimal custody. It reserves the expected tip before a witness write and retains the next verified receipt through a serialized handoff.

**Changed** — The owner history panel labels the requested period and reports a sanitized HTTP status or response verification failure. Period changes clear the displayed bars and suppress obsolete results.

**Fixed** — A missing or uncertain receipt acknowledgment blocks the ledger write. The new recovery entry point rejects ambiguous older ledgers. Pinned tenant restore refuses orphaned SQLite sidecars and preserves an already published destination.

**Tests** — Synthetic process exit, missing resources, concurrent writes, stale or tampered evidence, restore publication races and browser response handling. The full local regression covers 842 tests. Exact-head Actions are required before merge.

**Limitations** — Combined rollback, cross-resource power-loss consistency, independent deployment of receipt custody, and real history acceptance on the owner's device remain open.

## v0.2.110 — 2026-11-13 America/New_York — Pinned tenant restore and separate custody recovery

**Added** — Pinned encrypted restore audits for marked synthetic tenant fixtures, including active and revoked account scope, exact archived request digests, immutable policies, fractional cost basis and historical loss stops. The Decimal custody rehearsal can recover the ledger or witness at an exact independently retained receipt.

**Changed** — A rotation claim must be independently retained and acknowledged before the synthetic ledger is written. The owner dashboard shows Public's regular-series expected bar count when provided.

**Fixed** — Recovery refuses stale witness snapshots, uncertain unclaimed pending rotations, stale ciphertext, policy changes and purchases after a historical stop under the pinned synthetic policy.

**Tests** — Eight regression cases extend existing restore, custody and market-history coverage. The full local regression covers 830 tests.

**Limitations** — Live owner-device history acceptance, operational receipt custody, combined rollback protection and cross-resource power-loss verification remain open. Production paper fills, autonomous and live orders and bank transfers remain disabled.

## v0.2.109 — 2026-11-13 America/New_York — Synthetic recovery custody and owner history

**Added** — Offline signed evidence journal, durable SQLite compare-and-swap publication, independent receipt readback and a consumed rotation claim across process interruption. Manual Public stock, ETF and crypto history on the owner dashboard uses current session, CSRF and linked account checks.

**Changed** — The history validator excludes chart lead-in intervals, supports exact fractional crypto volume and returns source values for the dashboard. The history view requests a bounded one-week or one-month series and holds it for the session.

**Tests** — Fifteen new synthetic recovery and market-history tests. Extended the owner HTTP pilot test to exercise history, CSRF and sole-owner denial.

**Limitations** — Provider permission is a development assumption. Real owner history and independently operated custody remain unverified. Production paper fills, live trading, autonomous orders and transfers remain disabled.

## v0.2.108 — 2026-11-13 America/New_York — Offline Decimal recovery and Public data-rights review

**Added** — Independent operator records and prepared checkpoint transitions for synthetic fractional fixtures. The restore rehearsal authenticates explicit operator approval and independently audits Fernet backups before no-replace publication.

**Changed** — The owner quote view explains session-only quote handling and links to Public's source documentation and market-data terms. The rights review covers stocks, ETFs and crypto by purpose. Storage and redistribution rights remain unverified.

**Tests** — Focused synthetic coverage for monotonic journal continuity, rollback, compromised keys, interrupted publication, stale archives, changed schemas, concurrent restore and preserved exact-cent loss stops and idempotency. The local full regression passed all 807 tests. GitHub Actions runs the same suite.

**Limitations** — The prototype requires an externally supplied latest tip. Durable custody, cross-resource crash consistency and production restore validation remain open. Production paper fills, live trading, autonomous orders and transfers remain disabled.

## v0.2.107 — 2026-11-13 America/New_York — Authenticated offline Decimal paper preflight

**Added.** A verified tmpfs-only tenant fixture and read-only transaction combining server session and CSRF verification, current tenant/account/connection scope, dormant ledger audit and idempotency checks, and the fractional Decimal transition with historical realized-loss stops.

**Tests.** Two users and three accounts, fractional protected balance and cost basis, exact loss threshold, subsequent gains, scoped duplicate and conflict handling, malformed or stale observations, disabled and revoked identity, concurrent revocation, interrupted audit, and byte-for-byte fixture preservation.

**Limits.** The preflight's observations and policies are fictional. Historical provider rights, external checkpoint custody, key rotation, encrypted recovery and production risk enforcement remain unresolved. See PAPER_AUTHENTICATED_PREFLIGHT_V02107.md.

## v0.2.106 — 2026-11-13 America/New_York — Inactive fractional Decimal accounting / historical stop atomic rehearsal
**Added:** New exclusive 0600 verified /dev/shm synthetic SQLite schema using the dormant Decimal paper ledger's quantity validation and exact cent-rounding primitives, immutable account-scoped protected exposure and spend/trade/loss caps, conservative fractional cost basis, append-only HMAC-authenticated replay, sticky worst realized losses, idempotent request conflicts and single-BEGIN-IMMEDIATE wallet/position/event/stop commits. Independent whole-account candidate checkpoint verification against an operator-held latest external pin.
**Tests:** Two synthetic users/three accounts; subshare purchases and partial/full sales; cent rounding; gains after stop; conflicting requests; concurrent overspend and duplicate requests; precommit abort; stale pinned fixture, wrong journal/anchor key, tampered position, missing account and forbidden disk/symlink paths. Full regression CI required before merge.
**Limits:** Test prices are invented, not licensed source-attributed observations; fabricated test rights do not authorize retention. No production tenant principal/session authority, disabled/revoked account linkage, durable external pin, crash-atomic publication, rotation/quarantine integration, licensed paper-fill evidence, production paper fills, live/autonomous orders, transfers, paid service or Render changes. See PAPER_DECIMAL_ATOMIC_V02106.md.

## v0.2.105 — 2026-11-13 America/New_York — Inactive atomic synthetic paper accounting / realized stop rehearsal
**Added:** Standalone verified tmpfs-only SQLite fixture with account-scoped, HMAC-authenticated policies, immutable protected-balance limits, exact-integer assumed cash changes, conservative cost-basis releases, accumulated realized P&L, sticky worst-historical-loss stop, append-only idempotent fill request journal and same-transaction state MAC publication. Independent whole-fixture external checkpoint verification is provided but not durably published.
**Tests:** Two users/three independent account scopes, synthetic buy/partial sell/liquidation, gains after historical breach, protected exposure, idempotency and mismatched request refusal, concurrent buying and identical requests, injected pre-commit rollback, stale snapshots, signed state tamper, missing accounts, strict memory-backed filesystem and production-import isolation.
**Limitations:** Inputs are fabricated whole-unit prices, not licensed market observations. No actual paper execution, fractional Decimal accounting integration, independently durable operator pin, crash-atomic external publication, autonomous/live orders, transfers, new paid services, Render changes or owner acceptance retest. See PAPER_ATOMIC_ACCOUNTING_V02105.md.

## v0.2.104 — 2026-11-13 America/New_York — External synthetic recovery operator evidence and quarantine
**Added:** Dormant offline operator-key-authenticated append-only proposal chain, independently trusted latest-tip comparison, monotonic evidence sequence and rotation epoch, separate anchor-authenticated full-account checkpoints, signed prepared-rotation binding, explicit pending/new/old ambiguity and terminal quarantine with accumulating compromised key identifiers.
**Tests:** Synthetic two-user/three-account isolation, historical sticky loss, current-vs-old file rollback, external tip rollback/tampering, interrupted rotation, old-state ambiguity, new-state independent promotion, wrong keys, stale evidence, concurrent journal mutation and non-tmpfs production isolation.
**Limitations:** Record/tip publication and monotonic external custody are operator duties and NOT implemented by this module. A stolen operator key or combined tip/database rollback remains an unsolved risk. No automatic unquarantine, paper fills, broker orders, transfers, durable host-crash guarantees, new market-data licensing, Render reconfiguration or paid services. See PAPER_OPERATOR_EVIDENCE_V02104.md.

## v0.2.103 — 2026-11-13 America/New_York — Encrypted synthetic loss-stop archive and pinned no-replace recovery
**Added:** Inactive, verified /dev/shm-only SQLite snapshot and Fernet authenticated-encryption experiment for synthetic HMAC-journaled account loss stops, requiring an independently held **latest** checkpoint. Restores decrypt privately and verify full schema, journal chains, SQLite integrity, selected policy and external pin before an atomic no-replace hardlink publishes a 0600 fixture.
**Tests:** Two synthetic users, three accounts, historical sticky loss stops, complete account inventory, authenticated encrypted roundtrip, modified ciphertext/wrong key, old snapshot rejected by a later trusted pin, modified policy/journal, deliberate pre-publication failure, path refusal, existing destination protection, and after-key-rotation checkpoint/key refusals.
**Boundary:** Encrypted snapshots remain an offline research artifact, not an independently durable production backup; rollback of both checkpoint and archive is not detectable. No production paper fills, trading or transfers, private broker data, new licensed market quotes, Render service/disk changes or additional paid services. See PAPER_LATCH_ENCRYPTED_ARCHIVE_V02103.md.

## v0.2.102 — 2026-11-13 America/New_York — Precommitted synthetic stop-latch key rotation ticket
**Added:** Separate inactive /dev/shm operator intent rehearsal. The exact old checkpoint and predicted new journal-key checkpoint are independently authenticated as a before/after ticket prior to mutation; rotation checks the prepared transition. After uncertain completion a verifier recognizes the exact new state or marks old state as **AMBIGUOUS**, never automatically safe. It cannot distinguish an actual precommit crash from postcommit rollback without further independent operator evidence.
**Tests:** Two users/three accounts, independent epoch and HMAC verification, exact multi-scope MAC prediction, sticky latch preservation, JSON ticket roundtrip, wrong-key/replayed/altered intent refusal, injected transactional rollback and postcommit old-file restoration ambiguity. No production paper fills, broker orders, banking, new prices, licensed quote retention or paid services. See PAPER_LATCH_ROTATION_TICKET_V02102.md.

## v0.2.101 — 2026-11-13 America/New_York — External synthetic loss-stop attestation and key rotation
**Added:** Offline-only /dev/shm full account-inventory checkpoint authenticated by an independent caller-held HMAC anchor. All existing journal chains are verified, orphan events refused, and whole-snapshot rollback detectable **only** when a newer checkpoint remains independently trusted. Re-MAC all synthetic policy/event chains under a distinct new journal key within a single SQLite write transaction and increment an explicit operator epoch by exactly one.
**Tests:** Two users and three independent accounts; sticky latches; missing account, orphan journal, stale/altered pin and old fixture replay rejection; independent key refusal; cross-account rotation; wrong epoch; injected pre-commit rollback; no Flask or dormant paper-fill writer import.
**Limitations:** No independently durable anchor authority or crash-atomic publication across SQLite and external pin; a rollback of both trusted pin and fixture cannot be detected. Old backup copies can still verify under an old stolen key. No production recovery or paper fills, licensed retained market data, broker trades, transfers, services, price assertions or owner acceptance retest. See PAPER_ATTESTED_LATCH_RECOVERY_V02101.md.

## v0.2.100 — 2026-11-12 America/New_York — Offline HMAC-journaled atomic paper stop-latch rehearsal
**Added:** Separate new-file-only /dev/shm synthetic policy and event journal with caller-held HMAC integrity, account-isolated whole-cent realized loss thresholds, irreversible-in-fixture sticky loss latches, original request-id idempotency outcomes, and a single SQLite write transaction for decision + state + journal. Later assumed gains cannot unlock simulated OPEN decisions; closing realization research can still be recorded.
**Tests:** Synthetic two-user/three-account isolation, exact threshold, retries and conflicting payloads, reopened database after breach, injected before-commit rollback, wrong-key/revised/deleted journal refusals, unsafe path/inputs and verified no app import.
**Boundary:** Research rehearsal only, **not** active production paper-fill enforcement; no licensed quote retention, server-side session identity, complete production durable recovery, real trades, autonomous orders, banking or paid infrastructure. See PAPER_ATOMIC_LATCH_REHEARSAL_V02100.md.

## v0.2.99 — 2026-11-12 America/New_York — Offline realized paper loss-stop history preflight
**Added:** Purely read-only, synthetically audited per-user/account stop-threshold inspection, using historical worst cumulative realized paper P&L to resist false resets from later assumed gains. Replays immutable append-order assumed-fill records in a consistent read transaction; fails closed on invalid money thresholds, cross-account identity, tampered records or sources outside verified /dev/shm.
**Tests:** Two identities, three accounts, 7/14-cent realized losses, later synthetic gain, precise threshold boundaries, mutation rejection, no HTTP importer and no real brokerage access. **Not enabled or transactional stop enforcement:** no persistent latch, no unrealized marks, paper fills, market-data license approval, live orders, autonomous execution, bank transfers, paid resources or service/disk changes. See PAPER_REALIZED_LOSS_STOP_V0299.md.

## v0.2.98 — 2026-11-12 America/New_York — Dormant paper wallet and same-account event chronology
**Hardened:** Synthetic-only encrypted ledger audit now rejects invalid UTC wallet opening timestamps, events preceding their wallet, and decreasing creation timestamps in append order for any one identity/account. Other accounts remain independently ordered. Strict existing observed/created UTC checks, exact-decimal cash replay, position accounting, recovered-credential quarantine and atomic no-replace restore remain intact.
**Tests:** Tamper wallet dates/UTC offsets/future opening and reverse the logical created-at ordering of two synthetic same-account fills; fail both auditing and encrypted sealing, then repair and seal. No production database use, market-data rights assertion, HTTP paper endpoint, real fills, broker orders, transfers, new paid services or Render secret/disk changes. See PAPER_WALLET_CHRONOLOGY_V0298.md.

## v0.2.97 — 2026-11-12 America/New_York — Dormant paper archive event-time integrity
**Hardened:** Synthetic paper-ledger recovery auditor validates strict timezone-aware UTC ISO-8601 timestamps for observed-at and created-at fields, rejects impossible dates or local/offset times and refuses records created before their asserted observation. Existing exact paper cash, position and assumed-fill replay checks, independently scoped accounts, recovered credential quarantine and atomic no-overwrite restoration remain required.
**Tests:** Inject malformed, naive, offset, impossible-calendar, future-observation and impossible event-order timestamps into isolated multi-user/three-account synthetic SQLite fixtures. Confirm recovery audit and offline encrypted sealing fail closed; repair the fixture and verify legitimate sealing still succeeds. Run full Python/Flask and browser tests before merge.
**Scope:** Offline encrypted synthetic fixtures only, not proof of origin, data retention entitlement, timestamp authenticity, production backup/restore approval or permission to record actual paper fills. No provider calls, migrations, paid services, orders, automation or bank transfers. See PAPER_EVENT_TIME_INTEGRITY_V0297.md.

## v0.2.96 — 2026-11-12 America/New_York — Relative source spread and UTC calendar hardening
**Added:** Owner's independently authenticated, manually requested Public quote now includes bid–ask spread as a midpoint-relative basis-point reference alongside exact source price-unit spread. Uses exact BigInt at up to 12 source decimal places and rounds to 0.01 bp; only displays it when existing verified source two-sided freshness-at-receipt allows the absolute spread. No midpoint price is substituted for missing Public data.
**Hardened:** The browser refuses timezone-naive/non-UTC or impossible calendar timestamps instead of accepting Date.parse normalization. Existing strict account identity, provider provenance, permission flags and fail-closed quote handling remain.
**Tests:** Execute actual owner JS parser with synthetic relative-spread, zero, crossed, 12-place, stale/undated, account mismatch and malicious permission cases. No extra provider calls, browser storage, timers, execution UI or paid services.
**Limitations:** Observations are only known fresh at **receipt**, not now. Relative spread is not an executable cost, fee, return prediction, stored licensed quote, or paper-fill authorization. No production paper trading, live orders, autonomous trades or bank transfers. See OWNER_RELATIVE_SPREAD_V0296.md.

## v0.2.95 — 2026-11-12 America/New_York — Atomic offline encrypted paper restore
**Fixed:** Synthetic-only authenticated tenant fixture restore no longer writes its *requested final destination* prior to validation. It writes/fsyncs a private `0600` staging file on the same verified tmpfs, verifies SQLite integrity, FK relationships, paper event arithmetic and quiescent status; it revokes recovered broker links and passkeys and erases session/challenge/invite/lease state transactionally before final publication by a no-replace atomic hardlink. Failure removes only the private staging name and sidecars, never an existing final destination.
**Tests:** Existing multi-identity/three-account sealed roundtrip plus injected fsync failure, no-replace collision, authenticated malformed SQLite, wrong-key archive and post-quarantine integrity interruption. Assert no partial final restore appears, no preexisting data is overwritten, no staged file remains in handled failures and quarantined paper accounts stay inaccessible.
**Limit:** Offline Linux tmpfs fixture only; not a production durability guarantee, unattended cleanup after process crash, approved market-data persistence rights, licensed paper fills or live archive operator procedure. No new service, Render disk operation, real brokerage access, bank transfers, live trades or autonomous orders. See PAPER_ATOMIC_RESTORE_V0295.md.

## v0.2.94 — 2026-11-12 America/New_York — Owner acceptance and ephemeral spread research
**Owner acceptance:** At verified main `1cedfd760eecb67be305afa8462e20dc09200650`, successful GitHub Actions run `43357095572` and live Render deployment `dep-dbr7v0p42hec73ba42p0`, the owner manually retrieved a selected-account Public portfolio snapshot and reported an exact-cent match to the same Public app account. The owner also retrieved a real Public MSFT EQUITY last/bid/ask quote; the UI classified stale last versus more recently timestamped, fresh-at-receipt two-sided prices correctly. No private numbers or identifiers are saved in source. The same manual acceptance need not be repeated without a new reason.
**Research UI:** Derive source bid/ask **spread in quoted price units** via exact integer-decimal arithmetic only if both bid and ask have qualifying timestamps at server receipt. Never infer a book when either side is undated, absent or stale; label freshness as `AT RECEIPT`, not live now, and label derived spread as non-executable and not performance or fees.
**Testing:** Execute the actual shipped browser parser with synthetic values, null timestamps, stale flags, 12-place precision, crossed books and false eligibility. Retain existing tenant isolation, source API, recovery and paper-ledger tests.
**Permission limits:** A live Public owner quote demonstrates functional source retrieval, **not** quote-history storage/redistribution rights, paper-fill permission or guaranteed account-wide entitlements. No new API calls, timers, persistent source data, production paper fills, live orders, autonomous workers, bank transfers, paid services, credentials or account changes. See OWNER_ACCEPTANCE_V0294.md.

## v0.2.93 — 2026-11-12 UTC — Owner Public quote display hotfix (real access unverified)
**Fixed:** Correctly parse source ISO-8601 timestamp prefixes in the actual owner-dashboard.js browser validator; the previous double-escaped regex rejected legitimate four-digit years. Accept source-reported bid/ask prices with optional absent timestamps as explicitly undated and never two-sided fresh; keep last price/time mandatory, crossing/book integrity checks and provider identity/account checks.
**Diagnostic UX:** Failed manual quote now gives a sanitized distinction between an HTTP-level refusal (including HTTP status) and a browser-only validation rejection, without returning broker account IDs, API secrets, upstream response bodies or other private information. No price is fabricated when a read fails.
**Tests:** Node executes the exact production JS validation functions with synthetic MSFT timestamp and source objects, malformed date, mismatched account and unsafe flags. Python synthetic Public adapter covers absent optional side timestamps and nonexecution. Provider `marketdata` entitlement and real on-device quote still require acceptance.
**Safety:** No new Public calls, persistent quote history, risk authorization, paid resources, real orders, paper fills, autonomous workers, bank transfers or changes to multi-user credentials/recovery. See OWNER_QUOTE_DIAGNOSTIC_V0293.md.

## v0.2.92 — 2026-11-12 UTC — Dormant historical OHLCV provenance preflight
**Added:** Offline-only, Decimal-preserving Public historicdata-v2 response validator for EQUITY/CRYPTO supplied synthetic/provider-shaped payloads. Enforces request symbol/period match, timezone-aware strictly increasing and nonfuture bar timestamps, nonnegative bounded volume and internally consistent strict positive OHLC. Ignores source leading-fill artifacts, does not infer missing sessions or performance and refuses malformed, missing or oversized payloads.
**Safety:** This module is not wired into app.py and performs no network I/O, credential access, account lookup, file/database write, cache, provider scope verification or brokerage order. Output prominently marks actual Public origin/account authorization, entitlements, market-data retention/redistribution rights and paper-fill use as unverified or false. This cannot establish real quote/historical access, any source license, a chart or production paper trading.
**Tests:** Synthetic complete/incomplete and impossible OHLCV, timezone offsets, symbol/type/period mismatches, duplicated/reordered/future bars and invalid input types. The original multi-user identity, encrypted credentials/backup, dormant paper ledger, owner portfolio UI and Render environment remain unchanged. No additional paid services. See OWNER_HISTORICAL_PROVENANCE_V0292.md.

## v0.2.91 — 2026-11-12 UTC — Owner snapshot vs Public-app manual comparison
**Added:** Independently authenticated /owner page can compare a newly retrieved, selected-account Public snapshot with an owner-entered official Public-app value using integer-cent BigInt arithmetic. The input and calculated difference stay in browser memory; no network submission, database storage, account aggregation, fabricated return or independent reconciliation claim.
**Safety:** A changed account, new snapshot, sign-out or pagehide clears the reference and disables comparison; input refuses negatives, currency symbols, exponent notation, excessive precision and other malformed values. It does not grant Public marketdata scope, establish provider retention rights, enable paper execution, alter any credentials or activate live trading, autonomous orders or transfers.
**Tests:** Static owner identity/data boundary assertions and Node execution of the actual browser cent arithmetic with valid/invalid synthetic amounts. Maintains existing Python/HTTP test suite and owner-dashboard JavaScript syntax checking. On-device real-account comparison and read-only quote acceptance remain pending. No new paid service. See OWNER_VALUE_COMPARISON_V0291.md.

## v0.2.90 — 2026-11-12 UTC — Independently authenticated owner manual Public market quotes
**Added:** Request-only, ephemeral Public API quotes for EQUITY and CRYPTO on the existing independent `/owner` dashboard, with a selected verified account, strict server-side owner/account/connection checks, identity-cookie+CSRF guard, original read quota and second sole-owner state check after external HTTPS. The quote JSON includes exact source, last/bid/ask (where actually supplied), provider quote timestamps, server receipt time, freshness flags and explicit non-executability, while redacting provider account references and bearer tokens.
**Safety:** Missing/mismatched provider quote, malformed or future timestamps, crossed bid/ask, invalid symbol/type, switched account, revoked credentials or signed-out session fail closed. Stale prices are labeled stale; no market-open prediction, fabricated charts/P&L, quote persistence, rights assertion or paper fill. Marketdata scope and real-device acceptance have not yet been verified. No other provider calls, trading, transfers, workers, migration or new paid services. Existing multi-user architecture and backup remain untouched.
**Tests:** Synthetic two-identity account isolation, fake network provenance, quote validation, stale/incomplete response, revoked provider link and session invalidation during request. Adds node --check for owner-dashboard.js. CI/Render verification required before release acceptance. See OWNER_MARKET_QUOTES_V0290.md.

## v0.2.89 — 2026-11-12 UTC — Dormant synthetic paper-ledger backup/restore verification
**Added:** Offline per-account arithmetic event replay auditor; checks each assumed BUY/SELL cash delta, synthetic wallet continuity, position quantities/cost basis/realized paper P&L, canonical idempotency keys and complete paper schema. Existing encrypted *synthetic-only* `/dev/shm` backup/restore now calls this audit on both sealing and recovery; legacy fixtures without paper tables remain supported.
**Tests:** Two synthetic identities and three distinct linked accounts, encrypted round-trip, recovered connection quarantine, no recovered wallet reuse, mismatch/tamper and partial-schema rejection. GitHub PR/main test results must be verified before marking complete.
**Safety:** No production tenant migration, real backup activation, live Public quotes, broker orders, autonomous worker, transfers, new paid services or Render config changes. Source-origin cryptographic attestation and production restore remain explicit future gates. See PAPER_RECOVERY_V0289.md.

## v0.2.88 — 2026-11-12 UTC — Dormant account-isolated synthetic paper wallet and fills
**Added:** `engine/tenant_paper_ledger.py` with explicit, additive `prepare`, one-time per-member/account synthetic paper cash seed, long-only BUY/SELL assumed fills and separate synthetic cost-basis/realized-P&L. Every operation checks the active owner/member/account and linked connection; composite foreign keys and `BEGIN IMMEDIATE` enforce cross-account scope and atomic cash/basis updates. Request UUID + SHA-256 fingerprints make identical replay no-op and refuse conflicting replay.
**Risk/data honesty:** Only source/rights/freshness-validated stock/ETF/crypto observations with explicit caching/persistence permission and explicit paper friction assumptions may enter. Paper BUY costs round UP, sale proceeds round DOWN, no shorting or margin. Synthetic starting cash, protected percentage (0–99%), spend cap, per-trade cap and current simulated cost basis impose conservative exposure limits. No claims about real Public balances, mark-to-market P&L or fillability.
**Safety:** This is a dormant library/test milestone, not a production migration: app.py does not import it or call `prepare`, no API/worker/Android path exists, and **all real order, autonomous and transfer controls remain disabled**. No new paid services or changes to existing multi-user identity, Public credentials, tenant backups or recovery.
**Tests:** Disposable two-user/multi-account SQLite identities exercise isolation, revocation, idempotency, seed-replay refusal, protected exposure, missing/stale rights, long-only SELLs and cent-precise P&L. Stabilized a pre-existing offline cross-process test to recognize `CLOCK_INVALID` as a safe denial when a contender reads the clock before the SQLite lock; it still requires exactly two admissions and retains the separate strict backward-clock test. Merge only after PR and merged-main CI. See TENANT_PAPER_LEDGER_V0288.md for backup/restore readiness gates before activation.

## v0.2.87 — 2026-11-12 UTC — Quote-validated, risk-capped offline paper BUY preview
**Added:** `engine/paper_preview.py` pure no-side-effect paper BUY calculator for stock, ETF and crypto scenarios. Accepts only explicitly rights/coverage-validated, timestamp-fresh, open two-sided quote observations, separately provided hypothetical paper cash, estimated per-unit fees and slippage, and the exact v0.2.86 protected-balance risk inputs. Hypothetical cost rounds UP to cents; missing provider evidence, insufficient cash, over-cap cost, stale/closed quote, nonfinite amount, missing fee or unreconciled exposure refuses with no side effect. Prediction settlement cases require a separate model and are not previewed.
**Safety and boundaries:** No brokerage HTTP, new credential, live/paper order, simulated fill, persistent P&L, autonomous task, bank transfer, or Render flag. No claim that a quote is executable, that past performance is known, or that the preview is an investing recommendation. Existing owner read-only dashboard, multi-user separation, family invitations and encrypted recovery are unchanged.
**Tests:** Synthetic regression covers licensing, time validity, 99%-protection cent rounding, exposure/buying-power caps and paper-cash constraints. Merge only after PR CI and merged-main CI; the owner UI and durable per-tenant paper ledger remain future work.

## v0.2.86 — 2026-11-12 UTC — Correct 0–99% protected-balance risk policy (dormant)
**Changed:** The pure Decimal-only existing `engine/risk.py` calculator now enforces the previously approved protected balance setting `0 <= protected_pct <= 99`. Rejects 100%, nonfinite or malformed money, negative exposures, missing independent allocation and stale/unreconciled brokerage snapshots; manual external sales continue to require explicit treatment before risk calculation.
**Precision:** Potential risk budget, remaining to risk, and single-trade capacity are rounded down to cents; the protected value rounds up. All attributed positions, other exposure, open orders and unreconciled orders count against the same available budget; broker buying power is a separate required input and never inferred from total account value. Output is a risk-planning bound, not order execution permission.
**Tests:** Added independent synthetic boundary/precision/negative-data tests and updated the legacy 100%-allowed test to assert refusal. No broker network, real finance data, new paid APIs, automation activation, new member enrollment or bank transfers. The multi-user foundation and owner session isolation are preserved.
**Verified previous milestone:** v0.2.85 PR #112 merged into main at `fde10296f1100a9c17e47e8f50af73bf9fc8d79f`; GitHub PR and merged-main tests (run `43341090854`) passed, and the existing paid Render service deployed the new independent `/owner` dashboard LIVE. The owner still needs to validate `/owner` on their phone and reconcile the Public total. See RISK_POLICY_V0286.md.

## v0.2.85 — 2026-11-12 UTC — Separate independent owner dashboard (read-only)
**Added:** `/owner` as a new browser/Android-WebView-friendly owner home using the existing independent `/api/identity/session` cookie, owner role and scoped `/api/identity/accounts` response. It is deliberately not a replacement for the original `/` legacy global-token dashboard, and never uses or shares its token. Navigation is available from both the existing root sign-in and `/account`.
**Read-only workflow:** The verified owner chooses their linked Public account and presses **Retrieve read-only snapshot**. The page checks internal account UUID, read-only/no-execution flags, finite string monetary values and bounded position quantities before rendering the manually requested provider value, positions count and per-symbol holdings. It labels device retrieval time accurately and does not fabricate profits, performance history or live quote timestamps.
**Privacy/isolation:** Browser never stores keys, cookies or balances in local/session storage. Financial UI resets on account changes, signout, page exit or invalid requests, with no automatic brokerage polling. Existing tenant owner/member and Public account isolation continue at the server; new member registration still closes the temporary sole-owner read pilot. No new real member invitation, added paid service, live order, automated worker, bank transfer or environment flag.
**Tests:** New static safety regressions verify identity-only APIs, legacy/session separation, manual provider fetches, scoped account ID matching, safe rendering and absence of storage, timers and execution code. Existing Python/Flask tests cover the unchanged backend. Only merge after PR and merged-main CI; Render's existing automatic deployment can then deliver this web-only improvement.
**Acceptance:** The owner previously demonstrated a live Public read-only account value response in `/account`. The new `/owner` page still requires a real-device acceptance check and separate value reconciliation against the official Public app. See OWNER_DASHBOARD_V0285.md.

## v0.2.84 — 2026-11-12 UTC — Owner portfolio overview after first successful live read
**Confirmed owner acceptance:** The owner provided a screenshot showing a successful authenticated, read-only Public brokerage portfolio value response and a broker-reported empty positions list on the independent EdgePilot account page. Do not place the actual amount, account number, Public API key or recovery materials in the PUBLIC source repository. The value has **not** yet been independently reconciled against the Public mobile app; no trading or bank-transfer permissions were used.
**UI added:** A compact, responsive and initially hidden **My Public portfolio** overview on the authenticated account screen. It is revealed only if the backend confirms the current owner has a permitted single-owner portfolio and verified linked account. Account value and position count stay **Not loaded** until the owner manually requests the portfolio, and then mirror the same sanitized response without a second API call. The screen labels total value as belonging to the selected account, not overall assets or investment performance. Local retrieval time is not a broker quote timestamp.
**Safety:** Any logout, account/session switch, connection refresh, or failed request clears previously displayed overview values; a newly registered second member makes the solo-portfolio capability unavailable. No auto polling, browser storage, orders, transfers or changes to multi-user architecture and invitation flags.
**Tests:** HTML/JS regression verifies hidden initial state, manual-only portfolio reads, account view gating, session clearing, no cached sensitive values, no polling and no false gain/loss labels. The full test suite and post-merge checks remain required before acceptance. No additional paid resources.

## v0.2.83 — 2026-11-12 UTC — Owner portfolio contract and cross-asset display hardening
**Provider contract:** Aligns the manually triggered, owner-scoped `portfolio/v2` read with Public's documented response. The required provider `accountId` must match the previously verified requested account; missing, malformed or unexpected identifiers refuse the entire response without exposing broker identifiers. Existing authenticated owner/connection/account checks and rate limits continue unchanged.
**Position values:** Validate finite, bounded positive/negative fractional quantities (including crypto fractional units or short positions) rather than truncating unknown strings or assuming all quantities are stock shares. Keep already sanitized USD account values and per-position current values; do not treat these as gains.
**Owner UI:** Validate a complete portfolio response before rendering; clear stale balances on a new manual request; present USD cents without browser floating-point precision changes; show generic *units* instead of *shares*, an explicit empty-position/cash message, and a device retrieval time clearly labeled **not a market quote timestamp**. No automatic polling, scanning, trading, transfer or watchlist writes.
**Tests:** Updated synthetic Public fixtures contain documented provider account IDs. New regression cases reject wrong/missing/malformed provider ID and malformed, nonfinite or oversized position quantity; static UI checks prevent automatic requests, stale data and cross-asset mislabeling. No real Public credentials or response bodies are stored.
**Production and future users:** The owner-only read-only switch was previously approved and enabled on paid Render v0.2.82, but actual account/holdings success has not been confirmed by the owner. This code milestone neither changes Render flags nor issues invitations; preserve all multi-user functionality and backups. See PUBLIC_PORTFOLIO_COMPATIBILITY_V0283.md. Verify PR and merged-main CI before accepting this milestone.

### Live operator activation checkpoint — v0.2.82, November 12, 2026 UTC
**Source and tests:** v0.2.82 source merged at `459a7c96eb08520e110a4d462bd780d149abc77e` in PR #108; PR CI and merged-main GitHub Actions run `43330218480` passed. Render initially deployed that source live with the new portfolio flag OFF.
**Explicit read-only authorization:** The owner separately approved enabling read-only portfolio retrieval for their existing independently authenticated EdgePilot owner account. Exactly one production environment value, `EDGE_SOLO_OWNER_PORTFOLIO_ENABLED=true`, was added through **merge** mode to the existing paid Render Starter service `srv-dbocnb3m8hqs7386trvg` on Belenos's workspace. The automated same-code deploy `dep-dbr4ss0u01pc73a6c3o0` succeeded and was LIVE at 2026-11-12 23:41:18 UTC; reviewed startup logs showed normal server startup and no obvious errors.
**No production capability expansion beyond read:** No data was intentionally migrated, no account/signup/invitation flag was changed, no family invitation issued, no new service, automatic portfolio polling, execution worker, live order, autonomous trading or bank transfer enabled. The sole-owner account check remains required before and after every read and fails closed when a second member registers.
**Outstanding acceptance:** Owner must open `/account`, sign in independently, inspect `Your Public accounts (read-only)`, and manually tap `View read-only portfolio`. No real holdings or account value have been verified through this UI yet, and no values, API keys, account numbers or private recovery materials should be posted to public GitHub. This is an operational note staged on a documentation branch until a subsequent substantive code merge to avoid redundant CI/Render deploys.

## v0.2.82 — 2026-11-12 UTC — Single-owner functional priority, multi-user preserved
**Priority changed:** Owner postponed real second-family-user enrollment and device/account testing until the existing owner can use EdgePilot end-to-end. Retain all built multi-user database separation, owner-only invitations, role/tenant isolation, encrypted backups and current production settings. Do not disable family functionality or delete users. No real invitation has been issued.
**Added:** A separate `EDGE_SOLO_OWNER_PORTFOLIO_ENABLED` default-off backend read-only pilot. When activated in the future, the owner must be independently authenticated as the sole currently enrolled active owner; the account must be verified and linked to their own encrypted Public connection. The existing Public adapter allowlists token, provider-account discovery and portfolio endpoints and validates holdings; no trading/network worker path is invoked. Solo-owner status is checked both before and after provider HTTPS calls, immediately denying portfolio access if a member registers meanwhile.
**UI:** Authenticated account lists now include an owner-scoped `soloOwnerPortfolioAvailable` boolean; while discovery-only is still the general pilot, a verified sole owner can be shown a manual read-only portfolio button. In this mode the unactivated monitor, watchlist, orders and transfers remain hidden. Everyone else stays discovery-only until a future multi-user rollout.
**Tests:** Disposable private tenant SQLite, distinct identity and fake Public transport; legacy login preserved, sanitized numeric holdings only, no real network, unsafe flags denied, cross-user/second-member fail-closed, no automation/orders/transfers. CI and main verification required.
**Production unchanged by new pilot:** The solo portfolio opt-in was **not** enabled in Render; no real portfolio API request has occurred. Private invitation flags previously activated stay enabled but no invitation was generated. No new paid service or APK. See SINGLE_OWNER_PRIORITY_V0282.md.

### Operator-verified private invitation activation — November 12, 2026 (production v0.2.81)
- The owner ran the exact v0.2.81 read-only SSH inspection against the existing paid Render service. Sanitized result: `inspection=passed`, one owner identity/session, one verified/encrypted active Public account link, zero additional members, enrollment disabled at inspection time, and live trading/autonomous orders/bank transfers false. This is database/key decryptability evidence only, not a real-device login, provider network call or cloud-key custody audit.
- Based on the owner's previously approved staged invitation-only activation, three **nonsecret, already reviewed** production flag values were merged in one Render environment update: `EDGE_FAMILY_INVITE_COEXISTENCE_ENABLED=true`, `EDGE_TENANT_SIGNUP_ENABLED=true`, `EDGE_PERMANENT_OWNER_INVITES_ENABLED=true`. The service redeployed **the same** v0.2.81 GitHub commit, `3bf8bc02cccbb2816f00d6ccb00edd71470f6924`, with API-triggered Render deployment `dep-dbqug8mk1f9s73fd3410` reporting LIVE/SUCCEEDED. Existing paid storage and all other configuration were preserved. Public registration remains token-only and user-scoped; no actual invite was generated.
- The first real owner-invitation action remains a separate user confirmation. Real phone login, the original legacy dashboard and an independently owned second Public account require human acceptance. If those checks fail, pause new registration by merging the same three flags back to `false` without deleting tenants or rotating credential keys. No new paid service, autonomous execution, live brokerage order or bank transfer authorization occurred.
- This is an operator evidence note, not a new code feature. Keep it on the development branch until it can be included with a verified substantive milestone to avoid redundant auto-deploy/CI.

## v0.2.81 — 2026-11-12 UTC — Sanitized SSH-only family onboarding readiness command
**Added:** Strict operator-invoked, no-network `backend/tools/inspect_family_invitation_readiness.py` wrapper for the existing v0.2.80 read-only private-family audit. Requires exact operator confirmation, an ephemeral nonpersisted approval flag, fixed separate paid-disk database paths and a fail-closed sanitized report. No invitation issuance, user creation, broker request, credential logging or production flag update. The explicit command can run only through an existing authenticated operator SSH session; GitHub merges do not invoke it.
**Accuracy:** The report now distinguishes the separately verified private legacy database from any unperformed real legacy-login or Public-network verification. Database inspection is **not** proof of a real signed-in owner session, external backup custody or a second phone.
**Tests:** Synthetic mock CLI prevents unintended database inspection when approval/gates are absent, suppresses fake secret-bearing exception text, rejects any report implying registration/trading/transfer authorization, and confirms no Flask route or deployment hook. No real secrets or cloud backup content used.
**Pending operator check:** Render production v0.2.80 was confirmed live at `743c7cc1` on the existing Starter service, with a 1 GB persistent disk. Render's connected management API cannot execute this private console inspection; an authorized existing SSH session is required before any invitation-only feature gate changes. No extra service or actual invitation was created. See OPERATOR_FAMILY_READINESS_CLI_V0281.md.

## v0.2.80 — 2026-11-12 UTC — Dormant first private-family invitation readiness preflight
**Added:** An operator-only read-only inspection for the *pre-enrollment* first-owner state, requiring an independent nonpersistent audit opt-in, the existing paid separated private SQLite layout, correctly enrolled sole owner, verified active linked Public account and existing decryptable encrypted credential, and exact discovery-only no-trade/no-monitor flags. All three family invitation/signup flags must still be disabled; no active pending invitation or second registered member is accepted.
**Tests:** Synthetic paired SQLite accounts and encrypted dummy Public connection, absence of source mutation, existing owner session tolerated, all unsafe flag cases, missing link, extra member, pending one-use token, wrong key/ciphertext and file permission/symlink refusal. No network, actual production run, backup export or migration.
**Acceptance:** v0.2.79 owner invitation panel passed PR #105 automated tests and merged to main at `84c9fa8f187bb5c318019fa5eeb96ab903c92d00`. Source merges do not activate real member enrollment. Separate operator backup, two-device acceptance and explicit production flag approval are still mandatory. See FAMILY_FIRST_INVITATION_READINESS_V0280.md.

## v0.2.79 — 2026-11-12 UTC — Owner-only private invitation UI (development)
**Added:** A nonsecret `privateInvitationsAvailable` capability on authenticated owner sessions, conditional invitation panel in the existing Android/browser identity page, and confirmation-based generation of one-hour single-use private member codes. A valid token appears only as a masked RAM/DOM input until the owner deliberately shows or copies it; it is cleared on logout/account switch and never stored in URLs, browser storage or logs by the UI.
**Security:** Member, legacy-login-only, anonymous and disabled-flag sessions cannot access owner issuance. The existing server endpoint continues enforcing owner identity, same-origin, CSRF, single-use token, one-hour TTL, daily issuance and 10-user limits. Production registration remains off and no invitation is generated on deploy.
**Tests:** Synthetic Flask owner/member capability assertions, post-rollback capability denial, and HTML/JS static regressions for hidden owner controls, response validation, no client persistence and unmodified signing workflows. No real keys/users, Public account queries, signed APKs, live orders or transfers.
**Milestones:** v0.2.78 passed GitHub PR #104 CI and merged-main EdgePilot tests; it was squashed into main as `f9ccb329c74fdde7bc2c05a3bba89cbc13d8ca0a`. See FAMILY_INVITATION_UI_V0279.md and FAMILY_INVITE_COEXISTENCE_V0278.md.

## v0.2.78 — 2026-11-12 UTC — Default-off invitation-only owner/legacy coexistence
**Approved direction:** The owner chose carefully gated invite-only private-family account onboarding alongside the still-working original legacy login, rather than immediate legacy-login retirement. This approval is for development and synthetic acceptance, not production member enrollment.
**Added:** An independent default-off `EDGE_FAMILY_INVITE_COEXISTENCE_ENABLED` safety policy in shared persistent tenant storage and the Flask identity runtime. Only the exact discovery-only read-only Public pilot with a separately enrolled Argon2id owner and both explicit invitation + signup flags may enter coexistence mode. Tenant-only retirement, passkeys, monitoring, worker automation, live orders and transfers remain forbidden. A ten-user registration cap now also applies in coexistence.
**Preserved:** Existing owner-only, CSRF-validated, time-limited, single-use and audit-logged invitation issuance; new member role cannot issue invites or inherit the legacy Public key. The original legacy login and separate encrypted tenant/Public storage remain intact. Turning all three invite-related flags off again pauses new registrations without deleting existing member identities.
**Tests:** Disposable paired SQLite + Flask subprocess verifies owner invitation, token redemption, cross-identity/legacy-cookie denial, fake provider account discovery and isolated encrypted Public secrets, order/transfer/portfolio denials, unsafe feature-flag rejection and reversible invitation shutdown with member login retained. Synthetic only, no provider requests or production data.
**Not yet enabled:** No live member enrollment, phone-to-phone acceptance, production two-user backup, live trades, autonomous orders, withdrawals, new hosting or paid services. Requires PR and merged-main GitHub CI before any milestone is accepted. See FAMILY_INVITE_COEXISTENCE_V0278.md.

## v0.2.77 — 2026-11-12 UTC — Public-source CI and artifact hygiene (security development)
**Verified starting point:** On November 12, GitHub reported this repository PUBLIC. PR #102 was merged to main at `8282564b6a13ceae2254a1f6dc3beb6b491ebd1f`; the PR's historical credential-pattern preflight, standard application tests, unsigned Android test APK build and merged-main tests passed. A scanner PASS is heuristic, not an attestation that every secret, Actions artifact or Git history reference has been audited.
**Changed:** The normal Python/Flask CI workflow now scans the current shallow-checkout source tree for recognized credential exposures with the already installed non-disclosing tool. A full-history checkout and scan remain separate and manually dispatchable or triggered on changes to the history-scanning workflow. The unsigned Android PR workflow still compiles all three test variants, but retains a debug APK only for explicit manual dispatch and shortens that artifact retention to three days. Both existing certificate-pinned, manually triggered and main-only signed workflows remain unchanged.
**Tests added:** Standard-library synthetic local Git fixtures check that recognized fake token patterns cause a non-disclosing failure and benign content passes. Static regression tests check read-only CI permissions, normal GitHub-hosted runners, concurrency, path-scoped Android builds, no automatic signed APK workflows and private-material file exclusions.
**Scope:** No real credential is committed; no production database, account, Render service, Public brokerage permissions, trading worker, live order or bank-transfer flag is changed. Public availability is not permission to disclose user data or imply an open-source license. CI acceptance and merges must be independently verified in GitHub. See PUBLIC_REPOSITORY_READINESS.md.

### Merged-main verification checkpoint — 2026-11-12 UTC — v0.2.76
**Verified:** PR #100 for dormant future-family encrypted backup passed GitHub Actions at head `d0ce192f` (run `43219837683`), was squashed and merged to main commit `f5b40a2b5d46d35ceae0d3fe84af7c6ed809d3d1`, and merged-main test run `43220146243` passed. The previous v0.2.75 family-readiness feature was merged at `4505bfe0` and merged-main run `43218457319` passed.
**Still inactive:** No family backup has been generated on Render (production has only one linked owner), no second EdgePilot member/account or physical device has been enrolled, and no new signup, invitations, passkey, portfolio, trading or bank-transfer flags were enabled. The user-verified v0.2.74 linked-owner encrypted archive remains the only confirmed off-service recovery copy. Code merge is not proof of production deployment or restoration.

## v0.2.76 — 2026-11-12 UTC — Dormant authenticated two-to-ten-member recovery archive
**Added:** Distinct no-overwrite, console-engine-only AES-256-GCM private family snapshot format and independently restored RAM-only integrity check. Requires the v0.2.75 default-off private-family readiness audit plus an additional exact operator approval/flag. Takes a consistent SQLite backup while keeping paid-disk databases read-only, strips identity sessions, login-failure state, unused invitation tokens, signup attempts and pending passkey challenges only in the RAM snapshot, verifies member/connection/account isolation and Fernet decryptability without outputting credentials. Existing owner-only archive and original legacy Public account are unmodified.
**Tests added:** Synthetic two-user encrypted snapshots, linked fake Public keys, session/invitation/passkey challenge stripping, archive integrity and SHA-256, source-database nonmutation, one-user and shared-key denial, unsafe permissions, archive overwrite denial, tamper/wrong key refusal, worker/order/invite flag denial. GitHub PR and merged-main tests remain acceptance requirements.
**Not activated:** No real second user, no production family archive, no off-service family recovery, no automatic restore, new paid service, enabled member signup, passkeys, portfolio reads, live trades, transfers or worker. See PRIVATE_FAMILY_ENCRYPTED_RECOVERY_V0276.md.

## v0.2.75 — 2026-11-12 UTC — Dormant private-family recovery readiness
**Added:** Unwired operator-only, read-only synthetic-first multi-member identity and encrypted brokerage backup-readiness audit; precondition for any future full multi-member archive, not a replacement for v0.2.74 owner backup. Validates one active Argon2id owner, identity pairing for up to ten members, intact paired private SQLite schemas, Fernet decryptability of each encrypted Public credential, nonreused API secret across distinct users, and user-owned linked accounts. Reports aggregate counts only; no real broker calls, file mutations, passwords, ciphertext or account identifiers in its output.
**Tests added:** Two synthetic independent users and fake Public credentials, preserved original legacy ciphertext, one-owner incomplete status, shared-key denial, unpaired identity, bad key, tampered ciphertext, unsafe DB permission and prohibited production feature flags. PR CI and merged-main verification remain mandatory.
**Not activated:** No multi-user archive writer or physical second-device acceptance; no member invitations, signup, brokerage portfolio data, new paid services, live trades, autonomous workers or bank transfers. See FAMILY_RECOVERY_READINESS_V0275.md.

### Verified operator recovery checkpoint — 2026-11-12 UTC — v0.2.74 off-service archive verified
**User-reported evidence:** A protected local Android Termux copy of the encrypted linked-owner archive was SHA-256 matched with the original server archive, uploaded to the private Google Drive backup folder, then downloaded again under the original filename. The re-downloaded file matched the independently renamed upload source; both showed `0248ba7bc5af58a8e6883384b6c34e2cb5990d8a939fac292a8cda305ef034ad`. This confirms a byte-identical off-service archive, not that the live paid-disk databases can already be restored automatically.
**Recovery boundaries:** The archive's isolated restore and Fernet decryptability were verified by the operator-only utility at creation. Recovery of the credential ciphertext after disaster still depends on the separately preserved AES archive key and the original Fernet key. No API keys, passwords, broker IDs, recovery keys or sessions were entered in GitHub. The original legacy store and Public credential remain unmigrated; no new paid services, public enrollment, portfolio balances, workers, orders or transfers were enabled.
**Development status:** Existing v0.2.74 code unchanged by this documentation-only checkpoint. The next safe stage is synthetic multi-member recovery/tenant-isolation regression before any additional user is enrolled in production.

## v0.2.74 — 2026-11-12 UTC — Recovery snapshot after verified independent Public connection
**User acceptance:** Physical Android screenshot confirms an encrypted Public connection, successful provider account discovery, and a Linked Public BROKERAGE with ownership verified under Belenos-Owner. The screenshot cannot establish independent second-device/member isolation or permissions for trading; portfolio, monitoring, worker, orders and transfers remain off.
**Added:** Explicitly operator-only, no-runtime-route linked-owner snapshot. Reads consistent source tenant SQLite with one owner and at least one encrypted active Public connection plus linked account; checks Fernet decryptability with the existing server key without logging secrets. In RAM only, removes active login sessions and failed login tracker before AES-256-GCM encryption with the pre-existing separate phone backup key. Publishes 0600 no-overwrite archive under /dev/shm and verifies authenticated restore with foreign-key checks. Must be copied/checksummed off Render and uploaded privately; no source DB mutations.
**Tests:** Synthetic encrypted Public connection and owner with an active session, snapshot stripped sessions and retained linked account, crypto wrong key/tamper, unsafe source, missing owner/link and negative feature flags. Never tests with a real Public API credential. No new paid resources, account migration, trades or transfers. See LINKED_OWNER_RECOVERY_V0274.md.

### Production activation checkpoint — 2026-11-12 UTC — Discovery-only Public connection pilot live
**Verified:** GitHub PR #95 passed, merged into main at `b40874ef6ce1ee9d7282bb3b4faa54a669ae4e4e`, and the merged-main test run `43150624623` passed. On the existing paid Render Starter `edgepilot-private-h9tl` service, merge-only environment updates enabled independent pilot, account-read storage, Public credential vault, Public readonly adapter and `EDGE_TENANT_PUBLIC_DISCOVERY_ONLY=true`. Render deployment `dep-dbqjf4ec6qcc73fhamrg` was confirmed live on the same main commit. The established legacy token login is still supported; background worker, live orders, registration, passkeys, portfolio reads, monitoring and bank transfers remain off.
**Still user-dependent:** An independently entered provider-issued Public personal secret, provider token exchange and verified account discovery/link on Android. No existing legacy key was copied to the tenant. Existing encrypted tenant-owner backup predates new Public connections; plan a fresh authenticated encrypted tenant snapshot after the first connection without exposing the key. The Google Drive upload of the old identity archive was visually confirmed, but cloud re-download checksum has not been independently verified.

## v0.2.73 — 2026-11-12 UTC — Limited Public account discovery pilot
**Added:** Default-off `EDGE_TENANT_PUBLIC_DISCOVERY_ONLY` guard for initial user-approved provider connection and account discovery. Requires explicitly staged tenant read-only flags, identity authentication, tenant-only mode off, no member signup/passkeys/owner invitations or background trading. Hides linked-account portfolio and monitor controls in the browser, and refuses portfolio API requests even if account linking succeeds. Existing API key encryption and real provider account list GET remain per-identity, isolated from the original owner.
**Tests:** New two-identity/two-key fake-network Flask test under production-like flags verifies independent encrypted storage, authorized provider account discovery, verified account linkage, tenant/legacy session separation, cross-owner denial, portfolio 404 and no order/transfer requests. GitHub PR/main CI and Render deploy must pass before feature activation.
**Not enabled by code alone:** Public API keys must be entered by the user in a private HTTPS browser; the provider entitlement and account discovery must be tested on the phone. No new paid services, brokerage migration, live trading, bank transfers or member signup. See PUBLIC_DISCOVERY_ONLY_V0273.md.

## v0.2.72 — 2026-11-12 UTC — Owner HTTPS login accepted; synthetic dual-auth isolation regression
**Verified operator acceptance:** User's physical Android screenshot showed an active HTTPS session under Belenos-Owner with execution disabled. User then confirmed the subsequent sign-out and original legacy dashboard login work properly. Independent brokerage access and second physical device remain untested.
**Added:** Reproducible Flask integration regression using TWO physically separate ephemeral SQLite files, two synthetic tenant identities, and a distinct synthetic legacy login secret under the exact current auth-only production feature flags. Verify independent sessions/logout, CSRF, no legacy API access via identity cookies, no tenant identity access via old cookie, no plaintext credential leakage, and disabled signup/Public/passkeys/worker/order gates. All local synthetic data; zero real broker requests.
**Preserved:** Paid Render backend, original /data/edgepilot.db, separate /data/edgepilot-tenants.db, backup archives, owner token, Public secrets and off-by-default trading/transfers. No additional paid services, account migrations, real member registration or feature activation. See DUAL_LOGIN_ISOLATION_ACCEPTANCE_V0272.md.

### Deployment-only checkpoint — 2026-11-12 UTC — Auth-only owner login enabled on existing Render
**Approved production configuration change:** The operator explicitly approved a limited, reversible independent owner HTTPS login pilot. The Render configuration was merged with existing variables, retaining `EDGE_DB_PATH=/data/edgepilot.db`, enabling `EDGE_TENANT_DB_PATH=/data/edgepilot-tenants.db`, `EDGE_SHARED_TENANT_DB_PREPARE=true`, `EDGE_TENANT_SCHEMA_PREPARE=true`, `EDGE_IDENTITY_AUTH_ENABLED=true`. Original owner legacy HTTP login is retained via `EDGE_PERMANENT_TENANTS_ONLY=false`. The Observe/Paper global worker, order execution and all signup, passkey, Public tenant and read-only brokerage feature gates remain false. Render deployment `dep-dbqhl6ajnfac738nlst0` of unchanged source commit `9381b3f` was confirmed live. No new resources or direct database migrations.
**Not yet independently verified:** Physical Android HTTPS password login, identity session/logout, legacy owner login after rollout, and real account-scoped Public connection. Web-request probes from the assistant's environment were inaccessible; do not equate a live deploy with a completed end-user login. See CONTROLLED_OWNER_HTTPS_LOGIN_V0271.md.

## v0.2.71 — 2026-11-11 — Read-only owner password proof before HTTPS activation
**Added:** Explicitly operator-opted-in Argon2id password verification against the separately bootstrapped first owner. Console tool requires existing private paid-disk identity DB, exactly one owner with password record, disabled web identity/tenant/Public routes, workers and trades. Uses hidden terminal input and returns only sanitized verification booleans; never issues a session, writes a DB row or logs passwords.
**Tests:** Positive and negative passwords, no new sessions/no original ciphertext mutation, missing flags, tenant-only/worker/Public gate negatives, unpaired users and unsafe file mode. 
**Operator state:** New separate owner tenant archive was created and successfully isolated-restored, SHA-256 compared during transfer to Android, and Google Drive screenshot shows the encrypted file uploaded. An independent Drive re-download checksum comparison remains unverified. Real HTTPS login, second device and Public owner connections remain to be tested. See FIRST_OWNER_PASSWORD_PROOF_V0271.md.

## v0.2.70 — 2026-11-11 — First-owner encrypted tenant backup and isolated restore
**Added:** Strictly operator-only AES-256-GCM encrypted first-owner tenant snapshot using an independent phone-held backup key through SSH stdin, private /dev/shm snapshot and published archive, read-only source inspection, exact one active Argon2id owner, verified isolated restored database and returned SHA-256. No legacy data is copied or changed.
**Tests:** Synthetic independent tenant and original encrypted broker store; successful new archive and authenticated restoration, no overwrite, wrong key/tampering, unsafe permissions/symlinks, disabled owner and prohibited live flags. The synthetic backup rehearsal remains barred from production.
**Operator state:** Real tenant owner enrollment has succeeded and the read-only readiness report returned one owner. A real off-service encrypted tenant archive has NOT yet been created; the operator must run the private tool, copy/checksum the temporary archive and upload it. No new paid service, Public network, trading or bank transfer. See PERMANENT_FIRST_OWNER_BACKUP_V0270.md.

## v0.2.69 — 2026-11-11 — Android-safe one-time first-owner bootstrap input
**Changed:** Console bootstrap retains hidden password input but refuses blank, mismatched or invalid-length entries *before* final approval and any database write. The fixed nonsecret authorization phrase uses a visible terminal prompt with exact-match enforcement, and CLI displays only code-authored sanitized refusal reasons.
**Tests:** Synthetic Android empty-input, mismatched/short password, blank approval, valid exact visible approval, no password disclosure and existing-tenant denial. Atomic first-owner provisioning and legacy data isolation remain unchanged.
**Operator state:** Existing paid Render tenant storage was successfully initialized; schema preflight and zero-member owner readiness both passed. First owner creation was attempted but not confirmed. No production identity flags, Public migration, orders or transfers enabled. See FIRST_OWNER_MOBILE_INPUT_V0269.md.

## v0.2.68 — 2026-11-11 — Nonsecret stage-coded permanent tenant initializer diagnostics
**Fixed:** The manual private tenant initializer previously returned one generic failure for every denied staging step. It now emits a fixed, sanitized phase identifier for blocked runtime flags, disk validation, legacy rechecks, staging/schema creation, isolated integrity, no-replace publication, or temporary-file cleanup. No exception text, environment values, file contents or account identifiers are printed.
**Tests:** Synthetic errors carrying sensitive strings in tenant schema, identity schema and exclusive publication; verify exact safe stage codes, no leak, no owner mutation and removal of staging artifacts. Existing security and no-overwrite tests remain intact.
**Limits:** This is diagnostic only, not a bypass or an automatic production retry. Owner backup, live worker pause, owner DB permissions, and independent operator approval remain required; no Public API changes, tenant enrollment, trading, transfers, or new paid resources. See PRIVATE_STORAGE_PHASE_DIAGNOSTICS_V0268.md.

## v0.2.67 — 2026-11-11 — Gated permanent read-only tenant pilot preparation (inactive)
**Changed:** Added independently default-off EDGE_PERMANENT_READONLY_PILOT_ENABLED to permit already-reviewed identity-scoped Public vault/account-read features on the existing separate paid tenant DB after independent owner enrollment and stable Fernet key verification. Individual Public/monitor/watchlist switches still default off; unsafe combinations, worker/order activation, missing owner, open signup during owner coexistence and wrong key are rejected.
**Tests:** Synthetic isolated paid-disk selector and two independent Flask identity sessions storing different synthetic Public credentials without provider network calls; cross-user connection denial, encrypted rows, owner legacy ciphertext preservation, and negative gates.
**Limits:** Code deployment is NOT real pilot activation, real Public API authorization or actual two-device passkey acceptance. No orders, bank transfers, autonomous trading, new hosting or independent owner migration. See PERMANENT_READONLY_PILOT_V0267.md.

## v0.2.66 — 2026-11-11 — Fail-closed permanent tenant-only owner lockout guard
**Fixed:** Tenant-only legacy API retirement now refuses startup unless the separate existing private tenant SQLite DB has integrity, correctly isolated schema, one active owner and a corresponding Argon2id identity; duplicate/disabled/unpaired owners or members fail closed. The original owner's current single-user mode is unchanged.
**Tests:** Synthetic missing/empty tenant file, broken/duplicated owner, disabled owner, unpaired members, file permissions/symlinks, ciphertext nonmutation, plus updated existing permanent HTTP invitation and passkey tests to seed a legitimate independent owner before tenant-only import. Verify GitHub PR/merged-main CI before release.
**Limits:** Does not run owner bootstrap or prove login, passkeys, provider authorization, actual two-device isolation or account migration. No tenant-only flags activated, live trades, bank transfers or paid resources. See PERMANENT_TENANT_OWNER_LOCKOUT_GUARD_V0266.md.

## v0.2.65 — 2026-11-11 — Read-only first-owner readiness audit (dormant)
**Added:** Private, gated, console-only inspection for an existing isolated tenant SQLite database before and after manual first-owner enrollment. Checks file permissions, distinct inode, known schemas, integrity, owner role/identity pairing, and duplicate or partial records, without modifying owner or tenant data. Reports sanitized next operator stage.
**Tests:** Synthetic empty and owner-enrolled tenant readiness, independent member counts, duplicate owners, orphaned identities, unsafe feature flags/permissions, and unchanged legacy ciphertext. GitHub PR and merged-main tests required.
**Limits:** Readiness code does not execute on Render deployment, prove physical login/passkey, permit Public keys, migrate legacy data, activate multiuser routing, create paid services, or authorize live trading and transfers. See PERMANENT_OWNER_READINESS_V0265.md.

## v0.2.64 — 2026-11-11 — Dormant read-only owner Fernet key recovery proof
**Added:** Private, gated console-only verification of an independently entered EDGE_CREDENTIAL_KEY against the running server key and any saved encrypted Public credential. The owner SQLite database is opened read-only; authenticated Fernet decryption occurs only in memory and no secrets are logged, exported or returned.
**Tests:** Synthetic good and wrong keys, missing/corrupt encrypted credentials, tombstones, unsafe flags, approval mismatch, private-file and symlink protections, and owner-file byte nonmutation. Verify PR and merged-main GitHub tests before release.
**Limits:** The code itself cannot prove offsite custody, real Public access, two-device ownership, owner migration, or production cutover. No activation, trading, transfers or added paid services. See OWNER_VAULT_RECOVERY_PROOF_V0264.md.

## v0.2.63 — 2026-11-11 — Dormant console-only empty private tenant DB initializer
**Added:** A protected, one-shot manual initializer for the existing paid /data disk: validates legacy owner DB read-only and file permissions; creates an empty, private tenant schema in a same-disk staging file; verifies integrity and zero users; publishes atomically without overwriting any existing destination. No owner records, broker secrets, orders or balances are copied, and no paid services created.
**Tests:** Synthetic owner-ciphertext non-mutation, tenant schema and preflight compatibility, fail-closed active flags, wrong approvals, existing symlink/hardlink/destination, unsafe owner file, staged schema failure and exclusive-publication race. GitHub PR and merged-main CI required before considering release verified.
**Limits:** Manual action has not run on paid Render. Off-service backup, restore, stable credential key and first-owner recovery require independent operator verification; no users, production identity/public APIs, passkeys, orders, transfers or new paid infrastructure activated. See PRIVATE_TENANT_STORAGE_INIT_V0263.md.

## v0.2.62 — 2026-11-11 — Offline read-only permanent database preflight (inactive)
**Added:** Gated private-console inspection of existing paid Render disk storage for separate legacy owner and tenant SQLite files, path and permission protections, schema segregation and integrity. No broker keys are read or copied, no HTTP endpoint or scheduled process, and no extra paid infrastructure.
**Tests:** Synthetic owner/tenant integrity and non-mutation plus denial of worker/order flags, unexpected tenant credentials, permissions, missing files and symlinks. Validate exact PR and merged-main CI.
**Limits:** Backup/restore and operator-controlled migration are NOT proved by this tool; output always states production activation unauthorized. No production feature flags, live trades, bank transfers, owner migration or tenant Public APIs enabled. See PERMANENT_CUTOVER_PREFLIGHT_V0262.md.

## v0.2.61 — 2026-11-11 — Optional permanent private ten-member owner invitations
**Added:** A default-off `EDGE_PERMANENT_OWNER_INVITES_ENABLED` permission for first-owner sessions to issue one-hour, one-use, nonprivileged new-member invitations on the permanent separated tenant database. Requires exact same-origin POST, trusted EdgePilot owner session and CSRF; revalidates role and session under an atomic SQLite write lock. No user ID, account, or role is accepted from the client.
**Isolation:** Hard ten-member ceiling includes the initial owner and active invitations, with registration enforcing the same ten-member maximum atomically. Owner invitation issuance is limited to nine per 24 hours; SHA-256 invite digests and append-only redacted audit history protect records, and concurrent issuers cannot overbook seats.
**Tests:** Unit and real Flask HTTP checks of owner/member separation, legacy owner ciphertext preservation, identity CSRF, global legacy route refusal, cap, audit immutability and invalid sessions. PR and merged-main CI to verify.
**Limitations:** Flag not activated in paid Render, no real invites created, no Public account authorization, owner historical data migration, live worker, order, bank transfer or additional paid resource. See PERMANENT_PRIVATE_INVITATIONS_V0261.md.

## v0.2.60 — 2026-11-11 — Console-only first permanent owner identity (unactivated)
**Added:** One-use, disabled-by-default, interactive terminal bootstrap for an initial independent EdgePilot **owner-role** tenant identity. Requires pre-existing isolated private tenant database on the existing paid disk, independently enabled identity schema, a single-command opt-in and an operator-entered approval phrase. Atomic SQLite transaction writes a user, Argon2id password identity and nonsecret audit; refuses existing tenant users, concurrent attempts, missing schema, untrusted paths/permissions, staging, enabled worker/orders, and active tenant Public services.
**Preserved:** The legacy owner's settings, encrypted Public credential, broker history, login token and recovery data remain unchanged in the separate legacy file; no existing legacy account is assigned to this owner automatically.
**Tests:** Synthetic database and concurrent initialization tests; validate private-file constraints, no original-owner migration and independent login. PR and merged-main test workflows are required to claim verified release.
**Limits:** No Render environment setting, SSH command, owner identity, Public connection, order, transfer or paid service is created by merging. A verified fresh encrypted off-service backup and restore rehearsal, operator terminal, and independent real-world acceptance are prerequisites to any actual production bootstrap. See FIRST_PERMANENT_OWNER_BOOTSTRAP_V0260.md.

## v0.2.59 — 2026-11-11 — Dormant tenant-only retirement and verified Android passkey-origin policy
**Added:** New explicit `EDGE_PERMANENT_TENANTS_ONLY` switch that refuses every legacy owner `/api/*` endpoint and redirects the homepage to the independent member account screen, only with the prepared separate paid tenant DB, verified identity enablement, disabled legacy worker and disabled broker orders. Keeps `/healthz` available. This provides a controlled retirement gate rather than silently mixing old owner and new member privileges.
**Added:** An independent default-off `EDGE_PERMANENT_ANDROID_PASSKEY_ORIGIN_ENABLED` option that permits the existing cryptographic WebAuthn validator to accept only the previously pinned production Android signed-app origin in addition to the exact HTTPS RP. Requires tenant-only routing, independently enabled passkeys, exact owner domain/origin and the verified public signing fingerprint. Staging and unknown packages/origins remain denied.
**Tests:** New startup/route simulation preserves a synthetic owner ciphertext, proves tenant DB separation, legacy API denial, exact Android-origin binding, and negative configuration cases. Existing production behavior is unchanged with default flags. PR/main GitHub CI must pass before release.
**Limitations:** No flags are activated in Render; no owner migration, real multi-device authentication, live tenant brokerage, worker, trading or transfers. No paid resources added. See PERMANENT_TENANT_ONLY_RUNBOOK_V0259.md.

## v0.2.58 — 2026-11-11 — Reuse paid Render backend: isolated tenant storage preparation
**Architecture:** Existing paid Render Starter `edgepilot-private-h9tl` and its 1 GB persistent `/data` disk are now the approved future permanent shared backend. No additional paid service/disk/database is required; the separate Free passkey staging service remains disposable. This supersedes the v0.2.57 paid-staging proposal.
**Changed:** Revised the unfinished v0.2.58 feature branch into a fail-closed, opt-in *separate tenant database* under `/data/edgepilot-tenants.db`, without moving or modifying the owner's `/data/edgepilot.db` data/credentials. Integrated the selection into every independently authenticated tenant identity, passkey, Public vault, account, watchlist, session and monitoring-preview store. New tenant file is private (0600; restrictive process umask) and existing-file schema/permissions are verified; hard links, symlinks, missing legacy file, unexpected paths, enabled global workers, Public tenant reads/vault, live-order gates, and staging reuse are rejected.
**Tests:** Added v0.2.58 safety and separate-file tests including a real local Flask import with synthetic owner credential retention and tenant identity separation. PR and merged-main GitHub CI still require verification before claiming completion.
**Deployment limitations:** Source code does not automatically activate split storage or tenant logins on Render. Future cutover needs verified backup/recovery, existing-service environment changes, worker shutdown, paid-disk restart validation and two real-device isolated accounts. Owner credential and history migration is not performed. Orders, bank transfers, real tenant Public access and paid resource additions remain disabled. See [SHARED_PAID_BACKEND_CUTOVER_V0258.md](SHARED_PAID_BACKEND_CUTOVER_V0258.md).

## v0.2.57 — 2026-11-11 — Physical passkey acceptance checkpoint and durable staging decision
**Verified by user:** After v0.2.56, synthetic Android Test1 showed no passkey and “Set up biometric login,” then changed to “✓ Passkey login enabled — 1 passkey registered” after successful enrollment. The owner then reported **“Works”** after the instructed sign-out and passwordless passkey sign-in test. This is accepted as user-reported one-phone Test1 passkey roundtrip; it does not establish a second physical device, recovery after restart, real Public connections or live brokerage safety.
**Issue:** Free Render staging stores its isolated SQLite database under ephemeral `/tmp`; a deployment already erased disposable test users once. Durable staging is a distinct cost and architecture decision.
**Prepared (not deployed):** A decision runbook evaluates upgrading only staging to the lowest Render paid web plan plus isolated 1 GB persistent disk (currently estimated **$7/month + $0.25/month**, plus taxes/possible overages), versus temporary Free Postgres that expires after 30 days, versus a larger managed-database migration. It includes explicit authorization, safe staging-only mount, DB path, security and recovery test steps. No new paid service, disk, external database, credentials or trading permissions were created.
**Next acceptance gates:** Owner cost approval before any paid change; persistent test DB survives restart/deploy; two physically separate Android users with independent sign-in, session ownership and eventually separate provider-authorized read-only Public accounts. See `STAGING_PERSISTENCE_DECISION_V0257.md`.

## v0.2.56 — 2026-11-11 — Account-aware biometric/passkey status and secure management
**Added:** The authenticated EdgePilot account screen now reads each signed-in member's actual active passkey count before deciding which controls to show: “Set up biometric login” when none are enrolled, or a checkmarked “Passkey login enabled” state and current count when active. A dedicated Account Security panel lists only the member's passkeys with registration timestamps (not guessed device names), provides “Add another passkey” up to the existing maximum of 12, and offers per-passkey revocation with an explicit confirmation.
**Security:** The existing owner-scoped revoke endpoint revokes the selected credential and **all identity sessions of that same member**, requiring sign-in again; other users are unaffected. The UI explains that server revocation does not erase a saved credential on the device. Anonymous or other-user listing/removal, invalid CSRF and cross-origin requests remain refused. The new listing returns only credential identifiers and minimal nonsecret metadata, no public-key bytes, secrets, biometrics, or device fingerprints. All state changes remain protected by the existing HTTPS/session/CSRF controls. No trading or bank transfer flags were changed.
**Validation:** Automated Flask tests cover empty/enabled/multiple-passkey states, two-user listing isolation, own revocation and session effects, CSRF/origin guards, plus static UI safety. Production and staging rollout, user-visible screenshot verification and two-physical-device credential acceptance are separate from CI. Existing Android staging APK needs no reinstallation; the page is served from the backend. Render Free's disposable SQLite test identities can be lost during deploy or idle restart.
 
## v0.2.55 — 2026-11-11 — Android signed-app passkey origin verification for isolated staging
**Changed:** When `EDGE_ISOLATED_STAGING=true` passes the strict startup isolation guard, server-side WebAuthn registration **and** authentication can verify against exactly two explicit origins: the already pinned HTTPS relying-party origin, or the Android native origin `android:apk-key-hash:<base64url(SHA-256 signing certificate)>` derived solely from the previously verified public certificate digest. The native origin is never accepted from a request header, arbitrary client input, supplied credential, or unapproved certificate. In production and other non-staging contexts, only the existing HTTPS origin remains accepted.
**Reason:** On a physical Android staging installation, the owner successfully registered and signed in as the first synthetic user, but tapping “Add biometric passkey” returned “Passkey verification failed.” The app reached server verification, and Google documents a different Android app WebAuthn origin, making the origin mismatch a **likely root cause**; this remains to be confirmed by retesting on that phone.
**Tests:** New real-cryptography synthetic tests cover signed native registration and passkey login, unchanged HTTPS flow, rejected malicious/unowned origins, bad challenges, strict public-certificate format and the default website-only verifier. No biometric data, passwords, Public keys, broker orders, fund movements, storage durability or production permissions are added. Re-deploying **only isolated staging** is required after green PR/main tests and will likely erase the disposable synthetic Test 1 account and its invitations.

### Verification update for v0.2.54 — November 11, 2026
The **new** manual staging workflow run #43013142566 on corrected main commit
`1a3c6a2ba0bfe3390ed8c23d4a9a416d8457fe58` completed successfully.
Host validation, Android staging assembly, independent `apksigner`
certificate pinning, APK package/version check and private artifact upload
all passed. Artifact `EdgePilot-v0.19.17-isolated-staging-signed-test`
(ID 13850459385) contains an actual installable APK, not only an
unsigned debug build. A separate post-download check confirmed the
Android v2 signing certificate, the distinct app package
`com.edgepilot.mobile.staging`, version `0.19.17-staging`,
and embedded HTTPS staging host; local APK SHA-256 was
`5f1b64ad8c584afb93c72f6c9450567c5dc4a3f853b4aa5651cf47cb05de471a`.
**Pending:** first physical-device installation, Android system passkeys,
two user invitations, account isolation and real Public-account readiness.
No Render configuration, live trading, payments or production app changed
by verifying this APK. Earlier failed run #43011557930 remains a
historical failed attempt and must not be confused with success.

## v0.2.54 — 2026-11-11 — Staging signed APK input normalization
**Fixed:** The first staging signed Android workflow run #43011557930 failed safely before compiling because the supplied valid host had a trailing space. The manual-only workflow now strips **only leading and trailing whitespace**, strictly validates the canonical owned staging hostname against the existing allowlist, and passes that same checked hostname to Gradle. Invalid URLs, external domains, interior spaces, production hostname and input injection are still rejected. Added executable tests of the actual Bash validation block, including malicious inputs.
**Test status:** PR and merged-main CI required; the failed workflow produced no signed APK. No new APK, Android installation, Render deployment, trading privilege or paid resource was created by this fix. A **new** manual staging workflow dispatch on updated `main` is required; rerunning the failed old commit cannot pick up this fix.

## v0.2.53 — 2026-11-10 — Staging-first account entry and two-member operator bootstrap
**Added:** The isolated staging backend redirects its homepage to the separate EdgePilot account screen, while the production owner dashboard is unchanged. A separate opt-in, same-origin test operator page and POST-only API can issue at most two one-use 60-minute member invitations using an independently supplied 256-bit key, stored only as a SHA-256 digest in staging Render environment. Validation covers isolation, origin/host, brute-force rate limits, concurrency cap, no client-side secret storage and production-mode refusal.
**Still pending:** Live staging deployment of this commit, operator digest configuration, manual signing/installing the staging APK, independent live HTTPS/assetlinks probing and actual two-device biometric/passkey acceptance. No Public API access, orders, payments or other production operations are enabled. See STAGING_OPERATOR_INVITATIONS_RUNBOOK.md.

## v0.2.52 — 2026-11-10 — First isolated Free Render staging service verified live
**Deployed:** A separate EdgePilot staging web service, `edgepilot-passkey-staging`, was created in the owner's Render workspace on the **Free** compute plan (Ohio, no auto-deploy, no disk), distinct from the existing untouched owner service. Render reported successful build and `live` deployment `dep-dbpupjajnfac73ehv2og`; logs showed normal Gunicorn startup. The genuine **public** Android signing certificate SHA-256 was independently extracted from the previously signed APK and configured only for staging's Android package association.
**Still required:** Custom Squarespace DNS record and Render TLS verification for `staging-edgepilot.belenoscreations.biz`, manual signing of the separate staging APK, secure invitation issuance on a Free instance without shell access, real two-device biometric/passkey tests and independent Public accounts behind a durable-data and provider authorization gate. No paid resource, production credentials, broker actions or banking changes were made. Existing usage-based overage exposure remains possible. See STAGING_RENDER_LIVE_CHECKPOINT.md.

## v0.2.51 — 2026-11-10 — Cost-gated isolated staging preparation, no hosting activation
**Added:** Manual-only Render service proposal for a distinct EdgePilot staging host and Android package, using an intentionally invalid public-certificate placeholder and ephemeral isolated SQLite database. Automated lint refuses owner credentials, production host/package/DB reuse, paid-plan substitution, auto-deploy, enabled broker/worker/trading controls and unexpected configuration fields.
**Cost and device gate:** Free compute can still incur shared bandwidth/build overages and loses local data after idle spin-down/redeploy. Actual DNS/TLS, genuine APK signing certificate, Render billing spend controls, hosting charges, invitation provisioning and physical two-device passkeys require separate verification and any extra-cost approval before service creation. No Render resources, production flags, APK or payment changed. See STAGING_RENDER_COST_APPROVAL_RUNBOOK.md.

## v0.2.50 — 2026-11-10 — Conservative simulated per-member AI overage attribution
**Fixed:** Dormant BYOK simulated reconciliation now refuses to finalize over-preflight measured usage as an ordinary cheap completion. It preserves the larger measured microUSD charge as an uncertain attributed amount and counts it against that member's budget, preventing subsequent simulated admissions from silently undercounting cost. Unknown actual usage still conservatively holds the reservation; double settlement and cross-user use remain denied.
**Tests/limitations:** Synthetic overage, ordinary settlement, unknown cost, cross-user protection and revoked key history tested. In-app limits do not guarantee external provider billing caps. No real provider HTTP, managed payments, trading or production gates activated. See TENANT_AI_OVERAGE_RECONCILIATION_RUNBOOK.md.

## v0.2.49 — 2026-11-10 — Dormant tenant tier intent separated from commercial grants
**Added:** Independently authenticated per-member requested Free/Plus/Pro/Custom tier concept persistence, deliberately separate from actual grant, provider API budgets, permitted market-data rights and user-funded BYOK. Ten synthetic members have isolated preferences; session/CSRF/revocation checks occur within a single SQLite transaction.
**Not activated:** All effective tiers remain Free, all premium grants fail closed and no payments, subscriptions, managed AI credits, commercial distribution, brokerage activity or production environment flags are enabled. Tier names are concepts without approved pricing or benefits. See TENANT_TIER_INTENT_RUNBOOK.md.

## v0.2.48 — 2026-11-10 — Offline paired forward research and optional AI quality/cost audit
**Added:** Read-only matched forward binary-outcome evaluator comparing zero-paid-AI baseline and independently validated AI-assisted forecast Brier scores against the same externally verified settlements. Enforces chronological training/issuance/settlement, known attributable AI microUSD costs, identical outcome definition/source, no duplicate events and minimum descriptive evidence gates.
**Limits:** Descriptive calibration comparisons do not prove AI causes better research, profit, net after-fee edge or live execution safety. Pure offline synthetic tests only; no provider requests, client routes, broker actions, payments or distribution activated. See PAIRED_RESEARCH_AUDIT_RUNBOOK.md.

## v0.2.47 — 2026-11-10 — Quota-aware offline research sampling proposal
**Added:** Read-only provider-neutral research proposal engine. Applies explicitly verified market-data analysis, coverage, centralized cache/redistribution rights or isolated per-member fetch rights, time-bounded measured provider quotas, adaptive sample freshness, market/session/backoff status, 15-minute contract expiry and settlement assertions. Centralized permitted public features can be planned once for ten users; per-member nonredistributable proposals are separate and round-robin to respect individual quotas.
**Safety:** Proposals alone never schedule/call providers, use credentials, spend AI tokens, execute orders, grant subscriptions, accept untrusted user quota claims or transfer funds. Tests cover unknown/unverified rights, quotas, out-of-order data, blocked markets, privacy fields, false entitlements, prediction expiry and ten-user isolation. See ADAPTIVE_RESEARCH_PLANNER_RUNBOOK.md.

## v0.2.46 — 2026-11-10 — Dormant licensed shared research feature cache
**Added:** Provider-neutral, explicit-rights licensed/non-personal derived spread feature cache. Only verified analysis/cache/redistribution/coverage assertions permit shared reuse; current rights are rechecked, malformed/stale/future/crossed quotes fail closed, and cache entries expire with market-data staleness limits. Ten synthetic independent members read one eligible public feature using separate session, CSRF, Public account ownership and per-account watchlist checks.
**Security and limitations:** No raw personal market/brokerage data, keys or budget data are cached; no HTTP routes, model calls, provider requests, scanning, workers, market data contract approvals, order/execution or financial transfers activated. Crypto and prediction tenant previews remain disallowed pending verifiable user entitlements. See SHARED_RESEARCH_CACHE_RUNBOOK.md.

## v0.2.45 — 2026-11-10 — Dormant ten-member BYOK vault and isolated AI budgets
**Added:** Independently encrypted OpenAI BYOK key storage tied to server-verified EdgePilot identity (not legacy owner token), private member analysis depth and per-member monthly microUSD budget, with CSRF/session revalidation inside atomic SQLite writes. Ten independent synthetic users exercise encrypted key ownership, ten concurrent independent admissions, rate/model controls, cross-owner settlement denial and revocation/rotation.
**Security:** No member or Android caller can retrieve plaintext provider keys from responses. New secrets use a distinct dedicated AI encryption key, never the owner's provider key or Public credential. Member budget must be satisfied before simulated reservation, and old uncertain holds are retained. No real HTTP provider requests.
**Not activated:** No production account/UI routes or paid key consumption. BYOK configuration API and real model execution require further controlled testing. Managed credits/subscriptions remain rejected and disabled, no payment integration, brokerage order, funds transfer or Render flag change. See TENANT_AI_BYOK_BUDGET_RUNBOOK.md.

## v0.2.44 — 2026-11-10 — Optional AI precise local cost controls
**Changed:** Replaced legacy fixed-$0.20 owner AI reservations with model-aware (verified Standard text rates) max-output and serialized-input conservative preflight holds in integer microUSD. Successful provider usage reconciles to token-cost estimates, pending/unknown cost holds stay reserved, and concurrency is serialized with SQLite. Unverified/expired models and price data fail closed before provider HTTP.
**Added:** Local budget remaining, measured token-cost estimate for completed responses, pending/uncertain count, blocked-request counts/reasons and price review date in the existing AI status/dashboard. Migrates existing ai_runs non-destructively; historical fixed holds are still charged. Low-cost allowed model default, explicit $0/$2–$5/$10–$20/custom budget guidance.
**Risk:** This is not the provider's invoice or guaranteed provider billing cap. Standard text rate snapshots checked November 10, 2026 expire for review December 10, 2026. Separate tenant BYOK/managed allowances still disabled/not implemented. No automatically triggered AI calls, orders, transfers, pricing purchase or commercial billing enabled. See AI_COST_ACCOUNTING_RUNBOOK.md and new negative-path tests.

## v0.2.43 — 2026-11-10 — Free-first provider-neutral research
**Added:** Immutable provider-neutral market observations with explicit UTC provenance, staleness, verified coverage and separate analysis/cache/redistribution rights. Strict stock/ETF/crypto/prediction quote validation, non-executable bid/ask/midpoint research, free chronological momentum/dispersion baseline, and conservative prediction YES payoff scenarios including explicit fees, settlement, expiry and depth.
**Safety:** Fail closed on missing or unverified data/permissions, stale/future quotes, crossed books, future bars, invalid settlement details, depth shortfall, incomplete costs and probabilities lacking claimed held-out evidence. Such evidence is not independently validated by this model; no guaranteed profit, price fill or execution is inferred.
**Not activated:** No new provider, scanner, background job, AI cost, tenant key, live-trading/transfer permission or Render/Android change. See FREE_FIRST_RESEARCH_RUNBOOK.md and new tests.

## v0.2.42 — 2026-11-10 — Side-by-side staging APK and fail-closed isolated website association
**Added:** Independent Android staging build type with application ID `com.edgepilot.mobile.staging`, visible `EdgePilot Staging` label and compile-time pinned owner-controlled test host. Existing release/debug package ID, host, artifact and manual production signing workflow are preserved. A separate workflow supports manual staging-only certificate-pinned signing after an owner-controlled staging host exists; ordinary PR CI only compiles its unsigned variant.
**Security:** A pre-database startup gate and the Digital Asset Links backend require explicit isolated-staging identity and package settings and rejects the owner production RP/host, /data production database path, nonempty legacy owner or Public secrets, enabled workers/live orders or active tenant vault/read-only integration. Default production response remains unchanged. Fail-closed regression tests cover unsafe configurations and independent APK paths.
**Not activated:** No staging Render service, subdomain, physical staging install, browser credential association or biometric login is proven. New hosting/domain creation is an independent operational decision. No real trades or transfers enabled; no migration or change to the owner's working APK. See ANDROID_ISOLATED_STAGING_RUNBOOK.md.

## v0.2.41 — 2026-11-10 — Real ES256 WebAuthn verification in isolated two-user HTTP tests
**Added:** Separate offline acceptance harness generates ephemeral P-256 authenticator keys, valid CBOR none-attestation, COSE ES256 public keys, genuine signed authenticator assertions and correct RP/challenge/user verification, all through the real gated Flask HTTP endpoints with two independent synthetic users and cookie jars.
**Security:** Production py_webauthn cryptographic verifier is not mocked. Negative cases include forged origin, absent UV, tampered assertion signature, foreign user handle, single-use challenge replay, signing-counter rollback, cross-account revocation and revoked credential denial. Test HTTP transport is blocked from real network access. Identity-only cookies cannot access legacy brokerage endpoints.
**Limits:** No native Android biometric hardware or OS association is asserted, no real Public accounts are used, and production tenant/passkey features, orders and transfers remain disabled. See WEBAUTHN_REAL_CRYPTO_ACCEPTANCE_RUNBOOK.md.

## Operational verification — 2026-11-10 — Android website association JSON is served correctly
**Verified by owner:** After the certificate-only Render deployment, refreshing the real Android Chrome URL `https://edgepilot.belenoscreations.biz/.well-known/assetlinks.json` returned a JSON array containing the app package `com.edgepilot.mobile`, relation `delegate_permission/common.get_login_creds`, namespace `android_app`, and the previously verified public signing certificate SHA-256. This replaces the prior intentional 404 response.
**Boundary:** HTTP association content is visible on one phone, but Android OS verification, Credential Manager passkey creation/authentication, separate user enrollment and actual two-device/two-account acceptance remain untested. No brokerage/identity feature flags were enabled by this observation.

## Operational Android website association configuration — 2026-11-10
**Observed:** Owner's first real-phone HTTPS check returned `{"error":"Not found"}` from EdgePilot's intended fail-closed Digital Asset Links route.
**Configured:** Extracted and cross-checked the public signing certificate in both v2 and v3 APK signing blocks of the privately verified APK. Updated only Render's `EDGE_ANDROID_CERT_SHA256` variable through a merge operation; deployment `dep-dbppig56e07s73b34d1g` reported `live`.
**Open verification:** Fresh public `/.well-known/assetlinks.json` HTTP response on the real domain, Android app-to-site association and passkey biometric sign-in are not yet verified. Separate identity and Public credentials remain default-disabled; no real trading or transfer permissions changed. No private certificates, tokens or passwords were exposed.

## Owner-reported Android installation smoke test — 2026-11-10
**Verified by owner:** The permanent-signing test APK from GitHub workflow #42888113943 (attempt 2) was downloaded to the owner's Android phone, installed after checking recovery of the existing EdgePilot owner token, and the user reported a successful login to the legacy EdgePilot dashboard.
**Evidence boundary:** This is user-reported one-device installation/login, not a device-level signing-certificate measurement, Android Digital Asset Links verification, WebAuthn registration/authentication, new per-user EdgePilot login, or independent two-device brokerage acceptance. The signed-build CI artifact has already been validated independently. No real broker orders, transfers, auth flags or production secrets changed.
**Next gate:** Independently validate the installed signer vs. the backend's HTTPS Digital Asset Links response, then exercise separate tenant WebAuthn in a controlled test deployment without enabling live trading.

## Operational signing checkpoint — 2026-11-10 — First permanent-certificate private Android test APK verified
**Completed:** The repository owner's own JKS signing key was generated, checked, encrypted into a verified offline backup and copied to cloud backup storage. The five signing secrets were configured privately. [Run #42888113943, attempt 2](https://github.com/BelenosCreations/edgepilot-personal/actions/runs/42888113943) passed Android release assembly, signing, `apksigner` certificate verification, expected SHA-256 pinning, package/version checks and private artifact upload. The private `EdgePilot-v0.19.17-private-stable-signed-test` artifact expires November 17, 2026.
**Safety:** Attempt 1 correctly failed closed on a mismatched expected certificate; the owner recalculated the expected SHA-256 from the existing keystore, without rotating or replacing the signing key. No signing passwords or private keystore bytes were committed. Existing installed debug APK and production backend remained unchanged.
**Still required:** Digital Asset Links association with that actual installed certificate, installation/biometric testing on two phones, real per-user Public read-only validation, and production recovery acceptance. This is an operational signing checkpoint, not a backend version bump or proof of multi-user/biometric completion.

## v0.2.40 — 2026-11-10 — Integrated synthetic two-user account lifecycle acceptance
**Added:** Full two-user HTTP/Flask acceptance rehearsal using independent cookie jars and one shared backend. Tests cover one-use invite enrollment, no automatic signup session, secure login/CSRF, passkey registration options, separately encrypted fake Public connections, deny-by-default fake brokerage account discovery/verification, read-only portfolios, owner-specific inactive watchlists and account monitors, session revocation and legacy owner endpoint isolation.
**Security:** Fake Public transport accepts only allowlisted authentication, account listing and portfolio endpoints; it refuses unknown tokens, orders, transfers and unsupported requests. Both users' account IDs, portfolios and watchlists remain isolated. No live Public access is exercised.
**Tests:** New `backend/tests/test_two_device_synthetic_acceptance_v0240.py` runs through the real gated HTTP routes with synthetic data, including cross-owner denial, missing/foreign CSRF, cross-origin mutations and separate device sessions.
**Limitations:** Still not a signed Android/biometric device test, authorization for real multi-user Public credentials, production-ready worker separation or recovered production backups. Provider and live trading flags are not enabled. See TWO_DEVICE_SYNTHETIC_ACCEPTANCE_RUNBOOK.md.

## v0.2.39 — 2026-11-10 — Synthetic encrypted two-user backup and restore rehearsal
**Added:** Separate offline `tenant_backup_rehearsal` module that snapshots detached synthetic SQLite tenant fixtures to verified `/dev/shm`, checks schema/integrity/foreign keys and inactive runtime, and encrypts an authenticated test archive using a caller-held Fernet backup key distinct from the Public credential-vault key. Restore is exclusive to a new mode-0600 tmpfs path, never overwrites an existing database, and purges restored sessions, passkey challenges, invitations and worker leases. Every restored Public connection, linked account and passkey credential is quarantined; an old backup cannot reauthorize a previously revoked broker key or authenticator.
**Safety:** No Flask routes or worker imports; production database locations, active runtime settings, stale worker leases, wrong archive keys, tampering, malformed images, oversized fixtures and non-tmpfs destinations fail closed. No user secret or plaintext production database is uploaded to GitHub or written to a regular-disk temporary location.
**Tests:** Synthetic two-user encrypted fake Public credentials, per-owner watchlists and restored sessions, identity isolation after restore, key mismatch, archive tampering, path restrictions and failure cleanup. PR/post-merge CI required.
**Limitations:** Not an operational Render backup, offsite retention or disaster-recovery procedure. Real vault-key recovery, signed Android app, account recovery and two-device real Public acceptance remain unverified. See TENANT_BACKUP_REHEARSAL_RUNBOOK.md.

## v0.2.38 — 2026-11-10 — Manual certificate-pinned Android test APK signing (not activated)
**Added:** Independent GitHub Actions workflow for manually signing an otherwise unsigned Android release APK using an operator-provisioned long-lived JKS key. The signing certificate's SHA-256 fingerprint must match a pinned expected value before a private, short-retention signed APK may be uploaded.
**Security:** Manual main-branch operation only; workflow cannot access signing material from a PR or push. Keystore and password values are supplied as GitHub secrets, never committed or passed as literal CLI passwords. Build validates package identifier, Android version, SDK signature, signer count and fingerprint. Missing keys/mismatch fail closed. Existing debug APK and Android UI behavior are unchanged; no production auth flags, real brokerage calls, trading or transfers are enabled.
**Tests:** Added isolated signer-parser and workflow-security tests, mandatory signing-material ignore patterns and documentation of the external provisioning/device verification steps.
**Limitations:** No stable keystore or GitHub signing secrets have been provisioned, and no signed private APK, Digital Asset Links association or two-device biometric login has been verified. The new manual workflow has not been executed with private signing inputs. See ANDROID_PRIVATE_SIGNING_RUNBOOK.md.

## v0.2.37 — 2026-11-10 — Individually scoped device session controls (opt-in)
**Added:** Default-off GET /api/identity/sessions and DELETE /api/identity/sessions/<session_id> for listing the member's active time-limited identity sessions and selectively signing out *other* sessions. The account screen shows active timestamps and a protected current-session indicator.
**Security:** A verified identity cookie and CSRF are rechecked under serialized database transactions; only domain-separated opaque non-bearer session labels are returned. Cross-owner, self-targeted, expired or forged sessions are denied without touching unrelated users. Session revocation records an immutable, secret-free audit; no device fingerprints/IPs, bearer tokens, CSRF, passkeys or Public credentials are revealed. No worker, trade or transfer activation.
**Testing:** Added two-user/two-device synthetic HTTP and unit regressions, simultaneous revocation, session expiry, cross-owner IDs, origin/CSRF checks, immutable audit, disabled-default registration and UI stale-response safety.
**Limitations:** No real-device identity verification, forgotten-password recovery, stable Android signing, tenant workers or two-live-Public-account acceptance. Feature remains off by default. See TENANT_SESSION_CONTROLS_RUNBOOK.md.

## v0.2.36 — 2026-11-10 — Individual account password security (opt-in)
**Added:** Separate account-security form and default-off POST /api/identity/password/change for a signed-in EdgePilot member to change their password by proving the existing password.
**Security:** The exact user is derived solely from their verified identity cookie, session credential version and CSRF under a serialized SQLite write transaction. Argon2id password change increments credential version and revokes *all* that member's device sessions, leaving other users' sessions, passkeys and encrypted Public credentials unchanged. Per-user failed attempts are limited (5 per 15 minutes), and successful changes are appended to immutable, secret-free security events. The current cookie is expired; passwords are never echoed or stored in browser state.
**Testing:** Synthetic two-user HTTP and unit cases cover CSRF, cross-origin/overposting, account disable, current-password proof, concurrent changes, rate limits, all-device session revocation, wrong-password failures, immutable event logging and default-off schema behavior.
**Limitations:** This is NOT forgotten-password recovery or passkey-only account reset. No email/SMS verification, real Android biometric ceremony, multi-user Public activation, trading, transfers or legacy worker migration is enabled. See TENANT_PASSWORD_CHANGE_RUNBOOK.md.

## v0.2.35.1 — 2026-11-10 — Offline contention test hardening
**Fixed:** The disconnected synthetic SQLite safety test distinguishes legitimate fail-closed lock/fixture contention (STATE_UNAVAILABLE) from successful admissions under concurrent load. It asserts exactly two admitted operations and exactly two persisted usage records. Unexpected errors and a third admission still fail.
**Reason:** The v0.2.35 post-merge CI encountered intermittent fail-closed SQLite contention in an older rehearsal test. The safety mechanism itself is unchanged, and no budget is raised or ignored.
**Testing:** Full PR and post-merge Python/Flask/JavaScript checks required. All real Public, identity, trading, funds and Android behaviors remain unchanged.

## v0.2.35 — 2026-11-10 — Self-managed encrypted Public key lifecycle (opt-in)
**Added:** The separate EdgePilot account screen now exposes selected-connection key replacement and disconnection with explicit user confirmations. Sensitive replacement inputs clear immediately after every attempt, and account/portfolio/monitor displays are cleared and reloaded after success.
**Security:** The vault now rechecks current identity session and CSRF *inside* the same SQLite write transaction as credential rotation or revocation, preventing a stale preflight from authorizing a post-logout mutation. Rotation or disconnection disables that user's existing linked account bindings and records an append-only secret-free audit event. Neither action touches another user's key or closes the brokerage account.
**Testing:** Added credential revocation-race regression tests and static UI checks for scoping, confirmation, no browser secret storage, response invariants and stale-session data fencing; all existing two-user vault/API tests must pass. Full CI required prior to merge and after.
**Limitations:** No real brokerage API request, trading, transfers, recovery, stable Android passkey signing or independently verified two-phone operation. Existing tenant flags remain default-off. See TENANT_PUBLIC_CONNECTION_MANAGEMENT_RUNBOOK.md.

## v0.2.34 — 2026-11-10 — Official Public account signup and API key onboarding
**Added:** A direct route from the existing Android personal login screen to the separate EdgePilot account experience. That account screen now offers official Public signup for new customers, official Public API quickstart instructions for existing customers, and clear return-to-EdgePilot guidance for entering their own secret API key. Android debug APK version increments to 0.19.17.
**Security:** Android opens only user-clicked, main-frame HTTPS URLs for public.com/signup and public.com/api/docs/quickstart in an external handler. Exact hostname, paths, ports, query/fragment absence and user gesture are checked; all other off-host navigation and remote subresources stay blocked in the authenticated WebView. Provider signup is separate from EdgePilot login; no secrets are embedded in URLs, source or APK.
**Tests:** Added static URL/navigation security and account onboarding tests; full backend tests, compile, JS syntax and separate Android debug build required.
**Known limitations:** This does not independently verify brokerage permission, connect a real account, enable tenant flags, establish stable APK signing, prove device biometrics or activate any trades/transfers. See PUBLIC_ONBOARDING_RUNBOOK.md.

## v0.2.33 — 2026-11-10 — Tenant-scoped watchlist editing (opt-in, no execution)
**Added:** Dedicated account watchlist editing endpoint and account UI for authenticated EdgePilot users. Accepts up to 25 unique, validated ticker symbols for the specific linked account and records an account-scoped, nonsecret audit entry.
**Security:** Revalidates identity/CSRF and active user/account/Public connection inside the write transaction; rejects revoked users, other users' accounts, invalid symbols and unexpected active monitor states. Never starts a market scan, paper order, real trade or transfer. Enabled only under EDGE_TENANT_WATCHLIST_EDIT_ENABLED (false by default) after inactive monitor preview.
**Testing:** Added two-session synthetic account separation, malformed/cross-origin/CSRF denial, revoked connection/session refusal, audit atomicity, UI stale-session fencing and no-worker assertions. CI and post-merge validation required.
**Limitations:** Editing a watchlist does not establish active per-user scanning, real multi-user Public API connectivity, Android passkey acceptance, or operating production worker isolation. See TENANT_WATCHLIST_EDIT_RUNBOOK.md.

## v0.2.32 — 2026-11-10 — Tenant-owned inactive monitoring preview and development continuity checkpoint
**Added:** Independently gated GET monitor-preview API for a verified tenant account, backed by the dormant account-specific planner. Returns only the authenticated owner's validated watchlist, observe-only plan and explicit false flags for scheduled jobs, broker requests, paper activity and live execution. An account-screen control shows the inactive plan without starting a scan.
**Security:** No user_id accepted from client requests; owner comes from the verified identity session, account/connection authorization is checked by the server, and invalid/revoked/disabled account or invalid watchlist returns sanitized 404. Legacy global worker remains separate. EDGE_TENANT_MONITOR_PREVIEW_ENABLED is false by default.
**Tests:** Independent two-user watchlists, forged owner/account denial, revoked connections, disabled accounts, invalid source data, no-worker behavior and client active-flag rejection. Full PR and post-merge CI required.
**Continuity:** Added DEVELOPMENT_CONTINUITY.md as the canonical checkpoint for resuming after a long ChatGPT conversation becomes read-only, with ongoing authorization boundaries and the two-device completion target.
**Limitations:** This is a read-only planning preview, NOT active monitoring. No live network, worker queue or broker orders. Stable Android signing, passkey/device acceptance, tenant worker migration, recovery and live multi-account validation remain pending. See TENANT_MONITOR_PREVIEW_RUNBOOK.md.

## v0.2.31 — 2026-11-10 — Owner-scoped Public discovery/linking and portfolio account screen
**Added:** Existing multi-user /account screen now lists authenticated user's encrypted Public connections, discovers only the selected connection's Public accounts, verifies and links selected accounts via the server, and displays sanitized read-only balances and holdings for explicitly chosen linked accounts.
**Security:** No arbitrary client-supplied owner ID, no selected legacy global account, no execution or transfer controls. URL IDs are encoded and server-side verified. UI rejects provider responses without explicit read-only/no-order/no-transfer guarantees. Session switch/logout clears connection, portfolio and account DOM state; all external values use textContent and safe DOM creation.
**Tests:** New client/read-only surface and logout-clearing tests, existing two-user synthetic Public HTTP isolation tests, Python/Flask/JS CI.
**Limitations:** All identity and Public provider flags remain independently default-off. Real provider requests require a controlled enabled environment and verified account ownership. Android passkey validation, worker tenant isolation, account recovery, backups and real two-phone acceptance are pending. See TENANT_ACCOUNT_READONLY_UI_RUNBOOK.md.

## v0.2.30 — 2026-11-10 — Android WebView passkey support and separate EdgePilot account UI (opt-in)
**Added:** /account web interface for member invitations, password sign-in, WebAuthn passkey create/get, identity status and individually encrypted Public key entry; browser-side one-time challenge encoding and strict no-local-secret storage. AndroidX WebKit Web Authentication support with capability detection, stable Credential Manager libraries and a new incremented debug APK version. Digital Asset Links endpoint serves app association only with an explicitly configured 32-byte signing certificate fingerprint.
**Security:** App remains HTTPS-host restricted, third-party cookies and mixed content prohibited. WebAuthn stays verified by the server; neither private passkeys nor biometrics are stored by EdgePilot. Invalid/missing signing fingerprint fails closed. Legacy personal dashboard, real Public trading, transfers and background workers remain unchanged. Identity registration and passkeys stay default-off.
**Tests:** Android/WebView configuration and certificate association tests, protected account screen and WebAuthn script checks; GitHub Python/Flask, JS checks and Android debug APK build required.
**Limitations:** GitHub's debug signing key is not a stable trusted production certificate. Real Android sign-in, verified Digital Asset Links, operational feature activation, recovery, two-device acceptance and tenant-wide worker migration remain incomplete. See TENANT_PASSKEY_MOBILE_RUNBOOK.md.

## v0.2.29 — 2026-11-10 — Default-off passkey HTTPS identity ceremonies
**Added:** Six reviewed, separately feature-gated WebAuthn endpoints for registration options/finish, authentication options/finish, redacted own status and owner-only revocation. The implementation invokes the existing py_webauthn cryptographic checks and issues only HttpOnly SameSite=Strict identity cookies, with fixed HTTPS relying party and origin configuration.
**Security:** No biometrics, passkey private keys, brokerage secrets or passwords travel to EdgePilot from Credential Manager. Challenge replay/expiry and passkey ownership are enforced by the existing repository. Cross-owner revocation fails and only the affected owner's identity sessions are invalidated. The existing legacy single-owner dashboard/worker and real Public live operations remain disconnected. Disabled by default.
**Tests:** Synthetic two-user Flask session ceremonies, cross-owner revocation, challenge integrity, origin/CSRF denial, enabled/disabled gates and identity-only no-legacy access. Cryptographic verifier stubs are used only in tests; no real Android passkey result is claimed.
**Limitations:** Android WebView/Credential Manager support and verified Digital Asset Links, UI integration, account recovery and two-device physical verification remain pending. See TENANT_PASSKEY_HTTP_RUNBOOK.md.

## v0.2.28 — 2026-11-10 — Opt-in invitation-only EdgePilot identities
**Added:** Separate, default-off same-origin tenant registration with one-time operator-issued high-entropy invitations, hashed expiring tokens, per-source rate limits, Argon2id password hashing, atomic member-only user/identity/audit creation, and explicit later login. No role or broker account can be selected by the registrant.
**Security:** Invitation issuance has no HTTP endpoint. Replay, expiry, concurrent redemption, username collision and cross-origin requests fail without partial users. Enrollment does not issue cookies or touch legacy owner sessions, real Public, balances, trading or funds. No new passkey UI or live provider activation.
**Tests:** Concurrent one-use redemption, atomic duplicate rollback, rate limiting, source separation, disabled-default behavior, and two distinct synthetic logged-in identities storing isolated fake Public keys.
**Limitations:** Registration UI, recovery, verified contact channels, Android Credential Manager passkey integration, operational invite administration, real two-device acceptance and multi-tenant migration are pending. See TENANT_REGISTRATION_RUNBOOK.md.

## v0.2.27 — 2026-11-10 — Gated real Public API read-only multi-tenant adapter
**Added:** Separately feature-gated Public account discovery, verified account binding and sanitized portfolio reads, using only the identity holder's encrypted Public credential. Fixed HTTPS allowlist, five-minute per-call token exchange, no global token cache, user-owned binding, same-origin/CSRF, a persistent 20/user and 250/global per-minute read admission budget, and transaction-fenced credential rotation/revocation checks.
**Security:** No order submission, bank movement, worker integration, shared identity token or provider credential leak. User-supplied account IDs must be present in that user's current Public account list; cross-owner IDs fail before network traffic. Portfolio results are sanitized and the session/account/key is rechecked after I/O. Public endpoint errors do not contain upstream secrets.
**Testing:** Two identity cookie jars and completely synthetic Public secrets/tokens through a fake HTTP transport; tests include cross-owner account rejection, read-only balances, mid-request credential rotation and revocation, rate limits, malformed broker data, and no order/transfer endpoint exposure.
**Limitations:** No real Public network request in tests, user signup, mobile passkeys, production multi-tenant worker/backup migration or two-device real provider accounts yet. Feature disabled by default. See TENANT_PUBLIC_LIVE_READONLY_RUNBOOK.md.

## v0.2.26 — 2026-11-10 — Optional per-user encrypted Public vault (default OFF)
**Added:** Four identity-only HTTPS lifecycle routes for account-owned Public credentials, gated behind EDGE_TENANT_PUBLIC_VAULT_ENABLED plus tenant schema and independent identity auth. Key creation, rotation, revocation, metadata-only listing, user-verified server-side encryption, account-binding invalidation, append-only event records and no client-supplied owner IDs.
**Security:** Every mutation requires identity session, same-origin and per-session CSRF. Keys/ciphertext never reach dashboard JSON, logs or client. Cross-owner, revoked and unknown IDs fail closed; replacing a key invalidates existing broker account bindings. No Public network calls or live trading, no funds movement, no legacy owner credential migration and no background worker changes. A future adapter will need independent provider ownership verification.
**Testing:** Separate simulated Android cookies and fake Public keys, cross-account rotation and revocation denial, missing encryption key, legacy broker isolation, audit immutability and default-off protection. See TENANT_PUBLIC_VAULT_RUNBOOK.md.
**Limitations:** User signup, WebAuthn mobile, verified Public account discovery, real two-device account checks and global live-worker migration remain pending.

## v0.2.25 — 2026-11-10 — Shared multi-user passkey identity foundation (inactive)
**Added:** A detached tenant-scoped WebAuthn passkey store using py_webauthn, existing independent Argon2id identities, five-minute single-use challenges, exact origin/RP binding, discoverable credentials, user-handle and signature-counter checks, user-scoped passkey revocation that invalidates only the owner's identity sessions, and identity-only sessions. Static live API/Observe worker audit forbids accidental integration.
**Security:** No biometric data/private keys retained. No Public API access, real credentials, tenant registration endpoints, live trading, fund transfers, legacy credential migration or production database changes. Existing owner app authentication stays unchanged. WebAuthn successes in unit tests use a synthetic verifier stand-in, not real device enrollment.
**Testing:** Two identity owners, cross-owner revocation denial, challenge expiry/replay, forged handles, duplicate credentials, disabled users, invalid origin, oversized payload and no-live-import checks. See TENANT_PASSKEY_SHARED_PLATFORM_RUNBOOK.md.
**Limitations:** Real Android passkey UI, verified user onboarding, multi-user Public data routing, isolated worker/backup and two-device multi-Public end-to-end tests are not yet complete. Public API multi-user permission is treated as an engineering assumption for development, not as verified authorization.

## v0.2.24 — 2026-11-10 — Offline simulated work-stage fencing against account stops (inactive)
**Added:** A disconnected synthetic lifecycle gate recording only BEGIN, CHECK, and FINISH fake stages under the same SQLite BEGIN IMMEDIATE transaction as v0.2.23's emergency-stop, pause, revocation, and account/lease revision checks. Every stage requires a valid unexpired fake lease scoped to canonical synthetic owner/account UUIDs, rejects duplicate/out-of-order/stale operations, and records an event-only secret-free audit. Stage updates and audit insertions roll back together. Read-only redacted work-state counts remain available after a stop.
**Security:** Zero network calls, no broker keys, real identities, quote scans, live workers, trading, transfers or production database migration. Static API/worker audit forbids the new module's production import. An accepted fake stage can commit *before* a concurrent stop; completed stages remain historical, not retroactively cancelled. This is local SQLite ordering, not a production cancellation, broker execution, multi-host consensus or HA emergency control.
**Testing:** Added synthetic strict lifecycle, multi-process exactly-once BEGIN, stop-vs-finish races, forged owner/lease, revocation/pause/recovery, stale expiry/clock, corrupted audit rollback, immutable audit, stopped diagnostics, and no-live-wiring checks. Full PR and post-merge CI required.
**Known limitations:** No production worker request gate, live Public authorization, verified ownership/terms permissions, multi-node fencing, in-flight cancellation, or replay-safe durable execution system. See TENANT_PUBLIC_OFFLINE_WORK_FENCING_RUNBOOK.md.

## v0.2.23 — 2026-11-09 — Disconnected disk-backed synthetic safety and restart/fencing tests (inactive)
**Added:** An independent, test-only SQLite safety rehearsal under a private disposable OS temporary directory. The simulated emergency stop survives a new process opening the same on-disk fixture, while missing or tampered fixture state fails closed. Synthetic UUID owner/account scope, cross-process atomic per-account/global budgets, explicit ten-second revision-fenced fake admission leases, account pause/revocation, optimistic manual pause recovery and irreversible fixture emergency stop are included. Secret-free audit records store only event name and timestamp.
**Hardening:** Rejects redirected TMPDIR and nonstandard disk roots (including /data); stopped fixtures allow read-only redacted incident diagnostics without re-enabling operations.
**Security:** The new durable rehearsal is NOT integrated with any real worker, Flask endpoint, Public credential or provider network. It rejects unauthorized fixture paths and unsafe file permissions and cannot authorize live trading or transfers. v0.2.22 /dev/shm guard and the v0.2.21 hard-disabled Public HTTPS network method remain unchanged. Static route/worker audit rejects importing this module into production. The code's test-disk durability is NOT a production durable, distributed or replicated emergency stop.
**Testing:** Added process restart and simultaneous-process budget tests, stale lease and account revocation tests, manual recovery fencing, corrupt/deleted fixture and immutable-stop checks, no-live-wiring checks. Additional regressions cover rollback of the simulation clock during lease revalidation, bounded expired-lease cleanup, and guaranteed SQLite handle closure on file-identity validation failure. GitHub PR CI and post-merge CI must pass before marking release complete.
**Known limitations:** Local disk loss/rollback and race between lease checking and actual execution remain unsolved; no downstream execution-side fencing, multi-node consensus, replicated HA guard or production monitoring. Single-owner legacy API/worker remain untouched. Real Public account ownership/terms review and production activation require separate explicit authorization.

## v0.2.22 — 2026-11-09 — Inactive Public approval, fake credential rotation, and SQLite safety gates
**Added:** Two-step session/CSRF-bound offline-only Public account-list consent with exact account scope, ten-minute expiry and one-time revisioned confirmation. Atomic encrypted SYNTHETIC credential rotation refuses stale generations or unapproved linked accounts; rotation revokes prior consents and pauses every account sharing the connection. Isolated SQLite-backed per-account and global rate quotas, fail-closed pauses and irreversible fixture emergency stop survive controller-object recreation (but NOT tmpfs host restart). A connection readiness audit explicitly denies real provider access, legal ownership verification, live workers, trading or banking.
**Security:** All data and schema remain in independently created verified /dev/shm fake fixtures; no real Public credential, socket, live API, worker, production database or Android app is used. The v0.2.21 real HTTPS network path stays hard-disabled. Static route/worker audit rejects accidental production imports. Public Individual API personal/non-commercial terms review is mandatory before distinct-owner integration.
**Testing:** New synthetic regression tests for separate owners, two accounts under one credential, session-specific consent, CSRF and expiration, consent revocation, atomic rotation and audit redaction, stale version denial, cross-controller budgets, emergency stop and no live wiring. Full CI and post-merge CI required.
**Known limitations:** SQLite test state is not durable across Render restarts and cannot serve as a production emergency stop; real provider key rotation and account authorization are not performed. Legacy Flask and active Observe worker remain single-owner; production multi-account cutover is prohibited.

## v0.2.21 — 2026-11-09 — Hardened inactive Public HTTPS wire adapter and emergency guardrails
**Added:** A concrete fixed-host HTTPSConnection request/response implementation for Public's documented token exchange and GET account list, restricted to api.public.com:443, verified TLS hostname/CA, fixed timeouts, fixed allowlisted methods/routes, JSON size and content-type checks, no redirects/proxies/cookies/retries, sanitized failure/status handling and token redaction. Crucially, real network send unconditionally returns NETWORK_DISABLED. Tests exercise the actual request/response code only through socket-free fake connections.
**Credential isolation:** New offline /dev/shm verifier decrypts only encrypted SYNTHETIC credentials after owner/account/connection checks, revalidates scope between token exchange and list-account response, rejects real credentials and cross-owner/missing/disabled accounts, and never exposes raw tokens or broker account IDs in its results.
**Rate limits and shutoff:** Test-only controller enforces 2 simulated operations/account/minute, 10 global, no auto retries, per-account pause/review, irreversible process-local emergency stop. NOT yet a production distributed/ durable rate limiter or kill switch.
**Security:** Static route audit blocks live Flask and Observe worker imports. No production migration, actual Public connection, account activation, trading, funds or Android update. User authorization required before any real credentials, provider calls, or production runtime changes.
**Testing:** Full CI and post-merge CI required before declaring complete. Test cases cover TLS configuration, method/path and redirect restrictions, JSON parsing, wrong owner, credential redaction, provider errors, budget and emergency stop.
**Known limitations:** Account-list access is not proof of legal ownership; Public Individual API personal/non-commercial terms require review for distinct owners. Legacy HTTP and worker remain globally single-account. No activation ceremony, actual network connection, persistent incident kill switch or dedicated live monitoring worker.

## v0.2.20 — 2026-11-09 — Recorded Public token/account preflight and fail-closed synthetic recovery (inactive)
**Added:** Read-only Public token exchange and account-list response contracts based on current documented endpoints, implemented using an exclusively local recorded-response transport. The isolated verifier decrypts only encrypted fake credentials after checking exact active owner/account/connection scopes, refuses real credentials and arbitrary HTTP transports, sanitizes provider 401/403, 429, 408/5xx, malformed/duplicate account and mismatched accountId responses. Returns explicit verified_by_real_public=False, verified_legal_owner=False, zero network, zero trades and no activation. Added a bounded account-specific synthetic preflight batch with prior v0.2.19 manual review latch; failed account cannot auto-resume or affect another owner.
**Security:** No real Public provider calls, credential exchange, new user enrollment, production schema/DB writes, real quotes, live workers, orders or funds transfers. Both modules excluded from live Flask and Observe worker by static audit. Tests cover two owners, two same-owner accounts, encrypted fixture credentials and secret redaction, provider failure cases, fail-closed recovery and revoked connections.
**Testing:** Full GitHub CI and post-merge CI required. This is a synthetic API contract, not actual Public ownership verification.
**Known limitations:** Real Public credential-access verification and proof of legal ownership remain unimplemented; a separately approved safe transport and authentication/permission plan are required. Legacy API and Observe worker are still single-owner; Android multi-account UX, end-to-end provider and worker segregation, migration and activation are out of scope.

## v0.2.19 — 2026-11-09 — Controlled fake Public binding and account-scoped recovery (inactive)
**Added:** RAM-only, fake-source Public account binding validator that requires explicit matching owner, account and connection ID; successful checks are always labeled synthetic and **never prove real Public ownership**. A revision-fenced, manual-review account-specific recovery latch isolates fake provider mismatch, rejects stale approvals and permits only future synthetic NO_DATA replay. A detached orchestration rehearsal continues other owners' accounts while failed/revoked accounts remain unavailable. New AST inventory documents legacy Flask/worker global-account calls and explicitly blocks cutover.
**Security:** The fake adapter cannot access real Public, decrypt credentials, issue orders or activate accounts. All components require isolated real /dev/shm storage and are excluded from production Flask and legacy worker imports by the static route audit. Test coverage includes mismatched provider bindings, forged cross-owner IDs, revoked connections, manual synthetic-only recovery, stale revision rejection, per-account failure isolation and untouched global legacy settings.
**Testing:** Requires full CI and post-merge success before reporting a completed release.
**Known limitations:** No real broker ownership verification, read-only Public API adapter, live per-tenant worker, multi-account onboarding or production schema/data migration. The existing legacy API and worker are still single-owner. Android SSH config unchanged; separate non-post-quantum SSH warning remains.

## v0.2.18 — 2026-11-09 — Isolated tenant Flask API and synthetic multi-account batch (inactive)
**Added:** A fully test-only Flask app factory with real cookie/CSRF/origin/TLS/method/path/payload guards that delegates selected-account, account-history, and account-summary requests to the existing per-session identity gateway. Separate synchronous tenant batch orchestrator processes a fair, bounded set of account-scoped synthetic NO_DATA observations, revalidating accounts on every slot and rejecting stale/revoked owners without affecting others.
**Security:** Both modules require isolated /dev/shm fixtures, no production Flask import, no scheduled worker imports, no provider calls, no API credentials, no user enrollment, no bank access, no paper or live trades. Static production audit rejects accidental live integration. Tests cover cookie identity, two owners, two same-owner Android sessions, CSRF, Host/HTTPS/Origin, encoded routes, duplicate parameters, oversized payloads, unknown trade endpoints, quota fairness, stale/revoked accounts and zero provider execution.
**Testing:** Full CI required before merge; post-merge verification required before claiming release live.
**Known limitations:** These are isolated test-only HTTP routes, not public or production endpoints. Legacy single-owner API/worker remain unchanged and unsuitable for real multi-account use. Android switching, live per-tenant Public adapters, user onboarding, fully reversible cutover and complete history migration still require separately approved work. Unresolved non-post-quantum SSH warning unchanged.

## v0.2.17 — 2026-11-09 — Dormant tenant request/worker isolation contracts (inactive)
**Added:** Strictly allowlisted future-only read API contract for tenant identities and session-scoped account selection; canonical UUID path validation; explicit identity-derived account authorization; CSRF on selection mutations; unsupported methods, routes, user IDs and trading/fund actions denied. Inactive per-account worker admission with fair per-owner/global caps and revalidation of account/watchlist/connection before RAM-only synthetic replay.
**Security:** Static live route and worker audit now rejects accidental imports of either new dormant boundary. Both modules remain disconnected from Flask, the legacy selected-account worker, Public broker APIs, Android account switching, funds and any trade executor. Synthetic tests cover separate owners, simultaneous device sessions, revoked credentials, injection and path canonicalization, fair quota and changed-plan refusal.
**Testing:** Requires all GitHub CI tests before merge and post-merge verification. No live production data migration, broker connection change or trading mode activation.
**Known limitations:** The real legacy API and Observe worker remain single-owner and do not yet support real multiple accounts. The future request dispatcher is not an HTTP security proof; new Flask endpoints require separate CSRF, origin, cookie, middleware and runtime review. Per-tenant production worker isolation, Public account ownership validation, recovery, reversibility, and Android UX remain future phases. SSH host-key update warning was resolved separately on Android; post-quantum exchange warning remains.

## v0.2.16 — 2026-11-09 — Inactive session account switching and account-isolated monitoring blueprints
**Added:** A dormant read-only tenant API gateway with session-specific account selection, separate choices for simultaneous phone sessions, explicit CSRF checks on selection, account ownership and revoked-connection checks on every view, and no implicit legacy global account fallback. Selection records store token hashes and enforce user/session matching with database triggers. New dormant account-specific observation blueprints read only each account's watchlist and have every real worker, quote, paper and live capability hard-disabled; synthetic offline replay requires verified tmpfs and records zero-quote simulated observations.
**Security:** Existing identity-only and legacy sessions remain separate. No new Flask endpoint, Android UI, active worker loop, scheduler, Public adapter, brokerage order action, or banking integration uses these modules. Existing static API/worker audit will reject accidental production imports. Tests cover distinct owners, two accounts with one owner, independent phone sessions, guessed account denial, CSRF and revocation, forged direct database selection, disabled connections/accounts, isolated synthetic worker leases/observations, and no trade capability.
**SSH diagnostics:** Reviewed OpenSSH's additional host-key proof error and Render's published Ohio fingerprint; documented read-only checks. No SSH configuration, known_hosts, signature verification, or authentication setting was changed. Initial host-key identity should always be confirmed independently before sensitive work.
**Testing:** Full CI must pass before merge. All new features are inactive; no production data migration or account activation.
**Known limitations:** Multi-user legacy HTTP routes and the real global selected-account worker remain single-owner. Android account switching, dedicated account-scoped live adapters, real monitoring schedule, production credential rotation/recovery and reversible cutover are not implemented or approved.

## v0.2.15 — 2026-11-09 — Inactive scoped history summary models, API boundary audit and rollback gates
**Added:** Account-scoped source-only summary tables for historical Public transactions, broker fill/order observations, and order/synchronization audit history. Each row is tied by composite user/account/reference foreign keys to a previously verified historical reference; no broker raw JSON, credential material, bank details, provider IDs or free-text messages are imported. Invalid/unsupported rows remain reference-only with explicit pending counts and no assertion of completed execution.
**Security:** Every candidate source row must match the original fingerprint and selected owner; no quarantined row is promoted. New future-only history summary reader verifies session identity, active account and non-revoked broker connection. Static tenant_route_audit inventories identity and legacy API routes, enforces the reviewed route/CSRF boundary, and explicitly marks existing global legacy APIs and worker as production multi-account cutover blockers. No new HTTP route or live worker integration added.
**Rollback:** All staging happens inside the pre-existing disposable memory-backed shadow transaction; injected failures must leave the source unchanged and discard temporary staging. TENANT_HISTORY_SUMMARIES_RUNBOOK.md documents prerequisites, report semantics and future production rollback requirements.
**Testing:** New synthetic credential/account isolation, recorded source tampering, invalid/unparseable timestamp, user/account revocation, foreign key, cutover denial, static route security and fail-closed rollback tests; full CI required before merge.
**Known limitations:** No full historical transaction payload migration, no broker-confirmed fill attribution, no live database cutover, no new account activation, no live trading or funds transfers. Recurring SSH host-key update warning remains unresolved and must be independently verified before sensitive operations.

## v0.2.14 — 2026-11-09 — Dormant tenant-scoped historical reference storage and account isolation
**Added:** Inactive tenant_history module with composite user/account/batch foreign keys, immutable-purpose source row reference storage, category labels and exact count/sha256 parity, stage-only statuses, indexed session-scoped metadata reads, and no raw historical payload copies. Offline owner shadow rehearsal now stages all explicitly account-labeled source references in disposable tmpfs, leaving unscoped or ambiguous records quarantined. Added TENANT_HISTORY_ISOLATION_RUNBOOK.md.
**Security:** History reader requires verified backend identity session and enabled account, enabled user and non-revoked provider connection on every read. No client-supplied user identity; no cross-user/account reads, even with guessed IDs or paging cursors. Failed staging is discarded with the shadow SQLite copy. No HTTP endpoint, worker, broker call, new login, or trading activation uses this module.
**Testing:** Synthetic two-user and same-user dual-account isolation; revoked sessions and provider connections, disabled accounts/users, cursor limits, forged ownership/batch foreign keys, duplicate sources, reconciliation counts, fail-closed rollback and zero production changes. CI verification required before release.
**Known limitations:** Metadata references are not broker-confirmed fills or migrated transaction payloads. Account ownership still requires independent provider verification, quarantined history still unassigned, and no production cutover or multi-user activation is authorized. SSH host-key warning reviewed and official Ohio fingerprint documented, but no SSH settings changed.

## v0.2.13 — 2026-11-09 — Memory-only offline rehearsals and quarantined-history review (inactive)
**Added:** Hard tmpfs verification for both the already restored SQLite source and all transient plaintext working copies, plus explicit /dev/shm capacity checks, PRAGMA temp_store=MEMORY, automatic disposable directory cleanup and fail-closed refusal of disk-backed or symlinked sources. New sanitized, non-activating quarantine review groups distinguish observation research, global automation/quote history, paper simulation, risk/watchlist settings, auth/session state, credentials, anonymous records and unknown schemas.
**Changed:** Every source row receives stable content fingerprint parity checks in addition to prior schema, row-count and foreign-key checks; drift or tampering aborts the entire rehearsal. The new report states temporary memory-storage verification, complete row-content matching, disposable-copy removal, and action-specific quarantined-record totals; 0 rows are silently promoted based on timing, symbol, or source order.
**Safety:** Offline rehearsal flags and exact phrase still required. Live Render persistent DB is NEVER an eligible input. No production migration, user onboarding, changes to broker credentials, funds, risk controls, worker behavior, or trading mode. Cloud encrypted backup and credential keys are unchanged. No unscoped rows can be imported or activated by this tool.
**Test status:** CI validation required. Tests added for rejection of disk-backed and symlink source, tmpfs-only operation, fault rollback cleanup, same-count content tampering, unknown and ambiguous history policy, and zero account attribution without evidence.
**Known limitations:** Quarantined records remain unassigned pending separately verified ownership; audit, policy and account data must be migrated to explicit tenant-scoped target models in a future authorized phase. Future production cutover remains prohibited.

## v0.2.12 — 2026-11-09 — Inactive legacy-history account provenance and reconciliation
**Added:** Offline-only Phase 6 historical reconciliation layer invoked within the disposable owner shadow rehearsal. It inventories every released legacy table and row, records row IDs and private content fingerprints, and reconciles table counts. Account-labeled fills, ledger, orders, broker audit, sync history and scan runs can be linked *only* when an explicit matching Public account reference is present. Blank/unknown accounts, unscoped automation, activity, AI, paper, watchlists, settings, and all system/session records are quarantined instead of silently attributed. Unexpected source tables remain review-required.
**Security:** Conflicting explicit account references, removed account columns, schema/integrity failure, missing or unverified Public credentials, or row-count drift cause fail-closed rejection. All data and hashes remain inside a temporary copy; only sanitized summary counts/table names are returned. Matching an account label is not proof of trading execution, verified ownership of global records, or P&L. No tenant accounts, workers, routes, Android behavior, secrets, risk settings, broker credentials or balances are changed in production.
**Testing:** Added regression suite for original-row provenance, exact inventory counts, cross-account conflicts across multiple historical tables, blank account quarantine, unscoped paper/automation history, unknown table quarantine, source integrity, no new logins and no worker activation. CI and deployment review required before concluding.
**Known limitations:** This is a mapping inventory, not transfer of all history into active tenant schemas. Further verification is needed for broker-account ownership, execution/fee provenance, unscoped records, tenant-scoped target tables, migration rollback and route/worker authorization. No live migration, multi-user onboarding, bank transfers or live trading.

## v0.2.11 — 2026-11-09 — Isolated owner account shadow migration rehearsal (inactive)
**Added:** Offline, disposable copy-only owner-to-tenant rehearsal: verifies existing encrypted Public credential without revealing it; stages a dormant owner user, encrypted broker connection, mapped Public account, quarantined legacy settings, safe portfolio snapshots and observation cycles with original-row lineage. Records unsorted/unknown historical datasets as migration blockers rather than claiming a complete account cutover. Added a redacted CLI and OWNER_MIGRATION_SHADOW_RUNBOOK.md.
**Safety:** The tool refuses the live Render `/data` volume, existing tenant records, invalid Public credential encryption key, missing account selection, mixed-account source records, unsupported/ambiguous history and unexpected settings keys. It reads the source in SQLite mode=ro and modifies only a temporary copy, then destroys the copy. It requires EDGE_OWNER_MIGRATION_REHEARSAL_ENABLED=true and the exact phrase SHADOW REHEARSAL ONLY. No production environment flag, worker, API endpoint, login, UI, account, risk preference, balance, broker credential or history is changed.
**Testing:** Synthetic data tests cover preserved ciphertext, owner mapping and history lineage, source snapshot hash/row-count parity, account collision, incorrect key, fail-closed records, redacted output, disabled-by-default use and explicitly unready cutover status. CI and Render deployment verification are required before release.
**Known limitations:** Neither live owner migration nor new user onboarding is authorized or implemented. Pending history tables, brokerage account ownership validation, identity provisioning/MFA, replacement of all legacy API routes and tenant-aware workers must be completed and approved before production cutover. Existing live trading and bank transfers remain disabled.

## v0.2.10 — 2026-11-09 — Offline backup, restore and migration rehearsal (not activated)
**Added:** Explicit operator-only, non-hosted SQLite preflight module and CLI supporting read-only schema/foreign-key/integrity inspection, consistent native SQLite snapshot (including committed WAL data), streaming AES-256-GCM encrypted backup, authenticated restore to a brand-new output, and temporary end-to-end restore rehearsal. Archives embed an encrypted SHA-256 snapshot checksum; outputs are owner-only files and may never overwrite existing databases. Added MIGRATION_REHEARSAL_RUNBOOK.md with encrypted-storage, independent key escrow, worker-pause, restore and rollback preconditions.
**Security:** All potentially destructive tooling requires offline-only EDGE_MIGRATION_TOOLS_ENABLED=true and the explicit REHEARSE OFFLINE ONLY phrase; no migration, tenant activation, trade, worker, account, brokerage or bank method is present. Keys must come from a separate environment/secret manager; no user/account IDs, credentials, portfolio values or notes appear in sanitized reports. AES-GCM tag, checksum and SQLite integrity are checked before restored files become visible.
**Changed:** Version metadata and staged migration guidance only; production app does NOT import or start the new tools, no Render environment flag is changed, no database backup/restore run against production, no customer/user account created, and no live records touched. Existing single-user Public monitoring and the Android APK remain unchanged.
**Testing:** Added test fixtures for encrypted roundtrip, legacy settings and broker ciphertext preservation, WAL snapshots, versioned schemas, no overwrite, disabled-by-default gate, incorrect approval/key, corrupted archives, malformed database and identity/worker activation isolation. CI and Render deployment verification are release gates.
**Known limitations:** No actual production recovery evidence has been collected; a live maintenance window with encrypted scratch and independently retained Render encryption keys is still required. Deleting plaintext temporary files does not guarantee secure erasure without underlying volume encryption. Passing a rehearsal is not owner-data migration permission. Multi-user account migration, provider-specific brokerage authorization, per-account workers and deployment for other people remain unavailable.

## v0.2.9 — 2026-11-09 — Dormant per-account authorization, portfolio and observation boundaries
**Added:** Account-scoped read-only storage for captured portfolio snapshots, observation cycles and independent account worker leases, with composite (user,account) foreign keys, query filters and ownership verification including revoked Public connections and disabled users/accounts. Independent trusted identity-cookie GET endpoints can list authorized accounts and show stored portfolio/observation summaries, but only when EDGE_TENANT_ACCOUNT_READS_ENABLED=true alongside both earlier tenant/identity flags. The new flag defaults false; no runtime flags are changed.
**Security:** Account ID and user ID are never trusted from unverified client payload. Identity cookies remain incapable of using legacy Public, automation, settings, orders and transfers APIs. Unknown, revoked and other-user accounts return an identical account-unavailable response. Worker-scoped journal writes require an active per-account lease; leases are transactionally claimed, cannot be stolen before expiration, and preserve other users' records. The separate scoped runtime status defaults to Observe, worker/paper/live disabled and has database constraints preventing activation by configuration alone.
**Changed:** Added isolated internal account_scope module, opt-in schema activation and read-only identity account routes. Existing Public connection, legacy monitoring worker, risk limits, stored records, sessions, AI preferences and Android app are unchanged; no historical data has been migrated or copied.
**Testing:** Added account/user isolation tests for account listing, cross-account simulated portfolios/observation records, forged access, revoked connections, disabled users, independent worker leases, lease expiration/release, input validation, legacy record integrity, route gating and zero trade permissions. CI and Render deployment verification are required.
**Known limitations:** Future tenant accounts do not fetch live Public quotes or real portfolio balances. No active per-account worker, user switching screen, self-service onboarding, live user migration, paper fills, production multi-user rollout or actual cross-account trading is included. The legacy worker remains single-account until a separate explicitly approved migration with backups and end-to-end tenant enforcement. Real-money orders and bank transfers remain disabled.

## v0.2.8 — 2026-11-09 — Inactive independent user authentication
**Added:** Argon2id password-hashed, administrator-provisioned user identities; independent server-side identity sessions with 4-hour expiry, hashed session/CSRF tokens, secure HttpOnly SameSite=Strict cookies, session revocation/rotation, password-change invalidation, disabled-user checks, generic login failures and per-source/per-login rate limits. An identity-only login/session/logout API is gated behind both EDGE_TENANT_SCHEMA_PREPARE=true and EDGE_IDENTITY_AUTH_ENABLED=true, which remain false by default. No open signup or registration endpoint exists.
**Security:** Identity session cookies cannot access any existing broker, trading, legacy settings, monitoring, transfers, or account history endpoints. Existing owner's shared-token login remains separate and unchanged; identity role labels confer no existing app permissions. All identity POSTs require same-origin; state-changing logout additionally requires user-bound CSRF. User passwords, raw session tokens and decrypted broker keys are not logged or returned.
**Changed:** Added argon2-cffi dependency and updated staged migration plan. No production identity users, broker connections, or account migration are created. No new Android APK or UI login flow is introduced.
**Testing:** Added repository and Flask-route tests for password hashing and uniqueness, per-user session separation, CSRF rotation, session expiration/revocation, password changes, disabled users, login throttling, default-off flags, malicious origins, cross-system authorization denial and persistence. CI and live Render deployment remain independent gates.
**Known limitations:** Not ready for other people to sign in. The new identity endpoints remain disabled in production; no user provisioning UI, MFA/passkeys, email recovery, owner-data migration, account-specific broker access, or independent worker scheduling. Before any activation, complete tenant authorization of every route/worker and review Public API permissions. Legacy token access must be eliminated or quarantined during future migration; live brokerage orders/bank transfers remain disabled.

## v0.2.7 — 2026-11-09 — Inactive multi-user/multi-account data foundation
**Added:** New internal SQLite schema for independent EdgePilot users, encrypted Public broker connections, linked broker accounts, per-user preferences, per-account settings, migration metadata and scoped audit events. Foreign-key and code-level guards reject cross-user connection/account references; encrypted secrets and raw broker account IDs are not exposed by the internal account-list response. Added TENANCY_MIGRATION_PLAN.md covering full backup/restore rehearsal, atomic owner-data migration, authentication scoping and rollback gates.
**Changed:** The preparatory schema is only initialized if EDGE_TENANT_SCHEMA_PREPARE=true is explicitly configured; default remains false. The existing single-user frontend, Public session, encrypted credential, trade/observation data, settings and running worker are untouched. No live credential is copied, replaced or reconnected; no HTTP tenancy endpoints or Android changes.
**Testing:** Added regression tests for additive/idempotent initialization, strict cross-user account isolation, independently scoped settings, encrypted secrets, schema-version mismatch and disabled-by-default startup. GitHub CI/Render deployment are release gates.
**Known limitations:** Multi-user logins, switching between account contexts, first-owner data migration, account-specific workers and cross-user Public-account onboarding are NOT implemented. Never share the current single-user access token with other people. Additional explicit approval and separate review of Public API permissions are required before enabling tenant services. Real-money brokerage orders and bank transfers remain disabled.

## v0.2.6 — 2026-11-08 — Two-minute Observation Health auto-refresh
**Added:** The Overview Observation Health panel automatically refreshes its authenticated, read-only status approximately every two minutes while the page is foreground-visible, plus an explicit last display-update timestamp. The existing manual Refresh button remains available; returning to a foreground Overview refreshes overdue data.
**Changed:** The frontend polls only the existing /api/automation/status endpoint, without triggering additional Public quote scans, AI requests, broker orders, or money transfers. Auto-refresh pauses when the application is hidden or a different navigation section is selected; server-side monitoring continues under its independent schedule.
**Testing:** Added static regression checks for a 120-second minimum between scheduled status requests, visibility and Overview gating, foreground catch-up, refresh timestamp, manual refresh preservation, and safety contract. CI, Render deployment, and Android visual confirmation required.
**Known limitations:** Browser timers can be delayed or suspended by Android battery management and WebView backgrounding; the display refreshes when the app is foregrounded rather than guaranteeing a background update. Quote collection remains controlled by the server worker and market-data availability; refreshing status does not imply a successful scan.

## v0.2.5 — 2026-11-08 — Persisted Observation Health monitoring
**Added:** Authenticated, read-only Observation Health dashboard showing last completed scan, last scan with at least one validated Public quote, attempted stock symbols, quotes accepted/rejected, provider quote age at capture, scheduled NYSE market status, latest generic warning and rolling 24-hour counters. Existing worker heartbeat remains separate: heartbeat alone never counts as a successful market scan.
**Changed:** Experimental worker records bounded, restart-persistent scan diagnostics in SQLite (up to 200 completed cycles). It records completed Observe/Paper cycles including successful, partial, no-quote, market-closed, calendar-unknown, and fail-closed outcomes; worker errors use generalized messages rather than broker exception bodies. Unavailable quotes remain unavailable; no synthetic market data or predictions are introduced. UI escapes source values through textContent.
**Testing:** Added unit/integration tests for persisted cycles, empty and partial scans, stable last successful quote time, 200-cycle retention, sanitized warnings, closed-session paper simulation, read-only authenticated status and dashboard fields. CI and Render release verification required; Android visual confirmation remains a separate check.
**Known limitations:** Quote freshness is reported at capture; a recent quote does not establish an open stock session, an executable price or profitable strategy. Market status reflects scheduled NYSE hours, not unscheduled halts. Provider API may omit stock quotes outside regular hours. Single web-process worker and SQLite lease remain experimental; a dedicated durable worker/shared database is still needed before live execution. Trading permissions, existing risk settings and bank-transfer restrictions are unchanged.

## v0.2.4 — 2026-11-08 — Move Funds & Transfers out of Overview
**Changed:** Removed the duplicate Funds & Transfers shortcut card (Deposit / Withdraw) from the Overview dashboard. The dedicated read-only Funds & Transfers page remains accessible through More → Funds & Transfers, with its Public deposit/withdrawal guidance and available transfer-history hints unchanged.
**Fixed:** Eliminated redundant financial-action shortcuts from the primary trading intelligence dashboard and removed the unused Overview shortcut function.
**Testing:** Updated navigation regression checks to require the absence of Funds & Transfers on Overview and preservation of the dedicated More route, read-only guidance, transfer-history views and inactive broker order execution. GitHub CI and deployment checks required; Android on-device visual verification pending.
**Known limitations:** EdgePilot does not initiate deposits, withdrawals, bank transfers or live brokerage orders. Users must use Public's official app for money movement. Existing Observe/Paper limitations and broker-data reliability concerns remain unchanged.

## v0.2.3 — 2026-11-08 — Explicit saved Observe/Paper mode and safe start controls
**Fixed:** The operation-mode dropdown can display an unsaved choice while the backend still uses a previously saved Paper or Observe mode. The UI now labels each engine Start button with the actual saved mode, disables starts when the selected dropdown differs from the saved backend mode, and repeats the mode in each engine's status reason. Start confirmation explicitly names the saved backend mode; attempting to start without a refreshed snapshot or with an unsaved mode is blocked.
**Changed:** Start buttons are disabled for already running engines or an active emergency latch; only presentation and start-preflight controls changed. To switch modes, stop the engine, select Observe/Paper, press Save master safeguards, then restart. Existing server-side confirmation and safety guards remain unchanged.
**Testing:** UI regression tests verify three separate Start buttons, saved-mode enforcement, disabled state and explicit engine-mode reporting. GitHub CI and Android phone validation required before completing release verification.
**Known limitations:** An earlier running Paper session is not stopped by a web UI deployment. The owner must Stop it before proceeding; browser-side safeguards cannot substitute for server-side checks or an independent worker. Live broker orders and bank transfers remain hard disabled.

## v0.2.2 — 2026-11-08 — Stock paper-session safety and watchlist count clarification
**Added:** Strict regular-session calendar safeguard for experimental stock/ETF paper modeling, using the NYSE XNYS exchange calendar with timezone, weekend, holiday, and early-close handling. Outside the regular session, the background worker skips paper quote processing and modeled fills; the paper engine independently refuses any fills even when directly invoked. Unknown/unavailable exchange schedules fail closed. Observe-only and read-only market research still work outside market hours.
**Fixed:** Watchlist Only scanner summaries no longer claim that a successfully checked SPY came from zero broker-listed instruments. The scanner separately returns configured watchlist count and indicates checked watchlist symbols rather than catalog coverage.
**Changed:** Added an exchange-calendar library as a dependency; no broker credentials, bank connections or authentication methods were changed. Live order submission remains physically disabled.
**Testing:** Added calendar regression coverage for the Sunday evening user test, Eastern daylight time, Thanksgiving closure, Black Friday early close, and unknown calendar state; added paper no-fill tests and updated release version assertions. GitHub CI and Render release verification required; no tests claim exchange halt detection or execution readiness.
**Known limitations:** The calendar validates scheduled regular XNYS hours, not broker-specific trade eligibility, exceptional unscheduled halts, settlement status or off-hours sessions; crypto/prediction-market trading still requires separate models. An open paper position's last modeled value is not live-marked while the market is closed. This is a prerequisite only, not permission for live automation.

## v0.2.1 — 2026-11-08 — Restore five-tab icon navigation (visual patch)
**Fixed:** The Android/PWA bottom navigation previously displayed labels only; it now includes distinct locally rendered SVG icons above the existing Overview, Auto-Trade, Micro-Trade, 15-Minute and More labels. The selected tab's icon and label remain highlighted together, and `aria-current` follows the selected tab for assistive technology.
**Changed:** Responsive five-button spacing and touch targets, without changing tab destinations, account connections, saved plans or browser-session security. Existing branded Android v0.19.15 APK receives the hosted interface update without reinstalling.
**Testing:** Added static navigation regression tests for exactly five unique icon-and-label buttons, accessible SVGs and selected-state synchronization. Full CI and Android on-device visual verification must complete before declaring the patch verified.
**Known limitations:** No native APK launcher change; this is a hosted frontend patch only. Experimental paper model, Public quote reliability, separate durable worker and all live trading limitations remain unchanged. Live brokerage orders and bank transfers remain disabled.

## v0.2 — 2026-11-08 — Automation and risk-engine foundation (experimental paper beta)
**Added:** Persistent automation command center with global Observe, experimental Paper Auto and explicitly disabled Live Auto; Conservative/Balanced/Aggressive risk presets, virtual paper capital, protected paper reserve, optional high-water profit-lock, opt-in allocation compounding/reserve percentages, readable engine status, paper equity/P&L/exposure, per-engine state controls and durable audit events. All master settings remain disabled by default. Real Public account funds and credentials are never used to fund paper orders.
**Added:** SQLite-backed durable engine states, simulated positions, quoted-price observation history, write-serialized paper entry and exit journal, rolling 24-hour realized loss thresholds, high-water equity drawdown protection, max total exposure, paper per-trade risk cap, per-engine allocation and concurrent-position caps, manual emergency latch/reset and worker lease to prevent duplicate instances. The stock paper model is a deliberately unvalidated momentum experiment using three broker-sourced quote observations, opening at the observed ask and closing at the observed bid with an assumed 10 bps fee per side; these are **not actual fills**.
**Changed:** Auto-Trade is intended to run continuously; removed maximum completed trades/session for Auto-Trade, added 24-hour rolling dollar loss stop, per-stock and per-crypto dollar stop preferences, and open-position ceiling. Micro-Trade and 15-Minute still use capped sessions. Saved engine plan changes pause the affected engine pending manual restart. Existing protected real-account settings, Public connection, history and disabled real-order path are preserved.
**Added:** Opt-in backend web-process polling worker with a SQLite lease, using Public official read-only quote/discovery paths. The worker can observe several equity symbols per cycle and updates virtual stock paper transactions only when explicitly armed in Paper mode. A separate read-only 15-minute scan can run in Observe mode. No order submission adapter is connected. Existing broker permissions and authenticated/CSRF-protected routes are preserved; bank transfer initiation is unavailable.
**Testing:** GitHub Actions passed 171 automated Python and Flask HTTP tests (run 42546999596), including persistent engine and Micro-Trade session accounting, immutable virtual starting capital, atomic pause on risk changes, simulated entries/exits with assumed fees, rolling safeguards, fail-closed quote validation, emergency persistence, worker lease exclusivity, authenticated/CSRF-protected controls and UI regressions. Python compilation and browser JavaScript syntax checks passed. Production and Android on-device verification remain separate.
**Added:** Fee-aware simulated performance by engine: modeled net P&L, assumed fees, win rate, closed-trade realized drawdown and sample-completeness disclosure. Simulated results are never labeled actual broker profits.
**Safety improvements:** Changes to master limits now atomically pause active paper engines. Editing one engine pauses it before saving settings. Micro-Trade ceilings use a persisted per-session counter; Stop then Start creates a fresh session without deleting past simulated trades. Paper starting capital cannot be silently changed after trades exist. The worker prioritizes existing paper positions, pauses on missing quotes, and can observe 15-minute markets without requiring equity discovery.
**Known limitations:** **Not all long-term requested functionality is production-ready**. Live automation is hard-blocked; crypto quote/execution, settlement-safe 15-minute paper trading, live/broker protective orders, independent durable Render background-worker service, sophisticated strategy optimizer, live notifications, allocation arbitration against real broker positions, and independently validated profitable strategies remain future milestones. The current paper strategy is unvalidated and is not evidence of expected profit. A single Render web worker hosting a daemon monitor is adequate only for the experimental Observe/Paper beta; a shared transactional datastore and dedicated monitored worker are required before unattended real-money automation. Profit lock/compounding apply only to virtual account calculations and do not produce external transfers. Risk stops pause new simulated activity; they cannot ensure realized losses never exceed configured amounts.
**Security:** Never interpret model signals as authority for live orders. /api/order/submit remains disabled; no API route can enable Live Auto or initiate deposits/withdrawals.

## v0.19.16 — 2026-11-08 — Three trading tabs and Funds & Transfers (safe Phase 1)
**Added:** Five-button Android/PWA navigation: Overview, Auto-Trade, Micro-Trade, 15-Minute, More. More opens Markets & Research, manual order preview (still disabled), AI Research, Settings & Public Connection and Funds & Transfers. Overview includes Deposit and Withdraw shortcuts. Funds & Transfers shows the current Public total account value, cash-only buying power, official Public app transfer instructions, and an explicitly incomplete, read-only view of transfer-like records from earlier Public synchronization. It does not expose bank details or initiate transfers.
**Changed:** Moved existing Micro-Trade adaptive opportunity analysis and its legacy saved threshold controls out of Settings into the Micro-Trade tab. Moved the 15-minute contract scanner from Markets to the dedicated 15-Minute Trading tab; its operation remains one-shot, read-only. Moved existing equity-holdings permission and stored general automation preference into Auto-Trade. Existing Public authentication, account association, financial history, security controls and saved legacy preferences remain intact.
**Added:** Separate persisted *configuration-only* planning profiles for Auto-Trade (stocks/ETFs and crypto), Micro-Trade (excluding 15-minute markets), and 15-Minute Trading. Each contains allocation, per-trade limits, trade-count ceiling, loss stop, profit target and appropriate category/expiry/cooldown inputs. New authenticated CSRF-protected GET/POST profile endpoints strictly validate known fields and disarm legacy live-order preference upon profile changes; configuration explicitly cannot activate an engine or paper fills.
**Fixed:** Avoids mixing Micro-Trade settings with global app Settings or presenting 15-minute market research as a general stock/crypto auto-trading feature. Cash buying power is not misrepresented as withdrawable cash. User-facing wording distinguishes planned allocations from broker-reserved funds and distinguishes saved preferences from active strategies.
**Tests:** All 150 Python/Flask HTTP and source regression tests passed in GitHub Actions (run 42542179640), including new profile persistence/validation, auth/CSRF/funds privacy, five-tab navigation/DOM uniqueness and existing trading guards. Python compilation and JavaScript syntax checks passed. Real Android on-device layout testing remains outstanding.
**Known limitations:** This release is *interface and configuration Phase 1*, NOT functional automatic or paper trading. No three-engine execution workers, paper session ledger, settlement reconciliation, shared live risk reservation or autonomous cryptocurrency trading yet. Saved amount/market preferences are NOT enforced by the read-only scanner or reserved against real balances. Emergency Stop still disarms existing order state, but there are no active engines to stop. Public's documented transfer controls must be used outside EdgePilot; transfer-like sync records may be incomplete or ambiguous, and withdrawable funds are unavailable through the current API. Debug Android launcher package remains v0.19.15; hosted app screens update without reinstall.
**Next:** Verify CI; release Phase 1, inspect mobile navigation and Public account continuity. Build a shared allocation/risk arbiter and independent durable *paper* sessions with fees, drawdown stops, settlement and restart safety before considering any live automation.

## v0.19.15.3 — 2026-11-08 — Public Synchronization Acknowledge All
**Added:** Public Synchronization now shows the full count of outstanding alerts (including those beyond the latest 50 displayed) and a disabled-when-empty **Acknowledge All** button with an explicit confirmation prompt. New authenticated, same-origin/CSRF-protected `POST /api/sync/alerts/acknowledge-all` endpoint and atomic `dismiss_all` journal action.
**Changed:** Bulk acknowledgement is strictly scoped to the currently selected Public account and only updates `OPEN` notices to `ACKNOWLEDGED`. It leaves broker transaction history, alert details, execution attribution, repurchase permissions, risk settings and trading configuration untouched. The action returns the affected count, supports safe repeats, and refreshes the alert list.
**Fixed:** Removes the need to dismiss dozens of informational synchronization alerts individually; accounts with more than 50 open alerts can now acknowledge every outstanding alert without losing the underlying records.
**Tests:** All 137 Python/Flask HTTP and source checks passed in GitHub Actions (run 42539388747), including 60-alert handling, cross-account separation, retained broker records, idempotency, session/CSRF/origin enforcement, selected-account requirement and UI confirmation. Production UI still requires a phone-side check.
**Known limitations:** Acknowledged notices stay acknowledged when the same event fingerprint is encountered again. Bulk acknowledgement is informational and does not verify or reconcile individual sales, grant permission to repurchase or resolve uncertain orders. Historical accounting and live order execution remain disabled/unverified as before.
**Next:** Verify full CI and deploy to Render, then confirm the Acknowledge All button works in the existing Android app without a new APK.

## v0.19.15.2 — 2026-11-08 — Protected balance range correction
**Added:** Regression tests covering 0% and 99% as valid protected percentages, while -1%, 100%, and 101% are rejected. UI assertion verifies the permitted numeric input range.
**Changed:** Settings → Protected balance now accepts 0–99% inclusive (previously 1–100%). Default remains 50%, and no existing saved user setting is silently changed. A previously saved 100% must be manually adjusted to 99% or less before saving settings again.
**Fixed:** Prevents setting a new 100% protected balance, which would reserve the entire selected balance and leave no funds available under the risk allocation model. 0% protects none of the selected balance but still respects separate spending, per-trade, and buying-power limits.
**Tests:** All 133 GitHub Actions Python/Flask HTTP and source checks passed (run 42535126402), including 0%/99% acceptance, 100% rejection, and the UI numeric range assertion. Actual broker-connected usability remains to be checked on Android.
**Known limitations:** Percentage validation controls configuration only. Existing brokerage data, security limitations, and trading safeguards are unchanged. Live order submission and autonomous execution remain disabled.
**Next:** Verify GitHub CI and Render deployment; confirm the Settings field accepts 0 and 99 but rejects 100 without changing other saved controls.

## v0.19.15.1 — 2026-11-08 — Mobile header and broker-value clarity
**Added:** Compact, two-field Public snapshot in Overview separating cash-only buying power from the aggregate market value of existing positions. Each successful dashboard fetch labels when the values were refreshed locally; an unavailable broker response shows a clear unavailable message.
**Changed:** Removed the redundant PERSONAL TRADING INSTANCE subtitle next to the approved, uncropped EdgePilot logo. The logo and Secure Session badge now share a responsive, compact header. The primary account value still comes directly from Public's `totalAccountValue`, and buying power is never added to it.
**Fixed:** Avoids confusing the conservative position-value total or brokerage buying power with the actual total account value. Updates backend version and regression-test assertions for this web-only patch.
**Tests:** All 131 GitHub Actions Python/Flask HTTP tests passed (run 42534639998), including the three new dashboard presentation checks; Python compilation and JavaScript syntax validation passed. The owner independently confirmed that the previous displayed $0.15 total matched their Public account. The new cash/positions presentation still needs a phone-side visual check.
**Known limitations:** Brokerage values are on-demand snapshots, not real-time streaming quotes or reconciled profit. The 15-minute markets feed still requires a user-triggered, real-account validation; no result is invented. The existing Android APK loads web updates without reinstalling; Android launcher version remains 0.19.15. MFA/private gateway and full broker security review remain pending. Live trading stays disabled.
**Next:** Confirm production deployment, validate the new layout in the existing Android app, and ask the owner to run one read-only 15-minute market scan to inspect its real results.

## v0.19.15 — 2026-11-08 — Approved EdgePilot logo and app icon
**Added:** The owner's approved EdgePilot_Option_B_13in_400DPI.png is displayed as the full, uncropped branded logo on the web/PWA header. The approved EdgePilot_App_Icon_1024.png and EdgePilot_Android_Icon_Package.zip supply browser favicon, PWA/Android launcher assets, and a platform-safe Android adaptive foreground.
**Changed:** Browser/PWA manifest now advertises accurate icon purposes and a separately padded maskable alternative; Android launcher uses density-specific PNGs plus an adaptive launcher for Android 8+. Updated APK version to 0.19.15 and CI artifact name. No trading controls or authentication paths changed.
**Fixed:** Updated stale Flask health-version assertion to 0.19.15. Replaced generic green-letter EdgePilot launcher graphic and text-only website header with approved artwork. Original branding and color composition are preserved; display images are downsampled for device use without cropping.
**Tests:** Local image-size, manifest, Android resource, PNG signature, and source checks added; CI must pass Python HTTP/unit and Android APK build on the release branch. Physical-device visual testing and installed APK signature/update compatibility remain outstanding.
**Known limitations:** Native app requires downloading/installing a newly built APK for the Android launcher icon to update; the existing installed APK will receive the new hosted website header automatically. Debug APK signing may differ between CI runs, requiring uninstall/reinstall. Website images remain accessible to anonymous visitors; all financial data endpoints retain secure sessions. No brokerage credentials connected; live trading disabled.
**Next:** Confirm GitHub CI and release, verify branded website and new Android APK on a phone. Make production-signed Android package later using securely backed-up signing credentials.

## v0.19.14 — 2026-11-08 — 15-minute market discovery (read-only)
**Added:** Public `FIFTEEN_MINUTES` event summary filter and bounded, one-shot event-details scanner; new Markets → 15-Minute Markets mobile panel with target price, close countdown at capture, YES/NO bid, ask, spread and illustrative break-even win rate. Scanner is authenticated; the UI prompts for a Public connection instead of fabricating results.
**Changed:** Validates Public event identity, 15-minute timeline, tradability, quote completeness and numeric precision before display. At most two summary pages and eight details are queried per manual refresh. No order/preflight calls, background worker, automated polling, or server-side simulated fills are included.
**Fixed:** Omits expired, future, halted, settled, mismatched and malformed contract windows, and avoids describing implied contract prices as independently validated probabilities.
**Tests:** Local parser/fixture tests and existing baseline; GitHub Actions results to be verified before production deployment. Live Public API response is still untested without account credentials.
**Known limitations:** Prices are event-detail snapshots, not real-time bid/ask-size quotes; no paper ledger, settlement tracking, or strategy forecast yet. Break-even assumes an illustrative $0.02 buy fee, which is not a broker preflight quote. Partial 15-minute market coverage; no brokerage order functionality.
**Next:** Validate real Public payloads and read-only market listing after the account access controls are strengthened; add safe paper trade recording and settlement verification in a later release.

## v0.19.13 — 2026-11-08 — Public API connection in Settings
**Added:** Settings → Public Brokerage Connection includes masked secret entry, Save API key, Test connection, Disconnect, and status. Encrypted server-only Fernet vault requires `EDGE_CREDENTIAL_KEY`, an independent hosting secret; account selection and live-order arm state are cleared on credential changes. Authenticated API routes are same-origin and CSRF protected.
**Changed:** Public API authentication first reads the encrypted Settings credential. Existing hosting environment secret is used only as a legacy fallback when Settings has never been configured; disconnect creates a tombstone to suppress that fallback. No API secret is returned to the browser or included in general settings JSON. Android APK needs no changes because it loads the hosted Settings UI.
**Fixed:** Replacing or clearing credentials invalidates cached broker tokens to prevent carrying authentication across accounts. Fail-closed when encryption configuration is absent or a stored credential cannot be decrypted; no plaintext credential database writes or credential-bearing logs.
**Tests:** 107 automated tests passed on GitHub Actions run 42527547538, including the encrypted-credential Flask HTTP route test. Python compilation and JavaScript syntax checks passed. v0.19.12 Android APK installation and sign-in were confirmed on a real device. Hosted v0.19.13 verification remains required after deployment.
**Known limitations:** Public API secrets may authorize trading regardless of the current read-only app; the service is internet-accessible and still lacks MFA/private access gateway and a full security review. A correctly backed up, separate `EDGE_CREDENTIAL_KEY` is required; losing it makes encrypted credentials unrecoverable. Real broker connectivity remains unverified. Real trading remains disabled.
**Next:** Confirm the Render deployment and encryption-key configuration; verify authenticated Settings metadata and read-only diagnostics. Do not enter a brokerage credential until stronger private access protections are reviewed.

## v0.19.12 — 2026-11-08 — Android APK test foundation
**Added:** Android debug APK build workflow for private GitHub Actions artifacts; fixed-host HTTPS Android shell for `edgepilot.belenoscreations.biz`; custom launcher icon; `APK_TESTING.md` with Android-only installation instructions.
**Changed:** Android wrapper targets the production HTTPS origin only, supports existing v0.19.11 session cookies and theme localStorage, and blocks off-origin navigation, mixed content, third-party cookies, local files, and certificate errors. Android app version synchronized with 0.19.12; backend remains v0.19.11.
**Fixed:** Removed arbitrary-server entry flow, which could send credentials to an unintended origin; enabled DOM storage for saved theme preference.
**Tests:** 98 Python unit/HTTP tests passed in GitHub Actions; the Android Gradle debug APK build passed on GitHub Actions after upgrading SDK setup to v4. ZIP/APK contents and Android signing-block presence were checked. Android installation and login still require on-device validation.
**Known limitations:** APK is a debug-signed WebView prototype, not an independently audited native app or production-signed release. Debug signature may change across runs. No background trading or notifications. No Public credentials should be configured. The live Render backend remains v0.19.11.

## v0.19.11 — 2026-11-08
**Added:** Server-side, short-lived, host-only HttpOnly/Secure/SameSite=Strict login sessions; login throttling; logout; same-origin checks for state changes; rotating CSRF tokens; authenticated session recovery on page reload; security headers; Flask HTTP regression tests and GitHub Actions CI.
**Changed:** The existing `EDGE_APP_TOKEN` is now a login-only secret; the browser clears it after sign-in and uses the session cookie rather than sending it on every API call. API requests with the legacy `X-Edge-Token` header no longer authenticate. Sessions last eight hours. External backend URL entry is disabled; sign-in is restricted to the current HTTPS origin.
**Fixed:** Reduced prolonged JavaScript exposure of the reusable app token; blocks cross-origin state-changing requests and missing CSRF tokens; new route tests check the read-only health endpoint, login, logout, refresh, and auth rejection.
**Tests:** 91 local standard-library tests passed; 7 Flask HTTP tests were skipped locally because Flask is not installed here and package fetching is unavailable. Python compilation and JavaScript syntax checks passed. GitHub Actions completed successfully: all 98 tests passed with backend dependencies, including Flask HTTP route tests. See GitHub Actions run 42518842598. Tests have not yet been repeated on the live Render deployment.
**Known limitations:** Not yet deployed or tested against a real Render HTTP session. This is not an MFA or independently security-audited login system; the reusable token must be held in a password manager. Login rate limiting is coarse by network source and can cause temporary lockouts. Inline JavaScript remains for legacy UI controls, so the CSP still allows `unsafe-inline`; XSS audit and stronger authentication/private access gateway remain required before adding a Public API secret. The dashboard HTML is publicly reachable, but its `/api` data is protected. User must sign in again after upgrade. Trading remains disabled.
**Next:** Verify CI, merge and deliberately deploy after review, run hosted auth/CSRF tests, confirm secure custom domain certificate, then revisit second-factor/private gateway protections before connecting brokerage credentials.

## v0.19.10 — 2026-11-08
**Added:** Authenticated read-only Public connection diagnostic; minimal unauthenticated hosting liveness endpoint; home-screen Test Public connection control; self-origin backend URL default for PWA; Android-first deployment guide.
**Changed:** Managed hosting health check uses `/healthz`. New-install demonstration defaults are not tied to the $10 proof-of-concept allocation; all limits remain adjustable and enforceability is contingent on the live execution engine being built.
**Fixed:** Health/version label now reflects current source. Broker diagnostics distinguish unconfigured credentials, broker account listing, selected account validity, and portfolio-read success without returning the secret.
**Tests:** 80 standard-library unit tests passed, including eight new injected broker-diagnostic tests; Python compilation, JavaScript syntax, and ZIP-integrity checks passed. Flask HTTP integration tests, external authenticated broker requests, and hosted deployment testing remain outstanding.
**Known limitations:** Single-token beta auth; no externally tested credentials; trades disabled; no automatic P&L attribution or profit-adjusted independent balance; no one-tap PWA deployment from ZIP; cloud hosting requires the user to provision their own accounts.
**Next:** User-controlled private cloud deploy and actual Public read-only connection verification, followed by order provenance/ledger validation.

# EdgePilot Changelog

Version history distinguishes shipped code from design ideas. Dates are release dates when known; older entries are reconstructed from prior packages, not audited production releases.

## v0.19.9 — 2026-11-08
**Added:** Anchored expanding-window walk-forward evaluation for historical stock/ETF data, chronological model-parameter selection on training data only, disjoint out-of-sample testing, and a mobile validation report. Supports Public historical bars or user-provided CSV.
**Changed:** Research reports explicitly distinguish windows and evidence sufficiency from order eligibility; no studied strategy is trade-authorized.
**Fixed:** Reject overlapping test windows, invalid price bars, unsupported parameters, and insufficient sample windows rather than claiming a validated edge.
**Tests:** Updated automated tests for walk-forward calculation and baseline suite; see release README for actual test count.
**Known limitations:** Uses idealized daily opening prices and a simple long-only momentum rule; parameter-selection bias, corporate actions, data gaps, trading costs, and regime changes remain potential sources of error. Authenticated Public integration remains unverified. Not deployed; no live trading.
**Next:** Validate market data and account sync with a securely hosted read-only Public connection before developing actual execution.

## v0.19.8 — 2026-11-08
**Added:** Read-only Public stock/ETF daily-bar retrieval using the documented EQUITY Get bars v2 endpoint, authenticated via private backend; persisted per-symbol/per-period six-hour SQLite cache; mobile Fetch & Run historical study controls.
**Changed:** Momentum backtest can now use broker historical daily bars; manual CSV remains supported. Added provenance (symbol, period, date range, cache status) and historical-data warning.
**Fixed:** Reject invalid or duplicate timestamps, non-finite prices, invalid OHLC ranges, short histories, unexpected symbols, and unsupported periods rather than silently constructing price data.
**Tests:** 65 automated unit tests passed; Python compile and JavaScript syntax checks passed; ZIP integrity verified. Public live API connectivity was not tested.
**Known limitations:** Not tested with authenticated Public account; broker payload changes could require adapter updates. Historical studies do not account fully for dividends/splits, delistings, market impact or intraday execution; no validated forward prediction. No production deployment or live orders.
**Next:** Improve strategy validation and add controlled walk-forward analysis before trade eligibility.

## v0.19.7 — 2026-11-08
**Added**: Historical CSV research and a no-look-ahead momentum backtest with chronological holdout split, modeled trading costs, and a read-only Markets study panel.
**Changed**: App version/health to v0.19.7. Introduced this formal changelog.
**Tests**: See current release validation below in README or release notes.
**Limitations**: No automatic historical-data feed; no calibrated forecasting, no live execution, no authenticated Public production test, no hosted Android app.

## v0.19.6 — 2026-11-08
**Added**: Automatic, hybrid, and watchlist-only discovery modes, bounded equity/event scans, catalog rotation.
**Tests**: Previous release reported 51 local automated tests; not independently reverified here as a historical claim.
**Limitations**: Research discovery only, not predicted profits or automatic trading.

## v0.19.5 — 2026-11-08
**Added**: Market-quality scanning, quote and spread checks, manually supplied prediction probabilities.
**Limitations**: No validated investment forecasts.

## v0.19.4 — 2026-11-08
**Added**: Read-only equity/event snapshots; optional explicit snapshot sharing with AI.

## v0.19.3 — 2026-11-08
**Added**: Optional built-in OpenAI research screen and research history.

## v0.19.2 — 2026-11-08
**Added**: Order audit, execution IDs, partial-fill handling and conflicting record checks.

## v0.19.1 — 2026-11-08
**Added**: Read-only Public portfolio/transaction synchronization and outside-sale alerts.

## v0.19 — 2026-11-08
**Added**: Portfolio home screen, limited historical account snapshots, appearance modes.

## v0.8 and earlier — Prior experimental builds
**Added over multiple builds**: Local ledger, fail-closed risk calculator, independent balance configuration, manual/automatic preferences, initial Android/PWA shell.
**Limitations**: The entire development sequence remains a prototype; all real trading is disabled.
