# Roof Estimator

Serverless function that turns a street address into a priced roof replacement estimate. It measures the roof from Google's Solar API building model, converts the area to roofing squares, applies a waste buffer and a pricing matrix, and writes the total back to the lead's CRM record. It was built for a roofing contractor's GoHighLevel workflow and deploys as a single Vercel function.

**Stack:** Node.js 20 (ES modules, native `fetch`, zero runtime dependencies), Vercel Functions, Google Geocoding API, Google Solar API, GoHighLevel (LeadConnector) API v2.

Companion repo: [Roof-Estimate-Return-Webhook](https://github.com/johnnyguy9/Roof-Estimate-Return-Webhook) holds the customer-facing form and the callback store that shows the result on screen.

## How it works

```mermaid
sequenceDiagram
    participant F as Quote form
    participant G as GoHighLevel workflow
    participant E as Estimator function
    participant M as Google Geocoding
    participant S as Google Solar API
    F->>G: Lead submits name, email, address, roof type, stories
    G->>E: POST /api/roof with contact payload
    E->>E: Resolve contact id, address, stories, roof type
    E->>M: Geocode address
    M-->>E: Latitude and longitude
    E->>S: buildingInsights findClosest
    S-->>E: Roof segment areas in square meters
    E->>E: Area to squares, buffer, price lookup
    E->>G: PUT contact custom field with total estimate
    G->>G: Workflow continues with the estimate on the contact
```

### Measurement

1. The address is geocoded to coordinates.
2. `buildingInsights:findClosest` returns the nearest building's solar model. The function sums `areaMeters2` across every entry in `roofSegmentStats`, which is pitched surface area rather than building footprint.
3. Square meters are converted to square feet (x 10.7639) and then to roofing squares (100 sq ft each, rounded up).
4. A tiered buffer is added to the measured figure:

| Measured squares | Buffer |
| --- | --- |
| 15 or fewer | +4 |
| 16 to 25 | +8 |
| More than 25 | +7 |

If the payload already includes a square count, the Solar lookup is skipped and that number is used as is.

### Pricing

Price per square comes from a matrix keyed by roof type and story count (clamped to 1 through 3). Roof type input is normalized from free text into `asphalt`, `metal`, `tile`, `flat`, or `wood`, so "composition shingle", "TPO", and "cedar shake" all map correctly. Unrecognized roof types are priced as asphalt. The matrix lives at the top of the handler in `api/roof.js`.

```
total = round(buffered_squares x price_per_square[roof_type][stories])
```

### Write-back

The total is written to a monetary custom field on the contact through `PUT /contacts/{id}` on the LeadConnector API. The field key is configurable and the `contact.` prefix is stripped automatically, so the merge-field key can be pasted straight from GoHighLevel.

## Design decisions

- **Tolerant input parsing.** GoHighLevel sends different payload shapes depending on whether the trigger is a form, a workflow webhook, or custom data. Contact id, address, stories, squares, and roof type are each resolved from an ordered list of candidate fields, and a full address is assembled from parts when only street, city, state, and zip are present.
- **Always answer 200.** Handled failures return HTTP 200 with `ok` or `updated` set to false and a reason, so the calling workflow can branch on the response body instead of treating the step as a transport error.
- **Structured logs at each stage.** Geocoding status, segment count and area, and the pricing breakdown are logged so a wrong estimate can be traced from the Vercel log without reproducing the request. API keys are redacted from logged URLs.
- **No dependencies.** The function uses only the platform `fetch`, which keeps cold starts short and removes supply-chain surface.

## API

`POST /api/roof`

Request body (any of the accepted shapes; the minimal form is shown):

```json
{
  "contact_id": "abc123",
  "full_address": "123 Main St, Canyon Lake, TX 78133",
  "roof_type": "Metal",
  "stories": "2"
}
```

Success:

```json
{
  "ok": true,
  "updated": true,
  "contactId": "abc123",
  "total_estimate": 34000,
  "squares": 34,
  "roof_type": "metal",
  "stories": 2
}
```

Handled failure (still HTTP 200):

```json
{ "ok": true, "updated": false, "reason": "Solar measurement failed", "address": "..." }
```

## Configuration

Set these in the Vercel project. See `.env.example`.

| Variable | Purpose |
| --- | --- |
| `GOOGLE_MAPS_API_KEY` | Key with the Geocoding API and Solar API enabled |
| `GHL_PRIVATE_TOKEN` | GoHighLevel private integration token with contact write scope |
| `GHL_TOTAL_ESTIMATE_FIELD_KEY` | Key of the monetary custom field that receives the total |

## Run locally

```bash
npm i -g vercel
vercel dev
curl -X POST http://localhost:3000/api/roof \
  -H "Content-Type: application/json" \
  -d '{"contact_id":"test","full_address":"123 Main St, Canyon Lake, TX 78133","roof_type":"asphalt","stories":"1"}'
```

## Limitations

- Solar API coverage is strong in metro areas and thinner in rural ones. When no building model exists the function reports the failure so the lead can be measured manually.
- `findClosest` returns the nearest modeled building. On large lots with outbuildings it can select a detached structure.
- The estimate is a budgetary number for lead qualification. Final pricing still comes from an on-site inspection.

## Author

Built by [Jonathan Guy](https://github.com/johnnyguy9), founder of [PointWake](https://pointwake.com).
