# API

The current server implements public health endpoints only. The product route inventory is in [IDEA.md](https://github.com/webappsrust/casad/blob/main/IDEA.md#api-routes); those routes are not yet available unless listed below.

| Method | Route | Purpose |
|--------|-------|---------|
| `GET` | `/server/healthz` | Browser-facing health page with JSON and readable text negotiation |
| `GET` | `/api/v1/server/healthz` | Versioned health response |
| `GET` | `/api/v1/server/healthz.txt` | Flat, machine-oriented health values |
| `GET` | `/api/healthz` | Unversioned health alias |
| `GET` | `/api/healthz.txt` | Unversioned plain-text alias |

## Response formats

The frontend health route returns HTML by default, JSON for an explicit `Accept: application/json`, and human-readable text for `Accept: text/plain` or a recognized HTTP tool such as curl. The API routes return JSON by default, raw text for an explicit `Accept: text/plain` or a recognized HTTP tool, and raw text for `.txt` paths. An explicit supported `Accept` value takes priority over user-agent detection.

The JSON response is a bare health object. Its fields include project metadata, overall status, version/build/runtime values, cluster and feature state, component checks, and aggregate request statistics. The current build reports `status: unhealthy` and HTTP `503` because the database, cache, disk, and scheduler are not initialized.

For a healthy deployed instance, replace `YOUR_SERVER` with its public URL:

```bash
curl -q -LSsf https://YOUR_SERVER/server/healthz
curl -q -LSsf -H "Accept: application/json" https://YOUR_SERVER/api/v1/server/healthz
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz.txt
```

Authentication, error envelopes, OpenAPI, GraphQL, and the remaining public and administrative API routes are not implemented yet.
