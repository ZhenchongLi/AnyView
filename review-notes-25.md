### Claude

## Verdict

approve. The diff fixes the actual contract instead of waving at it: build the
Mermaid nodes after the Markdown preview exists, feed Mermaid decoded text, and
then explicitly run Mermaid. I do not see a correctness blocker in the
`origin/main..HEAD` diff.

## Real issues

None. I checked the obvious failure paths: Mermaid startup ordering, escaped
sequence arrows, ordinary fenced-code highlighting, dark-mode colors, and
relative Markdown asset resolution.

## Questions

None.

## Nits

The extra Markdown helpers are a little test-shaped, but they keep the GTK
WebView out of the unit tests. That is acceptable for this patch.

## Functional evidence

- [x] The Linux app renders the section `4. 时序图` Mermaid sequence diagram in `/home/zc/code/office-ai-v3/docmod-integration/wps-jsa-exec-flow.md` as an SVG.
  Artifact: `/home/zc/code/office-ai-v3/docmod-integration/wps-jsa-exec-flow.md:66` is `## 4. 时序图`, lines 68-94 are the `mermaid` fenced `sequenceDiagram`, `linux/src/web_renderer.rs:2313-2328` converts Mermaid fences to `.mermaid` nodes and calls `mermaid.run`, and `cargo test` passes `test_markdown_wps_sequence_diagram_is_mermaid_run_input`.

- [x] The Linux Markdown document script initializes Mermaid with `startOnLoad: false`.
  Artifact: `linux/src/web_renderer.rs:2327` contains `mermaid.initialize({ startOnLoad: false, theme: isDark ? 'dark' : 'default' });`; `cargo test` passes `test_markdown_document_initializes_mermaid_without_start_on_load`.

- [x] The Linux Markdown document script calls `mermaid.run({ querySelector: '.mermaid' })` after preview insertion.
  Artifact: `linux/src/web_renderer.rs:2123` inserts `<div id="markdown-preview">`, `linux/src/web_renderer.rs:2313-2321` converts Mermaid blocks, and `linux/src/web_renderer.rs:2328` calls `mermaid.run({ querySelector: '.mermaid' });`; `cargo test` passes `test_markdown_document_runs_mermaid_after_preview_and_conversion`.

- [x] The Linux Markdown renderer keeps Mermaid sequence arrows decoded before Mermaid parsing.
  Artifact: `linux/src/web_renderer.rs:2317-2320` reads `code.textContent` into `diagramSource` and assigns it through `div.textContent` before `linux/src/web_renderer.rs:2328` calls Mermaid; `cargo test` passes `test_markdown_mermaid_sequence_arrows_use_decoded_text`.

- [x] The Linux Markdown renderer preserves heading output.
  Artifact: `linux/src/web_renderer.rs:2071-2075` renders Markdown through `pulldown-cmark`; `cargo test` passes `test_markdown_preview_preserves_common_markdown_output`, including the `<h1>Project Plan</h1>` assertion.

- [x] The Linux Markdown renderer preserves table output.
  Artifact: `linux/src/web_renderer.rs:2062` enables `Options::ENABLE_TABLES`; `cargo test` passes `test_markdown_preview_preserves_common_markdown_output`, including table header and row assertions.

- [x] The Linux Markdown renderer preserves list output.
  Artifact: `linux/src/web_renderer.rs:2071-2075` keeps the shared Markdown preview path; `cargo test` passes `test_markdown_preview_preserves_common_markdown_output`, including the unordered-list assertion.

- [x] The Linux Markdown renderer preserves inline code output.
  Artifact: `linux/src/web_renderer.rs:2078-2081` has the inline-code assertion helper; `cargo test` passes `test_markdown_preview_preserves_common_markdown_output`, including `cargo check` inline code.

- [x] The Linux Markdown renderer preserves ordinary fenced code output.
  Artifact: `linux/src/web_renderer.rs:2083-2095` has the fenced-code assertion helper; `cargo test` passes `test_markdown_preview_preserves_common_markdown_output`, including the Rust fenced-code block.

- [x] The Linux Markdown renderer preserves source preview output.
  Artifact: `linux/src/web_renderer.rs:2097-2146` builds both rendered preview and escaped source preview; `cargo test` passes `test_markdown_body_preserves_source_preview`.

- [x] The Linux Markdown renderer preserves syntax highlighting for ordinary fenced code.
  Artifact: `linux/src/web_renderer.rs:2305` embeds highlight.js, `linux/src/web_renderer.rs:2323` calls `hljs.highlightAll()`, and `linux/src/web_renderer.rs:2235-2242` plus `2297-2302` provide token styles; `cargo test` passes `test_markdown_document_highlights_regular_fenced_code`.

- [x] The Linux Markdown document stylesheet preserves dark-mode preview colors.
  Artifact: `linux/src/web_renderer.rs:2285-2287` contains the dark-mode stylesheet and explicit `#markdown-preview` colors; `cargo test` passes `test_markdown_document_preserves_dark_mode_styles`.

- [x] The Linux Markdown load path preserves the Markdown file directory as the WebKit base URI.
  Artifact: `linux/src/web_renderer.rs:269-279` computes a trailing-slash parent directory URI and `linux/src/web_renderer.rs:2055-2057` passes it to `load_html`; `cargo test` passes `test_markdown_base_uri_uses_parent_directory`.

- [x] `cd linux && cargo check` passes.
  Artifact: `cargo check` in `linux/` completed successfully with `Finished dev profile ... target(s) in 0.13s`.

Additional verification: `cargo test` in `linux/` passed 9 tests, and `git diff --check origin/main..HEAD` produced no output.
