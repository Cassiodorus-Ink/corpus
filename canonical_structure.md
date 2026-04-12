# Canonical TEI Structure for the Corpus

This document describes the XML encoding conventions that tei2epub expects.
It is derived from the parser implementation in `tei2epub/tei2epub/parse.py`.
New texts should conform to this structure; deviations in existing texts are
catalogued in TOFIX.

All elements are in the TEI namespace `http://www.tei-c.org/ns/1.0`.

---

## Top-level document structure

    <TEI>
      <teiHeader>...</teiHeader>
      <text>
        <front>...</front>      ← optional preamble (see below)
        <body>...</body>
      </text>
    </TEI>

The parser locates `<body>` anywhere under the root via `.//body`.

---

## Metadata (`<teiHeader>`)

The following fields are extracted:

    <teiHeader>
      <fileDesc>
        <titleStmt>
          <title>Work title</title>
          <author>Author name <date>dates</date></author>
        </titleStmt>
        <editionStmt>
          <editor>Editor name</editor>
        </editionStmt>
        <publicationStmt>
          <publisher>...</publisher>
          <pubPlace>...</pubPlace>
          <date>...</date>
        </publicationStmt>
        <seriesStmt>
          <title>Series name</title>
          <idno>PL volume/column identifier</idno>
        </seriesStmt>
        <sourceDesc>...</sourceDesc>
      </fileDesc>
      <profileDesc>
        <langUsage>
          <language ident="la"/>    ← ISO language code; defaults to "la"
        </langUsage>
      </profileDesc>
    </teiHeader>

Only the `ident` attribute on `<language>` is used; the element text is
ignored.  The `<author>` element text is taken from its direct text node
only (not child elements), with the `<date>` child captured separately.
Multiple `Auctor incertus (X?); Auctor incertus (Y?)` attributions are
collapsed to `Auctor incertus (X? / Y?)`.

---

## Structural patterns

The parser detects four body structures from the shape of `<div1>` elements:

### 1. Multi-book work

Multiple sibling `<div1>` elements directly under `<body>`, each containing
`<div2>` chapters.  Each `<div1>` is a book; each `<div2>` is a chapter.

    <body>
      <div1>                      ← Book I
        <head>LIBER PRIMUS.</head>
        <p>optional book preamble</p>
        <div2>                    ← Chapter
          <head>CAPUT I.</head>
          ...
        </div2>
        ...
      </div1>
      <div1>                      ← Book II
        ...
      </div1>
    </body>

A `<front>` section (sibling of `<body>`) is parsed as a work-level preamble
if present.

Any `<p>` or `<pb/>` elements inside a `<div1>` that appear *before* the
first `<div2>` become the book-level preamble for that book.

A `<div1>` with no `<div2>` children is treated as a standalone chapter
(e.g. a preface that sits alongside the books).

### 2. Simple work

A single `<div1>` containing `<div2>` chapters.

    <body>
      <div1>
        <head>Work or book title</head>
        <p>optional preamble</p>
        <div2>
          <head>CAPUT I.</head>
          ...
        </div2>
        ...
      </div1>
    </body>

If the work title from `<teiHeader>` is absent, the `<div1>/<head>` text is
used as the title.

### 3. Collection

A single `<div1>` containing nested `<div1>` children (grouping elements),
or multiple sibling `<div1>` elements where at least one contains further
`<div1>` children.  Used for letter collections, sermon series, etc.

    <body>
      <div1>                          ← Group (e.g. "Prima Classis")
        <head>PRIMA CLASSIS.</head>
        <div1>                        ← Individual item (e.g. one letter)
          <head>EPISTOLA I.</head>
          <div2>...</div2>            ← Sections within the item (optional)
        </div1>
        ...
      </div1>
    </body>

Grouping `<div1>` elements (those with `<div1>` children) become chapter
groups in the TOC.  Leaf `<div1>` elements become individual chapters.
Nesting deeper than two levels of `<div1>` is flattened into the nearest
group.

A `<front>` section becomes the work-level preamble.

### 4. Flat work

A single `<div1>` containing only `<div3>` sections and/or `<p>` paragraphs
(no `<div2>` children).  The whole work is treated as a single chapter.

    <body>
      <div1>
        <head>Title</head>
        <div3>
          <head>I.</head>
          <p>...</p>
        </div3>
        <div3>...</div3>
      </div1>
    </body>

Also triggered when `<body>` contains `<div2>` or `<div3>` elements directly
(with no `<div1>` wrapper).

### Fallback: `<note>` wrapper ("Admonitio" pattern)

Some Corpus Corporum files wrap the structural content in a `<note>` child of
`<body>` (the Migne editor's introductory note followed by the text).  The
parser unwraps this automatically and applies the normal pattern detection to
the content inside.

---

## Chapter structure (`<div2>`)

    <div2>
      <head>CAPUT I.</head>
      <pb n="0123A"/>             ← optional leading page break
      <p>...</p>                  ← paragraphs (when no <div3> children)
      <div3>...</div3>            ← sections (when present; see below)
    </div2>

If the `<div2>` has `<div3>` children, each `<div3>` is parsed as a numbered
section (see below).  Any block-level content (`<p>`, `<pb/>`, `<l>`, `<lg>`)
that appears before the first `<div3>` is collected into an unnumbered leading
section.

If the `<div2>` has no `<div3>` children, all block-level content is parsed
directly as a single flat section.

A `<div2>` may also contain `<div2>` sub-chapters (used in some collections
where `_parse_chapter_from_div` is called on a `<div1>`).  Each sub-`<div2>`
contributes its heading and sections in sequence, flattened into the parent
chapter.

---

## Section structure (`<div3>`)

    <div3>
      <head>I.</head>         ← section number or title; may be empty
      <p>...</p>              ← one or more paragraphs
      <pb n="..."/>           ← page breaks may appear between paragraphs
      <l>...</l>              ← verse lines (see below)
      <lg>...</lg>
    </div3>

The `<head>` text (direct text only, not child elements) becomes the section
number.  For commentary works, the canonical form is to begin the first `<p>`
with `<hi>lemma text</hi>` followed by the commentary (see "Commentary works"
below).

---

## Block-level content

Within `<div2>` (when no `<div3>`) or within `<div3>`:

| Element | Handling |
|---------|----------|
| `<p>` | Paragraph; content parsed as inline |
| `<pb n="XXXX"/>` | Page/column break; `n` is the Migne column number |
| `<l>` | Single verse line; consecutive `<l>` elements are grouped into a verse block |
| `<lg>` | Verse group; `<l>` children are collected into a verse block |

Any other elements at block level are silently ignored.

---

## Inline content (inside `<p>`, `<head>`, `<l>`)

| Element | Handling |
|---------|----------|
| `<hi>` | Italic span; may be nested |
| `<emph>` | Italic span (rendered identically to `<hi>`); may contain child elements including `<hi>` |
| `<note>` | Inline reference (Scripture locus, cross-ref); rendered as a small bracketed note; all descendant text is flattened |
| `<foreign xml:lang="...">` | Foreign-language span; `xml:lang` attribute is preserved |
| `<pb n="..."/>` | Inline page break (when inside `<p>`) |
| `<l>` / `<lg>` | Verse lines embedded within a paragraph |
| `<emph>` containing only a digit string | Dropped (edition page references) |
| Any other element | Text content only is extracted; child elements are dropped |

Whitespace is normalised throughout: runs of whitespace (including newlines)
are collapsed to a single space.

---

## Commentary works

For works that comment on a source text verse-by-verse (e.g. Jerome's
biblical commentaries, Foliot's Expositio in Cantica Canticorum), the
canonical structure uses `<div3>` with the lemma at the start of the first
`<p>`:

    <div3>
      <head>(Vers. N.)</head>
      <p><hi>quoted verse text</hi> commentary on this verse...</p>
      <p>further commentary...</p>
    </div3>

The verse text is in `<hi>` (italic) at the start of the first `<p>`, with
commentary running on in the same or subsequent paragraphs.

Non-canonical patterns to avoid:
- Bare `<hi>` as a direct child of `<div3>` (not wrapped in `<p>`)
- Verse citation as `<p><emph><hi>...</hi></emph></p>` without a `<div3>`
  wrapper
- `<div3>` nested inside `<p>` or `<emph>`

---

## Verse lines (`<l>`, `<lg>`)

Verse lines may appear at block level (directly in `<div2>` or `<div3>`) or
inline (inside a `<p>`).  In both cases:

- `<l>` with `rend="indent"` is rendered with hanging indentation
- Consecutive block-level `<l>` elements are grouped into a single verse block
- `<lg>` is treated as a group of `<l>` children

---

## Preamble (`<front>` and pre-`<div2>` content)

A work-level preamble may come from:
- A `<front>` element (sibling of `<body>`): all `<p>` descendants are
  collected (multi-book and collection patterns)
- `<p>` / `<pb/>` elements inside `<div1>` before the first `<div2>` (all
  patterns): become the book-level preamble

A book-level preamble is rendered as a chapter whose TOC entry is the book
heading.

---

## What is not handled

The following are silently ignored or flattened:

- `<div4>` and deeper structural elements
- `<table>`, `<figure>`, `<list>`, `<item>` and other non-prose block elements
- Attributes on `<p>` (e.g. `rend`, `type`)
- `<head>` child elements (e.g. `<hi>` inside `<head>`): the full text is
  extracted via `itertext()` for metadata purposes, but inline structure
  within headings is not preserved in the model
- The Greek parallel-text sections in Gregorius I Dialogi (see TOFIX)
