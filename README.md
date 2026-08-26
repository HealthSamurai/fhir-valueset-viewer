# FHIR ValueSet Viewer

A zero-dependency static page (GitHub Pages) for browsing FHIR ValueSet expansions from the
Health Samurai terminology server (`https://tx.health-samurai.io/fhir`).

**Live:** https://healthsamurai.github.io/fhir-valueset-viewer/

## What it does

Given a FHIR canonical ValueSet URI, the page calls

```
GET https://tx.health-samurai.io/fhir/ValueSet/$expand?url=<canonical>
```

and renders the expansion as an HTML table (code / display / system) with client-side filtering,
instead of raw JSON.

Accepted input formats:

- canonical URI — `http://hl7.org/fhir/ValueSet/vaccine-code`
- versioned canonical — `http://hl7.org/fhir/ValueSet/vaccine-code|4.0.1`
  (sent as `valueSetVersion`)
- a full `$expand` request URL — the `url` parameter is extracted from it

## Linking to a ValueSet

State lives in the URL hash, so you can build lists of deep links:

```
https://healthsamurai.github.io/fhir-valueset-viewer/#url=http://hl7.org/fhir/ValueSet/vaccine-code
```

Optional hash parameters:

| Param    | Meaning                                                        |
|----------|----------------------------------------------------------------|
| `url`    | Canonical ValueSet URI to expand (may include `\|version`)     |
| `server` | Alternative FHIR base URL (default `https://tx.health-samurai.io/fhir`) |

Example with a custom server:

```
#url=http://hl7.org/fhir/ValueSet/vaccine-code&server=https://tx.fhir.org/r4
```

## Development

Everything is in a single `index.html` — no build step. Open it in a browser
(or `python3 -m http.server`) to work on it. The terminology server sends
`Access-Control-Allow-Origin: *`, so it works from any origin including `file://`-served pages.

## Deployment

GitHub Pages serves the `main` branch root. Push to `main` and the page updates.
