---
title: "Can Portable Markdown Replace PDF?"
date: 2026-12-15 19:05:00 +0700
categories: [Software]
tags: [portable-markdown, pmd, pdf, markdown, open-source, documents]
description: "Portable Markdown packs text, styles, fonts and fixed page layout into one plain text file. Here is where the 0.1 draft already beats PDF, and where PDF still wins easily."
author: daniel
image:
  path: /assets/img/posts/portable-markdown-viewer-lead.svg
  alt: "The Portable Markdown viewer showing an invoice source file beside its rendered page, with the order table laid out identically (Screenshot: Portable Markdown)"
og_image: /assets/og/can-portable-markdown-replace-pdf.png
faq:
  - q: "Can Portable Markdown replace PDF today?"
    a: "Not for documents you send to other people. PMD is a 0.1 draft with one reference implementation, no finished signature support, and almost no reader software in the wild. Its own project site tells you to keep the .pmd file for editing and export a PDF for sharing. Where it already wins is as a source format for documents you generate yourself, like invoices and reports."
  - q: "What is inside a .pmd file?"
    a: "One UTF-8 text file. A metadata section and a Markdown body are required. Optional sections add a closed subset of CSS for styling, embedded fonts and images, a recorded layout with the position of every word, form answers, and comments. Form answers and comments live in their own sections, so filling in a form or adding a note never moves the text on the page."
  - q: "Why do PMD files look bigger than the PDFs they export?"
    a: "Fonts and images are embedded as base64 text, which adds about a third to their size, and every file carries its own fonts because there are no system fonts and no fallback fonts. In one independent test, the sample invoice was 112,732 bytes as .pmd and 17,477 bytes as an exported PDF. The fonts were about 92 percent of the article sample."
  - q: "Does PMD support digital signatures?"
    a: "Not yet. The 0.1 draft reserves a signature section, and a parser keeps its text without interpreting it. How signing and verification work is left for a future version, which is one of the main reasons PDF still wins for contracts and compliance documents."
---

PDF has a split personality. It is wonderful at showing you a page exactly as the sender saw it, and terrible at telling a computer what is actually on that page. Anyone who has fed a PDF into an AI tool, a spreadsheet, or an accessibility checker knows the routine: extract the text, guess the reading order, rebuild the tables from coordinates, and hope the numbers survived.

Portable Markdown, or PMD, is a new draft format that tries to end that routine. One plain text file holds the Markdown body, the styles, the fonts, the images, and the rules that turn all of it into fixed pages. You can open it in any text editor, diff it in Git, and still print it with the same line breaks on every machine.

My verdict up front: PMD is the most interesting document idea I have seen this year, and you should not bet a real archive on it yet. It is a 0.1 draft with exactly one implementation. But for documents your own software generates, invoices, statements, reports, forms, the design is already pointing at something PDF cannot do. The ground truth stays readable.

## What a .pmd file actually is

Every file starts with `%PMD-0.1` and ends with `%PMD:end`. Between those markers sit named sections in a fixed order. Only two are required: `%PMD:meta`, with title, author, date, and language, and `%PMD:body`, the document itself. Everything else is optional and follows the body.

![Diagram of the sections inside a PMD file in order: meta, body, style, assets, layout, form, comments, and the reserved signature section](/assets/img/posts/portable-markdown-file-sections.svg)
*The PMD 0.1 container. Sections can be found without parsing what is inside them, which is part of the point.*

The body is a strict subset of CommonMark, extended with tables, attributes, and directives. Strict is the load-bearing word. Where ordinary Markdown parsers guess what you meant, PMD reports an error. A list marker of `*` instead of `-` is an error. A carriage return anywhere in the file is an error. An image that points at a URL instead of an embedded asset is an error. That sounds fussy until you remember the goal: every program must read the file exactly one way.

Tables go further than Markdown tables usually do. A column can declare that it holds numbers, with decimals and a unit, and a column can carry a formula such as `qty * price`. If a cell disagrees with its formula, the document is invalid, not merely wrong. An invoice whose total does not match its lines fails the checker. I wish more formats were that rude.

## The layout trick, and why it matters

Fixed layout is the hard part, and PMD attacks it by removing every source of drift. The [layout proposal for 0.2](https://github.com/portable-markdown/spec/blob/main/LAYOUT.md) says layout is a pure function of the file's bytes and the layout version. Nothing comes from outside the file: fonts are embedded, there are no system fonts and no fallback fonts. All arithmetic is integer arithmetic, with lengths measured in thousandths of a point and every division stating how it rounds. Unicode data is pinned to Unicode 16.0.0, so a future Unicode release cannot quietly change where your lines break.

The guarantee covers geometry, not pixels. Two renderers must put every word and box at the same coordinates, but they may smooth glyph edges differently. That is the right line to draw. It is also, honestly, a stronger promise than PDF makes about reflow, because PDF never has to lay anything out. It ships the finished page.

PMD can also record the finished layout inside the file, word by word. A viewer then paints the recording, and `pmd check` re-runs layout and verifies the recording matches. Change one word in the body and the checker names the exact spot where the recorded layout stopped being true. If you have ever approved a proof and wondered whether the printed pages were really the approved ones, that feature should make you sit up.

Two smaller decisions deserve praise. Form answers live in a `%PMD:form` section, separate from the body, so filling in a field changes nothing on the page and a program reads the answers directly instead of hunting through text. Comments and highlights live in their own section too, anchored to passages, and adding one never shifts a line. PDF annotations try to do this and mostly succeed, but the answers in a PDF form are still something you extract. Here they are just data, sitting in the open.

![The rendered invoice page from the PMD sample, showing order lines with European number formatting, subtotal, VAT and total rows, and a deliveries table](/assets/img/posts/portable-markdown-invoice-page.svg)
*The sample invoice as the viewer renders it. The stored values use a point and no separators; the style displays them with a comma and digit groups (Screenshot: Portable Markdown).*

## Where the draft creaks

Now the bill. Fonts and images travel as base64, which inflates binary data by about a third, and because fallback fonts are banned, every file carries its own typefaces. The result is a text file that is mostly not text.

![Bar chart comparing PMD sample sizes with their exported PDF sizes: article 145 kB against 39 kB, report 137 kB against 21 kB, invoice 113 kB against 17 kB, form 72 kB against 13 kB](/assets/img/posts/portable-markdown-pdf-sizes.svg)
*Sizes from an independent test of the pmd-rs reference implementation on December 12, 2026. The exported PDFs are tagged and text-extractable.*

In that test, the four embedded fonts in the article sample took about 133,000 of its 145,278 bytes, roughly 92 percent. "Any editor opens it" is true. Then you scroll past a wall of base64. The spec itself lists this as an open question, and critics on Hacker News and Lobsters made the obvious points: EPUB and zip containers already bundle assets without the base64 tax, Typst and LaTeX typeset far more than PMD can, and the `%PMD:` header borrows PDF's magic-comment look without PDF's technical reason for it. Some of that is fair. The header critique is the weakest of the three, since section markers you can find without parsing are genuinely useful, but the size and maturity critiques land.

The layout model is deliberately small. Blocks flow down pages of one size, or down the columns of a block. There are no floats, no positioned boxes, no footnotes, and no vertical text. Math is treated as plain text in 0.1, so `$x^2$` prints literally. Signatures have a reserved section and no specification, which alone disqualifies PMD for contracts today. Language support is uneven too: the reference compiler ships fonts cut down to basic Western European characters, so Polish or Turkish text stops with a `missing-glyph` error until you supply your own font, and scripts like Arabic, Hindi, and Thai are not covered by the layout rules yet.

And the deepest caveat: there is one implementation. The determinism claim, that any two renderers produce identical pages, has so far been tested with one renderer on one machine. It held up there, byte for byte across repeated runs, with all 251 of the project's own tests passing and all 23 deliberately broken samples rejected. That is a good start. It is not proof.

## PMD against PDF, honestly

| Job | Who wins today | Why |
| --- | --- | --- |
| Sending a document to a stranger | PDF | Every device already opens it |
| Reading the document with software or AI | PMD | Structure is in the file, no extraction step |
| Invoices and generated reports | PMD, for your own pipeline | Formulas are checked, answers are data |
| Contracts and signatures | PDF | PMD signatures are reserved, not specified |
| Books, theses, complex typesetting | PDF, via Typst or LaTeX | PMD has no math, footnotes, or floats |
| Archiving for ten years | PDF | A 0.1 draft can still break its own files |

Notice what the table says. PMD does not beat PDF at being PDF. It beats PDF at being a source file. The [project site](https://portablemarkdown.com/) says this itself: keep the .pmd for editing, export a PDF to send to a print shop or a reader without a PMD viewer. The browser viewer already does that export, producing a tagged PDF with reading order, image descriptions, and language changes taken from the body structure. That is a better PDF than most tools produce, because the structure was never lost in the first place.

That is the angle I keep coming back to. We spend enormous effort recovering structure from finished pages, with OCR, layout models, and table extraction, then feeding the reconstruction to AI pipelines that act on it. PMD asks why the structure was thrown away. A document whose ground truth is plain Markdown, readable by a person and a parser with equal ease, is a genuinely better starting point for the way documents get used now.

## Should you try it?

Yes, with the right expectations. Open the viewer on the project site and edit one of the samples. The invoice is the best demo: change a quantity and watch the totals recalculate, then download the tagged PDF. Everything runs locally in your browser through WebAssembly. If you want the command line, you need Git and a current Rust toolchain, because there are no published binaries yet:

```
git clone --recurse-submodules https://github.com/portable-markdown/pmd-rs
cd pmd-rs
cargo run --release -p pmd-cli -- check spec/samples/report.pmd
cargo run --release -p pmd-cli -- pdf spec/samples/report.pmd report.pdf
```

Use PMD where you control both ends of the document: generated invoices, internal reports, forms your own systems read back. Do not use it yet where a signature, a decade of retention, or a reader on an unknown device matters. The format can still change in ways that break existing files, and the project says so plainly.

PDF is not going anywhere this year, and PMD is not really asking it to. The better question is whether the file you keep, the one your systems generate and your AI tools read, should be a finished page or a readable source that can always become one. On that question, I know which side I am on. PMD just has to survive long enough to prove it.

## Frequently asked questions

**Can Portable Markdown replace PDF today?**

Not for documents you send to other people. PMD is a 0.1 draft with one reference implementation, no finished signature support, and almost no reader software in the wild. Its own project site tells you to keep the .pmd file for editing and export a PDF for sharing. Where it already wins is as a source format for documents you generate yourself, like invoices and reports.

**What is inside a .pmd file?**

One UTF-8 text file. A metadata section and a Markdown body are required. Optional sections add a closed subset of CSS for styling, embedded fonts and images, a recorded layout with the position of every word, form answers, and comments. Form answers and comments live in their own sections, so filling in a form or adding a note never moves the text on the page.

**Why do PMD files look bigger than the PDFs they export?**

Fonts and images are embedded as base64 text, which adds about a third to their size, and every file carries its own fonts because there are no system fonts and no fallback fonts. In one independent test, the sample invoice was 112,732 bytes as .pmd and 17,477 bytes as an exported PDF. The fonts were about 92 percent of the article sample.

**Does PMD support digital signatures?**

Not yet. The 0.1 draft reserves a signature section, and a parser keeps its text without interpreting it. How signing and verification work is left for a future version, which is one of the main reasons PDF still wins for contracts and compliance documents.
