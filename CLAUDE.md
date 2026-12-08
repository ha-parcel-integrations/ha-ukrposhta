# Working in this repository

Home Assistant custom integration for **Ukrposhta** parcel tracking.
Distributed via HACS; not part of HA core. One carrier in the
[ha-parcel-integrations](https://github.com/ha-parcel-integrations) suite,
**generated from ha-carrier-template** — everything outside *Carrier-specific
notes* is suite-wide; when in doubt check the template or a sibling repo.
No DTO layer.

API mechanics — endpoints, parameters, status vocabularies — live in the
private `carrier-research/ukrposhta/api/` and are **never** copied here.

## Shared conventions — fetch when relevant

Suite-wide rules live in
[`.github/CONVENTIONS.md`](https://github.com/ha-parcel-integrations/.github/blob/main/CONVENTIONS.md)
and are **not** repeated here. Don't fetch it every session — fetch it **before**
you act in one of these areas:

| Before you … | Fetch `CONVENTIONS.md` § |
|---|---|
| touch entities, sensors, config/options flow, coordinator, diagnostics, translations | *Home Assistant developer docs* (its table points on to the canonical HA page — don't rely on memory) |
| add/rename a parcel field, a `ParcelStatus`, or a bus event; change the sort/first-refresh; touch unmapped-status logging | *Parcel contract* — exact key set, units, sort, events + suppression; `test_parcels.py::test_normalize_publishes_exactly_the_canonical_keys` guards the key set |
| change which optional field this carrier populates vs. always returns `None` | Update `const.py`'s `CAPABILITIES` in the same commit — it feeds the comparison table on the docs site, so a field that starts (or stops) coming back non-null and isn't reflected there is a wrong claim on the website, not just a stale comment. If this carrier has more than one backend (a country-specific transport, not just a config option) with genuinely different field support, `CAPABILITIES` should be a `CAPABILITIES_BY_VARIANT` dict instead — one frozenset per backend, so a field only some backends populate doesn't get silently intersected away or overclaimed for the rest. A field you could not verify (no real parcel yet) goes in `PENDING_CAPABILITIES` instead of being left out — the site then says "awaiting data" rather than claiming the API never exposes it; move it into `CAPABILITIES` once confirmed |
| ship anything while below 1.0.0 (unconfirmed data) | *Pre-1.0 releases* — one-shot WARNINGs for every guessed shape/code |
| consider "fixing" a lint/pattern the skill flags (poll interval, inline client, sync requests) | *Deliberate skill divergences* — likely intentional, don't re-flag |
| commit, bump, tag, release, or write release notes; add a feature without a test | *Workflow / Commits / Versioning / Testing* |

**Suite-wide tripwires, kept inline on purpose:**
- **First refresh in `__init__.py`, before `async_forward_entry_setups`** — from
  a forwarded platform HA can't catch `ConfigEntryNotReady` and half-sets-up the
  entry. Runtime-only; tests don't catch a regression.
- **Setup stale-entity sweep is scoped to `domain == "sensor"` and skips
  `non_parcel_unique_ids`** — else it deletes the refresh button / the
  summary+diagnostic sensors. Add a new non-parcel sensor's unique_id to the set.
- **Per-parcel sensors are removed by the summary sensor** via
  `entity_registry.async_remove` (self-removal races and leaves ghosts).
- **The pickup-point summaries are a pair.** A carrier that can deliver to a
  pickup point or locker exposes both `en_route_to_pickup_point` and
  `awaiting_pickup`, even before a real parcel has shown the status or flag
  (they read 0 until then; record it in `PENDING_*`). A carrier without pickup
  points exposes neither and keeps `pickup` constantly False.
  See *Parcel contract* in `CONVENTIONS.md`. Say "pickup point", not
  "ServicePoint"/"parcel shop"/"locker", for the generic concept; the
  example carrier demonstrates both canonical sensors.

## Carrier-specific notes

- **A refused request raises `UkrposhtaRejectedError`;** the
  coordinator logs one `WARNING` per run of failures (no values, no barcode)
  and raises `UpdateFailed`. It never starts a reauth flow or falls back to
  another surface. Like a 429, this fails the whole poll: entities go
  unavailable until the next successful poll rather than serving stale data
  for a failure that affects every code. The per-code payload cache is kept
  and used again once fetching recovers.
- **One paced request per code**, sequential with `REQUEST_PACING_SECONDS`
  between them. A 429 or a refusal stops the batch and fails the poll, as
  described above. 429 backoff is the shared one.
- **`raw` is the full record** — the event list exactly as the carrier sent
  it, untrimmed. Privacy lives in `diagnostics.py`, whose `TO_REDACT` covers
  every person-, office- and date-bearing key plus `raw` and `history`
  wholesale. No log line or warning carries a payload value other than the
  numeric event code of an unmapped status. Every unrecognised code is
  reported once per HA run, including one buried further back in the history,
  which only affects that history entry's status.
- **Status comes from the final event, else the newest mappable one.** An
  unmapped final event falls back through the earlier events and warns once
  per code, even when that rescues it (the numeric event code and the status reported instead; no event name or
  other free text); only with nothing mappable does it report `unknown`. Once a `31200` or a `Return: `
  labelled event appears, that event and every later one is `returning`,
  including the delivered codes the return leg reuses. A returning parcel keeps
  being polled until its closing `41000` scan (see the return-leg note).
- **Fields that are `None` on purpose:** `pickup_point` (pending in
  `PENDING_CAPABILITIES`), `sender`, `receiver`, `planned_from`, `planned_to`,
  `weight`, `dimensions`. Because there is no ETA, the calendar and
  `next_delivery` stay empty. **A parcel can now reach the hot tier**: `29500`
  maps to `out_for_delivery`, and the hot-tier rule treats a parcel with no
  `planned_from` at all as hot, so one out for delivery polls every 15 minutes
  until it lands.
- **The international vocabulary is live-confirmed (2026-10-17).** A sweep of
  nine real parcels, domestic and cross-border, added the offices of exchange,
  the air-transport consignment codes, the customs pair (presented then
  released) and `29500 Item out for physical delivery` — the first real
  `out_for_delivery` evidence this carrier has produced. Customs steps map to
  `in_transit`, matching the rest of the suite: a parcel in customs is moving.
  `24300 Held at inward office of exchange` is deliberately left unmapped — it
  reads as a hold but sat mid-way through an otherwise normal customs run, so
  it falls back to the previous mappable scan and keeps reporting.
- **Event dates carry no UTC offset and are published as `Europe/Kyiv`
  (`CARRIER_TIMEZONE` in `const.py`).** That zone is an assumption: no payload
  can prove the wall-clock zone. If a parcel shows a consistent offset (for
  example three hours) between the carrier's own times and the published
  `timestamp` / `delivered_at`, that constant is the line to change. A value
  that already carries an offset keeps it; an unparseable date is dropped
  from `history` with one warning.
- **`indexOrder` restarts at every location; use wire order.** `step` is the
  monotonic counter, but the history is kept in the order received and never
  re-sorted. `indexOrder` counts per postal index and resumes when a parcel
  revisits an office, so it is never a sequence to sort on.
- **The tracking language follows Home Assistant's** (#13): `lang=uk` on a
  Ukrainian instance, `lang=en` otherwise; no option. Codes are identical in
  both; only the text changes. The return-leg label differs per language
  (`Return: ` / `Повернення. `) and `RETURN_LABEL_PREFIXES` holds both, so a
  leg without its `31200` scan is still caught. Nothing else reads free text.
- **The return leg is live-confirmed.** A refusal (`31200`) is followed by
  forward codes whose `eventName` carries a `Return: ` prefix, ending in
  `41000 Return: Delivered to Sender`. Every event of the leg stays
  `returning`, but when the final event is that `41000` the parcel is back at
  the sender: `delivered` is true and `delivered_at` is that scan's date, so
  it leaves the active list and is no longer polled. A parcel still on its way
  back is `returning` with `delivered` false. Tests assert both end to end.
- **Pickup.** `pickup` is a bool: true once any event mapped to
  `at_pickup_point` (`21400`/`21700`), and it stays true after collection or a
  return. The carrier sends no structured destination field, so a parcel only
  becomes `pickup` on arrival. `en_route_to_pickup_point` counts every parcel
  that reached `21700` and then moved on (`29500` out for delivery,
  `31100`/`31300`/`31400` problem, or an in-transit scan), which can include a
  doorstep delivery after a branch scan, since `21700` is ambiguous (see the
  divergence note below).
- **Contract divergence: `pickup` can be true for a doorstep delivery.**
  Contract says `pickup` describes the route; here `21700` is followed by
  `41000 Delivered to Recipient` on one real parcel and by a recipient refusal
  at the same branch on another, so the code cannot tell a counter collection
  from a doorstep delivery and `pickup` follows the status mapping.
- **`pickup_point` stays pending on purpose.** The events name only a postal
  index and an office label for every scan, never a point, so it is `None`
  even when `pickup` is true.
- The `value` field has always been `null` so far; its meaning is unknown and
  it is redacted in diagnostics like every other wire key.
- **Unexpected event shapes** warn once per kind, structure only. No tracking-code format regex.
- No inbox discovery, enumeration or bulk lookup; the one hub holds
  user-entered codes only.

## Options and reloads

For code-based carriers, the options flow starts with exactly `Parcels` and
`Settings` — or, where the carrier supports outgoing parcels, `Incoming
parcels` / `Outgoing parcels` / `Settings` (see the next section).
`Parcels` is one editable multi-code list; `Settings` is
a flat form — some carriers use one sectioned form
(`data_entry_flow.section`) instead; both are generator variants, not carrier
decisions. Changes apply without a restart. Two models, **do not mix them**:
- **Account-less carriers** (the default, and the `--auth byo-key` build) apply
  changes live: an update listener calls `async_request_refresh()`, so
  added/removed parcel sensors appear immediately (this is also the resume
  path after polling has fully suspended — see "Dynamic polling" below).
- **Account-based carriers** call `async_schedule_reload` on submit and register
  **no** update listener. Combining a listener with a reload-on-update flow is
  deprecated, an error in HA 2026.12+.

## Auth models

This repo is the keyless build: the config flow asks for nothing but the
tracking codes themselves, there is no credential to store, and there is no
reauth flow. The template's other two builds (`--auth byo-key`, which adds a
user-supplied API key, and `--auth credentials`, which replaces user-entered
codes with an account feed) do not apply here — see `ha-carrier-template` if
you ever need them.

## Incoming and outgoing parcels

**Add outgoing support whenever the carrier lets a consumer send a parcel** —
a C2C shipment, a locker drop-off, a marketplace or returns label. It is not
an optional extra to bolt on later: without it a parcel the user sent counts
towards `incoming_active` and sits on their dashboard next to the ones they
are waiting for. A carrier that genuinely has no consumer-sending surface is
exempt — say so in *Carrier-specific notes* so the gap reads as a decision.

Where the direction comes from has exactly two answers, and which one applies
follows from the carrier, not from taste:

- **Account-based** — the account feed distinguishes them, so derive it and
  never ask the user. A shipment matching neither side logs a one-shot
  warning and defaults to incoming rather than disappearing from every list.
  References: `ha-ppl-cz` (one call, split on a field), `ha-dhl-nl` (a
  separate "sent" endpoint).
- **Account-less** — the payload cannot reveal it (the user's own parcel and
  a stranger's look alike, and there is no account identity to compare a
  party against), so the **user declares it per parcel**: two menu entries in
  the options flow, each the same multi-code list, plus a `direction` field on
  `track_parcel`. Store it as `CONF_DIRECTION` on the `CONF_PARCELS` dicts,
  defaulting to incoming, so entries written before the option existed need no
  migration. Re-filing a code under the other direction moves it instead of
  erroring — that is the correction path. Reference: `ha-packeta`.
  **Never infer direction from free-text event wording**: a handover sentence
  that happens to name the drop-off point is not a structured field, says
  nothing before handover, and silently ties the split to one locale.

Above that split the shape is identical either way, and is suite-wide:
`coordinator.outgoing` / `coordinator.delivered_outgoing` alongside `data` /
`delivered`; `outgoing_parcels` + `outgoing_delivered_parcels` summary
sensors (their unique_ids belong in `non_parcel_unique_ids`); per-parcel
sensors spawned for **both** directions; the
`<domain>_outgoing_parcel_status_changed` / `_outgoing_parcel_delivered`
event pair, with **no** `registered` and no delivery-time event for outgoing;
`awaiting_pickup`, `next_delivery` and the calendar staying incoming-only;
and both new lists in `diagnostics.py`. The aggregator needs no change — it
buckets on the sensor suffix and the event prefix. Also set
`directions: incoming+outgoing` for the carrier in the docs site's
`data/carriers.yml`.

## Tracking-code validation

In code-based carriers (account-based sources have no code entry),
`valid_tracking_code` in `config_flow.py` accepts every non-empty code — no
format regex. This is a suite-wide convention, not a per-carrier TODO: real
tracking-number formats vary too much across carriers, and are often not
fully confirmed even for this one, to gate on a guessed shape. A too-strict
regex risks rejecting a genuinely valid code; an actually-bad code just comes
back "not found" on the next poll, which is a far cheaper failure mode. Do
not add one back in, even once the format is confirmed.

## Dynamic polling

There is no user-facing polling interval — this is a deliberate suite-wide
choice, not a gap. `coordinator.py`'s `_hottest_tier_minutes` /
`_next_update_interval` recompute `update_interval` at the end of every
refresh. The reference carrier in `ha-carrier-template` (its `coordinator.py`)
is the canonical implementation every carrier mirrors; the design rationale (quiet window, tiers, stagger,
backoff, delivered-skip) is spelled out below.

- **Quiet window:** no polling 00:00–06:00 local time, except two daily
  anchors (~00:00 and ~06:00) for overnight / end-of-day catch-up.
- **Tiers while polling:** *hot* (15 min) when a tracked, not-yet-delivered
  parcel is `out_for_delivery` within an hour of its `planned_from` (or has no
  `planned_from` at all); *mid* (45 min) for anything else still in flight —
  `problem`/`returning` included, deliberately not hot. Account-based carriers
  never fully stop even with nothing hot or in transit: the mid-tier poll is
  also how a new shipment gets discovered.
- **Full stop (account-less carriers only):** `update_interval = None` when
  nothing is tracked or every tracked parcel is delivered. Resumes the moment
  a parcel is added back, via the options-flow refresh above.
- **Stagger:** a small, stable per-install offset (hash of the config entry
  id) is added to every computed interval so installs don't all hit an anchor
  or tier boundary at the same second.
- **429 backoff:** a 429 anywhere in a poll raises `UpdateFailed` with
  `retry_after` — the carrier's own `Retry-After` header if present, otherwise
  an exponential backoff tracked per-coordinator. `api.py`'s
  `…ApiError.status_code` / `.retry_after` carry this from the HTTP layer.
- **Delivered codes are skipped from the fetch (account-less carriers only):**
  once a tracking code's payload comes back `delivered`, `coordinator.py`
  excludes it from the next cycle's fetch — its payload can never change
  again. `self._delivered_codes` (keyed on the tracking code, not the barcode)
  is rebuilt from each cycle's results and intersected with the tracked set on
  untrack. The code stays in the options list, keeps its sensor and its
  cached payload, and still shows under the retention window — it just costs
  no more requests. `coordinator.delivered_codes` surfaces the count in
  diagnostics. Account-based carriers have nothing to skip here — one account
  call already returns everything, so they either have no `delivered_codes` or
  it is always empty.

A carrier that genuinely throttles or soft-bans traffic harder than the 429
backoff handles is a documented, local divergence from this in that one
repo's own `CLAUDE.md` — not a generator flag.

## Module layout

| File | Carrier-specific? |
|---|---|
| `api.py` (HTTP client, error types; `account/` and `tracking/` packages instead when a repo has two sources) | **yes** |
| `const.py` (domain, URLs, `ParcelStatus`, option keys) | partly (URLs) |
| `parcels.py` (status map, `normalize_parcel`, history, sort, filters — pure, no I/O) | partly (the status map, `normalize_parcel`) |
| `coordinator.py` (fetch, cache, event firing) | mostly not |
| `config_flow.py` | partly (code validation; key/credential validation on `--auth byo-key`/`credentials`) |
| `sensor.py` / `button.py` / `calendar.py` / `device_trigger.py` | no |
| `device.py` (shared device-info helper) | no |
| `diagnostics.py` | partly (`TO_REDACT`) |
| `services.py` (`track_parcel` / `untrack_parcel`, account-less only) | no |

`parcels.py` is deliberately free of I/O and HA objects so the per-carrier part
stays unit-testable without Home Assistant. Config: `ConfigEntry.runtime_data`
(typed, no `hass.data`), `PARALLEL_UPDATES = 0`, coordinator takes
`config_entry=entry`. `aiohttp.ClientError` is caught **per parcel** in the gather
loop (one bad parcel doesn't fail the poll) but **not** around the whole update
(the coordinator wraps that). Entities: `has_entity_name` + `translation_key`,
`icons.json`, translated units, `_attr_attribution`, `_unrecorded_attributes` on
anything with a parcel list or `raw`. Over-redact diagnostics — they get pasted
into public issues.

## Running tests

```
python -m pytest tests/ --cov=custom_components.ukrposhta
```

Coverage must stay **above 95%** (silver `test-coverage` rule). Run before
committing. A code change updates the README + this file + `docs/` in the same
commit; the API reference lives in your own private research notes, never in
this repo.
