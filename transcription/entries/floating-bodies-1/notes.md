# Notes: On floating bodies, Book I (`floating-bodies-1`)

Printed pages 253–262, PDF 445–454. From the heading on PDF 445 to the last line of PDF 454;
Book II begins on PDF 455.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 445 454`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; formulas read from the page
  images, the displays and inline fractions zoomed at 300 dpi (PDF 451, 452, 453), the
  footnotes zoomed (PDF 452). Seven figures cropped (`assets/floating-bodies-1-figure-1` …
  `-7`), each checked on a zoom of the same box; figures 4 and 7 re-cropped to leave out a
  line of text caught at the top. Each figure has a `description`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts

- 2 postulates (`paragraphs`), 9 `proposition` blocks, 7 figures, 2 footnotes.
- Displays per page: 452: 1 (three lines, intertext "or" and "whence"); 453: 1 (three lines,
  intertext "whence, since"); 454: 1. Pages 445–451 have none. The fractions
  `\frac{w_1}{W}\cdot F_1` (451), `\frac{w_2}{W}\cdot F_2` (452), `\frac{w_1}{W}\cdot V_1`,
  `\frac{w_2}{W}\cdot V_2` and the closing `\frac{F_2-F}{F-F_1}` (453) are set inside the
  sentence in the original, sometimes at the start of a line, and are kept inline.

## OCR errors corrected from the image (not misprints)

"«"/"o" for "a" in italic statements, "surfuce", "vest" for "rest", "wnto", "flurd",
"fur", "vn 1t", "awis vs", "Jorced tnto" (italic statements, PDF 445–453); "HFHG" for
*EFHG* and "ZBCF" for *EBCF* (PDF 447, zoomed); "ZBF" for *EBF* (PDF 446, confirmed by the
figure); "ZGHF" for *EGHF* (PDF 449); "4"/"A4"/"04" for *A*/*OA*; "P@"/"P()" for *PQ*;
"ke" for "be" (PDF 448); "(7," for *G* (PDF 451); "¥,", "#", "TV", "T" for *F₁*, *F*, *W*
(PDF 451–452); "(8)" for "(3)" (PDF 452); "Tt" for "It" (PDF 454).

## Looks wrong in the original (kept as printed)

- PDF 454: the entry ends with a comma ("…to the surface of the fluid,"), the proof of
  Prop. 9 being mutilated; kept, with a comment.

## Judgments for the reviewer

1. **Postulates** (PDF 445, 453): printed with an italic run-in heading "Postulate 1." /
   "Postulate 2." on its own line and the text in quotation marks. Transcribed as
   `paragraphs` titled "Postulate 1"/"Postulate 2" (ids `-post-1`, `-post-2`) holding a `p`
   with `<q>`, so the printed word "Postulate" and its number are kept and the propositions
   keep PreTeXt numbers equal to the printed ones. An `axiom` would print "Axiom" and shift
   the proposition numbers; equilibrium-planes-1 likewise kept its postulates out of the
   block counter. Reviewer may prefer the axiom class.
2. **Heath's note on the crown** (PDF 451–453): set off by a short rule before
   "[This proposition…" and another after "…viz. F₂−F/F−F₁.]". The brackets are kept as
   printed text, across six paragraphs; the rules are recorded in comments only.
3. **"(cf. Introduction, Chapter I.)"** (PDF 451): an `xref` to `ch1` with the printed words
   as custom text.
4. **"[Prop. 6]"**, **"Prop. 3"** (PDF 449, 451): `xref`s to this entry's propositions.
5. **Displays with intertext** (PDF 452, 453): "It follows that" ends the paragraph's text
   and the display follows inside the same `p`; "or", "whence", "whence, since" are
   `intertext`, as the original sets them at the left margin of each line.
6. **PDF 454 display** "FG : GH = (volume of immersed portion) : (rest of solid)." is set
   on its own line, so a one-line `md` with `\text{}`; "Join OH." continues the paragraph.
7. **Figures 5 and 6** (PDF 450, 451) each hold two or three separate drawings under no
   caption; each is one image, as the survey's single figure entry has it.
8. **Raised dot** in `\frac{w_1}{W}\cdot F_1` and the like: `\cdot`.
9. **Footnote marks**: "*" after "(written probably about 500 A.D.)" and "†" after
   "Vitruvius" (PDF 452). In footnote *, "Prolegomena" is roman on the page and is not a
   `pubtitle`; the small-capital numerals "II.", "IX." are written in capitals.
10. **"con-/struction"** (PDF 449, line break) joined as "construction".

## Renumbered divisions

None.

## Conventions to add

- Postulates with a run-in heading are a `paragraphs` titled "Postulate n" (see judgment 1),
  if the reviewers agree.
- The raised multiplication dot between a fraction and a letter: `\cdot`.

## Unreadable

Nothing.
