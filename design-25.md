# [cc] Sync Linux Markdown/Mermaid rendering with macOS

## Current state

Linux routes Markdown through `WebRenderer::load()` to `load_normal()` and then to `load_markdown_file()` in `linux/src/web_renderer.rs`.

`load_markdown_file()` reads the file, runs `pulldown-cmark` with table and common Markdown options, builds a preview/source body, wraps it with `wrap_document()`, and calls `WebView::load_html()`.

`wrap_document()` injects highlight.js and Mermaid. Its startup script replaces `pre > code.language-mermaid` with `<div class="mermaid">` nodes before it calls `hljs.highlightAll()`. It then initializes Mermaid with `startOnLoad: true`. It does not call `mermaid.run({ querySelector: '.mermaid' })` after those nodes exist.

That ordering is the gap. Mermaid can miss the converted diagram nodes. The reported `## 4. 时序图` block contains `sequenceDiagram`, `->>`, and `-->>`. Those arrows must reach Mermaid as decoded diagram text, not as literal HTML entities.

The Markdown path has no Linux unit tests today. Any regression tests need a pure boundary because the real loader owns a GTK WebView.

## Approach

Keep the change scoped to `linux/src/web_renderer.rs`.

Keep `pulldown-cmark` as the Linux Markdown parser. Do not move Linux Markdown to the macOS JavaScript renderer.

Split the Markdown rendering path into small helpers that can be tested without creating `WebRenderer`. The helpers should cover preview HTML, source preview HTML, the full Markdown document template, and the Markdown base URI.

Keep Mermaid conversion in the document startup script unless Dev finds that parser-side conversion is cleaner. In either case, Mermaid containers must exist before `mermaid.run({ querySelector: '.mermaid' })` is called.

Change the Mermaid startup contract in the Linux Markdown document:

- Build `.mermaid` nodes before running Mermaid.
- Preserve `code.textContent` or an equivalent decoded text boundary for Mermaid fences.
- Initialize Mermaid with `startOnLoad: false`.
- Call `mermaid.run({ querySelector: '.mermaid' })` after the preview HTML is present.

Keep the current source preview behavior. The issue does not require changing the source toggle UI.

Keep normal fenced code as `<pre><code class="language-...">`. Run highlight.js for those blocks after Mermaid fences are removed from the normal code path.

Use the Markdown file parent directory as the WebKit base URI for Markdown loads. Make the helper return a directory URI with a trailing slash so relative assets resolve from the Markdown file directory.

## Acceptance criteria → tests

### Criterion 1 — reported sequence diagram reaches Mermaid for SVG rendering
- Call chain: app open request -> `RendererFactory` chooses `WebRenderer` -> `WebRenderer::load` -> `load_normal` -> `load_markdown_file` -> Markdown helper -> `wrap_document` -> WebKit runs document script -> Mermaid renders `.mermaid` as SVG
- Test entry: Markdown helper and wrapped document source. The test skips WebKit because this repo only runs Linux automated checks without a display.
- Code boundary: `linux/src/web_renderer.rs` Markdown helpers and Markdown document startup script
- Responsibility owner: Linux `WebRenderer` owns Markdown preview HTML and the Mermaid startup contract
- Test: `test_markdown_wps_sequence_diagram_is_mermaid_run_input` in `linux/src/web_renderer.rs`

### Criterion 2 — Mermaid uses `startOnLoad: false`
- Call chain: `load_markdown_file` -> `wrap_document` -> WebKit runs document script -> `mermaid.initialize`
- Test entry: full Markdown document helper
- Code boundary: `linux/src/web_renderer.rs::wrap_document`
- Responsibility owner: Linux Markdown document template owns Mermaid initialization
- Test: `test_markdown_document_initializes_mermaid_without_start_on_load` in `linux/src/web_renderer.rs`

### Criterion 3 — document script calls `mermaid.run` after preview insertion
- Call chain: `load_markdown_file` -> Markdown body helper inserts preview HTML -> `wrap_document` appends startup script -> WebKit runs script -> `mermaid.run`
- Test entry: full Markdown document helper
- Code boundary: `linux/src/web_renderer.rs` Markdown body helper and `wrap_document`
- Responsibility owner: Linux Markdown document template owns script ordering
- Test: `test_markdown_document_runs_mermaid_after_preview_and_conversion` in `linux/src/web_renderer.rs`

### Criterion 4 — Mermaid arrows are decoded before parsing
- Call chain: `load_markdown_file` -> `pulldown-cmark` renders Mermaid fence -> `wrap_document` converts Mermaid code block -> `mermaid.run`
- Test entry: wrapped document source. The assertion pins `textContent` or the replacement helper that gives Mermaid decoded diagram text.
- Code boundary: `linux/src/web_renderer.rs` Mermaid code-block conversion
- Responsibility owner: Linux Markdown document script owns the handoff from escaped HTML to Mermaid source text
- Test: `test_markdown_mermaid_sequence_arrows_use_decoded_text` in `linux/src/web_renderer.rs`

### Criterion 5 — heading output is preserved
- Call chain: `load_markdown_file` -> Markdown preview helper -> `pulldown-cmark` -> preview HTML
- Test entry: Markdown preview helper
- Code boundary: `linux/src/web_renderer.rs` Markdown preview helper
- Responsibility owner: `pulldown-cmark` integration owns Markdown block output
- Test: `test_markdown_preview_preserves_common_markdown_output` in `linux/src/web_renderer.rs`

### Criterion 6 — table output is preserved
- Call chain: `load_markdown_file` -> Markdown preview helper -> `pulldown-cmark` with `ENABLE_TABLES` -> preview HTML
- Test entry: Markdown preview helper
- Code boundary: `linux/src/web_renderer.rs` Markdown options and preview helper
- Responsibility owner: `pulldown-cmark` integration owns table output
- Test: `test_markdown_preview_preserves_common_markdown_output` in `linux/src/web_renderer.rs`

### Criterion 7 — list output is preserved
- Call chain: `load_markdown_file` -> Markdown preview helper -> `pulldown-cmark` -> preview HTML
- Test entry: Markdown preview helper
- Code boundary: `linux/src/web_renderer.rs` Markdown preview helper
- Responsibility owner: `pulldown-cmark` integration owns list output
- Test: `test_markdown_preview_preserves_common_markdown_output` in `linux/src/web_renderer.rs`

### Criterion 8 — inline code output is preserved
- Call chain: `load_markdown_file` -> Markdown preview helper -> `pulldown-cmark` -> preview HTML
- Test entry: Markdown preview helper
- Code boundary: `linux/src/web_renderer.rs` Markdown preview helper
- Responsibility owner: `pulldown-cmark` integration owns inline code output
- Test: `test_markdown_preview_preserves_common_markdown_output` in `linux/src/web_renderer.rs`

### Criterion 9 — ordinary fenced code output is preserved
- Call chain: `load_markdown_file` -> Markdown preview helper -> `pulldown-cmark` -> preview HTML
- Test entry: Markdown preview helper
- Code boundary: `linux/src/web_renderer.rs` Markdown preview helper
- Responsibility owner: `pulldown-cmark` integration owns fenced code output
- Test: `test_markdown_preview_preserves_common_markdown_output` in `linux/src/web_renderer.rs`

### Criterion 10 — source preview output is preserved
- Call chain: `load_markdown_file` -> Markdown body helper -> source preview HTML
- Test entry: Markdown body helper
- Code boundary: `linux/src/web_renderer.rs` Markdown body helper
- Responsibility owner: Linux Markdown preview body owns the raw source view
- Test: `test_markdown_body_preserves_source_preview` in `linux/src/web_renderer.rs`

### Criterion 11 — syntax highlighting for ordinary fenced code is preserved
- Call chain: `load_markdown_file` -> Markdown preview helper -> `wrap_document` -> WebKit runs startup script -> `hljs.highlightAll`
- Test entry: full Markdown document helper
- Code boundary: `linux/src/web_renderer.rs` Markdown preview helper and `wrap_document`
- Responsibility owner: Linux Markdown document template owns highlight.js loading and startup
- Test: `test_markdown_document_highlights_regular_fenced_code` in `linux/src/web_renderer.rs`

### Criterion 12 — dark-mode preview colors are preserved
- Call chain: `load_markdown_file` -> `wrap_document` -> WebKit applies document stylesheet
- Test entry: full Markdown document helper
- Code boundary: `linux/src/web_renderer.rs::wrap_document`
- Responsibility owner: Linux Markdown document stylesheet owns dark-mode colors
- Test: `test_markdown_document_preserves_dark_mode_styles` in `linux/src/web_renderer.rs`

### Criterion 13 — Markdown base URI uses the file directory
- Call chain: `load_markdown_file` -> Markdown base URI helper -> `WebView::load_html`
- Test entry: Markdown base URI helper
- Code boundary: `linux/src/web_renderer.rs::load_markdown_file` and the Markdown base URI helper
- Responsibility owner: Linux Markdown load path owns the WebKit base URI for relative assets
- Test: `test_markdown_base_uri_uses_parent_directory` in `linux/src/web_renderer.rs`

### Criterion 14 — Linux build check passes
- Call chain: none (compile-time assertion)
- Test entry: `cargo check`
- Code boundary: `linux/src/web_renderer.rs`
- Responsibility owner: Linux crate compile health
- Test: `cd linux && cargo check`

## Risks & trade-offs

Static Rust unit tests can pin the generated HTML and script ordering. They cannot prove WebKit produced an SVG without a display-backed integration test.

The reported SVG behavior still depends on bundled Mermaid. The contract we can test in `cargo test` is that the sequence diagram reaches Mermaid as a `.mermaid` node and that the document calls `mermaid.run`.

Changing the base URI from the Markdown file URI to a directory URI may affect any relative links that relied on the current file URI behavior. That is unlikely to be intended. The new helper test should pin directory resolution for Markdown only.
