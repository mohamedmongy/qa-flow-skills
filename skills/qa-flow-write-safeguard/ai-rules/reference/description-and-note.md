# QA Flow — Description, Note and Labels (shared)

This is the single authoritative copy of how an assistant handles an artifact's **description**, **note** and **labels** while negotiating it. It is referenced by `negotiation/api.md`, `negotiation/query.md`, `negotiation/flow.md`, and `negotiation/test-group.md`.

---

## Two different fields

| | Description | Note |
|---|---|---|
| **What** | What the artifact is *for* — one sentence | The user's checklist for its *results* |
| **Read by** | People scanning lists, and assistants reading `list_*` results (only the **first line**, ≤160 chars, is listed) | The person reading a run result — shown with every run of the artifact, alone or inside a flow / test group, and in the Reports tab, the HTML / PDF / CSV / Excel exports and the CI report channels |
| **Who writes it** | The assistant **drafts** one; the user keeps, edits, or skips it | **Only the user.** Never draft or invent a note |
| **Limit** | 1000 chars | 2000 chars |
| **Carried by** | APIs, queries, flows, test groups (and assets, prerequisite templates, environments) | APIs, queries, flows, test groups |

Both are optional. An update that leaves either out keeps the stored value; `""` clears it.

---

## During negotiation — folded into the name question

The description and note are **not** extra questions. They ride along in the message that settles the name (the flow and test-group rules already propose a description there):

```
I suggest naming this API `get_user_info` (available).
Description: "Fetches the signed-in subscriber's profile (name, email, card state)".
(1) keep both  (2) change the name  (3) change the description  (4) no description
Optional: a note — a checklist you'll see with every run result (e.g. "- status is ACTIVE").
```

**Drafting the description:**

- One sentence, in plain words, saying what the artifact does or returns — not how (no endpoint paths or SQL restated).
- The **first line must stand alone**: it is all a `list_*` result shows.
- Derive it from what the user said and the source (the cURL's method + resource, the query's purpose, the flow's goal, the group's contents). If the purpose is genuinely unclear, draft nothing and ask for one in the same question.
- The user's answer wins verbatim. "No description" is a valid answer — never re-ask.

**The note:** mention it **once**, in that same message, as optional. Record exactly what the user writes. If they don't give one, there is no note — never fill one in from the assertions or scenarios.

---

## Labels

A **label** is the user's own word for *finding* an artifact — `purchase`, `esim`, `login`. Flows, APIs, queries and test groups each carry a list of them; the dashboard's list pages and the `list_*` tools filter by them.

- **A label is not a test-case tag.** A test case's `tags` (`smoke`, `negative`, …) decide which generated test classes run it. Labels never select what runs and never go into a test case. Never call a label a tag, and never put labels in the "Tags and priority" question of the API rule.
- **Only the user chooses labels.** Like the note, never invent them. Mention them **once**, in the same name message, as optional (default: none) — one more line under the note line:

  ```
  Optional: labels — your own words for finding this later (e.g. purchase, esim).
  ```

- **Labels come from one managed list.** An artifact can only carry a label that is in the project's labels list (the dashboard's **Labels** page). A write that names a label outside the list is refused with `label 'x' is not in the labels list — create it first`, and nothing is saved.
- **A new label is the user's decision.** When the user names a label that is not in the list — a listing you already hold does not show it, or the write was refused — ask **once**, in one message, whether to create it, and offer the closest existing label so a spelling is reused. On a yes, call `manage_labels(action='create', name=…)` and then make the write. Never create a label the user did not ask for, and never drop the label silently to get the write through.
- **Suggest only from what you already hold.** If a listing you already fetched shows labels, offer the closest ones so the user reuses a spelling. Never make an extra tool call before the negotiation is finished just to look labels up.
- **Managing the list** — `manage_labels(action='list')` is a read. `create`, `rename` and `delete` are writes under `safeguard.md` Rule 6: a rename shows on every artifact carrying the label at once, and a delete removes it from all of them.
- **One spelling.** Labels are stored trimmed and lowercase (`Purchase` → `purchase`). A label is at most 30 characters and holds no comma; there is no limit on how many an artifact carries.
- **Updates keep them.** An update that leaves `labels` out keeps the stored ones; `[]` clears them.
- **Finding by label:** `list_flows` / `list_api_definitions` / `list_queries` / `list_test_groups` take `labels=[…]` and return only the artifacts carrying any of them. That is a read; it needs no negotiation.

---

## In the plan and the build

- The Step 3 summary lists **Description**, **Note** and **Labels** (or "none") next to the name.
- The build passes them to the create / update tool:
  - `create_or_update_api(..., description=…, note=…)`
  - `save_query(..., description=…, note=…)` for any kind; `update_query(query_name, kind='meta', description=…, note=…)` changes only these two on an existing query
  - `create_flow` / `update_flow(..., description=…, note=…)`
  - `create_test_group(..., description=…, note=…)`; on `update_test_group` they are fields of the group object
  - an asset: `manage_asset(filename, 'set_description', description=…)`
- Labels go the same way: `labels=[…]` on `create_or_update_api`, `save_query`, `update_query(query_name, kind='meta', labels=[…])`, `create_flow` / `update_flow` and `create_test_group`; on `update_test_group` they are `metadata.labels` of the group object.
- Leave a field out when the user gave none — sending `""` (or `[]` for labels) on an update clears what is stored.
