# QA Flow API Negotiation Rule

## Scope
These rules apply to **any AI assistant** whenever a user requests the creation or update of an **API definition** using the QA Flow MCP tools (`create_or_update_api`).

---

## Core Principle — Negotiate Before You Build

**Never call `create_or_update_api` as the first response to a user request.**

**The source comes first, then the name check, then the name question.** An API definition is built from a concrete request — the cURL (or an existing API to base it on). If the user's message doesn't include one, the FIRST response asks for it (Step 1a, zero tool calls). As soon as the source is in hand, detect the intended API name and run the name-availability check — `list_api_definitions(names_only=True)`, plus a targeted `get_api_definition(candidate)` to confirm a name the listing does not show (see Step 1c and `reference/name-availability.md`) — then ask the Step 2 name question with that result. **Those two calls for the candidate name are one check.** No other tool call is permitted before negotiation begins — not `health_check`, not `get_api_definition` on anything other than the candidate name, nor any other read-only tool. "Gathering context first" beyond this single check is the forbidden pattern itself; deeper context gathering happens after the name is settled.

Always go through the negotiation steps below in order.

---

## Step 1 — Get the Source, Then Check Name Availability (Before the Name Question)

### 1a — Ask for the source (only if missing)

If the request does not already contain a cURL, a pointer to an existing API to base the new one on, or an equivalent spec (e.g. a Postman/Swagger item), the first response is — with **zero tool calls**:

> *"Do you have a cURL for this API (paste it), or should I base it on an existing API definition?"*

**Skip this question entirely when the source is already in the request** — never re-ask for what was provided.

### 1b — Detect the candidate name

**Detect the candidate name from the source.** If the user provided a name, use it. Otherwise derive a `snake_case` candidate from the cURL — the HTTP method plus the meaningful trailing path segment(s) of the endpoint, following the *Naming Conventions* below (e.g. `GET .../auth/csrf` → `get_csrf_token`, `POST .../blacklist/bulk-upload` → `blacklist_bulk_upload`).

### 1c — Check availability

Call `list_api_definitions(names_only=True)` — this single read-only check is the only tool use allowed before the name question — and compare the candidate against the existing names.

> ⚠️ **A listing proves a name is TAKEN, never that it is FREE.** Results are size-capped, and an artifact trimmed away reads exactly like one that does not exist. So when the candidate does **not** appear, confirm it with `get_api_definition(candidate)` — a 404 is the only reliable evidence the name is free, and a 200 is a collision. That targeted lookup is **part of this same permitted check**, not extra context-gathering. Full rule: `ai-rules/reference/name-availability.md`.

Then:

   - **Name is free** → the Step 2 name question proposes it as the recommended option, stated as available, alongside a free-text alternative. If differently named APIs already hit the **same method + endpoint** (a near-collision), say so in the same question and include "reuse `<existing>` as-is" among the options so the user can avoid creating a duplicate.

   - **Name already exists** → a collision **always** resolves to creating a new API under a **new name** — never overwrite or update the existing one as a fallback (updating an existing API is a separate, explicit user request). The Step 2 name question then tells the user it exists (show its method + endpoint) and offers **2–3 alternative names** derived from the *Naming Conventions* below — a versioned suffix (`csrf` → `csrf_v2`), a more specific action or resource word (`login` → `login_with_otp`), or a service/scope prefix matching sibling APIs — plus a free-text option. Example:

     ```
     An API named `get_csrf_token` already exists (GET {{env.BASE_URL}}/.../auth/csrf). This new API needs a different name. Should I
     (1) name it `get_csrf_token_v2`  (2) `get_member_csrf_token`  (3) type another name
     ```

If the user answers the name question with a free-text name of their own, re-check it the same way — listing **plus** the targeted `get_api_definition` lookup — before moving on. Only a **unique, user-confirmed** name settles the name question.

### After the Name Is Settled — Gather Deeper Context

With the name confirmed, use the `list_api_definitions` result — and `get_api_definition` on any similar API — to inform the remaining questions, never to skip them:

- What naming patterns are in use (e.g. `get_csrf_token`, `csrf_v2`, `csrf_mcp_v2`)?
- If a similar API exists, inspect its headers, test cases, and structure.

**Turn the context into pickable options, not prose.** When a similar API exists, seed the remaining questions with its values as concrete options the user can pick with one tap/keystroke instead of typing — e.g. offer its endpoint as *"same as `csrf`"* vs *"different (paste cURL)"*, mirror its test-case set as a suggested scenario list, and propose its tags/priority as the recommended choice. Put the recommended option first. This never replaces asking a question; it only makes answering it faster.

---

## Step 2 — Ask One Question at a Time (Sequential, Strictly)

Based on the user's cURL and the server context, identify only the gaps that are actually ambiguous — then ask about them **one at a time**, in strict order. 

**Critical rules:**
- **Never bundle multiple questions into a single message — ever.**
- **Never skip a question because a similar API exists or because you think you already have enough context.** A similar API is reference material only, not a substitute for the user's input.
- **Never present a full summary or proposed plan until all four questions have been answered.** Do not jump to Step 3 early.
- **After each answer, ask only the next question — nothing else.**
- **If the user's answer only addresses one question (e.g. just gives a name), do not infer the rest. Ask the next question.**

Ask in this exact order, one message per question:

1. **Name** (with a drafted description) — What should this API be called? Ask it with the Step 1 availability result already in hand: if the detected candidate is **free**, present it as the recommended one-tap option alongside a free-text alternative — e.g. `(1) get_csrf_token (recommended, available)  (2) type your own`; if it **collides**, present the Step 1 alternatives instead. Never claim a name is available without the Step 1 check, and never proceed with a name that already exists. In the **same message**, propose a one-sentence **description** you drafted from the cURL and the user's words, and mention the optional **note** (the user's own checklist, shown with every run result) and the optional **labels** (the user's own words for finding the API later — they belong to the API, are not test-case tags, and are never asked in the *Tags and priority* question) — per `ai-rules/reference/description-and-note.md`. Wait for the answer before continuing.
2. **Test cases** — Ask in plain English: *"What scenarios should this API cover? e.g. successful export, invalid GUID, missing token — describe them however you like."* Wait for the answer. Derive status codes and overrides from the answer. Do not invent scenarios.
3. **Assertions** — *"Do you have specific assertions to validate in the response (e.g. a body field, a message)?"* Wait for the answer. Do not skip this and do not add assertions speculatively.
4. **Tags and priority** — *"Should test cases be tagged (e.g. smoke, positive, negative) and given a priority (high, medium, low)?"* Wait for the answer.

Only when the user's scenarios describe **many variants of the same request** (e.g. "sign up 50 users from our spreadsheet", "one call per account in this table") add, as its own message: **"Should this case run once per row of a dataset (data-driven)? (1) no · (2) an Assets Manager file (CSV / XLSX / JSON) · (3) a saved database query · (4) inline rows"** — then group source, `on_row_failure`, and any `limit`/`filter`/`types` into one follow-up, run `preview_dataset` once to show the columns, then `infer_dataset_mapping(kind="test_case", name=<api>, test_case=<case>, binding=…)` and confirm the proposed `column → destination.path` rows; they are saved as the binding's `mapping`. The case keeps its **literal** values — a mapped key takes the row's column, every other key sends the case's own value on every row, and ▶ Run (no data) sends them all. **Never write `{{data.<column>}}` into a test case.** See `ai-rules/reference/dataset-binding.md`. Do not offer a dataset for ordinary single-scenario cases. Running an existing case once per row **without** saving a binding ("run login for every row of this CSV") is not an API change — it is a data-driven `run_api`, governed by `ai-rules/safeguard.md` Rule 6.8.

Do not ask about things the user already provided in the cURL or that the server already answered.

Several Step 2 follow-ups are **small fixed choice sets** — the expected status of a negative case (400/401/403/…), tags, priority, and each static-value placement (env var vs literal). Present those as option menus per the selection format rule below (native picker where the client has one), seeding the options from the reference API's values when Step 1 found one. Only genuinely open questions (name, scenario descriptions, body assertions) stay free-text.

> **Selection format rule:** small fixed choice sets → an inline numbered menu on one line — `(1) a  (2) b  (3) c`. Long lists of existing items → a numbered table/list, one option per line with a short identifying detail; show at most **20** (tell the user more exist and to just name theirs); prefix rows with `- [ ]` when several can be picked. Full rule, examples, and native structured-UI guidance: read `ai-rules/reference/selection-format.md` before presenting your first list.

### ⚠️ Static Values → Env Vars (or Flow Inputs)

While deriving payload/params and headers from the cURL or the user's answers, **do not silently hardcode environment-specific, shared-config, or secret literals** (base URLs, hosts, client/tenant/status IDs, API keys, Bearer tokens). For each such value ask — one question, on its own — where it should live. The options, the recommendation per kind of value, variable naming, and secret handling are defined in **`ai-rules/negotiation/env-vars.md`** (§3 *Where a Value Lives*, §4 *Naming*, §5 *Secrets*) — apply them:

```
The cURL has `tenant: montymobile`. Should I (1) replace it with an env var `{{env.TENANT}}`, or (2) keep it literal in the test case?
```

Inside an API definition the form is `{{env.VAR_NAME}}` (env-vars.md §2). A variable the API references must exist — in the **Default** environment — before `create_or_update_api` runs, and a dashboard started before it was added must be restarted first (env-vars.md §6). Name every variable that still has to be created in the Step 3 summary.

---

## Step 3 — Present a Proposed Plan and Ask for Confirmation

Only after **all four questions above have been answered**, present the full summary:

- API name, method, and endpoint URL
- **Description**, **note** and **labels** — or "none" (`ai-rules/reference/description-and-note.md`)
- Each test case: identifier (`test_case`), description, expected status, assertions, payload/params overrides, tags, priority
- **Static values promoted** — for each config/secret literal from the cURL, state whether it became an env var (and which one, noting any that must still be created) or was intentionally kept literal

Then ask: **"Does this look right, or would you like to change anything before I build it?"**

Do not proceed until the user explicitly confirms. If the user requests any change (e.g. a different name), apply only that change and re-present the summary for confirmation. Do not build until confirmed.

---

## Step 4 — Build

Only after explicit user confirmation, call `create_or_update_api` with the agreed parameters — including `description` / `note` / `labels` when the user kept or gave one.

Follow the rules in `ai-rules/safeguard.md` during this step.

---

## Established Patterns — Apply These When Building

These patterns are derived from the existing APIs in this project. Match them when creating new ones.

### Naming Conventions
- Use `snake_case` for all API names: `get_csrf_token`, `login_with_otp`, `export_campaign_csv`
- Versioning suffix when a variant exists: `csrf_v2`, `csrf_mcp_v2`, `blacklist_bulk_upload_v2`
- Descriptive names that reflect the action: `get_`, `login_`, `export_`, `upload_`

### Environment Variable Placeholders
Base URLs, secondary-service hosts, and tokens follow `ai-rules/negotiation/env-vars.md` (§2 syntax, §3 placement): the main application's base URL is always `{{env.BASE_URL}}` (e.g. `{{env.BASE_URL}}/api-gateway/member/api/v1/auth/csrf`), a secondary service gets its own variable (e.g. `{{env.HTTP_BIN}}`), and an `Authorization` header is never hardcoded — flag it and offer `{{env.TOKEN}}` or a flow-extracted value.
- Asset references are not env vars: use `{{assets.<key>}}` (e.g. `{{assets.blacklistkey}}`) for file uploads

### Test Case Structure
Each test case supports the following fields — use only what's relevant:

The authoritative schema is the `qa-flow://schemas/test-case` MCP resource (`mcp_server/schemas.py`). The canonical fields are:

```json
{
  "test_case": "snake_case_identifier",
  "description": "what this case tests",
  "expected_status": 200,
  "expected_execution_time": 3.5,
  "payload": {},
  "params": {},
  "headers": {},
  "assertions": [],
  "context_export": {},
  "tags": [],
  "priority": "high",
  "dataset": {"source": "asset", "ref": "users.csv", "on_row_failure": "continue"}
}
```

- `test_case`: required, snake_case, unique within the API (e.g. `valid_csrf_token`, `invalid_tenant`, `valid_blacklist_bulk_upload`) — this **is** the identifier; there is no separate `name` field on a test case
- `description`: brief description of what the case validates
- `expected_status`: required HTTP status code integer (default `200` if omitted)
- `expected_execution_time`: default `3.5` — max seconds before the test is flagged slow
- `payload`: request body fields to override for this test case (empty `{}` if none); values support `{{env.VAR_NAME}}` and `{{auto.*}}`
- `params`: query string parameters to override for this test case
- `headers`: request headers for this test case (empty `{}` if none) — merged over the global headers, under any flow `header_import`
- `assertions`: list of response assertions (see below)
- `context_export`: response values exported for later flow steps. **At the test-case level this is a dict** (`{"var_name": "response.path.to.value"}`), unlike the flow-step `context_export`, which is a list
- `tags`: optional list of pytest markers — common ones: `smoke`, `regression`, `integration`, `negative`
- `priority`: optional, values: `critical`, `high`, `medium`, `low`
- `dataset`: optional — data-driven binding; the case runs once per row (asset file / saved query / inline rows) the binding's `mapping` (`[{"column", "destination": "payload"|"params"|"headers"|"assertions"|"expected_status"|"path_segments", "path"}]`) says which column replaces which **literal** of the case (for `assertions`, `path` is the assertion's `field` and only its expected `value` changes, at run time; `"expected_status"` always has `path: "expected_status"` and swaps the expected status code; `"path_segments"` with `path` = a 1-based segment position swaps that piece of the API path, e.g. `X` in `/api/X/get` is `"2"`); unmapped keys keep the case's value. Never write `{{data.<column>}}` into the case. Schema and rules: `ai-rules/reference/dataset-binding.md` (MCP resource `qa-flow://schemas/dataset`); preview with `preview_dataset`

> **Per-test-case `headers`.** A test case may carry a `headers` map (e.g. an `invalid_tenant` case with `{"tenant": "bad"}`); values support `{{env.*}}` and `{{context.*}}`. Request headers are built as: the global `headers` map in `user_data/global_data.py`, then the test case's `headers` (a case header beats a global one with the same name), then any flow-level `header_import`. A dataset `mapping` row with `destination: "headers"` feeds a column into one of these literals. A flow **step** still has no `headers` field — see `ai-rules/reference/build-workflow.md`. Credential headers (auth / CSRF / API key / session) are never hardcoded here: use `{{env.*}}` or a flow-extracted value.

### Assertions
Assertions validate response fields beyond the status code. Format:

```json
{
  "field": "status_code",
  "operator": "==",
  "value": 200
}
```

Supported operators: `==`, `!=`, `contains` (any other operator silently evaluates to a failed assertion — these three are the only ones the generated assertion check handles).

Common assertion `field` values (resolved by the generated test code):
- `status_code` — the HTTP status code
- `response.<field_path>` — a field in the JSON response body. The field **must** start with `response.` (e.g. `response.data.message`); the generator strips the `response.` prefix and walks the parsed body. A bare `body.<...>` path is **not** recognized.
- Any other bare name is looked up in the step/test context, not the response body

When to suggest assertions:
- Always include a `status_code` assertion when using the `assertions` array format
- Suggest body assertions when the user mentions validating a specific response field or message (e.g. `expected_message`) — express them as `response.<path>`
- Do not add assertions speculatively — only include them if the user has indicated what to validate

### Test Case Naming Conventions
Follow the patterns seen across existing APIs:
- Happy path: `default`, `valid_<action>`, e.g. `valid_csrf_token`, `valid_login`, `valid_blacklist_bulk_upload`
- Negative cases: `invalid_<what_is_wrong>`, e.g. `invalid_tenant`, `invalid_csrf_token`, `invalid_whatsapp_campaign_missing_phone`
- Specific scenarios: descriptive snake_case, e.g. `valid_whatsapp_campaign_contact`, `get_all_valid`

### Content Type
Set the API-level `content_type` to match the request (it is read from the API definition, not per test case):
- `application/json` — default for JSON APIs
- `multipart/form-data` — for file upload endpoints (e.g. bulk upload)
- `application/x-www-form-urlencoded`, `raw`, or `binary` — for the corresponding body styles (with `raw_content_type` when using `raw`/`binary`)

---

## What This Rule Is Not

- It is not a rigid questionnaire. Questions are derived from the specific request and server context — not a fixed checklist.
- It does not block quick edits where intent is already clear and confirmed.
- It does not apply when the user is asking for information only (e.g. "show me the API", "list all APIs").
