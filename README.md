# BSK Real Estate

A responsive, multi-page premium real estate website with dedicated property pages, an interactive Sara AI assistant, filterable listings, and inquiry forms saved to SQLite.

## Run locally

```powershell
node server.js
```

Open `http://127.0.0.1:4173`.

## Inquiry storage

Submitted inquiries are stored in `bsk.sqlite`, created automatically on first launch. The public website exposes only the submission endpoint; use a protected admin tool or CRM integration to manage leads in deployment.
