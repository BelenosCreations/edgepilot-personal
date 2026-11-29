**v0.2.159** — Offline recovery tests inspect missing, malformed, odd and replaced generation markers after restart. They also rehearse writer exit and an explicit serialized follow-up update while retaining earlier evidence. See [generation evidence after writer exit](PAPER_GENERATION_RESTART_V02159.md).

**v0.2.158** — Offline recovery tests demonstrate a late change that sequential record checks can miss. An optional generation marker lets the test reader report ambiguity when a cooperating writer updates evidence at that boundary. See [generation marker rehearsal](PAPER_INVENTORY_GENERATION_V02158.md).

**v0.2.157** — Fresh-process recovery tests report ambiguity when signed records or pins change during inventory. The tests preserve both generations and cover replacements with identical bytes. See [evidence changes during inventory](PAPER_RESTART_EVIDENCE_CHANGES_V02157.md).

**v0.2.156** — Offline recovery pin inventory reports missing, damaged and wrong-source signed record pairs after a restart. Separate location review refuses an authenticated earlier pin when the stage remains in a later holding directory. See [signed record evidence after restart](PAPER_RESTART_RECORD_EVIDENCE_V02156.md).

**v0.2.155** — Offline Linux tests start a fresh reviewer after an interrupted location pin update. The reviewer distinguishes authenticated, partial, malformed and unmatched staged digests while preserving the active pin and recovery evidence. See [pin inventory after restart](PAPER_RESTART_PIN_INVENTORY_V02155.md).

**v0.2.154** — Offline Linux tests check the location pin after reading a signed record and before reporting a parked stage. Read-only review refuses competing pin replacements and retained pending updates after process exit. See [location pin changes](PAPER_LOCATION_PIN_CHANGE_V02154.md).

**v0.2.153** — Offline Linux tests inventory both stage names after interruption and refuse a location decision when both or neither name is present. An independently retained digest selects the exact signed record when an earlier valid record survives. See [stage inventory and record pinning](PAPER_STAGE_INVENTORY_PIN_V02153.md).

**v0.2.152** — Offline Linux recovery tests distinguish a prepared stage at its source from the same stage after parking. Read-only review refuses missing seals, conflicting signed records and changed independent evidence. See [interrupted stage parking](PAPER_INTERRUPTED_STAGE_PARKING_V02152.md).

**v0.2.151** — Offline Linux tests verify a signed, source-attributed parked-stage location manifest against replaced holding directories, parked-name substitution and altered independent evidence. No production cleanup or trading activation. See [parked-stage manifest review](PAPER_PARKED_STAGE_MANIFEST_V02151.md).

**v0.2.137** — Offline terminal and active checkpoint readback recheck the published file before reporting success. Reviewed cleanup preserves the staging link when a SQLite sidecar appears under either name. See [publication readback integrity](PAPER_PUBLICATION_READBACK_INTEGRITY_V02137.md).

**v0.2.136** — Two cooperating repairs converge on one terminal receipt in the offline rehearsal. If the publisher exits with a staging link, exact readback allows reviewed cleanup. Readback and cleanup also check for SQLite sidecars that appear during review. See [terminal publication review](PAPER_TERMINAL_PUBLICATION_REVIEW_V02136.md).

**v0.2.135** — Offline handoff inspection waits for a local receipt repair to commit or roll back. The missing-receipt path checks the destination and SQLite sidecars after reviewing the signed evidence. See [terminal repair ordering](PAPER_TERMINAL_REPAIR_ORDERING_V02135.md).

**v0.2.134** — Operators can verify a completed local terminal receipt repair after the process exits. The offline rehearsal distinguishes a missing receipt from ambiguous evidence and verifies that tenant archive recovery still requires its own exact pin. See [terminal repair readback](PAPER_TERMINAL_REPAIR_READBACK_V02134.md).

**v0.2.133** — Offline terminal handoff readback verifies whether the local receipt still needs repair. Repeated repair preserves the signed terminal evidence, and active checkpoint review refuses a stale receipt after a competing commit. See [terminal handoff readback](PAPER_TERMINAL_HANDOFF_READBACK_V02133.md).

**v0.2.132** — Offline recovery verifies signed evidence before retaining an independently reviewed terminal receipt after an interrupted handoff. Tests also cover an independent writer temporarily blocking active checkpoint readback and cleanup. See [interrupted receipt review](PAPER_INTERRUPTED_RECEIPT_REVIEW_V02132.md).

**v0.2.131** — Offline checkpoint recovery can require a separately retained receipt before recreating, inspecting, or cleaning up a checkpoint. The authenticated paper preflight remains a read-only projection. See [independent checkpoint evidence](PAPER_INDEPENDENT_CHECKPOINT_EVIDENCE_V02131.md).

**v0.2.130** — Offline recovery tests verify that a rolled-back witness, ledger, or independent receipt write leaves exact evidence usable for readback and reviewed cleanup. See [recovery writer rollback](PAPER_RECOVERY_WRITER_ROLLBACK_V02130.md).

**v0.2.129** — Offline recovery tests verify that a committed witness or ledger update invalidates earlier checkpoint evidence, including when the update commits after a recovery process exits. See [recovery writer ordering](PAPER_RECOVERY_WRITER_ORDER_V02129.md).

**v0.2.128** — Offline publication can finish while unrelated files remain in its staging directory. Recovery tests cover interruption around directory removal and verify that a later witness or ledger write requires fresh evidence. See [staging directory recovery](PAPER_STAGING_DIRECTORY_V02128.md).

**v0.2.127** — Offline receipt and checkpoint recovery share the same checks when removing a staging link. Tests cover process exit after unlink, a failed directory sync, and refusal when a reviewed path changes. See [publication cleanup and readback](PAPER_PUBLICATION_CLEANUP_V02127.md).

**v0.2.126** — Offline active checkpoint recovery now keeps a staging link for exact review if evidence changes after publication. Terminal receipts and active checkpoints share the same staged publication and evidence checks. See [active checkpoint publication](PAPER_CHECKPOINT_PUBLICATION_V02126.md).

**v0.2.125** — Offline terminal receipt publication rechecks independent evidence before linking and after syncing. Active checkpoint readback refuses evidence that disappears or changes during review. See [publication evidence](PAPER_PUBLICATION_EVIDENCE_V02125.md).

**v0.2.124** — Offline terminal receipt cleanup rechecks both retained evidence files before unlink. Tests cover process exit, competing cleanup attempts and loss of an archive pin. See [recovery interruptions](PAPER_RECOVERY_INTERRUPTS_V02124.md).

**v0.2.123** — Offline recovery can remove one operator-selected orphan terminal receipt link after checking the independent receipt, signed witness and inode. Repeat inspection distinguishes a remaining link from an unlink that already happened. See [terminal receipt staging cleanup](PAPER_TERMINAL_STAGE_CLEANUP_V02123.md).

**v0.2.122** — Offline terminal receipt recovery can inspect a published receipt after interruption. Second-generation restore tests verify exact-pin inspection when directory sync fails on either side of unlink. See [interrupted recovery publication](PAPER_RECOVERY_PUBLICATION_V02122.md).

**v0.2.121** — Offline recovery can retain an already committed terminal quarantine after an interrupted handoff and repair the matching local receipt. Second-generation restore cleanup now syncs the directory around unlink. See [terminal quarantine readback](PAPER_TERMINAL_READBACK_V02121.md).

**v0.2.120** — Offline witness recovery can require a separately retained receipt. The recovery rehearsal preserves terminal quarantine across checkpoint loss and verifies cleanup after an interrupted second tenant restore. See [independent witness recovery receipt](PAPER_MONOTONIC_RECOVERY_V02120.md).

**v0.2.119** — Offline recovery tests reject an older signed export once the witness advances. A second encrypted restore preserves request digests and historical loss stops within each paper account. See [recovery evidence across generations](PAPER_RECOVERY_EVIDENCE_V02119.md).

**v0.2.118** — Offline tests verify checkpoint cleanup across process exit and concurrent attempts, and confirm that a second pinned restore preserves revocations while quarantining new tenant bindings. See [repeated offline recovery](PAPER_REPEAT_RECOVERY_V02118.md).

**v0.2.117** — Offline checkpoint recovery can remove an operator-reviewed orphan staging link after verifying the signed evidence and inode. Synthetic restore tests verify tenant isolation after explicit enrollment of new accounts, connections and passkeys. See [checkpoint cleanup and tenant re-enrollment](PAPER_CHECKPOINT_CLEANUP_V02117.md).

**v0.2.116** — Recovered checkpoints are staged, verified, and published without overwriting existing evidence. Tests exercise interrupted publication and rejection of saved access and revoked credentials in quarantined tenant restores. See [interrupted checkpoint recovery](PAPER_CHECKPOINT_PUBLICATION_V02116.md).

**v0.2.115** — The offline recovery rehearsal can rebuild a lost promotion checkpoint from an authenticated export at the independently retained receipt. Pinned restore audits preserve historical passkey and connection revocations through cleanup. See [independent checkpoint recovery](PAPER_CHECKPOINT_RECOVERY_V02115.md).

**v0.2.114** — The offline promotion rehearsal can retain its latest receipt in a separately keyed checkpoint. Tests exercise stale witness and ledger copies, process exit between evidence commits, and competing restore-cleanup attempts. See [independent promotion checkpoint](PAPER_PROMOTION_CHECKPOINT_V02114.md).

**v0.2.113** — The offline recovery rehearsal accepts a prepared paper ledger only after signed operator approval and verification against independently retained receipts. An operator can also remove a verified orphan staging link while preserving the quarantined restore and its paper history. See [reviewed synthetic paper recovery](PAPER_REVIEWED_RECOVERY_V02113.md).

**v0.2.112** — The offline Decimal rehearsal can resolve a frozen receipt reservation with explicit terminal quarantine. The synthetic tenant archive can inspect a quarantined candidate after an interrupted publish, preserving the original pin, account scope and paper history. See [quarantine and interrupted publication](PAPER_QUARANTINE_AND_PUBLICATION_V02112.md).

**v0.2.111** — Offline Decimal recovery now tests a separately keyed receipt store that reserves the next write before the witness publishes and requires the exact retained claim before rotating the ledger. Synthetic tenant restores race for one destination and preserve the pinned accounting and account quarantine. The owner dashboard labels the requested Public history period and gives sanitized failure status. See [receipt handoff and restore publication](PAPER_RECEIPT_HANDOFF_V02111.md).

**v0.2.110** — Offline synthetic recovery pins each encrypted tenant fixture to its original account policies and audits request digests, fractional accounting and historical loss stops across quarantine. The Decimal custody rehearsal can recover a lost ledger or witness with independent evidence and retains rotation claims before ledger writes. The owner dashboard shows Public's expected historical bar count when supplied. See [synthetic restore and custody recovery](PAPER_RESTORE_AND_CUSTODY_V02110.md).

**v0.2.109** — The read-only owner dashboard can manually retrieve one-week or one-month Public price history for stocks, ETFs and crypto. The offline Decimal recovery prototype adds a separate signed custody journal with compare-and-swap publication and single-use rotation claims. See [owner history and synthetic recovery custody](DECIMAL_CUSTODY_AND_OWNER_HISTORY_V02109.md).

**v0.2.108** — Offline fractional-ledger recovery rehearses independently pinned checkpoint advancement, prepared journal-key rotation, compromised-key quarantine and operator-approved encrypted restore. It preserves immutable policies, exact cents, historical loss stops and request replay across a recovery. The read-only owner dashboard links to Public's market-data documentation and terms. See [Decimal recovery](PAPER_DECIMAL_RECOVERY_V02108.md) and [market-data rights](OWNER_MARKET_DATA_RIGHTS_V02108.md).

**v0.2.107** — Inactive authenticated paper preflight for synthetic fixtures. A verified identity session and CSRF token, active account ownership, ledger history, and a fractional Decimal risk projection share one read-only SQLite transaction. The preflight compares existing ledger idempotency digests, preserves conservative cents and historical realized-loss stops, and always rolls back. See [authenticated offline paper preflight](PAPER_AUTHENTICATED_PREFLIGHT_V02107.md).

**v0.2.106** — Offline-only fractional-Decimal atomic paper accounting and sticky loss-stop rehearsal. A separate verified /dev/shm-only SQLite fixture reuses the dormant Decimal ledger's parsing and conservative cent-rounding contract while atomically recording synthetic fractional position basis, protected exposure, realized P&L, historical loss stops, MAC-journaled idempotency and per-account state. No real market-data observations, session authorization, production paper execution, independently durable external checkpoint, crash-safe key rotation, broker order or bank transfer. See [fractional offline accounting research](PAPER_DECIMAL_ATOMIC_V02106.md). No new paid services or Render changes.

**v0.2.105** — Dormant offline synthetic atomic paper-accounting rehearsal. A separate /dev/shm-only, signed SQLite fixture combines assumed whole-unit cash fills, conservative position cost basis, exact-cent realized P&L, sticky historical loss-stop, protected-spend limits and request-id idempotency under one BEGIN IMMEDIATE transaction. Tests cover two users/three accounts, competing writers, rollbacks and externally checkpoint-pinned account inventories. It has no provider quotes, licensed market evidence, production fractional-share support, external durable pin custody, Flask route or actual paper-fill integration. See [synthetic atomic accounting](PAPER_ATOMIC_ACCOUNTING_V02105.md). No Render, brokerage, credential or paid-service changes.

**v0.2.104** — Offline-only synthetic operator recovery evidence and quarantine. A new independently HMAC-signed operator record chain, separately pinned latest tip, monotonic sequence/rotation epochs, precommitted rotation intent and terminal compromised-key quarantine prevent silent acceptance of stale recovery evidence. Ambiguous old SQLite states are never automatically promoted; a verified new rotation state still requires external operator promotion. No actual durable operator store, atomic cross-system recovery, production paper fills or licensed quotes. No broker, credentials, Render, payments or service changes. See [offline operator recovery evidence](PAPER_OPERATOR_EVIDENCE_V02104.md).

**v0.2.103** — Offline encrypted, checkpoint-pinned synthetic paper loss-stop backup/restore rehearsal. A new isolated module creates a SQLite-consistent temporary snapshot solely under verified `/dev/shm`, authenticates every scoped journal against the operator's separately held latest checkpoint, and returns Fernet-encrypted archive bytes. Restore authenticates and checks the complete synthetic fixture in a private 0600 staging file before atomic **no-overwrite** publication; earlier valid archives fail against newer trusted pins. Tests cover independent accounts, sticky losses, tampering, wrong keys, stale backups, temporary-stage rollback, schema refusal and key rotation. This is not production-durable backup storage or proof of licensed quotes and does not connect to Flask or the paper writer. No new paid services or Render changes. See [synthetic encrypted stop archive](PAPER_LATCH_ENCRYPTED_ARCHIVE_V02103.md).

**v0.2.102** — Preauthenticated offline synthetic latch rotation recovery tickets. Before any HMAC journal-key change, a separately held operator pin authenticates a proposed whole-fixture before/after transition. The new dormant module predicts the new-key chain without mutating SQLite, signs a rotation ticket under an independent anchor key, and verifies that the exact prepared transition is used. After an interrupted rotation it distinguishes a verified new state from an **ambiguous old state** that might be a crash or malicious rollback; neither outcome enables a fill or automatic recovery. Ticket durability, production monotonic pinning, licensing and transaction integration remain unimplemented. No broker calls, credentials, production database or Render infrastructure changes. See [offline rotation recovery tickets](PAPER_LATCH_ROTATION_TICKET_V02102.md).

**v0.2.101** — Offline authenticated whole-fixture synthetic loss-stop checkpoint and journal-key rotation (inactive). The separate /dev/shm-only attestation module independently HMAC-pins **all** registered user/account latch histories, refuses orphan journals and detects complete old-database rollback only against the operator's latest independently retained checkpoint. An atomic multi-scope re-MAC rehearsal rotates the synthetic journal key with exact epoch advancement, pre-commit rollback and rejection of the former key; anchor publication after commit remains an explicitly unsolved crash window. No paper-fill integration, durable anchor storage, live trading, bank transfer, licensed data retention, new service or account changes. See [offline attested latch recovery](PAPER_ATTESTED_LATCH_RECOVERY_V02101.md).

**v0.2.100** — Dormant synthetic atomic loss-stop latch rehearsal. A separate /dev/shm-only, 0600 SQLite scratch fixture authenticates per-account simulated stop policies and append-only events using an externally held HMAC key. A BEGIN IMMEDIATE transaction journals sticky realized-loss breaches, original idempotent request decisions, and fail-closed recovery from injected pre-commit failures. It deliberately does **not** connect to the paper fill writer, owner HTTP routes, Public market data or production database; accepted synthetic OPEN requests are not actual fills or execution permission. No production backup/restore, quote rights or broker trading activated. See [offline latch and atomicity boundaries](PAPER_ATOMIC_LATCH_REHEARSAL_V02100.md).

**v0.2.99** — Offline historical realized paper loss-stop preflight (dormant). A read-only, identity/account-scoped /dev/shm audit reconstructs the *worst historical cumulative realized* synthetic P&L, so a later assumed gain cannot silently erase an earlier breached threshold. This is not an installed durable stop or an active paper-fill gate: it neither marks open positions to market nor contacts Public. No new paid service, production migration, paper execution, live orders, bank transfers or key changes. See [offline realized-loss preflight](PAPER_REALIZED_LOSS_STOP_V0299.md).

**v0.2.98** — Offline synthetic paper-wallet opening and event-order audit. The dormant encrypted backup/restore auditor now requires strict UTC wallet opening dates and nondecreasing event creation chronology independently per user/account, including no event before wallet opening. Tamper-negative tests refuse invalid seal and preserve repair. Source rights and external authenticity remain unverified; no paper fills, live orders, transfers, new paid services or production migrations. See [wallet and event chronology](PAPER_WALLET_CHRONOLOGY_V0298.md).

**v0.2.97** — Offline synthetic paper-archive chronology validation (dormant). Encrypted paper-ledger seal/restore audits now reject invalid, timezone-naive, non-UTC or calendar-impossible synthetic event timestamps, and events claiming observations later than their recorded time. This adds internal provenance-consistency checks to existing arithmetic, identity, quarantine and atomic no-overwrite restore safeguards; it does **not** authenticate the market-data provider, grant quote retention/redistribution rights, approve production backup/restore or enable paper fills. No live execution, bank action, new paid resource, account or secret change. See [synthetic paper event time integrity](PAPER_EVENT_TIME_INTEGRITY_V0297.md).

**v0.2.96** — Source-relative bid–ask spread research and stricter owner-browser UTC verification. The independent, manually requested owner quote now shows midpoint-relative spread to 0.01 basis point using fixed-precision integer math, in addition to the original absolute source spread. Relative spread is unavailable without qualifying two-sided timestamped Public observations at server receipt, and it is not an executable price, fee, return forecast or paper-fill estimate. The browser now rejects malformed calendar and local-time source timestamps. No additional brokerage calls, data retention, paper fills, live orders, paid services or account changes. See [manual quote relative-spread research](OWNER_RELATIVE_SPREAD_V0296.md).

**v0.2.95** — Atomic synthetic encrypted paper-ledger recovery (dormant). The offline-only restore rehearsal now validates, audits and quarantines a private `0600` staging database **before** atomically publishing it to a previously nonexistent /dev/shm destination. No consumer can see an unverified final restore file during normal operation; injected failures, malformed authenticated archives, filesystem collisions and quarantine rollback cannot replace a preexisting file or publish a partial one. This is a tested *synthetic visibility safeguard*, **not** production backup/restore authorization or data-rights verification. No production migration, actual paper fills, Public requests, credential changes, paid resource or transfer. See [atomic paper restore preflight](PAPER_ATOMIC_RESTORE_V0295.md).

**v0.2.94 — Owner acceptance achieved and receipt-scoped source research.** The owner successfully retrieved a read-only Public portfolio snapshot on the independently authenticated /owner dashboard and manually confirmed that its value matched the same official Public account display to the cent. The owner also successfully retrieved an actual Public MSFT (EQUITY) quote, including last/bid/ask, with correctly distinguished stale last observation and more recent independently timestamped two-sided book. These are owner-reported live acceptance results, **not** permission to retain, redistribute or use quotes for paper fills; no private balance, credential or live quote amount is recorded. The page now derives an exact-decimal reference bid–ask difference only from a sufficiently timestamped book at server receipt, explicitly **not live/executable**. No additional Public request, paper fill, order, bank action or paid service. See [verified owner acceptance and remaining rights gates](OWNER_ACCEPTANCE_V0294.md).

**v0.2.93 — Owner quote display compatibility fix.** An owner test using `msft` exposed a browser timestamp-validation defect: valid ISO-8601 quote timestamps were rejected by an incorrectly escaped regular expression. This release corrects the check and tests the **actual browser parser** against synthetic MSFT responses. It also accepts Public-reported bid/ask prices with absent optional side timestamps while explicitly marking those timestamps unavailable and **never** treating the two-sided quote as fresh. The UI now distinguishes HTTP-level quote unavailability from browser validation failure using nonsecret feedback. This fixes a confirmed display bug, **not** proof of real Public `marketdata` scope or successful real quote retrieval. No other brokerage calls, accounts, history storage, paper fills, live trading, bank transfers or paid services. See [owner quote hotfix acceptance](OWNER_QUOTE_DIAGNOSTIC_V0293.md).

**v0.2.92 — Historical-bar source-validation preflight (offline only).** A new dormant Python contract validates caller-supplied Public historical v2 response shape for EQUITY and CRYPTO, exact decimal OHLCV, strictly increasing timezone-aware timestamps and source-request symbol/period matching. It rejects malformed/impossible or future observations without manufacturing missing bars, growth, returns or historical performance. All outputs explicitly mark actual network origin, account ownership, entitlement, caching, redistribution and paper execution **unverified/disabled**; it makes no Public call, writes no database, and is not imported by the running app. See [historical provenance preflight](OWNER_HISTORICAL_PROVENANCE_V0292.md).

**v0.2.91 — Manual account-value display comparison (read-only).** The independent /owner dashboard now allows the authenticated owner to compare an on-demand Public portfolio snapshot against the account value they type from the **same** account in the official Public app. Exact-cent, browser-only arithmetic explains a zero or nonzero difference without storing, transmitting, trusting or claiming independent verification of the user-entered number. Comparison is cleared by a new snapshot, account change, sign-out or navigation. This is a UX acceptance aid, not proof of matching account scope, time, broker market data entitlements or paper-trading readiness. A live on-device test remains required. No new backend endpoint, fee, provider call, persistent storage, live order, bank transfer or activation. See [owner comparison runbook](OWNER_VALUE_COMPARISON_V0291.md).

**v0.2.90** — Manual, source-attributed market research for the independent owner. The `/owner` dashboard adds an on-demand Public API stock/ETF or crypto quote lookup for one verified, selected brokerage account. The server verifies independent identity, original CSRF, sole-owner eligibility, user-owned broker binding and API response provenance; it displays source prices/timestamps and stale/incomplete status without fabricating quote, history or return. The endpoint uses the existing Public access token only for a read-only *market-data request*, never an order, and requires the provider's `marketdata` scope; owner-device acceptance is still pending. No quote is stored or eligible for paper fills because durable market-data rights are unverified. Existing accounts, invitations, encrypted backup architecture and dormant synthetic paper ledger remain unchanged. No new fees, feeds, live trading, autonomous orders or bank transfers. See [owner quote evidence and acceptance](OWNER_MARKET_QUOTES_V0290.md).

**v0.2.89** — Offline paper recovery verification (dormant). The synthetic-only encrypted tenant restore rehearsal now rejects incomplete or arithmetically inconsistent paper wallets, fill events and positions. A two-identity/three-account recovery test preserves isolated assumed-fill history but quarantines all restored brokerage links, preventing use of the recovered paper accounts until separately reverified. This is **not** a production backup approval, signed market data feed or activation of paper trading; the existing owner dashboard is still read-only. No live orders, autonomous jobs, bank transfers, additional paid services or new Render settings. See [paper recovery verification](PAPER_RECOVERY_V0289.md).

**v0.2.88 tenant-isolated paper ledger (dormant; NOT live paper trading).** A new opt-in-only SQLite paper wallet/assumed-fill module creates separate synthetic cash, cost basis, realized paper P&L and replay-safe paper BUY/SELL history per `(authenticated user, linked account)`. It requires separately verified permission to persist/capture market quote evidence (cache rights), and refuses stale or unauthorized source evidence, short sales, over-budget buys and unsafe protection settings; round-trip accounting uses conservative cent rounding. This module is **not imported or migrated by the running app**, exposes no HTTP endpoints and has no broker calls. A verified per-user recovery inclusion, production data-rights adapter, and identity-authenticated paper-only UI/API are still required before users can record paper trades. Existing credentials, multi-user architecture, real brokerage ledger and backups remain unchanged. See [paper ledger rollout gates](TENANT_PAPER_LEDGER_V0288.md).

**v0.2.87 paper cost preview (offline, not yet on the dashboard).** The new pure `engine/paper_preview.py` module previews a hypothetical BUY for stocks, ETFs or crypto using a currently validated source-licensed quote, verified UTC observation/receipt times, explicitly supplied hypothetical fees and slippage, and the existing conservative 0–99% risk calculator. It refuses stale/missing evidence, incomplete risk inputs, insufficient paper cash, insufficient risk capacity and non-stock-style prediction contracts. Costs round up to cents; the result cannot write a paper ledger, route a Public call or submit a live order. There is no production flag or user-facing paper-trading control yet; integration of tenant-isolated persistent simulation and source-attributed owner analysis remains an acceptance milestone. No new paid service. See [CHANGELOG.md](CHANGELOG.md) and [DEVELOPMENT_CONTINUITY.md](DEVELOPMENT_CONTINUITY.md).

# EdgePilot

Current backend release **v0.2.162**. See [release history](CHANGELOG.md).

**Android-first trading intelligence, portfolio research, and risk-controlled automation. Public source, private account infrastructure; still in controlled development.**

EdgePilot is a personal trading-intelligence platform designed to bring brokerage visibility, market discovery, historical strategy research, configurable risk limits, and eventually carefully controlled automated execution into one experience. Its principal integration is the [Public](https://public.com/) brokerage API. The application covers stocks and ETFs, investigates prediction-market opportunities, and is being designed with extensibility for additional asset types and strategies.

The goal is not simply to display prices or place trades. EdgePilot is intended to provide a traceable decision system: understand what the broker actually reported, distinguish observation from simulated results, evaluate a strategy against costs and risk, and refuse activity when data or authorization is uncertain.

> **Development status:** The latest offline recovery milestone is **v0.2.151**, with test-local, read-only source-attributed parked-stage manifest verification and adversarial replacement tests. No production cleanup authorization exists for an uncontrolled same-user writer. v0.2.94 recorded successful owner-reported manual same-account cent-level value comparison and real MSFT quote retrieval. The quote retrieval proves functional source access in that specific session, not historical retention/redistribution rights, public market-data licensing, executable pricing, or production paper-fill authorization. v0.2.92 historical-bar source validation stays dormant without granting retention, user-account provenance or paper-fill eligibility; the **v0.2.91** browser-only account-value comparison and **v0.2.90** manual, source-attributed Public quotes remain available. Synthetic-only encrypted paper-ledger backup/restore verification and the 0–99% protected-balance risk policy remain intact. The owner already accepted a same-account value match and successful MSFT quote retrieval on-device; this does not grant historical quote retention, redistribution or paper-fill rights. No backend comparison or automated reconciliation is claimed. Actual account-value reconciliation and live trades remain separate acceptance gates. All multi-user enrollment architecture, isolation and recovery capabilities remain intact. The v0.2.78 invitation-only coexistence backend is merged and passed PR and merged-main GitHub tests. The previously verified v0.2.77 public-repository CI safeguards are retained. The prior v0.2.76 encrypted-family recovery engine is merged but still dormant. The family archive and readiness code are dormant; no new members or trading permissions have been activated. The existing owner-facing application supports brokerage research and experimental Observe/Paper modes; **real brokerage order submission, autonomous live trading, and bank transfers remain disabled**. A separate, gated multi-user identity platform now includes invitation registration, individually encrypted Public connections, read-only account integration, and WebAuthn passkey endpoints. An Android-capable passkey account screen provides owner-scoped Public account discovery, verified read-only linking, sanitized portfolio views, an independently gated **inactive** monitoring-plan preview, and per-account watchlist editing that cannot activate any scanner, trade, or fund transfer. The account screen links to Public's verified signup and API-key instructions, and now supports user-confirmed replacement or disconnection of only the current user's encrypted Public credentials. Previously verified account bindings are disabled after either action. Android opens only the two Public-owned help pages outside its authenticated WebView. The account security screen also supports a user-confirmed password change that revokes every session belonging to that member without changing other users' sessions or Public keys. A separately gated device-session screen now lets members review their own active identity sessions and selectively sign out other sessions without affecting another user's identity. It deliberately does not fingerprint or identify physical devices. This is not forgotten-password recovery. The manual-only Android signing workflow has now produced a certificate-pinned, privately signed v0.19.17 test APK on November 10, 2026 (GitHub run #42888113943, attempt 2). The verification and upload passed after correcting a mismatched configured fingerprint; the owner reports installing the APK and logging into the legacy dashboard on one physical phone. Physical-device passkeys and Digital Asset Links remain unverified. Account-specific running workers and real multi-user acceptance are also incomplete. Offline cross-process tests recognize fail-closed SQLite lock contention while continuing to enforce the synthetic admission limits. See [CHANGELOG.md](CHANGELOG.md) for release history, and [DEVELOPMENT_CONTINUITY.md](DEVELOPMENT_CONTINUITY.md) for a durable new-conversation development checkpoint.

**v0.2.86 protected balance policy (offline only).** The Decimal-only risk-capacity calculator now accepts protected balances from 0% through 99% inclusive and refuses 100%, stale/unreconciled brokerage data, invalid independent allocations and missing/nonfinite exposure inputs. Potential spendable limits round **down** to cents while the protected amount rounds **up**; outstanding attributed, other, open-order and unreconciled exposure still reduce potential capacity. It neither estimates broker buying power from an account value nor activates a live order or transfer. See [Protected-balance risk policy](RISK_POLICY_V0286.md).

**v0.2.85 one-user owner dashboard.** A distinct `/owner` page is now available under the existing secure tenant identity session—no legacy token sharing. It shows a selected account's Public value, position count and positions only after the owner's manual **Retrieve read-only snapshot** click. On signout, selection changes, invalid responses or page exit the values are cleared, not cached. No extra portfolio API, paid service, worker, trade, fund transfer or new backend access is added. The root personal dashboard and all future multi-user infrastructure are preserved. See [Owner dashboard v0.2.85](OWNER_DASHBOARD_V0285.md).

**v0.2.84 first owner overview (manual snapshot only).** The independent account page displays a compact owner-only portfolio overview above account management. It appears only if the authenticated server says single-owner portfolio access is available and a verified linked Public account exists. No balance is fetched on sign-in or retained in browser storage. On **View read-only portfolio**, the already sanitized, account-matched snapshot supplies a selected-account total value, open-position count and a device-time retrieval label. Sign-out, account reload, connection changes, or failed refresh clear stale financial values. The owner separately confirmed that the current read-only integration returned a live Public account value with no open positions, but reconciliation against Public's app remains pending. No actual amounts or private identifiers are committed to the public repository. Full legacy dashboard integration, analytics, and paper-mode functionality remain future milestones; all completed multi-user isolation work is preserved.

**v0.2.83 provider-contract hardening.** The backend now requires the Public `portfolio/v2` response's `accountId` to exactly match the previously verified provider account, and validates decimal quantities without assuming every asset is a stock share. The account UI shows exact USD cents, a manual retrieval time (not a market timestamp), and a no-open-positions message when appropriate; any bad snapshot refuses rather than displaying cross-account or stale data. This is a read-only improvement with no new provider access, paid service, live trade, worker or bank transfer. All completed multi-user infrastructure remains untouched. The actual first successful owner account balance/holdings display remains the acceptance gate. See [v0.2.83 portfolio compatibility](PUBLIC_PORTFOLIO_COMPATIBILITY_V0283.md).

**Single-owner portfolio activation — November 12, 2026.** The owner explicitly approved the first real read-only Public portfolio test. After v0.2.82 PR #108 and merged-main tests passed, the existing Render Starter service `edgepilot-private-h9tl` was updated with **only** `EDGE_SOLO_OWNER_PORTFOLIO_ENABLED=true` using environment merge mode. The same committed code `459a7c96eb08520e110a4d462bd780d149abc77e` redeployed as `dep-dbr4ss0u01pc73a6c3o0` and finished **LIVE/SUCCEEDED** at 23:41 UTC. Startup logs showed normal Gunicorn startup and no obvious startup failures. Existing paid disk, owner credentials, invitation settings and future multi-user work remained untouched. The application now allows the authenticated sole owner to request their **own** verified Public account's portfolio on demand; no order, automated trading, fund transfer or polling permission was enabled. **A real owner-device portfolio response has not yet been inspected**, so holdings, balance and Public response-contract correctness are pending acceptance. These operational notes are staged on a documentation branch to avoid an unnecessary second production redeploy.

**Current priority — one owner first (November 12).** The owner deferred testing the second Android/family account until the existing owner can complete identity login, verified Public linking, read-only portfolio visibility, trusted market research, risk controls and paper/observe workflows. **Do not delete or disable** any multi-user code, accounts, approved invitation flags or backups. The invitation system remains present, but **no real invitation will be issued while testing is deferred**. v0.2.82 adds an independently default-off `EDGE_SOLO_OWNER_PORTFOLIO_ENABLED` capability that will refuse access unless exactly one active owner identity exists, even though the family invitation infrastructure remains configured. Live Public balances have not yet been fetched through this new path. See [Single-owner development roadmap](SINGLE_OWNER_PRIORITY_V0282.md).

**Production activation checkpoint — November 12, 2026.** After the owner ran the operator-only v0.2.81 SSH preflight, its sanitized output reported `inspection:passed`, one independent owner, one verified encrypted Public account link, no registered member, inactive invitation gates, and no orders, workers or transfers. With the owner's prior approval for **invitation-only activation but not first token issuance**, the existing paid Render service was updated by merging exactly `EDGE_FAMILY_INVITE_COEXISTENCE_ENABLED=true`, `EDGE_TENANT_SIGNUP_ENABLED=true`, and `EDGE_PERMANENT_OWNER_INVITES_ENABLED=true` into its environment without replacing other variables. Its automatic redeploy at the unchanged v0.2.81 source commit succeeded (`dep-dbqug8mk1f9s73fd3410`); no app startup errors appeared in the inspected Render startup logs. **No invitation was issued, no second account was enrolled, and no real owner login or second-device acceptance was demonstrated by this operational check.** Existing legacy login and isolated data remain preserved by architecture, but actual legacy/session login must still be retested on a device. This operational note is prepared separately so a docs-only commit does not cause an unnecessary automatic Render redeploy.

**v0.2.81 sanitized SSH-only readiness command.** An explicitly invoked, default-off command lets the owner use their existing Render SSH connection to inspect the private owner/tenant storage and current safety gates. It returns aggregate status, requires no Public or archive key entry and refuses unsafe activation claims. Real owner login, provider network authentication, and independently held cloud backup remain separate acceptance gates. The connected Render API does not provide a shell, so a green GitHub build or Render deployment alone is **not** proof this audit ran on production. See [OPERATOR_FAMILY_READINESS_CLI_V0281.md](OPERATOR_FAMILY_READINESS_CLI_V0281.md).

**v0.2.80 first-invitation readiness (dormant).** The operator-only audit checks the existing private legacy and tenant SQLite files, the independently enrolled owner and decryptable verified Public account, safe discovery-only flags, absence of active invitations or existing members, and that registration is still disabled. It is read-only and returns aggregate nonsecret status, explicitly **not** permission to enable signup. No production inspection or invite has been performed. See [FAMILY_FIRST_INVITATION_READINESS_V0280.md](FAMILY_FIRST_INVITATION_READINESS_V0280.md).

**v0.2.79 owner invitation UI (development only).** The authenticated owner may generate a private one-hour, single-use invitation only when explicitly authorized by runtime feature gates. The account page hides this panel from members and when issuance is disabled, validates the response, and provides deliberate reveal/copy actions without persisting the code in URLs or client storage. The existing member signup form remains invitation-only. There is no live rollout or family enrollment yet, and all trade/transfer safeguards still apply. See [FAMILY_INVITATION_UI_V0279.md](FAMILY_INVITATION_UI_V0279.md).

**v0.2.78 family invitation coexistence (development only).** The owner approved developing a narrower opt-in path that permits existing owner-only, one-hour private invitations and one-use non-owner registration while keeping the original legacy login intact. A separate default-off feature gate requires the verified independent tenant database, authenticated owner and restricted Public account discovery; it refuses passkeys, worker automation, portfolio reads, monitoring, live orders and tenant-only retirement. The 10-user cap extends to this mode. No source merge activates signup or issues an invitation; production enrollment still needs separately approved backup and two-device acceptance. See [FAMILY_INVITE_COEXISTENCE_V0278.md](FAMILY_INVITE_COEXISTENCE_V0278.md).

**v0.2.76 encrypted multi-member recovery rehearsal (dormant).** Building on the verified v0.2.75 read-only audit, a separate engine-only recovery utility now rehearses an AES-256-GCM encrypted backup and authenticated RAM-only restore of two to ten independent private users, removing live session hashes, unused invitation hashes and pending passkey challenges **only from the snapshot**. No web route or operator CLI is enabled, no live database is modified, and the private owner-only v0.2.74 archive remains intact. The full family archive needs both the separately held recovery key and original Fernet credential key; it has not been made or copied from production and does not authorize member signup, Public portfolio, workers, live orders or transfers. See [PRIVATE_FAMILY_ENCRYPTED_RECOVERY_V0276.md](PRIVATE_FAMILY_ENCRYPTED_RECOVERY_V0276.md).

**v0.2.75 family-account recovery readiness (dormant).** A new source-only operator audit checks up to ten independently encrypted private-family identities, distinct member Public credentials, SQLite integrity, password identity pairing and account linkage without modifying databases, making broker requests or writing an archive. It rejects shared Public API secrets and unsafe flags, and returns only aggregate nonsecret status. Current owner backup remains single-owner: a multi-member encrypted restore archive and real second-user acceptance are still outstanding. No Render feature flags, registration, workers, orders or transfers are changed by this code. See [FAMILY_RECOVERY_READINESS_V0275.md](FAMILY_RECOVERY_READINESS_V0275.md).

**v0.2.74 recovery after first verified independent Public account (operator-only).** The owner has independently confirmed the new identity has a saved encrypted Public API connection, a provider-discovered brokerage account and a linked verified account. The first-owner backup predates this credential, so this milestone adds a new default-off private backup snapshot, AES-256-GCM and authenticated tmpfs restoration. It includes encrypted credentials but strips active session hashes from the **snapshot only** and verifies that the original Fernet key can recover secrets without exposing them. No activation or trading flags change. On November 12 the owner completed the operator-only encrypted snapshot and authenticated restore on the existing paid Render service, copied the archive to protected Android Termux storage, uploaded it to the private Drive backup folder, then downloaded it again and verified the SHA-256 matches the source. This establishes byte-for-byte off-service custody of this specific archive, **not** a production disaster-recovery restore or independent credential-key recovery. The archive still requires both the separately held offline recovery key and the original Fernet credential key to restore saved Public credentials. No live multi-member acceptance has occurred. See [LINKED_OWNER_RECOVERY_V0274.md](LINKED_OWNER_RECOVERY_V0274.md).

**Live provider-discovery-only rollout (November 12, 2026 UTC).** After successful PR #95 and merged-main GitHub tests, the owner-approved feature flags were enabled through a **merge-only** update of the existing paid Render Starter environment; deployment `dep-dbqjf4ec6qcc73fhamrg` of v0.2.73 `b40874e` was confirmed LIVE. The new user account can save its own Public API secret and request a verified account list, but it **cannot fetch portfolio balances, trade, move funds, invite users or access legacy owner credentials**. No user-entered Public key or real Public account discovery has been verified yet. See [PUBLIC_DISCOVERY_ONLY_V0273.md](PUBLIC_DISCOVERY_ONLY_V0273.md).

**v0.2.73 guarded independent Public account discovery pilot (default-off).** An explicit discovery-only flag permits safely encrypted Public API secrets, identity-scoped provider account listing and verified linking while the balance/portfolio endpoint remains an unconditional 404 and the corresponding button stays hidden. Synthetic two-user tests reject cross-owner reads and verify no legacy credential migration, Public order endpoint, or transfers. This version is separate from *activation*: the existing paid Render service remains unchanged until CI passes and the already-approved narrow flags are intentionally enabled. See [PUBLIC_DISCOVERY_ONLY_V0273.md](PUBLIC_DISCOVERY_ONLY_V0273.md).

**v0.2.72 validated dual-auth coexistence and rollback boundaries.** The owner reports successful Android HTTPS login/logout as `Belenos-Owner` and successful original legacy dashboard login on the same paid Render instance. A new synthetic integration test now locks in this exact auth-only feature profile: two separate identity users on their own tenant SQLite database cannot inherit the original owner token, and legacy login cannot acquire identity sessions. Sign-out is scoped, with signup, Public broker reads, passkeys, global workers and orders off. See [DUAL_LOGIN_ISOLATION_ACCEPTANCE_V0272.md](DUAL_LOGIN_ISOLATION_ACCEPTANCE_V0272.md).

**Controlled HTTPS owner-login rollout (November 11–12, 2026).** After the independently verified `Belenos-Owner` Argon2id password and encrypted off-service tenant-owner archive, the owner approved *authentication-only* deployment on the existing paid Render service. The deployment of commit `9381b3f` is confirmed **live** with independent identity/database preparation enabled and `EDGE_PERMANENT_TENANTS_ONLY=false`. Legacy token-based login remains available; all tenant Public account features, invitation signup, passkeys, global worker, autonomous orders and bank transfers remain disabled. **A real Android HTTPS login and session/logout test have not yet been independently verified.** See [CONTROLLED_OWNER_HTTPS_LOGIN_V0271.md](CONTROLLED_OWNER_HTTPS_LOGIN_V0271.md).

**v0.2.71 read-only first-owner Argon2id password proof (dormant).** After the owner bootstrap and checksum-verified encrypted backup have been secured off Render, a new trusted-console-only tool validates that the private owner's saved password matches its Argon2id hash, without creating sessions, changing passwords, enabling public login routes, contacting Public or touching the original owner data. The report explicitly leaves real HTTPS owner login unverified. See [FIRST_OWNER_PASSWORD_PROOF_V0271.md](FIRST_OWNER_PASSWORD_PROOF_V0271.md).

**v0.2.70 first-owner tenant backup and restore (dormant).** The legacy migration backup expects an original single-user schema and cannot save the newly enrolled tenant identity. A dedicated console-only tool now creates a private SQLite snapshot on RAM, encrypts with AES-256-GCM using the existing phone-held backup key, tests authenticated temporary restoration, and refuses active workers, unsafe files and overwrites. The encrypted file still must be copied off Render; no automatic deployment backup or active login is implied. See [PERMANENT_FIRST_OWNER_BACKUP_V0270.md](PERMANENT_FIRST_OWNER_BACKUP_V0270.md).

**v0.2.69 mobile-safe first-owner bootstrap (default-off).** The protected one-time owner-console flow now rejects blank/mismatched/short hidden password entries before touching SQLite, accepts the required *nonsecret* authorization phrase through a visible prompt, and displays only fixed sanitized engine refusal reasons. This addresses Android Termux hidden-input confusion after the real production tenant database passed independent read-only checks. The engine's owner-only atomic transaction, existing login and production runtime flags remain unchanged. See [FIRST_OWNER_MOBILE_INPUT_V0269.md](FIRST_OWNER_MOBILE_INPUT_V0269.md).

**v0.2.68 safe private storage diagnostic identifiers (default-off).** The one-time tenant database initializer now reports the fixed internal stage at which a guarded manual attempt was denied, without revealing credentials, environment contents, database records, paths or raw OS errors. It still refuses to overwrite existing tenant storage, does not bypass safeguards, and cannot activate user accounts. This helps troubleshoot a real paid-disk initialization refusal after separate dry-run checks passed. See [PRIVATE_STORAGE_PHASE_DIAGNOSTICS_V0268.md](PRIVATE_STORAGE_PHASE_DIAGNOSTICS_V0268.md).

**v0.2.67 staged owner-scoped Public pilot gate (default-off).** A newly opt-in permanent runtime policy removes a preparation-only restriction that otherwise prevented eventual identity-scoped Public credential vault, account discovery and read-only portfolio views on the existing paid tenant database. Every feature still needs its own separate flag; the pilot requires a pre-enrolled independent owner, secure existing tenant file and stable encryption key, and excludes live trading, workers and open signup during coexistence. No live pilot is activated on Render. See [PERMANENT_READONLY_PILOT_V0267.md](PERMANENT_READONLY_PILOT_V0267.md).

**v0.2.66 tenant-only lockout safeguard (default-off).** Retiring legacy owner APIs now requires a pre-existing private tenant database with exactly one active, independently password-enrolled owner identity and completely paired members. Missing, duplicated, unpaired, or unsafe owner storage fails startup before routing can switch. This prevents a mere environment toggle from silently disabling the only working owner login, but physical login/recovery still requires human verification. The switch remains inactive on Render. See [PERMANENT_TENANT_OWNER_LOCKOUT_GUARD_V0266.md](PERMANENT_TENANT_OWNER_LOCKOUT_GUARD_V0266.md).

**v0.2.65 owner readiness inspection (not run on production).** A new disabled-by-default, console-only read-only audit examines the prepared separate tenant database before and after the first-owner bootstrap. It verifies private isolation, SQLite integrity, zero or one complete owner identity, and unpaired/duplicate member refusal while returning only aggregate nonsecret status. A successful report never claims an actual identity login, broker verification or authority to retire legacy APIs. See [PERMANENT_OWNER_READINESS_V0265.md](PERMANENT_OWNER_READINESS_V0265.md).

**v0.2.64 read-only owner key recovery check (not run on production).** A private console-only inspection can test a separately entered recovery copy of EDGE_CREDENTIAL_KEY against the running server's Fernet vault key and authenticate the saved Public ciphertext without showing credentials or changing owner data. The key must be secured independently from the database archive and owner access token. No production verification, migration or activation is implied by shipping this dormant code. See [OWNER_VAULT_RECOVERY_PROOF_V0264.md](OWNER_VAULT_RECOVERY_PROOF_V0264.md).

**v0.2.63 isolated storage initializer (not run on production).** A new gated, console-only, single-use preparer can create the previously missing empty, separate tenant SQLite database on the existing paid /data disk. It verifies the legacy DB read-only, stages an empty private identity schema, and atomically publishes with no overwrite or legacy ciphertext copy. This source/deployment change does not actually create any tenant DB or enable identities. A verified off-service backup, stable credential encryption key and owner recovery remain mandatory operator checks. See [PRIVATE_TENANT_STORAGE_INIT_V0263.md](PRIVATE_TENANT_STORAGE_INIT_V0263.md).

**v0.2.62 read-only production cutover preflight.** A separate manual-only security inspection checks the legacy owner database and independently authenticated tenant database on the existing paid disk for privacy, integrity, expected schemas and separation. It does not expose credentials or authorize migration, and it cannot attest to an external encrypted backup or real account recovery. No paid services or Render feature switches changed. See [PERMANENT_CUTOVER_PREFLIGHT_V0262.md](PERMANENT_CUTOVER_PREFLIGHT_V0262.md).

**v0.2.61 private family invitations.** The independent EdgePilot owner account can, when deliberately enabled after recovery, issue one-use one-hour invitations for up to **10 total private users**, including the owner. Each invited user becomes a member with separate login and independently scoped data, not an additional owner, broker or trading authority. Rate limits and a transactional cap prevent races; every request requires the trusted owner's identity session and CSRF, not the legacy token. The feature remains off on Render, and no accounts or invitations have yet been issued. See [PERMANENT_PRIVATE_INVITATIONS_V0261.md](PERMANENT_PRIVATE_INVITATIONS_V0261.md).

**v0.2.60 independent initial owner account preparation.** A restricted, console-only one-time bootstrap can prepare the first independently authenticated EdgePilot owner account in the separate tenant DB on the already paid disk. It requires a private existing DB, explicit operator opt-in, unique password, atomic audit and absence of any previous tenant identity. It does not accept the legacy owner token as identity, move brokerage holdings or credentials, or open a public bootstrap route. Deployment does not run it automatically; fresh production backup and tested recovery, operator console access and intentional feature activation are still required. See [FIRST_PERMANENT_OWNER_BOOTSTRAP_V0260.md](FIRST_PERMANENT_OWNER_BOOTSTRAP_V0260.md).

**v0.2.59 legacy retirement and permanent mobile passkey preparation.** A separate **default-off** tenant-only routing policy now allows the single-owner API and dashboard to be disabled after the original owner is safely enrolled and recovered as an independent member. It blocks old session/login/global brokerage and worker routes rather than letting new identities inherit owner access. Another independently gated policy can accept the exact certificate-pinned production Android signed-app WebAuthn origin alongside the HTTPS site origin, but only after strict tenant-database, account-login and host verification. Both are inactive in production; no migration, real broker connection, new cost, order or transfer is enabled. See [PERMANENT_TENANT_ONLY_RUNBOOK_V0259.md](PERMANENT_TENANT_ONLY_RUNBOOK_V0259.md).

**v0.2.58 architecture checkpoint — existing paid Render backend.** The approved permanent multi-user direction reuses the **already paid** `edgepilot-private-h9tl` Render Starter web service and its existing 1 GB persistent `/data` disk, rather than adding another paid service. The owner data and encrypted credentials remain in `/data/edgepilot.db`; a **separate, opt-in** `/data/edgepilot-tenants.db` is now wired to every tenant identity, passkey, session and user-scoped account store, preserving legacy data while isolation is tested. The initial unfinished v0.2.58 branch was strengthened with strict pathname/permission guards, disabled-worker and disabled-brokerage checks, and offline separate-database Flask startup tests. **This is cutover preparation, not a completed production activation or owner-data migration**: the shared-database flag is not enabled on Render, user accounts have not been migrated, and real brokerage operations, live trading and transfers remain disabled. The existing separate Free staging service remains disposable. Full operational sequence: [SHARED_PAID_BACKEND_CUTOVER_V0258.md](SHARED_PAID_BACKEND_CUTOVER_V0258.md).

The shared-user development path now includes strict owner-scoped account watchlists:
each member can save a validated stock-symbol list for a linked account without
touching another account or starting any monitor. The preview and editing APIs
are separately disabled by default. See
[TENANT_WATCHLIST_EDIT_RUNBOOK.md](TENANT_WATCHLIST_EDIT_RUNBOOK.md) for the
security and operational requirements.

**Independent device-session security.** An EdgePilot member can review active, time-limited identity sessions and selectively revoke another session belonging to the same member. A verified identity cookie and CSRF are required; only opaque, non-bearer session handles and timestamps are displayed. Current-session logout and all-device password-change logout remain separate. No device fingerprints or locations are collected, and these controls cannot grant access to the legacy owner or Public brokerage functions. See [TENANT_SESSION_CONTROLS_RUNBOOK.md](TENANT_SESSION_CONTROLS_RUNBOOK.md) for security boundaries.

**Stable Android identity preparation.** The standard debug APK continues to compile without any sensitive signing material. A separate, manually initiated GitHub Actions workflow now signs private test APKs using a long-lived operator-owned keystore and its independently pinned SHA-256 certificate fingerprint. On November 10, 2026, its first attempt stopped safely on a mismatched expected fingerprint, and the corrected retry passed compilation, Android signature verification, certificate pinning, package/version checks and artifact upload. It cannot run automatically from pull requests and uploads only verified APKs. The private v0.19.17 artifact expires after seven days. On November 10, 2026 the owner reported installing that downloaded APK on their existing Android phone and successfully signing in using their previously verified legacy owner token. This is an owner-reported real-device **legacy login smoke test**, not independent verification of the installed certificate, Digital Asset Links, tenant passkeys or two independent EdgePilot users. This lays groundwork for Android Digital Asset Links and device passkeys without enabling authentication or brokerage features in production. See [ANDROID_PRIVATE_SIGNING_RUNBOOK.md](ANDROID_PRIVATE_SIGNING_RUNBOOK.md) for the signing and two-device verification requirements.

**Android website-association configuration (November 10, 2026).** After an owner-reported successful stable-signed APK install/login, the owner checked `https://edgepilot.belenoscreations.biz/.well-known/assetlinks.json` and saw the expected fail-closed `{"error":"Not found"}` response. The public X.509 certificate was independently extracted from the GitHub-signed APK and matched between its Android v2 and v3 signature blocks. Only the `EDGE_ANDROID_CERT_SHA256` environment variable was then merged into the existing Render service and deployment `dep-dbppig56e07s73b34d1g` was verified **live**. The user subsequently reloaded that exact HTTPS URL on their Android phone and supplied a screenshot showing the correct JSON array, credential-sharing relationship, `com.edgepilot.mobile` package name and configured signer fingerprint. This verifies public website response content as observed on that phone, but not Android OS Digital Asset Links credential association or passkey registration/authentication; tenant passkeys remain default-off. No login token, broker credentials, order/transfer flags or other production settings were changed.

**Real cryptographic tenant-passkey rehearsal.** The v0.2.41 tests generate two local, temporary P-256 ES256 WebAuthn authenticator keypairs and exercise actual CBOR attestation plus signed assertions through the real Flask identity/passkey HTTP routes and unmodified py_webauthn verification. They test independent identities, HTTPS origin and user verification, tampered signatures, challenge replay, counter rollback, revocation and prevention of legacy owner privilege inheritance. Unlike earlier stubbed passkey tests, the cryptographic verifier runs for real, but this is **fully offline synthetic testing**, not proof of Android Credential Manager, an actual biometric prompt, OS-level association or two physical devices. Production passkey, tenant and brokerage flags remain disabled. See [WEBAUTHN_REAL_CRYPTO_ACCEPTANCE_RUNBOOK.md](WEBAUTHN_REAL_CRYPTO_ACCEPTANCE_RUNBOOK.md).

**Isolated, side-by-side Android passkey test preparation.** Version 0.2.42 adds an optional Android staging build with a **different package name** (`com.edgepilot.mobile.staging`) and visible **EdgePilot Staging** label, so biometric test installations cannot replace the owner's currently working permanently signed app. Staging only accepts a separately supplied, owned HTTPS hostname at compile time; absent input points to a deliberately unusable `.invalid` hostname. A distinct manual-only GitHub workflow can sign the staging package using the existing private signing certificate, after the operator provisions an isolated host. The backend refuses to initialize isolated staging if its RP, package, ephemeral database, credential, worker or identity configuration is unsafe, and serves staging-only Digital Asset Links only after those checks pass. **No additional Render service/domain is created and no dormant tenant/passkey/Public flag is enabled on production.** The staging APK has not been signed, deployed or installed. See [ANDROID_ISOLATED_STAGING_RUNBOOK.md](ANDROID_ISOLATED_STAGING_RUNBOOK.md).

**Encrypted tenant recovery validation.** EdgePilot now includes a strictly offline, synthetic-only SQLite backup/restore rehearsal for the future shared backend. It makes an authenticated encrypted test archive entirely within verified Linux `/dev/shm`, restores to a new restricted test file, checks database relationships and two-user account separation, and deliberately invalidates all pre-restore login sessions, passkey challenges, invitations and worker leases. It also quarantines every restored Public connection, linked account, and registered passkey so that an older backup cannot revive a revoked API key or authenticator. It is **not a production backup service**, cannot access Render's live database, and does not grant trading or broker access. A real backup policy still requires separate key custody, offsite storage, retention, disaster authorization and restore testing. See [TENANT_BACKUP_REHEARSAL_RUNBOOK.md](TENANT_BACKUP_REHEARSAL_RUNBOOK.md).

**Integrated two-user backend rehearsal.** EdgePilot now tests the full *synthetic* lifecycle for two independent users sharing one HTTPS service: invitation enrollment, separate secure identity sessions, passkey registration options, individual encrypted fake Public keys, fake broker account discovery, verified read-only linking, portfolio isolation, per-account watchlists and inactive monitoring previews, plus selective session revocation. Its test provider rejects every unlisted endpoint, preventing the harness from reaching real Public APIs or submitting orders. **This is not yet two physical devices, native biometrics or two real Public accounts.** The final acceptance objective remains open. See [TWO_DEVICE_SYNTHETIC_ACCEPTANCE_RUNBOOK.md](TWO_DEVICE_SYNTHETIC_ACCEPTANCE_RUNBOOK.md).

## The project vision

EdgePilot is being built around a few durable objectives:

- **One cohesive control center.** Bring portfolio monitoring, market research, historical analysis, observation health, and trading-strategy configuration into a mobile-first interface.
- **Intelligence before execution.** Use market data and historical evidence to evaluate potential decisions without confusing a quote-quality score, backtest, AI response, or paper trade with a proven profitable signal.
- **Capital protection by design.** Keep protected balances, exposure limits, loss limits, position ownership, emergency stops, and explicit execution permissions separate from strategy logic.
- **Independent user ownership.** Ultimately, each person will have their own EdgePilot login and connect their own Public API credential; no user should inherit another person's brokerage connection, history, preferences, or automation activity.
- **Future-ready architecture.** Develop toward a shared, multi-user service and multi-device sign-in without requiring every phone to host an independent backend. This is a design objective, not an assertion that the transition has been completed.
- **A cautious path to automation.** Observe, simulate, validate, reconcile, and audit before considering any live execution. Live trading requires a separate decision and further technical and security work.

EdgePilot is currently being developed for private use, not commercial distribution. Its design anticipates the possibility of broader use later without representing that regulatory, security, brokerage-permission, or distribution requirements have already been satisfied.

## The EdgePilot experience

### Overview: portfolio and system health

The Overview screen serves as the main dashboard for the connected owner account. It can display Public-reported account value, buying power, holdings, saved account-value history, and the application's recorded ledger information. Account-value charts support multiple time windows; snapshots are created only when actual broker data has been retrieved rather than inventing missing history.

The screen also surfaces **Observation Health**: whether an Observe/Paper worker is running, when a scan completed, when a validated quote was last seen, accepted and rejected quote counts, market-session status, and recent warnings. Its foreground display refreshes approximately every two minutes without causing another market scan.

A change in total account value is **not automatically trading profit**. Transfers, outside trading, dividends, and other broker activity can affect account value independently of EdgePilot's own accounting.

### Auto-Trade: strategy planning and paper observation

Auto-Trade is a configuration and experimental simulation workspace, **not an enabled live broker trader**. It provides plan settings, risk profiles, stock/ETF allocation controls, position limits, loss thresholds, engine state, and Observe or Paper operating modes.

Observe mode gathers and records eligible market observations. Paper mode can model hypothetical stock entries and exits from broker-sourced quotes using explicit assumptions about spreads and fees. These are simulated transactions, not broker fills, and their results do not establish forward-looking profitability. The stock paper model checks the regular NYSE trading calendar and fails closed when required market-session information is unavailable.

The architecture anticipates other asset classes, including crypto, but the presence of a configuration option should not be interpreted as a complete live data, settlement, or trading engine for that asset.

### Micro-Trade: small-position strategy economics

Micro-Trade explores how transaction costs, spread, slippage, minimum net gain, position sizing, and risk limits affect small trades. Its scenario evaluator distinguishes gross price movement from estimated net outcomes and expected value.

This is intended to remain useful at different account sizes: an initial small allocation is a proof-of-concept choice, not an architectural ceiling, permanent strategy, or guarantee that tiny trades are economical.

### 15-Minute Markets: short-duration prediction-market research

The 15-Minute workspace investigates eligible short-duration prediction-market events through Public's market-data endpoints. It can examine contract status, YES/NO quotes, spreads, targets, and available event timing, while rejecting expired, halted, incomplete, or inconsistent source data.

The current capability is research-oriented. It does not provide a validated probability forecast, guaranteed executable prices, automatic settlement accounting, or broker order submission.

### More: supporting workspaces

Supporting sections include **Markets**, **AI research**, **Funds & Transfers**, and **Settings**.

Markets provides configurable discovery across sampled brokerage instruments and user watchlists, quote-quality research, historical strategy studies, and walk-forward validation. Funds & Transfers is informational: money movement must still be performed through the brokerage's own supported channels. Settings covers connection management, account choice, risk parameters, appearance, and optional integrations.

The bottom navigation is designed for an Android phone, with dedicated Overview, Auto-Trade, Micro-Trade, 15-Minute, and More destinations.

**Paper Trading Results** in Overview shows virtual cash and unrealized net alongside open simulated positions and up to 50 recent closed paper trades. Review the simulated entry and exit prices, fees, timestamps and net results. The report remains available after pausing or stopping a session. Virtual cash includes the protected portion, and the paper ledger is separate from Public balances and holdings.

The owner can run **Auto-Trade** or **Micro-Trade** in Paper mode when the owner paper worker is ready. Configure equity symbols in Markets and save the master safeguards and engine plan before starting. The first start binds the paper ledger to the verified Public account. Account or credential changes pause execution and require verification and an explicit restart. The worker checks the regular exchange session before processing paper quotes.

## Free-first intelligence architecture — staged implementation

EdgePilot's approved three-layer research strategy is designed for the
private owner, up to ten independently funded private users, and possible
future distribution without rebuilding its core. **Layer 1** is permission-
and freshness-checked provider observations and zero-paid-AI calculations.
**Layer 2** is chronological validation, after-fee/slippage expected-value
scenarios and measured risk-adjusted paper-forward performance.
**Layer 3** is optional explanations/context from AI, constrained by consent,
user-specific budgets and independently secured credentials. AI text cannot
authorize orders, move money or replace verified price facts.

The v0.2.43 code adds a reusable **provider-neutral research interface**
requiring explicit source rights, verified asset coverage, UTC timestamps,
bid/ask, market state and staleness checks. It refuses future-dated or crossed
books, disallows assumed cache/redistribution rights, and makes midpoints
non-executable. Prediction-market scenarios require quoted ask, book depth,
time to expiry, settlement descriptions and all explicitly supplied costs.
An externally claimed chronological held-out probability is an unverified
input—not a calibrated success claim. Free deterministic momentum and
realized-dispersion descriptions are available with no AI requests.

**Implementation status:** This is a locally tested module, not yet a
live data feed, autonomous scanner, scheduled worker, complete prediction
probability estimator or proven trading advantage. Crypto and 15-minute
market access require their own independently confirmed provider rights
and metadata. User-configurable $0 paid AI is a supported product goal;
actual brokerage/data service licensing and continuous operation are not
implied by the existence of this layer. See
[FREE_FIRST_RESEARCH_RUNBOOK.md](FREE_FIRST_RESEARCH_RUNBOOK.md).
Legacy optional AI accounting and future member-owned BYOK budgets will be
improved in separate gated milestones.

**Optional AI is budgeted separately from free research.**
The on-demand legacy owner AI assistant is disabled by default and
never places orders or transmits credentials. v0.2.44 replaces its
previous fixed-$0.20 request hold with an SQLite-serialized,
**model-aware, token-informed** preflight estimate using manually
verified public Standard API text rates for an allowlist of low-cost
OpenAI models. Estimates and reconciled token usage are stored in
integer micro-US-dollar units, with conservative pending/uncertain
holds for timeouts or missing provider usage, no automatic retries,
UTC monthly rollovers and preservation of historical reservations.
The monthly dashboard displays remaining *local* budget, estimated
token spend, blocked requests, and price-check dates. The default
owner budget remains unchanged and **AI remains off** until explicitly
enabled by the owner. Rate snapshots require periodic re-verification
and fail closed when stale; this is **not a provider-side billing cap**.
Separate per-user AI funding and encrypted BYOK remain a future
gated milestone, not a capability of the current owner login.
See [AI_COST_ACCOUNTING_RUNBOOK.md](AI_COST_ACCOUNTING_RUNBOOK.md)
for priced models, assumptions, security boundaries and tests.

## Market data, research, and accounting

**Public connection management.** A signed-in user can choose one of their own encrypted Public connections and explicitly replace its secret key or disconnect it. Both are confirmation-required, account-scoped changes. Replacing a key disables previously verified linked-account records until they are independently reverified; disconnecting EdgePilot does not close the Public brokerage account or revoke keys at Public. Identity and CSRF remain valid only when verified in the same database write transaction as these changes, and the UI removes stale balances, holdings and connection data after a change. All these features remain separately default-off until a controlled multi-user activation. See [TENANT_PUBLIC_CONNECTION_MANAGEMENT_RUNBOOK.md](TENANT_PUBLIC_CONNECTION_MANAGEMENT_RUNBOOK.md).

**Public connection onboarding.** Members who do not yet have a Public account can open Public's official signup from EdgePilot's account screen. Existing Public customers receive a direct link to the official API quickstart and in-product guidance to generate a **secret API key** in Public's Settings > Security > API. EdgePilot asks users to return and enter that key only into their own secure account form. The Android wrapper opens these exact two help pages outside its authenticated WebView; it will not silently navigate to arbitrary external hosts or attach credentials to URLs. This guided enrollment is separate from EdgePilot identity registration and does not grant broker authorization or activate trading.

**Brokerage connectivity.** The owner-facing backend can connect to Public through server-managed credentials, retrieve supported account and portfolio information, and fetch available market data. Broker secrets belong on the backend, not inside the Android APK or browser storage. Data availability, rate limits, endpoint behavior, and the permissions granted to a Public credential remain governed by the provider.

**Read-only synchronization.** EdgePilot can capture paginated brokerage transaction history and observed order details, deduplicate provider records, and flag changes or decreases for review. An alert is not proof that EdgePilot executed a trade or that a human manually sold a position. Missing order identifiers and incomplete fee evidence prevent arbitrary attribution of an outside trade to EdgePilot's realized P&L.

**Market discovery.** Automatic Discovery samples supported equity instruments and eligible prediction events; Hybrid mode combines those sources with the user's watchlist; Watchlist Only restricts the universe to explicit selections. This is bounded sampling, not a claim to continuously scan every listed instrument.

**Historical strategy research.** The research tools accept supported historical CSV inputs and can retrieve Public daily stock/ETF bars. They provide a baseline momentum study, chronological training/held-out evaluation, modeled costs, return and drawdown statistics, and expanding-window walk-forward analysis. Results are retrospective and sensitive to assumptions, data quality, corporate actions, and changing market regimes.

**Optional AI analysis.** The built-in OpenAI research path is opt-in and disabled by default. It receives only research context explicitly submitted by the user; its API key is configured on the backend. It cannot submit broker orders, transfer funds, bypass risk controls, or turn an AI opinion into execution authorization. Any local request-budget reservation is not a provider-enforced billing ceiling. A separate private read-only ChatGPT connector remains a future, independently optional integration rather than an active default.

## Architecture

EdgePilot currently consists of a hosted web application, a Python backend, persistent storage, and an Android shell:

~~~text
Android test app (WebView)     Installable browser PWA
            \                       /
             \      HTTPS          /
              v                   v
                 Flask backend
              /       |        \
       Public API   SQLite    Optional AI API
       read paths   records   research only
              \
        Observe / Paper worker
        (no broker execution)
~~~

- **Frontend:** Responsive HTML, CSS, and JavaScript delivered by Flask, with a PWA manifest and local app icons. The current Android application is a WebView wrapper of the hosted interface rather than an offline, fully native trading client.
- **Backend:** Python 3.12, Flask, requests, and internal engine modules covering market data, brokerage evidence, settings, risk calculations, simulation, authentication, observation, and research.
- **Persistence:** SQLite on a persistent server volume for the existing personal deployment. Durable storage, secret management, and tested backup/restore procedures are essential for hosted operation.
- **Hosting:** Docker and a Render Blueprint are included. The present service runs a single-owner backend and an experimental Observe/Paper worker, with SQLite leases to reduce duplicate work. This is not yet a horizontally scaled, independently durable trading-worker system.
- **Android:** Gradle-based test APK project under the android directory. The debug APK loads the approved HTTPS site, never bundles Public credentials, and now prepares WebView for native Credential Manager-backed WebAuthn on supported devices. A verified app-signing certificate and Digital Asset Links association are still prerequisites for real passkey operation.
- **Continuous integration:** GitHub Actions runs backend unit/HTTP tests, Python compilation checks, JavaScript syntax validation, and a separate Android debug-build workflow.

The principal source directories are **backend/** (server, engines, tests, and web assets), **android/** (Android wrapper), and **.github/workflows/** (CI and APK generation).

**Per-user AI funding and privacy (in development).** EdgePilot's
future shared backend is designed for a no-paid-AI mode, independently
funded **bring-your-own-provider-key** mode, and a reserved managed-credit
option that cannot be activated until billing is separately approved.
The new v0.2.45 **dormant** per-member AI vault stores each member's
encrypted provider key with a dedicated AI encryption key, user-bound
ownership metadata, independent analysis-depth preference and precise
monthly local budget. Ten-member synthetic tests exercise concurrent,
cross-user-isolated admissions, CSRF/session revocation and encrypted key
rotation; a friend cannot use the owner's AI credential by default.
The managed-credit mode is refused, not sold. No HTTP API or live OpenAI
provider execution is connected to this vault yet: actual BYOK setup,
commercial tiers, credit purchases and real account billing remain
disabled. See [TENANT_AI_BYOK_BUDGET_RUNBOOK.md](TENANT_AI_BYOK_BUDGET_RUNBOOK.md)
for limitations and acceptance.

**Licensed public-research reuse (dormant v0.2.46).** A small, bounded
internal cache now demonstrates how ten independently authenticated members
could reuse one **non-personal** technical feature without repeating market
computations or making AI calls. It enforces independent provider rights to
analyze, cache, redistribute and cover the instrument, rejects stale/future
and malformed quote evidence, and requires an independently linked Public
account plus that member's own stock/ETF watchlist before reading a feature.
The feature is a reference-only quoted spread, **not an executable quote,
trading recommendation, calibrated prediction or evidence of profits**.
Crypto and 15-minute prediction per-user previews stay unavailable until
actual coverage, rights and account entitlements can be confirmed. No
provider rights are claimed to be approved merely because synthetic tests
pass. The cache is not wired to real providers, HTTP routes, a worker,
paid AI, or production flags. See [SHARED_RESEARCH_CACHE_RUNBOOK.md](SHARED_RESEARCH_CACHE_RUNBOOK.md).

**Cost-aware continuous-intelligence design (dormant v0.2.47).**
A quota-aware, provider-neutral planner can now produce a research-only
*proposal* to sample verified market data more efficiently. It checks
current analysis and coverage rights, per-member entitlements, explicit
provider quotas, backoff, known market sessions, freshness and prediction
contract expiry. When redistribution rights and central access are
affirmatively verified, ten eligible users may be represented by one
shared prospective market-data request; otherwise any proposed reads
remain independently authorized and quota-isolated per member.
There is no blanket promise of free real-time data or universal 15-minute
market access. This planner does not call a data provider, start a scanner,
charge AI tokens, authenticate a live user or authorize a trade.
See [ADAPTIVE_RESEARCH_PLANNER_RUNBOOK.md](ADAPTIVE_RESEARCH_PLANNER_RUNBOOK.md).

**Evidence-first optional AI evaluation (dormant v0.2.48).**
A new offline, matched forward-study evaluator can compare a zero-paid-AI
forecast baseline with an independently validated AI-assisted model on
identical binary outcomes, while attributing *measured* optional AI cost
in microUSD. It rejects future information, unverified settlements,
unknown AI usage, mixed event definitions and account-private input.
The resulting Brier-score difference is a **description of forecast
quality, not a trading profit, causal AI advantage or guaranteed
risk-adjusted return**. It cannot spend tokens, ask a model, submit
orders or approve automation. Real provider outcomes, true forward
evidence and net-after-trading-cost validation are still necessary.
See [PAIRED_RESEARCH_AUDIT_RUNBOOK.md](PAIRED_RESEARCH_AUDIT_RUNBOOK.md).

**Future commercial entitlement separation (dormant v0.2.49).**
The shared-identity architecture now keeps an independently authenticated
member's *requested* Free/Plus/Pro/Custom concept distinct from granted
capabilities, BYOK API bills, local AI limits, market-data rights and
brokerage actions. Selecting a proposed tier does not activate it: all
effective tiers remain Free, no subscription or payment can be processed,
and no premium feature can be unlocked. Names and possible pricing are
exploratory, not announced plans. Any eventual commercial release still
needs verified licensing, unit economics, legal/policy and Google Play
review, including the restrictions that may affect 15-minute YES/NO
prediction-market functionality. See
[TENANT_TIER_INTENT_RUNBOOK.md](TENANT_TIER_INTENT_RUNBOOK.md).

**AI overage attribution (dormant v0.2.50).**
When trusted measured AI usage exceeds a member's conservative local
preflight reservation, the isolated cost ledger no longer treats the
request as a normally completed cheap call: it records the larger
amount as uncertain attributed cost and reduces that member's remaining
local budget accordingly. Missing actual usage continues to hold its
reservation. Other members' budgets and keys remain separate.
This protects local accounting in synthetic tests but **does not
establish a provider-enforced spending cap, actual AI execution,
completed billing integration or proof of research usefulness**.
See [TENANT_AI_OVERAGE_RECONCILIATION_RUNBOOK.md](TENANT_AI_OVERAGE_RECONCILIATION_RUNBOOK.md).

**Isolated Android passkey staging preparation (v0.2.51).**
A deliberately **not deployed** Render service proposal now specifies a
separate staging hostname, independently installed Android package and
disposable test database, with no owner login token, Public credential,
payment, AI provider secret or trading access. It is checked by
fail-closed automated tests that reject production service references,
auto-deploy, substituted paid plans and unsafe environment settings.
This preparation does **not** create a new Render service, spend money,
configure DNS, install a staging APK or prove passkeys work on physical
Android phones. Render Free compute has usage-based overage exposure and
an ephemeral filesystem; final hosting/billing review and separate
approval of any additional charges remain required. See
[STAGING_RENDER_COST_APPROVAL_RUNBOOK.md](STAGING_RENDER_COST_APPROVAL_RUNBOOK.md).

**Separate private Android staging environment.** A new **Free** Render
staging service now runs independently of the owner's existing
EdgePilot application, with its own disposable test data, an independently
verified public Android signing certificate and no brokerage secrets,
trading, fund transfers, paid AI or background trading workers.
It uses a distinct Android package that will install side by side
with the working owner app. This is a backend **startup milestone**:
the staging custom hostname still requires a DNS record and HTTPS
verification, the manual staging APK has not been signed or installed,
and physical passkeys and independent live Public accounts have
not been accepted. Render Free's ephemeral storage is unsuitable for
durable brokerage identities. See
[STAGING_RENDER_LIVE_CHECKPOINT.md](STAGING_RENDER_LIVE_CHECKPOINT.md)
for what is verified and what still needs an operator action.

**Android staging signed build safety.** The private staging APK is
built through a manual-only, signed GitHub workflow. After a failed
first attempt on a phone due to an accidental trailing hostname space,
the workflow now normalizes only surrounding whitespace, then
strictly validates the owned staging host and builds against that
same validated value. The rejected run did not produce a signed APK;
a new authorized manual workflow run and real device verification
remain required.

**Staging account activation for two private test users.** The
isolated Android staging homepage now opens EdgePilot Accounts directly,
rather than the legacy personal-dashboard token login. A separately
key-protected operator screen supports exactly two one-time invitations
for disposable, synthetic member identities. Public brokerage and
orders remain disabled, and production's owner dashboard is unchanged.
The operator key is never checked into source or included in an APK;
its SHA-256 digest is configured only in the Free staging backend.
The signed staging APK, physical biometric sign-in and durable two-user
Public accounts are **not** completed by this software alone. See
[STAGING_OPERATOR_INVITATIONS_RUNBOOK.md](STAGING_OPERATOR_INVITATIONS_RUNBOOK.md).

**Android staging APK ready for installation (November 11, 2026).**
The separate `EdgePilot Staging` Android package is now successfully
assembled and permanently signed through a manual GitHub Actions run
[#43013142566](https://github.com/BelenosCreations/edgepilot-personal/actions/runs/43013142566).
The archived APK artifact was independently downloaded and inspected:
its package is `com.edgepilot.mobile.staging`, version
`0.19.17-staging`, the embedded hostname is the separate staging
domain, and the Android v2 certificate matches the approved public
signing fingerprint. The production `com.edgepilot.mobile` package is
not replaced, and no real trading credentials are included. The test
APK has **not yet been installed or exercised on real phones**;
WebAuthn/biometric acceptance and independent Public accounts remain
open. The staged server still uses disposable synthetic storage.

**Isolated Android passkey compatibility.** Device testing exposed a
registration verification error despite a successfully authenticated
synthetic member. Android's signed-app WebAuthn origin can differ from
a website HTTPS origin; EdgePilot's isolated staging verifier now
supports only those two **explicitly pinned** origins, using the
independently verified public signing certificate. Production remains
website-origin-only, and biometric success on an actual phone
still requires retesting after isolated staging deployment.
Nothing in this change enables real Public accounts or trading.

**Passkey status and management in the account screen.**
EdgePilot's signed-in account view now verifies the number of active
passkeys belonging to the member rather than always prompting to add
another. When enrolled, it displays a confirmed passkey-enabled state
and count; the Account Security section lists registration dates and
offers optional additional passkeys or per-passkey revocation. Removing
a passkey revokes all active sessions for only that EdgePilot member;
password authentication remains available. This server-side removal
does not erase the stored passkey in an external credential manager.
No device-identifying information or biometrics are stored or
invented in the list. Brokerage and autonomous execution remain
disabled on isolated staging. The two-physical-phone, independent
Public account acceptance is still subject to real-device tests
and durable infrastructure.

**Verified signed Android staging passkey test.** A test user on the
installed Android staging application successfully completed
passwordless passkey enrollment and then reported successfully
signing out and back in via their credential provider. The new
account screen also correctly switched from “Set up biometric
login” to “Passkey login enabled — 1 passkey registered.”
This is a user-confirmed **one-device synthetic identity test**,
not yet the two-separate-phone acceptance target.

**Persistence is the next gated milestone.** Render Free staging uses
an ephemeral SQLite database, which already reset both synthetic
accounts during a deployment. A [staging persistence decision and
cost runbook](STAGING_PERSISTENCE_DECISION_V0257.md) describes a
separate paid web instance and disk option (approximately $7.25
additional per month before overages), alternatives and migration
checks. No paid upgrade or real broker data has been authorized.
The existing production owner app and backend remain separate.

## Multi-user accounts and biometric sign-in

The intended destination is **one EdgePilot platform with distinct, independently authenticated users**. Each user will sign in to EdgePilot, provide their own Public API credential through a secure flow, and see only their authorized linked accounts and corresponding records. Different Android devices must be able to operate with different users and different Public accounts without sharing account selection, brokerage credentials, history, strategy settings, or monitoring state.

A full implementation requires:

1. Secure onboarding, individual accounts, account recovery, and independently revocable sessions.
2. Server-side encrypted Public connections owned by the authenticated user, with verified broker-account binding and safe credential rotation.
3. Tenant/account authorization on every API request, database query, worker task, cache entry, notification, backup, restore, and migration.
4. Passkey-capable sign-in using WebAuthn, Android Credential Manager, and verified application/website association. Phone biometrics or device PIN verify the user locally; the backend should not store biometric images.
5. Real end-to-end validation with two separate devices, identities, and independently connected Public accounts before declaring the multi-user development stage complete.

**Where this stands now:** Separate identity sessions and invitation-only signup, tenant-owned encrypted Public keys, gated read-only Public account access, and cryptographically verified WebAuthn endpoints are implemented behind independent feature flags. The /account screen includes password, invitation, passkey, key entry, verified account linking and read-only portfolio viewing; the Android WebView can request native Web Authentication on supported devices. Actual biometric passkey enrollment still requires a verified app-signing certificate, Digital Asset Links, a controlled pilot and independent device testing. Production tenant cutover, account-scoped background workers, recovery and two-device acceptance testing are **not complete**.

The tenant vault can be enabled only behind explicit server-side feature gates; storing an unverified credential there does not connect or verify a brokerage account. Synthetic multi-user tests are not equivalent to an activated shared platform. The existing owner connection must never be silently assigned to another user.

The development plan assumes that multi-user Public API integration may be engineered, but that assumption is **not** a statement that Public has approved such use. Applicable provider terms must be checked before external multi-user operation or distribution.

## Security and operational boundaries

Security is a governing constraint, not a marketing claim.

- **No real-money execution:** Production broker order submission, autonomous live trading, deposits, and withdrawals remain disabled. Observe and Paper are not permission to trade.
- **Server-managed credentials:** Public and optional AI secrets must never be committed to Git, embedded in APK files, pasted into support messages, or exposed through client logs. Existing personal brokerage credentials are encrypted server-side where configured, using a separately managed encryption key.
- **Authenticated sessions:** The owner-facing application uses HTTPS, secure server-side sessions, and same-origin/CSRF protections for protected operations. The separately gated multi-user sessions cannot authorize legacy owner endpoints. Members can securely change a known password and invalidate all their own active sessions; forgotten-password recovery is a separate, unfinished requirement.
- **Explicit user and account scope:** Future brokerage data access, credential decryption, automation work, and history restoration must be authorized for the authenticated owner and intended account; merely knowing an account identifier is insufficient.
- **Fail-closed research and simulation:** Missing quotes, incomplete transaction evidence, revoked credentials, unknown market schedules, and failed checks should not produce invented market data, fabricated gains, or an executable approval.
- **Emergency and rate-control research:** The repository includes synthetic account-scoped leases, budgets, stops, and work-stage fencing tests. Many of these are deliberately disconnected from production. Their successful tests are **not** evidence of a distributed, production-safe stop or broker-side cancellation mechanism.
- **Private operation:** A debug APK or reachable HTTPS endpoint is not a security audit. Strong hosting controls, backups, monitoring, credential rotation, and review of broker permissions remain the operator's responsibility.

A Public API credential can have capabilities broader than the read-only behavior exposed by EdgePilot. Treat it as sensitive even while the app refuses to place trades. Consult [SECURITY.md](SECURITY.md) and the relevant runbooks before changing server flags or attaching credentials.

## Development and testing

The repository can be tested without connecting a real Public account or enabling execution.

From the repository root, install the backend dependencies in a Python 3.12 environment and run:

~~~bash
python -m pip install -r backend/requirements.txt
cd backend
python -m unittest discover -s tests -v
~~~

CI additionally checks Python compilation and the legacy and account-login JavaScript syntax. Android changes are independently built as a debug APK in a separate workflow. The inactive multi-user and broker-safety modules have separate synthetic/negative tests to exercise isolation, malformed requests, revoked access, stale operations, and failure handling. Passing automated tests does not replace real brokerage-contract verification or mobile-device acceptance testing.

The included **render.yaml** and **backend/Dockerfile** describe the private hosted service. Deployment requires HTTPS, durable data storage, and securely configured server environment variables. Do not put live credentials in the repository or use sample configuration as a security guarantee. See [PHONE_DEPLOYMENT.md](PHONE_DEPLOYMENT.md) for the historical phone-oriented setup guide; some of its steps describe earlier versions and should be checked against current security requirements before use.

For a test APK, see [APK_TESTING.md](APK_TESTING.md). The hosted site can update without replacing the APK, while Android launcher/native changes require a new build. The APK is a development artifact, not a Play Store-ready application.

## Direction of development

The near-term priority is to finish independently usable user accounts on different devices with separate Public connections, while maintaining a firm boundary from the current single-owner deployment. The next major work is secure onboarding and recovery, Android passkey integration, production-safe tenant migration, verified account ownership, read-only multi-user broker access, and comprehensive cross-user and backup isolation tests.

Beyond that foundation, EdgePilot's longer-term work includes stronger historical and live-data validation, research quality measurement, credible simulated execution and reconciliation, robust independent worker infrastructure, and production-grade risk enforcement. Any possible future live trading needs separately approved functionality, execution provenance, fee-aware accounting, broker-side safeguards, operational controls, and independent end-to-end testing; it is **not** unlocked by completing the multi-user stage.

## Documentation

This README explains **what EdgePilot is**, the capabilities of the system, its intended architecture, and the boundaries of the current development stage. Detailed implementation decisions and operating procedures are maintained separately:

- [CHANGELOG.md](CHANGELOG.md) — chronological changes, release validation, and limitations.
- [SECURITY.md](SECURITY.md) — private-instance authentication, secrets, and known security considerations.
- [TENANCY_MIGRATION_PLAN.md](TENANCY_MIGRATION_PLAN.md) — shared-user architecture, migration, and rollback prerequisites.
- [TENANT_PASSKEY_SHARED_PLATFORM_RUNBOOK.md](TENANT_PASSKEY_SHARED_PLATFORM_RUNBOOK.md) — identity and biometric/passkey integration requirements.
- [TENANT_PUBLIC_VAULT_RUNBOOK.md](TENANT_PUBLIC_VAULT_RUNBOOK.md) — user-owned encrypted Public credential lifecycle and inactive integration status.
- [TENANT_PASSWORD_CHANGE_RUNBOOK.md](TENANT_PASSWORD_CHANGE_RUNBOOK.md) — password security, all-device session revocation, and recovery limits.
- [TENANT_PUBLIC_READONLY_PREFLIGHT_RUNBOOK.md](TENANT_PUBLIC_READONLY_PREFLIGHT_RUNBOOK.md) — Public API authorization and read-only readiness boundaries.
- [TENANT_PUBLIC_DURABLE_SAFETY_REHEARSAL_RUNBOOK.md](TENANT_PUBLIC_DURABLE_SAFETY_REHEARSAL_RUNBOOK.md) and [TENANT_PUBLIC_OFFLINE_WORK_FENCING_RUNBOOK.md](TENANT_PUBLIC_OFFLINE_WORK_FENCING_RUNBOOK.md) — synthetic stop, lease, and work-stage safety testing.
- [APK_TESTING.md](APK_TESTING.md) — Android test build and installation information.

## Important disclaimer

EdgePilot is experimental software for portfolio visibility and research. Its analysis, simulations, strategy settings, and AI outputs are not investment advice or promises of returns. Historical backtests and simulated trades are not live results. Brokerage access and eventual use by multiple independent users remain subject to applicable provider agreements, security requirements, and law.

**The README describes the project. Version-by-version development history belongs in the [changelog](CHANGELOG.md).**

## Public GitHub source, private operational data

On November 12, 2026, the source repository became **public** following reviewed PR #102 and a passing historical credential-pattern preflight, application tests, unsigned Android test build, and merged-main tests. **Public GitHub visibility does not publish Render databases, user accounts, brokerage credentials, offline recovery keys, or Android signing material.** The verification uses heuristics and does not replace ongoing reviews of logs, artifacts, public history or provider access.

The development workflows use standard GitHub-hosted runners, avoid redundant full-history scans for every small change, and reduce unsigned PR APK artifact retention. Manual signed Android workflows remain constrained to the trusted main branch, but their resulting artifacts should not be assumed private merely because the workflow name says *private*.

See [Public repository safeguards](PUBLIC_REPOSITORY_READINESS.md) for current controls and remaining operator checks. Publication does not enable new family users, Public portfolio access, live or autonomous trading, bank transfers, paid hosting, or public distribution of account data.
