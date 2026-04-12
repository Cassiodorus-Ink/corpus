# Tag Corrections

This document catalogues non-TEI and incorrectly-cased element names found in
the corpus XML files, and the intended handling for each.

Two approaches are used depending on the case:

- **Handle in tei2epub** (preferred where the tag is consistent across files):
  the XML is left unchanged and the parser is taught to recognise the tag.
- **Fix in XML** (TOFIX entries): for file-specific encoding accidents where
  the tag has idiosyncratic meaning or structure that requires individual
  inspection.

The four global tei2epub fixes (`<P>`, `<B>`, `<b>`, `<LACUNA>`) were
implemented in `tei2epub/parse.py` in April 2026.  All 1622 EPUBs were
rebuilt.  `check_corpus.py` was updated to exclude these tags from TL-7
findings.

---

## Corrections

| Tag(s) | Count | Files | Approach | Action |
|--------|-------|-------|----------|--------|
| `<P>` | 2062 | 2 | tei2epub | Treat as `<p>` |
| `<B>` | 683 | ~20 | tei2epub | Drop (edition page reference, like digit `<emph>`) |
| `<b>` | 6 | 4 | tei2epub | Treat as `<hi>` |
| `<LACUNA>` (empty) | ~60 | ~56 | tei2epub | Render as `[...]` inline |
| `<LACUNA>` (with text) | ~6 | ~10 | tei2epub | Render text content in `[...]` |
| `<H5>` | 129 | 5 | TOFIX | Structural fix differs per file |
| `<NOBR>` | 9 | 2 | TOFIX | Convert to `<foreign xml:lang="grc">` |
| `<SUP>` | 6 | 1 | TOFIX | Convert to `<hi rend="sup">` |
| `<BR>` | 3 | 1 | TOFIX | Structural fix (not a line break) |
| `<TR>` | 1 | 1 | TOFIX | Unwrap to `<p>` |
| `<TH>` | 1 | 1 | TOFIX | Unwrap to `<p>` |
| `<SMALL>` | 1 | 1 | TOFIX | Unwrap to `<p>` |
| `<L>` | 1 | 1 | TOFIX | Convert to `<lg>` |

---

## Notes

### `<P>` and `<L>`
Simple case-normalisation.  These are valid TEI elements (`<p>`, `<l>`) whose
names were uppercased by an encoding tool.

### `<B>` / `<b>`
HTML bold.  The corpus uses `<hi>` for all inline formatting (rendered as
italic in the EPUB).  Both uppercase and lowercase variants should be
converted to `<hi>`.  The 6 lowercase `<b>` occurrences include cases like
`<b><i>...</i></b>`, where the `<i>` child should also be handled (see
`<i>` below — `<i>` does not currently appear in the corpus but should be
mapped to `<hi>` if encountered).

### `<H5>`
Used as a block-level section heading inside `<div2>`, with content such as
"ADMONITIO." and "EXPLANATIO.".  The natural TEI equivalent is `<head>`.
However, `_parse_chapter_from_div` uses only the *first* `<head>` child of a
`<div2>` as the chapter title, so multiple `<head>` elements may need
careful handling.  Inspect the five affected files before applying.

### `<LACUNA>`
A custom element (not standard TEI) marking places where the manuscript text
was missing or illegible in the Migne edition.  Neither `<gap/>` nor
`<unclear>` appear anywhere else in the corpus — all encoders used `<LACUNA>`
instead, consistently.

Two TEI equivalents apply depending on content:

- Empty/self-closing `<LACUNA>` → `<gap/>`.  The gap location is marked but
  no text is recoverable.
- `<LACUNA>` with text content → `<unclear>...</unclear>`.  The text inside
  is partially legible; `<unclear>` is the correct TEI element for text that
  is present but difficult to read.

tei2epub currently handles neither `<gap/>` nor `<unclear>`.  After
conversion, both would be silently dropped (gap invisible; unclear text lost).
The right fix is to add rendering for both: `<gap/>` → `[...]` inline,
`<unclear>` → text content rendered as-is (possibly in brackets).  This
should be done in tei2epub alongside or after the XML conversion.

### `<NOBR>`
HTML "no break" element.  In the two known files it wraps Greek text; see
TOFIX for the file-specific conversion.  Not included in the global tag
correction script as future files might use it differently.

### `<SMALL>`
HTML presentational element with no content significance.  Strip the
element and retain the text content.

### `<SUP>`
HTML superscript.  Text content should be preserved.  If superscript
rendering is later added to tei2epub, convert to `<hi rend="sup">`; for now,
flatten to text.

### `<BR>`
Not used as an HTML line break.  See TOFIX for the file-specific fix.

### XML-escaped Greek characters
Some files encode Greek characters as XML numeric character references
(e.g. `&#931;` for `Σ`) rather than literal Unicode characters.  These are
functionally equivalent but harder to read and edit.  As part of the tag
correction pass, any numeric character references in the Greek Unicode range
(U+0370–U+03FF, U+1F00–U+1FFF) should be converted to their literal
Unicode equivalents.

### `<TR>`, `<TH>`, `<SMALL>`
All three occur only in `smaragdus-s-michaelis/102_...` and are one-off
presentational accidents, not genuine table or small-text markup.  See
TOFIX for the file-specific fixes.
