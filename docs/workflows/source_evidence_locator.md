# QTRP — Source and Evidence Locator

**Role:** Nonauthorizing, public-facing index of *accepted* NONPRODUCTION source identities and engineering evidence. It is not a live custody attestation, access grant, authorization record, runtime integration decision, or substitute for the accepted evidence package. For lifecycle and authorization state, see [`PROJECT_CONTEXT.md`](../../PROJECT_CONTEXT.md).

## A0012 five-source reference baseline — accepted 2026-11-16

**Owner acceptance:** `ACCEPT_COMPLETED_FIVE_SOURCE_BASELINE_WITHIN_EVIDENCE_SCOPE`.

**Controlling disposition:** `ACCEPT_E_SCHEMA_FIRST_RECOVERY__CLOSE_FIVE_SOURCE_BASELINE__RETAIN_COMPATIBILITY_GATES`, accepted by OWNER within the verified source/custody evidence scope. The five A–E source references were classified NONPROTECTED, authenticated to their historical identities, and staged in isolated, *reference-only* NONPRODUCTION custody. Four source references and the original 64-file donor were **not** reauthenticated during E's final schema-first task; their prior accepted receipts were retained.

| Dependency | Logical source identity (not a host location) | Accepted SHA-256 | Bytes | Reference staging |
| --- | --- | --- | ---: | --- |
| **A — Deployment binding manifest** | `REFERENCE_DEPLOY/deployed_runtime_composition_g01_g05_resumed_v1/DEPLOYED_RUNTIME_BINDING_MANIFEST.json` | `2ce533284245735e960c6e3694bf9f9abf8b8bb30fcff1b32da0970f2e79994e` | 38,376 | Accepted PASS (reference only) |
| **B — REAL S04 bridge V3** | `REFERENCE_DEPLOY/real_s04_validator_input_bridge_v1/real_s04_validator_input_bridge_v3.py` | `c3673d27f95f6d11950d2ddcc534e2768c169a8dd99d1982f92857774f8cae3b` | 10,131 | Accepted PASS (reference only) |
| **C — Transport guard** | `ROOT/transport_guard.py` | `d6bac7270b79f14edf1ab007f833dbc22276166e7077ce4610c8a74895dca179` | 4,196 | Accepted PASS (reference only) |
| **D — Original release descriptor** | `REFERENCE_DEPLOY/REAL_RUNTIME_CANDIDATE_RELEASE_MANIFEST_V2.json` | `00d35a429b23e3967478778f9c28c1265fd25dad0f0da5d7feba55d0a6fb9260` | 5,341 | Accepted PASS (reference only) |
| **E — Preparation-binding manifest** | `PREPARED/preparation_binding_manifest.json` | `dafb1ebba47545e080274b6822f2ad7de8bea5a68b16af531f6508d72f3fe76a` | 4,191 | Accepted PASS (reference only) |

**Controlling completion evidence:** `BATCH0004_A0012_E_SCHEMA_FIRST_FINAL_CLASSIFICATION_V1_EVIDENCE.zip`; SHA-256 `82707086fc70d809c9acceb8a13738a7b43358f7c34195f8ec8d54f24a501f88`; **77,116 bytes; 19/19 archive members** verified against the accepted manifest, member lengths/hashes and ZIP CRC. Evidence package and source-custody locations are indexed in a separate **Owner-private continuity record**; do not infer that a public repository contains or backs up the archive.

**E classification:** Pinned bridge V3 producer and published JSON construction supplied a closed schema of **17 required top-level fields and 31 field contracts**. The three booleans are fixed `false` nonauthorization/nonprovision declarations. Schema gate PASS preceded E's one authorized inspection; E conformed, was classified NONPROTECTED, matched its expected SHA-256, and passed exclusive source-copy integrity. The original source/configuration lineage relationships A→C, B→E, E→B, E→D, and consumer→E are supported within the recorded static evidence scope. Referenced scientific data was **not** opened or validated.

**Historical Gate 0B distinction:** The original Gate 0B review had incomplete source coverage. Later Phase A/B donor verification/transfer and the five-source source-reference baseline were completed in separate bounded operations. The later baseline PASS does not rewrite the historical Gate 0B result or imply that Gate 0C was reached.

## Other accepted NONPRODUCTION engineering evidence

| Artifact / purpose | Evidence identity | Recorded limit |
| --- | --- | --- |
| A0011 guard-correction donor | 64-file inventory SHA-256 `0e03a3c24970f854bf900a59937d0dea2226ec3f0e60a885ab56b0096b01401c`; release SHA-256 `dac825ef66d3255f54c8c879de0fd6977bdd3d6566a0785525544d964e8ee6db` | Phase A/B accepted donor/candidate custody; the donor is NONPRODUCTION and not a REAL-compatible installation. Historical host location is Owner-private. |
| Guard-correction provenance | `QTRP_A11_CHECKPOINT56_GUARD_CORRECTION_EVIDENCE.zip`, SHA-256 `ef2c0e08fc7a07a5a639ba9cb67f59409c26183b6f15dbcb8af71d5ec1fab35c` | Historical NONPRODUCTION provenance; no public or durable backup is established by this index. |
| Automation Reliability Engineering Implementation V1 | `AUTOMATION_RELIABILITY_ENGINEERING_IMPLEMENTATION_V1_EVIDENCE.zip`, SHA-256 `ada0e352e6a22703040252aa84382efd3f9d13ca7e733f993d7406bb97dfbde5` | Accepted bounded C1–C3 source and 27/27 selected final-source synthetic results. See [technical completion report](../reports/automation_reliability_engineering_v1_completion.md). |
| A0012 synthetic readiness | `BATCH0004_U0012_A0012_PROSPECTIVE_READINESS_V1_EVIDENCE.zip`, SHA-256 `df3ca9d91256dd398e90e050776350603dde0be252424e02219468472bcf0ea5` | MANAGING-reported 14/14 selected synthetic cases, including diagnostic qualification; REAL A0012 behavior remains unqualified. |
| A0012 source-donor discovery | Discovery evidence ZIP SHA-256 `fb972a0c3e70e3bc5bf4bd91aabec0e987fd96e256d5e60c800c885c0479d3bd` | `CONSOLIDATED_SOURCE_DONOR_DISCOVERY_REPORT.md` and its receipts record historical donor provenance and search scope; do not restart discovery solely to rebuild this index. |
| A0012 independent-case NONPRODUCTION compatibility | Accepted 67-file revision SHA-256 `7579e64784ec89610f48189c3bcd500f6655df3f27bfb3c7bc37f95f4f350f09` | 9/9 focused synthetic interface groups PASS; no installed REAL case, provider invocation or scientific acceptance. Earlier 66-file D1–D4 source qualified 11/11 within its scope. |
| A0012 targeted R/C/P compatibility | Corrected 67-file revision SHA-256 `e16d6740fc3ea7f00e57f8bced78eedd3f940ee5e1d30a4421812521caece6e2`; accepted evidence ZIP SHA-256 `5dce2858e95c4af8959c49c0907c52c6a3ca9f937974a1f8f3425b97e942ff9d` | 7/7 focused NONPRODUCTION PASS; R/C/P mapping only. Eight accepted parent source timestamps changed despite byte-identical rewrites; Owner acknowledged the bounded metadata exception. |
| A0012 accountable designation instruments | Accepted nonapplied six-member decision ZIP SHA-256 `a71f6377307ec80e2bf4d01ecf6693191c4e1ae05628a42e9fc63acb3bb3dfbe` | Historical snapshot at designation-instrument acceptance: Designation decisions A–D are prepared, but authoritative allocation, P4/custody, state and installable REAL release remain unassigned; private evidence is not published here. |
| Final A0012 consolidated NONPRODUCTION engineering — accepted 2026-11-27 | 73-file revision `f17a0264f7fb7fb0c1b0aab969c2b68ea67be0453c94ddf59aae690aae24cfe4`; `QTRP_A0012_REAL_INTERFACE_DURABLE_COMPLETION_NP_V1_EVIDENCE.zip`, SHA-256 `e38fac284d75fd8d2f12bbbb7e7626db4bfde780979098f02bd955357b251b55` (293 members) | Accepted 59/59 interface and subsequent 32/32 durable/source/affected-regression qualifications, separately scoped with unaffected evidence reused. Actual synthetic filesystem evidence ran as UID501; modeled roles do not extend prior D3 OS evidence or establish actual REAL designation, installation, state/custody conformance, provider behavior or scientific acceptance. See [technical completion and exact limits](../reports/automation_reliability_engineering_v1_completion.md#accepted-final-consolidated-nonproduction-engineering--2026-11-27). |

## Accepted prospective candidate and typed D1 evidence

These records index the engineering continuation after the November 27 73-file closure. They identify logical artifacts, not host locations or live custody.

### Accepted source lineage

| Source reference | Revision SHA-256 |
| --- | --- |
| Corrected 73-file provider-binding reference | `660da69834f361948cea31047c9312faa05d5200a2ac74c285d5a4cd5142de1f` |
| Accepted 77-file prospective candidate | `9d8def715c3bf86c27295183f638eb4bbe3e960a480e53a06b3698764fa5b9ca` |
| Accepted amended 77-file typed-D1 reference | `a887c6bc7cf6eb10418c043c5bb69f17f496e730e4d4622f227368314e2b352d` |
| Accepted credential-corrected 77-file successor | `b8602f5dfc5cf7ec1cb08337645bfc0a85b076fb791ab7bb7e226ae6bb33f4a3` |

The first correction retains 66 parent files and changes seven for provider binding/dependent pins; the prospective candidate adds four and preserves all 73. The typed-D1 continuation changes two and preserves 75; rebinding preserves all 77. The credential correction changes the selector and launcher only, preserving 75 amended parent files. Historical references are not substituted for current selected release identities.

### Adopted D1 policy identities

| Artifact | SHA-256 |
| --- | --- |
| Original adopted amendment | `7aede1b947abf93e4ffe0a35b4cc2a18b438ce6c187c9ee7cc736bfff8b769b1` |
| Canonical policy content | `e6b7ee0498cb174c40eab1af141430762d54cb45cf99ba8708b7290fb36096e2` |
| Executable policy serialization | `1922729350b10533d898ef2487d93058d7b0e9ca657dcfa1d8380bb649a499ae` |
| Prepared adoption record | `7dc45b6988a8fb864207877a5c19bff3297b775e87f44db7e80137586ee2872a` |

Distinct identities: policy adoption is not actual root-persisted adoption, an allocated tuple or issued reservation.

### Amended source and installation identities

| Artifact (pre-credential-correction preparation; historical) | SHA-256 |
| --- | --- |
| Amended staging release | `a2ebcb251c68101f6112f928cae8a80abfb3d0eb2f53275ff98f1bb9b7494abb` |
| Amended source compatibility | `63e886e6ad6c089723b0cc7a2765e54fce4fba0d9ca9c31e737b9503a40338f7` |
| Rebound 77-file installation payload | `7f071810223aeed75eaa0203a7583da7e3f66ca052e27be4badd389d821e7c06` |
| Target-specific release | `077edac14f79da1f535834a135cac70582bb3ac37a07f9b4c7d1b456d71e57b2` |
| Installation compatibility binding | `6ce61c50aa7381bf76f904bdf7fb02deda84cc001b6e7db5de0403bea368cabb` |
| Initial/successor phase closure | `164ee1b38be8bd571071ad1a7ee864fa5b7f1c77bad0ff6a09a9d0ae4c65ab53` |
| Both phase source sets | `ee845ced6bd8a8af61d5b2aa0bd544247d5913536ae16feb39c0bcd441f71a49` |
| Exact 21-name origin map | `1aa84004fab8082f14f35d9e6a4275933c25308fd909fe5fe66b09ed0b5ae31b` |

| Artifact (credential-corrected preparation) | SHA-256 |
| --- | --- |
| Corrected 77-file installation payload | `941279f4f66929ae63babd01ce86368a622ae47ffc2ee714beabdff75de2e03c` |
| Target-specific release | `e3736a8a0886fb59b2c309bb1841828b16b43616bd09743cd467cf8ea08d768f` |
| Installation compatibility binding | `e4202841f7d29bfd3b654168c485bd0ff4edeea4d8052799fc9b8715786c9890` |
| Initial/successor phase closure | `c522e6c6a862903f35777016f10d4cc6b9548881d2eccb62f3486f666fc85c1f` |
| Both phase source sets | `f9e90abf1b2b4fedde443fa6f0171494ec326e57caa9c77fcca53334c78e1ff0` |
| Exact 21-name origin map (unchanged) | `1aa84004fab8082f14f35d9e6a4275933c25308fd909fe5fe66b09ed0b5ae31b` |
| Corrected A3 verifier | `12248669143df70a8547f63d336638424fe951900de24643b26551c67f646fc0` |
| Corrected B3 verifier | `6622d2dfc1b4fb52c54f20ee4c7afe180d932062bd0d7ec58a97cb054ab3cccf` |
| Corrected inert installer | `c6fb0338a67f88f8fcaaaa6ffe38bbdb34d5dd7a7236ab437fa0c1e9f3a20af6` |

Both payloads were authenticated against their respective source inventories. Only the corrected preparation was selected for the revised authorized installation. Accepted OWNER-reported actual-host evidence records corrected A3 PASS, B1 inert installation of the exact target release PASS and independent root/UID502 source readbacks PASS. Exact installation/readback receipt identities remain Owner-private. These observations establish bounded inert installation and selected source-bootstrap conformance, not live custody, full REAL source/case admission or execution authority.

### Accepted evidence archives

| Logical archive filename | SHA-256 | Total members |
| --- | --- | ---: |
| `QTRP_A0012_ACTUAL_REAL_READINESS_V1_EVIDENCE.zip` | `03c68f6579dfd0f40f41fc22f60a015b4c6ecf4066e7831bd2c1b3bd0f4b799b` | 121 |
| `QTRP_A0012_PROSPECTIVE_REAL_CANDIDATE_INTEGRATION_V1_EVIDENCE.zip` | `988bf0932f7492e6006fe4b35426f0578ff4e6000d89abba9347d4d5ced1fe7b` | 2413 |
| `QTRP_A0012_TARGETED_D1_RESOLUTION_AND_OPERATING_PREPARATION_V1_EVIDENCE.zip` | `8b522ba3c80b097593b7411117e667cc939969b4adc57a973fa508007abbdbbc` | 223 |
| `QTRP_A0012_ADOPTED_D1_INSTALLATION_REBINDING_V1_EVIDENCE.zip` | `7b9da19d61ba4e1d6c06ac9f6cf679b1581ea53d45cdcb53d5b223fc6ce51d35` | 189 |
| `QTRP_MACOS_RESTRICTED_CREDENTIAL_CONTEXT_CORRECTION_V1_EVIDENCE.zip` | `5b47c98794258e9d53084fba427c8a875bb882c8902cd27ee90f034733214750` | 142 |

All five archive hashes, ZIP CRCs and 3,083 manifest-listed member lengths/hashes were independently verified by MANAGING. Qualification matrices, inventories, preservation receipts and actual-host observations are separate Owner-private evidence; preparation archives do not themselves establish later operating observations. See the [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-prospective-candidate-typed-d1-and-operating-preparation--2026-11-28) for scopes and limits. This index establishes no live custody, backup, operating permission or REAL source designation. Consult PROJECT_CONTEXT.md for current lifecycle and authorization state.

## Accepted Operation E and successor78 evidence

These are safe logical identities for the post-PR #94 accepted engineering and bounded operating milestones; not live locations, access grants or private custody receipts. Prior typed-D1 preparation and corrected77 installation identities above retain their historical meaning. Actual adoption persistence is accepted through recovery. Allocation and reservation were distinct and unissued at that historical boundary; subsequent F/G/H completion is indexed below.

### Selected successor and operating-control identities

| Artifact | SHA-256 |
| --- | --- |
| Selected source revision | `f4f51f282d2df196951addc903303760e4e171e3254e2b79742774214bc96fc7` |
| Accepted reference release (not target) | `17bbb35f9ef1f89557f54d63e910c36d04d5432638a732120c1df906fa39c514` |
| Selected target-specific release | `9a3fc50c912c2fbe97af2732acf2a68e2e8ccab25b63dcc43408083966a7625f` |
| Successor78 payload | `c65cc49ee4a99a18498338f366539207571511191968c41b72ee20dfafba3adc` |
| Target compatibility | `fdef72e6e4f24eaac29f254daab72a1cb8ed3e9a81fb36eeff673bc8c84ebf28` |
| Source closure | `98e27ba7869caf87893bb795115474064df1397f248fe7c6761564904410da3f` |
| Initial and successor phase source sets (same identity) | `450e7cc128cff056130a0354d625225086b9f8ce543f882ab8b6ef1ca6854419` |
| 35-name origin map | `7a2e86bdde2f6d85da26178f00bbbdcdca790cb56d4342dfecfadb12e3375301` |
| Runtime 12-control closure | `c8ceb013b5610e9750c4054b7e98d054e4f2423715e9894921762def5faf4aba` |
| Final fresh-worker bootstrap | `d1146589da99951a6fd7ef8fcb3dd72efee5d655c34b40eaff787a535314b8ca` |
| Final stage bootstrap | `cc6ace3fe60d0a220bbbd34007a4a319f07b81b37e9a7b3dbcdde581da190528` |

The 78-member source reference is byte-identical across the positive-path, deployment, consolidated pre-provider and native-thread packages; the final bootstrap correction does not duplicate the source. Stage 2 actual OWNER-reported installation/readback returned the exact target release and distinct inert installation, root and UID502 receipt identities, retained privately. Stage 1 recovered-E envelope and separate recovery/readback receipt identities are retained privately. These observations do not establish full REAL admission or current live custody.

### Accepted continuation archives

| Logical archive filename | SHA-256 | Total members |
| --- | --- | ---: |
| `QTRP_ACTUAL_OPERATING_READINESS_E_AND_PROVIDER_V1_EVIDENCE.zip` | `e51590e3ea029bf0aaf84c11949929dc1ef08ffb0bb8683e180fb5d3b2f1aee1` | 97 |
| `QTRP_OPERATION_E_TARGETED_DARWIN_ACL_CORRECTION_V1_EVIDENCE.zip` | `b48f993f2cdd8509c08cbe942d675107fee293dbe6506fc319792ad272a48ddf` | 45 |
| `QTRP_CONSOLIDATED_REMAINING_OPERATING_AUTOMATION_V1_EVIDENCE.zip` | `253adbb29eafaa34f77d03c4261e31c9f2574c768489a5dc0e906dd3928d24c2` | 219 |
| `QTRP_SIMPLIFIED_END_TO_END_INDEPENDENT_BATCH_COMPLETION_V1_EVIDENCE.zip` | `7772dbff94614c10fcced75e83d813b67fcc6fab6381e716a61c08f5e3537676` | 456 |
| `QTRP_COMPLETE_POSITIVE_EXECUTION_AND_ACCEPTING_PROOF_PATH_EVIDENCE.zip` | `b5c98662b80338f9dc1625552d3d779a9f16c2ef675a371787ffc0e66801660d` | 716 |
| `QTRP_TARGETED_78_FILE_DEPLOYMENT_REBINDING_V1_EVIDENCE.zip` | `c1e990e9db04d8a76fc124d9a184288cc0ad4287b7449506c55480eaff04497f` | 272 |
| `QTRP_TARGETED_E_HOME_ACL_AND_DEPLOYMENT_COMPATIBILITY_EVIDENCE.zip` | `7a919dc62fa33641eb2d783ef887c26794bce13a1b611d5ece1ac37ea956ef33` | 185 |
| `QTRP_CONSOLIDATED_PRE_PROVIDER_OPERATING_COMPLETION_EVIDENCE.zip` | `3ce429e12edc287977530434612035b6ba5a894b99fad1ce18d3e47c53058612` | 706 |
| `QTRP_TARGETED_NATIVE_THREAD_CONTEXT_CORRECTION_EVIDENCE.zip` | `dd230fb0022e48ac38b68e61931c27e6f77533a53a4ede0aa249ed61a09560f7` | 855 |
| `QTRP_BOOTSTRAP_PATH_TYPE_CORRECTION_EVIDENCE.zip` | `7927fd9852617c692d37b5dc8ead8e147c90cac68457303916fc2477c6bd7a01` | 55 |

MANAGING verified all ten uploaded archive hashes, CRCs and 3,596 manifest-listed member lengths/hashes. These include historical/nonapplied preparation and superseded operating commands; do not substitute them for the final accepted controls. See the [technical completion report](../reports/automation_reliability_engineering_v1_completion.md#accepted-operation-e-recovery-and-successor78-deployment--2026-11-29). No private paths, actual custody receipt hashes, protected bodies, current request inputs or credentials are published here. No authorization is established by this index. Subsequent accepted actual allocation, P4 and REAL genesis are referenced below.

## Accepted independent operating and provider evidence

The following logical identities index the accepted H correction sequence and the latest provider assessment. They are not access grants, current checkpoints or a live custody verification.

| Logical archive filename | SHA-256 | Members |
| --- | --- | ---: |
| `QTRP_FINAL_NATIVE_PROVIDER_LAUNCH_CLOSURE_EVIDENCE.zip` | `4e54392a1140c07edf0b61e2b94998c58dd5f2b12ad5fdfb15e98c2984ea7592` | 34 |
| `QTRP_H_ONLY_NESTED_TRAVERSAL_CORRECTION_EVIDENCE.zip` | `d81db4b7dbbbb333c9b92133a859f238ab0cfc75d65f9880ae83d4fc23400bbd` | 49 |
| `QTRP_H_ONLY_DIRECTORY_ACCESS_CORRECTION_EVIDENCE.zip` | `12412c480deef3ec9e573bc4a2053e90e901551c9feb4b78342e329295ddfe27` | 62 |
| `QTRP_TARGETED_H_ONLY_COMPLETION_EVIDENCE.zip` | `5f57639c31714a197992625bc94107d03c42aaa0f95f5a837b6e1432f22e66e4` | 55 |

MANAGING authenticated these four uploaded archives and their manifest records in this review. Final H command output and private actual receipt identities are retained separately. The final H readback schema is `QTRP_PRE_PROVIDER_OPERATING_READBACK_V1`. The provider archive includes `inputs/EXACT_REMAINING_PROVIDER_REQUIREMENTS.json`, `inputs/PROVIDER_READINESS_AND_EXACT_INPUTS.json`, `inputs/D01_ONE_SHOT_ACTUAL_QUALIFICATION_NONAPPLIED.json`, `inputs/provider_launch_control_v1.py` and `proposal/MINIMUM_MATERIAL_DECISION_NONAPPLIED.json`. The latter is a proposal only. The positive execution/proof archive above retains the existing adapter and proof path; neither this index nor those artifacts independently authorize native dispatch. No private paths, current case receipt hashes or credentials are published here.

## Accepted Direct Responses engineering evidence

These logical engineering identities describe accepted preparation and bounded NONPRODUCTION qualification, not actual host custody or active authority.

| Logical archive filename | SHA-256 | Members |
| --- | --- | ---: |
| `QTRP_FINAL_DIRECT_RESPONSES_LIVE_SPECIALIZATION_AND_OPERATING_PREPARATION_V1_EVIDENCE.zip` | `f248a888bb1e17c089dcac6ab6ede57140a3ef2f550b99861351c7e8a5279523` | 10,293 |
| `QTRP_D01_FRESH02_NONAPPLIED_CANDIDATE.zip` | `a6edbe113ffc926416cabdecfd4ea05cad229eaf37fb6a163d1722a4d92cd9b3` | 2,480 |
| `QTRP_D01_PLATFORM03_NONAPPLIED_CANDIDATE.zip` | `3b014d1c3316c0e6fcfb1c91e4627beb12733de00cfb537cd55a807f8c760bdb` | 2,480 |

| Prepared engineering release | SHA-256 |
| --- | --- |
| Original Direct Responses release | `5b7077b3d244885f35c0fdb628a3aca576d87bdd1b36622484882058034eb2ef` |
| Fresh02 diagnostic-only derivative | `ed2b8aa74d97607cc1d4d0a3d5dd2e2bb16000d3137ed2eb09fbf613e18912a1` |
| Platform03 diagnostic-only derivative | `43d4d8d916bfe0bdce2c9b5edeea185765210cafd34c33e4fa4b874a5d3170e9` |

MANAGING reauthenticated the historical archive identities and ZIP integrity, and the Platform03 candidate (including its accepted installation manifest). See the [provider transition and qualification report](../reports/direct_responses_provider_transition_and_qualification.md) for distinct operating outcomes and evidence limitations. Actual host receipts and capture evidence remain private; no current custody, backup, provider qualification or scientific authorization is established by this index.

### Retained offline experimental harness identities

| Logical script filename | SHA-256 |
| --- | --- |
| `QTRP_D01_PLATFORM_AB_OFFLINE_OWNER.py` | `289ceca6bdef03316ae254e86b5995a2ba87bea255332186a3829ba084624f63` |
| `QTRP_D01_PLATFORM_AB_OFFLINE_OWNER_ENV_CORRECTED.py` | `8599f3b69d5096e631626e37a3e349e275c8aca31ad7c5a12d9f1dc348285334` |
| `QTRP_D01_PLATFORM_AB_OFFLINE_OWNER_ENV_NORMALIZED_V2.py` | `622296995fdb1b4e779e56569e3c341856b86246f921916c463e761e428a4894` |

The first two harnesses retain their negative setup findings: neither A/B condition ran. The separately authorized normalized harness produced the accepted offline A/B result reported on 2026-12-04. These logical identities are not active execution permission, live custody, or independent backup evidence. Platform03 actual qualification and its limits are recorded in the linked report, not established by this index.

### Original U0012 scientific successor engineering identities (2026-12-05)

Owner-accepted prepared release identities (not a current custody or authority record):

| Release | SHA-256 | Reviewed installation manifest SHA-256 |
| --- | --- | --- |
| V2 | `347780034b7bc68d1b99d9da09d25490159db7022a70a92ed68cea356fc6b1cf` | `b04237bbbeda44e67533ca39b555f43913d439e36503c68286e6df9f740fe41c` |
| V3 | `630acfd11cc2c0c214ac5f53215667381165e5279ccb3399a5c0c9c30b0119cb` | `bfcf40f003d7fd083baeb1f37908bc3625fba12aea85db565eef387023623993` |
| V4 | `daa606df32391b5034186adcea97d772a03a1e5e8cdbd80b50d8f6cd17cf7e15` | `ebf45ba53503d03b6b58950a2de0e24ea8fffec9f06d36df00523041cc3da0a5` |
| V5 | `540a6fe5e60ad81e12cf6b424484324d4c8109999671797a6f5d63581579ddb2` | `d3dbeaf53d5b238b40cab0d578c32086bc56a7ed78474e2eb193459e8505e5be` |
| V6 | `df496997d8b7eab28ab233b36c5ff9292e69cbfa214639f7aca1a8e324419e47` | `7f97a842acbcdf62781ea166592e5a17c65bc7b29108323e033688ef24c5a786` |
| V7 | `1793ff10d192d080a719951ae85874db7fb5702103d2a56ed3d992040e8a002a` | `71714109fb51b25d33faaacd3067cbc97650b32644739f4f74fb59db36458e4f` |

Original Source78 revision: `f4f51f282d2df196951addc903303760e4e171e3254e2b79742774214bc96fc7`.
Original authenticated 35-name origin map: `7a2e86bdde2f6d85da26178f00bbbdcdca790cb56d4342dfecfadb12e3375301`.

The V2–V7 review packages contain private material; their archive identities and actual host evidence remain in existing Owner-private custody records, not this public index. See the [technical report](../reports/direct_responses_provider_transition_and_qualification.md#9-interim-original-u0012-scientific-operating-preparation--2026-12-05) for distinct preparation and actual operating results and limitations. None of these identities establishes actual scientific compatibility, acceptance, or access authority.

## Accepted original U0012 operating derivative (2026-12-11)

| Accepted nonoperative source identity | SHA-256 |
| --- | --- |
| Candidate A three-file change set | `ee9e2164f382bc87008bb434362e4862ffc2473cc1bf2337558d481195825b2b` |
| Candidate A nonoperative release descriptor | `acfbde1ce08ecd0fbc4b0075b77a405709c7df66e3d283db11b336aecadd7228` |
| Simplified operating derivative, ten-artifact closure | `b67bb3353459b2b7e50c2decea0d6f96e9cc65ad5bd5be2dac9814455811930f` |

Source78 retains the original revision listed above. M1–M3 compatibility and Q1–Q3 focused qualification evidence, the derivative manifest and private preservation receipts remain in existing Owner-private evidence custody. See [the consolidated technical report](../reports/direct_responses_provider_transition_and_qualification.md#11-original-u0012-engineering-progress-and-operating-contract-simplification--2026-12-11) for applicability and limitations. These source identities are not a designated installable release, native execution qualification, current custody attestation, backup guarantee or access authority.

## Accepted original U0012 native physical confirmation (2026-12-12)

| Accepted disposable NONPRODUCTION source identity | SHA-256 |
| --- | --- |
| Effective-runtime correction, ten-artifact closure | `4afe9a1dc7926bc496a53260a57255d4ae0d90b0b7a63e40c103571370a70065` |
| Fixed effective-resolution profile | `74c57e596ad79405bdc9321d325c9880e7244eea84d53650fd07d668c011c8b2` |

The accepted physical evidence binds these sources to the fixed synthetic confirmation; the archive identity, capture and custody details remain in existing Owner-private evidence records. See [technical report section 12](../reports/direct_responses_provider_transition_and_qualification.md#12-original-u0012-native-physical-confirmation-and-hybrid-automation--2026-12-12) for the actual physical result and limitations. This is not an installable scientific release, current custody attestation, backup guarantee or access authority.

## Accepted original U0012 functional qualification and handoff (2026-12-15)

| Accepted NONPRODUCTION fixture-only source identity | SHA-256 |
| --- | --- |
| Integrated synthetic functional derivative | `84e5ad5b0bad21bf9af769c09f94c9f793d6fb174706f44f7e28aa87e0a863a6` |
| Exclusive read-only capture-handoff derivative | `66b9d622494b38d47940251e5bdc03efcc2579db64edd99e6459537267fa049f` |

The accepted functional evidence includes the joined invented-input/SDK-mock/acceptance/persistence/readback sequence and the separately qualified handoff correction under actual UID501. It does not establish root/dedicated-principal physical execution or current scientific UID502 compatibility. Source78 retains the accepted original revision listed above. The consolidated recovery, dedicated-principal and assembled native preparation, targeted custody correction, authoritative read-only preflight and blocked connectivity review, manifests, exact adoption evidence and private receipts remain in existing Owner-private records; the accepted custody correction and strict preflight are logically referenced in the report; their operative identities remain private. The Owner closed the current connectivity resolution within its demonstrated evidence scope; the current confirmation remains held and is not an accepted operating release. See [technical report section 13](../reports/direct_responses_provider_transition_and_qualification.md#13-original-u0012-integrated-functional-qualification-and-native-boundary-simplification--2026-12-15) for scope and limitations. These identities are not a live custody attestation, independent backup, installable release or authority.


## Accepted original U0012 qualified successor and recovery milestones (2026-12-26)

| Accepted NONPRODUCTION fixture-only source identity | SHA-256 |
| --- | --- |
| Consolidated semi-automated operating preparation closure | `9fb984e7c019977e7ff932d98e1e30bac2779dc7012ea75daaf9902379b7b8bd` |

The listed identity refers to fixture-only preparation, not an ACTUAL scientific launcher. Subsequent accepted native role/runtime/reader and signed-fixture qualification, both inert installation and readback milestones, completed binding publication and post-invocation metadata recovery are navigable through [technical report section 14](../reports/direct_responses_provider_transition_and_qualification.md#14-original-u0012-qualified-successor-publication-and-scientific-recovery--2026-12-26). Exact operative successor/phase/runtime, installed tree, authority, capture, archive, receipt and private custody references remain in existing Owner-private records. The original Source78 revision, protected-resource and scientific-state boundaries remain unchanged. The occupied capture and published records remain preserved; the unused supplemental admission is distinct from closed invocation authorization. The source-only targeted correction is not an accepted installable release, scientific registry entry, live custody attestation, backup guarantee or authority.

## Original U0012 V3 engineering references

| Nonprotected derivative identity | SHA-256 |
| --- | --- |
| Targeted source-only engineering archive | `fe9404b24230ceabddb4e5ca083f9b5787c05ea8379c6be38232fcb34244514f` |
| V3 release | `37166ac9191b4060f86d0465564cc4bf7a2967564e05ca71fd5cc8632a60dde5` |
| V3 installed inventory | `55c0d51683686bdb50966eebff800350e686d4373d9c1b04ec0c2d926cbdef14` |

See [technical scope and limitations](../reports/direct_responses_provider_transition_and_qualification.md#15-original-u0012-v3-installation-and-publication). Private artifacts and custody records remain with the Owner. These references grant no access.

## Original U0012 V3 diagnostic and FD9 recovery references (2026-12-28)

| Reported NONPRODUCTION source-only derivative | SHA-256 |
| --- | --- |
| FD9 Darwin caller-UID correction, `actual_roles.py` | `9c110142056fc12c8e0418263c765bcbbff95a2c4aa33b38994f65938b32517f` |
| Corresponding NONAPPLIED source patch | `eaec27db06148bec20d3040d71222adcabf0c17cf28ecd273c2ff59ed5791d81` |

These identities refer only to the bounded engineering correction and do not identify the currently installed source, a reconciled release or an adopted operating change. See [technical report section 16](../reports/direct_responses_provider_transition_and_qualification.md#16-original-u0012-v3-invocation-stop-and-diagnostic-recovery--2026-12-28) for the distinction between the unknown earlier invocation failure, reporting adoption/readback, actual later negative probe and explicitly modeled reconciliation cases. Prior engineering qualification is retained within scope. Exact adopted source/image/release/runtime bindings, manifests, raw diagnostics and preservation receipts remain in existing Owner-private evidence custody. No private archive, runtime artifact, host path, protected content or credential is published here; this entry grants no access, invocation, new qualification acceptance, live custody attestation or backup guarantee.

## Original U0012 final operating recovery references (2026-12-31)

| Private nonprotected engineering evidence reference | Archive SHA-256 | Scope |
|---|---|---|
| `QTRP_U0012_V3_FD9_OPERATIVE_CONTINUATION_EVIDENCE.zip` | `7a2a232046148d47bbd2a65e9dc9358722db66f78b18887a1221220f15233937` | Dependent FD9 integration, preserve-first adoption preparation and affected verification; actual adoption/readback are separately accepted Owner-returned results. |
| `QTRP_U0012_V3_POST_INVOCATION_RECONCILIATION_EVIDENCE.zip` | `ce44fd2d5badd77d35688a34d80508bcf7c5ac12ca73024dfdf7cde1134291d8` | Bounded read-only reconciliation and its access/evidence limits; no initiating predicate, definitive nonconsumption or remote nonreceipt established. |
| `QTRP_U0012_OWNER_ASSISTED_STRATEGY_EVALUATION_EVIDENCE.zip` | `89750e2a7dbf87c5563b2ceb1aa50d6ef8413928c03aa61fd853a505852897dc` | Source-backed staged-alternative comparison; no implementation or activation. OWNER subsequently accepted the evaluation and declined staged implementation. |

These references identify retained engineering evidence, not published archives, operative invocation authority or current host custody attestations. Later Owner-reported state and provider observations are distinguished from executor observations in [technical report section 17](../reports/direct_responses_provider_transition_and_qualification.md#17-original-u0012-final-operating-recovery-and-strategic-pause--2026-12-31). Historical records above remain applicable within their dated scopes; this entry does not rewrite the earlier source-only FD9 status. Exact operative bindings, raw diagnostics, protected scientific material, credentials, private locations and preservation receipts remain outside the repository. No scientific acceptance, definitive supplemental nonconsumption, remote nonreceipt, custody-index coverage or independent backup is claimed.

## Accepted milestone boundaries and usage

- `PHASE_A = PASS`; `PHASE_B = PASS`; `FIVE_SOURCE_BASELINE = PASS__ACCEPTED`; `SOURCE_RECOVERY = CLOSED_WITHIN_ACCEPTED_EVIDENCE_SCOPE`.
- **Historical snapshot at the 2026-11-16 source-baseline acceptance (not current Phase C status):** `PHASE_C_ENGINEERING = PENDING`; `TEN_INTERFACE_COMPATIBILITY_ASSESSMENT = NOT_AUTHORIZED`; `BEHAVIORAL_COMPATIBILITY = NOT_TESTED`; `GATE_0C = NOT_REACHED`.
- **Later accepted status as of 2026-11-22:** See [current Batch0004/U0012 context](../../PROJECT_CONTEXT.md#batch0004--primary-s05--u0012-automation-continuation--accepted-state-2026-11-22) and the [bounded engineering completion record](../reports/automation_reliability_engineering_v1_completion.md); subsequent NONPRODUCTION engineering and design acceptance did not authorize Gate 0C, REAL A0012 or U0013.
- `REAL_A0012 = NOT_AUTHORIZED`; `U0013 = PROHIBITED`; A0011 recovery authority remains consumed/nonreusable.
- Source identity authentication and reference staging **are not** executable integration, behavioral compatibility, current scientific validity, live source availability, REAL authorization, or production readiness.
- Consult the accepted evidence and exact Owner authorization before any later source access, source modifications, testing, or gate progression. Do not repeat accepted source recovery absent specific contradictory evidence.
- Before opening, hashing, copying or using an artifact, establish its permitted NONPROTECTED classification and current exact access authority. Historical identities and accepted receipts do not grant new access.
- This locator does not authorize searching additional repositories, Downloads, backups or protected locations. Use accepted provenance and the current task scope before any such discovery.
- Check the exact source revision, inventory, byte lengths, hashes, release/configuration/runtime bindings and compatibility scope before reuse. Keep historical versions distinct; never splice unrelated revisions into a claimed coherent source.
- Do not publish host-specific paths, source bodies, raw preparation values, protected scientific objects, credentials, checkpoint/journal bodies, or private custody receipts in this public locator.
- Private preservation receipts carry storage and backup findings. This public index makes no live host-location, independent-backup or retention guarantee; detailed paths and preservation gaps remain Owner-private.
