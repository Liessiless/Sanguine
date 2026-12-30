# Changelog

## 0.3.0 — 2026-12-30

Roadmap robustness + agent-interface items:

- `--json` output mode: one JSON object per page (`url`, `title`,
  `description`, `og_title`, `og_description`, `og_image`,
  `html_bytes`, `links`, `outline`, `markdown`).
- Batch URLs: `sanguine url1 url2 ...`; with `--json`, emits a JSON array.
- Meta/OpenGraph extraction (`description`, `og:*`).
- `<base href>` support; `./` and `../` relative-URL normalisation.
- MCP: new `meta(url)` tool; serverInfo now `sanguine 0.3.0`.
- `--version` / `--help`.

Still not done (roadmap): charset decoding, disk cache, rate limiting,
robots.txt respect, DOM-lite (0.4), CSS-lite (0.5), JS engine (1.0).

## 0.2.0

Native MCP server (`fetch`/`links`/`outline`), demo GIF, rename to Sanguine.

## 0.1.0

Fetch + HTML tokenizer + Markdown rendering.
