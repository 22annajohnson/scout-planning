# Scout authentication and onboarding — shared implementation checklist

Owner/editor: Damon; iOS owner/reviewer: Stephan. Authority: user request dated 2026-12-08. No Jira. One execution checklist; older plan checkboxes are historical proposals. Peer review precedes human review; nobody merges automatically.

## Architecture and verified baseline

Native SwiftUI renders versioned component trees. Native Supabase integration owns credentials, secure input, token refresh, confirmation and password recovery. One Java 21/Spring Boot deployable contains separate `presentation` and `domain` modules (package boundaries enforced by tests), with persistence adapters behind domain services. Supabase supplies Auth/PostgreSQL; photo storage needs an explicit owned-upload contract. No TypeScript BFF or Edge Functions.

Verified 2026-12-08 after user merges: backend develop `e5a9953` contains foundation #3 plus dependency updates (#7/#8), including Spring Boot 4.2.0. It does **not** contain typed composition. #4 merged `c1cc07a` into `feat/ARCH-32-spring-boot-supabase`; later #10/#11/#6/#9 also merged into feature parents. Corrective PR #12 targets develop; dependent corrections are listed below and remain draft until retargeted to develop. These are repository-state facts, not deployment evidence. Planning develop `6610d4e` selects Spring Boot. Native real-project session proof remains valid; no database migration or hosting deployment has been applied.

Canonical legacy wire definitions: `scout-backend/contracts/v1/` on Damon's `codex/damon-auth-contract` branch; schema revision 1, capability `auth-v1`. First implementation revision: backend commit `a95ede3`, [PR #4](https://github.com/22annajohnson/scout-backend/pull/4); subsequent session documentation is in the same PR. Current correction authority is `codex/damon-develop-contract-tests` at `3d1fd31` (same canonical bytes as native pin `ab3bc1d`); historical feature heads are preserved. Fixtures are mirrored byte-for-byte in iOS with a source revision/checksum, never independently edited.

## Current deployment preparation

Merged backend develop is now `af88455`: typed composition, presentation, reduced fixtures, provider-confirmed account boundary and the reviewed migration proposal are all present after the human merges. Historical merge-target incidents below remain audit history. No Supabase SQL application or hosting deployment has been verified.

| Scope / owner | Dependencies | Acceptance | Status |
| --- | --- | --- | --- |
| Render development packaging — Damon; native HTTPS handoff — Stephan | Reviewed Docker/config; chosen Supabase region; Render service and privately entered configuration | Non-root image starts on PORT; styled login/session/me behavior; verified TLS DB readiness when enabled; actual hosted URL/native round trip before combined READY alert | [Backend #18](https://github.com/22annajohnson/scout-backend/pull/18) `3bc1539`, local image/smoke and91Java tests pass; hosted setup not yet performed |

## Immediate milestone (latest user instruction)

Before any onboarding persistence expansion, native iOS must sign in through the supplied development Supabase project, send its access token to the local Spring Boot `GET /v1/session`, and receive the matching verified JWT user ID. Backend endpoint exists on the working branch and local anonymous requests return 401. User confirmed callback `scout://auth/callback` is allowlisted and supplied a dev account. Direct real-project backend proof passed. Stephan’s SignedSession.xcresult records native sign-in/BFF ID equality, restoration of the same identity, and local sign-out followed by no session. The persistence expansion gate is satisfied; manual checklist subsequently passed as recorded in the user-testing evidence below.

## Delivery checklist

| ID | Scope / owner | Dependencies | Acceptance criteria and validation | State / PR |
| --- | --- | --- | --- | --- |
| F0 | Runtime baseline — predecessor; human merge | Bootstrap review | Build/JWT/PostgreSQL checks pass for current head; merge and deployment recorded separately | Merged into develop at `88fb67b`; dependency updates retained |
| S0 | Real native Supabase → BFF session proof — both | Confirmed dev account; native SDK; running BFF | `/v1/session` returns 200 with SDK user ID; wrong token rejected; no credential/token logging; callback configured; evidence from real project | Integration proof passed; [native #10](https://github.com/22annajohnson/scout-ios/pull/10) at `59d30db`, review pending |
| F1 | Minimal schema, fixtures, validated public login GET — Damon | F0 branch; Stephan agreement | Stable unique IDs; required slots; bounded trees; allowlisted native operations/navigation; no passwords/value bindings; missing capability rejected; positive/negative schema and HTTP tests | Implemented locally; [backend #4](https://github.com/22annajohnson/scout-backend/pull/4), Merged into old foundation branch only; corrective [#12](https://github.com/22annajohnson/scout-backend/pull/12) `e70f526` targets develop; current CI passed |
| F2 | Native factory + first live login render — Stephan | F1 fixture revision | Consume same fixture, render native secure inputs, show safe unsupported fallback; live local BFF response rendered; account/session isolation tests | In progress; [native foundation #9](https://github.com/22annajohnson/scout-ios/pull/9), [factory/session #10](https://github.com/22annajohnson/scout-ios/pull/10) implemented and under review |
| F2S | BFF-driven presentation and progress copy — Damon (contract/composer), Stephan (native) | F1/F2; user review on native #9 | Per-component typed semantic colors, bounded padding/spacing/alignment, button gradients; server labels including accessibility; shared positive/negative fixtures; paired live render before advertising v2 | [Backend #10](https://github.com/22annajohnson/scout-backend/pull/10) at `4bb7342`, peer-approved and hosted 22 tests passed; native #9 field fixes at `105e3f8`, #10 mapping under review |
| F2T | Simplify compatibility testing — Damon (canonical suite/Java), Stephan (native mirrors/mutations/resources) | Agreed suite and confirmed consumers; backed-up unmerged stack | Distinct shared behaviors; state combinations in Java; reason-specific invalid mutations; exact pinned mirrors; Debug support/Release zero test JSON; production unchanged; per-deletion replacement inventory | Backend [#11](https://github.com/22annajohnson/scout-backend/pull/11) `ab3bc1d`: 84 local tests pass, one PG skip; native cleanup implemented across #10/#13/#14/#11/#12/#15; local verification passed, hosted/peer review pending |
| F3 | Auth screen compositions and native operations — Damon (wire), Stephan (native) | F1/F2 checkpoint; provider/legal config for live operations | Login/create/verify/recovery/error compositions; native result gates success states; invalid links, cancellation, offline and stale session handled; no BFF password actions | [Backend #5](https://github.com/22annajohnson/scout-backend/pull/5) draft `476a26e`: static approach replaced with non-routed typed requirement/previews; public expanded flows remain unavailable; native/legal/provider/paired-wire work pending |
| F4 | Verified-user bootstrap API — Damon | F0/F1/S0 | Access token validated plus provider-confirmed nonanonymous user; no client verification flag trusted; provider outage fails closed; 401/403/503 tests | [Backend #6](https://github.com/22annajohnson/scout-backend/pull/6) peer-approved at `464133f`; not running on manual-test service |
| F5 | Reviewed migration + resumable draft persistence — Damon | F4; migration peer review before application | Unexposed app schema; restricted runtime role; explicit migration command; per-user queries; pure GET; optimistic revision and durable actor/key idempotency; cross-user, race, invalid body and lost-response tests | [Migration proposal #9](https://github.com/22annajohnson/scout-backend/pull/9) at `34c3655`, peer-approved, hosted 17 tests passed without skips; not applied. Repository/API implementation follows review |
| F6 | Six onboarding compositions/state machine — Damon (wire/domain), Stephan (views) | F2/F4/F5; age policy for completion | Welcome/basics/location/sport/photo/ready; reachable Back does not mutate; optional skip; pickleball only; completion atomic and revalidated; resumed values and safe routes | Pending |
| F7 | Optional location — Damon (persistence), Stephan (permission) | Precision/retention policy | Explicit consent; bounded coordinates; private coarse area; denial/no-fix skip; no coordinates in public response/logs | Policy blocked; skip independent |
| F8 | Optional photo — Damon (storage contract), Stephan (picker) | Storage configuration/limits + reviewed storage ownership | Scoped intent; native bounded upload; server verifies ownership/content before attachment; expiry/cleanup/cancel/retry; foreign/unfinalized media denied | Storage blocked; skip independent |
| F9 | Integration and release evidence — both; human deployment | Peer reviews; configured environment | Shared fixtures match; cross-user/invalid/duplicate/failure tests; human-approved migrations/deploy; verified service URL and native end-to-end evidence | Pending |

## Contract and security decisions

- `/v1/screens/auth/login` is public read-only presentation; request `X-Scout-Capabilities: auth-v1`. Screen requests never carry emails, passwords, refresh tokens or access tokens in query parameters.
- Version 1 uses ordered `item/id/version/parameters/components`, a versioned template and request ID. Native-only actions have allowlisted operation identifiers, never generic dictionaries containing credentials. Navigation is internal destination enums, never server-supplied URLs; legal links are native reviewed configuration.
- Native completion/error states are driven by actual Supabase results, never prototype links or the existence of a success screen. Verified user state is checked before authorized profile access. JWT validation alone never authorizes JDBC rows.
- Client clears private state on account switch and rejects late account-mismatched results. Private APIs set no-store. Unknown required components, operations, destinations and envelope versions fail closed; optional support is schema-declared, not an arbitrary server flag.
- Draft revision is distinct from template revision. Writes require expected revision and user-scoped idempotency key; duplicate same payload returns durable original result, changed payload conflicts. Completion never trusts client status.
- Photo picker does not imply attachment. No generic action carries file paths/base64. Optional skip works while upload is unavailable. No production migration executes automatically at application startup.

## Open decisions / blockers

| Blocker | Evidence / tried | Exact unblock / owner | Independent work |
| --- | --- | --- | --- |
| Age policy | User confirmed minimum 18 on 2026-12-08; design asks integer age | Enforce 18+; retain entered age, never infer DOB; revisit aging/retention before broader release | Resolved for initial design |
| Terms/Privacy URLs | User confirms URLs not available yet | User supplies approved HTTPS URLs | Render legal identifiers with native unavailable state; do not invent links |
| Supabase provider setup | Project supplied; public ES256 JWKS and confirmation-required email auth verified | Callback allowlist confirmed by user; real-project backend session verified; native round-trip suite passed; confirmation/recovery callback delivery still needs live verification | Local signed-JWKS tests and public screens |
| Location precision/retention | Earlier plan says unresolved | User approves policy before retaining location | Skip path; validation boundaries |
| Photo storage | No owned upload implementation/configuration established | Agree bucket/limits/processing and server ownership verification with Stephan; review before enabling | Optional photo skip and native picker cancellation |
| Human review/merge/deploy | Bootstrap remains open | User reviews/merges in dependency order and explicitly approves target environment changes | Isolated stacked PRs and local integration |

## Evidence log

- Damon inspected repository guidance, actual PR state, Figma login frame `262:3970` and onboarding metadata. First page-level design-context calls failed; concrete login frame worked. No design or provider state changed.
- Stephan confirms ownership of `codex/stephan-native-auth` from iOS develop `3f63b24`, preserving existing staged work.

- Updated milestone: user supplied development Supabase project; public probes confirmed ES256 and email confirmation required. Backend running locally on 127.0.0.1:8080 from contract branch. No credentials/DB changes made; real user token not yet exercised. Minimum age 18 confirmed; legal URLs unavailable.

### Durable local setup and real-project backend proof — 2026-12-08

- `/Users/anna/scout-backend` switched from clean documentation baseline to Damon-owned `codex/damon-auth-contract` at `cd0bd0b`; `/Users/anna/scout-backend-wt` preserved unchanged. Implementation also preserved remotely in backend PR #4 and temporary isolated checkout.
- Installed Temurin JDK 21 under the user JavaVirtualMachines directory; macOS `java` and `java_home -v 21` resolve it. Ignored local `.env` supplies the development project URL and loopback port 8080. No database profile or private service-role key configured.
- Rebuilt JAR locally: 11 Java tests passed, PostgreSQL skipped locally. Hosted current-head CI passed all 12 tests with PostgreSQL. Running durable checkout responds health UP at `http://127.0.0.1:8080`.
- Direct smoke test signed in with the provided dev account against real Supabase and called local `/v1/session`: HTTP 200 and exact match with Supabase user ID. Tokens/passwords were never printed or committed. This is backend proof, not a substitute for native simulator proof.
- Stephan reports actual native sign-in → BFF ID equality succeeded, followed by a failing session-restore assertion. Owner Stephan is investigating native storage/test-host interaction; persistence expansion remains gated until the native integration suite is verified. No further Supabase dashboard action/private value is currently required for this checkpoint.
- Backend #4 and planning #8 were peer-approved at cd0bd0b / 2eeaf0c respectively. This checklist evidence update requires fresh peer review. Native #9 is back in AI review after asset-format correction at 7a5d7d9; hosted native check pending. No PR merged or service deployed.

### Native session checkpoint and follow-up PRs — 2026-12-08

- Stephan reports `build/SignedSession.xcresult`: 12 passed, zero skipped, including real Supabase sign-in → Spring Boot `/v1/session` UUID equality, restore of that same identity, and sign-out → nil session. Ad hoc simulator signing fixed Keychain entitlement error -34018. The ephemeral credential file was removed; subsequent canonical tests skip the credential-gated live test. This supersedes the earlier restore-failure entry.
- Native implementation is PR #10 at `59d30db`, stacked on foundation #9 at `7a5d7d9`. Local build/test passed according to Stephan; hosted #10 build/test is pending. Manual login appearance was accepted, but manual sign-in success has not been reported.
- Backend #5 at `e0b5e66` adds 17 auth-v2 compositions and paired strict fixtures/schema; Stephan approved that head. Backend #6 at `464133f` adds the provider-confirmed `/v1/me` boundary with failure-path tests and awaits peer review. Both remain unmerged and are not running on the durable manual-test BFF.
- Damon rechecked health UP on loopback 8080 and macOS JDK 21 resolution. The durable checkout stays on `cd0bd0b`. No database changes or onboarding persistence are live.

- Migration-only backend #9 at `34c3655` proposes forced RLS and restricted runtime grants; local Java/CI guard checks pass with database tests skipped locally. Hosted disposable-PostgreSQL tests and peer review are pending. No Supabase migration applied. Stephan approved backend #6 at `464133f` and the preceding checklist head `2accab2`; this new evidence/link update requires fresh review.

### Typed composition correction — latest user instruction, 2026-12-08

Before expanding flow, production screens must be built by Java composers from reusable typed components/parameter objects. JSON schemas and goldens are validation/test artifacts, never runtime screen sources. This supersedes prior static auth-v2 catalog and fixture-generated exact-tree schema decisions. Backend #4 at `f7b755a` implements this correction; new authoritative contract is `scout-backend/contracts/composition-v1/`, negotiated capability `auth-composition-v1`. Existing auth-v1 remains unchanged for old clients.

- Damon owns typed models/composers/context/schema and shared fixtures; Stephan owns generalized native decoding/rendering in native #10. Dependency: review paired grammar/fixtures before expanding auth/onboarding compositions. Native preserves ordered children, recursive supported containers and explicit footer placement, without recognizing whole screen shapes.
- Composition context is a server-owned identity/entitlement/onboarding/capability snapshot. Public GET always creates anonymous context; private variants are tested but require a future verified-domain adapter, not client claims. Conditions are resolved by omission in Java. Native gates and backend authorization remain independent.
- Acceptance evidence: six state/layout goldens, eleven shared negatives, unchanged legacy response, forged query/header context rejection; local 16 Java tests pass and PostgreSQL skips. Runtime JAR inspection found schema JSON only. Hosted current-head CI passed 17 tests without skips; Stephan peer-approved `f7b755a` and new-capability native live rendering passed. Durable 8080 was subsequently rebuilt and restarted on `f7b755a`; health UP, both capability responses 200, anonymous session 401. No production hosting or database change.
- Automated native restoration evidence is same-client restore only; the later user-reported manual test covers close/reopen restoration. Add a fresh-client/process restoration test in native follow-up. No database changes were applied. Preserve both scripts/ and db/ CI path prefixes when later reconciling dependent backend branches.

- Paired native #10 now at `5e44bef`; generalized factory source reviewed by Damon and all 18 mirrored schema/fixture files match backend `f7b755a` exactly. Native current-head hosted build/test is pending, so final native approval is pending. Stephan relaunched the installed app against default 8080 successfully. Backend #4 is ready for human review; no merge performed.

### User-reported manual testing pass — 2026-12-08

Stephan relayed the user’s “That works” response to the exact manual checklist for native build `5e44bef` on iPhone Air / iOS 26.1, using durable backend `f7b755a` at loopback 8080. Record this as user-reported manual acceptance, not a new automated run or an independently observed Damon test:

- Fixed login layout with no field helper captions.
- Native Supabase sign-in reaches “Session verified” with the verified user ID.
- Closing and reopening Scout restores the same session.
- Signing out returns to login.

This supersedes earlier “manual sign-in unreported” entries. The relaunch result is distinct from automated same-client restore coverage; a fresh-client automated test remains a useful follow-up. No repeat test or credentials requested. Signup, recovery, onboarding persistence, production deployment and database application were not tested by this checklist. Native current-head hosted CI/review remains a separate prerequisite for expanding the foundation.

### BFF-driven styling correction — user review on native #9

The user’s [review](https://github.com/22annajohnson/scout-ios/pull/9#pullrequestreview-6248058152) requires per-component colors/basic layout/padding and progress text to come from the BFF. Damon and Stephan agreed `auth-composition-v2`, preserving both earlier capabilities. Authoritative schema, defaults/matrix and fixtures: `scout-backend/contracts/composition-v2/` at `4bb7342` ([backend #10](https://github.com/22annajohnson/scout-backend/pull/10)).

Typed Java presentation objects select semantic token categories and bounded insets/spacing/alignment; native resolves bundled assets and preserves secure controls/minimum touch targets. AuthProgress consumes verbatim label/accessibilityLabel plus bounded current/total; no native English interpolation. It appears in a demonstration fixture, not a new onboarding endpoint. Three positives and thirteen negatives cover visible alternate styling, omitted defaults and invalid tokens/layout/gradients/progress. Local Maven passes 21 tests with PostgreSQL skipped; hosted CI and peer/native integration pending. Isolated 8081 serves v2 while the user-tested 8080 stays unchanged. Flow expansion remains paused until this style foundation is reviewed.

- Styling integration update: backend #10 `4bb7342` peer-approved; hosted 22 tests passed without skips. Durable local checkout rebuilt successfully and restarted on this revision: health UP, all three capabilities return 200, only composition-v2 includes presentation, anonymous session returns 401. Damon verified native `105e3f8` field prompt, cursor tint and alignment fixes in source. Stephan reports paired native tests/live 8081 styling passed and owns the final installed-build launch check and combined manual style handoff. This is not a user-reported styling acceptance yet. No database changes or merges.

### User-reported styling acceptance — 2026-12-08

Stephan relayed “That all looks good” after the style handoff for native `712627e` against backend `4bb7342`: normal login appearance, field placeholder/cursor/alignment and the alternate-style screenshot. Record as user-reported styling acceptance only, not expanded authentication/onboarding success. Damon’s review verified all 35 composition/style mirrors and the saved 21-pass/one-skip native suite. One nonblocking notice-accent default mismatch was sent to Stephan for correction; current-head hosted CI and final review remain pending. No repeat manual login test requested.

### Approved Scout branding compatibility — 2026-12-08

Damon inspected the approved [brand handoff](https://www.figma.com/design/qEktHx6Uo52KgAYNt4VHw3/Scout-V2?node-id=283-226) and current login/header design context. Stephan confirmed the same geometry: auth wordmark 112 × 27.691 in the existing 44-point navigation row; onboarding’s 96-point variant is native preview/future work only.

- Decision agreed by both owners: reuse `AuthNavigation` with `brand: SCOUT` as the semantic bundled-primary-brand slot. Render the approved mint artwork in original colors/proportions; `foreground` does not recolor the logo. Container alignment, padding and background remain BFF-controlled, and Java still determines node inclusion/order. No new arbitrary image URLs, assets or tint expressions are accepted.
- No backend code, contract/schema, golden fixture or native provenance changes are needed for this branding update. Artwork import and auth-slot rendering belong to Stephan. A future separately selectable logo size/variant would require an explicit typed contract decision; do not infer it from screen/template IDs.
- Backend readiness verified on unchanged durable `4bb7342`: health UP, composition-v2 login HTTP 200 with SCOUT/back=false, leading alignment and zero navigation inset; anonymous session HTTP 401. No auth behavior or database changes.
- Stephan owns bundled-asset visual/geometry and installed-build verification, followed by one combined manual branding handoff. Backend readiness was sent directly to him; no user backend preparation is required. User branding acceptance has not yet been reported.

- Branding implementation is [native #12](https://github.com/22annajohnson/scout-ios/pull/12) at `606c181`, stacked on contract-maintenance #11. Damon reviewed the logo atom/factory/icon wiring and inspected the live screenshot: original-color mint artwork occupies the agreed auth slot, with BFF container presentation retained. Saved `BrandingReviewed.xcresult` independently reports 22 passed and one credential-gated skip. Hosted native build/test and final approval remain pending; user branding acceptance remains pending. Stephan owns the combined READY handoff. Backend/contracts remain unchanged.

### Fixture simplification and review stack — 2026-12-08

This supersedes historical per-state golden counts above. Both owners agreed five positive shared examples (legacy login, session, nested/reordered composition, styled default/footer, alternate overrides/progress) and five shared negative boundaries (unknown component, credentials, unsafe navigation, nested footer, unknown token). Four mirrored schemas remain. No fixture-count quota: each new committed example must document distinct behavior or exact serialization; business-state combinations primarily belong in Java tests.

- Canonical cleanup: backend [#11](https://github.com/22annajohnson/scout-backend/pull/11) at `ab3bc1d97aedb165c66923229f22ee413212ffa8`, stacked on presentation #10. [Exact deletion/replacement inventory](https://github.com/22annajohnson/scout-backend/blob/ab3bc1d97aedb165c66923229f22ee413212ffa8/contracts/TESTING.md). Backend fixtures 41→11, schemas five unchanged (46→16 total JSON); native target 40→10 fixtures plus four schemas (44→14 mirrors).
- Java coverage: 40 account/entitlement/onboarding/capability combinations, 24 named invalid mutations with expected failure messages, retained independent goldens, shared negatives, omitted presentation and public HTTP isolation tests. Clean JDK21 verify: 84 passed, one PostgreSQL-dependent test skipped locally. [Hosted checks](https://github.com/22annajohnson/scout-backend/actions/runs/48158102591) passed all 85 tests with no skips. All retained JSON bytes and production source/config are unchanged; actual JAR has only five schema resources, no fixtures.
- Confirmed consumers with Stephan: auth-v1 default decoder/provider and debug login; auth-composition-v1 explicit decoding/debug alternate; auth-composition-v2 live app and presentation preview; session-v1 native verified session. All remain supported. Any retirement requires a separate reviewable change and consumer confirmation.
- Backups preserve full pre-cleanup work: backend `codex/backup-backend-before-fixture-cleanup-20261208` at `4bb7342`; iOS `codex/backup-before-fixture-cleanup-20261208` at `186e1c5`. No runtime, authentication, branding or deployment change; no repeat manual test requested.
- Native coherent review order already established: [#10 auth](https://github.com/22annajohnson/scout-ios/pull/10) → [#13 dynamic composition](https://github.com/22annajohnson/scout-ios/pull/13) → [#14 presentation](https://github.com/22annajohnson/scout-ios/pull/14) → [#11 provenance](https://github.com/22annajohnson/scout-ios/pull/11) → [#12 branding](https://github.com/22annajohnson/scout-ios/pull/12) → [#15 Release packaging](https://github.com/22annajohnson/scout-ios/pull/15). Stephan is applying cleanup to each feature and rebasing dependents; final heads and native evidence remain pending. Independent [#16 scope guidance](https://github.com/22annajohnson/scout-ios/pull/16) `9900acc` peer-approved by Damon after current-head CI passed. No merges performed.

- Final native cleanup heads (rechecked on GitHub): #10 `4b6ba0c` → #13 `85ea479` → #14 `788b485` → #11 `fde7fc4` → #12 `6309feb` → #15 `7f99326`; independent guidance #16 `7b4bfe1` peer-approved on its new head. Existing PR threads and full backups preserved. No production Swift/project/Makefile differences between the pre-cleanup packaging head and final packaging head.
- Damon independently ran native offline validation (14 mappings), 20 Python provenance/packaging tests and byte comparisons against backend `ab3bc1d`; all pass. Independently read `FixturePackaging.xcresult`: 25 passed, one credential-gated skip, zero failures. Actual Debug app bundle has 14 JSON resources; Release has zero. Stephan approved backend #11 at `ab3bc1d` with current-head green CI; it is ready for human review. Planning review and current-head native hosted application checks remain pending; these do not alter the completed local cleanup evidence. No new manual testing is needed for unchanged production behavior.

- Final native per-layer results reported by Stephan: auth 12 passed, composition 18, presentation 24, provenance 24, branding 25, packaging 25; each skips the credential-gated live test. All 20 Python provenance/packaging guards and 14 CI guards passed; explicit upstream verification matched all 14 originals. Damon verified backend #11 approval comment and human-review label on unchanged `ab3bc1d`. Native #10 hosted build/test remains pending; no old-head approval is carried forward.

### Merge-target audit and corrective stack — 2026-12-08

User requested verification after merging #4. GitHub merge metadata and commit-tree/ancestry checks show #4 merged at `c1cc07abcd96da4e6feb5bf0d398bc1de345afe9` into `feat/ARCH-32-spring-boot-supabase`, after that foundation had already merged into develop. Develop `e5a9953` has no typed presentation files. #10 merged `d3f182f` into the old contract branch; #11 merged `c82583c` into old presentation; #6 merged `6a690c4` into old contract. During reconciliation, #9 was found merged at `0584953` into old verified-account. None of these feature-parent merges brings the changes into develop.

Damon preserved complete original branch heads remotely as `codex/backup-merge-reconcile-20261208-{foundation,contract,style,cleanup,flows,account,storage,develop}`, plus `storage-merge`. Corrective branches replay only missing commits on current develop; no foundation duplication. Comparison with original cleanup head differs only in develop's four updated dependency/wrapper/workflow files. Wrapper committed blobs remain byte-identical to develop. Worktree status reports the upstream CRLF normalization discrepancy for mvnw.cmd; it was not staged or changed in any corrective PR.

| Review order | Scope / owner | Current head and base | Acceptance / status |
| --- | --- | --- | --- |
| [#12](https://github.com/22annajohnson/scout-backend/pull/12) | Typed composition correction — Damon | `e70f526` → develop | Complete former #4 implementation; clean verify and current hosted CI pass; peer review requested |
| [#13](https://github.com/22annajohnson/scout-backend/pull/13) | Presentation correction — Damon | `c2e1105` → #12 branch | Former #10 only; local/hosted tests pass; draft until retargeted to develop |
| [#14](https://github.com/22annajohnson/scout-backend/pull/14) | Reduced fixture tests — Damon | `3d1fd31` → #13 branch | Former #11 only; all existing canonical JSON unchanged, 40 state cases/24 invalid mutations; local/hosted pass; draft until retargeted |
| [#15](https://github.com/22annajohnson/scout-backend/pull/15) | Verified account correction — Damon | `e8a4bab` → #14 branch | Former #6 authorization/provider failures; local/hosted pass; draft until retargeted |
| [#16](https://github.com/22annajohnson/scout-backend/pull/16) | Migration proposal correction — Damon | `d9a0b77` → #15 branch | Former #9 SQL unchanged; both scripts/ and db/ CI triggers retained; local Java/16 guard checks pass with DB skipped; current hosted disposable-PostgreSQL CI passed; draft until retargeted |
| [#5](https://github.com/22annajohnson/scout-backend/pull/5) | Expanded auth reconciliation — Damon, Stephan native dependency | `476a26e` → #14 branch | Draft independently of merge order. 105 local tests pass/one DB skip; hosted green. No expanded route or native operation enabled |

**Merge procedure:** Human merges #12 into develop first. Before merging each later correction, retarget its base to develop after the previous correction lands; inspect the new diff and rerun required checks. Never merge a corrective draft into its feature parent. No agent merges, deploys, restarts the manual BFF, or applies SQL. Existing local service stays on the previously verified revision.

PR #5 now contains four focused changed files instead of the old static catalog/runtime JSON/exact-tree generated schema. `AuthFlowDraftComposer` reuses existing typed components/styles and represents 17 requirements in Java. Login delegates to the existing composer; other previews emit no forms/actions/destinations. Conditional legal/provider notices describe blockers, never enable operations. Existing parameterized invalid tests and small shared compatibility suite remain; no new JSON fixture/schema is introduced.

Stephan confirmed proposed `auth-flow-v1` is only an isolated draft name, not a supported capability or enablement agreement. Live auth-v1/auth-composition-v1/auth-composition-v2 remain unchanged; public controller rejects auth-flow-v1 and obsolete auth-v2. Native only executes auth.signIn and enforces public/sessionVerified gates. Signup/resend/reset/update/continue/retry operations, secure expanded forms, independent SDK result gates, legal URLs and real delivery/recovery/expiry/account-switch tests remain unfinished. Final paired dynamic schema and rollout review are required before enablement. Current 14 native mirrors retain pin ab3bc1d; byte comparison confirms no repinning needed.

### PR #13 merge-target recovery — 2026-12-08

User subsequently merged #12 correctly into develop as `079e3f3`, then merged #13 into `codex/damon-develop-composition` as `f592371`, leaving presentation absent from develop. Develop now has typed composition and exactly the tree of `e70f526`; it still needs composition-v2 for the current native app. Backup `codex/backup-pr13-merge-20261208` preserves the latter merge.

Damon opened [replacement #17](https://github.com/22annajohnson/scout-backend/pull/17), unchanged presentation head `c2e1105`, **directly against develop**. Its 26-file diff is identical to reviewed #13; no dependency or branch rewrite required. Fresh replacement CI/peer review requested. New order: #17 into develop, then retarget draft #14 to develop and recheck before human merge; repeat for #15 and #16. #5 remains an independent non-routed draft. All dependent draft states verified on GitHub. No merge, service restart, deployment or migration performed.

### Render development preparation — 2026-12-08

Damon inspected merged develop af88455, not old feature branches. Packaging PR #18 adds Docker/Render configuration, a detailed numbered setup guide, opt-in runtime-role proposal and CI container smoke checks. Official Render/Supabase/pgJDBC docs verified. Docker build and non-root/PORT/health/contract/401 smoke passed; all91Java tests passed against disposable local PostgreSQL, including restricted-role privileges and migration isolation;16CI guards and Markdown/YAML checks pass. Blueprint validates against Render's published JSON schema. No user secrets were requested or used.

Current auth screens, /v1/session and /v1/me do not require JDBC. Enabling postgres profile proves a connection through readiness; it does not create onboarding APIs. No V001 migration is needed for those features/readiness. V001 remains a separately approved application step for development project lrcpifrphqymisfdltue only; its schema/table/RLS/group effects are documented. The new scout_dev_runtime role proposal grants connectivity only, requires private password setup and a PUBLIC-privilege audit, and has not been applied. Migration-owner credentials never enter Render.

Pending user-controlled configuration: Supabase region/exact session-pooler host and project CA, privately configured runtime password, Render development service and HTTPS URL. Final native HTTPS base URL goes to Stephan after public checks; he owns one combined READY alert after actual authenticated hosted testing. No hosted readiness, deployment, SQL application, production change or new manual acceptance is claimed. Until human merge, deployment branch is codex/damon-render-development; auto-deploys are off. Current service on localhost remains unchanged.

### Hosted development public verification — 2026-12-08

User supplied https://scout-backend-7trc.onrender.com after a startup log showed postgres profile active with a non-JDBC URL. Damon instructed removing optional database variables for the auth-only stage. Backend #18 is human-merged as b33138b; the exact Render deployed commit has not been independently inspected.

Damon verified HTTPS responses: aggregate health, liveness and readiness200/UP with no internal details; composition-v2 login200 and exact canonical default equality excluding requestId; missing capability426; anonymous/malformed-bearer session401; anonymous me401; actuator/env401. No real token or credentials were used. These checks prove hosted public presentation and rejection behavior, not authenticated identity or JDBC connectivity.

HTTPS base sent directly to Stephan for native development configuration, launch/render verification and hosted session identity check. Native credentials remain in the app and callback stays scout://auth/callback. Stephan owns the combined READY alert after launch verification, distinguishing user sign-in still needing manual testing from completed evidence. Database readiness remains unverified/disabled for this stage; no Supabase role or V001 application is claimed.
