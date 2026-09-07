# Booksy → Google Calendar mirror — implementation brief

Handoff spec for a coding agent. Written in English for precision; the requester works in
Spanish and either language is fine in replies.

---

## 1. Goal

Mirror Booksy appointments into a **dedicated Google Calendar**, so they appear in Notion
Calendar alongside personal events.

**Notion Calendar requires no code.** It is a frontend over Google/Microsoft accounts and
cannot subscribe to arbitrary ICS URLs itself. Once the Google account holds the data,
Notion Calendar shows it. Every line of code in this project targets Google Calendar.

```
Booksy ──(source adapter)──> canonical Appointment[] ──(writer)──> Google Calendar "Booksy"
                                                                            │
                                                                    Notion Calendar (free)
```

## 2. Non-goals

- **Two-way sync.** Booksy is the system of record. Nothing written in Google Calendar ever
  flows back. Do not build it, do not design for it.
- **Writing to the user's primary calendar.** Ever.
- **Booking, modifying, or cancelling appointments in Booksy.**
- **Real-time.** Minutes of latency are acceptable; seconds are not required.

## 3. Context: what is known and what is not

**Verified:**
- Booksy *imports* external calendars (`.ics` file upload, ≤5000 events, ≤12 MB). Wrong
  direction for this project — ignore it.
- Booksy has no documented native two-way Google Calendar sync.
- Booksy's Public API exists but is partner-gated: OAuth2 credentials require direct
  outreach to Booksy, no self-serve signup. Treat as unavailable.
- Booksy has no native Zapier app.

**UNKNOWN — blocking for adapter choice, not for the rest of the build:**
- Whether this account's Booksy Biz exposes an **iCal subscription URL** for its calendar.
- The exact shape of Booksy's booking/cancellation **confirmation emails**.

The requester will answer both. Build sections 4–7 now; they are adapter-independent.

## 4. Architecture

Three layers. Only layer 1 depends on the unknown.

1. **Source adapter** — fetches from Booksy, returns `Appointment[]` plus a `complete` flag
   (see §6). One module per strategy, one interface.
2. **Canonical model** — normalized, timezone-explicit, stable-identified.
3. **Google Calendar writer** — idempotent upsert + reconciliation. Adapter-agnostic.

Keep the boundary strict: the writer must never know which adapter produced the data.

## 5. Canonical model

```python
@dataclass(frozen=True)
class Appointment:
    uid: str            # stable Booksy-side identifier — see §5.1. REQUIRED.
    start: datetime     # timezone-aware, always
    end: datetime       # timezone-aware; if duration unknown, start + DEFAULT_DURATION
    service: str        # e.g. "Corte + barba"
    client_name: str | None
    location: str | None
    notes: str | None
    status: Literal["confirmed", "cancelled"]
    source: Literal["ics", "email", "manual_ics"]
    raw: dict           # untouched source payload, for debugging
```

### 5.1 The `uid` rule

`uid` is the backbone of idempotency. Precedence:

1. Booksy's own appointment/event ID if the source provides one (ICS `UID`, an ID in the
   email body or link).
2. Otherwise a deterministic composite: `sha1(f"{start.isoformat()}|{service}|{client_name}")`.

Never use a random UUID, a row number, or ingestion time. A `uid` that changes between runs
produces duplicate calendar events — the single most common failure mode of this kind of
sync, and the thing this design exists to prevent.

## 6. Source adapters

Interface:

```python
class SourceAdapter(Protocol):
    def fetch(self, window: DateWindow) -> FetchResult: ...

@dataclass
class FetchResult:
    appointments: list[Appointment]
    complete: bool   # True = this is a full snapshot of the window.
                     # False = incremental/partial; reconciliation MUST be skipped (§7.4).
```

`complete` is load-bearing. Deleting calendar events based on a partial snapshot would wipe
valid appointments.

### 6.1 Adapter A — `ics_feed` (preferred; build first)

If Booksy exposes a subscription URL: fetch it, parse with `icalendar`, map `VEVENT` →
`Appointment`, `complete=True`.

- Honor `VEVENT.STATUS == CANCELLED` → `status="cancelled"`.
- Do not trust the feed's timezone handling blindly; normalize everything to the configured
  business timezone and assert tz-awareness.
- Expect stale data: external ICS feeds are polled by the publisher's schedule, and the
  requester has been told latency may be hours. Do not paper over this — log the feed's
  `LAST-MODIFIED` / `DTSTAMP` so staleness is visible.

### 6.2 Adapter B — `email` (fallback; build against fixtures only)

Booksy emails on booking and cancellation. Parse those into appointments.

- **Build strictly against fixture files** in `tests/fixtures/emails/*.eml` supplied by the
  requester. Do not connect to a live mailbox until the parser passes on fixtures.
- Ingestion: IMAP read-only against a dedicated label/folder, or a webhook from an email
  parsing service. Prefer IMAP — fewer moving parts, no third-party retention.
- `complete=False` always. Emails are an event stream, not a snapshot.
- Cancellation emails must map to `status="cancelled"` and carry a `uid` that matches the
  original booking email's. If they cannot be correlated, **fail loudly** — do not guess.
- This parser will break when Booksy changes its email template. Make the failure obvious
  (non-zero exit, clear message naming the unmatched pattern), never silent.

### 6.3 Adapter C — `manual_ics`

Reads a `.ics` file exported by hand from Booksy. Reuses Adapter A's parser with a file
source instead of HTTP. `complete=True`. Cheap to build once A exists; useful as an escape
hatch and for testing.

## 7. Google Calendar writer

### 7.1 Dedicated calendar

On first run, create a calendar named `Booksy` (configurable) and store its ID in state.
Never write to `primary`. This makes the entire integration reversible: deleting that one
calendar is a complete uninstall.

### 7.2 Auth

OAuth2 installed-app flow. Scope: `https://www.googleapis.com/auth/calendar`. Token cached
to a gitignored path. Credentials come from env/config, never committed.

### 7.3 Deterministic event IDs

```python
event_id = "bk" + hashlib.sha1(appointment.uid.encode()).hexdigest()
```

Google Calendar accepts client-specified IDs restricted to base32hex characters (`a`–`v`,
`0`–`9`), length 5–1024. A sha1 hex digest plus the `bk` prefix satisfies this.

Upsert: `PATCH` the event; on 404, `INSERT`. This makes the whole sync naturally idempotent
and safe to re-run at any time.

### 7.4 Reconciliation (this is what kills ghost events)

After upserting, **only when `FetchResult.complete is True`**:

1. List all events in the mirror calendar within the sync window.
2. Any event whose ID is not in the current snapshot's ID set → delete it.
3. Log every deletion with the event summary and time.

When `complete is False`, skip this entirely and handle removals only via explicit
`status="cancelled"` records.

Cancelled appointments: delete the event (default) or prefix its summary with `CANCELADO —`
(configurable). Default to deletion; the calendar is a mirror, not an audit log.

### 7.5 Sync window

`now - 7 days` to `now + 90 days`, both configurable. Events outside the window are never
read, written, or deleted. This bounds blast radius and API cost.

### 7.6 Event shape

- Summary: `{service} — {client_name}` (omit the dash segment when the client is unknown).
- Description: notes + `Booksy uid: {uid}` + a source link if available.
- Extended properties (private): `booksy_uid`, `source`, `synced_at`. Useful for debugging
  and for recovering from an ID-scheme change later.
- Do not set attendees. Do not send invitations. Set `reminders.useDefault = False` unless
  the requester asks otherwise — this calendar should not generate its own notifications on
  top of Booksy's.

## 8. CLI

```
booksy-sync run     [--adapter ics|email|manual_ics] [--dry-run] [--window-days N]
booksy-sync auth                       # Google OAuth flow
booksy-sync doctor                     # validate config, token, calendar, adapter reachability
booksy-sync diff                       # show what run would change; never writes
```

**`--dry-run` is the default.** Writing requires an explicit `--commit` (or
`--no-dry-run`). A first run that silently mutates a calendar is unacceptable.

## 9. Configuration

Single `config.toml` + env vars for secrets. Required keys:

| Key | Meaning |
|---|---|
| `timezone` | Business timezone, IANA name. No implicit local time anywhere. |
| `adapter` | Active source adapter |
| `calendar_name` | Mirror calendar name (default `Booksy`) |
| `window_days_past` / `window_days_future` | Sync window (defaults 7 / 90) |
| `default_duration_minutes` | Fallback when the source omits an end time |
| `cancelled_behavior` | `delete` (default) or `mark` |

Secrets (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, ICS URL, IMAP credentials) come from
environment only. Ship a `.env.example`. Add real secret paths and the token cache to
`.gitignore` before the first commit.

## 10. Tests

Non-negotiable, since this writes to a live calendar:

- Parser tests per adapter against committed fixtures (`.ics` files, `.eml` files).
- `uid` stability: parsing the same fixture twice yields identical `uid`s.
- Idempotency: running the writer twice against the same snapshot produces zero changes on
  the second pass (assert against a faked Google client).
- Reconciliation: an event present in the calendar but absent from a `complete=True`
  snapshot is deleted; the same case with `complete=False` is **not** deleted.
- Timezone: an appointment near a DST boundary lands at the correct wall-clock time.
- Window: events outside the window are untouched in both directions.

Use a fake/in-memory Google Calendar client for all writer tests. No test may hit the real
API.

## 11. Scheduling

Once `run --commit` is stable, schedule it. Preference order:
1. `launchd` (macOS) or `systemd` timer — runs where the credentials live.
2. GitHub Actions on a cron, if the requester accepts storing the refresh token as a repo
   secret. Flag the tradeoff; do not decide it unilaterally.

Cadence: every 15 minutes for the `email` adapter, hourly for `ics_feed` (the upstream feed
will not be fresher than that anyway).

## 12. Final step (no code)

In Notion Calendar: connect the same Google account and enable the `Booksy` calendar in the
sidebar. That is the entire Notion side of this project.

## 13. Guardrails

- **Do not scrape Booksy's web app or reverse-engineer its private mobile API.** Brittle and
  against its terms. If neither adapter A nor B is viable, say so and stop — do not route
  around this.
- Do not write to any calendar other than the dedicated mirror.
- Do not invent appointment data to fill gaps. An unparseable input is an error, not a
  default value.
- Do not commit tokens, ICS URLs, IMAP credentials, or real `.eml` fixtures containing
  client names — anonymize fixtures before committing them.
- Client names are personal data. Keep them out of logs at default verbosity.

## 14. Definition of done

- `booksy-sync doctor` passes.
- `booksy-sync run --commit` twice in a row: first run creates events, second run reports
  zero changes.
- An appointment cancelled in Booksy disappears from the mirror calendar on the next run.
- The mirror calendar is visible in Notion Calendar.
- Tests in §10 pass.
- `README.md` documents setup, the chosen adapter, known latency, and how to uninstall
  (delete the calendar, revoke the token).

## 15. Questions to ask the requester — do not guess

1. Does Booksy Biz show an iCal/subscription URL under Calendar settings? (Decides A vs B.)
2. If not: attach 3 anonymized `.eml` samples — one booking, one cancellation, one
   reschedule.
3. Business timezone, and does the calendar ever cross timezones?
4. Should client names appear in the calendar, or only the service? (Privacy: this calendar
   may be visible on shared screens.)
5. Do reschedules in Booksy keep the same appointment ID, or create a new one?

Question 5 in particular changes the reconciliation logic. Ask before implementing it.
