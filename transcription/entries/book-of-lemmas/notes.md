# Notes: Book of lemmas (entry `book-of-lemmas`)

Printed pages 301–318, PDF pages 493–510. File: `source/entries/book-of-lemmas.ptx`.
Manifest: `manifest.md` in this folder.

## What was done

- Pass 1: read the OCR (`./scan pagetext 493 510`) beside every page image; wrote the manifest
  (15 propositions, 15 figures, no numbered equations, no divisions).
- Figures: cropped by hand with `./scan crop`, boxes set from `./scan lines` (points) and
  checked with zooms of the same boxes (zoom pixels = points × 150/72). Figures 1, 2, 8, 9, 10,
  11 and 15 were recropped after a first box clipped a label or caught a text line.
  Note for later jobs: the page image as displayed to me for PDF 495 was rescaled, so
  boxes read off the displayed image were wrong there; the `lines` output is reliable.
- Pass 2: prose from the OCR checked against the page image; all mathematics read from the
  page image, with zooms of the dense places (PDF 494 fn, 495 fn, 499, 500, 502 fn, 504 fn,
  505, 507, 508, 509).
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count, page by page (main text), matches the scan:
  493: 4, 494: 4, 495: 0, 496: 10, 497: 1, 498: 3, 499: 0, 500: 6, 501: 0, 502: 7, 503: 4,
  504: 4, 505: 7, 506: 9, 507: 2, 508: 7, 509: 9, 510: 3.

## Structure

- Each "Proposition N." is a `proposition` block (`book-of-lemmas-prop-N`) whose `statement`
  is the italic enunciation. No "Proof" is printed, so the argument follows as plain
  paragraphs, not a `proof`. PreTeXt prints the chapter-prefixed number; the printed
  "Proposition N" is in each `Original` comment.
- Heath's bracketed remarks (PDF 493, 499, 505–506) are ordinary paragraphs, brackets kept.
- Figures have no captions in the original: each `figure` has an empty `caption` and a
  `description`. Widths are the crop's share of a text block of about 282 pt.
- PDF 510: a short horizontal rule separates "Therefore EM = AO." from the closing paragraph
  ("Moreover DE = DO; …"). PreTeXt has no rule element there; it is recorded in a comment.

## Judgments for the reviewer

1. **Displays in footnotes (PDF 495, 498, 500, 501, 504, 508).** PreTeXt's schema refuses `md`
   (and `p`, `figure`) inside `fn` (checked with `./scan validate`). Each footnote display is
   therefore an inline `<m>` preceded by `<!-- displayed in the original -->`; a footnote's
   paragraph breaks are marked `<!-- new paragraph in the original -->`. This departs from
   the rule that a display is `md`; it is the only valid choice that keeps the footnote a
   footnote. Proposed as a convention (below).
2. **Figure inside a footnote (PDF 500).** Footnote † to Prop. 6 contains a figure (the chain
   of circles in the arbelos) and runs on to the foot of PDF 501. The text stays in the `fn`;
   the figure (`book-of-lemmas-fig-7`) is placed after the paragraph that carries the mark,
   with a comment in both places.
3. **Footnote marks after a display (PDF 504 Prop. 10, 506 Props. 12 and 13, 508 Prop. 15).**
   The mark is printed inside the displayed formula ("BH = HD*.", "(a right angle)*.",
   "CN = DM†.", "(radius of circle)*."). `fn` is not allowed in `md`, so the `fn` follows the
   `md` in the same paragraph, with a comment saying where the mark is printed.
4. **Prop. 4 enunciation (PDF 496).** The mark is inside the quotation ("ἄρβηλος*”"); `fn` is
   not allowed inside `q`, so the quotation uses `<lq/>`…`<rq/>` (as in ch1).
5. **Prop. 3 enunciation (PDF 495).** "BQ, BD shall be equal*." is set on a line of its own,
   centred; it is words, not a formula, so it stays in the paragraph (comment in the source).
6. **Lead words beside displays.** Lines such as "Therefore      PQ = PD," are written as
   the word in the paragraph followed by an `md`. PDF 505: "By addition, ∠POQ + ∠PRQ = …" starts
   at the paragraph indent and runs on with no gap, so it is kept inline; "And, by hypothesis,
   ∠PRQ = …" (tabbed out) is a display.
7. **PDF 502, Prop. 9.** "(sum of arcs CF, EA, AD) = (arc of a semicircle)." is broken over two
   lines only because the figure stands beside it; one `mrow`.
8. **PDF 506, Prop. 13.** "And, by parallels, since BO = OA, BK = KM." — the two equations are
   set as two display lines, "since" beside the first; written as "since" + a two-row `md`.
9. **Greek α (PDF 495, footnote).** The letter in "sin² α/2", "cos α", "cot α/2" is the open
   loop with no stem: α (`\alpha`), as the conventions describe. λ (PDF 500 fn) is unambiguous.
10. **PDF 508, quote marks inside mathematics.** "(area of ‘salinon’)" is inside a display, where
    `<sq>` cannot go; the curly quotes are typed as characters inside `\text{}`.
11. **PDF 508, footnote.** The OCR's "DII" is "DH" with a heavy H (zoomed); read as DH.
12. **Small capitals.** "MS." (PDF 495 fn), the Roman numerals in "Eucl. II. 10" (PDF 507),
    "Eucl. XIII. 9" (PDF 510) and Cantor "I. p. 285" (PDF 507 fn) are small capitals; written in
    ordinary capitals.
13. **Titles.** `pubtitle` for *Liber Assumptorum*, *Gesch. d. Mathematik*, *On Contacts*,
    Ptolemy's μεγάλη σύνταξις and Apollonius' νεύσεις (PDF 506 fn, a book title there); not
    for νεύσεις as the name of a kind of problem (PDF 502 fn). *Measurement of a circle*
    (PDF 495 fn) is an `xref` to `measurement-circle`, as ch1 does for entries of this book.
14. **Speck (PDF 508).** A small mark above "=" in "∠ABD = ∠DBC" is a speck; ignored.

## References

- Internal: "by Prop. 1" (PDF 497, 499) → `xref` to `book-of-lemmas-prop-1`.
- To other entries: `measurement-circle` (PDF 495 fn, with an XREF comment for Prop. 3 there);
  `ch2` "Chapter II" (PDF 496 fn, 507 fn, with an XREF comment for the note on the *Liber
  Assumptorum*); `ch5` "Chapter V" (PDF 502 fn).
- Nothing renumbered: no divisions in this entry.

## Looks wrong in the original (kept as printed, each zoomed)

- PDF 505: "∠PRQ = ∠TPR + TQR" — no angle sign before TQR.
- PDF 505: "∠POQ + ∠PRQ = ∠TPR + OQR" — no angle sign before OQR.
- PDF 509: "∠ODM = 2/5 (right angle) = AOD;" — no angle sign before AOD.

OCR errors corrected from the image (not misprints): "AKH" → AEH (PDF 499), "DOB" → DCB and
"∠BOD" → ∠BCD (PDF 509), "ZB@Q" → RBQ (PDF 505), "TN" → TM (PDF 506 fn), and many letters
in formulas.

## Unreadable

Nothing.

## Conventions to add

- **Rectangle dot** ("AB . AN", "AC . CB = AB . HE"): `\cdot`.
- **Displays in footnotes:** inline `<m>`, preceded by `<!-- displayed in the original -->`
  (schema refuses `md` in `fn`); paragraph breaks in a footnote marked by a comment.
- **Footnote mark printed inside a display:** `fn` right after the `md`, with a comment.
- **Words inside formulas** ("(two right angles)", "(arc AD)", "(sum of semicircles on AN, NB)"):
  `\text{...}`, letters of points outside the `\text`.
- **Small fractions** (3/2, 2/5, 6/19): `\frac{a}{b}`.
- **Angle sign** ∠: `\angle`.

## Effort

One session: pass 1 and cropping about a third, pass 2 most of the rest, validation and
notes the remainder.
