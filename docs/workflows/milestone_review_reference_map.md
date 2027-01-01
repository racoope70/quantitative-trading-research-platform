# Milestone Review Reference Map

```text
document_status = ACTIVE_NON_AUTHORIZING_REFERENCE
document_role = NON_AUTHORIZING_RICH_ROADMAP_AND_EVIDENCE_REFERENCE
NON_AUTHORIZING = YES
authorization_effect = NONE_BY_ITSELF
controlling_current_state_document = PROJECT_CONTEXT.md
current_phase_status_source = PROJECT_CONTEXT.md
```

## 1. Purpose

This map identifies:

- Major C0–C15 phases.
- Phase purposes.
- Entry and exit gates.
- Material decisions, runs, reports, and audits.
- Curated 2v evidence required before beginning a major phase.

It does not control current authorization or duplicate the current authorization block.

## 2. How to use this map

For project orientation, use this map as follows:

1. Read `PROJECT_CONTEXT.md`.
2. Locate the applicable phase in this map.
3. Read that phase’s curated 2v records.
4. Read the applicable Future Map section.
5. Inspect Git history and the working tree to verify implementation state.

Git history and the working tree verify implementation and completion evidence. They do not independently authorize work.

### Quick lookup — what do I need for this task?

| Question | Find the answer |
|---|---|
| What lifecycle state or authorization applies? | [Project Context](../../PROJECT_CONTEXT.md) (controlling current state) |
| Which accepted A0012 D3 and D1 engineering milestones apply? | [Accepted automation milestones](#accepted-a0012-automation-milestones--2026-11-24) and the [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-d3-operating-configuration-and-d1-identity-engineering--2026-11-24) |
| What final NONPRODUCTION engineering closure and limits apply? | [Final accepted engineering milestone](#accepted-final-a0012-nonproduction-engineering--2026-11-27) and the [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-final-consolidated-nonproduction-engineering--2026-11-27) |
| What prospective candidate, typed-D1 and operating evidence followed the final 73-file engineering closure? | [Subsequent accepted engineering milestone](#accepted-a0012-prospective-candidate-and-operating-evidence--2026-11-28) and the [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-prospective-candidate-typed-d1-and-operating-preparation--2026-11-28) |
| What are the phase requirements and entry/exit conditions? | [Major phase flow](#3-major-phase-flow) |
| Which Owner decision or curated `2v` evidence applies? | [Curated decision and evidence lookup](#8-canonical-c0-c1-c2-c3-c4-and-c5-curated-lookup) |
| Which accepted C6/universe scientific evidence applies? | [Scientific evidence index](#13-accepted-scientific-evidence-registry); follow its recorded source decisions and reports |
| What is planned for ML/RL validation and the final holdout? | [Future Validation and Training Reference Map](future_validation_training_reference_map.md) |

### Reference identifier key

| ID type | Purpose |
|---|---|
| `2v.GOV.*`, `2v.DATA.*`, etc. | Curated decision/material-record lookup |
| `EVID_POSTC6_*` | Accepted scientific evidence record (full text retained below) |

These are navigation and evidence identifiers, not new controls or authorizations.

## 3. Major phase flow

| Phase | Purpose | Entry gate | Exit gate |
|---|---|---|---|
| C0 — Canonical Governance Foundation and Legacy Migration Charter | Create the private repository and establish governance, C1 templates, minimal structure, documentation-only controls, and audit instructions | Owner accepts the proposed C0 scope | Complete package committed; audit passes; owner accepts closure; aligned controlling state records `C0_COMPLETED` |
| C1 — Legacy Evidence Classification and Architecture Migration Design | Review the bounded historical sections and material 2v evidence; recommend retained controls, canonical architecture, and migration | C0 completed and C1 authorized | Three C1 outputs accepted; risk-proportional audit passes; owner accepts completion; no executable migration occurred; aligned controlling state records `C1_COMPLETED` |
| C2 — Canonical Repository Skeleton and Migration Preparation | Refine canonical package boundaries, interfaces, migration order, and verification plans without executable legacy migration | C1 completed and C2 separately authorized | Migration-ready skeleton and preparation package accepted |
| C3 — Python Environment and Dependency Reconstruction | Select the supported Python version and establish the reproducible canonical environment | C2 preparation accepted and C3 separately authorized | Clean environment, lock, compatibility findings, and audit accepted |
| C4 — Selected Code Migration, Adaptation, and Verification | Migrate approved technical assets into the canonical environment using offline verification and the provider boundary below | C3 environment accepted and C4 scope authorized | Selected migration, adaptation, offline tests, provenance, and audit accepted |
| C5 — Data Source, Calendar, and Initial Universe Decision | Evaluate and accept provider strategy, licensing, permitted use, calendars, and universe criteria | C4 technical foundation accepted and C5 authorized | Data-source, calendar, and universe decision accepted and audited |
| C6 — Dataset Contract Freeze | Define raw and processed dataset requirements before generation | C5 completed; post-C5/pre-C6 RL research-design alignment accepted; C6 separately authorized | Dataset contracts frozen and independently audited |
| C7 — Dataset Generation and Acceptance | Generate and validate the governed dataset | C6 contracts accepted; data access authorized; GOV-DEC-0017 revised universe contract effective; actual primary universe frozen and hashed; identical primary-universe requirement verified; C7 separately authorized | Dataset passes contract, provenance, and acceptance audit |
| C8 — Bounded RL Candidate Implementation Readiness | Assess implementation readiness and compatibility for the predeclared PPO, SAC, and RecurrentPPO set under the common continuous target-position/exposure formulation without forcing an unready candidate forward | C7 dataset accepted and C8 separately authorized | Candidate-specific readiness dispositions accepted; incompatible or unready candidates may stop under predeclared conditions; no training or final-holdout access is implied |
| C9 — Bounded RL Training, Validation, Comparison, Qualification, and Freeze | Train and validate only applicable ready members of the predeclared PPO, SAC, and RecurrentPPO set using common non-final evaluation controls | C8 readiness dispositions accepted and C9 training separately authorized | Each applicable candidate reaches `QUALIFIED_AND_FROZEN`, `REJECTED`, `NO_CANDIDATE`, `INCONCLUSIVE`, or `NOT_APPLICABLE_WHERE_PREDECLARED_CONDITIONS_FAIL`; shared final holdout untouched |
| C10 — RF Participation-Gate Ablation | Test Random Forest participation gating as an incremental-value architectural hypothesis against paired ungated control(s) using Option B+ foundation routing | C9 has accepted candidate dispositions; at least one qualified/frozen RL foundation is eligible under the fixed PPO→SAC→RecurrentPPO priority; focused RF readiness passes; C10 separately authorized | Accepted RF-gating terminal disposition recorded without post-hoc foundation selection; shared final holdout untouched |
| C11 — XGBoost Participation-Gate Ablation | Test XGBoost participation gating as an alternative incremental-value architectural hypothesis against paired ungated control(s) using the same Option B+ routing discipline | C10 has an accepted terminal disposition; at least one qualified/frozen RL foundation remains eligible under the fixed priority; focused XGBoost readiness passes; C11 separately authorized | Accepted XGBoost-gating terminal disposition recorded without post-hoc foundation selection; shared final holdout untouched |
| C12 — Eligible-Candidate Freeze, One Shared Untouched Final Holdout, and Final Disposition | Freeze the eligible candidate set and common evaluation package, then open the shared final holdout once only when at least one eligible frozen candidate exists and access is separately authorized | All applicable C9-C11 phases have accepted terminal dispositions; eligible candidates and the common evaluation package are frozen; final-holdout access is expressly authorized | Shared final-holdout report plus final disposition audited, or `NO_ELIGIBLE_CANDIDATE` recorded without holdout access |
| C13 — Publication Release | Produce a publication- or portfolio-ready research package, including negative or inconclusive findings where applicable | C12 disposition accepted and publication scope authorized | Claims, reproducibility, and publication audit pass |
| C14 — Controlled Paper Trading | Evaluate a promoted candidate in controlled paper operation | Candidate promoted and broker-readiness audit accepted | Operational and economic evidence independently reviewed |
| C15 — Possible Live-Capital Consideration | Decide whether limited live-capital consideration is justified | Sustained paper evidence and separate risk-review authorization | Explicit live-capital disposition; no automatic deployment |

The revised C7 entry prerequisites are:

```text
C7_PRECONDITIONS =
C6_CONTRACTS_ACCEPTED
+
DATA_ACCESS_AUTHORIZED
+
REVISED_UNIVERSE_CONTRACT_EFFECTIVE
+
ACTUAL_PRIMARY_UNIVERSE_FROZEN_AND_HASHED
+
IDENTICAL_PRIMARY_UNIVERSE_REQUIREMENT_VERIFIED

C7_AUTHORIZATION_EFFECT_BY_THIS_MAP =
NONE
```

These prerequisites are roadmap conditions only. This map does not itself
freeze the primary universe or independently authorize C7. Current satisfaction
of these prerequisites is controlled by `PROJECT_CONTEXT.md` together with the
accepted evidence records.

C1 through C5 phase-exit and authorization chain summary:

```text
C1_phase_exit_status = ACCEPTED_AND_EFFECTIVE_THROUGH_ALIGNED_CONTROLLING_STATE
C1_completion_effect = EFFECTIVE
C2_authorization_decision = docs/decisions/C2_authorization_decision.md
C2_authorization_status = AUTHORIZED
C2_completion_decision = docs/decisions/C2_completion_decision.md
C2_completion_decision_id = GOV-DEC-0006
C2_completion_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_POST_MERGE_VALIDATION
C3_authorization_decision = docs/decisions/C3_authorization_decision.md
C3_authorization_decision_id = GOV-DEC-0007
C3_authorization_status = AUTHORIZED
C3_authorization_effect = EFFECTIVE
C3_activation_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION
C3_completion_decision = docs/decisions/C3_completion_decision.md
C3_completion_decision_id = GOV-DEC-0008
C3_completion_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION
C4_authorization_decision = docs/decisions/C4_authorization_decision.md
C4_authorization_decision_id = GOV-DEC-0009
C4_authorization_status = AUTHORIZED
C4_authorization_effect = EFFECTIVE
selected_C4_surface = OWNER_ACCEPTED_21_ITEM_BOUNDED_OFFLINE_C4_SUBSET
C4_completion_decision = docs/decisions/C4_completion_decision.md
C4_completion_decision_id = GOV-DEC-0010
C4_completion_status = ACCEPTED
accepted_C4_technical_main = 86391543fc1f3b5e2ff8b98624baac004bdf6502
final_independent_C4_technical_closeout_audit = PASS
selected_C4_subset_completion = 21_OF_21_COMPLETE
required_additional_C4_technical_work = NONE
C4_completion_effect = EFFECTIVE__ALIGNED_TARGET
C5_entry_prerequisite = SATISFIED__ALIGNED_TARGET
C5_authorization_decision = docs/decisions/C5_authorization_decision.md
C5_authorization_decision_id = GOV-DEC-0011
C5_authorization_status = AUTHORIZED
C5_owner_decision_status = ACCEPTED
authorized_phase = C5_DATA_SOURCE_CALENDAR_AND_INITIAL_UNIVERSE_DECISION
C5_activation_condition = REQUIRES_CANONICAL_STAGE_A_ALIGNMENT_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION_BEFORE_CURRENT_STATE_ACTIVATION_RECORDING
C5_completion_decision = docs/decisions/C5_completion_decision.md
C5_completion_decision_id = GOV-DEC-0012
C5_completion_status = ACCEPTED
C5_completion_effect = EFFECTIVE__ALIGNED_TARGET
POST_C5_PRE_C6_RL_DESIGN_ALIGNMENT = REQUIRED_BEFORE_C6_DATASET_CONTRACT_FREEZE
C6_AUTHORIZATION = SEPARATE_OWNER_ADMIN_DECISION
C6_authorization_effect = NONE
```

## 4. Bounded RL candidates, Option B+ gating, and shared final holdout

GOV-DEC-0013 is a post-C5/pre-C6 prospective scientific-direction decision.

It is not C5 work, does not reopen C5, and does not authorize C6 or execution.

```text
POST_C5_PRE_C6_RL_DESIGN_ALIGNMENT_DECISION =
docs/decisions/post_C5_pre_C6_RL_research_design_decision.md

POST_C5_PRE_C6_RL_DESIGN_ALIGNMENT_DECISION_ID =
GOV-DEC-0013

authorization_effect =
SCIENTIFIC_DIRECTION_ONLY__NO_EXECUTION_AUTHORITY

PREDECLARED_RL_CANDIDATES =
PPO
SAC
RECURRENTPPO

PPO =
MANDATORY_PRIMARY_BASELINE

A2C =
HISTORICAL_REFERENCE_ONLY

OTHER_RL_MODELS =
OUT_OF_SCOPE

CANDIDATE_SET_EXPANSION =
NOT_AUTHORIZED

FORCED_TRAINING_OF_UNREADY_CANDIDATE =
NO

COMMON_ACTION_FORMULATION =
CONTINUOUS_TARGET_POSITION_OR_EXPOSURE
```

### C8 — Bounded RL candidate implementation readiness

C8 prospectively evaluates readiness and compatibility for the three
predeclared RL families.

Predeclaration does not require every family to proceed through implementation
or training.

A failed predeclared readiness or compatibility condition may yield:

```text
NOT_APPLICABLE_WHERE_PREDECLARED_CONDITIONS_FAIL
```

No fourth candidate may be substituted merely to preserve a three-model
comparison.

### C9 — Bounded RL training, validation, comparison, qualification, and freeze

Only candidates satisfying their applicable readiness and compatibility
conditions may proceed under separate C9 training authorization.

Permitted future terminal outcomes are:

```text
QUALIFIED_AND_FROZEN
REJECTED
NO_CANDIDATE
INCONCLUSIVE
NOT_APPLICABLE_WHERE_PREDECLARED_CONDITIONS_FAIL
```

The shared final holdout remains untouched during C9.

### C10 and C11 — supervised participation-gate ablations

Random Forest and XGBoost are alternative participation-gate ablations.

```text
SUPERVISED_GATING =
TESTABLE_ARCHITECTURAL_HYPOTHESIS

RF_XGB_ROLE =
ALTERNATIVE_PARTICIPATION_GATE_ABLATIONS

QUALIFICATION_ROUTING =
OPTION_B_PLUS

PRIMARY_GATING_FOUNDATION_COUNT =
1

OPTIONAL_ROBUSTNESS_GATING_FOUNDATION_COUNT =
AT_MOST_1

PRIMARY_FOUNDATION_PRIORITY =
PPO
THEN_SAC
THEN_RECURRENTPPO

POST_HOC_BEST_SCORE_ROUTING =
NOT_AUTHORIZED
```

The primary gating foundation must be a qualified/frozen RL policy selected
from eligible policies by the fixed priority rather than observed best
development score.

At most one additional qualified/frozen RL policy may be used for robustness,
selected from the remaining eligible candidates using the same priority.

No candidate is forced through readiness, implementation, training,
qualification, or freeze merely to populate a gating foundation.

Each gated experiment must preserve its paired ungated control so incremental
gating value can be evaluated.

### C12 — eligible candidates and one shared untouched final holdout

Only eligible frozen candidates may enter the final-holdout path.

The final-holdout path requires:

```text
all_applicable_candidate_and_gate_phases_have_accepted_terminal_dispositions = YES
all_eligible_candidates_are_frozen = YES
at_least_one_eligible_candidate_exists = YES
common_evaluation_package_is_frozen = YES
final_holdout_access_is_expressly_authorized = YES
```

The final holdout must be opened once and applied consistently under the common
frozen evaluation package.

It must not be used for model selection, reward redesign, candidate
replacement, gate-feature selection, gate-threshold selection, Option B+
routing, or iterative debugging.

When no eligible candidate exists:

```text
C12_terminal_disposition = NO_ELIGIBLE_CANDIDATE
final_holdout_accessed = NO
```

Rejected, no-candidate, inconclusive, and not-applicable outcomes remain
visible in the final research record.

## 5. Historical C4 provider boundary

During C4, the authorized offline migration and testing scope included:

- Provider-neutral interfaces.
- Abstract data-source contracts.
- Mocked adapters and fixtures.
- Parsing, normalization, and schema-validation utilities.
- Provisionally selected provider components that do not require network or authenticated access.

C4 did not authorize:

- Provider acceptance.
- Credentials or authenticated access.
- Network or API testing.
- Market-data requests.
- Entitlement verification.
- Provider account inspection.
- Production data-source validation.
- Final provider, feed, adjustment, calendar, or permitted-use decisions.

Those decisions and activities were deferred to C5 or a later separately authorized data phase.

## 6. C1 bounded historical section inventory

```text
C1_BOUNDED_HISTORICAL_SECTION_INVENTORY

1. Exploratory model development
2. Legacy standalone PPO
3. Legacy PPO plus Random Forest
4. QuantConnect integration
5. Alpaca operational reliability
6. Modular VS Code migration
7. Legacy artifact inventory and model-quality audit
8. Final holdout and candidate selection
9. Paper-trading and execution safety
10. PPO v2 design and data contracts
11. Dataset reconstruction
12. Missing-bar investigation and remediation
13. Market-data provider and SIP-access investigation
14. Python and Alpaca environment diagnosis
15. Governance-system development and lessons
```

The completed C1 review covered all fifteen bounded historical sections.

C1 did not require exhaustive classification of every minor file within a section. The material-record and proportional-review rules remained controlling.

## 7. Curated 2v purpose and namespaces

The curated 2v lookup points to the minimum material evidence required for a phase. The historical lookup must not be copied wholesale.

```text
2v.GOV.*       = Governance foundation
2v.LEGACY.*    = Legacy evidence classification
2v.ARCH.*      = Architecture and migration
2v.ENV.*       = Python environment
2v.DATA.*      = Data source, calendar, universe, and datasets
2v.PPO.*       = PPO v2
2v.RF.*        = Random Forest gate
2v.XGB.*       = XGBoost gate
2v.HOLDOUT.*   = Shared final holdout and promotion
2v.PUB.*       = Publication
2v.PAPER.*     = Controlled paper trading
2v.LIVE.*      = Live-capital consideration
```

## 8. Canonical C0, C1, C2, C3, C4, and C5 curated lookup

```text
2v.GOV.01 — Accepted C0 governance-foundation decision and package
2v.GOV.02 — Independent C0 governance-foundation audit
2v.GOV.03 — C0 completion decision
2v.GOV.04 — C1 phase authorization decision
2v.GOV.05 — C1 completion and closure decision
2v.GOV.06 — C2 phase authorization decision
2v.GOV.07 — C2 completion and closure decision
2v.GOV.08 — C3 phase authorization decision
2v.GOV.09 — C3 completion and closure decision
2v.GOV.10 — C4 authorization canonical recording
2v.GOV.11 — C4 completion and closure decision
2v.GOV.12 — C5 authorization canonical recording
2v.GOV.13 — C5 completion and closure decision
2v.DATA.01 — C5 provider strategy decision
2v.DATA.02 — C5 historical-universe timing decision
2v.DATA.03 — C5 historical-universe eligibility and PIT evidence decision
2v.DATA.04 — C5 calendar, cost, and regime decision
2v.LEGACY.01 — C1 bounded historical inventory and functional crosswalk
2v.LEGACY.02 — C1 legacy evidence retention matrix
2v.ARCH.01 — C1 technical migration manifest
2v.ARCH.02 — C1 legacy evidence and architecture report
```

### Post-C5 / pre-C6 scientific-design decision navigation

```text
navigation_record =
POST_C5_PRE_C6_RL_RESEARCH_DESIGN_ALIGNMENT

record_path =
docs/decisions/post_C5_pre_C6_RL_research_design_decision.md

decision_id =
GOV-DEC-0013

decision_status =
ACCEPTED_WITH_REFINEMENTS

authorization_effect =
SCIENTIFIC_DIRECTION_ONLY__NO_EXECUTION_AUTHORITY
```

This pointer is prospective and non-authorizing.

It does not renumber or rewrite an existing curated `2v` record, does not
control current lifecycle state, and does not activate C6.

### 2v.GOV.02 — Canonical independent-audit evidence

```text
2v_record = 2v.GOV.02
record_type = INDEPENDENT_C0_GOVERNANCE_FOUNDATION_AUDIT
record_path = docs/audits/C0_independent_governance_foundation_audit_report.md
exact_commit_audited = 4f7ab457beb0cf75bcba446009a07f81b47847a0
audit_conclusion = PASS
correction_findings = NONE
remediation_required = NO
reaudit_required = NO
authorization_effect = NONE
C0_completion_effect = NONE
C1_authorization_effect = NONE
```

### 2v.GOV.03 — Canonical C0 completion evidence

```text
2v_record = 2v.GOV.03
record_type = C0_COMPLETION_AND_CLOSURE_DECISION
record_path = docs/decisions/C0_completion_decision.md
decision_id = GOV-DEC-0002
owner_decision = ACCEPT_C0_CLOSURE
owner_acceptance_status = ACCEPTED
owner_disposition_record = PR_4_COMMENT_5117264967
owner_disposition_head_commit = 061243b92df2bf9351a50618dc0f894be34570eb
completion_decision_merge_commit = c4235e466e3a8248fb0a61b342265e3a50dde76a
completion_decision_merge_push_workflow_run = 9
completion_decision_merge_push_workflow_conclusion = SUCCESS
C0_completion_effect = EFFECTIVE
C1_authorization_effect = NONE
```

This record closes C0 when read with the aligned controlling state in `PROJECT_CONTEXT.md`. It does not authorize or activate C1.

### 2v.GOV.04 — Canonical C1 authorization evidence

```text
2v_record = 2v.GOV.04
record_type = C1_PHASE_AUTHORIZATION_DECISION
record_path = docs/decisions/C1_authorization_decision.md
decision_id = GOV-DEC-0003
owner_decision = AUTHORIZE_C1_LEGACY_EVIDENCE_CLASSIFICATION_AND_ARCHITECTURE_MIGRATION_DESIGN
owner_acceptance_status = ACCEPTED
owner_disposition_record = PR_6_COMMENT_5120803290
owner_disposition_head_commit = 18351d71fa0eedfb8ebdaa2ed9b33d051fd9829a
authorization_decision_merge_commit = 593f8b79246688dc9e17ee961a726f641b4d433e
authorization_decision_pr_validation_run = 12
authorization_decision_pr_validation_conclusion = SUCCESS
authorization_decision_merge_push_workflow_run = 13
authorization_decision_merge_push_workflow_conclusion = SUCCESS
C1_authorization_effect = EFFECTIVE
C1_activation_effect = EFFECTIVE_WHEN_READ_WITH_ALIGNED_PROJECT_CONTEXT
C2_authorization_effect = NONE
```

This map does not independently authorize or activate C1. `2v.GOV.04` records the historical accepted C1 authorization evidence.

### 2v.GOV.05 — Canonical C1 completion evidence

```text
2v_record = 2v.GOV.05
record_type = C1_COMPLETION_AND_CLOSURE_DECISION
record_path = docs/decisions/C1_completion_decision.md
decision_id = GOV-DEC-0004
owner_decision = ACCEPT_C1_COMPLETION_DECISION
owner_acceptance_status = ACCEPTED
owner_disposition_record = PR_8_COMMENT_5149557106
owner_disposition_head_commit = f8a75447ad6819efa5fbef10fe0ff36f115f8185
authorized_merge_method = SQUASH
completion_decision_merge_commit = 7a5ed69620a773a0a0941239bc568678be41fa9a
completion_decision_pr_validation_run = 16
completion_decision_pr_validation_conclusion = SUCCESS
completion_decision_post_merge_manual_validation_run = 17
completion_decision_post_merge_manual_validation_event = WORKFLOW_DISPATCH
completion_decision_post_merge_manual_validation_commit = 7a5ed69620a773a0a0941239bc568678be41fa9a
completion_decision_post_merge_manual_validation_conclusion = SUCCESS
independent_C1_audit_record = docs/audits/C1_independent_legacy_evidence_and_architecture_audit_report.md
independent_C1_audit_classification = PASS
bounded_section_coverage = 15_OF_15_CONFIRMED
C1_completion_effect = EFFECTIVE
C2_authorization_effect = NONE
```

This record closes C1 only when read with the accepted aligned controlling state in `PROJECT_CONTEXT.md`. It does not independently authorize or activate C2.

### 2v.GOV.06 — Canonical C2 authorization evidence

```text
2v_record = 2v.GOV.06
record_type = C2_PHASE_AUTHORIZATION_DECISION
record_path = docs/decisions/C2_authorization_decision.md
decision_id = GOV-DEC-0005
owner_decision = ACCEPT_GOV_DEC_0005_AND_AUTHORIZE_CONTROLLED_REPOSITORY_RECORDING_AND_C2_ACTIVATION_ALIGNMENT
owner_acceptance_status = ACCEPTED
decision_basis_commit = 8e8fe0d0fb66dddd2e73e5024add796c7004eab9
manager_review_classification = PASS
authorized_phase = C2_CANONICAL_REPOSITORY_SKELETON_AND_MIGRATION_PREPARATION
authorized_scope = C2_NON_OPERATIONAL_SKELETON_AND_MIGRATION_PREPARATION_ONLY
accepted_C1_artifacts = IMMUTABLE
authorized_recording_branch = c2-authorization-decision
authorized_merge_method = SQUASH
C2_activation_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN
C3_authorization_effect = NONE
```

This map does not independently authorize or activate C2. `2v.GOV.06` becomes effective only when read with the accepted decision and aligned controlling state on canonical `main`. It does not authorize C3 or any later phase.

### 2v.GOV.07 — Canonical C2 completion evidence

```text
2v_record = 2v.GOV.07
record_type = C2_COMPLETION_AND_CLOSURE_DECISION
record_path = docs/decisions/C2_completion_decision.md
decision_id = GOV-DEC-0006
owner_decision = ACCEPT_GOV_DEC_0006_AND_AUTHORIZE_CONTROLLED_REPOSITORY_RECORDING_AND_C2_COMPLETION_ALIGNMENT
owner_completion_decision_status = ACCEPTED
manager_review_status = PERFORMED
manager_review_classification = PASS
material_findings = NONE
required_corrections = NONE
independent_C2_audit_required = NO_CONDITIONAL_TRIGGER_IDENTIFIED
C2_package_pull_request = 11
C2_package_reviewed_head_commit = c7f5f39c54eaa40788ba3fcd4a36abc724304d3c
C2_package_merge_commit = 87b3460f0b112314ec1dd2cb1faa847fa5572b6f
C2_package_post_merge_validation_run = 24
C2_package_post_merge_validation_conclusion = SUCCESS
authorized_recording_branch = c2-completion-alignment
authorized_merge_method = SQUASH
C2_completion_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_POST_MERGE_VALIDATION
C3_authorization_status = NOT_AUTHORIZED
C3_authorization_effect = NONE
```

This map does not independently close C2. `2v.GOV.07` records the accepted
completion decision and becomes effective only when read with the aligned
controlling state on canonical `main` after successful validation of the exact
completion-alignment squash commit.

It does not authorize C3 or any later phase.

### 2v.GOV.08 — Canonical C3 authorization evidence

```text
2v_record = 2v.GOV.08
record_type = C3_PHASE_AUTHORIZATION_DECISION
record_path = docs/decisions/C3_authorization_decision.md
decision_id = GOV-DEC-0007
owner_decision = ACCEPT_GOV_DEC_0007_WITH_ALL_PROPOSED_SELECTED_OPTIONS_IN_C3_OWNER_SELECTION_MATRIX_V1_AND_AUTHORIZE_CONTROLLED_REPOSITORY_RECORDING_AND_C3_ACTIVATION_ALIGNMENT
owner_acceptance_status = ACCEPTED
decision_basis_commit = fc360d1e57f04fb258e11821ffd3eb2c376828f2
manager_review_status = PERFORMED
manager_review_classification = PASS
material_findings = NONE
required_corrections = NONE
owner_selection_matrix_id = C3_OWNER_SELECTION_MATRIX_V1
owner_selection_matrix_status = ACCEPTED
remaining_material_owner_decisions = NONE
authorized_phase = C3_PYTHON_ENVIRONMENT_AND_DEPENDENCY_RECONSTRUCTION
authorized_scope = BOUNDED_C3_ENVIRONMENT_DEPENDENCY_CONFIGURATION_AND_OFFLINE_DIAGNOSTICS_ONLY
authorized_recording_branch = c3-authorization-activation-alignment
authorized_merge_method = SQUASH
C3_activation_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION
C4_authorization_effect = NONE
```

This map does not independently authorize or activate C3. `2v.GOV.08`
becomes effective only when read with the accepted decision and aligned
controlling state on canonical `main` after successful validation of the exact
activation-alignment squash commit.

It does not authorize C4 or any later phase.

### 2v.GOV.09 — C3 completion evidence

```text
2v_record = 2v.GOV.09
record_type = C3_COMPLETION_AND_CLOSURE_DECISION
record_path = docs/decisions/C3_completion_decision.md
decision_id = GOV-DEC-0008
owner_completion_decision_status = ACCEPTED
C3_technical_outcome = PASS
final_C3_technical_commit = 3702d67f5a91edf223f0fd7659c0edb05966dcf9
final_C3_CI_run = 32067551562
final_C3_CI_conclusion = SUCCESS
completion_alignment_status = RECORDED_AND_ALIGNED
C3_completion_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION
C4_authorization_effect = NONE
authorization_effect = NONE_BY_THIS_MAP
```

This map does not independently close C3. `2v.GOV.09` records the accepted
completion decision and becomes effective only when read with the aligned
controlling state on canonical `main` after successful exact post-merge
validation of the completion-alignment squash commit.

It does not authorize C4 or any later phase.

### 2v.GOV.10 — C4 authorization canonical recording

```text
2v_record = 2v.GOV.10
record_type = C4_PHASE_AUTHORIZATION_CANONICAL_RECORDING
record_path = docs/decisions/C4_authorization_decision.md
decision_id = GOV-DEC-0009
owner_acceptance_status = ACCEPTED
OWNER_DECISION_ALREADY_MADE = YES
CANONICAL_RECORDING_PREVIOUSLY_MISSING = YES
NEW_SUBSTANTIVE_AUTHORIZATION_CREATED_BY_THIS_ALIGNMENT = NO
authorized_phase = C4_SELECTED_CODE_MIGRATION_ADAPTATION_AND_VERIFICATION
C4_scope = BOUNDED_SELECTED_CODE_MIGRATION_ADAPTATION_AND_VERIFICATION
selected_C4_surface = OWNER_ACCEPTED_21_ITEM_BOUNDED_OFFLINE_C4_SUBSET
selected_item_count = 21
excluded_item_count = 2
deferred_item_count = 18
C4_authorization_status = AUTHORIZED
C4_authorization_effect = EFFECTIVE
authorization_effect = NONE_BY_THIS_MAP
```

This map does not independently authorize or activate C4. `2v.GOV.10`
navigates to the canonical record of the already-issued Owner authorization.
Current C4 lifecycle and authorization state remain controlled by
`PROJECT_CONTEXT.md`.

### 2v.GOV.11 — C4 completion evidence

```text
2v_record = 2v.GOV.11
record_type = C4_COMPLETION_AND_CLOSURE_DECISION
record_path = docs/decisions/C4_completion_decision.md
decision_id = GOV-DEC-0010
accepted_C4_technical_main = 86391543fc1f3b5e2ff8b98624baac004bdf6502
owner_completion_decision_status = ACCEPTED
owner_decision = ACCEPT_C4_TECHNICAL_COMPLETION_AND_AUTHORIZE_BOUNDED_C4_COMPLETION_ALIGNMENT_RECORDING
C4_completion_status = ACCEPTED
final_independent_C4_technical_closeout_audit = PASS
selected_C4_subset_completion = 21_OF_21_COMPLETE
required_additional_C4_technical_work = NONE
C4_completion_effect = EFFECTIVE__ALIGNED_TARGET
authorization_effect = NONE_BY_THIS_MAP
C5_authorization_effect = NONE
```

This map does not independently close C4 or authorize C5. `2v.GOV.11`
records the accepted C4 completion evidence for lifecycle navigation.

The later accepted Owner C5 authorization is recorded separately by
`2v.GOV.12`; this historical C4 record does not establish current C5
activation.

### 2v.GOV.12 — C5 authorization canonical recording

```text
2v_record = 2v.GOV.12
record_type = C5_PHASE_AUTHORIZATION_CANONICAL_RECORDING
record_path = docs/decisions/C5_authorization_decision.md
decision_id = GOV-DEC-0011
OWNER_DECISION_ALREADY_MADE = YES
C5_authorization_status = AUTHORIZED
C5_owner_decision_status = ACCEPTED
authorized_phase = C5_DATA_SOURCE_CALENDAR_AND_INITIAL_UNIVERSE_DECISION
authorization_effect = NONE_BY_THIS_MAP
C5_activation_condition = REQUIRES_CANONICAL_STAGE_A_ALIGNMENT_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION_BEFORE_CURRENT_STATE_ACTIVATION_RECORDING
C6_authorization_effect = NONE
```

This map does not independently authorize or activate C5.

`2v.GOV.12` records the accepted Owner authorization as governance evidence.
Current lifecycle state continues to come from `PROJECT_CONTEXT.md`.

The Stage A exact post-merge validation was an activation precondition. C5 was
subsequently activated and its substantive decision work was completed.

Current lifecycle state remains controlled by `PROJECT_CONTEXT.md`; see
`2v.GOV.13` for accepted C5 completion and closure evidence.

### 2v.GOV.13 — C5 completion and closure decision

```text
2v_record = 2v.GOV.13
record_type = C5_COMPLETION_AND_CLOSURE_DECISION
record_path = docs/decisions/C5_completion_decision.md
decision_id = GOV-DEC-0012
owner_completion_decision_status = ACCEPTED
owner_decision = ACCEPT_C5_COMPLETION_AND_CLOSURE
accepted_C5_scientific_main = 1398c972155951b4ec7d1a6b2789587271551754
C5_exit_readiness = PASS_READY_FOR_OWNER_ADMIN_C5_COMPLETION_DECISION
DATA_SOURCE_CALENDAR_AND_UNIVERSE_DECISION = ACCEPTED_AND_AUDITED
C5_scientific_decision_work = COMPLETE
C5_completion_status = ACCEPTED
C5_completion_effect = EFFECTIVE__ALIGNED_TARGET
additional_C5_scientific_work_required = NO
material_unresolved_C5_items = NONE
POST_C5_PRE_C6_RL_DESIGN_ALIGNMENT = REQUIRED_BEFORE_C6_DATASET_CONTRACT_FREEZE
C6_AUTHORIZATION = SEPARATE_OWNER_ADMIN_DECISION
C6_authorization_effect = NONE
authorization_effect = NONE_BY_THIS_MAP
```

This map does not independently close C5 or authorize C6. `2v.GOV.13`
navigates to the Owner-accepted C5 completion evidence.

The post-C5/pre-C6 RL-design alignment requirement is a boundary/navigation
note only. It does not reopen C5, authorize that alignment work, authorize
model development, or authorize C6.

### GOV-DEC-0017 — Post-C6 universe design supersession navigation

```text
record_type = POST_C6_UNIVERSE_DESIGN_SUPERSESSION_DECISION
record_path = docs/decisions/post_C6_universe_design_supersession_decision.md
decision_id = GOV-DEC-0017
owner_decision = AUTHORIZE_LOCALIZED_SUPERSESSION_OF_TOP_120_UNIVERSE_REQUIREMENT
decision_effect = LOCALIZED_SEMANTIC_SUPERSESSION_ONLY
authorization_effect = NONE_BY_THIS_MAP
C6_material_reopen = NO
C7_authorization_effect = NONE
```

This reference navigates to the Owner-authorized material decision. This map
does not control its current lifecycle effect, freeze the actual primary
universe, authorize data generation, or authorize C7. Broad current lifecycle
and authorization state remain controlled by `PROJECT_CONTEXT.md`.

### 2v.DATA.01 — C5 provider strategy decision

```text
2v_record = 2v.DATA.01
record_type = C5_SUBSTANTIVE_PROVIDER_DATA_SOURCE_DECISION_EVIDENCE
record_path = docs/decisions/C5_provider_strategy_decision.md
authorization_effect = NONE_BY_THIS_MAP
provider_purchase_authorization_effect = NONE
provider_account_authorization_effect = NONE
market_data_acquisition_authorization_effect = NONE
dataset_generation_authorization_effect = NONE
C6_authorization_effect = NONE
```

This curated record identifies the substantive C5 provider/data-source
decision evidence. The substantive decision remains in
`docs/decisions/C5_provider_strategy_decision.md`.

This curated record has no authorization effect by itself. It does not
control lifecycle state, independently authorize work, authorize a provider
purchase or provider-account activity, authorize market-data acquisition or
dataset generation, authorize C6, or establish or track a current checkpoint.

### 2v.DATA.02 — C5 historical-universe timing decision

```text
2v_record = 2v.DATA.02
record_type = C5_SUBSTANTIVE_HISTORICAL_UNIVERSE_TIMING_DECISION_EVIDENCE
record_path = docs/decisions/C5_historical_universe_timing_decision.md
authorization_effect = NONE_BY_THIS_MAP
C6_authorization_effect = NONE
```

### 2v.DATA.03 — C5 historical-universe eligibility and PIT evidence decision

```text
2v_record = 2v.DATA.03
record_type = C5_SUBSTANTIVE_HISTORICAL_UNIVERSE_ELIGIBILITY_PIT_DECISION_EVIDENCE
record_path = docs/decisions/C5_historical_universe_eligibility_decision.md
authorization_effect = NONE_BY_THIS_MAP
provider_account_activity = NONE
market_data_acquisition = NONE
dataset_generation = NONE
C6_authorization_effect = NONE
```

### 2v.DATA.04 — C5 calendar, cost, and regime decision

```text
2v_record = 2v.DATA.04
record_type = C5_SUBSTANTIVE_CALENDAR_COST_REGIME_DECISION_EVIDENCE
record_path = docs/decisions/C5_calendar_cost_regime_decision.md
authorization_effect = NONE_BY_THIS_MAP
CALENDAR_GAP_STATUS = RESOLVED
SPREADS_EXPECTED_COSTS_GAP_STATUS = RESOLVED
REGIME_DIVERSITY_GAP_STATUS = RESOLVED
C6_authorization_effect = NONE
```

These curated C5 data records provide navigation only. They do not control
current lifecycle state or authorize provider, data, model, RL-design, or
later-phase execution.

### 2v.LEGACY.01 — C1 bounded historical inventory and functional crosswalk

```text
2v_record = 2v.LEGACY.01
record_type = C1_BOUNDED_HISTORICAL_INVENTORY_AND_FUNCTIONAL_CROSSWALK
record_path = docs/reports/C1_legacy_evidence_and_architecture_report.md
authorization_effect = NONE
```

### 2v.LEGACY.02 — C1 legacy evidence retention matrix

```text
2v_record = 2v.LEGACY.02
record_type = C1_LEGACY_EVIDENCE_RETENTION_MATRIX
record_path = docs/migration/legacy_evidence_retention_matrix.csv
authorization_effect = NONE
```

### 2v.ARCH.01 — C1 technical migration manifest

```text
2v_record = 2v.ARCH.01
record_type = C1_TECHNICAL_MIGRATION_MANIFEST
record_path = docs/migration/technical_migration_manifest.yaml
authorization_effect = NONE
```

### 2v.ARCH.02 — C1 legacy evidence and architecture report

```text
2v_record = 2v.ARCH.02
record_type = C1_LEGACY_EVIDENCE_AND_ARCHITECTURE_REPORT
record_path = docs/reports/C1_legacy_evidence_and_architecture_report.md
authorization_effect = NONE
```

No curated record independently authorizes work.

`2v.GOV.01` should link:

- `PROJECT_CONTEXT.md`
- `docs/workflows/milestone_review_reference_map.md`
- `docs/workflows/future_validation_training_reference_map.md`
- `docs/decisions/C0_governance_foundation_decision.md`
- `docs/templates/C1_legacy_evidence_retention_matrix_template.csv`
- `docs/templates/C1_technical_migration_manifest_template.yaml`
- `docs/templates/C1_legacy_evidence_and_architecture_report_template.md`
- `README.md`
- `CONTRIBUTING.md`
- `docs/governance/repository_protection_conventions.md`
- `docs/audits/C0_independent_governance_foundation_audit_instructions.md`

## 9. C1 review method

For each bounded historical section, C1:

1. Identified applicable exact legacy 2v entries where defensible and otherwise
   recorded direct, contextual, unresolved, or no-direct functional mappings
   with the associated records.
2. Determined materiality.
3. Reviewed decisive and materially supporting evidence.
4. Identified superseding corrections.
5. Separated durable controls from one-time procedures.
6. Classified retained evidence.
7. Determined consolidation targets and future-phase relevance.
8. Proposed curated new 2v references.
9. Recorded technical migration recommendations separately.

Required classifications were:

```text
CARRY_FORWARD
SUMMARIZE_AND_REFERENCE
HISTORICAL_ARCHIVE_ONLY
OBSOLETE_OR_SUPERSEDED
```

## 10. C1 templates and outputs

C0 templates:

```text
docs/templates/C1_legacy_evidence_retention_matrix_template.csv
docs/templates/C1_technical_migration_manifest_template.yaml
docs/templates/C1_legacy_evidence_and_architecture_report_template.md
```

Completed C1 outputs:

```text
docs/migration/legacy_evidence_retention_matrix.csv
docs/migration/technical_migration_manifest.yaml
docs/reports/C1_legacy_evidence_and_architecture_report.md
```

## 11. C1 completion standard

C1 closed after:

1. Every section in the accepted bounded inventory was reviewed.
2. Applicable legacy 2v entries or functional mappings were identified.
3. Material evidence was recorded in the completed retention matrix.
4. Durable controls, limitations, and consolidation decisions were captured.
5. Material technical assets were recorded in the completed manifest.
6. The curated 2v structure was accepted.
7. The C1 summary report was completed and accepted.
8. The owner accepted the recommendations and completion decision.
9. One risk-proportional independent C1 audit passed.
10. No executable technical migration occurred in the reviewed repository and GitHub evidence.
11. The accepted decision was validated and merged through pull request #8.
12. The aligned controlling state recorded `C1_COMPLETED`.

```text
C1_phase_exit_status = ACCEPTED_AND_EFFECTIVE_THROUGH_ALIGNED_CONTROLLING_STATE
C1_completion_effect = EFFECTIVE
C2_authorization_decision = docs/decisions/C2_authorization_decision.md
C2_authorization_status = AUTHORIZED
C2_completion_decision = docs/decisions/C2_completion_decision.md
C2_completion_decision_id = GOV-DEC-0006
C2_completion_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_POST_MERGE_VALIDATION
C3_authorization_decision = docs/decisions/C3_authorization_decision.md
C3_authorization_decision_id = GOV-DEC-0007
C3_authorization_status = AUTHORIZED
C3_authorization_effect = EFFECTIVE
C3_activation_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION
C3_completion_decision = docs/decisions/C3_completion_decision.md
C3_completion_decision_id = GOV-DEC-0008
C3_completion_effect = EFFECTIVE_ONLY_WITH_ALIGNED_CANONICAL_MAIN_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION
C4_authorization_decision = docs/decisions/C4_authorization_decision.md
C4_authorization_decision_id = GOV-DEC-0009
C4_authorization_status = AUTHORIZED
C4_authorization_effect = EFFECTIVE
selected_C4_surface = OWNER_ACCEPTED_21_ITEM_BOUNDED_OFFLINE_C4_SUBSET
C4_completion_decision = docs/decisions/C4_completion_decision.md
C4_completion_decision_id = GOV-DEC-0010
C4_completion_status = ACCEPTED
accepted_C4_technical_main = 86391543fc1f3b5e2ff8b98624baac004bdf6502
final_independent_C4_technical_closeout_audit = PASS
selected_C4_subset_completion = 21_OF_21_COMPLETE
required_additional_C4_technical_work = NONE
C4_completion_effect = EFFECTIVE__ALIGNED_TARGET
C5_entry_prerequisite = SATISFIED__ALIGNED_TARGET
C5_authorization_decision = docs/decisions/C5_authorization_decision.md
C5_authorization_decision_id = GOV-DEC-0011
C5_authorization_status = AUTHORIZED
C5_owner_decision_status = ACCEPTED
authorized_phase = C5_DATA_SOURCE_CALENDAR_AND_INITIAL_UNIVERSE_DECISION
C5_activation_condition = REQUIRES_CANONICAL_STAGE_A_ALIGNMENT_AND_SUCCESSFUL_EXACT_POST_MERGE_VALIDATION_BEFORE_CURRENT_STATE_ACTIVATION_RECORDING
C5_completion_decision = docs/decisions/C5_completion_decision.md
C5_completion_decision_id = GOV-DEC-0012
C5_completion_status = ACCEPTED
C5_completion_effect = EFFECTIVE__ALIGNED_TARGET
POST_C5_PRE_C6_RL_DESIGN_ALIGNMENT = REQUIRED_BEFORE_C6_DATASET_CONTRACT_FREEZE
C6_AUTHORIZATION = SEPARATE_OWNER_ADMIN_DECISION
C6_authorization_effect = NONE
```

## 12. Chronology and verification

Exact chronology should be verified through Git history, accepted decisions, material reports, audits, release tags where applicable, and immutable historical links.

Git history and VS Code confirm technical implementation state. They do not control authorization.

### Accepted A0012 automation milestones — 2026-11-24

This dated entry retains the earlier policy/evidence status; the [final engineering closure](#accepted-final-a0012-nonproduction-engineering--2026-11-27) below records the subsequent acceptance.

Within the existing independent original-lineage U0012 engineering scope,
R1–R7 NONPRODUCTION qualification is accepted at **20/20**; D3 operating
configuration is **CLOSED**, with bounded actual UID502 separation and accepted
case compatibility; post-D3 qualification is accepted at **16/16**; and D1
prospective REAL-format identity engineering is accepted and **CLOSED at 21/21**
inside NONPRODUCTION. Historical UID501 protections are preserved.

The [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-d3-operating-configuration-and-d1-identity-engineering--2026-11-24)
consolidates exact source/archive identities, preservation and qualification
limits. The [Project Context operating roles](../../PROJECT_CONTEXT.md#operating-roles)
identify Codex as MAIN_ENGINEER, ChatGPT as MANAGING and OWNER as final authority;
Codex returns directly to MANAGING without a separate MAIN ChatGPT handoff.

The D1 policy remains proposed; authoritative allocation coverage and exclusive
issuance control remain unresolved. `NO_TUPLE`; `RESERVATION = NOT_ISSUED`;
current D2 P4 remains conditional and unissued. Actual provider qualification and
REAL admission/release/source/state conformance remain unestablished. D02 stays
closed, original Attempt 11 stays permanently stopped, and the original 275
records and Source64 remain immutable. Gate 0C/REAL A0012 remain unauthorized;
U0013 remains prohibited. These accepted engineering milestones preserve the
existing roadmap, completed C6, and separate C7-and-later scientific gates.

### Accepted final A0012 NONPRODUCTION engineering — 2026-11-27

This dated entry retains the accepted engineering and policy status at the November 27 milestone. Subsequent policy adoption and operating observations are recorded below. Consult PROJECT_CONTEXT.md for current lifecycle and authorization state.

The Owner accepted and closed the consolidated original-lineage U0012 engineering
milestone within its tested NONPRODUCTION limits: **59/59** reviewed interface
qualification, followed by **32/32** targeted durable integration (16 physical
persistence/replay/anchor, 12 source preload/origin and four affected regressions).
These separately scoped results reuse dependencies and are not an additive
independent test count. The final **73-file** revision is
`f17a0264f7fb7fb0c1b0aab969c2b68ea67be0453c94ddf59aae690aae24cfe4`.
The [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-final-consolidated-nonproduction-engineering--2026-11-27)
records exact source/archive identities, corrections and limits; the
[source locator](source_evidence_locator.md#other-accepted-nonproduction-engineering-evidence)
provides logical evidence navigation.

The existing project-wide D1 policy design is **Owner-accepted**. Authoritative
domain/alias/status coverage, collision absence, actual exclusive issuer control
and the actual tuple remain unestablished: `NO_TUPLE`;
`RESERVATION = NOT_ISSUED`; current P4 remains conditional and unissued. Later
UID501 synthetic durability/role fixtures do not extend prior actual D3 OS
observations or establish actual provider, REAL release/source/state/custody or
authority conformance. D02 stays closed; original Attempt 11 stays permanently
stopped with consumed authority; original 275 records and Source64 stay immutable.
Gate 0C/REAL A0012 remain unauthorized; U0013 remains prohibited. This map remains
nonauthorizing; OWNER, ChatGPT MANAGING and Codex MAIN_ENGINEER retain their
existing roles. The rich roadmap, completed C6 and all future scientific phases
and entry gates remain unchanged.

### Accepted A0012 prospective candidate and operating evidence — 2026-11-28

Following the accepted 73-file closure, targeted actual-readiness preparation corrected the offline provider-selection binding. The subsequent 77-file prospective candidate added four modules for case selection, independent state, execution-context integration and provider launch control, preserving all 73 corrected parent files. The Owner accepted the candidate within its demonstrated NONPRODUCTION scope.

The later two-file typed-D1 amendment qualified 18/18 integration and 4/4 exclusive persistence, preserving 75 parent files. The Owner adopted the exact amendment, retaining historical nonreuse and UNKNOWN historical coverage while replacing the complete historical-inventory prerequisite only within the defined prospective typed domain. The installation payload was rebound without changing those 77 source files; diagnostic-only provisioning and inert installation preparations were accepted.

Actual diagnostic provisioning and independent root readback passed. The original restricted credential verification failed closed. A targeted macOS correction changed two source modules, preserved the other 75, and rebound the dependent deployment controls. The corrected actual-host verification passed the restricted kernel credential and all six effective-access predicates. The historical failure remains visible. The revised 77-file inert installation and independent root and restricted UID502 source readbacks subsequently passed on the actual host, completing the bounded operating milestone without establishing full REAL admission or execution.

See the [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-prospective-candidate-typed-d1-and-operating-preparation--2026-11-28) for qualification, operating observations and limitations, and the [source evidence locator](source_evidence_locator.md#accepted-prospective-candidate-and-typed-d1-evidence) for exact artifact identities.

This entry is nonauthorizing milestone history. Current lifecycle and authorization state is governed only by PROJECT_CONTEXT.md and applicable Owner decisions. No scientific roadmap, methodology, future entry gate or authorization boundary is changed.

### Accepted Operation E recovery and successor78 deployment — 2026-11-29

The subsequent consolidated operating automation and positive execution/proof engineering were accepted within their NONPRODUCTION limits. Targeted deployment, ACL, retention recovery, fresh-interpreter and bootstrap corrections preserved the selected 78-file source and scientific mechanisms. Actual Operation E recovery and independent readback then passed without repersisting adoption records or converting historical failures into successful persistence receipts. Actual successor78 inert installation and independent root and UID502 source readbacks passed. Both operating milestones are closed within the accepted OWNER-reported scope.

See the [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-operation-e-recovery-and-successor78-deployment--2026-11-29) and [source evidence locator](source_evidence_locator.md#accepted-operation-e-and-successor78-evidence) for evidence and exact limits. The historical engineering records above remain unchanged. These earlier milestones did not themselves establish F/G/H. Subsequent accepted Stage3 material reconciliation, permanent reservation, current P4 and independent genesis/attestation closed F/G/H on 2026-11-30. Provider qualification remains held; neither these milestones nor this map establish Gate 0C, REAL execution or scientific acceptance. This map supplies no authorization or active-work tracking; consult PROJECT_CONTEXT.md and applicable Owner decisions.

### Direct Responses provider transition and qualification closure — 2026-12-03

Native engineering closed at the proportionality boundary. Direct Responses bounded engineering and actual diagnostic operating preparation were accepted within their demonstrated limits. Original D01 ended in authentication rejection with a MANAGING prerequisite-verification failure; the corrected procedure was applied during Fresh02, which ended in an unexpected-descendant controlled stop. Both subsequent offline experimental harnesses stopped at environment validation; neither A/B branch ran. The Owner accepted final compatibility disposition B under the stopping rule and discontinued the current qualification effort. See the [consolidated technical report](../reports/direct_responses_provider_transition_and_qualification.md) for scope, distinct outcomes and limitations. Authenticated provider qualification and scientific operating compatibility were not established. This historical milestone grants no authority.

### Accepted Platform03 actual NONPRODUCTION provider qualification — 2026-12-04

Subsequent Owner-authorized offline A/B comparison reproduced SDK platform subprocess behavior and eliminated it with explicit platform binding while preserving the measured request and headers. Targeted Platform03 correction, actual installation/readback, preflight, one bounded actual provider diagnostic and 15/15 metadata verification passed within their stated scopes. The Owner accepted the diagnostic and financial reconciliation: one dashboard request, 132 tokens, $0.00054, and 25.014198 seconds observed locally. The [consolidated technical report](../reports/direct_responses_provider_transition_and_qualification.md) records the historical stops, limits and remaining scientific prerequisites. This milestone is not scientific acceptance, REAL admission, a current-state tracker or authorization; consult PROJECT_CONTEXT.md and applicable Owner decisions.

### Original U0012 local preparation engineering milestone — 2026-12-05

Owner-accepted V2–V5 targeted engineering corrections and bounded local preparation preserve the original scientific objective. V2 installation, V3 replacement, and V4 replacement/namespace readbacks passed; the V5 return reports installation/readback, 56-object transport and original-frame verification before the runtime dependency-origin stop. The [consolidated technical report](../reports/direct_responses_provider_transition_and_qualification.md#9-interim-original-u0012-scientific-operating-preparation--2026-12-05) records the distinct historical failures, retired local authorizations, provisional V5 evidence boundary and later proportionality inputs. The V5 Terminal reconciliation and metadata completion remain pending at this cutoff. This is historical engineering navigation, not an accepted scientific evidence registry entry or authority.

### Original U0012 V7 preparation and Attempt12 operating return — 2026-12-05

Actual V7 metadata preparation and independent readback passed. Subsequent final admission and one-use consumption passed before a controlled invocation/acceptance stop. See [technical report section 10](../reports/direct_responses_provider_transition_and_qualification.md#10-v6v7-completion-and-attempt12-controlled-stop--2026-12-05) for distinct V6/V7 outcomes, final admission boundaries, subsequent bounded outcome reconciliation (RESERVED/CONSUMED, no recoverable response identified, no incremental recorded provider usage) and operational proportionality evidence. The Owner closed Attempt12 within the demonstrated evidence scope; the subsequent engineering transition is nonproduction and does not authorize another attempt. This is historical navigation, not scientific acceptance or authority.

### Owner-adopted simplified operating architecture — 2026-12-05

The Owner adopted MANAGING V4's simplified operating approach for original U0012 and sustainable engineering operations. See the [operating roles](../../PROJECT_CONTEXT.md#operating-roles), [standing Codex instructions](../../AGENTS.md) and [engineering reference](automation_reliability_engineering_reference.md) for current guidance. Direct MANAGING–Codex coordination, optional MAIN and independent material ADMIN review preserve OWNER final authority. This is an operating decision, not evidence of actual persistent workspace qualification, native integrated testing, custody implementation, scientific acceptance or measured efficiency gains. Historical operating milestones and scientific gates remain unchanged. This entry is nonauthorizing and not a work tracker.

### Original U0012 operating contract simplification and derivative milestone — 2026-12-11

See [technical report section 11](../reports/direct_responses_provider_transition_and_qualification.md#11-original-u0012-engineering-progress-and-operating-contract-simplification--2026-12-11) for the Owner's material policy decision, Candidate A/M1–M3/Q1–Q3 engineering, bounded operating failures, simplified derivative and evidence limits. See the [source locator](source_evidence_locator.md#accepted-original-u0012-operating-derivative-2026-12-11) for safe source identities. This milestone is NONPRODUCTION engineering evidence, not a scientific registry entry, native physical qualification, release, or authority. Current lifecycle status remains in Project Context.

### Original U0012 native physical confirmation — 2026-12-12

See [technical report section 12](../reports/direct_responses_provider_transition_and_qualification.md#12-original-u0012-native-physical-confirmation-and-hybrid-automation--2026-12-12) for the accepted fixed NONPRODUCTION physical confirmation, risk-based runtime-integrity lesson, human-in-the-loop operating approach and limits; see the [source locator](source_evidence_locator.md#accepted-original-u0012-native-physical-confirmation-2026-12-12) for safe source identities. The physical confirmation is closed within scope; it is not scientific acceptance, final UID502 scientific readback, an installed release or execution authority. Current lifecycle state remains in Project Context.

### Original U0012 integrated functional qualification and native boundary simplification — 2026-12-15

See [technical report section 13](../reports/direct_responses_provider_transition_and_qualification.md#13-original-u0012-integrated-functional-qualification-and-native-boundary-simplification--2026-12-15) for the consolidated recovery, fixture-only Darwin functional joins, Owner-adopted combined-evidence approach, exclusive capture-handoff correction and proportionate native/offline preparation, including the accepted targeted custody correction, early offline controlled stop, authoritative read-only preflight, bounded host metadata findings, accepted stopping decision and unresolved connectivity/monitoring prerequisites. See the [source locator](source_evidence_locator.md#accepted-original-u0012-functional-qualification-and-handoff-2026-12-15) for accepted public-safe source identities. This is historical NONPRODUCTION engineering navigation, not new scientific evidence, native physical acceptance, an operating release or authorization. Current lifecycle state remains in Project Context.


### Original U0012 qualified successor, publication and scientific recovery — 2026-12-26

See [technical report section 14](../reports/direct_responses_provider_transition_and_qualification.md#14-original-u0012-qualified-successor-publication-and-scientific-recovery--2026-12-26) for accepted scoped native/functional qualification, both inert successor installations/readbacks, authenticated partial publication and eventual complete 21-record readback, the controlled scientific invocation stop and subsequent accepted metadata recovery. The original checkpoint and unused supplemental admission remain preserved; the occupied collector sink is nonreusable and no recoverable scientific result was identified. The [source locator](source_evidence_locator.md#accepted-original-u0012-qualified-successor-and-recovery-milestones-2026-12-26) records accepted evidence navigation and scope limits. The subsequent [V3 decision](../decisions/original_u0012_v3_publication_decision.md) records adopted applicability and publication closure. [Section 15](../reports/direct_responses_provider_transition_and_qualification.md#15-original-u0012-v3-installation-and-publication) covers the status correction, separate capture, qualification limits, four-process readback and subsequent accepted pre-invocation readiness assessment. No scientific acceptance follows. Current lifecycle status is in Project Context; this is historical navigation, not a scientific registry entry or work tracker.

### Original U0012 V3 invocation stop and diagnostic recovery — 2026-12-28

See [technical report section 16](../reports/direct_responses_provider_transition_and_qualification.md#16-original-u0012-v3-invocation-stop-and-diagnostic-recovery--2026-12-28) for the failed V3 initialization and historical uncertainty, sanitized reporting correction, preserve-first adoption, independent code readback, distinct native negative probe and source-only FD9 reconciliation. The [source locator](source_evidence_locator.md#original-u0012-v3-diagnostic-and-fd9-recovery-references-2026-12-28) distinguishes the nonapplied derivative from installed code. These are operating/engineering milestones, not scientific acceptance, renewed invocation authority or a scientific registry entry. Current lifecycle and authorization state remain in Project Context.

### Original U0012 final operating recovery and strategic pause — 2026-12-31

See [technical report section 17](../reports/direct_responses_provider_transition_and_qualification.md#17-original-u0012-final-operating-recovery-and-strategic-pause--2026-12-31) for completed FD9 operative adoption/readback, capture preservation and transition, exact successor publication/readback, the subsequent scientific STOP_PRESERVE, bounded diagnostic/state/provider evidence limits and the Owner-accepted decision to retain V3 under controlled HOLD rather than implement the staged alternative. The [source locator](source_evidence_locator.md#original-u0012-final-operating-recovery-references-2026-12-31) provides public-safe engineering provenance. Campaign closure remains contingent on documentation publication and local synchronization; no scientific acceptance, renewed permission or progression follows. Current lifecycle and authorization boundaries remain in Project Context; this entry is historical navigation, not a scientific registry entry.

## 13. Accepted scientific evidence registry

```text
ACCEPTED_SCIENTIFIC_EVIDENCE_REGISTRY = ACTIVE
NON_AUTHORIZING = YES
authorization_effect = NONE_BY_ITSELF
```

This registry records accepted scientific evidence identities and supersession
relationships. It does not authorize selection, freeze, characterization,
dataset generation, model work, final-holdout access, or C7.

### Accepted evidence ID index

| Record | Accepted evidence subject |
|---|---|
| `EVID_POSTC6_FORMATION_FRAME_CONSTRUCTION_001` | 14,891 constructed securities; population-completeness limitation |
| `EVID_POSTC6_AVAILABLE_ELIGIBLE_POOL_619_001` | 619 certified available candidates; pool is not a frozen universe |
| `EVID_POSTC6_FROZEN_UNIVERSE_SELECTION_PROTOCOL_42_001` | Accepted predeclared 42-security selection protocol and criteria |
| `EVID_POSTC6_PREFREEZE_SELECTION_INPUT_619_001` | Accepted prefreeze selection inputs |
| `EVID_POSTC6_LEGACY_THREE_SECURITY_SELECTION_STATE_001` | Historical three-security selection evidence |
| `EVID_POSTC6_SELECTED_UNFROZEN_42_001` | Historical selected 42 before current freeze |
| `EVID_POSTC6_SELECTED42_CHARACTERIZATION_PROTOCOL_001` | Accepted characterization methodology |
| `EVID_POSTC6_SELECTED42_CHARACTERIZATION_COMPLETE_001` | Completed characterization, findings and limitations |
| `EVID_POSTC6_FIXED42_FREEZE_001` | Accepted fixed-42 identity and freeze status |

The complete original evidence records remain below, including the accepted
selection protocol, scientific limitations, artifact references, identity hashes
and supersession relationships. Expand only when those details are needed.

<details>
<summary>Show full accepted scientific evidence records</summary>

### EVID_POSTC6_FORMATION_FRAME_CONSTRUCTION_001

```text
EVIDENCE_ID = EVID_POSTC6_FORMATION_FRAME_CONSTRUCTION_001
SUBJECT = POST_C6_POINT_IN_TIME_FORMATION_FRAME_CONSTRUCTION
STATUS = ACCEPTED
EXACT_ACCEPTED_CONCLUSION = 14891_EXACT_SECURITIES_CONSTRUCTED__FORMATION_FRAME_COMPLETENESS_NOT_ESTABLISHED__OWNER_ACCEPTED_INCOMPLETE_FRAME_AS_MATERIAL_LIMITATION
SCOPE = BOUNDED_CONSTRUCTED_FRAME_AND_DISCLOSED_LIMITATION
DOES_NOT_ESTABLISH = COMPLETE_FORMATION_DATE_ELIGIBLE_POPULATION
AUTHORITATIVE_ARTIFACT = reference_population_construction_complete_corrected_result_20260919T204611Z.zip
ARTIFACT_SHA256 = e2809dc6b8d42fa468bfee21470245cc09e5430af5c68cd883b1e4949c415590
CONTROLLING_DECISION = OWNER_ACCEPT_INCOMPLETE_FORMATION_FRAME_LIMITATION
SUPERSEDES = NONE
SUPERSEDED_BY = NONE
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

### EVID_POSTC6_AVAILABLE_ELIGIBLE_POOL_619_001

```text
EVIDENCE_ID = EVID_POSTC6_AVAILABLE_ELIGIBLE_POOL_619_001
SUBJECT = POSITIVELY_CERTIFIED_AVAILABLE_ELIGIBLE_CANDIDATE_POOL
STATUS = ACCEPTED
EXACT_ACCEPTED_CONCLUSION = 619_EXACT_SECURITIES_POSITIVELY_CERTIFIED_ELIGIBLE__AVAILABLE_AS_UNFROZEN_EXPERIMENTAL_SELECTION_CANDIDATE_POOL
SCOPE = AVAILABLE_ELIGIBLE_CANDIDATE_POOL_ONLY
DOES_NOT_ESTABLISH = COMPLETE_FORMATION_DATE_ELIGIBLE_POPULATION / FROZEN_EXPERIMENTAL_UNIVERSE
AUTHORITATIVE_ARTIFACT = positively_certified_eligible.csv WITHIN reference_population_construction_complete_corrected_result_20260919T204611Z.zip
ARTIFACT_SHA256 = aed6f9e137b52948ebd4c2385c84b5a2b39e2ddd8c7be90fe1f30fa8415cb7c7
CONTROLLING_DECISION = OWNER_PRESERVE_619_AS_AVAILABLE_ELIGIBLE_CANDIDATE_POOL
SUPERSEDES = OLD_3_SECURITY_CURRENT_SELECTION_STATE
SUPERSEDED_BY = NONE
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

### EVID_POSTC6_FROZEN_UNIVERSE_SELECTION_PROTOCOL_42_001

```text
EVIDENCE_ID = EVID_POSTC6_FROZEN_UNIVERSE_SELECTION_PROTOCOL_42_001
SUBJECT = PREDECLARED_FROZEN_EXPERIMENTAL_UNIVERSE_SELECTION_PROTOCOL
STATUS = ACCEPTED
SCOPE = FUTURE_DETERMINISTIC_SELECTION_RULE
DOES_NOT_ESTABLISH = ACTUAL_SELECTED_SECURITIES / UNIVERSE_FREEZE
AUTHORITATIVE_ARTIFACT = OWNER_ACCEPTED_SELECTION_PROTOCOL_RECORDED_IN_THIS_REFERENCE_MAP
ARTIFACT_SHA256 = NOT_APPLICABLE__RULE_RECORD
CONTROLLING_DECISION = OWNER_ACCEPT_PREDECLARED_FROZEN_EXPERIMENTAL_UNIVERSE_SELECTION_PROTOCOL
SUPERSEDES = OLD_3_SECURITY_CURRENT_SELECTION_PURPOSE
SUPERSEDED_BY = NONE

TARGET_COUNT =
42

PRIMARY_ALLOCATION_DIMENSION =
PIT_SECTOR_1987_SIC_DIVISION

SECTOR_BASE_ALLOCATION_FOR_EACH_NONEMPTY_SECTOR =
MIN(2, N_SECTOR)

SECTOR_MAXIMUM =
MIN(8, N_SECTOR)

SECTOR_REMAINING_WEIGHT =
SQRT(N_SECTOR)

SECTOR_INTEGER_ALLOCATION =
MODIFIED_HAMILTON_LARGEST_REMAINDER

SECTOR_REMAINING_ALLOCATION_PROCEDURE =
1__COMPUTE_IDEAL_REMAINING_ALLOCATIONS_FROM_SQRT_N_SECTOR_WEIGHTS_AMONG_SECTORS_WITH_REMAINING_CAPACITY
2__ASSIGN_INTEGER_FLOORS
3__ASSIGN_REMAINING_SEATS_BY_DESCENDING_FRACTIONAL_REMAINDER
4__FRACTIONAL_REMAINDER_TIE_BREAK_ASCENDING_CANONICAL_SECTOR_CODE
5__WHEN_SECTOR_REACHES_CAP_OR_AVAILABLE_SECURITY_COUNT_REMOVE_FROM_REMAINING_ALLOCATION_POOL_AND_DETERMINISTICALLY_RECOMPUTE_REMAINING_WEIGHTS

SECTOR_QUOTAS =
HARD

EXCHANGE_FAMILIES =
NYSE
NASDAQ
NYSE_AMERICAN

EXCHANGE_BASE_TARGET =
MIN(2, N_EXCHANGE)_FOR_EACH_NONEMPTY_EXCHANGE

EXCHANGE_REMAINING_ALLOCATION =
PROPORTIONAL_TO_619_CANDIDATE_POOL_EXCHANGE_COUNTS

EXCHANGE_INTEGER_ALLOCATION =
MODIFIED_HAMILTON_LARGEST_REMAINDER

EXCHANGE_REMAINDER_TIE =
ASCENDING_CANONICAL_EXCHANGE_CODE

EXCHANGE_TARGETS =
SOFT_GLOBAL_MARGINAL_TARGETS

LIQUIDITY_MEASURE =
ACCEPTED_C5_TRAILING_60_COMPLETED_SESSION_MEDIAN_DAILY_DOLLAR_VOLUME

LIQUIDITY_RANK_ORDER =
VALUE_DESCENDING
THEN_GLOBAL_HASH_RANK_ASCENDING

LIQUIDITY_BANDS =
HIGH_FIRST_207
MIDDLE_NEXT_206
LOW_FINAL_206

LIQUIDITY_SELECTION_TARGETS =
14_HIGH
14_MIDDLE
14_LOW

LIQUIDITY_TARGETS =
SOFT_GLOBAL_MARGINAL_TARGETS

SHARE_CLASS_IDENTITY =
EACH_ELIGIBLE_SHARE_CLASS_REMAINS_A_DISTINCT_CANDIDATE_SECURITY

ONE_SECURITY_PER_ISSUER =
HARD_SELECTION_CONSTRAINT

NO_ISSUER_COLLAPSE =
YES

OPTIMIZATION_PRIORITY =
1__SATISFY_EXACT_SECTOR_QUOTAS
2__SATISFY_ONE_SECURITY_PER_ISSUER
3__MINIMIZE_MAXIMUM_ABSOLUTE_DEVIATION_FROM_ALL_EXCHANGE_AND_LIQUIDITY_TARGETS
4__MINIMIZE_TOTAL_ABSOLUTE_DEVIATION_FROM_ALL_EXCHANGE_AND_LIQUIDITY_TARGETS
5__SET_LEVEL_LEXICOGRAPHIC_HASH_TIE_BREAK

H_i =
SHA256(
UTF8(
"QTRP_FROZEN_EXPERIMENTAL_UNIVERSE_V1|" + STABLE_SECURITY_ID
)
)

GLOBAL_HASH_RANK =
SORT_BY(
H_i_ASCENDING,
STABLE_SECURITY_ID_ASCENDING
)

SHA256_COLLISION_RULE =
STABLE_SECURITY_ID_ASCENDING__FINAL_SECURITY_LEVEL_COLLISION_BREAK

SET_LEVEL_TIE_BREAK_PROCEDURE =
FOR_EACH_COMPETING_SET_TAKE_SELECTED_GLOBAL_HASH_RANK_VALUES
SORT_RANKS_ASCENDING
CONSTRUCT_ORDERED_RANK_VECTOR

FINAL_SET =
LEXICOGRAPHICALLY_SMALLEST_ASCENDING_GLOBAL_HASH_RANK_VECTOR

NO_RANDOM_SEED =
YES

INSUFFICIENT_SECTOR_RULE =
IF_SECTOR_AVAILABLE_COUNT_BELOW_ALLOCATED_QUOTA:
TAKE_ALL_FEASIBLE_SECURITIES
RETURN_UNUSED_SLOTS_TO_SECTOR_ALLOCATION_POOL
REDISTRIBUTE_USING_THE_SAME_MODIFIED_HAMILTON_RULE

IF_ONE_SECURITY_PER_ISSUER_MAKES_SECTOR_QUOTA_INFEASIBLE:
USE_MAXIMUM_FEASIBLE_DISTINCT_ISSUER_COUNT
REDISTRIBUTE_DEFICIT_USING_THE_SAME_RULE

IF_42_CANNOT_BE_SELECTED_WITHOUT_BREAKING_A_HARD_RULE:
STOP
RETURN_TO_MANAGING
NO_DISCRETIONARY_REPLACEMENT

MARKET_CAP_USED =
NO

FUTURE_INFORMATION_USED =
NO

MODEL_PERFORMANCE_USED =
NO

FINAL_HOLDOUT_USED =
NO

POST_HOC_REPLACEMENT =
NO

SAME_EVENTUAL_FROZEN_UNIVERSE_REQUIRED_FOR =
PPO
SAC
RECURRENTPPO
RF_GATED_VARIANTS
XGBOOST_GATED_VARIANTS

NON_AUTHORIZING =
YES

ACTUAL_SELECTION_AUTHORITY =
NO

UNIVERSE_FREEZE_AUTHORITY =
NO

REOPEN_CONDITIONS = SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

### EVID_POSTC6_PREFREEZE_SELECTION_INPUT_619_001

```text
EVIDENCE_ID = EVID_POSTC6_PREFREEZE_SELECTION_INPUT_619_001
SUBJECT = COMPLETE_NONSELECTING_619_ROW_PREFREEZE_SELECTION_INPUT
STATUS = ACCEPTED
EXACT_ACCEPTED_CONCLUSION = 619_OF_619_REQUIRED_SECTOR_EXCHANGE_LIQUIDITY_ISSUER_INPUTS_COMPLETE__CUTOFF_ADMISSIBLE__REPRODUCIBLE__NO_SELECTION_EXECUTED
SCOPE = INPUTS_REQUIRED_TO_APPLY_ACCEPTED_42_SECURITY_PROTOCOL
DOES_NOT_ESTABLISH = ACTUAL_42_SECURITY_SELECTION / UNIVERSE_FREEZE
AUTHORITATIVE_ARTIFACT = pre_freeze_selection_input_619.csv
ARTIFACT_SHA256 = 46d8b36e43e5a70193e7fd6d273ff6672b21c37b4dc1932a7b643bd27aec8821
SUPPORTING_ARTIFACT = pit_sic_bridge_619_v3.csv
SUPPORTING_ARTIFACT_SHA256 = 5de90b0ac567a1e488dce54b319e242939f6c139517be04423c32a4f3486c091
CONTROLLING_DECISION = OWNER_AUTHORIZE_BOUNDED_PRE_FREEZE_SELECTION_INPUT_COMPLETION_AND_DURABLE_RECORDING
SUPERSEDES = NONE
SUPERSEDED_BY = NONE
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

### EVID_POSTC6_LEGACY_THREE_SECURITY_SELECTION_STATE_001

```text
EVIDENCE_ID = EVID_POSTC6_LEGACY_THREE_SECURITY_SELECTION_STATE_001
SUBJECT = PRIOR_THREE_SECURITY_UNFROZEN_PROVISIONAL_SELECTION_STATE
STATUS = SUPERSEDED
FOR = CURRENT_EXPERIMENTAL_UNIVERSE_SELECTION_PURPOSES
ACCEPTED_HISTORICAL_EVIDENCE_REMAINS_VALID_FOR_WHAT_IT_ESTABLISHED = YES
AUTHORITATIVE_ARTIFACT = docs/reports/post_C6_unfrozen_provisional_corrected_eligible_set.md
HISTORICAL_EVIDENCE_INVALIDATED = NO
SUPERSEDED_BY = EVID_POSTC6_AVAILABLE_ELIGIBLE_POOL_619_001 + EVID_POSTC6_FROZEN_UNIVERSE_SELECTION_PROTOCOL_42_001
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```



### EVID_POSTC6_SELECTED_UNFROZEN_42_001

```text
EVIDENCE_ID = EVID_POSTC6_SELECTED_UNFROZEN_42_001
SUBJECT = DETERMINISTICALLY_SELECTED_UNFROZEN_42_SECURITY_EXPERIMENTAL_UNIVERSE
STATUS = ACCEPTED
EXACT_ACCEPTED_CONCLUSION = TARGET_42_SELECTION_EXECUTED_DETERMINISTICALLY__42_UNIQUE_SECURITIES__42_UNIQUE_ISSUERS__SELECTED_UNFROZEN
SCOPE = ACCEPTED_POST_SELECTION_MEMBERSHIP_IDENTITY_AND_EXECUTION_PROVENANCE
DOES_NOT_ESTABLISH = UNIVERSE_FREEZE / CHARACTERIZATION_COMPLETE / C7_READINESS
AUTHORITATIVE_ARTIFACT = docs/reports/post_C6_selected_experimental_universe_42_membership.txt
ARTIFACT_SHA256 = 43a42ddf4e4ac40730be7457904be588f4cf26bc333650a301090c925097041f
AUTHORITATIVE_MEMBERSHIP_SHA256 = 43a42ddf4e4ac40730be7457904be588f4cf26bc333650a301090c925097041f
SUPPORTING_DETAIL_ARTIFACT = selected_experimental_universe_42.csv
SUPPORTING_DETAIL_SHA256 = 9350f3f8bac21bc755335b9fd99d779d250f447641b43956684b39b3833bc56e
SELECTION_LEDGER_SHA256 = 9b4ef02cff24ca35e8c57af88f6ab9bbd2f11f0baa6d6504be63c8208a887f53
EXECUTION_MANIFEST_SHA256 = 8dbf9ea68bda99304108eecf79841a17a381c351cd8c89f558880af79d0113ef
SOURCE_619_SELECTION_INPUT_SHA256 = 46d8b36e43e5a70193e7fd6d273ff6672b21c37b4dc1932a7b643bd27aec8821
AVAILABLE_ELIGIBLE_CANDIDATE_POOL_SHA256 = aed6f9e137b52948ebd4c2385c84b5a2b39e2ddd8c7be90fe1f30fa8415cb7c7
SELECTION_DETERMINISM = PASS__THREE_RUNS__INCLUDING_REVERSED_INPUT_ORDER
SELECTED_UNIQUE_ISSUER_COUNT = 42
SECTOR_HARD_QUOTA_VIOLATION_COUNT = 0
ONE_SECURITY_PER_ISSUER_VIOLATION_COUNT = 0
MAXIMUM_ABSOLUTE_MARGINAL_DEVIATION = 0
TOTAL_ABSOLUTE_MARGINAL_DEVIATION = 0
SELECTED_SET_STATUS = SELECTED__UNFROZEN
CHARACTERIZATION_EXECUTION = NOT_PERFORMED
UNIVERSE_FREEZE = NOT_PERFORMED
C7_AUTHORIZATION = NONE
CONTROLLING_DECISION = OWNER_ACCEPT_CANONICAL_SELECTED_UNFROZEN_42_EVIDENCE
SUPERSEDES = NONE
SUPERSEDED_BY = EVID_POSTC6_FIXED42_FREEZE_001
CURRENT_STATE_EFFECT = HISTORICAL_ONLY__SUPERSEDED_FOR_CURRENT_FREEZE_STATUS
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

### EVID_POSTC6_SELECTED42_CHARACTERIZATION_PROTOCOL_001

```text
EVIDENCE_ID = EVID_POSTC6_SELECTED42_CHARACTERIZATION_PROTOCOL_001
SUBJECT = OWNER_ACCEPTED_PREDECLARED_CHARACTERIZATION_DESIGN_FOR_SELECTED_EXPERIMENTAL_UNIVERSE_42
STATUS = ACCEPTED
SCOPE = NON_AUTHORIZING_CHARACTERIZATION_PROTOCOL_FOR_CURRENT_42_SECURITY_SUBJECT
DOES_NOT_ESTABLISH = CHARACTERIZATION_RESULTS / OWNER_GOVERNANCE_CLASSIFICATION / UNIVERSE_FREEZE / C7_READINESS

CHARACTERIZATION_SUBJECT = SELECTED_EXPERIMENTAL_UNIVERSE_42
SUBJECT_N = 42
SUBJECT_MEMBERSHIP_SHA256 = 43a42ddf4e4ac40730be7457904be588f4cf26bc333650a301090c925097041f
MEMBERSHIP_FIXED_DURING_CHARACTERIZATION = YES
CHARACTERIZATION_MAY_CHANGE_MEMBERSHIP = NO
POST_HOC_REPLACEMENT = NO

REFERENCE_FRAME = AVAILABLE_POSITIVELY_CERTIFIED_ELIGIBLE_CANDIDATE_POOL_619
REFERENCE_FRAME_COUNT = 619
REFERENCE_FRAME_SHA256 = aed6f9e137b52948ebd4c2385c84b5a2b39e2ddd8c7be90fe1f30fa8415cb7c7
REFERENCE_FRAME_COMPLETENESS = NOT_ESTABLISHED
REFERENCE_FRAME_ROLE = AVAILABLE_CERTIFIED_REFERENCE_FRAME_ONLY
FAIL_CLOSED_UNRESOLVED_FORMATION_FRAME_COUNT = 7162
NO_CLAIM_OF_COMPLETE_FORMATION_DATE_ELIGIBLE_POPULATION = YES
NO_CLAIM_OF_GENERAL_US_EQUITY_MARKET_REPRESENTATIVENESS = YES
FURTHER_PROVIDER_OR_SECURITY_MASTER_COMPLETENESS_RESEARCH = NOT_REOPENED

REQUIRED_PRIMARY_CHARACTERIZATION_DIMENSIONS =
PIT_SECTOR_1987_SIC_DIVISION
+
C5_TRAILING_60_COMPLETED_SESSION_MEDIAN_DAILY_DOLLAR_VOLUME
+
PIT_PRIMARY_EXCHANGE_FAMILY

MARKET_CAP_CHARACTERIZATION = NOT_REQUIRED
NEW_MARKET_CAP_PROVIDER_RESEARCH = NOT_AUTHORIZED

CATEGORICAL_WITHIN_SET_METRICS = CATEGORY_COUNTS / CATEGORY_SHARES / HHI / EFFECTIVE_CATEGORY_COUNT / MAX_CATEGORY_SHARE
HHI = SUM_j(p_j^2)
EFFECTIVE_CATEGORY_COUNT = 1 / HHI
MAX_CATEGORY_SHARE = MAX_j(p_j)

LIQUIDITY_WITHIN_SET_METRICS = MINIMUM / MEDIAN / MAXIMUM / LOG_RANGE
LIQUIDITY_LOG_RANGE = LN(MAXIMUM / MINIMUM)
NUMERIC_ROUNDING_BEFORE_METRIC_COMPUTATION = PROHIBITED

REFERENCE_CATEGORICAL_ALIGNMENT = TOTAL_VARIATION_DISTANCE
TOTAL_VARIATION_DISTANCE = 0.5 * SUM_j ABS(p_j - q_j)
REFERENCE_LIQUIDITY_ALIGNMENT = EMPIRICAL_REFERENCE_PERCENTILES_FOR_ALL_42_MEMBERS_PLUS_MEDIAN
EMPIRICAL_REFERENCE_PERCENTILE_i = COUNT(reference_value <= x_i) / 619

SECTOR = USED_IN_PREDECLARED_HARD_SELECTION_QUOTAS
PRIMARY_EXCHANGE = USED_IN_PREDECLARED_SOFT_GLOBAL_MARGINAL_TARGET
LIQUIDITY = USED_IN_PREDECLARED_SOFT_GLOBAL_MARGINAL_TARGET
ALIGNMENT_ON_THESE_DIMENSIONS_IS_PARTLY_DESIGN_INDUCED = YES
REFERENCE_RELATIVE_ALIGNMENT_IS_INDEPENDENT_EVIDENCE_OF_RANDOM_OR_NATURAL_REPRESENTATIVENESS = NO

SCALAR_COMPOSITE_SCORE = NONE
CROSS_DIMENSION_WEIGHTING = NONE
POST_HOC_NUMERIC_ROUTING_THRESHOLDS = NONE
AUTOMATIC_PASS_FAIL_CHARACTERIZATION_THRESHOLD = NONE
MODEL_PERFORMANCE = PROHIBITED
FUTURE_RETURN_INFORMATION = PROHIBITED
FINAL_HOLDOUT_INFORMATION = PROHIBITED
OWNER_GOVERNANCE_CLASSIFICATION = SEPARATE_LATER_DECISION

DESCRIPTIVE_CHARACTERIZATION_COMPLETE_REQUIRES =
ALL_42_SUBJECT_ROWS_HAVE_VALID_REQUIRED_PIT_ATTRIBUTES
+
ALL_REQUIRED_WITHIN_SET_METRICS_COMPLETE
+
619_REFERENCE_FRAME_ATTRIBUTES_COMPLETE_FOR_REQUIRED_COMPARISONS
+
AVAILABLE_POOL_RELATIVE_ALIGNMENT_COMPLETE
+
FORMATION_FRAME_INCOMPLETENESS_EXPLICITLY_DISCLOSED
+
SELECTION_CONDITIONING_EXPLICITLY_DISCLOSED
+
REPRODUCIBLE_RESULT_SERIALIZATION_AND_SHA256

MISSING_REQUIRED_VALUE_RULE = UNRESOLVED_CHARACTERIZATION__NO_IMPUTATION
CHARACTERIZATION_EXECUTION_AUTHORITY = NO
REFERENCE_RELATIVE_ALIGNMENT_EXECUTION_AUTHORITY = NO
UNIVERSE_FREEZE_AUTHORITY = NO
C7_AUTHORIZATION = NONE

PRIOR_THREE_SECURITY_CHARACTERIZATION_PROTOCOL_STATUS = ACCEPTED_HISTORICAL_SCIENTIFIC_DESIGN_EVIDENCE
PRIOR_THREE_SECURITY_SUBJECT_SPECIFIC_RULES_FOR_CURRENT_42_MEMBER_CHARACTERIZATION = SUPERSEDED
PRIOR_THREE_SECURITY_PROTOCOL_INVALIDATED = NO

CONTROLLING_DECISION = OWNER_ACCEPT_42_MEMBER_PREDECLARED_CHARACTERIZATION_DESIGN
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

### EVID_POSTC6_SELECTED42_CHARACTERIZATION_COMPLETE_001

```text
EVIDENCE_ID = EVID_POSTC6_SELECTED42_CHARACTERIZATION_COMPLETE_001
SUBJECT = COMPLETED_DESCRIPTIVE_CHARACTERIZATION_OF_FIXED_42
STATUS = ACCEPTED
EXACT_ACCEPTED_CONCLUSION = DESCRIPTIVE_CHARACTERIZATION_COMPLETE__FIXED42_IDENTITY_PRESERVED__NO_MEMBERSHIP_CHANGE
SCOPE = SECTOR__LIQUIDITY__PRIMARY_EXCHANGE_CHARACTERIZATION_AGAINST_ACCEPTED_619_REFERENCE_FRAME
AUTHORITATIVE_ARTIFACT = docs/reports/post_C6_selected42_characterization_completion.md
SUPPORTING_EVIDENCE_DIRECTORY = docs/reports/post_C6_selected42_characterization_evidence/
CHARACTERIZATION_PACKAGE_SHA256 = 2e6b7f5e577da7ca590c8e5176a91e98221ac8543a5b0872650cb1bc312f70bf
FIXED_42_SHA256 = 43a42ddf4e4ac40730be7457904be588f4cf26bc333650a301090c925097041f
REFERENCE_619_SHA256 = aed6f9e137b52948ebd4c2385c84b5a2b39e2ddd8c7be90fe1f30fa8415cb7c7
SECTOR_SIC_DIVISION_COUNT = 8
EXCHANGE_COUNTS = 24_NYSE__18_NASDAQ__0_NYSE_AMERICAN
SECTOR_HHI = 41/294
SECTOR_TVD_VS_REFERENCE = 2463/8666
EXCHANGE_TVD_VS_REFERENCE = 37/4333
SUBJECT_MEDIAN_LIQUIDITY_USD = 86396912.0975
MEDIAN_MEMBER_REFERENCE_PERCENTILE = 340/619
VALIDATION_RESULT = PASS
MEMBERSHIP_CHANGED = NO
REFERENCE_FRAME_COMPLETENESS_ESTABLISHED = NO
LATEST_7110_7162_ROW_LEVEL_TRANSITION = NOT_INDEPENDENTLY_RECONSTRUCTED
SELECTION_INDUCED_ALIGNMENT_LIMITATION = PRESERVED
THREE_REFERENCE_ONLY_SECURITY_LIQUIDITY_SOURCE_BYTE_RECERTIFICATION = NOT_PERFORMED__PREVIOUSLY_ACCEPTED_VALUES_REUSED
LEGACY_SECTOR_CONTAINER_NAVIGATION_POINTER_COUNT = 608
DOES_NOT_ESTABLISH = GENERAL_MARKET_REPRESENTATIVENESS / RANDOM_SAMPLING / STATISTICAL_POWER / MODEL_VALIDITY / TRADING_EDGE / EXPECTED_PROFITABILITY
AUTHORIZATION_EFFECT = NONE_BY_THIS_MAP
C7_AUTHORIZATION = NONE
SUPERSEDES = NONE
SUPERSEDED_BY = NONE
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

### EVID_POSTC6_FIXED42_FREEZE_001

```text
EVIDENCE_ID = EVID_POSTC6_FIXED42_FREEZE_001
SUBJECT = EXACT_FIXED42_PRIMARY_UNIVERSE_FREEZE
STATUS = ACCEPTED
EXACT_ACCEPTED_CONCLUSION = EXACT_42_SECURITY_PRIMARY_UNIVERSE_CHARACTERIZED__FROZEN__COMMON_ACROSS_REQUIRED_MODEL_FAMILIES
SCOPE = CURRENT_PRIMARY_UNIVERSE_IDENTITY_AND_FREEZE_STATUS
AUTHORITATIVE_MEMBERSHIP_ARTIFACT = docs/reports/post_C6_selected_experimental_universe_42_membership.txt
AUTHORITATIVE_MEMBERSHIP_SHA256 = 43a42ddf4e4ac40730be7457904be588f4cf26bc333650a301090c925097041f
FREEZE_DECISION = docs/decisions/post_C6_fixed42_primary_universe_freeze_decision.md
FREEZE_MANIFEST = docs/reports/post_C6_fixed42_primary_universe_freeze_manifest.json
CHARACTERIZATION_EVIDENCE = EVID_POSTC6_SELECTED42_CHARACTERIZATION_COMPLETE_001
PRIMARY_UNIVERSE_COUNT = 42
REQUIRED_SHARED_PRIMARY_UNIVERSE_CONSUMERS = PPO / SAC / RECURRENTPPO / RF_GATED_VARIANTS / XGBOOST_GATED_VARIANTS
MODEL_SPECIFIC_PRIMARY_UNIVERSE_SUBSTITUTION = PROHIBITED
HISTORICAL_30_FREEZE_RECORD = PRESERVE_AS_HISTORICAL_EVIDENCE
HISTORICAL_30_FREEZE_CURRENT_STATE_EFFECT = SUPERSEDED
HISTORICAL_SELECTED_UNFROZEN_42_EVIDENCE = PRESERVE_AS_HISTORICAL_EVIDENCE
C6_REOPEN = NO
DATA_ACCESS_AUTHORIZED = NO__PENDING_ESTABLISHMENT_AND_ACCEPTANCE
DATASET_GENERATION = NOT_AUTHORIZED
MODEL_WORK = NOT_AUTHORIZED
FINAL_HOLDOUT_ACCESS = NOT_AUTHORIZED
PAPER_TRADING = NOT_AUTHORIZED
LIVE_TRADING = NOT_AUTHORIZED
DEPLOYMENT = NOT_AUTHORIZED
C7_AUTHORIZATION = NONE
AUTHORIZATION_EFFECT = NONE_BY_THIS_MAP
SUPERSEDES = EVID_POSTC6_SELECTED_UNFROZEN_42_001_FOR_CURRENT_FREEZE_STATUS
SUPERSEDED_BY = NONE
REOPEN_CONDITIONS = MATERIAL_CONTRADICTION / NEW_REQUIRED_FACT / SCIENTIFIC_RULE_CHANGE / EXPLICIT_OWNER_DECISION
```

</details>
