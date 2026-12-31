# Roadmap to Obscura parity

Obscura = JS execution + CSS layout + screenshots + clicking + MCP/CDP,
in Rust, ~50ms page loads. Sanguine today = fetch + parse + Markdown + DOM-lite selector queries + JS-lite subset execution.

Phases (each independently useful):

1. **0.2 Robust reader** — charsets, relative URLs, meta/OG, `--json`,
   batch fetch, cache. Days of work, big reliability win.
2. **0.3 MCP server** — expose `fetch`/`links`/`outline` as MCP tools so
   agents (Claude Code etc.) can use it like Obscura. This is the
   highest-value step: it makes the prototype *usable* by agents.
3. **0.4 DOM-lite + selectors** ✅ — element-stack parser, CSS
   selectors (tag/#id/.class/[attr]/descendant/child/comma), CLI
   `query` + MCP `query(url, selector)`. Pseudo-classes and sibling
   combinators still pending. Charset decoding, disk cache, rate
   limiting and robots.txt respect (from 0.2/0.3) also still pending.
4. **0.5 CSS visibility** ✅ — skip `display:none`/hidden content.
5. **0.6 JS-lite** ✅ — native Blood JS-subset interpreter: `eval`
   CLI + MCP `eval`, inline scripts with `--js`,
   `document.title`/`querySelector().textContent` read/write.
   Proof of DOM-mutation plumbing, not a full engine.
6. **0.7 robots.txt** ✅ — opt-in `--respect-robots` / MCP
   `respect_robots`. Charset decoding, disk cache and rate limiting
   still pending.
7. **1.0 JS engine** — embed a small JS engine via FFI/WASM + DOM
   shims. Weeks+; unlocks SPA/JS-rendered pages. The real parity
   gate: full Chrome-grade JS, but lighter and agent-first.
8. **1.1 Interaction** — click/forms/cookies, layout+paint screenshots,
   CDP endpoint for Puppeteer/Playwright compatibility.

Upstream dependencies to watch: Blood proxy support, TLS audit,
language stability toward 1.0.
