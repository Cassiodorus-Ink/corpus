# Tag Corrections

This document catalogues non-TEI and incorrectly-cased element names found in
the corpus XML files, and the intended correction for each.  All are encoding
errors — HTML elements or uppercase variants of TEI elements that crept in
during preparation of the source texts.

A correction script (`scripts/fix_tags.py`, to be written) should apply these
transformations to the affected files.  After correction, `check_corpus.py
--text-loss` should report no further TL-7 findings for these tags.

---

## Corrections

| Tag(s) | Count | Affected files | Action |
|--------|-------|----------------|--------|
| `<P>` | 2062 | 2 | Rename to `<p>` |
| `<B>`, `<b>` | 683, 6 | ~20, 4 | Convert to `<hi>` |
| `<H5>` | 129 | 5 | Probably `<head>` — verify in context first |
| `<LACUNA>` (empty) | ~60 | ~56 | Convert to `<gap/>` |
| `<LACUNA>` (with text) | ~6 | ~10 | Convert to `<unclear>...</unclear>` |
| `<NOBR>` | 9 | 2 | See TOFIX — file-specific fix |
| `<SUP>` | 6 | 1 | Flatten (or `<hi rend="sup">` if superscript rendering is added) |
| `<BR>` | 3 | 1 | See TOFIX — file-specific fix |
| `<TR>` | 1 | 1 | See TOFIX — file-specific fix |
| `<TH>` | 1 | 1 | See TOFIX — file-specific fix |
| `<SMALL>` | 1 | 1 | See TOFIX — file-specific fix |
| `<L>` | 1 | 1 | See TOFIX — functions as `<lg>`, not `<l>` |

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
