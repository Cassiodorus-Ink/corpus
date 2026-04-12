# TEI XML Anti-patterns

This document catalogues structural and encoding problems observed in the
corpus.  It is intended as the basis for automated validation.

Anti-patterns are divided into two classes:

- **Text-loss**: content that exists in the XML but would be silently dropped
  by tei2epub and therefore not appear in the EPUB.
- **Structural**: markup that diverges from the canonical form
  (canonical_structure.md) without necessarily causing text loss, but
  producing incorrect or degraded output (wrong chapter structure, missing
  headings, malformed TOC, etc.).

Many real defects are both.

For each pattern: a description, an example, the consequence for the EPUB,
and whether an existing detection or fix script handles it.

---

## Text-loss anti-patterns

### TL-1: Direct `<p>` children of `<div1>` between or after `<div2>` siblings

A `<div1>` (book) contains `<p>` paragraphs interleaved with or following
its `<div2>` chapters, rather than only before the first `<div2>`.

```xml
<div1>
  <head>LIBER PRIMUS.</head>
  <div2>...</div2>
  <p>Text between chapters — LOST</p>   ← interstitial
  <div2>...</div2>
  <p>Closing text — LOST</p>            ← postscript
</div1>
```

The pre-`<div2>` case (preamble) is handled correctly.  Interstitial and
postscript paragraphs are silently dropped.

**Consequence**: text absent from EPUB with no error.

**Detection**: `scripts/check_div1_preamble.py` (reports before/between/after
separately).

**Known instances**: 10 files identified; see script output.  Gregorius
Turonensis Historia Francorum (TOFIX) has a more complex variant where chapter
title lists appear this way.

---

### TL-2: Block-level element nested inside inline context

A block-level structural element (`<div3>`, or conceptually `<div2>`) appears
inside an inline element (`<emph>`, `<p>`), making its content invisible to
the block-level parser.

```xml
<!-- Foliot pattern 3 — div3 inside p > emph -->
<p>
  <emph>
    <pb n="1187B"/>
    <div3>
      <head>5.</head>
      <hi>Nolite me considerare...</hi>
    </div3>
  </emph>
</p>
```

The `_parse_inline` function does not recurse into `<div3>`, so the verse and
its heading are dropped entirely.

**Consequence**: verse citation and heading absent from EPUB.

**Detection**: grep for `<div3` inside `<emph` or as direct child of `<p`.

**Fix script**: `scripts/fix_foliot_cantica.py` (Pattern 3, 5 occurrences in
Foliot).

---

### TL-3: Bare `<hi>` as direct child of `<div3>`

A `<hi>` element appears directly inside a `<div3>` (not wrapped in `<p>`).
`_parse_blocks` handles `<p>`, `<pb>`, `<l>`, and `<lg>` but not bare `<hi>`,
so the element is silently skipped.

```xml
<div3>
  <head>6.</head>
  <hi>Indica mihi, quem diligit anima mea...</hi>   ← LOST
  <p>Commentary text — preserved</p>
</div3>
```

**Consequence**: the verse text is absent; only the commentary appears.

**Detection**: grep/XPath for `<hi>` whose parent is `<div3>`.

**Fix script**: `scripts/fix_foliot_cantica.py` (Pattern 2, 7 occurrences in
Foliot).

---

### TL-4: `<emph>` child elements silently dropped

Prior to a fix made in April 2026, `_parse_inline` handled `<emph>` by
reading only `child.text` and ignoring child elements.  Any inline structure
inside `<emph>` — most commonly `<hi>` for verse citations — was dropped.

```xml
<emph>1. <hi>Osculetur me osculo oris sui.</hi></emph>
                ↑ child element — was LOST before fix
```

**Consequence**: verse text absent from EPUB (only the verse number or
nothing appeared).

**Status**: fixed in tei2epub `_parse_inline`.  All 1622 EPUBs rebuilt.
No further action required on existing corpus, but worth checking new files
from other sources.

---

### TL-5: Plain `<div>` elements instead of `<div1>`/`<div2>`

Some texts (e.g. Benedictus Nursiae, Regula cum commentariis) use plain
unnumbered `<div>` elements directly under `<body>` rather than the expected
`<div1>`/`<div2>` hierarchy.  tei2epub does not recognise `<div>` and the
entire body content is dropped.

```xml
<body>
  <div><head>Caput I.</head><p>...</p></div>   ← not recognised
  <div><head>Caput II.</head><p>...</p></div>
</body>
```

**Consequence**: EPUB contains only metadata; all text absent.

**Detection**: `scripts/check_div1_wrap.py` detects the related "no div1"
condition; a direct grep for `<body>` immediately followed by `<div\b` (not
`<div1`) also works.

**Fix script**: `scripts/fix_plain_div.py` (renames `<div>` → `<div2>`,
wraps in a single `<div1>`).

---

### TL-6: Parallel-language content mixed with the main text

Some files contain a second-language version (typically Greek) of the text
interleaved with the Latin, within the same `<div1>` or `<div2>` structure.
The parser has no mechanism to separate or label parallel texts; the
non-Latin content appears in the EPUB alongside the Latin with no indication
it is a translation.  Worse, if the parallel content uses a different
structural pattern, parts of it may be dropped.

```xml
<!-- Gregorius I, Dialogi: Latin div1 followed by Greek div1 at same level -->
<div1><head>LIBER PRIMUS.</head>...</div1>   ← Latin
<div1><head>ΒΙΒΛΙΟΝ ΠΡΩΤΟΝ.</head>...</div1> ← Greek — merged into EPUB
```

**Consequence**: EPUB mixes two languages in a single text without labelling;
structural drops may occur depending on the encoding.

**Detection**: check for multiple `<div1>` siblings where some have a
`xml:lang` attribute differing from the work's declared language.

**Known instances**: `gregorius-i/077_Gregorius-I_Dialogi.xml`,
`gregorius-i/066_Gregorisu-I_Prolegomena.xml` (TOFIX).

---

### TL-7: Unknown block-level elements with text content

Any element at block level (direct child of `<div2>` or `<div3>`) that is
not `<p>`, `<pb/>`, `<l>`, `<lg>`, `<head>`, or `<div3>` is silently ignored
by `_parse_blocks`.  This includes `<table>`, `<list>`, `<figure>`, `<item>`,
`<div4>`, and any other element not in the canonical set.

**Consequence**: content absent from EPUB.

**Detection**: check each direct child of `<div2>`/`<div3>` against the known
set; flag any with non-empty text content.  `check_corpus.py --text-loss`
implements this check.

**Known instances**: surveyed April 2026 — 863 findings across 39 files.
The most common remaining cases are `<H5>` (section headings), `<list>`,
`<table>`, `<note>` at block level, and `<div>`/`<div1>` nested inside
`<div2>`.  See `tag-corrections.md` and `TOFIX` for planned remediation.

**Resolved instances**: `<P>` (uppercase paragraph), `<B>` (edition page
reference), and `<LACUNA>` (manuscript gap marker) were previously flagged
here but are now handled by tei2epub (April 2026): `<P>` is treated as
`<p>`; `<B>` is dropped as a page reference; `<LACUNA>` is rendered as
`[...]` or `[text]`.  See also the inline-handling note below.

**Note on inline context**: `<b>` (HTML bold, 6 occurrences) and `<LACUNA>`
with text content are handled in `_parse_inline` as of April 2026 — `<b>`
renders as italic (same as `<hi>`), `<LACUNA>` renders its content in square
brackets.

---

## Structural anti-patterns

### ST-1: CAPUT headings embedded in `<p>` text

Chapter divisions appear as text at the start of `<p>` elements rather than
as proper `<div2><head>` structure.  Often accompanied by `<div3>` wrappers
that span chapter boundaries incorrectly.

```xml
<!-- Wrong -->
<div3>
  <p>CAPUT II.--3. Itaque in hac...</p>
  <p>CAPUT III.--1. Post haec autem...</p>
</div3>

<!-- Canonical -->
<div2><head>CAPUT II.</head>
  <div3><head>3.</head><p>Itaque in hac...</p></div3>
</div2>
<div2><head>CAPUT III.</head>
  <div3><head>1.</head><p>Post haec autem...</p></div3>
</div2>
```

Text content is not lost but chapters are merged, headings are missing from
the TOC, and section numbers run incorrectly.

**Detection**: `scripts/check_caput_structure.py` (regex match for
`<p>` beginning with `CAPUT`).

**Fix script**: `scripts/fix_caput_structure.py`.

---

### ST-2: Single wrapping `<div1>` causes book title to appear as chapter

A single `<div1>` wraps the entire work with a `<head>` giving the book
title, and `<div2>` children for chapters.  tei2epub treats the `<div1>`
heading as a book-level entry in the TOC, making the title appear as if it
were the first chapter.

```xml
<body>
  <div1>
    <head>DE VERA RELIGIONE.</head>   ← becomes spurious TOC entry
    <div2><head>CAPUT I.</head>...</div2>
    ...
  </div1>
</body>
```

**Consequence**: TOC has an extra entry for the book title; the title
effectively appears twice.

**Detection**: `scripts/check_div1_wrap.py`.

**Note**: whether this is a defect depends on context.  For a multi-book
work, a `<div1>/<head>` is correct.  For a single-book work, the wrapping
`<div1>` is redundant.  Triage required.

---

### ST-3: Verse citations not wrapped in `<div3>`

In commentary works, verse citations appear as flat `<p>` elements directly
in `<div2>` rather than in a `<div3>` section, losing the verse-number
heading and the semantic grouping of verse+commentary.

```xml
<!-- Wrong (Foliot Pattern 1) -->
<div2>
  <head>CAPUT PRIMUM.</head>
  <p><emph>1. <hi>Osculetur me osculo oris sui.</hi></emph></p>
  <p>Commentary...</p>
  <p><emph>2. <hi>Quia meliora sunt ubera tua...</hi></emph></p>
  <p>Commentary...</p>
</div2>

<!-- Canonical -->
<div2>
  <head>CAPUT PRIMUM.</head>
  <div3><head>1.</head>
    <p><hi>Osculetur me osculo oris sui.</hi></p>
    <p>Commentary...</p>
  </div3>
  <div3><head>2.</head>
    <p><hi>Quia meliora sunt ubera tua...</hi></p>
    <p>Commentary...</p>
  </div3>
</div2>
```

**Consequence**: verse numbers are lost; verse and commentary are
indistinguishable in the EPUB (both render as paragraphs).

**Detection**: within a `<div2>`, check for `<p>` whose sole child is
`<emph>` containing `<hi>` — a strong signal of an unwrapped verse citation.

**Fix script**: `scripts/fix_foliot_cantica.py` (Pattern 1, 135 occurrences
in Foliot — now fixed).

---

### ST-4: `<div1>/<head>` inline structure silently flattened

`<head>` elements that contain child elements (e.g. `<hi>` for italic titles)
have their inline structure extracted as plain text in the heading; the
formatting is lost.  This is a limitation of the current `_text_of()` helper
which uses `itertext()` rather than `_parse_inline()`.

```xml
<head>CAPUT I. <hi>De natura animae.</hi></head>
              ↑ italic in source, plain text in heading
```

**Consequence**: heading appears as plain text; italic sub-titles are not
rendered as italic in the TOC or chapter heading.

**Detection**: check for `<head>` elements with child elements.

**Known instances**: Rupertus Tuitiensis De Trinitate (2695 such headings),
Hugo de S. Victore De Sacramentis, and others.  Very common pattern across
the corpus.

---

### ST-5: Inconsistent use of `<emph>` vs `<hi>` for verse citations

In commentary works, verse citations should be in `<hi>` (when inside `<p>`)
or at the start of the first `<p>` of a `<div3>`.  Some encoders use `<emph>`
wrapping `<hi>`, some use bare `<hi>`, some use `<emph>` alone.  All are now
rendered identically (since the `<emph>` fix), but the inconsistency makes
automated structural checks harder.

**Consequence**: currently none for rendering, but structural validation is
noisier.

**Detection**: survey `<p>` elements whose sole child is `<emph>` vs `<hi>`
in commentary contexts.
