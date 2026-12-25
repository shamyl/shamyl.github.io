---
title: "ChromaType: How OpenType Font Features Can Replace JavaScript Syntax Highlighting"
date: 2026-12-25
description: "ChromaType by Paul Irish compiles syntax highlighting for 7 programming languages directly into monospace font files using OpenType GSUB, COLR v0, and CPAL v1 tables. Zero runtime JavaScript, zero DOM spans, and it works in live textarea elements. Here is how it works, how it compares to PrismJS and Shiki, and what it means for web developers, creative coders, and educators."
tags: ["OpenType", "syntax-highlighting", "web-performance", "creative-coding", "typography", "developer-tools"]
featured: true
seoTitle: "ChromaType: Syntax Highlighting Baked Into Font Files"
seoDescription: "ChromaType compiles syntax highlighting for 7 languages directly into monospace font files using OpenType GSUB and COLR tables. Zero JavaScript, zero DOM spans, works in textarea."
canonical: "https://shamylmansoor.com/blog/chromatype-opentype-syntax-highlighting-fonts/"
dateModified: "2026-12-25"
---

Syntax highlighting on the web has worked the same way for two decades: JavaScript parses your code, wraps each token in a `<span>` element, and CSS colors each span. ChromaType, an open-source project released in December 2026 by Paul Irish, eliminates that entire pipeline. It compiles syntax highlighting rules directly into font files using OpenType features that browsers already process during text rendering. The result is colored code with zero runtime JavaScript, zero DOM elements, and the ability to highlight text inside native `<textarea>` elements — something no JavaScript-based highlighter can do.

## In Brief

- ChromaType is a pure-TypeScript OpenType compiler that bakes syntax highlighting for 7 languages (TypeScript/JavaScript, JSON, HTML, Python, CSS, SQL, Bash) into any monospace TrueType or WOFF2 font
- It uses GSUB contextual substitution, COLR v0 color layers, and CPAL v1 palettes — standard OpenType tables that browsers already process via HarfBuzz during text shaping
- Token accuracy ranges from 99.2% (Bash) to 100% (JSON and CSS), measured against real tokenizers in HarfBuzz
- Adding one language to an existing web font costs roughly 0 to 8 KB WOFF2; all 7 languages add 14 to 24 KB
- A compiled font highlights code in approximately 15ms of shaping time for 200 lines, tying PrismJS and beating client-side Shiki (27ms Wasm), with zero DOM span nodes
- It works in `<pre>`, `<code>`, and live `<textarea>` / `<input>` elements, including keystroke-by-keystroke highlighting as you type
- The project builds on Heikki Lotvonen's Font with Built-In Syntax Highlighting (August 2024) and was released alongside Vercel's Geist Mono Highlight (December 21, 2026), which takes a different approach using a neural word-classifier
- Browser support covers Chrome/Edge 101+, Firefox 107+, and Safari 15.4+

## The Problem with JavaScript Syntax Highlighting

Every major client-side syntax highlighter — PrismJS, Highlight.js, Shiki, @pierre/highlights — follows the same pattern. A JavaScript library parses the source code, classifies each token (keyword, string, number, function name), and wraps it in a DOM element with a class name. CSS rules then apply colors to those classes.

This approach works, but it carries costs that compound on content-heavy sites:

- **DOM pollution.** A 200-line code block generates approximately 1,200 `<span>` elements. Each span is a DOM node that consumes memory, participates in style recalculations, and slows down layout and paint.
- **JavaScript execution.** The highlighting library must download, parse, and execute. PrismJS is roughly 5 KB for one language; Shiki, which uses TextMate grammars compiled to WebAssembly, can reach 150–200 KB.
- **No live editing.** Because highlighters manipulate the DOM, they cannot work inside `<textarea>` or `<input>` elements. Developers who want highlighted code editing must use contenteditable divs or overlay techniques, which introduce their own complexity around cursor positioning, copy-paste, and accessibility.
- **Layout thrash.** Injecting 1,200 spans after page load triggers a full layout recalculation. Server-side rendering avoids this but requires build-time processing and still produces the same DOM bloat.

ChromaType sidesteps all of these issues by moving the highlighting logic into the font itself.

## How OpenType Features Can Highlight Code

OpenType is the font format used by every modern operating system and browser. It includes tables that describe how glyphs (the visual representations of characters) should be rendered. Two of these tables are key to ChromaType:

**GSUB (Glyph Substitution)** replaces one glyph ID with another based on context. This feature is normally used for Arabic letter shaping (where a letter's form depends on its position in a word) or for ligatures (turning `->` into a single arrow glyph). ChromaType repurposes GSUB as a finite-state tokenizer: as HarfBuzz walks through a line of text left-to-right, contextual substitution rules classify each character based on what came before it. If the previous characters indicate we are inside a string literal, the current character gets substituted with its "string" variant. If we are inside a comment, it gets the "comment" variant.

**COLR v0 (Color Layers)** paints a glyph using multiple colored layers instead of a single color. Each layer references an existing glyph outline plus a palette index. ChromaType creates zero-contour placeholder glyphs — empty glyphs with the exact same advance width as the original — and points them back to the original outline via COLR v0 with a specific palette slot. This means the font never duplicates bezier curves; it just adds a color pointer.

**CPAL v1 (Color Palettes)** stores multiple color palettes in the font. ChromaType includes two: one tagged for dark backgrounds and one for light. Users switch between them with a single CSS property: `font-palette: dark` or `font-palette: light`. Five bundled themes (default, Tokyo Night, Catppuccin, GitHub High Contrast, Gruvbox) all pass WCAG AA contrast ratios on both dark and light surfaces, according to the project documentation.

The key architectural insight is that every substitution stays strictly 1-to-1. The font never builds multi-character word ligatures, which would explode glyph counts and break monospace cursor positioning. A keyword-colored `c` has the exact same advance width as the plain `c`. This preserves copy-paste behavior, cursor placement, and text selection.

## The Lexical State Machine Inside a Font

OpenType has significant constraints as a programming environment. It has no regex engine, no stack, no capture groups, and no memory across line breaks. Every GSUB lookup is a flat list of fixed-length glyph pattern rules evaluated left-to-right on a single line of text.

ChromaType works within these constraints by compiling a purpose-built finite-state machine into GSUB Type 1 (single substitution) and Type 6 Format 3 (chaining contextual substitution) lookups, wrapped in 32-bit Type 7 Extensions for larger rule sets. Each language is a single-pass lexical scanner that runs entirely inside the font.

The critical design decision is running all delimiter states — comments, strings, template literals, HTML tags — inside one unified GSUB lookup rather than separate passes. This prevents the classic ambiguity problem: `'https://example.com'` should not have its `//example.com` eaten as a comment, and `// send 'PING'` should not open a string at `'PING'`. By using temporary "transient" glyph IDs as a state register, the font ensures that whichever delimiter appears first wins.

After the main lexical pass, a flat Type 1 lookup normalizes every transient glyph into its final colored bucket: comment, string, keyword, number, function, type, operator, or decorator. The font also includes 122 monospace-matched non-ASCII glyphs (tabs, Latin-1 accents, smart quotes, arrows) in the lexical set so that an `é` or `→` inside a comment or string never breaks the state chain.

## Multi-Language Packing and File Size

One of ChromaType's practical innovations is multi-language packing. The font uses OpenType stylistic sets — `calt` for TypeScript/JavaScript, `ss01` through `ss06` for the other six languages — to switch between language grammars. Because the extra glyphs, COLR tables, and CPAL palettes are shared across all languages, packing all 7 languages into a single WOFF2 file adds approximately 15 KB over the wire, or about 2.5 KB per additional language.

You switch languages with CSS:

```css
code.lang-json {
  font-feature-settings: "calt" 0, "ss01" 1;
}
```

This disables the TypeScript/JavaScript rules and enables the JSON rules, all from the same font file.

## Performance Comparison

ChromaType's documentation includes measured benchmarks across highlighting approaches. The comparison is informative for any team deciding how to highlight code on the web:

- **ChromaType (over an existing web font):** +0 to 8 KB WOFF2 for one language, +14 to 24 KB for all 7. Approximately 15ms shaping time for 200 lines. Works in `<textarea>`.
- **ChromaType (over a system font):** ~45–155 KB for the font itself, plus the same 14–24 KB for 7 languages. Same 15ms shaping. Works in `<textarea>`.
- **Pre-rendered HTML (build-time / SSR):** 0 bytes JavaScript, ~1 KB HTML for spans. ~10ms parse and layout. Does not work in `<textarea>`.
- **MicroLighter (CSS.highlights API):** ~4 KB JavaScript. ~11ms total. Does not work in `<textarea>`.
- **PrismJS:** ~5 KB for one language, ~11–12 KB for 7. ~15ms total including JavaScript execution and layout. Does not work in `<textarea>`.
- **@pierre/highlights (WASM):** ~27 KB for one language, ~45 KB for 7. ~10ms plus 3–11ms initialization. Does not work in `<textarea>`.
- **Shiki (client-side WASM):** ~150–200 KB for one language, ~190–245 KB for 7. ~27ms Wasm plus layout and paint. Does not work in `<textarea>`.
- **Geist Mono Highlight (Vercel, December 21, 2026):** ~840 KB for all languages. ~330ms shaping plus ~50ms decode. Works in `<textarea>`.

ChromaType's advantage is clearest when you already ship a monospace web font. In that case, the marginal cost of adding syntax highlighting is 0 to 8 KB — less than PrismJS, and with no JavaScript execution at all. The 15ms shaping cost runs synchronously during layout, not as a separate JavaScript task, which means it does not block the main thread the way a highlighter script does.

The Geist Mono Highlight comparison is particularly interesting. Vercel's approach, launched three days before ChromaType, compiles a tiny neural word-classifier directly into approximately 3,600 GSUB lookups and 48,000 glyphs. This lets it guess colors for almost any language without an explicit language picker. But the tradeoff is size: 840 KB versus ChromaType's 105 KB, and 330ms shaping versus 15ms. ChromaType's per-language approach is dramatically more efficient if you know which language your code block uses, which most websites do.

## Known Limitations

ChromaType inherits the fundamental limits of OpenType shaping:

- **Multi-line state resets.** Multi-line `/* ... */` comment blocks and multi-line template literals reset at each newline because OpenType shapes one line at a time. The second line of a block comment will not be colored as a comment unless the comment delimiter appears again.
- **Ambiguous grammar.** Quotes inside regex literals (`/'/g`) and nested curly braces inside template `${...}` expressions cannot be balanced without a full parser. The font handles the common cases but will occasionally misclassify edge cases.
- **CFF .otf outlines only.** Only TrueType (`glyf`/`loca`) `.ttf` and TTF-backed `.woff2` fonts are supported. CFF-based `.otf` fonts fail fast with an error.
- **Terminal and IDE support.** Most terminals and code editors strip COLR tables or render ANSI color escapes instead. ChromaType fonts will not highlight code in VS Code, iTerm, or other non-browser environments.
- **Language selection.** Unlike Geist Mono Highlight's neural approach, ChromaType requires you to specify which language each code block uses. This is usually straightforward on blogs and documentation sites but adds a content authoring step.

The 99.2% to 100% token accuracy figures are measured against real tokenizers — TypeScript's `ts.createScanner` for TS/JS, and @pierre/highlights' WASM lexers for the other six languages — using HarfBuzz as the shaping engine. The remaining 0.8% misses occur primarily on regex literals in TypeScript, heredocs in Bash, and SQL dialect extensions like PL/pgSQL dollar-quotes.

## Why This Matters for Web Developers

For developers building documentation sites, technical blogs, or any web application that displays code, ChromaType offers a fundamentally different tradeoff. The conventional wisdom is that syntax highlighting requires JavaScript. ChromaType proves that it does not — if you are willing to precompile the highlighting rules into your font.

The performance implications are real. On a documentation page with 10 code blocks averaging 50 lines each, PrismJS injects roughly 6,000 DOM nodes and requires 5–12 KB of JavaScript. Shiki, favored for its accurate TextMate grammar rendering, can ship 200 KB of WebAssembly. ChromaType adds 14–24 KB to a font file you are already shipping and produces zero additional DOM nodes.

The `<textarea>` support is the feature that no JavaScript highlighter can match. For tools that involve live code editing — playgrounds, scratch pads, educational coding environments — font-based highlighting eliminates the overlay hacks that developers currently use. You type code into a native textarea, and the font colors it in real time.

## What This Means for Educators and Creative Coders

For educators building [coding environments for students](https://shamylmansoor.com/blog/godot-game-engine-steam-education/), the ability to highlight code in a native textarea has direct practical value. LearnOSTEAM and similar STEAM platforms that include coding interfaces typically rely on CodeMirror, Monaco, or custom contenteditable implementations to provide syntax highlighting in the browser. Each of these adds complexity: cursor management, accessibility concerns, mobile input quirks, and significant JavaScript payload size.

A font-based approach does not replace a full code editor — it cannot provide autocompletion, error squiggles, or bracket matching. But for read-only code display and simple editing scenarios, it eliminates a layer of JavaScript infrastructure. A coding exercise platform that displays code snippets and lets students modify them in a textarea could ship with significantly less client-side complexity.

For creative coders, ChromaType represents a broader pattern: using font technology for purposes its designers never intended. This same impulse drives projects like [Shellvetica](https://eieio.games/shellvetica/) (a Unix-like OS that runs inside a font using TrueType shaping rules) and Say Sans (a font that visualizes English pronunciation through color-coded OpenType hints). The OpenType specification, designed for typographic features like ligatures and contextual alternates, turns out to be a surprisingly general-purpose computational substrate.

## Product Builder's Perspective

From a product-building perspective, ChromaType illustrates a principle that matters for any team building developer tools: the best optimization is often removing a layer entirely rather than making it faster.

The standard approach to syntax highlighting has been to make JavaScript highlighters smaller and faster. MicroLighter compresses to 4 KB. PrismJS auto-loads only needed languages. Shiki moved to WASM for faster parsing. ChromaType asks a different question: why run JavaScript at all when the browser already has a text shaping engine that processes every character?

This is the same kind of lateral thinking that drove the [ULC audio codec's port to the N64's RSP co-processor](https://shamylmansoor.com/blog/ulc-audio-codec-n64-retro-game-audio-compression/) — moving work from the CPU to a co-processor that was already running. Or that motivated the [TinyWorldformer project](https://shamylmansoor.com/blog/tinyworldformer-world-model-games-raspberry-pi-pico-2/), which shrank a world model from hundreds of millions of parameters to 26,000 by rethinking the architecture from scratch.

For Pakistani technology teams building web applications — documentation sites for developer tools, educational platforms, coding playgrounds — ChromaType offers a concrete performance win. If you are already shipping a monospace web font, adding syntax highlighting costs almost nothing. If you are building an educational coding environment, the textarea support removes a category of complexity.

## What to Watch Next

Three developments will determine whether font-based syntax highlighting becomes a practical mainstream option:

1. **Adoption by documentation frameworks.** If Astro, Docusaurus, or Vitepress add ChromaType as a built-in option, it could reach a wide audience of documentation sites that currently default to Shiki or PrismJS.
2. **Multi-line state solutions.** The line-by-line reset is ChromaType's most visible limitation. A solution might involve browser-level OpenType extensions or a hybrid approach that uses minimal JavaScript only for multi-line constructs.
3. **The neural vs. explicit approach.** Geist Mono Highlight's neural classifier (840 KB, language-agnostic) and ChromaType's explicit grammars (105 KB, per-language) represent two bets on the same problem. If the neural approach shrinks significantly, it could eliminate the need for language selection entirely. If ChromaType's approach adds more languages cheaply, the size advantage becomes decisive.

For now, ChromaType is available as an open-source project with a [live browser studio](https://paulirish.github.io/chromatype/) where you can drag in any monospace font, pick a language and theme, and download a highlighted WOFF2 file. The compiler runs in approximately 25–60ms in a browser Web Worker, making it practical to compile fonts on-demand.

## Sources

- [ChromaType GitHub repository](https://github.com/paulirish/chromatype) — Paul Irish, December 2026
- [ChromaType architecture documentation](https://github.com/paulirish/chromatype/blob/main/docs/how-it-works.md) — December 2026
- [ChromaType live studio](https://paulirish.github.io/chromatype/) — interactive demo
- [Font with Built-In Syntax Highlighting](https://blog.glyphdrawing.club/font-with-built-in-syntax-highlighting/) — Heikki Lotvonen, August 2024
- [Geist Mono Highlight](https://geist-mono-highlight.vercel.app/) — Vercel Labs, December 21, 2026
- [MicroLighter](https://github.com/davatron5000/microlighter) — Dave Rupert
- [@pierre/highlights](https://diffs.com/docs#highlights) — WASM-based highlighting
