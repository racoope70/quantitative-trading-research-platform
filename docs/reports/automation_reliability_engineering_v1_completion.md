# QTRP Automation Reliability Engineering V1 — Technical Completion

**Document role:** Non-authorizing, bounded NONPRODUCTION engineering completion reference. This report records previously accepted evidence; it does not initiate work, control scientific state, amend the canonical runtime, or approve publication, source promotion, deployment, protected access, or REAL execution.

**Engineering disposition:** `ACCEPTED_BOUNDED_NONPRODUCTION_ENGINEERING`. **Source-promotion disposition:** `CLOSED_WITH_ACCEPTED_PARTIAL_TARGET_RECONCILIATION` under Owner-selected `OPTION_A__RETAIN_ACCEPTED_NONPRODUCTION_CAPSULE`.

## Assessment and decisions

The separately authorized **Engineering Gap Assessment V1** was completed and accepted as a bounded engineering investigation, with ADMIN recommending `ACCEPT_WITH_MINIMAL_IMPROVEMENTS`. Its findings included the post-registration attempt-absence guard conflict, insufficient earlier full-lifecycle native integration evidence, incomplete demonstrated terminal failure handling, and unresolved original A0011 native exit code 1. Accepted refinements focused on durable attempt registration and replay resistance, genuine synthetic native-path integration, and distinct criteria for handled failures versus interruptions. Those findings led to an authorized NONPRODUCTION Implementation V1, independently reviewed and Owner-accepted **only within the source/runtime/fixture identities and interfaces actually tested**.

## Accepted corrections in the NONPRODUCTION source

| ID | Supported change | Source reference and qualification boundary |
|---|---|---|
| **C1 — Phase-specific guard** | Initial engine construction rejects an already-existing attempt; legitimate post-registration read-only verification no longer repeats the initial absence predicate. | `candidate/real_candidate/engine_v1.py` and relevant read-only verification interface. Earlier isolated guard qualification: **33/33 synthetic PASS**, separate from final Implementation V1. |
| **C2 — Initial admission** | Reject an existing attempt before irreversible authorization consumption and native dispatch. Preserve exclusive durable registration/claim/replay controls. | `candidate/owner_authorization.py`; the accepted source's `U0012/A0011` selector is **not** a generic future-attempt selector. |
| **C3 — Process-start accounting** | Use the existing schema-validated native capture timing receipt's `popen_return_ns` to distinguish successful `Popen` return from OS process-creation rejection. | `candidate/real_candidate/policy_b_proof_v1.py` with `capture_v1.py`; the observation is trusted only within the qualified synthetic supervisor boundary. |

These corrections were demonstrated on the accepted NONPRODUCTION capsule; they were **not** installed or independently qualified in the original REAL runtime.

## Accepted final-source synthetic qualification

**27/27 selected final-source cases PASS** over T1–T9. They exercised an actual trusted synthetic Python child (not a mock-only positive case) and the qualified NONPRODUCTION authorization, captured native process, scientific/Policy B validation, staging, checkpoint, journal and terminal interfaces.

- **Successful lifecycle:** complete **25 synthetic records**, accepted and frozen through the qualified path; no U0013.
- **Native failure and rejection:** nonzero child return, process-creation rejection, timeout/output-cap failures, malformed or incomplete synthetic scientific records and Policy B violations fail closed; invalid outputs do not become accepted records.
- **Authorization and consistency:** consumption and competing admission/registration prevent duplicate native dispatch; replay and cold restart reject reuse; predecessor, journal and checkpoint rules remain enforced within the tested synthetic lifecycle.
- **Failure versus interruption:** ordinary handled failures can write a truthful durable `CONTROLLED_STOP` if process-local finalization authority remains available. Interruptions at consequential transitions may leave the terminal journal **incomplete**; last trustworthy state is retained, and consumed authority is never reconstructed.

Earlier failed or incomplete engineering iterations remain recorded and are not counted as final-source passing cases. The test harness watchdog adjustment was NONPRODUCTION test infrastructure only, not evidence of a changed REAL process timeout. The accepted nonproduction isolation guards are **not** OS-wide confinement.

## Evidence provenance and independent-review limits

**Accepted implementation archive:** `AUTOMATION_RELIABILITY_ENGINEERING_IMPLEMENTATION_V1_EVIDENCE.zip`  
**Archive SHA-256:** `ada0e352e6a22703040252aa84382efd3f9d13ca7e733f993d7406bb97dfbde5`

Relevant archived nonprotected records include `CONSOLIDATED_ENGINEERING_RETURN.md`, `evidence/FINAL_APPLICATION_SOURCE_IDENTITIES.json`, `evidence/CONSOLIDATED_TEST_RESULTS.json`, final-source `evidence/LIFECYCLE_*.json` receipts, and `evidence/FINAL_REPOSITORY_PRESERVATION.json`. MAIN's independent archive review reconciled **255/255 archive members**, **64/64 accepted source identities**, and **27/27 selected final-source results**. This was an independent **package/static evidence review**, not a fresh execution on the Owner's Mac. Direct runtime observations and preservation receipts originated with local Codex; no independent OS-wide isolation claim is made.

The subsequent read-only source-promotion reconciliation verified accepted reference relationships and found **no controlling designation for a separate intended integration destination**. The Owner then selected Option A to retain the accepted prospective NONPRODUCTION capsule; C1–C3 already exist there, so retaining it requires no duplicate behavioral patch. No canonical source promotion, REAL installation or release-pin regeneration is implied. Exact release/source identities for any later separately authorized target must be derived from **that** target, not copied from the synthetic capsule.

## Remaining scientific, REAL and authorization limits

- Original `Batch0004 / Primary / S05 / U0012 / Attempt11` is **PERMANENT_CONTROLLED_STOP**. Historical U0001–U0011 comprise **275 accepted REAL records**; Attempt11 added **zero**. The consumed A0011 authority is nonreusable; original recovery is closed, and historical P4/P10 reconstruction remains closed/unresolved.
- Original A0011 native exit code **1** remains unexplained; its terminal finalization is **incomplete**. The 27 synthetic passes do not diagnose or retroactively repair it.
- Original REAL native-executor success, original REAL-source `BoundCheckpointEngine` constructor behavior, installed REAL compatibility, OS-wide isolation, scientific acceptance, and REAL execution readiness are **not established**.
- Engineering acceptance, scientific acceptance, source integration, deployment readiness and single-use REAL authorization are **distinct**. U0013 remains prohibited. Proposed `BATCH0004_U0012_A0012_PROSPECTIVE_READINESS_V1` is deferred and **not authorized** by this documentation completion.

This record is a concise retrospective companion to the [nonauthorizing engineering approach](../workflows/automation_reliability_engineering_reference.md). It provides no new implementation, publication or operating authority.

## Later Phase C connected synthetic batch milestone — 2026-11-20

The separately Owner-accepted `QTRP_ONE_CONNECTED_SYNTHETIC_25_RECORD_BATCH_NP_V1` milestone demonstrated **PASS within the tested isolated NONPRODUCTION scope**: one genuine synthetic Python child executed via `run_codex_executor`, with 25 ordered records, Policy B scientific validation, staged proof, required native persistence, independent recovery, checkpoint advancement, verified terminal and replay rejection. N01–N04 **PASS within their tested limits**, covering required persistence failure, scientific/proof rejection, incomplete checkpoint/result/terminal state and fresh-interpreter replay denial. Nine test-group executions produced eight passing groups and one retained initial test-injection error subsequently corrected; no unresolved test failures.

**Accepted NP source revision:** `92e74bca2370fc836b14128f94d30a82163a6d9ddd9e5a7bf7b1dbe256248643`. **Accepted Owner-private evidence ZIP SHA-256:** `5df6b58a2ec9c04691c7dc54ca870b61bc5012b224c4f38224dd0dc3c2d32af3`. These identities reference private evidence; no source, runtime, protected data or custody contents are published here.

**Limits:** The V3 adapter and actual REAL provider were **not** connected-qualified; deterministic injected faults do not prove arbitrary crash durability. D03 target/history, D01 selected deployment/runtime and D02 current preparation-instance equality remain **OUTSTANDING**. Gate 0C and REAL A0012 remain **NOT AUTHORIZED**; U0013 is **PROHIBITED**. This retrospective note does not supersede earlier C1–C3 evidence or grant source promotion, installation or execution authority.

## Subsequent D01 / D03 prospective engineering — accepted 2026-11-22

Following the earlier milestones above, D02 original-U0012 preparation was accepted **with exact limits and closed**. D01 synthetic isolation/native-representative work was accepted within its scope; the single bounded native version diagnostic ended `CONTAINED_TIMEOUT__ZERO_OUTPUT__CLEANUP_VERIFIED`. Its allowance is exhausted, and actual provider startup/events/scientific execution remain **not established**. No diagnosis of the historical Attempt 11 exit cause follows from this result.

Owner-accepted isolated D03 engineering includes the 66-file D1–D4 case (11/11 focused PASS), a 67-file constructor/transport/Policy B interface derivative (9/9 focused PASS), and a corrected 67-file runtime/checkpoint/publication-root derivative (7/7 focused PASS, including one affected offline Policy B regression). The final NONPRODUCTION revision is `e16d6740fc3ea7f00e57f8bced78eedd3f940ee5e1d30a4421812521caece6e2`; release `7a7f545599a051466ca9b70bc28b44cc6aaf9a96bff0cd0891d80467a68d7108`; compatibility `8199f62efb788055f1104476bf75a140e0dc76a5ebb81644e1a27e059b7a2630`; initial/successor phase closure `d069a9e0e1d037eb61125ae147356288eb3f3d503df4e6e1d15ab21c57bfa8e0`. These are **not** installed REAL identities. Qualified R/C/P mapping routes runtime evidence under R, state/head/fixed journal under C = R/checkpoint, and publication modeling under separate P. The synthetic Policy B path remains nonaccepting and cannot issue REAL proof.

**Preservation caveat:** A setup/helper error rewrote eight accepted NONPRODUCTION parent source files with identical bytes but changed timestamps, plus two same-byte parent helper/evidence artifacts. The Owner accepted the exception for task closure, **not** full filesystem-metadata preservation or future cross-workspace write permission. Incident receipts remain Owner-private; timestamps were not restored.

**Design and holds at 2026-11-22:** The Owner approved the independent namespace `PRIMARY_S05_U0012_INDEPENDENT_V1`, immutable 275-record predecessor references, genesis 0 / PENDING / zero attempts, fixed one-use journal, and R/C/P design. Nonapplied D1–D4 allocation, current P4, operating/publisher/consumer/attestor custody and source-release appointment instruments were accepted. Actual REAL ordinal, custody, initial state, installed source/phase and native provider provenance remained unestablished at that milestone. R1–R7 REAL-specific interface work then required a separately bounded authorization after source-release responsibility was selected. Original Attempt 11 remained permanently stopped; Gate 0C and REAL A0012 remained unauthorized, and U0013 remained prohibited. Subsequent accepted engineering and current holds are recorded below; the earlier dated findings remain historical evidence.

## Accepted D3 operating configuration and D1 identity engineering — 2026-11-24

This dated milestone is retained unchanged in scope. The [final consolidated closure](#accepted-final-consolidated-nonproduction-engineering--2026-11-27) records later engineering acceptance and supersedes its proposed-policy status; historical receipts and findings are not rewritten.

The controlling `QTRP_D3_D1_ACCEPTED_MILESTONE_DOCUMENTATION_V1` direction records MANAGING's final technical acceptance and the effective Owner documentation authorization. R1–R7 NONPRODUCTION engineering is accepted at **20/20**; D3 operating configuration is **CLOSED**, UID502 case compatibility is accepted, post-D3 qualification is accepted at **16/16**, and D1 prospective identity engineering is accepted and **CLOSED at 21/21**. Archived pre-review fields such as `AWAIT_REVIEW` retain their historical meaning; the accepted evidence was not rewritten. These results were reused for this documentation transaction without repeating engineering or allocation discovery.

**Operating model:** OWNER retains final authority for material decisions, allocation issuance, privileged authorization and REAL execution. MANAGING is the ChatGPT technical coordinator, independent reviewer, acceptance reviewer and escalation point. Codex is MAIN_ENGINEER and continues routine authorized technical corrections within scope, returning directly to MANAGING; no separate MAIN ChatGPT handoff is required. Repository review, scientific independence, evidence integrity and authorization controls remain effective.

### D3 OS configuration and post-D3 compatibility

Accepted D3 evidence records bounded **actual UID502/GID502** inert-process credentials, separate session/bootstrap observations, permitted inert R/C operations, and denied access to the separate publication, source and Owner-evidence domains. Privilege-denial and cleanup checks passed within the recorded scope. The noninteractive account configuration and R/C/P separation are established OS engineering evidence; no REAL runtime was installed, no REAL checkpoint/state or authority was initialized, and no provider was invoked. These observations establish only the exercised permissions and controls, with no general OS-wide security guarantee.

The post-D3 69-file parent revision `261c524378ee856a2c7cab9862532e74d314fe87f4076a4cc2a04cec13ff7a4a` qualified **16/16** groups: 13 directly on final source and three unchanged groups retained with dependency/test equivalence evidence. It binds the accepted UID502 reference through the isolated compatibility interfaces. Those source tests ran as UID501; their model/fixture identity checks are distinct from D3's actual UID502 OS observations. Historical UID501 protections remain intact.

### D1 exact source and contract

| Accepted NONPRODUCTION identity | SHA-256 |
| --- | --- |
| Parent revision | `261c524378ee856a2c7cab9862532e74d314fe87f4076a4cc2a04cec13ff7a4a` |
| D1 derivative revision | `6168c3bdc79118186884625ac38a9ffd46dccafea956dacf0b22494e386145f0` |
| Release | `fd145b2fbaebfc5d67f8954154c6b8508fbc297e4e9f97e9829145785edc2256` |
| Compatibility | `e5af14eb29fff3eecfad7939ebffe9e44ae3a26189c373098e58fa5c0190dec5` |
| Initial/successor phase closure | `fa2b9060c0d14c91778512dae5bec059dea4fa876c0175f5186f10e13348b7cd` |

The derivative contains **69 source files: 11 changed, 58 byte-identical**, with no added/removed source files. All lengths/hashes and the canonical revision were verified; each phase binds the complete 68-member set excluding the closure's externally pinned own bytes. Seventeen loaded module origins were checked, **118 historical function ASTs** were preserved, and **51 Python source compilation checks** passed. The historical conditional phase pin `5026c3a71bd5da633d6288ef5269449800f7944bca3b9a9ce6205dd909125160` remains unchanged. These are accepted NONPRODUCTION source identities, not an accepted REAL release or installation.

`QTRP_PROSPECTIVE_REAL_IDENTITY_V1` provides a closed, canonical UTF-8 JSON representation with sorted compact keys and one LF. It binds explicit instance/namespace/allocation/domain/ordinal/discriminator fields, predecessor and operating-case acceptance identities, and policy/inventory/allocation/reservation evidence references. Parsing establishes syntax only. Within the isolated NONPRODUCTION path, the same externally selected identity reaches publication, inert consumption, execution context, cwd, case/state binding, predispatch and validation. The explicit allocation coordinate is separate from zero local history and local attempt sequence one; no ordinal is derived from Attempt 11, A0012 or historical counts. The old NP wire and historical REAL publication 10/9, 11/10 and execution-count 9/10 behavior remain preserved. Actual prospective REAL admission remains unestablished.

### Qualification, preservation and exact limits

**21/21 unique focused groups PASS** on the final derivative source. RUN2 passed 20/21; RUN3 passed the two affected methods, with the other 19 methods/helpers unchanged by AST comparison and identical final source across both runs. Failed runs and exact source/harness snapshots are retained. RUN1 exposed one validation call still using the old fixture ordinal and one incorrect test exception class; both were corrected. RUN2's remaining test expected a historical fixed-source metadata guard to admit the new workspace. The final regression verifies that the unchanged guard rejects it, then uses a measured fixture-only metadata callback to exercise the unchanged historical count/cwd logic. This is not installed REAL runtime qualification.

Positive and negative coverage includes canonical serialization/parsing, explicit ordinal propagation, publication/authorization/execution mismatches, wrong principals, complete USED/RESERVED/RETIRED and alias collision controls, stale/incomplete/duplicate evidence, partial claims, fsync/readback failures, source/origin/closure drift, predecessor/operating-case binding and replay rejection. The connected registered Python-fixture capture reached existing Policy B validation, persistence/readback and checkpoint/replay controls, ending truthfully **TERMINAL_INCOMPLETE**, with no REAL proof or scientific acceptance and no imported historical attempts.

Two fixed Python fixture children ran across the D1 iterations; the final positive capture was reaped and independently observed absent. The earlier failed-run capture checked cleanup completion but did not retain an equivalent per-process PID/start-time receipt; no retrospective identity or absence result is inferred for it. Popen is not strictly interruptible, and deterministic tests add no arbitrary kernel-stall, escaped-descendant, power-loss or malicious-rollback guarantee. D3's separate accepted OS evidence was reused, not rerun. The D1 tests supply no new actual UID502 execution or actual-provider qualification.

| Owner-private evidence archive (logical filename) | SHA-256 |
| --- | --- |
| `QTRP_R1_R7_BOUNDED_NONPRODUCTION_QUALIFICATION_V1_EVIDENCE.zip` | `ef3852128373fda91ac01ced30f09815a98153af49d0d4a4013f13b0997dc6c6` |
| `QTRP_A0012_D3_UID502_SECURITY_GATE_CONTINUATION_V1_EVIDENCE.zip` (36 members) | `ea9f4e387952164b166d168635218b2b0ae10ef4f9a314ec645af0857807f372` |
| `QTRP_A0012_POST_D3_INDEPENDENT_CASE_CONFORMANCE_V1_EVIDENCE.zip` | `e0f8cca9b23e6ef12ce8ce3bdb18575026a087ae4f79cdff9ffc744b6ce96f64` |
| `QTRP_A0012_D1_REAL_IDENTITY_CONTRACT_AND_ALLOCATION_BASIS_V1_EVIDENCE.zip` (112 members; 1,241,499 bytes) | `fe3d84aa97a21a2a52a6c0cd08e6e06922d382ed89f71b23258a26e32b6c105a` |

The D1 archive retains `evidence/FINAL_FOCUSED_QUALIFICATION_MATRIX.json`, `evidence/FINAL_SOURCE_IDENTITIES.json`, `evidence/EXACT_CONTRACT_CONSUMER_IDENTITIES.json`, complete source/engineering diffs, preserved failed iterations and the nonapplied allocation proposal. Full member-manifest lengths/hashes and ZIP CRC passed. The Owner-private preservation receipt SHA-256 is `a93f4f0700ae400d908d510b353acd944217cb352ac536d230fc11430be81c64`: 12 artifacts were exclusively preserved with restrictive permissions, fsync and independent readback, with no overwrite. Accepted parent archive and D1 instrument bytes remained unchanged. This is preservation at the verified private destination; it is not an independent/off-host backup claim. Private absolute paths, protected bodies, credentials and provider logs are excluded from this public report.

### Remaining authority and scientific boundaries

The D1 policy remains **proposed**, not accepted by this documentation. Authoritative domain boundaries, complete USED/RESERVED/RETIRED inventory, alias coverage and actual exclusive issuance control remain unresolved. **NO_TUPLE; RESERVATION = NOT_ISSUED.** The current D2 P4 declaration remains conditional and unissued. D01 actual-provider qualification is unestablished; the earlier contained-timeout diagnostic allowance is exhausted. D3 closure does not establish an installed REAL runtime/state, accepted REAL release designation, source/phase conformance or executable authority.

D02 remains **ACCEPTED_WITH_EXACT_LIMITS__CLOSED**. Original Attempt 11 remains permanently controlled-stopped with consumed authorization; the original 275 accepted records and Source64 remain immutable. Gate 0C and REAL A0012 remain unauthorized; U0013 remains prohibited. No provider invocation, protected access, REAL source installation, state initialization, allocation reservation or REAL authority issuance/consumption follows from this documentation. Completed C6 and the existing bounded data-establishment/acceptance authority retain their exact scopes; C7 and later scientific phases retain separate authorization, entry gates and methodological requirements. The established roadmap is preserved.

## Accepted final consolidated NONPRODUCTION engineering — 2026-11-27

The Owner accepted MANAGING's final technical disposition under `ACCEPT_FINAL_NP_ENGINEERING__DOCUMENT_MILESTONE_FIRST__ADVANCE_ACTUAL_READINESS`. The consolidated engineering milestone is **ACCEPTED/CLOSED within its exact NONPRODUCTION limits**. This records the existing acceptance; it grants no actual-readiness operation or REAL authority. D02 remains closed with exact limits; R1–R7 20/20, D3 operating configuration and UID502 case compatibility, post-D3 16/16 and D1 identity engineering 21/21 retain their accepted scopes. Consolidated nonapplied preparation is accepted. None of those earlier qualifications was rerun for this documentation.

### Source lineage and evidence identities

| Accepted NONPRODUCTION source identity | SHA-256 |
| --- | --- |
| 69-file D1 reference revision | `6168c3bdc79118186884625ac38a9ffd46dccafea956dacf0b22494e386145f0` |
| Reviewed 72-file interface parent revision | `f4e6c515c81e0b28ff814c8e8969d024220e85daaab42e66e71e77c1f833204d` |
| Final 73-file revision | `f17a0264f7fb7fb0c1b0aab969c2b68ea67be0453c94ddf59aae690aae24cfe4` |
| Final release | `d21ff7ccad5f0f6ad7f7fabcb90fde9e48ae6d6c083b9025787a311c7e8dd2c1` |
| Final compatibility | `dfe0762c5629eca804f72aa4be44f2d056fef604b60b905d2be28a3d63b26f54` |
| Externally pinned initial/successor phase closure | `316dd8c2ef9380bfff13f107fa9b8fc1f79760d7e28d15c10dc4050788cdd668` |
| Initial and successor source set (same measured set) | `a9f10998880224a413b846e8bf155bc13562a475451beebdacff9f748e6cecbf` |

Relative to the reviewed 72-file parent, the final derivative has **one added file, seven modified existing files and 65 byte-identical existing files**. The new file is `candidate/real_candidate/prospective_durable_np_v1.py`. Independent comparison preserved **947 preexisting function ASTs**; five existing NONPRODUCTION functions changed for shared persistence/reservation, source-origin membership and NP factory delegation. **No historical REAL function changed.** The accepted case-contract, state-schema and offline-provider modules remain byte-identical. The complete 73-file inventory and the 72-member externally pinned closure, with explicit self-exclusion, verify; **21 selected loaded origins** are bound. Four directly affected Python sources compiled; unaffected accepted compilation evidence was reused. The historical conditional phase pin `5026c3a71bd5da633d6288ef5269449800f7944bca3b9a9ce6205dd909125160` remains unchanged. This release is exclusively a NONPRODUCTION reference, not a designated, installed or authorized REAL release.

| Owner-private evidence archive (logical filename) | SHA-256 |
| --- | --- |
| `QTRP_A0012_CONSOLIDATED_REAL_INTERFACE_IMPLEMENTATION_NP_V1_EVIDENCE.zip` (reviewed 72-file parent) | `fbf23bcb13058548a44106cfeec0cd84a02a40392b352b47421427348c03662d` |
| `QTRP_A0012_REAL_INTERFACE_DURABLE_COMPLETION_NP_V1_EVIDENCE.zip` (final) | `e38fac284d75fd8d2f12bbbb7e7626db4bfde780979098f02bd955357b251b55` |

The final archive contains **293 total members**, including **292 manifest-listed members** independently verified by length/SHA-256, with ZIP CRC verification PASS. Its `evidence/FINAL_SOURCE_IDENTITIES.json`, `evidence/FINAL_TARGETED_QUALIFICATION_MATRIX.json`, `evidence/INDEPENDENT_SOURCE_PRESERVATION_DURABLE7.json`, complete source/engineering diffs, process/fault receipts and preserved failed/intermediate iterations provide the detailed review trail. The reviewed parent source/archive remained unchanged. Owner-private preservation used exclusive creation, restrictive permissions, file/directory fsync and exact readback; this establishes the recorded local preservation, not an off-host backup. Only logical filenames and safe hashes are published here.

### Accepted interface and physical integration

The **59/59** reviewed 72-file qualification integrated closed prospective REAL-format case data, explicit external allocation coordinates, independent source/state bindings, pure genesis/successor schemas, NP publication/consumption/executor delegates and the offline provider diagnostic adapter. The explicit ordinal is distinct from zero local history and local attempt one. Those fixtures create no actual allocation, P4, REAL authority or scientific acceptance; dispatch and REAL proof remain denied.

The subsequent adapter connects those same contracts to **actual isolated synthetic filesystem operations**, reusing the existing `StateStoreNP` snapshot/head and exclusive fixed-journal persistence primitives. It adds no second general state engine. Canonical genesis snapshot and head are exclusively persisted with file/directory fsync and exact readback: **sequence 0, U0012 PENDING, zero local attempts**, with the fixed execution journal absent. Physical publication, claim and consumption records durably bind the same case, state, identity, source and frame/publication. Exclusive slot/intent creation makes partial claims nonreusable; fresh objects and a pinned fresh Python interpreter reject replay. Partial writes, fsync failures, readback mismatch and pending-head publication failures fail closed. Boolean model assertions are not physical persistence evidence.

Independent synthetic anchor verification reads persisted state against an externally selected anchor in a separate fixture-attestor root outside the simulated consumer write surface. Coherent snapshot/head tampering under the unchanged anchor, root drift and ambiguous journal ancestry reject. The adapter distinguishes actual claim/consumption file hashes from reconstructed journal-model digests. Predispatch is one-use and requires persisted RESERVED state; stopped or terminal state cannot dispatch. Successors remain monotonic and terminate truthfully at **TERMINAL_INCOMPLETE**, with no scientific acceptance or REAL proof. An externally supplied outcome digest is bound, not independently validated as provider or scientific outcome evidence.

The composition bootstrap retains its existing fixed source/release checks. The selected interface factory additionally verifies the **complete intended inventory and externally selected initial/successor closure before selected component loading**, then verifies exact loaded origins. Source-only substitution tests use the actual factory and exact function-AST projections over generated fixtures. Historical UID501, REAL admission, activation and forbidden initialization guards remain preserved; the offline adapter's native-launch entry remains unconditionally closed.

### Qualification, corrections and limits

| Accepted qualification | Scope and reuse |
| --- | --- |
| 59/59 reviewed interface groups | 14 state-schema, 15 case-contract, 19 offline-adapter, six joined and five affected-regression groups on the 72-file parent |
| 16/16 physical durability/replay/anchor groups | Actual synthetic persistence, external-anchor binding, failure controls and fresh-object/interpreter replay |
| 12/12 source preload/origin groups | Inventory/external closure before selected imports; exact origin checks and substitution rejection |
| 4/4 affected existing-path/historical guards | Existing NP persistence path, source/context drift, admission/dispatch/initialization denial and preserved historical behavior |
| 32/32 final targeted groups | The preceding 16 + 12 + 4 groups on the exact final 73-file revision |

**59/59 and 32/32 are separately scoped accepted milestones; they are not a cumulative independent test count.** Unchanged offline-adapter 19-check and other unaffected qualifications were reused through exact source/dependency reconciliation, not freshly executed. The documentation transaction only verified necessary artifact identities and did not repeat engineering qualification.

Failed iterations and corrections remain in the private evidence. The reviewed interface work corrected import-path, derivative file-mode and required-component preload issues. Durable integration corrected root-attribute binding, post-stop predispatch, model/file digest labeling and nofollow journal-absence ancestry. An existing AST assertion detected the intentional NP preload delegation; the corrected check permits exactly that call and proves the remaining original body unchanged (117 exact historical ASTs plus the bounded NP delegate). The first physical run passed 13/15: strict auditing rejected the harness's O_RDWR `/dev/null` open, and the partial-JSON negative had an overly narrow exception expectation. PIPE/empty stdin and precise JSONDecodeError handling corrected those harness defects without widening access or weakening checks. The final 16/16 added ancestry and coherent-state-tamper negatives. Incomplete preparation snapshots remain explicitly unqualified. Final receipts have zero audit denials; one exact Python replay worker exited 0 and was reaped without a cleanup signal.

All relevant durability test processes ran as **UID501**. UID502 runtime identity, UID0 publication and independent external-attestor separation were modeled within these tests. Prior **actual D3 OS observations** remain accepted within their original scope and were not newly qualified. Synthetic physical persistence establishes none of actual REAL operating-state custody, UID502 execution conformance, installed REAL source/phase conformance, REAL admission, provider/model behavior, actual external-anchor custody, REAL authority issuance/consumption or scientific acceptance. No malicious-rollback, power-loss, arbitrary kernel-stall or escaped-process guarantee is established.

Actual provider qualification remains unestablished. The separate prior native diagnostic retains **CONTAINED_TIMEOUT__ZERO_OUTPUT__CLEANUP_VERIFIED**, cause UNKNOWN and an exhausted invocation allowance. Safe nonsecret configuration-prefix observations do not establish entitlement, effective UID502 configuration or effective request/stream retries. No provider invocation, credential body or protected scientific access occurred in this milestone documentation.

### Policy and retained actual-readiness holds at 2026-11-27

The Owner accepted the **existing project-wide D1 allocation policy design**. Earlier proposed-policy findings above remain dated history. Acceptance does not establish authoritative domain/alias coverage, complete USED/RESERVED/RETIRED inventory, collision absence, actual exclusive issuer control or an actual tuple. **NO_TUPLE; RESERVATION = NOT_ISSUED.** Current D2 P4 remains **conditional and unissued**. Existing accepted D3 assignments and configuration remain closed; no routine reappointment is required. Actual REAL release designation, source/state conformance and provider qualification remain unestablished.

D02 remains **ACCEPTED_WITH_EXACT_LIMITS__CLOSED** for the original ordered 25 scientific identities at positions 1776–1800. Original Attempt 11 remains permanently controlled-stopped with consumed, nonreusable authority; the original 275 records and Source64 remain immutable. Gate 0C and REAL A0012 remain **NOT AUTHORIZED**; U0013 remains **PROHIBITED**. Engineering closure supplies no identity issuance/reservation, provider invocation, credential/protected access, REAL installation, state initialization or authority issuance/consumption permission. OWNER remains final authority, ChatGPT MANAGING and Codex MAIN_ENGINEER. C6 and the existing scientific roadmap, future phase sequencing and separate entry/authorization gates remain unchanged.

## Accepted prospective candidate, typed D1 and operating preparation — 2026-11-28

This section records subsequent accepted engineering and bounded actual operating observations. It does not reopen the November 27 completion, control current lifecycle state or grant execution authority.

### Targeted actual-readiness correction

Following the accepted 73-file durable engineering closure, the offline provider-plan defect was corrected so the selected backend is explicitly bound to planned command arguments rather than merely recorded as metadata. Corrected 73-file revision: `660da69834f361948cea31047c9312faa05d5200a2ac74c285d5a4cd5142de1f`. Eight directly affected NONPRODUCTION qualification groups passed; unaffected accepted engineering was not repeated. This establishes offline provider-plan binding, not actual-provider behavior.

### Accepted 77-file prospective REAL candidate

The isolated candidate added `prospective_case_selection_v1.py`, `prospective_case_state_v1.py`, `prospective_case_execution_v1.py` and `provider_launch_control_v1.py`, preserving all 73 corrected parent source files. The interfaces provide prospective case selection, external release/phase binding, independent state persistence, controlled authority publication and delivery, exclusive claim/consumption, predispatch context and bounded provider capture controls. Revision: `9d8def715c3bf86c27295183f638eb4bbe3e960a480e53a06b3698764fa5b9ca`.

| Qualification scope | Accepted result |
| --- | --- |
| Prospective case selection | 20/20 |
| Physical synthetic state, fault and anchor handling | 19/19 |
| Offline provider collector | 20/20 |
| Final directly affected joined integration | 9/9 |
| Reconciled unaffected joined integration | 7/7 retained |
| Physical partial-delivery failure check | 1/1 |

The additional 1/1 physical partial-delivery failure check exercised an actual Unix-domain socket delivery failure following durable publication and delivery commitment. Replay was rejected and independent genesis remained unclaimed. The 9/9 final, 7/7 retained and 1/1 additional checks represent 17 distinct joined scenarios. All qualification scopes overlap and reuse dependencies; they are not an additive independent scientific test count.

Physical synthetic operations ran under UID501. UID0 publication/attestation, UID502 consumption, peer credentials and ownership/access projections were modeled. A fixed synthetic Python child executed and was reaped within the qualified boundary. No actual provider request, REAL authority or scientific acceptance was established. Public native invocation and prospective REAL-proof entry remain closed. Physical persistence and retained-record replay do not establish malicious-root or consumer rollback resistance, power-loss guarantees, remote cancellation or arbitrary kernel-stall containment.

### Adopted typed-domain D1 allocation policy

The Owner adopted the exact reviewed amendment under `ADOPT_TYPED_D1_POLICY__ACCEPT_QUALIFIED_SOURCE__REBOUND_INSTALLATION__ADVANCE_PROVISIONING`. Amendment SHA-256: `7aede1b947abf93e4ffe0a35b4cc2a18b438ce6c187c9ee7cc736bfff8b769b1`.

The amendment establishes one closed, versioned prospective independent U0012 identity domain under namespace `PRIMARY_S05_U0012_INDEPENDENT_V1`. The complete canonical typed identity is bound to selection, allocation, P4, state, publication and execution context. It requires one lifetime allocation, explicit coordinates/ordinal, exclusive accountable issuance, permanent nonreuse (including uncertain partial issuance), rejection of aliases/downgrades/cross-domain substitutions, and preservation of historical identities and consumed authority.

Historical allocation coverage remains UNKNOWN. The complete historical-inventory prerequisite is superseded only within this prospective typed scope; no complete historical inventory or untyped global uniqueness is claimed. Two existing identity-policy files changed and 75 remained byte-identical. Amended revision: `a887c6bc7cf6eb10418c043c5bb69f17f496e730e4d4622f227368314e2b352d`. Typed integration qualified 18/18 and exclusive persistence 4/4, solely in NONPRODUCTION with modeled privileged/runtime roles. Adoption is distinct from actual immutable adoption persistence, exclusive issuer custody, coordinate selection and reservation. No actual tuple, ordinal or reservation was issued; P4 remains conditional and unissued.

### Accepted diagnostic and amended-source installation preparation

The Owner accepted diagnostic-only provisioning and installation rebinding. All 77 typed-D1 source files remained unchanged in that rebinding; the earlier unamended payload was superseded for future installation while its evidence was preserved. The rebound payload and release/compatibility/phase/origin identities are indexed in the source locator as a historical preparation, subsequently superseded by the credential-corrected package below.

Focused installation qualification retained eight unaffected rebinding checks and passed the final 7/7 permission follow-up. Four intermediate affected checks were superseded; earlier 18/18 preparation evidence was reused. Diagnostic preparation qualified 24/24 corrected base checks, 3/3 runtime-guard follow-ups and 4/4 final targeted checks. Failed and intermediate artifacts remain preserved. These scopes overlap and reuse evidence. Synthetic fixtures, physical unprivileged safe-file checks, modeled principal/access boundaries and static command/source/pin verification did not establish actual UID502 operation, installation, provider authentication/behavior or REAL conformance.

### Actual operating observations and credential correction

The Owner authorized the six specified provisioning, installation and readback operations under `AUTHORIZE_BOUNDED_DIAGNOSTIC_PROVISIONING__AUTHORIZE_AMENDED_SOURCE_INERT_INSTALLATION__PRESERVE_EXECUTION_HOLDS`. The actual-host results below are OWNER-reported Terminal observations accepted by MANAGING within their scopes.

| Operating observation | Recorded result and limit |
| --- | --- |
| A1 — Diagnostic-only provisioning | PASS; exact pinned native executable provisioned without invocation. |
| A2 — Independent root byte/layout readback | PASS; executable identity, length and original provisioning receipt reconciled. |
| Original A3 — Restricted UID502 verification | FAIL; exact restricted group-context guard rejected. Historical failure retained. |
| Corrected A3 — Restricted kernel credentials and effective access | PASS; checked same-process transition, exact real/effective IDs and kernel groups, all six access predicates, bounded child exit/reap. |
| Revised B1–B3 — Inert source installation and independent readbacks | PASS in all three separately accepted operations: inert installation of the exact corrected release, independent root source readback and restricted UID502 consumer source readback. |

Native executable SHA-256: `17ae582b1048415503cf9455e677fd75c5b25ced17f20b883e55946fc5eeb679`; length 256,856,672 bytes. The informational disabled marker is not OS-level execution prevention.

The separately authorized bounded read-only diagnosis identified `EXACT_RESTRICTED_IDS_REQUIRED` as the first rejecting guard. Expected real/effective UID/GID were observed but Python's account group report differed from the required restricted context; effective-access checks were not reached. Python's documented macOS reporting behavior explains the interface mismatch. Neither the actual kernel groups nor effective privileges of that earlier failed process were established.

The Owner authorized a focused correction of the shared credential mechanism, including A3, B3 and the future launcher. The corrected 77-file successor changes `prospective_case_selection_v1.py` and `provider_launch_control_v1.py` only; 75 files are byte-identical and D1 policy bodies and historical engineering remain preserved. It establishes a checked same-process credential transition followed by strict kernel readback on the exact supported Darwin/x86_64/Python ABI, rejects unexpected IDs/groups, unsupported interfaces, stale proof and verification failures, and retains existing access-denial requirements. It is checked control-flow provenance in reviewed pinned code, not a universal process/session isolation or malicious in-process mutation guarantee. Deployment controls were rebound without installing the source.

The scoped correction retained 27/27 credential and 21/21 coupled checks, with 6/6 affected source/command, 9/9 failure/supervision and 5/5 final reporting/bootstrap follow-ups. These overlapping scopes reuse unaffected evidence. UID0/UID502 transitions were modeled; three physical UID501 supervision children were reaped and independently observed absent. One disclosed creation-mode error was corrected only in seven newly created evidence directories; no existing operating permissions or ACLs were changed according to the preservation record.

The corrected actual A3 returned `UID502_EFFECTIVE_ACCESS_READBACK_PASS`, exit 0, real/effective UID and GID 502, kernel groups exactly `[502]`, and confirmed a checked same-process transition. The account-reported list still contained additional memberships; it was observational only. All six actual predicates passed: trusted ancestry denied-write, native read/execute and denied-write, root controls read and denied-write/execute, private diagnostic directory access, denied root-attestation traversal/write, and denied Owner-home traversal/write. The child exited 0 and was reaped. Native executable identity, length and original provisioning receipt matched A1/A2; native executions, credential reads and filesystem mutations were reported as zero. The result establishes restricted credentials and effective access for this exact tested scope; it does not retroactively qualify the original failed process, establish full REAL admission, provider entitlement/authentication/network enforcement/retries, or qualify a future launcher session.

The Owner accepted the credential engineering and authorized corrected A3 and conditional revised inert installation. MANAGING accepted actual corrected A3 and the subsequent B1, B2 and B3 results. B1 returned `PASS_INERT_INSTALLATION_ONLY`, with exact target release `e3736a8a0886fb59b2c309bb1841828b16b43616bd09743cd467cf8ea08d768f` and measured installation readback; B2 and B3 returned `PASS_INDEPENDENT_INERT_SOURCE_READBACK` for root and consumer respectively. All three authenticated commands returned exit 0. The independent readbacks bind the installed source inventory, release/phase/compatibility, applicable custody/access predicates and selected definition-only selector bootstrap before and after load. B3 additionally required the checked restricted kernel credential transition. Exact operating receipt identities and Terminal outputs remain Owner-private; no independent live-host observation by MANAGING is claimed. The six-operation milestone is closed within these exact scopes, not full 21-component admission, an allocated case, REAL state/authority or provider execution. The preceding amended77 preparation remains historical evidence and must not be substituted for the installed corrected release.

### Evidence provenance and review limits

MANAGING authenticated the five post-November 27 engineering/preparation archives, all 3,083 manifest-listed member lengths and hashes and ZIP CRCs. The accepted source lineage, successor and payload identities are indexed in the source locator. The engineering qualification receipts document CODEX-reported test execution; actual operating observations are OWNER-reported Terminal results. Archive authentication does not independently observe the current Mac filesystem or effective permissions. Logical filenames and safe artifact identities are published; private paths, custody receipts, credentials and protected scientific payloads are not. No off-host backup or live custody guarantee is inferred.

### Retained scientific and authorization boundaries

D02 remains `ACCEPTED_WITH_EXACT_LIMITS__CLOSED`; original Attempt 11 remains permanently controlled-stopped with consumed, nonreusable authority; original 275 records and Source64 remain immutable. Actual provider invocation remains separately held on entitlement, authentication custody, network enforcement, effective retry behavior and applicable runtime/execution controls. Actual D1 adoption persistence/reservation, current P4, independent REAL genesis, external-anchor custody, full REAL source/case admission beyond the accepted inert readbacks, protected transport, native dispatch and REAL proof conformance remain unestablished. Gate 0C and REAL A0012 remain unauthorized; U0013 remains prohibited. Scientific roadmap, methodology, C6 completion and future phase authorization requirements are unchanged. This report is nonauthorizing; consult PROJECT_CONTEXT.md and applicable Owner decisions.

## Accepted Operation E recovery and successor78 deployment — 2026-11-29

This dated continuation preserves all earlier accepted engineering and operating observations, including those recorded through PR #94. The report remains nonauthorizing. The following scopes are not additive independent scientific test counts.

### Consolidated engineering and targeted corrections

| Accepted preparation scope | Result and exact limit |
| --- | --- |
| Operation E and diagnostic/provider readiness; targeted Darwin ACL correction | Bounded nonapplied adoption-persistence and readback controls; 48/48 targeted ACL qualification for the corrected predicate. Actual provider readiness remained unresolved. |
| Consolidated remaining operating automation | 30 focused NONPRODUCTION groups; dependent record preparation and controlled-stop fixture path, not actual allocation. |
| Simplified end-to-end batch completion | 23 focused NONPRODUCTION groups; prepared actual-format F/G/H controls and synthetic nonaccepting terminal path. |
| Positive execution and accepting proof path | Accepted 78-file successor; 75 of the 77 parent files preserved, two changed and one added. Nineteen final and three retained failure cases qualified in NONPRODUCTION; physical synthetic complete-state/proof route did not issue REAL proof or establish scientific acceptance. |
| Targeted successor78 deployment rebinding | 12/12 reported focused groups; inert installation and independent readback prepared, not executed at that qualification. |
| Exact home-ACL compatibility | 21/21 focused groups. Narrow recognition of the exact protective deny-delete home-directory ACL; strict ACL absence elsewhere retained. No actual ACL modification. |
| Consolidated pre-provider preparation | 26 distinct focused passing groups (matrix summary says 25); recovery, deployment and F/G/H joined fixture ended at sequence 0/PENDING with no journal or execution authority. |
| Native thread-context correction | 23 focused groups; fixed fresh-interpreter workers via posix_spawn for recovery, source readback and initialization. UID501 fixture reproduced native thread creation after os.getgroups(); failed privileged process's exact thread count and cause remain unknown. No weakening of worker credential checks. |
| Bootstrap path-type correction | 12 focused regression groups; corrected generated Path initialization and regenerated operating commands, with all 12 runtime controls unchanged. |

These preparations reused previously accepted source/qualification dependencies. Native and synthetic test results are CODEX-reported. Privilege, root/consumer custody and actual genesis were modeled in relevant fixtures; physical UID501 tests do not establish actual REAL execution. MANAGING authenticated all ten uploaded archives, CRCs and 3,596 manifest-listed file lengths/hashes; the 78 source members match byte-for-byte across the positive-path, deployment, consolidated pre-provider and native-thread archives. The final correction preserves the 12 runtime control hashes. See the [source evidence locator](../workflows/source_evidence_locator.md#accepted-operation-e-and-successor78-evidence) for logical identities. No live-host, independent backup or durability guarantee follows.

### Actual Operation E — adoption persistence and retention recovery

The original actual persistence action failed at `E_EXTENDED_ACL_OR_UNSUPPORTED`; Owner read-only observations showed a protective home-directory ACL and an empty anchor. Its exact failing descriptor was not established. The corrected action subsequently failed at `E_RETENTION_CUSTODY` after four immutable adoption records were present; Owner read-only observations established all four expected lengths and SHA-256 hashes, root ownership/group 502 and mode 0440, and an empty retention directory with UID0/GID20/mode0700 rather than required GID0. No successful historical persistence receipt was written. Both failed allowances remain consumed.

The targeted recovery sequence preserved the anchor records and prepared a descriptor-bound group correction of only the existing empty retention directory, with distinct recovery and independent readback evidence. The first recovery sequence stopped at `E_FORK_MULTITHREADED_OR_UNOBSERVED_STOP`; the subsequent Owner diagnostic showed unchanged records and unchanged empty GID20 retention, and a fresh process returned two successful single-thread kernel measurements. The next corrected bootstrap stopped with TypeError before the intended operating path; the generated string/Path defect was corrected. These failures remain historical evidence, not successes. The successful corrected sequence reused the authenticated reviewed input and reported `PASS_RETENTION_RECOVERY_ONLY`, `PASS_INDEPENDENT_RECOVERY_READBACK`, `PASS_PRE_PROVIDER_STAGE_ONLY`, exit 0. Both original-record repersistence and original Action1 success assertion were false. MANAGING accepted the recovery receipt, independent readback and recovered-E envelope identities from the Owner's Terminal output; no direct live-host verification by MANAGING is claimed. The Owner accepted this milestone and authorized the subsequent exact deployment sequence. Actual Operation E is closed through recovery, not repeat adoption persistence.

### Actual successor78 — inert deployment and independent source readback

The selected 78-file positive-path source revision is `f4f51f282d2df196951addc903303760e4e171e3254e2b79742774214bc96fc7`; the target-specific release is `9a3fc50c912c2fbe97af2732acf2a68e2e8ccab25b63dcc43408083966a7625f`. The accepted original77 installation remains historical and preserved, not substituted for the selected successor. The deployed source/delivery arrangement reuses the accepted anchor/runtime separation; no new state or case is inferred. The prepared readback covers the selected 35 module aliases and root and restricted UID502 source boundaries.

| Actual OWNER-reported observation | Accepted result |
| --- | --- |
| Authentication, recovered-E envelope check and deployment input verification | PASS |
| Inert installation | `PASS_INERT_INSTALLATION_ONLY`; exact target release match |
| Independent root and UID502 source readbacks | `PASS_SUCCESSOR_SOURCE_ONLY_READBACK`; distinct root and restricted readback identities |
| Consolidated deployment | `PASS_INERT_DEPLOYMENT_AND_INDEPENDENT_SOURCE_READBACK`; `PASS_PRE_PROVIDER_STAGE_ONLY`; exit 0 |
| Actual case admission, dispatch, state initialization and provider invocation | All false |

The Owner accepted Stage 2 within these demonstrated limits. Operating receipt identities and Terminal transcripts remain Owner-private. Actual operating conformance is accepted within the reported sequence, not a live source/custody or all-future-process guarantee. No independent live-host readback by MANAGING is claimed. Stages 1 and 2 are closed; do not repeat accepted work absent material contradiction.

### Remaining material and authorization boundaries

At the Stage 1/2 boundary, Stage 3 material reconciliation and F/G/H were still outstanding; the preferred ordinal was then only a candidate. The subsequent accepted operating results below supersede that historical status. A prepared frame destination or synthetic frame cannot substitute for genuine evidence; no protected access is granted by this report. A consolidated sequence is not an atomic rollback guarantee; partial or uncertain irreversible results stop without automatic retry or replacement.

D02 remains accepted with exact limits, original Attempt 11 remains permanently stopped with consumed nonreusable authority, and original275/Source64 remain immutable. Provider qualification, entitlement/authentication custody, native origin/request control, protected runtime transport, execution authority, native dispatch and REAL proof remain unestablished. Gate 0C and further REAL execution remain unauthorized; U0013 remains prohibited. C6/fixed42, GOV-DEC-0018, methodology and future phase gates remain unchanged.

## Accepted independent pre-provider operating completion — 2026-11-30

D02 original-U0012 lineage and D3 restricted operating configuration remain accepted within their exact limits. Stage3 material reconciliation selected the immutable historical scientific preparation reference separately from the successor78 deployment. A separately authorized two-object protected metadata producer validated the 500-row population metadata and selected the 25 original U0012 positions 1776–1800 after a targeted device-identity correction. Its authorization is consumed; no runtime frame or scientific acceptance resulted.

Actual F permanently reserved typed ordinal1 under the adopted prospective domain; G persisted current case-specific P4, case and selection. The original Stage3 invocation stopped after F/G and external anchor persistence; those records were preserved, not reissued. A targeted H-only correction identified read-only directory traversal incompatibility. Under explicit Owner authorization, exactly two root-owned ancestors changed from 0711 to 0715, adding other-read permission and disclosing immediate directory-name visibility; ownership and write restrictions were unchanged. Confirmation, repair, read-only preflight and H completion each reported exit 0. Source78 was preserved.

The Owner-reported final `QTRP_PRE_PROVIDER_OPERATING_READBACK_V1` was accepted by MANAGING: F/G hashes matched prior observations; restricted UID/GID502 and kernel groups [502] were reported; initialization and independent attestation agreed on case, identity, checkpoint, snapshot, head and state binding. Sequence 0, U0012 PENDING, journal absent/unclaimed, terminal NONE and scientific acceptance false are the accepted genesis conditions. No provider invocation, execution-authority issuance/consumption, Gate 0C or Attempt12 occurred. Actual Stage1–3 and F/G/H are closed. This is accepted actual operating evidence, not a fresh live-host verification by MANAGING or an execution permit.

## Native provider qualification — unresolved

Native provisioning was previously accepted. The single version diagnostic ended with contained timeout, zero output and verified cleanup; cause unknown, allowance exhausted. The retained official 0.157.0 release byte comparison is CODEX-reported; the pinned upstream merge rule independently confirmed by MANAGING preserves the built-in openai configuration, leaving request/stream retry defaults 4/5 despite the proposed overrides. The retry loop permits up to five eligible HTTP operation attempts, not necessarily five completed inferences. The existing launch entry remains fail-closed; the collector is not a launcher or request-count enforcer.

The proposed named custom native provider `qtrp_openai_one_shot` addresses the reserved-ID conflict, but is non-applied and not qualified. Same native executable, service and candidate model are retained for review. Authentication choice remains subject to applicable custody, entitlement and bootstrap requirements; API-key support is not proof of runtime entitlement or request control. Remaining mandatory whole-client request/retry, event, origin and containment predicates require closure under the existing contract. No account/credential action, purchase, authenticated diagnostic or launch binding is authorized here. Provider qualification, then Gate 0C, then separately authorized Attempt12 remains the sequence. See the [logical evidence locator](../workflows/source_evidence_locator.md#accepted-independent-operating-and-provider-evidence).
