# SlopReview

> Turn anchored comments and proposed edits on a versioned Markdown draft into a revision brief for its next author.

**ID:** `slopreview` | **Schema:** `v0.1` | **License:** `CC0-1.0` | **Support:** `none`

## Manifest & App Runtime Requirements
- **App Runtime:** filesystem=`app_data_dir`, network=`loopback_only`, local_server=`True`, subprocess=`False`
- **External Domains:** None
- **Local Services (Loopback Only):** `local_model` (http: Optional loopback model sidecar for revision briefs and chips; falls back deterministically when unavailable.)
- **Reference Packages:** None (stdlib)
- **Env Vars:** `REVIEW_API_TOKEN` (secret=True)

## Intent
- **Problem:** Document feedback loses its context when the reviewed text changes before handoff.
- **Target user:** A single reviewer working through an inbox of generated drafts.
- **Outcomes:**
  - Capture feedback against the displayed revision hash without mutating stored text.
  - Hand the author a revision brief while preserving concurrent edits via a queued conflict copy.
- **Non-goals:**
  - Native tablet distribution
  - Production infrastructure provisioning
  - Applying proposed edits automatically

## Interface & Workflow
- **Conditional Interface (by slot `client`):**
  - Option `terminal`:
    - **Kind:** `cli`
    - **`GET /v1/health`:** Public readiness check without credentials (inputs: No body -> outputs: 200 with ok, database readiness, and correlation id)
    - **`POST /v1/documents & GET /v1/documents/{id}`:** Create/update draft preserving exact UTF-8 bytes and read current revision (inputs: Optional UUID, title, source, metadata; required nonempty markdown -> outputs: 201/200 with id, current\_markdown, and lowercase SHA-256 version\_hash)
    - **`GET /v1/inbox`:** List queued drafts in priority then arrival order (inputs: Bearer token; optional limit clamped to 1..100 (default 20) -> outputs: 200 with items array and count)
    - **`POST /v1/review-sessions (+ /annotations, /edits, /finalize)`:** Start hash-pinned review session, upsert anchored feedback by UUID, and finalize atomically (inputs: document\_id, base\_version\_hash, anchored notes/edits -> outputs: 201/200 session or brief with nullable conflict\_copy\_document\_id; 409 on stale hash or repeat finalize)
    - **`slopreview-cli (terminal client)`:** Localhost-only terminal review workflow wrapping the HTTP API (inputs: Loopback base URL, REVIEW\_API\_TOKEN, and review commands -> outputs: Formatted inbox, conflict warnings, and revision briefs with proxies and redirects disabled)
  - Option `web`:
    - **Kind:** `web`
    - **`GET /v1/health & /v1/* REST API`:** Same authenticated local HTTP review API for browser client (inputs: JSON payloads with constant-time Bearer REVIEW\_API\_TOKEN -> outputs: JSON documents, sessions, annotations, edits, and revision briefs)
    - **`Local Web Review Workspace`:** Browser inbox, quote highlighter, chip selector, and finalize brief view bound to localhost (inputs: Session token, draft selection, and review actions -> outputs: Inline stale-hash banner and final revision brief without mutating draft text)

## Hard-Won Gotchas
- **G-1 (Version hash check & concurrent finalize)** [`env:REVIEW_API_TOKEN`]
  - *Symptom:* A replaced draft invalidates review anchors or gets overwritten when finalizing a stale session.
  - *Cause:* Anchor offsets belong to a specific byte revision; overwriting on finalize clobbers newer edits.
  - *Rule:* Reject stale session creation with HTTP 409 including expected and provided hashes. On finalize after concurrent drift, keep the newer draft on the original document, dequeue original, and atomically enqueue a separate conflict-copy document.
- **G-2 (Loopback model provider fallback)** [`service:local_model`]
  - *Symptom:* A successful transport response from the local model sidecar may contain empty or unusable structured output.
  - *Cause:* Local model envelopes and completion formats vary across runtimes.
  - *Rule:* When local\_model yields empty or unusable structured content, fall back deterministically by deriving brief instructions from captured edits and suggestions from scoped presets. Surface real upstream auth failure distinctly.
- **G-3 (Client replay & duplicate finalization)** [stdlib/logic]
  - *Symptom:* Retrying a write duplicates feedback or generates multiple revision briefs for one session.
  - *Cause:* Non-transactional writes and non-idempotent inserts double-apply retried client requests.
  - *Rule:* Upsert annotations and edits by stable client UUID and guard finalization inside a single atomic transaction so concurrent or repeated finalize calls return HTTP 409.

## Adaptation Choices
- **`client`:** Which review client should be built? (`terminal` | `web`; default: `terminal`)
- **`storage`:** Which local storage should hold review state? (`sqlite` | `json_file`; default: `sqlite`)

## Security Invariants
- Require constant-time REVIEW\_API\_TOKEN bearer verification on every route except exact GET /v1/health.
- Never log credentials or expose provider credentials in responses or error bodies.
- Bind HTTP server strictly to loopback and reject non-loopback endpoints, HTTP redirects, and environment proxies in the local client.
- Preserve exact UTF-8 draft bytes on edits and finalization without applying proposed replacements automatically.

## Acceptance Fixtures (10 cases)
- **`F-1`** (`sequence`, 1 steps, evidence=`original_run`): Public readiness endpoint responds 200 without credentials and makes zero local\_model calls
  - *Steps:* `get_health`
  - *Must not happen:* step 1: parent `["body"]` must not contain key `error`
  - *Must not happen:* calls_to `{"service":"local_model"}` == 0
- **`F-2`** (`sequence`, 1 steps, evidence=`original_run`): Unauthenticated inbox request is rejected with 401 and returns no items
  - *Steps:* `get_inbox`
  - *Must not happen:* step 1: parent `["body"]` must not contain key `items`
  - *Must not happen:* calls_to `{"service":"local_model"}` == 0
- **`F-3`** (`sequence`, 2 steps, evidence=`original_run`): Empty draft is rejected with 400 and leaves inbox count at zero
  - *Steps:* `create_document` -> `get_inbox`
  - *Must not happen:* step 1: parent `["body"]` must not contain key `id`
  - *Must not happen:* calls_to `{"service":"local_model"}` == 0
- **`F-4`** (`sequence`, 2 steps, evidence=`original_run`): Read back exact UTF-8 draft bytes and SHA-256 digest without normalization
  - *Steps:* `create_document` -> `get_document`
  - *Must not happen:* step 2: `["body","current_markdown"]` != `"Quiet draft\n"`
  - *Must not happen:* step 2: parent `["body"]` must not contain key `error`
- **`F-5`** (`sequence`, 2 steps, evidence=`original_run`): Starting a review session against a stale version hash returns 409 with expected and provided digests
  - *Steps:* `create_document` -> `start_session`
  - *Must not happen:* step 2: parent `["body"]` must not contain key `id`
  - *Must not happen:* calls_to `{"service":"local_model"}` == 0
- **`F-6`** (`sequence`, 6 steps, evidence=`original_run`): Anchored feedback and replacement produce a fallback revision brief while keeping stored draft intact
  - *Steps:* `create_document` -> `start_session` -> `add_annotations` -> `add_edits` -> `finalize_session` -> `get_document`
  - *Must not happen:* step 6: `["body","current_markdown"]` != `"Clear draft"`
  - *Must not happen:* step 5: parent `["body"]` must not contain key `error`
- **`F-7`** (`sequence`, 6 steps, evidence=`original_run`): Concurrent writer edit during open review survives finalize and queues a readable conflict copy
  - *Steps:* `create_document` -> `start_session` -> `update_document` -> `finalize_session` -> `get_document` -> `get_document`
  - *Must not happen:* step 6: `["body","current_markdown"]` != `"Quiet draft"`
  - *Must not happen:* step 6: `["body","source"]` != `"conflict-copy"`
  - *Must not happen:* step 5: parent `["body"]` must not contain key `error`
- **`F-8`** (`sequence`, 4 steps, evidence=`original_run`): Repeated finalization on an already finalized session returns 409 without producing a second brief
  - *Steps:* `create_document` -> `start_session` -> `finalize_session` -> `finalize_session`
  - *Must not happen:* step 4: parent `["body"]` must not contain key `brief`
- **`F-9`** (`validate_terminal_endpoint`, `exact_json`, evidence=`contract_derived`, when `client==terminal`): Terminal client transport rejects external remote endpoints and redirects before sending credentials
  - *Expected:* `{"accepted":[false,false,false]}`
  - *Must not happen:* Sending bearer token to a non-loopback host or following HTTP redirects
- **`F-10`** (`validate_web_origin`, `exact_json`, evidence=`contract_derived`, when `client==web`): Web client origin guard rejects cross-origin remote review requests
  - *Expected:* `{"accepted":[false,false]}`
  - *Must not happen:* Accepting cross-origin mutations from non-loopback browser origins
