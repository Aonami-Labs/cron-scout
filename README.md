# Cron Scout

**Paste any cron expression. Understand it instantly.**

An [Aonami Labs](https://labs.aonamitech.com) open-source tool. Parses standard 5-field Unix cron expressions, produces a plain-English explanation, calculates the next 10 scheduled runs with timezone support, flags dangerous patterns, and lets you build expressions interactively.

```
0 9 * * 1-5  →  "Weekdays (Mon–Fri) at 9 AM"  →  next 10 runs  →  ✓ Weekdays only
```

---

## What it does

**1. Plain-English explanation**
Converts any valid cron expression to a human-readable description: "Every 5 minutes", "Weekdays (Mon–Fri) at 9 AM", "Monthly at midnight on the 1st", "Yearly schedule in Jan at midnight".

**2. Next 10 run times**
Computes the next 10 scheduled run times from now, respecting timezone. The next run is highlighted. Relative labels ("in 12h", "in 3d") make it easy to reason about cadence.

**3. Dangerous pattern detection**
Rule-based flags:
- `* * * * *` — fires every minute (highest possible frequency)
- `*/1 * * * *` — equivalent to every minute
- Very frequent schedules (≤5 minutes, all day)
- Month-end ambiguity (day 29+ doesn't exist in all months)
- Feb 29 combined with month 2 — fires at most once every 4 years
- Next run far in the future (>30 days)

**4. Field breakdown**
Shows each of the 5 fields with its raw value and a plain-English description: `Weekday  1-5  on weekdays (Mon–Fri) (0–7)`.

**5. Interactive builder**
Five input fields (Minute / Hour / Day / Month / Weekday) that compose a live expression. Supports the full cron syntax: `*`, `*/N` steps, ranges (`1-5`), lists (`0,12`). Click "Use this →" to load it into the analyzer.

**6. Timezone support**
15 common timezones + local browser time. Run times are displayed in the selected timezone.

**7. BYOK AI explanation**
With your own API key (Anthropic, OpenAI, Google, or Groq), get a plain-English analysis: what this schedule does in production, edge cases (DST, month-end, leap year), typical use cases, and whether the cadence is appropriate.

---

## The cron format supported

Standard 5-field Unix cron:

```
┌───── minute (0–59)
│ ┌──── hour (0–23)
│ │ ┌─── day of month (1–31)
│ │ │ ┌── month (1–12)
│ │ │ │ ┌─ day of week (0–7, 0=Sun, 7=Sun)
│ │ │ │ │
* * * * *
```

Supported value types:
| Syntax | Meaning | Example |
|---|---|---|
| `*` | Any value | `*` in hour = every hour |
| `*/N` | Step | `*/15` in minute = every 15 minutes |
| `N` | Exact value | `9` in hour = 9 AM |
| `N-M` | Range | `1-5` in weekday = Mon–Fri |
| `N,M,O` | List | `0,12` in hour = midnight and noon |
| `N-M/S` | Ranged step | `8-17/2` in hour = every 2 hours 8 AM–5 PM |

Note: extended vixie-cron fields (`L`, `W`, `#`) and 6-field expressions with seconds are not supported.

---

## How to use

```bash
open cron-scout.html
# or
python3 -m http.server 8903  # http://localhost:8903/cron-scout.html
```

Paste a cron expression in the input field. Results appear immediately. Or pick one of the common patterns from the sidebar.

---

## Implementation notes

**Parser:** Pure JavaScript, no dependencies. Parses each of the 5 fields into a structured representation (`any`, `step`, `range`, `list`).

**Next-run calculator:** Iterates minute-by-minute from now, checking each minute against all 5 fields. Handles Sunday=0 or Sunday=7 (both accepted). Covers up to 1 year of minutes (530k iterations, ~50ms worst case) to handle monthly/annual schedules.

**Timezone:** Uses `Intl.DateTimeFormat` for IANA timezone-aware date component extraction. Falls back to local time.

---

## License

MIT © Aonami Labs. See [LICENSE](LICENSE).
