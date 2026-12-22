# Notes: Measurement of a circle (`measurement-circle`)

Printed pages 91-98, PDF 283-290. Entry runs from the heading "MEASUREMENT OF A CIRCLE."
(PDF 283) to the end of PDF 290; PDF 291 begins "On conoids and spheroids".

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against the page images sentence by sentence; every
  display read from 300-dpi zooms (`zoom/p284-a` … `zoom/p290-c`), one relation sign
  (PDF 284) at 600 dpi. Three figures cropped (`assets/measurement-circle-figure-1..3`).
- Pass 3: `./scan validate` clean, every reference has its target. Not built (worker's job).

## Structure and markup choices (for the reviewer)

- **Propositions** 1-3 are `proposition` blocks holding only the italic enunciation; the
  argument follows as plain paragraphs (no "Proof" is printed). PreTeXt prints them with
  its chapter-prefixed number; the printed number is in the `<!-- Original -->` comment.
- **Parts "I." / "II."** of Props. 1 and 3 are run-in Roman numerals at the head of a
  paragraph, kept as words.
- **Equation labels** (1)-(8) in Prop. 3 part I and (1)-(7) in part II restart, so all are
  hand tags `\tag{n}`; ids `measurement-circle-equation-i-N` and `-ii-N`. Multi-line
  displays carry the tag on the relevant `mrow` (PDF 286 (5), 287 (7), 289 (3), (5)). A
  reviewer should confirm in the PDF build that `\tag` inside a multi-row unnumbered `md`
  sets correctly.
- **Dotted leaders** before the tags are typography, not transcribed. A comma or period
  printed after a tag ("(1),", "(2).") is set inside the mathematics before the tag.
- **Leading words** ("Then", "and", "Hence", "so that", "Therefore", "whence", "while") that
  the page sets at the left margin of a display line are prose before the `md`; a display
  interrupted by such a word is split into separate displays.
- **References inside mathematics**: "by (3) and (4)", "by means of (7) and (8)", "by (1)
  and (2)", "by (5) and (6)" stand inside bracketed display lines (PDF 286, 287, 289) and
  are `\text{}`, so not links (math cannot hold an `xref`). References in prose are
  `xref text="custom"` to the tag: PDF 286 "[by (1) and (2)]", PDF 287 "[corresponding to
  (3) and (5) above]", PDF 290 "It follows from (7)".
- "[Eucl. VI. 3]" (PDF 286, 288) is set in the display as `\qquad\text{[Eucl. VI. 3]}`,
  standing at the right as printed.
- "before Proposition 3" (PDF 285) is an `xref text="custom"` to Prop. 3; "the
  Introduction, Chapter IV" (PDF 285) is an `xref text="custom"` to `ch4`.
- Heath's square brackets (steps not in the Greek text) are kept exactly where printed,
  including an opening bracket in prose and its closing bracket in a display ("[It follows
  that … : 23409.]", PDF 287; "[Then … : AE.]", PDF 286; "[Now the angle … (a right
  angle).]", PDF 290 across two paragraphs).
- The bracket of the middle line on PDF 288 is a tall bracket around a fraction:
  `\left[\lt 3 + \frac{…}{…}\right]`.
- Mixed numbers as `591\tfrac{1}{8}`; inside a built-up fraction as `4673\frac{1}{2}`.

## Figures

Unnumbered and uncaptioned in the original; each a `figure` with an empty `caption` and a
description. Crops (box in points): PDF 283 `45 249 275 148` (circle with squares and
triangle K), PDF 286 `20 250 300 178` (tangent at A with lines from O), PDF 288
`45 291 272 138` (semicircle). Edges of the crops should be checked in the build.

## Looks wrong in the original (kept as printed)

- PDF 284: "Therefore TG > GA / > GH." The second line's sign is plainly > at 600 dpi
  (`zoom/p284-sign.png`); GA = GH as tangents from G, so the chain is read as TG > GH.
  Not a misprint of the chain form; kept.
- PDF 288: "[< 3 + 667½/4672½]" has 4672½ in the denominator where the line above has
  4673½; that is the page's reading (and Archimedes' own step), kept.
- PDF 290: "one-fortyeighth" printed as one word; kept.

## Unreadable

Nothing.

## Faint or doubtful marks

None that changes the sense.

## Renumbered divisions

None (no divisions).

## Conventions to add

- Hand tags for equation labels that restart within a proposition (Prop. 3 parts I and II):
  `\tag{n}`, ids `<entry>-equation-<part>-<n>`.
- Mixed numbers: `591\tfrac{1}{8}` in text and displays, `\frac{1}{2}` inside a built-up
  fraction.
- Angle sign ∠ before three letters: `\angle`.
- Euclid citations at the right of a display line: `\qquad\text{[Eucl. VI. 3]}`.

## Display counts (page / displays in file)

284: 1 · 285: 0 · 286: 11 · 287: 11 · 288: 5 · 289: 12 · 290: 7. Each matched against the
page.
