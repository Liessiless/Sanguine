# Changelog

## 0.7.0 — 2026-12-31

- Opt-in robots.txt respect: `--respect-robots` on fetch/query/eval
  CLI modes, `respect_robots: true` on MCP tools. Fetches
  `/robots.txt`, applies `User-agent: sanguine` and `*` groups,
  longest Allow/Disallow prefix wins (`*` wildcard, `$` anchor),
  unreachable/missing robots.txt allows. Blocked URLs are refused
  with a clear message, never fetched.
- Version/user-agent now `0.7.0` / `sanguine/0.7`. Tests 7/7.
- Still roadmap: charset decoding, disk cache, rate limiting.

## 0.6.0 — 2026-12-31

JS-lite — first JavaScript execution, native Blood subset interpreter
(no FFI engine vendored yet; QuickJS-class via Blood FFI is the
future full-JS route):

- CLI: `sanguine eval [--json] <url|about:blank> "<script>"` runs the
  page's inline scripts, then evaluates the script; text mode prints
  console output + result, `--json` prints
  `{result, console, title, error}`.
- `--js` on fetch and query modes runs inline `<script>` blocks
  (document order, shared globals, external/module scripts skipped)
  before Markdown/query extraction, so script-mutated title/text is
  what gets extracted.
- MCP: new `eval(url, script)` tool (six tools total); `js: true`
  argument on `fetch`/`links`/`outline`/`meta`/`query`.
- Language subset: `let`/`const`/`var`, assignment and compound
  assignment, `if`/`else`, `while`, `for`, `return`/`break`/
  `continue`, arithmetic/comparison/logical/ternary expressions,
  template strings, `console.log`, `Math` basics,
  `String`/`Number`/`Boolean`, string methods, `document.title`
  read/write, `document.URL`, `querySelector(sel).textContent`
  read/write (full DOM-lite selector syntax for mutation),
  `querySelectorAll(sel).length`, element `tagName`/`id`/`className`.
  Caps: 100 KB script, 5000 statements, 1000 loop iterations.
  Unknown identifiers/functions error instead of guessing.
- Not supported: functions/closures, objects/arrays, classes,
  async/promises, fetch/XHR, timers, events, external scripts,
  modules, `innerHTML`.
- `--version`, MCP serverInfo and package version now `0.6.0`;
  user-agent `sanguine/0.6`. Tests 6/6.

Still not done (roadmap): charset decoding, disk cache, rate
limiting, robots.txt respect, pseudo-classes/sibling combinators,
full JS engine via FFI (1.0).

## 0.5.0 — 2026-12-31

CSS-lite visibility — extraction matches what humans see:

- Hidden subtrees are excluded from Markdown rendering, `--json`,
  outline, links, DOM-lite `query`, and every MCP tool. A hidden
  ancestor hides its descendants, including text a visible ancestor
  would otherwise capture in a query match.
- Recognised hiding: the `hidden` attribute, `aria-hidden="true"`,
  `<input type="hidden">`, `<template>`, inline
  `display:none`/`visibility:hidden` (case/space-insensitive,
  `!important` tolerated), and simple `<style>` rules whose selector
  is a single tag, `.class` or `#id` declaring `display`/`visibility`
  (any value, so elements can be shown again).
- Cascade subset per property: `hidden` attribute < stylesheet rule
  (specificity `#id` > `.class` > tag, later rule wins ties) < inline
  style < stylesheet `!important` < inline `!important`.
- Opt out with `--include-hidden` (fetch and query modes) or the MCP
  `include_hidden: true` argument. Script/style/noscript/svg/template
  contents stay out of the Markdown either way; inside query, script/
  style text is captured only by a direct match on that element, not
  by a visible ancestor.
- Not guessed: descendant/compound/pseudo selectors in `<style>`,
  `@media` and other `@`-rules, external stylesheets (never fetched),
  CSS variables, animations. First 2000 simple declarations per page.
- `--version`, MCP serverInfo and package version now `0.5.0`;
  user-agent `sanguine/0.5`.

Still not done (roadmap): charset decoding, disk cache, rate limiting,
robots.txt respect, pseudo-classes/sibling combinators, JS engine (1.0).

## 0.4.0 — 2026-12-31

DOM-lite + CSS selectors:

- Element-stack HTML parser: every open element knows its ancestors,
  so matching is decided at the open tag; matched elements capture
  their own + descendants' text (whitespace-collapsed, capped at
  2000 bytes per match, max 500 matches). Script/style/noscript/svg/
  template contents are not parsed as elements; implied closes
  (`<li>a<li>b`, `<p>a<p>b`) and void elements handled.
- Selectors: `tag`, `#id`, `.class`, `tag.class`, `*`, `[attr]`,
  `[attr=value]` (quotes optional), descendant (`div p`), child
  (`div > p`), comma lists (`h1, h2`). Pseudo-classes and sibling
  combinators (`+`, `~`) are unsupported and match nothing.
- CLI: `sanguine query [--json] <url> "<selector>"` and
  `sanguine --query "<selector>" [--json] <url>`. JSON matches carry
  tag, id, class, text, and resolved href/src/alt when present.
- MCP: new `query(url, selector)` tool; serverInfo now
  `sanguine 0.4.0`.
- Attribute extraction generalised to any attribute name with a
  whitespace boundary (so `data-href` no longer matches `href`);
  non-ASCII text/attribute values handled without trapping.

Still not done (roadmap): charset decoding, disk cache, rate limiting,
robots.txt respect, CSS-lite visibility (0.5), JS engine (1.0).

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
robots.txt respect, CSS-lite (0.5), JS engine (1.0).

## 0.2.0

Native MCP server (`fetch`/`links`/`outline`), demo GIF, rename to Sanguine.

## 0.1.0

Fetch + HTML tokenizer + Markdown rendering.
