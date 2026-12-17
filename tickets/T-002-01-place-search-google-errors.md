---
id: T-002-01
title: "Place search: log Google's status and reason, answer a useful 503, never the key"
type: backend
status: ready
risk: low
depends_on: [T-001-57, T-001-60]
files:
  - "src/server/google/places.ts"
  - "src/server/response/place-search.ts"
  - "src/server/response/google.ts"
  - "src/app/api/v1/plans/[planId]/place-searches/route.ts"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/place-searches"
requirements:
  - F-002-2
  - N-002-5
acceptance_criteria:
  - "AC-1: when Google's text search answers HTTP 403 with body error.status PERMISSION_DENIED and a details reason API_KEY_HTTP_REFERRER_BLOCKED, GET /api/v1/plans/{planId}/place-searches answers 503 with code upstream and a message containing 'places search failed', '403', 'PERMISSION_DENIED' and 'API_KEY_HTTP_REFERRER_BLOCKED'"
  - "AC-2: in the AC-1 case the server writes exactly one log line containing the call name, 403, PERMISSION_DENIED and API_KEY_HTTP_REFERRER_BLOCKED, and neither that line nor the response body contains the configured API key value or the participant's query text"
  - "AC-3: when the fetch to Google rejects before any HTTP answer, the route answers 503 upstream with a message containing 'network', and logs one line without the key"
  - "AC-4: when Google answers HTTP 400 or 500 with a body that is not JSON, the route answers 503 upstream with a message containing the HTTP status, and logs one line without the key"
  - "AC-5: when Place Details fails during PUT /api/v1/plans/{planId}/response, the route answers 503 upstream with the same message shape and log line as AC-1, and writes nothing"
  - "AC-6: a successful search still answers 200 with at most 5 results of google_place_id and name, and logs no Google failure line"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0001-stack.md"
  - "decisions/ADR-0003-api-v1-prefix.md"
---

Ships first and on its own (intent-002 constraint). Production place search answers 503 "places upstream failed" for every guest, so no response saves and no plan reaches its threshold.

Today `src/server/google/places.ts` POSTs to `places.googleapis.com/v1/places:searchText` with the `X-Goog-Api-Key` header and no Referer, reading `GOOGLE_MAPS_API_KEY` (fallback `GOOGLE_API_KEY`). Every failure collapses into a 503 and Google's error body is dropped, so production logs cannot say why. The likely cause is the Google Cloud key setup (an HTTP-referrer restriction, Places API (New) not enabled, billing, or a missing key on Vercel); that is the lead's to fix outside this ticket. This ticket makes the reason visible.

Changes: a `GoogleUpstreamError` carrying `call`, `httpStatus`, `googleStatus` and `reasons` (from `error.status` and `error.details[].reason`), and one `logGoogleFailure` used by search and details. The route keeps the CONTRACTS envelope (503 `upstream`) and puts the safe summary in `message`. Never log or return the key, a request header or the query. Venue search and routes may reuse the helper but are not required to (no AC).
