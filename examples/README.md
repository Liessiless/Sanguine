# Examples

```sh
# Read a page as Markdown
blood run -- https://example.com/

# Pipe into an agent / file
blood run -- https://en.wikipedia.org/wiki/Headless_browser > page.md

# Headings + links only (until --outline lands in 0.3)
blood run -- https://example.com/ | grep -E '^(#|\[)'
```

Expected shape: telemetry line, `# Title`, `Source:` line, then clean
Markdown body with `[links](url)` and `![alt](src)` preserved.
