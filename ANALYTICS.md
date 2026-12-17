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
3. Commit and deploy. `index.html` will automatically load `https://gc.zgo.at/count.js` and report standard UV/PV plus custom funnel events under `event/<event_name>/...`.

## Optional Alternatives

- **Cloudflare Web Analytics** (free, 0-cookie pageviews): paste your beacon token into `cfBeaconToken`.
- **Custom endpoint** (e.g., Cloudflare Worker / webhook): paste your HTTPS endpoint into `beaconEndpoint` to receive compact JSON payloads via `navigator.sendBeacon`.

## Instrumented Funnel Events

All events automatically include sanitized `src`, `ref`, `utm_source`, and `utm_campaign` query parameters (strictly validated against `/^[A-Za-z0-9_-]{1,60}$/`):

| Event | Trigger | Key Fields |
|---|---|---|
| `page_view` | Initial page load | `viewport` (`mobile` \| `desktop`) |
| `sample_jump_click` | Clicking hero or topbar jump link to `#sample-report` | `location` |
| `sample_section_view` | Scrolling `#sample-report` into view (fires once) | — |
| `sample_car_select` | Clicking a car tab or `Expand all 3 cars` | `car` (`2018_crv` \| `2019_rav4` \| `2021_cx5` \| `expand_all`) |
| `sample_nhtsa_link_click` | Clicking any NHTSA verification link in the sample | `car`, `link_type` |
| `suv_table_filter` | Changing Model or Year dropdown in the free SUV table | `model`, `year`, `matches` |
| `suv_table_row_expand` | Expanding/collapsing a row in the free SUV table | `model`, `year`, `expanded` |
| `faq_toggle` | Opening/closing an FAQ `<details>` item | `question`, `open` |
| `cta_checkout_click` | Clicking any `$19` CTA button/link | `location` (`hero` \| `sample` \| `offer` \| `sticky_mobile`), `mode` (`checkout` \| `email_fallback`) |
| `email_fallback_open` | Opening `#email-panel` when `CHECKOUT_URL` is blank | `location` |
| `email_template_copy` | Clicking `Copy email template` | — |
| `email_draft_click` | Clicking `Open email draft` | — |

## Local Verification Debug Mode

Append `?debug_analytics=1` (e.g. `?src=s1&ref=yt_short1&debug_analytics=1`) to log every event to `console.info` and inspect the in-memory array `window.__stanAnalyticsEvents`.
