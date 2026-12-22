# Notes: On spirals (entry `spirals`)

Printed pp. 151-188, PDF 343-380. The entry runs from its heading at the top of PDF 343 to
the end of PDF 380; the next entry begins on PDF 381.

## What was done

- Pass 1: OCR text of PDF 343-380 read beside every page image; manifest written
  (`manifest.md`).
- Pass 2: `source/entries/spirals.ptx` written page by page. Prose from the OCR checked
  against the page images; every display and every relation sign read on a 300-dpi zoom
  (zooms kept in `zoom/`); Greek in the footnotes and definitions read at 400-500 dpi.
- Figures: 20 crops, `assets/spirals-figure-1` ... `-20`, each opened after cropping and
  recropped where it caught text from the page (figs. 1, 2, 3, 4, 6, 8, 9, 10, 13, 17,
  18, 19, 20). Not redrawn. Captions empty (none printed); each has a description.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Structure

- The letter to Dositheus has no heading: plain paragraphs at the head of the chapter
  (first one `spirals-letter`), within `<lq/>` ... `<rq/>` as printed.
- Propositions 1-28 are `proposition`. Combined headings ("Propositions 16, 17",
  "18, 19", "21, 22, 23", "25, 26, 27") are one block each, as `conoids-spheroids` does
  (`spirals-prop-16-17`, `-18-19`, `-21-23`, `-25-27`). The printed heading is in the
  `Original` comment; PreTeXt numbers the blocks in its own run.
- Corollaries: Prop. 10 Cor. 1 and 2 (titled "1", "2", as `sphere-cylinder-1` does),
  Prop. 11 Cor., Prop. 15 Cor., Props. 21-23 Cor.
- DEFINITIONS (after Prop. 11, PDF 357-358): a titled `paragraphs` with an `ol` of 7
  items (`spirals-def-1` ... `-7`), as `sphere-cylinder-1` does. Bold terms are `term`.
- Hand-tagged displays (`\tag{}`), each with an `xml:id` used by the references:
  Prop. 11 (1), (2), (3); Props. 16, 17 (1); Props. 25-27 (1), (2), (α), (β); Prop. 28
  (1), (2).
- Arguments after a proposition are plain paragraphs (no `proof`; none is printed).

## Renumbered divisions

None. (The combined propositions are blocks, not divisions. A reference elsewhere in the
book to "On Spirals, Prop. 10/11" etc. can point to `spirals-prop-10`, `spirals-prop-11`;
one to Prop. 16, 17, 18, 19, 21, 22, 23, 25, 26 or 27 to the combined block's id.)

## References

- Within the entry, every "Prop. N", "Prop. N, Cor." and equation label is an `xref`
  with `text="custom"` and the printed words. Props. 16, 18, 25, 26, 27 point to the
  combined block.
- The bracketed "[Prop. 14]" etc. printed at the right of a display are set after the
  display, with a comment, as in `conoids-spheroids` (an xref cannot go in a display).
- To other entries (printed words + `XREF` comment, per the job's rule):
  PDF 344 fn, "On the Sphere and Cylinder, II. 5" (sphere-cylinder-2, Prop. 5);
  PDF 345 fn, "II. 8" (sphere-cylinder-2, Prop. 8);
  PDF 354, "p. 107–9" (conoids-spheroids-lemma-2) and "p. 109" (conoids-spheroids-l2-cor-1).
- PDF 352 fn, "See the Introduction, chapter v." : `xref` to the whole entry `ch5`.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 368 (Props. 21-23): the arcs are printed "*Bp′, bBq′, pQr′, qRc′*"; the arc of
  radius *OP* would be *bPq′*. Zoomed at 600 dpi: the page prints *bBq′*. Comment in the
  source.
- PDF 370 (Prop. 24): "R₁ must be either greater or less than C₁." The proof is about
  ⅓C₁; the page prints *C₁* (zoomed). Comment in the source.
- PDF 345 footnote †: "This should be presumably 'the conoid,' not 'the cone.'" is
  Heath's own remark on the text; nothing to keep.

## Judgments for the reviewer

- PDF 358: the footnote mark * is printed twice, after **origin** (Def. 2) and after
  **initial line** (Def. 3), with one footnote that speaks of both terms ("respectively").
  The note is attached to the first mark; the second is recorded in a comment.
- PDF 359: the footnote mark of Prop. 13 is printed inside the display "OP + OQ > 2OK*".
  The note is hung right after the display (no footnote can go in mathematics), as
  `book-of-lemmas` does.
- PDF 360: Prop. 15 Cor. is printed in roman; inside a `corollary` statement PreTeXt
  sets it italic. Left plain, with a comment (the same face question as the review of
  `conoids-spheroids` Prop. 10).
- PDF 370: Props. 21-23 Cor. begins in roman ("Since the area ... it follows that") and
  its results (1), (2) are italic; all is in the statement (italic in the build).
  Comment in the source.
- PDF 370: the bracket after Prop. 24 is roman with an italic clause; the clause is `em`.
- PDF 375: Props. 25-27 have three enunciations, each introduced by a roman bracketed
  label "[Prop. 25.]" etc.; they are one statement in three paragraphs, the labels `em`
  so that they come out upright in the italic statement (as `sphere-cylinder-1` does).
- PDF 366 (Prop. 20 II), PDF 377-378: quotation marks inside displays ("measured
  'forward'", "('second circle')", "('third circle')", "('first circle')") are typed
  characters ‘ ’ in `\text{}`, since `sq` cannot go in mathematics. Recorded in comments.
- PDF 362, 372, 378: the vinculum in "(n − 1 . p + arc DLP)", "(n − 1 . C + sector KLP)"
  and "(n − 1th circle)" (a bar over n − 1) is `\overline{n - 1}`.
- PDF 356-357: the two-line braces "+ A₁ {...}" of Prop. 11. On PDF 356 the braces are
  of text height and are set as `\{` at the start of one line and `\}` at the end of the
  next; on PDF 357 they are tall two-line braces, set as `\left\{\begin{array}...\right\}`.
- Displays introduced by a word at the left margin ("Then", "whence", "or", "and") are
  set with `intertext` or with the word before the `md`, as the neighbouring entries do.
- Dotted leaders before equation labels ("...(1)") are `\dots` runs before the `\tag`.
- Punctuation after a tag ("(2),", "(1).") is not kept; comments say so where it differs.
- PDF 376: the two circles (the figure of the proof and the separate circle with the
  sector σ) are one crop, `spirals-figure-19` (the survey lists it as "Two figures").
  On PDF 369 the two figures are cropped separately (`-14`, `-15`).
- "sesqui-/alterate" (PDF 345, line end) is joined as "sesquialterate"; "every-/thing"
  (PDF 343) as "everything"; "circum-/ference" etc. likewise.
- Small capitals ("ARCHIMEDES to Dositheus", "COR.", "DEFINITIONS") are set in ordinary
  case, per the skill.

## Greek (read at 400-500 dpi)

PDF 343 fn τέλος δὲ ποθεσόμενα, τέλους, τέλους δὲ ποτιδεόμενα; PDF 344 fn τὸ δοθὲν τμᾶμα
σφαίρας τῷ δοθέντι τμάματι σφαίρας ὁμοιῶσαι; PDF 345 fn (λόγον) μείζονα ἢ ἡμιόλιον τοῦ,
ὃν ἔχει κ.τ.λ.; PDF 349 fn κείσθω, νεύουσα, νεῦσις; PDF 351 fn νεύουσαν ἐπὶ; PDF 352 fn
νεύουσαν, νεῦσις; PDF 357 ἕλιξ; PDF 358 ἀρχά, ἀρχὰ τᾶς περιφορᾶς, προαγούμενα, ἑπόμενα.
The accents of ποθεσόμενα (PDF 343) are small in the print; worth a second look.

## Latin/Greek letter checks

σ (sector, PDF 375-380) is clearly the Greek letter; α, β labels on PDF 378-379 are Greek.
No a/α or v/ν ambiguity arose.

## Unreadable

Nothing.

## Conventions to add

- Typed quotation marks inside a display, where `sq` cannot go: `\text{‘...’}`.
- A vinculum over a term ("n − 1 . p") is `\overline{n - 1}`.
