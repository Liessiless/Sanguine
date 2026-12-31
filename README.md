# Sanguine 🩸🌐

**A headless browser for AI agents, written in [Blood](https://github.com/anomalyco/blood).**

Inspired by [Obscura](https://github.com/h4ckf0r0day/obscura) (the Rust headless
browser for agents), Sanguine asks: how far can Blood — the systems
language built for AI agents — go as a browser core?

> A Liessiless creation

![Sanguine demo — how to connect it to your AI](docs/demo.gif)

## What it does today (v0.7)

```sh
sanguine https://example.com/
```

- **Fetches** a URL with Blood's own `http` package (native TLS 1.3),
  following redirects, with a 20s timeout and 4 MB response cap.
  On proxy-only networks it falls back to `curl` for transport only —
  clearly labelled in the output — because Blood's client has no
  HTTP-proxy (CONNECT) support yet. Parsing/rendering is always Blood.
- **Parses** HTML with a hand-written tokenizer + DOM-lite element
  stack: title,
  headings, paragraphs, links, lists, images (alt + src), tables,
  blockquotes; strips scripts/styles/nav noise; decodes entities.
- **Renders** clean Markdown an agent (or human) can read directly,
  with a one-line telemetry header (status, HTML size, transport).
- **v0.3:** `--json` output (url, title, description, OpenGraph fields,
  links, outline, markdown), meta/OG extraction, batch URLs
  (`sanguine url1 url2`, `--json` emits a JSON array), `<base href>`
  support, and `./` / `../` relative-URL normalisation.
- **v0.4 DOM-lite:** CSS selector queries over a lightweight element
  stack (see below), in the CLI and as an MCP `query` tool.
- **v0.5 CSS-lite visibility:** hidden subtrees are excluded from the
  Markdown, outline, links and query results, so extraction matches
  what a human sees (see below). `--include-hidden` opts out.
- **v0.6 JS-lite:** a small JavaScript subset interpreter in native
  Blood — `eval`, inline `<script>` execution with `--js`, and an MCP
  `eval` tool (see below). First JS proof, not a full engine.
- **v0.7 robots.txt:** opt-in `--respect-robots` (CLI) /
  `respect_robots: true` (MCP) refuses paths disallowed for
  `User-agent: sanguine` or `*` (longest Allow/Disallow wins).

Output looks like:

```markdown
HTTP 200 · 1256 bytes of HTML · transport: Blood http (native TLS, unaudited)

# Example Domain

Source: https://example.com/

---

# Example Domain

This domain is for use in illustrative examples in documents...
[More information...](https://www.iana.org/domains/example)
```


## DOM-lite queries (v0.4)

Ask for specific elements instead of the whole page:

```sh
sanguine query https://en.wikipedia.org/wiki/Headless_browser "h1"
# 1 match(es) for "h1" — https://en.wikipedia.org/wiki/Headless_browser
# - <h1#firstHeading.firstHeading.mw-first-heading> Headless browser

sanguine query --json https://example.com/ "body > p"
# {"url":"https://example.com/","selector":"body > p","count":1,
#  "matches":[{"tag":"p","id":"","class":"","text":"This domain is ..."}]}

sanguine --query ".mw-parser-output p" https://en.wikipedia.org/wiki/Headless_browser
```

Supported selectors: `tag`, `#id`, `.class`, `tag.class`, `*`,
`[attr]`, `[attr=value]` (quotes optional), descendant (`div p`),
child (`div > p`), and comma lists (`h1, h2`). Each match reports
tag, id, class, text (own + descendants', whitespace-collapsed,
capped at 2000 bytes per match, max 500 matches), and resolved
`href`/`src`/`alt` when present. Pseudo-classes (`:first-child`,
`:hover`, ...) and sibling combinators (`+`, `~`) are **not**
supported — they match nothing rather than guessing.

## Visibility (v0.5 CSS-lite)

By default, hidden content is left out of every output (Markdown,
`--json`, outline, links, `query`, and the MCP tools). Recognised
hiding:

- the `hidden` attribute, `aria-hidden="true"`,
  `<input type="hidden">`, `<template>`
- inline `style="display:none"` / `style="visibility:hidden"`
  (case/space-insensitive, `!important` tolerated)
- simple `<style>` rules whose selector is a single tag, `.class` or
  `#id` declaring `display`/`visibility` — any value, so a later or
  more specific simple rule can show an element again

A hidden ancestor hides its whole subtree, including text a visible
ancestor would otherwise capture. Cascade subset, per property:
`hidden` attribute < stylesheet rule (specificity `#id` > `.class` >
tag, later rule wins ties) < inline style < stylesheet `!important`
< inline `!important` — so `style="display:block"` overrides both a
hiding class and the `hidden` attribute, as in a browser.

Opt out per run:

```sh
sanguine --include-hidden https://example.com/
sanguine query --include-hidden https://example.com/ "p"
# MCP tools take an optional include_hidden: true argument
```

Not guessed: descendant/compound/pseudo selectors in `<style>`
(`div .x`, `p.intro`, `.a:hover`), `@media` and other `@`-rules,
external stylesheets (never fetched), CSS variables and animations.
Script/style/noscript/svg/template contents are never page text,
with or without `--include-hidden`.

## JS-lite (v0.6)

Evaluate a script against a page (inline scripts run first), or run a
page's inline scripts before extracting:

```sh
sanguine eval --json https://example.com/ "document.title"
# {"result":"Example Domain","console":[],"title":"Example Domain","error":""}

sanguine eval https://en.wikipedia.org/wiki/Headless_browser \
  "document.querySelector('h1').textContent"
# Headless browser

sanguine --js https://example.com/          # inline <script> first
sanguine query --js https://example.com/ "p"
# MCP: eval(url, script) tool, or js: true on fetch/links/outline/meta/query
```

Supported subset: `let`/`const`/`var`, assignment (`=`, `+=`, `-=`,
`*=`, `/=`, `++`, `--`), `if`/`else`, `while`, `for`, `return`/
`break`/`continue`, arithmetic/comparison/logical/ternary
expressions, template strings, `console.log`, `Math`
floor/ceil/round/abs/max/min, `String`/`Number`/`Boolean`,
`document.title` (read/write), `document.URL`,
`document.querySelector(sel).textContent`/`innerText` (read/write,
full DOM-lite selector syntax), `querySelectorAll(sel).length`,
element `tagName`/`id`/`className`, string
`length`/`toUpperCase`/`toLowerCase`/`trim`/`includes`/
`startsWith`/`endsWith`. Caps: 100 KB script, 5000 statements, 1000
iterations per loop. Unknown identifiers/functions are errors.

Not supported yet: functions/closures, objects/arrays, classes,
async/promises, `fetch`/XHR, timers, events, external scripts,
modules, `innerHTML`. The future full-JS route is embedding a
QuickJS-class engine via Blood FFI with `document`/`window` shims —
Chrome-grade JS, but lighter and agent-first. JS-lite is the proof
that the DOM mutation plumbing works end to end.

## MCP server (agents plug it in)

Sanguine speaks MCP over stdio — native Blood, no wrapper:

```sh
sanguine mcp
```

Tools: `fetch(url)` → clean Markdown, `links(url)` → outgoing links,
`outline(url)` → heading outline, `meta(url)` → title/description/OG
as JSON, `query(url, selector)` → DOM-lite selector matches as JSON,
`eval(url, script)` → JS-lite result/console/title/error as JSON.
All exclude hidden elements unless passed `include_hidden: true`;
`fetch`/`links`/`outline`/`meta`/`query` run inline scripts first
when passed `js: true`.
Proper `initialize` / `tools/list` / `tools/call` JSON-RPC handling.

Add it to any MCP client:

```json
{
  "mcpServers": {
    "sanguine": {
      "command": "sanguine",
      "args": ["mcp"]
    }
  }
}
```

(Use the full path to the built binary if it is not on your `PATH`:
`blood build -o sanguine`, then point `command` at `./sanguine`.)

Verified live transcript: [examples/mcp-transcript.jsonl](examples/mcp-transcript.jsonl)
(initialize → tools/list → fetch/links/outline against example.com and
Wikipedia, plus an unknown-tool error).

## Honest limits (read this)

Sanguine is a **prototype core**, not yet an Obscura replacement:

- ⚠️ JavaScript is JS-lite only (subset above): real SPA/framework
  pages still come back mostly empty until the FFI engine lands
- ❌ No CSS layout / rendering / screenshots (CSS-lite visibility
  only: single tag/.class/#id `<style>` rules, no `@media`, no
  external stylesheets)
- ❌ No clicking, forms, cookies, or sessions
- ⚠️ DOM-lite is a selector stack, not a full DOM: no pseudo-classes,
  sibling combinators, or live tree mutation
- ⚠️ Blood itself is early pre-alpha; its TLS stack is unaudited and
  the language has no backward-compatibility guarantee before 1.0
- ⚠️ Native fetch needs a direct network (no proxy support upstream yet)

What it *is*: a small, fast, dependency-light fetch → parse → Markdown
pipeline in ~3,300 lines of Blood, with tests, that an agent can shell out to.

## Install / run

Requires the Blood toolchain (0.0.26 or newer):

```sh
# install Blood (inspect the installer first — always)
# see https://github.com/anomalyco/blood

git clone https://github.com/Liessiless/sanguine.git
cd sanguine
blood check
blood test
blood run -- https://example.com/
```

## Roadmap — to actually work like Obscura

| Phase | Goal | Notes |
|---|---|---|
| 0.1 ✅ | Fetch + HTML tokenizer + Markdown | this release |
| 0.2 ✅ | Robustness | relative-URL resolution done; charset decoding + disk cache still to come |
| 0.3 ✅ | Agent interface | MCP server (`fetch`, `links`, `outline`, `meta`), `--json`, batch URLs, meta/OG, `<base>` done; rate limiting, robots.txt respect still to come |
| 0.4 ✅ | DOM-lite | element-stack parser, CSS selectors (tag/#id/.class/[attr]/descendant/child/comma), CLI `query` + MCP `query` tool; pseudo-classes/siblings still to come |
| 0.5 ✅ | CSS-lite | visibility subset done: `hidden` attr, `aria-hidden`, inline `display:none`/`visibility:hidden`, single tag/.class/#id `<style>` rules with a small documented cascade, hidden subtrees excluded everywhere, `--include-hidden` opt-out; `@media`/compound selectors/external CSS still to come |
| 0.6 ✅ | JS-lite | native Blood JS-subset interpreter: `eval` CLI + MCP `eval` tool, inline `<script>` with `--js`, `document.title`/`querySelector().textContent` read/write, console.log; functions/objects/async/external scripts still to come |
| 0.7 ✅ | robots.txt | opt-in `--respect-robots` / MCP `respect_robots`; charset decoding, disk cache, rate limiting still to come |
| 1.0 | JS engine | the boss fight: embed/port a JS engine (e.g. QuickJS-class) via Blood FFI/WASM, `document`/`window` shims, fetch/XHR, timers — full Chrome-grade JS, but lighter/agent-first; unlocks JS-rendered pages |
| 1.1 | Interaction | clicking, forms, cookies/sessions, screenshots (layout + paint), CDP-compatible endpoint for Puppeteer/Playwright |

Each phase is shippable on its own; 1.0 is where it becomes a true
Obscura peer rather than a fast reader.

## Development

```sh
blood check   # type/effect check
blood test    # unit tests (render pipeline)
blood guide   # language reference
```

## Licence

Copyright (c) 2026 Liessiless.

Sanguine is licensed under the **MIT + No Capture License
(MITNC-1.1)** — `SPDX-License-Identifier: LicenseRef-MITNC-1.1` —
a source-available licence (not OSI open source). In short:
everyone other than an "Excluded Party" (as defined in the
licence) may use, copy, modify, merge, publish, distribute,
sublicense, and sell Sanguine, keeping the copyright notice,
the full licence, and the SPDX identifier with every copy or
substantial portion. No rights are granted to Excluded Parties,
and all text-and-data-mining rights are reserved against them.
The full licence text, including its own preserved copyright
notice (Copyright (c) 2026 The Shop), is in [LICENSE](LICENSE).

Credit: Liessiless.
