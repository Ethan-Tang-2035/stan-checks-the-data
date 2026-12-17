# 0-Cookie Funnel Analytics Setup (`index.html`)

`index.html` includes a strictly **0-cookie** analytics layer (never reads or writes `document.cookie`, `localStorage`, or `sessionStorage`). By default, all provider keys in `ANALYTICS_CONFIG` are empty so zero external analytics requests are sent until you enable a provider.

## Recommended 2-Minute Setup: GoatCounter (Free, 0-Cookie, UV/PV + Funnel Events)

1. Sign up at [goatcounter.com](https://www.goatcounter.com/) and create a site (e.g., `stanchecks.goatcounter.com`).
2. Open `index.html` and set `goatcounterCode` at the top of `<head>`:
   ```js
   const ANALYTICS_CONFIG = {
     goatcounterCode: "stanchecks",
     cfBeaconToken: "",
     beaconEndpoint: ""
   };
   ```
3. Commit and deploy. `index.html` will automatically load `https://gc.zgo.at/count.js` and report standard pageviews plus custom funnel events under `event/<event_name>/...`.

## Optional Alternatives

- **Cloudflare Web Analytics** (free, 0-cookie pageviews): paste your beacon token into `cfBeaconToken`.
- **Custom endpoint** (e.g., Cloudflare Worker / webhook): paste your HTTPS endpoint into `beaconEndpoint` to receive compact JSON payloads via `navigator.sendBeacon`.

## Attribution Query Parameters & Hash Ordering

All events automatically include sanitized `src`, `ref`, `utm_source`, `utm_medium`, `utm_campaign`, and `utm_content` parameters parsed from `location.search` (strictly validated against `/^[A-Za-z0-9_-]{1,60}$/`).

**Important URL formatting rule:** Query parameters **must precede** any anchor hash (such as `#sample-report`), because browsers treat everything after `#` as `location.hash` rather than `location.search`:

- Correct: `https://example.com/?src=yt_long1&utm_source=youtube#sample-report`
- Incorrect (ignored by `location.search`): `https://example.com/#sample-report?src=yt_long1`

## Per-Visit First-Click Deduplication (Important Measurement Boundary)

Primary checklist actions (`copy_seller_questions` and `print_checklist`) use **in-memory boolean flags only** (no cookies, no `localStorage`, no `sessionStorage`) so each action fires **at most once per page visit** (`first_click_this_visit: true`). Repeated clicks during the same visit still copy the template or open the print dialog normally without inflating event counts.

Because this layer stores zero persistent identifiers, **per-visit first-click counts measure per-visit tool usage only and do NOT claim "unique buyers" or cross-visit unique users.**

## Instrumented Events

| Event | Trigger | Key Fields |
|---|---|---|
| `page_view` | Initial page load | `viewport` (`mobile` \| `desktop`) |
| `copy_seller_questions` | First click per page visit on any `Copy seller questions` button | `first_click_this_visit: true`, `location` (`hero` \| `post_sample` \| `sticky_mobile`), `copied` (`true` \| `false`) |
| `print_checklist` | First click per page visit on any `Print 1-page checklist` / `Print` button | `first_click_this_visit: true`, `location` (`hero` \| `post_sample` \| `sticky_mobile`) |
| `sample_jump_click` | Clicking topbar or hero jump link to `#sample-report` | `location` (`topbar` \| `hero_card`) |
| `sample_section_view` | Scrolling `#sample-report` into view (fires once per visit) | — |
| `sample_car_select` | Clicking a car tab or `Expand all 3 cars` | `car` (`2018_crv` \| `2019_rav4` \| `2021_cx5` \| `expand_all`) |
| `sample_nhtsa_link_click` | Clicking any NHTSA verification or PDF link in the sample | `car`, `link_type` (`vehicle_page` \| `vin_recalls` \| `api_complaints` \| `api_recalls` \| `api_recalls_gas` \| `api_recalls_hybrid` \| `recall_pdf` \| `tsb_pdf`) |
| `youtube_channel_click` | Clicking `@StanChecksTheData` YouTube link | `location` (`post_sample` \| `footer`) |
| `suv_table_filter` | Changing Model or Year dropdown in the compact SUV table | `model`, `year`, `matches` |
| `suv_table_row_expand` | Expanding/collapsing a row in the compact SUV table | `model`, `year`, `expanded` |
| `faq_toggle` | Opening/closing an FAQ `<details>` item | `question`, `open` |

## Local Verification Debug Mode

Append `?debug_analytics=1` before any hash (e.g. `?src=yt_test&utm_source=youtube&debug_analytics=1#sample-report`) to log every event to `console.info` and inspect the in-memory array `window.__stanAnalyticsEvents`.
