# Markpad Worker

This Cloudflare Worker provides a simple API to fetch web pages, extract the main article using Readability, convert it to Markdown, and return both the Markdown and extraction metadata. It's used by the Markpad project to retrieve remote content in Markdown form with frontmatter-ready metadata.

Contents
- What it provides
- Endpoints
- Example usage
- Integration with github.com/markpad/markpad
- Deployment
- Secrets & security
- Development

```mermaid
sequenceDiagram
  participant U as User / Markpad
  participant W as Cloudflare Worker
  participant F as Remote Site (HTML)
  participant R as Readability
  participant T as Turndown
  participant KV as Workers KV (RATE_LIMIT)
  participant GH as GitHub Repo (optional)

  U->>W: POST /clip { url }
  alt rate limit allowed
    W->>KV: check/increment rate counter
    KV-->>W: allowed
    W->>F: fetch HTML
    F-->>W: HTML response
    W->>R: parse & extract article
    R-->>W: article HTML + metadata
    W->>T: convert HTML -> Markdown
    T-->>W: markdown
    W-->>U: { markdown, metadata }
    opt commit to repo
      W->>GH: push file (markdown + frontmatter)
      GH-->>W: commit result
    end
  else rate limit exceeded
    W-->>U: 429 rate limit error
  end
```

## What it provides

- `POST /clip` — Accepts a JSON body with a `url` and returns JSON with the article converted to Markdown plus metadata.
- `GET /health` — Simple healthcheck returning `{ "status": "ok" }`.

The worker enforces CORS and rate-limiting. Allowed origins are `https://markpad.cc` and `https://www.markpad.cc` (and local origins during development).

## Endpoints

- POST /clip
  - Request body (JSON):

```json
{ "url": "https://example.com/article" }
```

  - Successful response (200 JSON):

```json
{
  "markdown": "# Title\n\nArticle content...",
  "metadata": {
    "title": "Article title",
    "author": "Author name or null",
    "excerpt": "Short excerpt or null",
    "siteName": "Site name or null",
    "source": "https://example.com/article",
    "clippedAt": "2026-03-19T...Z"
  }
}
```

- GET /health
  - Returns JSON `{ "status": "ok" }` for monitoring.

## Example usage (curl)

Replace `<WORKER_URL>` with your worker's URL (see Deployment section):

```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/article"}' \
  https://<WORKER_URL>/clip | jq -r '.markdown'
```

To produce a Markdown file with YAML frontmatter using the returned JSON (bash + jq), do the request and then build a file using the returned fields. Example (pseudocode):

1. Request the worker: `POST /clip` with JSON `{ "url": "https://example.com/article" }`.
2. Read `markdown` and `metadata` from the JSON response.
3. Create a file whose frontmatter uses values from `metadata` and whose body is `markdown`.

Example frontmatter structure to write:

```yaml
---
title: "TITLE"
author: "AUTHOR"
excerpt: "EXCERPT"
source: "SOURCE_URL"
clippedAt: "2026-03-19T...Z"
---

<MARKDOWN BODY>
```

## Integration with `github.com/markpad/markpad`

The Markpad project can call this worker's `/clip` endpoint to fetch content, then write the returned Markdown + metadata into a file (with frontmatter) and commit it into the repository. Typical flow:

1. Markpad requests the worker with `POST /clip` and a `url`.
2. Worker returns `{ markdown, metadata }`.
3. Markpad creates a Markdown file where the YAML frontmatter uses `metadata`, and the body is `markdown`.

Because the worker returns structured metadata, Markpad can populate frontmatter fields like `title`, `author`, `excerpt`, `source`, and `clippedAt` automatically.

## Deployment

This repo includes a GitHub Action workflow at `.github/workflows/deploy.yml` that runs on pushes to `main` and invokes `pnpm run deploy` (which runs `wrangler deploy`).

Secrets required in the GitHub repository (`Settings → Secrets and variables → Actions`):

- `CF_API_TOKEN` — Cloudflare API token with permission to edit Workers (and KV if needed).
- `CF_ACCOUNT_ID` — Cloudflare Account ID (the hex string visible in your Cloudflare dashboard URL).

Local deploy:

```bash
pnpm install
pnpm run deploy   # runs `wrangler deploy` (wrangler credentials must be configured locally)
```

Finding the worker URL

- If you don't map a custom domain, Cloudflare exposes the worker at a `workers.dev` subdomain with this pattern:

```
https://<script-name>.<account-subdomain>.workers.dev
```

The Action logs from the deploy workflow or the Cloudflare Dashboard → Workers → your script will show the exact `workers.dev` URL after publishing.

The URL remains stable across deploys as long as the worker `name` in `wrangler.jsonc` stays the same.

## Secrets & security

- Do NOT commit `CF_API_TOKEN` or other credentials into the repo. Use GitHub Secrets instead.
- If you accidentally committed tokens (for example into `.env`), revoke the token immediately in Cloudflare and create a new one.

## Development notes

- Allowed origins (CORS) are defined in `src/cors.ts` — by default `https://markpad.cc` and `https://www.markpad.cc` are allowed, with `localhost` allowed during development.
- Rate limiting is implemented using a KV namespace bound as `RATE_LIMIT` (see `wrangler.jsonc`). Adjust or remove as needed.

## Troubleshooting

- If deploy fails in CI: check the Actions logs for `wrangler deploy` output and verify `CF_API_TOKEN`/`CF_ACCOUNT_ID` secrets.
- If extraction fails for a specific page: try fetching the page locally to verify it's returning valid HTML; this worker only supports `text/html` responses.

## Contributing

Pull requests welcome. For changes to extraction logic, tests can be found under `src/*.test.ts` and run with `pnpm test`.

---
Generated and maintained by the Markpad team.

# Markclipper

A Cloudflare Worker that turns any web page into clean Markdown.

**Input:** URL  
**Output:** Markdown + structured metadata (frontmatter-ready)

Powered by:
- Readability (content extraction)
- Turndown (HTML → Markdown)

---

## Architecture

```mermaid
flowchart LR
  A[User / Markpad] -->|POST /clip| B[Cloudflare Worker]
  B --> C[Fetch remote HTML]
  C --> D[Readability<br/>Article extraction]
  D --> E[Turndown<br/>HTML → Markdown]
  B --> F[KV Rate Limit]
  B --> G[Optional GitHub Commit]
  B --> H["/health"]
```

---

## What it provides

- Extracts main article content from any webpage
- Converts HTML into clean Markdown
- Returns structured metadata for frontmatter
- Designed for programmatic content ingestion

---

## Endpoints

### POST /clip

Request body:

```json
{
  "url": "https://example.com/article",
  "extract_theme": false
}
```

> `extract_theme` is optional and reserved for future features.

Successful response:

```json
{
  "markdown": "# Title\n\nArticle content...",
  "metadata": {
    "title": "Article title",
    "author": "Author name or null",
    "excerpt": "Short excerpt or null",
    "siteName": "Site name or null",
    "source": "https://example.com/article",
    "clippedAt": "2026-03-19T...Z"
  }
}
```

---

### GET /health

Returns:

```json
{ "status": "ok" }
```

---

## Example

### Input

```
https://example.com/article
```

### Output (simplified)

```md
# Article Title

This is the extracted content...
```

```yaml
---
title: "Article Title"
author: "Author"
excerpt: "Short excerpt"
source: "https://example.com/article"
clippedAt: "2026-03-19T...Z"
---
```

---

## Example usage (curl)

```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/article"}' \
  https://<WORKER_URL>/clip | jq -r '.markdown'
```

---

## Integration with Markpad

Typical flow:

1. Markpad sends `POST /clip` with a URL
2. Worker returns `{ markdown, metadata }`
3. Markpad generates a Markdown file with YAML frontmatter

Example frontmatter structure:

```yaml
---
title: "TITLE"
author: "AUTHOR"
excerpt: "EXCERPT"
source: "SOURCE_URL"
clippedAt: "2026-03-19T...Z"
---

<MARKDOWN BODY>
```

---

## Deployment

### CI (GitHub Actions)

Runs on push to `main` using:

```bash
pnpm run deploy
```

### Required secrets

- `CF_API_TOKEN`
- `CF_ACCOUNT_ID`

### Local deploy

```bash
pnpm install
pnpm run deploy
```

---

## Worker URL

Pattern:

```
https://<script-name>.<account>.workers.dev
```

---

## Security

- Never commit API tokens
- Use GitHub Secrets
- Rotate tokens if exposed

---

## Development notes

- CORS configured in `src/cors.ts`
- Allowed origins:
  - https://markpad.cc
  - https://www.markpad.cc
  - localhost (dev)
- Rate limiting via KV (`RATE_LIMIT`)

---

## Troubleshooting

- Pages behind login may not work
- Heavy JS pages may fail extraction
- Only `text/html` responses are supported
- Check deploy logs if worker fails

---

## Contributing

PRs welcome.

Run tests:

```bash
pnpm test
```

---

Maintained by the Markpad team