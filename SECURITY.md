# Security Policy

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately via **GitHub Security Advisories** on this repository (`https://github.com/youssefmanssouri/InsightDesk/security/advisories/new`). Do not post exploit details or credentials in public issues.

## Security Controls

- **Bounded CSV Uploads:** Uploads are restricted to `.csv` files and streamed with a strict 25 MiB byte ceiling (`MAX_UPLOAD_SIZE_BYTES`) enforced before buffering the full body.
- **Grounded AI Context:** Optional Gemini API requests receive only pre-computed aggregate KPIs and summaries—never raw CSV transaction rows.
- **CORS Restrictions:** Cross-origin requests are restricted to explicit `CORS_ORIGINS` (defaulting to local Vite origins `http://localhost:5173` and `http://127.0.0.1:5173`) with `allow_credentials=False`.
- **Error Hygiene:** Unexpected file/parsing failures are logged server-side without returning internal filesystem paths or stack traces to API callers.
