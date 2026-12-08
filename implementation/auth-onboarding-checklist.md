# Scout authentication and onboarding — shared implementation checklist

Owner/editor: Damon; iOS owner/reviewer: Stephan. Authority: user request dated 2026-12-08. No Jira. One execution checklist; older plan checkboxes are historical proposals. Peer review precedes human review; nobody merges automatically.

## Architecture and verified baseline

Native SwiftUI renders versioned component trees. Native Supabase integration owns credentials, secure input, token refresh, confirmation and password recovery. One Java 21/Spring Boot deployable contains separate `presentation` and `domain` modules (package boundaries enforced by tests), with persistence adapters behind domain services. Supabase supplies Auth/PostgreSQL; photo storage needs an explicit owned-upload contract. No TypeScript BFF or Edge Functions.

Verified 2026-12-08: backend develop `3c86a3a` contains CI/documentation only. [Bootstrap PR #3](https://github.com/22annajohnson/scout-backend/pull/3), head `6f1bd8a`, remains open/unmerged; its successful historical CI is not deployment evidence. It was authored by a predecessor agent; Damon will not modify its branch. New work branches from it with explicit PR dependencies. Planning develop `6610d4e` already selects Spring Boot, but older first-slice/implementation claims are superseded here. No Supabase configuration, database migration or hosting deployment has been verified live.

Canonical wire definitions: `scout-backend/contracts/v1/` on Damon's `codex/damon-auth-contract` branch; schema revision 1, capability `auth-v1`. Immutable commit reference will be recorded at PR publication. Fixtures are mirrored byte-for-byte in iOS with a source revision/checksum, never independently edited.

## Delivery checklist

| ID | Scope / owner | Dependencies | Acceptance criteria and validation | State / PR |
| --- | --- | --- | --- | --- |
| F0 | Runtime baseline — predecessor; human merge | Bootstrap review | Build/JWT/PostgreSQL checks pass for current head; merge and deployment recorded separately | Reviewed, unmerged: backend #3 |
| F1 | Minimal schema, fixtures, validated public login GET — Damon | F0 branch; Stephan agreement | Stable unique IDs; required slots; bounded trees; allowlisted native operations/navigation; no passwords/value bindings; missing capability rejected; positive/negative schema and HTTP tests | In progress |
| F2 | Native factory + first live login render — Stephan | F1 fixture revision | Consume same fixture, render native secure inputs, show safe unsupported fallback; live local BFF response rendered; account/session isolation tests | In progress; branch `codex/stephan-native-auth` |
| F3 | Auth screen compositions and native operations — Damon (wire), Stephan (native) | F1/F2 checkpoint; provider/legal config for live operations | Login/create/verify/recovery/error compositions; native result gates success states; invalid links, cancellation, offline and stale session handled; no BFF password actions | Pending |
| F4 | Verified-user bootstrap API — Damon | F0/F1 | Access token validated plus provider-confirmed nonanonymous user; no client verification flag trusted; provider outage fails closed; 401/403/503 tests | Pending |
| F5 | Reviewed migration + resumable draft persistence — Damon | F4; migration peer review before application | Unexposed app schema; restricted runtime role; explicit migration command; per-user queries; pure GET; optimistic revision and durable actor/key idempotency; cross-user, race, invalid body and lost-response tests | Pending |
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
| Minimum age and age vs DOB storage | Figma asks integer age; earlier plan leaves policy open; asked user | User supplies eligibility/storage policy; production completion stays disabled meanwhile | Contract/state machine/tests with explicit test-only policy |
| Terms/Privacy URLs | No approved URLs supplied; asked user | User supplies approved HTTPS URLs | Render legal identifiers with native unavailable state; do not invent links |
| Supabase provider setup | No project/redirect configuration verified | User supplies dev project; verify asymmetric JWT, email confirmation/recovery redirects and native integration | Local signed-JWKS tests and public screens |
| Location precision/retention | Earlier plan says unresolved | User approves policy before retaining location | Skip path; validation boundaries |
| Photo storage | No owned upload implementation/configuration established | Agree bucket/limits/processing and server ownership verification with Stephan; review before enabling | Optional photo skip and native picker cancellation |
| Human review/merge/deploy | Bootstrap remains open | User reviews/merges in dependency order and explicitly approves target environment changes | Isolated stacked PRs and local integration |

## Evidence log

- Damon inspected repository guidance, actual PR state, Figma login frame `262:3970` and onboarding metadata. First page-level design-context calls failed; concrete login frame worked. No design or provider state changed.
- Stephan confirms ownership of `codex/stephan-native-auth` from iOS develop `3f63b24`, preserving existing staged work.
