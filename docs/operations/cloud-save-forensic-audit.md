# Comprehensive Forensic Audit: Goldfields Goldrush W.A. Cloud Save, Restore and Student Progression

**Audit date:** 2026-12-18
**Repository:** [JAVA-BT10/wa-gold-rush](https://github.com/JAVA-BT10/wa-gold-rush)
**Main HEAD / deployed run commit:** `9200a58deae05739de2ffff06d2475297999b3ec`
**Scope:** source, Git history, GitHub Actions, tests and available repository evidence. This audit does not change production code or tenant configuration.

## Evidence key

- **PROVEN - SOURCE CODE** means repository source or git objects prove the claim.
- **PROVEN - DEPLOYMENT ARTIFACT** means a successful Pages/workflow artifact or deployed configuration proves it.
- **PROVEN - AUTOMATED TEST** means executable repository tests prove the assertion; mocks are never treated as tenant proof.
- **PROVEN - TENANT EVIDENCE** means a verified flow definition, tenant setting or live response proves it. It is not claimed where unavailable.
- **REPORTED HISTORICAL BEHAVIOUR** is owner/operator testimony, not independently verified repository evidence.
- **UNVERIFIED** means repository evidence is incomplete.
- **CONTRADICTED** means two evidence sources disagree or the implementation contradicts the claim.

## 1. Executive summary

**Current main and the cited GitHub Pages run agree on commit `9200a58`.** Run [47765984912](https://github.com/JAVA-BT10/wa-gold-rush/actions/runs/47765984912) was successful and deployed this commit to GitHub Pages on 2026-12-07. **This is deployment evidence for the commit, not evidence that the tenant flows implement the save/restore contracts.**

PR #77 (Option C) is **open** at `56457e1ee8f413fd77e3681996d9097341f2291c`; none of its implementation is deployed on main. PR #79 is merged at `d49df03`; PR #80 is merged at `9200a58`.

The deployed client has:

- a working roster-backed `GGR_LoginStudent` session contract;
- per-student/per-level local save envelopes for Levels 2-5;
- a legacy `GGR_SaveProgress` endpoint default;
- a strict, capability-gated cloud restore adapter;
- checkpoint evidence lookup hooks;
- local queue/retry/quarantine handling.

The deployed client **does not currently send verified V2 cloud progress writes** and **does not currently perform full exact-slot cloud restoration**:

- `saveProtocolV2` defaults OFF;
- `fullCloudRestore` defaults OFF;
- `WA_GGR_GET_STUDENT_PROGRESS_URL` is not present in repository defaults;
- no browser proof-provider implementation is installed;
- the V2 flow contract is not tenant-verified;
- `GGR_SaveProgress` legacy/HTTP-200 responses are deliberately not confirmed as V2 saves.

**Reported historical cross-device gameplay before mid-November 2026 remains possible and is not contradicted by this repository.** It is evidence of operational state, but exact historical implementation and tenant behaviour remain unverified. The first explicit full per-level cloud restore code appeared in `05edbef`/PR #67, while later code added fail-close restrictions in `3bd4fe8` and `05f43df`.

## 2. Current deployed architecture

### Deployment and source state

| Item | Result | Evidence |
|---|---|---|
| HEAD of main | `9200a58deae05739de2ffff06d2475297999b3ec` | [GitHub commit](https://github.com/JAVA-BT10/wa-gold-rush/commit/9200a58deae05739de2ffff06d2475297999b3ec) |
| Deployed commit | `9200a58` | Successful Pages run [47765984912](https://github.com/JAVA-BT10/wa-gold-rush/actions/runs/47765984912), head SHA returned as `9200a58...` |
| Main differs from PR #77 branch | Yes | PR #77 head `56457e1`, open |
| PR #77 | Open, not a merge commit | [PR #77](https://github.com/JAVA-BT10/wa-gold-rush/pull/77) |
| PR #79 | Merged | [PR #79](https://github.com/JAVA-BT10/wa-gold-rush/pull/79), merge `d49df03` |
| PR #80 | Merged | [PR #80](https://github.com/JAVA-BT10/wa-gold-rush/pull/80), merge `9200a58` |
| Issue #78 | Closed/completed | [Issue #78](https://github.com/JAVA-BT10/wa-gold-rush/issues/78) |

The [build workflow](https://github.com/JAVA-BT10/wa-gold-rush/blob/main/.github/workflows/build-and-deploy.yml#L1-L157) builds only `main` or deploys only `main`; PR builds set validation-only mode and do not receive deployment secrets. It copies source to `pages-dist`, generates `teacher/runtime-config.js`, verifies that runtime config exists and that HTML cache-bust tokens match, runs `node --test tests/*.test.js`, uploads `pages-dist`, and deploys through `deploy-pages`.

### Runtime configuration

Source defaults are in [level-capabilities.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/main/shared/level-capabilities.js#L121-L132). The build workflow can enable a flag only when the matching repository variable exactly equals `true` on a main deployment [build workflow](https://github.com/JAVA-BT10/wa-gold-rush/blob/main/.github/workflows/build-and-deploy.yml#L33-L75). Repository variable values and action secret values are not readable through the available installation/API permissions.

**PROVEN - SOURCE CODE:** all tenant-dependent flags default OFF. No runtime override source can be considered deployed merely because it exists in source.

| Flag | Source default | Deployed/tenant evidence |
|---|---:|---|
| `saveProtocolV2` | OFF | UNVERIFIED for run 47765984912 |
| `fullCloudRestore` | OFF | UNVERIFIED for run 47765984912 |
| `serverLeaderboard` | OFF | UNVERIFIED |
| `levelResetFlow` | OFF | UNVERIFIED |
| `competitionBaselines` | OFF | UNVERIFIED |
| `competitionLeaderboardMetric` | OFF | UNVERIFIED |
| `competitionSnapshots` | OFF | UNVERIFIED |
| `level6Analytics` | OFF | UNVERIFIED |
| `holdUnverifiedNewSlotUploads` | OFF | UNVERIFIED |

The source registry says flags are only active when runtime equals literal `true` and the dependent endpoint is callable [level-capabilities.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/main/shared/level-capabilities.js#L142-L190).

### Configured endpoints

Repository source has these defaults in [flow-endpoints.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/main/shared/flow-endpoints.js#L2-L29):

- `GGR_LoginTeacher`
- `GGR_LoginStudent`
- `GGR_UpsertStudentProfile`
- `GGR_UpsertTeacher`
- `GGR_ChangeStudentPin`
- `GGR_SaveProgress`
- `GGR_TeacherUnlockStudent`
- `GGR_GetDashboardData`

Missing from repository defaults:

- `GGR_SaveCheckpointApproval`
- `GGR_GetStudentProgress`
- `GGR_ResetLevelProgress`
- `GGR_GetLeaderboard`
- `GGR_CopyCompetitionSnapshot`
- `GGR_Level6HistoricalResults`

The signed trigger URLs are public source configuration but are not disclosed here. **PROVEN - SOURCE CODE** proves endpoint names/wiring only, not live Power Automate deployment. The workflow can inject overrides for `saveProgress`, `getStudentProgress`, `resetLevelProgress`, and checkpoint approval; absent values preserve repository fallbacks [build workflow](https://github.com/JAVA-BT10/wa-gold-rush/blob/main/.github/workflows/build-and-deploy.yml#L18-L31).

No runtime override can prove deployment. Secret/variable values were inaccessible to this audit. Thus no claim is made that run 47765984912 had save/restore overrides enabled.

### Deployable vs branch-only changes

PR #80's List-backed restore support is deployed as merge `9200a58` and includes strict legacy snapshot conversion. PR #79 is also deployed and is mainly audit/specification. PR #77 remains open and branch-only. The branch includes Option-C/proposed pilot guidance and additional data fields, but it is not on main [PR #77](https://github.com/JAVA-BT10/wa-gold-rush/pull/77).

## 3. Complete student save path

### 3.1 Call chain

1. **Login:** `handleStudentLogin()` in [index.html](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/index.html#L1062-L1110) calls `WA_GOLD_RUSH_STUDENT_AUTH.loginStudent`.
2. **Login transport:** `loginStudent()` in [student-auth-client.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-auth-client.js#L70-L115) sends `{classCode, studentId, pinHash}` to `GGR_LoginStudent`.
3. **Session creation:** `createSessionFromLogin()` in [student-session.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-session.js#L139-L168) requires `ok:true` and complete roster identity, then `writeSession()` stores session metadata at `wa_gold_rush_student_session`. PIN/PIN hash are not stored.
4. **Game startup:** `requireSessionOrRedirect()` in [student-session.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-session.js#L276-L294) blocks gameplay if no valid roster session.
5. **Local slot load:** `loadLevelGameForSession()` in [script.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/script.js#L313-L360) migrates legacy data, loads the exact `Class|Student|Level` slot, or starts a level run.
6. **Gameplay change:** round, mine, machinery and investment actions mutate `GameState`; `saveToLocalStorage()` writes the exact level envelope [game-state.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/game-state.js#L800-L840).
7. **Snapshot capture:** `captureLevelSnapshot()` captures level economy, mines, machinery, round history, investments, checkpoint fields and run metadata [game-state.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/game-state.js#L766-L790).
8. **Cloud scheduling:** `syncPlayerRecord()` builds a `GGR_SaveProgress` payload and schedules it [script.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/script.js#L1794-L1918).
9. **Upload scheduler:** `getProgressSaveScheduler()` coalesces payloads by ProgressKey/generation and dispatches to `SharePointSync.syncProgress` [script.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/script.js#L1648-L1666).
10. **SharePoint sync:** `syncProgress()` validates identity/level, checks cloud holds and proof/reconcile prerequisites, then calls `GGR_SaveProgress` [sharepoint-sync.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/sharepoint-sync.js#L840-L980).
11. **Request:** `_post()` invokes `WA_GOLD_RUSH_POWER_AUTOMATE.callFlow('saveProgress', payload, authOptions)` [sharepoint-sync.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/sharepoint-sync.js#L484-L521).
12. **Acknowledgement:** V2-only confirmed responses set the local revision via `recordAcknowledgement()` [save-protocol.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/save-protocol.js#L140-L170).

### 3.2 When `GGR_SaveProgress` is called

The direct call occurs only after [SharePointSync.syncProgress](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/sharepoint-sync.js#L840-L980) passes validation and `_uploadHold()`. In current source, local saves occur independently of cloud saves. Cloud save is triggered after meaningful gameplay actions or checkpoints call `syncPlayerRecord()`. `saveGame()` is explicitly local-only [script.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/script.js#L1990-L1995).

**PROVEN - SOURCE CODE:** current deployed source can build and schedule `GGR_SaveProgress`, but default V2 and restore flags hold the payload.

### 3.3 Holds, quarantine and rejection

Uploads are held for:

- invalid identity or level;
- no authenticated roster session;
- legacy or incompatible captures;
- local save protection;
- `cloud_conflict`;
- `cloud_state_unknown`;
- `cloud_restore_failed`;
- `restore_unconfigured`;
- `revision_conflict`;
- V2 disabled or unavailable;
- startup exact-slot lookup not verified;
- reconciliation is not `resume_local`, `start_new`, or `upload_local_create`;
- invalid run/change mismatch;
- no save endpoint;
- missing proof provider;
- session changes after authorization;
- reset/stale generation;
- V2 legacy 200/unknown acknowledgement.

Implementation: [_uploadHold](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/sharepoint-sync.js#L442-L472) and [getUploadHold/getLevelWriteProtection](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-save-store.js#L909-L950).

Permanent 400/410/422 responses are quarantined; network/5xx/timeouts are queued and retried up to 10 attempts for legacy and indefinitely/according to V2 hold logic for V2. The retry loop is at [sharepoint-sync.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/sharepoint-sync.js#L994-L1178). V2 queue items are immutable by save request ID and base revision, and rollback holds V2 items without replaying them as legacy.

## 4. Complete student restore path

### 4.1 Call chain

1. **Authenticated session:** `getAuthenticatedStudentSession()` reads `wa_gold_rush_student_session`.
2. **Level selection/access:** `getAssignedLevelFromPageUrl()` reads `?level=2..5`; `LevelAccessGuard.resolveAccess()` requires checkpoints for levels above entitlement.
3. **Local lookup:** `loadLevelGameForSession()` calls `GameState.loadFromLocalStorage()` and `LevelSaveStore.readLevelSave()` for the exact slot.
4. **Cloud lookup:** `maybeRestoreLevelFromCloud()` checks `CloudRestore.isEnabled()` and calls `SharePointSync.checkLevelSave()` or `CloudRestore.fetchLevelSave()` [script.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/script.js#L243-L315).
5. **Exact lookup:** `fetchLevelSave()` requests `GGR_GetStudentProgress` with `contractVersion`, exact class, student, level and ProgressKey [cloud-restore.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/cloud-restore.js#L135-L177).
6. **Response validation:** `interpretResponse()` validates contract, identity key, revision, run generation and full envelope [cloud-restore.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/cloud-restore.js#L68-L133).
7. **Reconciliation:** `reconcile()` decides adoption/conflict/local resume/missing/new [cloud-restore.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/cloud-restore.js#L179-L216).
8. **Adoption:** `adoptCloudSave()` archives the local run and replaces the slot only after `LevelSaveStore.validateEnvelope()` and adoption safety [cloud-restore.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/cloud-restore.js#L218-L265).
9. **Playable load:** `GameState.loadFromLocalStorage()` restores snapshot fields and run metadata [game-state.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/game-state.js#L850-L918).

### 4.2 Endpoints and data

- Full restoration: `GGR_GetStudentProgress`, endpoint key `getStudentProgress`.
- Checkpoint evidence: the same flow in legacy/checkpoint compatibility mode, but it is not full restoration.
- `GGR_LoginStudent`: does not currently return a server-verifiable bearer credential. It returns roster identity and level fields.
- `GGR_GetDashboardData`: is not a restore source and must not participate in it.
- `GGR_GetStudentProgress` is mandatory only for the full restore feature once enabled; it is not mandatory while `fullCloudRestore` is OFF.

Expected found response:

```json
{"ok":true,"contractVersion":"ggr.getStudentProgress.v2","found":true,
"progressKey":"CLASS|STUDENT|LEVEL","revision":7,"runGeneration":1,
"save":{"kind":"wa_gr_level_save","storageSchemaVersion":1}}
```

List-backed legacy records may be represented by `progressionMarkersJson`; strict conversion requires schema-2 snapshot fields and exact run metadata [progress-snapshot-converter.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/progress-snapshot-converter.js#L34-L164).

### 4.3 Outcomes

| Situation | Behaviour |
|---|---|
| No cloud record | `found:false` is definitive missing only for exact `contractVersion` and ProgressKey; otherwise no local save creates a new run and only create-only upload can proceed |
| Legacy record | Converted only if strict schema-2/identity/level/run/checkpoint checks pass; PII/teacher name omissions are recorded as losses |
| Cloud request fails | Local save resumes only as unsynced/held; no save is silently overwritten |
| Local/cloud conflict | Writes lock until reconciliation; no automatic merge |
| New device, no local save | Valid cloud save adopts; unknown state does not create/upload; definitive missing starts a new local save |

**Can a valid cloud save be adopted today?** **Not under the deployed configuration unless `fullCloudRestore` and `getStudentProgress` are both enabled and the proof provider/server authorization are operational.** Source code proves adoption logic, not deployment.

## 5. Historical cross-device functionality

### Timeline

| Date | Commit / PR | Change |
|---|---|---|
| 2026-09-25 | `3f1af413`, PR #66 area | authentication restore/dashboard reliability work |
| 2026-10-16 | `31647b1`, PR #66 | roster/GGR_LoginStudent level mapping |
| 2026-10-22 | `05edbef`, PR #67 | first explicit per-level save envelope, V2 and gated full cloud restore implementation |
| 2026-10-23 | `3bd4fe8`, PR #71 | migration/protection gaps, save holds and fail-close behavior |
| 2026-10-23 | `4605731`, PR #69 | reliability hardening, per-level and retry integrity |
| 2026-11-07 | `05f43df`, PR #72 | unverified cloud writes guarded; exact-slot startup verification and staged recovery |
| 2026-11-07 | `adc7100`, PR #73 | dashboard hydration |
| 2026-11-22 | `e68d2a6`, PR #75 | Levels 2-5 access and dashboard hydration |
| 2026-12-07 | `d49df03`, PR #79 | cloud restore contract/deployment audit |
| 2026-12-07 | `9200a58`, PR #80 | List-backed restore support |

**PROVEN - SOURCE CODE:** full restore adapter first appeared at `05edbef`. It was capability-gated and expects `GGR_GetStudentProgress` plus an authorization proof in the current implementation.

**PROVEN - SOURCE CODE:** in `05edbef`, Level 2-5 per-level save/restore and V2 concepts were introduced together. The full implementation did not prove that an authorized tenant flow existed.

**PROVEN - SOURCE CODE:** `3bd4fe8` and `05f43df` introduced migration holds and exact-slot verification. `05f43df` added `student-progress-auth.js`; the proof-provider requirement is therefore later than the original full-snapshot code.

**REPORTED HISTORICAL BEHAVIOUR:** students reportedly restored across iPads before mid-November 2026. It is treated as operational evidence, not disproved or verified. Exact old flow definition, deployed artifact, response shape and authorization are unavailable.

Available Pages build API entries predate this workflow period and do not establish deployment of `9200a58`. A complete workflow artifact for run 47765984912 is not exposed in the available artifact API. The deployed run itself proves build/deploy success and the Pages source commit, but the generated runtime values remain redacted.

## 6. Data inventory

The following inventory distinguishes client fields, SharePoint payload fields and restore preservation.

| Category | JS property / payload | SharePoint field (camel/Pascal intent) | Storage/transfer | Restore required | Compact V2 |
|---|---|---|---|---|---|
| Student identity | `studentCode` | `StudentCode` | save payload/envelope | yes | yes |
| Student identity | `studentId`, `studentName` | `StudentID`, `StudentName` | login/snapshot only | no (PII omitted) | no |
| Leaderboard | `leaderboardName` | `LeaderboardName` | login/snapshot/payload | no | yes only in snapshot |
| Class | `classCode` | `ClassCode` | envelope/payload | yes | yes |
| Starting level | `rosterAssignedLevel` | `Level` / `RosterAssignedLevel` | login/payload/snapshot | no for economy | yes |
| Played level | `level`, `currentLevel`, `assignedLevel` | `Level`, `CurrentLevel`, `AssignedLevel` | all | yes | yes |
| Highest progression | `progressedLevel` | `ProgressedLevel` | login/session | no economy | no |
| Economy | `round`, `cash`, `netWorth`, `score`, `currentCash`, `currentAssets` | `CurrentRound`, `NetWorth`, `CurrentCash`, `CurrentAssets`, `Score` | save/snapshot/payload | yes | yes |
| Economics | `totalProfitLoss`, `startingNetWorth` | `TotalProfitLoss`, `StartingNetWorth` | snapshot/envelope/payload | yes for run baseline | yes |
| Mines | `ownedMines` | `OwnedMinesJson` / ProgressionMarkersJson | snapshot/payload | yes | yes |
| Machinery | `machinery` | `MachineryJson` / ProgressionMarkersJson | snapshot/payload | yes | yes |
| Investment plans | `investmentPlans` | `InvestmentPlansJson` / markers | snapshot/payload | yes | yes |
| Investment profile | `investmentProfile` | `InvestmentProfileJson` / markers | snapshot/payload | yes | yes |
| Rounds | `roundHistory` | `RoundHistoryJson` / markers | snapshot/payload | yes | yes |
| Strategy | `strategyLabel` | `StrategyLabel` | snapshot/payload | no but preserved | yes |
| Checkpoint | `checkpointStatus`, `quizScore`, `quizPassedAt`, `quizAttempts`, `approvalStatus`, `approverName`, `approvalTimestamp` | camel/Pascal checkpoint columns and JSON | snapshot/payload/ledger | yes for progression | yes |
| Progression map | `progressionStateByLevel` | `ProgressionStateJson` / markers | local/snapshot/payload | yes | yes |
| Run metadata | `generation`, `runId`, `startingNetWorth`, `createdAt`, `savedAt` | `RunGeneration`, `RunId`, `StartingNetWorth` | envelope/payload | yes | yes |
| Revision | `revision`, `baseRevision`, `cloud.status`, `cloud.revision` | `Revision`, `BaseRevision` | envelope/payload | yes | yes |
| Request receipt | `saveRequestId`, `clientTimestampUtc`, `clientVersion`, `contentHash` | `SaveRequestId`, `LastSaveRequestId`, `ContentHash` | payload/queue/V2 | no economy; yes for dedup | yes |
| Queue/retry | queue attempts, queuedAt, quarantinedAt, discardVersion | no verified List columns | browser local storage | no | no |
| Run ledger | `levelRuns`, `legacyMigration`, `progressionStateByLevel` | no verified columns | browser local storage | no direct, evidence | no |

The exact SharePoint internal column names are **UNVERIFIED**. Source names and docs list display/internal candidates but explicitly require tenant verification [flow-registry-and-contracts.md](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/docs/power-automate/flow-registry-and-contracts.md#L1-L16).

Historical full snapshots are schema-2 and contain the economy and checkpoint fields. Proposed compact snapshots preserve them while separating run/revision metadata. Both still depend on exact level configuration and valid run identity.

## 7. Power Automate flow inventory

| Flow | Purpose / caller | Repo endpoint | Code calls now | Live proof |
|---|---|---|---|---|
| `GGR_LoginStudent` | student roster/PIN login | [flow-endpoints.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/flow-endpoints.js#L6-L8) | Yes | Endpoint wired; live flow/response unverified |
| `GGR_SaveProgress` | save exact level snapshot | default in flow-endpoints | Triggered only after guards | Live contract unverified |
| `GGR_GetDashboardData` | teacher dashboard | [flow-endpoints.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/flow-endpoints.js#L8-L29) | Teacher code | Live/column contract unverified |
| `GGR_GetStudentProgress` | exact-slot restore/checkpoint evidence | secret override only | only if flag/endpoint/proof | UNVERIFIED, no default |
| `GGR_SaveCheckpointApproval` | teacher approval | injected secret | only if URL | UNVERIFIED |
| `GGR_ChangeStudentPin` | PIN management | default endpoint | yes in UI | Live flow unverified |
| `GGR_TeacherUnlockStudent` | teacher unlock | default endpoint | dashboard | Live flow unverified |
| `GGR_UpsertStudentProfile` | roster profile/import | default endpoint | dashboard/import | Live flow unverified |
| `GGR_LoginTeacher` | teacher login | default endpoint | teacher dashboard | Live flow unverified |
| `GGR_UpsertTeacher` | teacher record | default endpoint | dashboard | Live flow unverified |

The repository does not include tenant flow definitions. It also does not prove SharePoint list names, internal names, unique columns, ETags, conditional writes or response branches. Those are **UNVERIFIED - TENANT EVIDENCE REQUIRED**.

## 8. V1 versus V2

| Protection | V1/legacy | V2 |
|---|---|---|
| Protocol | legacy payload, no CAS | `protocolVersion:2` |
| Progress identity | student/class/level | same, plus exact ProgressKey |
| Revision | none | server `revision`, client `baseRevision` |
| Run | optional snapshot run | `runGeneration`, `runId`, `startingNetWorth` |
| Request dedup | none | `saveRequestId`, receipt/recent-request ring |
| Stale write | server compare only, not race-safe | CAS/If-Match + stale/conflict responses |
| Storage schema | snapshot schema 1/2 | `storageSchemaVersion:1` separately |
| Acknowledgement | HTTP success only | strict echo of protocol/request/revision/run |
| Retries | same payload but legacy semantics | immutable sealed payload/retry |

Protections implemented in source/tests:

- exact client sealing, coalescing, immutable retries, conflict hold, strict acknowledgement;
- reference mock server and tests for CAS/dedup/generation.

Protections not tenant-proven:

- SharePoint uniqueness;
- ETag conditional update;
- durable receipt list;
- stale generation enforcement;
- server authorization;
- exact rollback between row write and receipt.

**Critical incompatibility:** current source holds V2 payloads if V2 is disabled or if exact-slot restore is not verified. Legacy `GGR_SaveProgress` 200s are classified unconfirmed and quarantined, so merely enabling V2 client code is unsafe.

## 9. Authentication and authorization findings

`GGR_LoginStudent` is the existing product login. It validates `{classCode, studentId, pinHash}` and requires a complete roster response. The browser stores only normalized roster/session metadata, not the PIN or hash [student-auth-client.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-auth-client.js#L70-L115), [student-session.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-session.js#L139-L168).

No server-verifiable session credential is created by current source. The proof-provider contract is a later dependency [student-progress-auth.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-progress-auth.js#L1-L55). `CloudRestore.fetchLevelSave()` and `SharePointSync._post()` hold unless `getProof()` returns a syntactically valid `Bearer` token.

This does **not** require a second login UI or identity provider. The minimum reconciliation is:

1. keep `GGR_LoginStudent` as the student login;
2. add a short-lived server-verifiable credential issuance/validation to or behind that existing flow;
3. install a browser proof-provider that obtains that credential for get/save operations;
4. have `GGR_SaveProgress` and `GGR_GetStudentProgress` derive and enforce student identity server-side.

No provider means no additional authorized student login. Tenant evidence needed: successful login response including a redacted token contract, token verification key/audience/expiry, logout/revoke behavior and server-side flow authorization.

## 10. Migration and data preservation

The legacy migration is non-destructive: it backs up `level2_autosave` before migrating [level-save-store.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-save-store.js#L806-L906).

Migration outcomes:

- valid matching student/class/level migrates to an exact slot;
- target already has a save → existing target is preserved;
- class mismatch, missing class, unsupported level or malformed data require review;
- migration never fabricates run identity or starting net worth;
- legacy snapshot conversion requires existing run metadata and schema-2;
- PII and teacher names can be lost intentionally from the adopted envelope, but remain in raw backup for operator review.

Known blockers:

- legacy snapshots without run metadata cannot become V2 envelopes safely;
- legacy starting net worth is unknown and stays null;
- migrations cannot overwrite newer existing progress;
- snapshots with conflicting checkpoint evidence fail conversion;
- multiple runs cannot be safely combined;
- historical mine/config inconsistencies require operator configuration review.

**PROVEN - SOURCE CODE:** the migration never overwrites a different target save and never fabricates approval or economy values.

## 11. Test coverage and actual test results

Command:

```text
cd /root/workspace/wa-gold-rush
node --test tests/*.test.js
```

Result for current main `9200a58`:

```text
289 tests passed
0 failed
0 skipped
0 cancelled
0 todo
duration: 3771ms
```

Relevant suites:

- local save/store/adoption: `tests/cloud-adoption.test.js`, `tests/save-recovery.test.js`;
- cloud upload/retry/holds: `tests/per-level-architecture.test.js`, `tests/save-contract.test.js`;
- cloud restore: `tests/save-recovery.test.js`, `tests/cloud-adoption.test.js`;
- cross-device: harness/reference-server tests;
- authentication/session: `tests/wiring-reliability.test.js`;
- conflict/CAS: `tests/per-level-architecture.test.js`, `tests/save-contract.test.js`;
- migration: `tests/save-recovery.test.js`;
- deployment config: `tests/pages-build.test.js`, `tests/pipeline-validation.test.js`.

The suite uses an in-memory storage harness and `tests/support/reference-save-server.js`, an explicit mock implementation. It does not contact Power Automate or SharePoint. Mocked success is **PROVEN - AUTOMATED TEST**, not production proof.

## 12. Confirmed defects and current blockers

| Class | Symptom | Root cause | Evidence | Repair |
|---|---|---|---|---|
| CRITICAL - prevents cloud restoration | Full restore never runs | `fullCloudRestore` OFF and `getStudentProgress` unconfigured; no proof provider | [level-capabilities.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-capabilities.js#L121-L132), [cloud-restore.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/cloud-restore.js#L135-L177) | Provision and enable exact-slot flow/proof |
| CRITICAL - prevents cloud saving | V2 saves held | `saveProtocolV2` OFF and legacy 200 unconfirmed | [workflow](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/.github/workflows/build-and-deploy.yml#L33-L75), [save-protocol.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/save-protocol.js#L105-L143) | Deploy V2 tenant contract or retain explicitly local-only |
| CRITICAL - risks student progress | Legacy response could have written but cannot be confirmed | strict unconfirmed acknowledgement quarantines it | [sharepoint-sync.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/sharepoint-sync.js#L762-L780) | Do not replay legacy payloads; migrate to tenant-confirmed V2 |
| REQUIRED - deployment integration | Runtime vars/secrets cannot be verified in this audit | GitHub Actions values are not exposed and no generated runtime artifact was available | workflow run + permissions | Read run logs/approved tenant configuration |
| UNVERIFIED - tenant evidence | Existing flow behavior unknown | repository only contains trigger URLs/docs | [flow registry](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/docs/power-automate/flow-registry-and-contracts.md) | Obtain flow export/list schema/test evidence |
| CRITICAL - authorization | Browser cannot prove student to server | no proof provider; login has no session credential | [student-progress-auth.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-progress-auth.js#L1-L55) | Reuse GGR_LoginStudent to issue short-lived credential |
| CRITICAL - restore | Existing login lacks verifiable token | session is lifecycle metadata only | [student-session.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-session.js#L249-L275) | tenant credential/validation reconciliation |

## 13. Minimum safe repair recommendation

**Recommendation: Option C, narrowed to one tenant-backed integration.** Reuse `GGR_LoginStudent` and the existing per-student/per-level storage model, repair only the proof, save and restore integration points, and preserve all fail-close protections.

Do not adopt the PR #77 shared-key pilot as the cross-device authorization mechanism: a browser-visible shared key is explicitly not student authentication [PR #77 branch diff](https://github.com/JAVA-BT10/wa-gold-rush/pull/77).

Option comparison:

| Approach | Result | Risk | Recommendation |
|---|---|---|---|
| A Repair historical implementation | Could recover older behavior, but tenant contract/runtime and proof provider are unknown | high/data-loss risk | not sufficient alone |
| B Complete current V2 | Best integrity model, but widest tenant implementation | medium/high tenant complexity | base architecture |
| C Reuse login/storage + repair necessary V2 | Smallest safe set: existing login + server credential + exact save/get flows + flags | controlled, reversible | **recommended** |

## 14. Exact implementation sequence

1. **Tenant contract first**
   - Extend or retain `GGR_LoginStudent` so successful login issues a short-lived server-verifiable student credential. Existing `handleStudentLogin()` and session contract remain unchanged.
   - Add server verification to `GGR_SaveProgress` and `GGR_GetStudentProgress`.
   - Verify SharePoint list names/internal names, uniqueness and If-Match behavior.

2. **Browser proof integration**
   - Install `WA_GOLD_RUSH_STUDENT_PROGRESS_PROOF_PROVIDER.getProof()` so it obtains/refreshes proof from the existing login mechanism.
   - Do not store proof in local save envelopes or queues.
   - Relevant module: [student-progress-auth.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-progress-auth.js).

3. **Tenant SaveProgress**
   - Implement strict V2 protocol in `GGR_SaveProgress`: validate proof, recompute key, deduplicate saveRequestId, enforce generation, base revision/CAS and strict acknowledgement.
   - Add/verify `ProgressKey`, `Revision`, `RunGeneration`, `RunId`, `StartingNetWorth`, `StorageSchemaVersion`, `ContentHash`, `LastSaveRequestId` and receipt/recent request fields.

4. **Tenant GetStudentProgress**
   - Implement exact Class|Student|Level lookup for `contractVersion:ggr.getStudentProgress.v2`.
   - Return found/missing/failure distinctly; never use dashboard data.
   - Configure `WA_GGR_GET_STUDENT_PROGRESS_URL`.

5. **Enable in dependency order**
   - First deploy no-feature tenant contract and prove no student/client writes are enabled.
   - Enable `saveProtocolV2=true`.
   - Enable `fullCloudRestore=true` only after exact restore and authorization pass.
   - Keep `holdUnverifiedNewSlotUploads`, reset, leaderboard, baselines and Level 6 flags OFF unless separately approved and tested.

6. **Deployment**
   - Set repository variables/secrets outside source.
   - Keep `WA_GGR_API_KEY` and endpoint secrets; do not expose values in source/docs.
   - Run all tests and tenant acceptance matrix.
   - Deploy to Pages main after approval.

### Files/functions for implementation

- `shared/student-progress-auth.js`: proof provider contract/authorization call.
- `index.html` and `shared/student-auth-client.js`: retain login; add credential issuance only in existing flow.
- `shared/sharepoint-sync.js`: `_post()`, `_uploadHold()`, `syncProgress()`, retry/quarantine.
- `shared/save-protocol.js`: strict acknowledgement/sealing/conflict handling.
- `shared/cloud-restore.js`: exact lookup/reconciliation/adoption.
- `levels/level-2-tycoon/level-access-guard.js`: checkpoint compatibility and remote approval.
- `.github/workflows/build-and-deploy.yml`: secret/variable injection; no secret values.
- `shared/level-capabilities.js`: keep defaults and gates.
- `docs/power-automate/*`: update only after tenant flow definitions are verified.

## 15. Deployment, rollback and acceptance checklist

### Commands

```bash
cd /root/workspace/wa-gold-rush
node --test tests/*.test.js
git diff --check
```

### Tenant acceptance

1. Login with an existing demo student; verify the identity, assigned level and no PIN/hash is persisted.
2. Create a Level 2 save, close the browser and restore on a second device.
3. Save the same Level 2 base revision from two devices; exactly one wins and the other returns conflict.
4. Retry the winner after a lost response; receive the original acknowledgement/dedup response.
5. Reset only through an authorized flow; old generation requests fail stale.
6. Verify checkpoint pass/approval unlocks Level 3 cross-device.
7. Attempt another student's exact-slot request; expect authorization failure.

### Rollback

1. Set `saveProtocolV2=false` and `fullCloudRestore=false`.
2. Keep the existing per-level client and exact-slot safety.
3. Do not replay legacy or V2 queue items; export quarantine/queue evidence first.
4. Redeploy with unchanged SharePoint row/receipt schema.
5. For local save issues, use the existing backup/quarantine data; never delete historical rows.

### Data recovery

- preserve `wa_gr_sync_queue`;
- preserve `wa_gr_sync_quarantine`;
- preserve `wa_gold_rush_student_session`;
- preserve level slots, ledgers and legacy backup keys;
- do not delete or overwrite list rows;
- reconcile conflicts manually with the current revision and generation;
- export failed request payloads only with PII minimization.

## 16. Missing tenant evidence checklist

- [ ] live `GGR_LoginStudent` flow definition and success/error response;
- [ ] whether login can issue/validate a short-lived credential;
- [ ] live `GGR_SaveProgress` flow definition and branch behavior;
- [ ] live `GGR_GetStudentProgress` flow definition;
- [ ] live `GGR_GetDashboardData` response and class scoping;
- [ ] live SharePoint list names and internal column names;
- [ ] unique `ProgressKey` and `SaveRequestId` settings;
- [ ] SharePoint If-Match/ETag behavior;
- [ ] receipt and recent-request implementation;
- [ ] reset flow/generation implementation;
- [ ] checkpoint approval flow and field authority;
- [ ] runtime variable values from run 47765984912;
- [ ] secret names/values without exposing values;
- [ ] live cross-device acceptance evidence;
- [ ] deployment artifact/runtime config for run 47765984912.

## Final status table

| Classification | Entry | Supporting evidence |
|---|---|---|
| **CURRENTLY WORKING** | Roster-backed login/session contract | Source: [student-auth-client.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-auth-client.js#L70-L115), [student-session.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/student-session.js#L139-L168); automated test: 289 passing |
| **CURRENTLY WORKING** | Per-student/per-level local saves for Levels 2-5 | Source: [level-save-store.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-save-store.js#L291-L325), [game-state.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/game-state.js#L800-L840) |
| **CURRENTLY WORKING** | Pages build/deploy of commit `9200a58` | Workflow run [47765984912](https://github.com/JAVA-BT10/wa-gold-rush/actions/runs/47765984912) |
| **CURRENTLY DISABLED** | V2 save protocol | Source default OFF [level-capabilities.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-capabilities.js#L121-L132) |
| **CURRENTLY DISABLED** | Full cloud restore | Source default OFF [level-capabilities.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-capabilities.js#L121-L132); no default get-progress endpoint |
| **PARTIALLY IMPLEMENTED** | `GGR_SaveProgress` client queue/retry/quarantine | Source [sharepoint-sync.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/sharepoint-sync.js#L840-L980); tenant server contract unverified |
| **PARTIALLY IMPLEMENTED** | Checkpoint-only remote unlock | Source [level-access-guard.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/levels/level-2-tycoon/level-access-guard.js#L120-L212); endpoint/proof unverified |
| **PARTIALLY IMPLEMENTED** | Legacy migration and strict snapshot conversion | Source [level-save-store.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-save-store.js#L806-L906), [progress-snapshot-converter.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/progress-snapshot-converter.js#L34-L164) |
| **CONFIRMED BROKEN** | Verified V2 cloud saves in current deployment | V2 flag and tenant contract not proven; legacy responses are unconfirmed |
| **CONFIRMED BROKEN** | Full cross-device exact-slot restore in current deployment | restore flag and get-progress endpoint/proof absent/unverified |
| **PREVIOUSLY IMPLEMENTED** | Per-level full restore and V2 code | First explicit implementation in `05edbef`; later gating in `3bd4fe8`/`05f43df` |
| **PREVIOUSLY IMPLEMENTED** | Roster levels/login mapping | `31647b1`, merged PR #66 |
| **PLANNED BUT NOT IMPLEMENTED** | Level 6 gameplay/analytics | `levelCapabilities` marks Level 6 non-playable [level-capabilities.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-capabilities.js#L55-L65) |
| **PLANNED BUT NOT IMPLEMENTED** | reset flow, server leaderboard, baselines/snapshot and Level 6 analytics | Planned flow registry [level-capabilities.js](https://github.com/JAVA-BT10/wa-gold-rush/blob/9200a58/shared/level-capabilities.js#L112-L119) |
| **UNKNOWN - TENANT VERIFICATION REQUIRED** | Whether `GGR_SaveProgress` currently writes SharePoint correctly | only endpoint wiring/repository docs; no tenant evidence |
| **UNKNOWN - TENANT VERIFICATION REQUIRED** | Whether `GGR_GetStudentProgress` can safely return exact slots | no default endpoint, no flow definition |
| **UNKNOWN - TENANT VERIFICATION REQUIRED** | Whether existing `GGR_LoginStudent` can issue a verifiable credential | no live response/flow definition |
| **UNKNOWN - TENANT VERIFICATION REQUIRED** | Historical pre-mid-November cross-device operation | owner testimony only; no old runtime/flow/artifact proof |
