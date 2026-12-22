# Manifest: Book of lemmas (entry `book-of-lemmas`)

Printed pages 301–318, PDF pages 493–510. Root element `chapter`, `xml:id="book-of-lemmas"`.
Entry before: `floating-bodies-2` (ends PDF 492). Entry after: `cattle-problem` (begins PDF 511).
Page 301 (PDF 493) begins with the heading "BOOK OF LEMMAS."; page 318 (PDF 510) ends the
entry (the rest of that page is blank).

## 1. Front matter

Heading only: "BOOK OF LEMMAS." (capitals), followed by a short rule. Title kept as
`Book of lemmas` (the placeholder's form, which matches the survey and the book's other
titles in sentence case). No other front matter.

## 2. Divisions

None. The chapter is a run of fifteen propositions, each headed in bold "Proposition N.",
with no subdivisions. Each proposition is a `proposition` block directly in the chapter;
its argument follows as plain paragraphs (no "Proof" is printed, so no `proof`).

## 3. Numbered items

| Original | PDF page | class | id |
|---|---|---|---|
| Proposition 1 | 493 | proposition | book-of-lemmas-prop-1 |
| Proposition 2 | 494 | proposition | book-of-lemmas-prop-2 |
| Proposition 3 | 495 | proposition | book-of-lemmas-prop-3 |
| Proposition 4 | 496 | proposition | book-of-lemmas-prop-4 |
| Proposition 5 | 497 | proposition | book-of-lemmas-prop-5 |
| Proposition 6 | 499 | proposition | book-of-lemmas-prop-6 |
| Proposition 7 | 501 | proposition | book-of-lemmas-prop-7 |
| Proposition 8 | 501 | proposition | book-of-lemmas-prop-8 |
| Proposition 9 | 502 | proposition | book-of-lemmas-prop-9 |
| Proposition 10 | 503 | proposition | book-of-lemmas-prop-10 |
| Proposition 11 | 504 | proposition | book-of-lemmas-prop-11 |
| Proposition 12 | 505 | proposition | book-of-lemmas-prop-12 |
| Proposition 13 | 506 | proposition | book-of-lemmas-prop-13 |
| Proposition 14 | 507 | proposition | book-of-lemmas-prop-14 |
| Proposition 15 | 508 | proposition | book-of-lemmas-prop-15 |

No numbered equations: no display in the entry carries a label. All displays are
unnumbered `md`.

Internal references: "by Prop. 1" (PDF 497, 499) → `book-of-lemmas-prop-1`.

External references: "Prop. 3 of the *Measurement of a circle*" (PDF 495, fn) →
`measurement-circle` + XREF comment; "the Introduction, Chapter II" (PDF 496, 507, fn) →
`ch2` + XREF comment for the note on the *Liber Assumptorum*; "the Introduction,
Chapter V" (PDF 502, fn) → `ch5`. Euclid and Pappus references are to outside works: text.

## 4. Numbering

Book numbering (publication file): blocks level 2, so the propositions print with the
chapter prefix; the printed "Proposition N" is kept in the `Original` comment.
Figures distinct, unnumbered in the original (no captions).

## 5. Macros and notation

Angle sign ∠ → `\angle`; ratio `:`; the rectangle dot "AB . AN" → `\cdot`; fractions
`\frac`; Greek α (Prop. 3 fn), λ (Prop. 6 fn). No new macros.

## 6. Bibliography

None (references to Pappus, Ptolemy, Cantor, Euclid are inline in footnotes).

## 7. Figures

15 figures, none captioned, cropped by hand (`./scan crop`), boxes in points:

| K | PDF | Prop. | box (x y w h) | width % |
|---|---|---|---|---|
| 1 | 493 | 1 | 104 312 128 127 | 45% |
| 2 | 494 | 2 | 115 321 130 103 | 46% |
| 3 | 495 | 3 | 90 130 152 96 | 54% |
| 4 | 497 | 4 (arbelos) | 66 88 200 130 | 71% |
| 5 | 498 | 5 | 67 111 228 157 | 81% |
| 6 | 499 | 6 | 70 330 200 126 | 71% |
| 7 | 500 | footnote † to Prop. 6 (chain of circles) | 88 418 185 110 | 66% |
| 8 | 501 | 8 | 90 233 160 135 | 57% |
| 9 | 502 | 9 | 200 266 120 126 | 43% |
| 10 | 503 | 10 | 92 234 160 125 | 57% |
| 11 | 504 | 11 | 204 193 110 120 | 39% |
| 12 | 505 | 12 | 90 241 160 122 | 57% |
| 13 | 506 | 13 | 209 283 108 125 | 38% |
| 14 | 507 | 14 (salinon) | 82 242 172 162 | 61% |
| 15 | 509 | 15 | 52 113 228 123 | 81% |

Widths: crop width over a text block of about 282 pt.

## 8. Render risks

Polytonic Greek in footnotes (ἄρβηλος, μεγάλη σύνταξις, νεύσεις, περὶ ἐπαφῶν, σάλινον).
Curly single quotes inside `\text{}` in one display (PDF 508).

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept as printed)

- PDF 505: "∠PRQ = ∠TPR + TQR" and "∠POQ + ∠PRQ = ∠TPR + OQR": no angle sign before TQR, OQR.
- PDF 509: "∠ODM = 2/5 (right angle) = AOD;" no angle sign before AOD.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1897 book).
