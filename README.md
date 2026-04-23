# Wedding invite

Static wedding invitation site (single HTML page). Netlify maps `/` to `wedding-invite_traditional.html` via `netlify.toml`.

## URL query parameters

| Parameter | Example | What it does |
|-----------|---------|----------------|
| **`type`** | `?type=uj` | **Name order & hero deity.** Case-insensitive. If the value is exactly `uj` (after trim), the site uses **Ujjwala & Jayant** everywhere titles and copy allow, sets `data-name-order="uj"` on `<html>`, and shows **Śrī Gaṇeśa** behind the names instead of the Jain Prateek Chihna. Any other value, or omitting `type`, keeps the default **Jayant & Ujjwala** and the Jain mark. |
| **`time`** | `?time=now` | **Hero countdown / fireworks target.** Case-insensitive. If the value is exactly `now`, the celebration target time becomes **current time + 10 seconds** (ISO string), so you can demo the countdown and fireworks without waiting for the real wedding date. Omit `time` to use the production target (wedding-day midnight IST in code: `2026-05-07T00:00:00+05:30`). |

Examples:

- `https://ujwallalove.netlify.app/`
- `https://ujwallalove.netlify.app/?type=uj`
- `https://ujwallalove.netlify.app/?time=now`
- `https://ujwallalove.netlify.app/?type=uj&time=now`

### Other (developer) parameter

- **`scratchTest`** — Optional card index (`0`–`5`) to force that scratch card’s event start into the past for UI testing. Omit in production.
