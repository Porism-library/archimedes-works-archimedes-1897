# Notes: On the sphere and cylinder, Book II (sphere-cylinder-2)

PDF 248–282 (printed pp. 56–90). File: `source/entries/sphere-cylinder-2.ptx`.

## What was done

- Pass 1: read the OCR text of PDF 248–283 and every page image; manifest in `manifest.md`.
- Pass 2: transcribed the whole entry, from the heading on PDF 248 to the end of p. 90 (PDF 282). The prose comes from the OCR, checked against the page image. All the mathematics was read from 300-dpi zooms (`zoom/`), and the Greek from zooms at 487–600 dpi. I followed the markup of the finished Book I (`sphere-cylinder-1.ptx`): `proposition`/`corollary` blocks, `\cdot` for the printed product dot, `\amp`-aligned continuation lines, and `\tag{n}` with an `xml:id` on the tagged `mrow`.
- Cropped 15 figures (`assets/sphere-cylinder-2-figure-1` … `-15`), each in an uncaptioned `figure` with a description. I checked the crop on PDF 249 by eye. The others used the same point coordinates, read off the page images.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Judgments for the reviewer

- **"(Problem.)"** after "Proposition 1, 3, 4, 5, 6, 7": kept as the proposition's `title` "Problem", so the build shows "Proposition N.M (Problem)". (PDF 249, 253, 254, 271, 274, 276)
- **Run-in and line headings** (Analysis, Synthesis, διορισμός, Proof of διορισμός, Note, Dionysodorus' solution, Diocles' solution, Alternative proof of the latter property) are titled `paragraphs`. A chapter cannot mix sections with blocks, and the Note/Eutocius material sits between Props. 4 and 5. Heath's long bracket ("[For the sake of completeness … relations.]", PDF 264–271) opens in a plain `p` before Dionysodorus and closes at the end of Diocles' synthesis.
- **"(a)" beside "(β)"**, PDF 257: in the synthesis of Prop. 4 the first step is printed "(a)" with an italic Latin *a* (closed bowl with stem, the same glyph as "(a)" on PDF 255 and 279), and the second step is "(β)". Kept as printed: (*a*), (β). This may be a misprint for (α); please check the zoom `zoom/p257a.png`.
- **Footnotes inside a quotation** (PDF 256): the mark * comes after "end", inside the quotation “… at the end*.” PreTeXt allows no `fn` inside `q`, so the footnote hangs right after the closing quotation mark.
- **Displays in a footnote** (PDF 269): the footnote sets two formulas on lines of their own ("QV² : PV.P′V = PP′ : p," and "QV² : PV.P′V = p : PP′. [Apollonius I. 21]"). PreTeXt allows no `md` in `fn`, so they are inline `m`, with comments.
- **Footnote marks after displays** (PDF 269, 270, 278): the * is printed at the end of a display, and the `fn` follows the `md`.
- **Brace** (PDF 272): the three proportions, joined by a right brace and followed by a comma, are one `mrow` with `\left.\begin{aligned}…\end{aligned}\right\},`. On PDF 267, the three relations (α), (β), (γ) are joined by a brace before their dotted leaders and tags. There they are three tagged `mrow`s, and a comment records the brace.
- **"Q. E. D."** (PDF 257): printed in small capitals at the right of the last line. It is set as `\text{Q. E. D.}` after `\qquad` on that line.
- **Bold "synthesis" mid-sentence** (PDF 277, "The **synthesis** proceeds thus."): marked `alert`, with a comment.
- **"therefore d′d is given."** (PDF 275): set on a line of its own, indented, but it is words, not a formula. Kept as prose in the same paragraph, with a comment.
- **Fig. 1 / Fig. 2** (PDF 280–281): the page prints three drawings with no labels. They are one crop (`figure-prop-9`), and the text's "Fig. 1", "Fig. 2" are `xref`s to it with the printed words.
- **ΤΥ in the Greek of the PDF 269 footnote**: the second letter is the curly-armed capital upsilon of this Greek fount (Diocles' lettering for PP′). Transcribed as Greek Τ, Υ.
- **Page reference** "noted on p. 77" (footnote, PDF 270) is an `xref` with text "p. 77" to the footnote on PDF 269 (`sphere-cylinder-2-fn-diocles-error`).
- **References to Book I** ("[I. 34, Cor.]", "[I. 42]", "[I. 42, 43]", "[I. 33, 34]", "[I. 44]", "[I. 34]") are written as printed with `<!-- XREF: sphere-cylinder-1, Prop. … -->`, following rule 4, even though Book I's ids exist (for example `sphere-cylinder-1-prop-42`). A reviewer may turn them into `xref`s.
- **Words beside displays** ("Now, since", "or", "whence", "Therefore", "i.e.") are prose before each `md`, as in Book I. Formulas printed inside a running line of text stay inline: PDF 271 "while P′V² = 2R′M²", PDF 273 "Again, since kg : HM = …", PDF 277 "Therefore HM : MA = DE : EF", PDF 281 "Also, since AB² = DE², AR = CD.".
- **Displays with text inside** ("the segment BAB′ = the cone HBB′", "(circle with radius AB)", "segmt.", "surface of") use `\text{}`. In Prop. 8's italic statement this text comes out upright.

## Looks wrong in the original (kept as printed)

- PDF 255, last line: "= AA′² : A′M², by means of (6)" has no full stop (zoom `p255c.png`). A comment records it.
- PDF 257: "(a)" followed by "(β)" (see above).
- PDF 268 and 271: the same proportion is printed "P′V : PV = R′M : MR" in the analysis and "PV : P′V = RM : R′M" in the synthesis. Both are kept, and both are consistent.
- PDF 282: "AR.RA′ + RA² > …" (RA², not AR²). The same quantity, as printed.

Nothing was unreadable.

## Faint marks

None that affect the reading.

## Conventions to add

- "(Problem.)" after a proposition heading → `title` "Problem" on the `proposition`.
- Greek equation labels → `\tag{\alpha}`, `\tag{\beta}`, …; references `<xref text="custom">(<m>\alpha</m>)</xref>`.
- Letter-spaced Greek heading "διορισμός." → a `paragraphs` title `<foreign xml:lang="grc">διορισμός</foreign>`.
- Abbreviated words inside formulas ("segmt.", "rect.", "rad.", "diam.") → `\text{segmt. }` and so on.
- A displayed set of proportions joined by a right brace → `\left.\begin{aligned}…\end{aligned}\right\}`.

## Renumbered divisions

None.
