# Notes: On floating bodies, Book II (floating-bodies-2)

Printed pp. 263–300, PDF 455–492. File: `source/entries/floating-bodies-2.ptx`.
`./scan validate`: clean, every reference has its target.

## What was done

- Pass 1: read the OCR of every page (`./scan pagetext`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every display and every
  enunciation with fractions read from 300-dpi zooms (600 dpi where a subscript or a
  broken fraction was in doubt). Page comments `<!-- page N (PDF M) -->` at each page
  start, several of them mid-sentence or mid-paragraph.
- 10 propositions, 24 figures (cropped with `./scan crop`, each crop checked on a zoom of
  the same box), 5 of Heath's bracketed trigonometrical notes, 6 footnotes.
- Pass 3: `./scan validate` clean after each batch of pages and at the end.

Crop coordinates: the page images as displayed to me are scaled on some pages, so from
PDF 463 on the crop boxes were taken from `./scan lines` (points) rather than from the
displayed image; every crop was then checked by a zoom of the same box.

## Structure and markup judgments (for the reviewer)

1. **Propositions** are `proposition` blocks holding only the italic enunciation; the
   proof follows as plain paragraphs (no "Proof" is printed), as in floating-bodies-1.
2. **Prop. 10's run-in heads** "(Preliminary.)", "(Enunciation.)", "(Proof.)" (bold, on
   lines of their own, PDF 475, 478, 479) are `paragraphs` titled "Preliminary",
   "Enunciation", "Proof": the parentheses and the period are dropped from the titles,
   since PreTeXt adds its own period after a title (recorded in comments). The
   enunciation (italic, with upright case labels "(I.)" … "(V.)") is plain paragraphs with
   `<em>` on the italic words and `\textit{}` inside its displays; it was not made a
   theorem-like block because it is a subdivision of Prop. 10, not a new statement.
   Heath's final note after Prop. 10 (from PDF 490) is outside the Proof `paragraphs`.
3. **Cases** "I.", "II.", "III." (Props. 8, 9), "(I.)" … "(V.)", "(III. a)", "(III. b)",
   "1.", "2." (Prop. 10) are kept as the first words of their paragraphs.
4. **Footnotes with displays** (PDF 465, 477, 480, 481): PreTeXt allows no `md` inside
   `fn` (validation refused it). Following the ch3 precedent, each display in a footnote
   is an `<m>` with `\displaystyle` (multi-line ones in `aligned`), each followed by a
   comment `<!-- display in the original -->`, and paragraph breaks in the footnote are
   comments. A reviewer may want this as a book convention.
5. **The footnote's figure** (PDF 480, figure 15): a figure cannot go in a `fn`; it is
   placed right after the paragraph that carries the footnote, with a comment. The
   second footnote's "the figure on the opposite page" (PDF 481) is an `xref` to it.
6. **Footnote marks inside displays** (PDF 457 after "AC" in "AN = 3/2 AC*", PDF 477
   at the end of the display, PDF 481 after "BB₁" in the first display line): the `fn` is
   placed right after the `md`, with a comment saying where the mark stands.
7. **Equation tags** are hand `\tag{}`s (numbering restarts per proposition): (1) in
   Prop. 1; (α), (β) in Props. 8 and 10; (1)–(6) in the note after Prop. 10. References
   "(1)", "(2) and (5)", "(5) above", "(6) above" are `xref`s. Two references cannot be
   links because they sit inside a display: "by (β)" (PDF 470) and "by means of (β)
   above", "by means of (β)" (PDF 477), kept as text in `\text{}`.
8. **Page references**: "p. 266" (PDF 466) → `xref` to the note after Prop. 2
   (floating-bodies-2-prop-2-note); "in the figure on p. 284" (PDF 485) and
   "(p. 284 above)" (PDF 491) → `xref` to figure 13; "note following Prop. 2" (PDF 462)
   and "note following Prop. 6" (PDF 490) → `xref` to those notes.
9. **References to other entries** written as printed with an XREF comment: "[I. 5]"
   (PDF 456, floating-bodies-1-prop-5); "[On Conoids and Spheroids, Prop. 24]" (PDF 461,
   conoids-spheroids-prop-24; title as `pubtitle`); "Prop. 4 of the Quadrature of the
   Parabola" (PDF 477) and "Prop. 5 of the Quadrature of the Parabola" (PDF 477 footnote),
   entry quadrature-parabola (not yet transcribed).
10. **Displays.** Lines set apart with a word at the left margin ("Therefore", "whence",
    "and") are `md` with `intertext`. "Also AT = AT′, AN = AN′, PN = P′N′" and
    "Therefore ∠PTN = ∠P′T′N′" (PDF 482) were judged displays (set in the display
    column). "Then AN = 3/2 AC, and AR = 3/2 AO;" (PDF 463) and "Thus AM : CK > AM : ½p,
    by hypothesis; therefore CK < ½p." (PDF 464) are in the run of the text and kept inline.
11. **Braces.** Right braces grouping lines (PDF 477 footnote, 478) and left-hand stacked
    pairs "M₃D / M₃D′ }", "MD / MD′ }", "Q₁Q₃ / P₁P₃ }", "cot {U / T₁}" (PDF 491–492) are
    `\left.\begin{matrix}…\end{matrix}\right\}` or `aligned`. On PDF 478 "or Q₁Q₂ = 2Q₂Q₃. /
    Similarly P₁P₂ = 2P₂P₃." the brace group is one row of the display, "Similarly" inside it.
12. **Small fractions** printed as built-up small figures (¾p, ⅔AR) are `\frac` in running
    text and enunciations, `\tfrac` inside displays where they stand among full-size
    terms; both render the same reading.
13. **Products** of lines "PV . AK" are `PV \,.\, AK`, as in conoids-spheroids.
14. **Q₁Q₃²** (the square of the line Q₁Q₃) is `Q_1Q_3{}^2`, so that the index does not
    attach to the subscript.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 462, note after Prop. 4: "the position in which **AM** is vertical", where this
  proposition's axis is AN.
- PDF 470, Prop. 8: "= (portion immersed) : (**rest of solid**)", where the argument needs
  "(whole solid)" (cf. PDF 482, 484).
- PDF 476, Prop. 10: "meeting BA in A₂ bisect BA in A₃" — no comma after A₂ at the line end.
- PDF 482, Prop. 10 (II): "Take F on **LV** so that PF = 2FV" (PV would be expected);
  confirmed at 600 dpi.
- PDF 484, Prop. 10 (III. a): "the base of the other passes through **Q**, a point nearer
  to A than B is" — no subscript visible at 600 dpi (Q₁ would be expected).
- PDF 489, Prop. 10 (V.): "the segments BPQ, **BP₁q** are equal and similar" (BP′q would
  be expected).

## Faint marks (not questions)

- PDF 469, "or along oc equal to ½ ao" and PDF 472, "ar = 3/2 ao": the denominators are
  broken in the print; read as 2 (forced by ar = 3/2 ao).
- PDF 480 footnote, "ERR₁O, parallel to the axes": a small mark below the line between
  "parallel" and "to"; taken for a speck, not a comma (comment in the source).

## Nothing unreadable.

## Renumbered divisions

None.

## Conventions to add

- The companion of the stacked "= or >" sign: "= or <" (PDF 465, 468), written
  `\mathrel{\substack{=\\ \text{or}\,\lt}}`.
- Displays inside footnotes: `<m>\displaystyle …</m><!-- display in the original -->`
  (ch3 already does this; this entry follows it).
- Prop. 10's parenthesised bold run-in heads as `paragraphs` with the bare word as title.
- A squared line with subscripted letters as `Q_1Q_3{}^2`.
