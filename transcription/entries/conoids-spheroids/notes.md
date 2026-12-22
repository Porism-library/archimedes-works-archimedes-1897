# Notes: On conoids and spheroids (entry `conoids-spheroids`)

Printed pages 99–150, PDF pages 291–342. File: `source/entries/conoids-spheroids.ptx`.
Manifest: `manifest.md` in this folder.

## What was done

- Pass 1: OCR (`./scan pagetext`) read beside every page image; manifest written (no divisions,
  2 lemmas, 25 proposition blocks covering Props. 1–32, 7 corollaries, 19 figures, 15 footnotes,
  20 hand-tagged equation labels).
- Figures: cropped by hand (`./scan crop`), boxes from `./scan lines` (points) and checked with
  a zoom of the same box. Note for later jobs: several page images as displayed to me (e.g.
  PDF 303, 312, 323) are not at the scale of the 150-dpi file, so boxes read off the displayed
  image were wrong; the `lines` output is reliable. Figures 2, 15 and 18 were recropped.
- Pass 2: prose from the OCR checked against the image; all mathematics read from the page
  images, with 300-dpi zooms of the dense places (PDF 298, 300, 301, 302, 303, 304 fn, 310, 312,
  323, 325, 331, 336, 337, 338, 340, 341, 342) and of every Greek word.
- Pass 3: `./scan validate` clean; every reference has its target. HTML/PDF not built (not this
  job's task).

## Structure

- No divisions. The "Introduction" (the letter to Dositheus, PDF 291–296) and "DEFINITIONS."
  (PDF 296–297) are titled `paragraphs` (`conoids-spheroids-introduction`,
  `conoids-spheroids-definitions`): the chapter holds blocks after them, so they cannot be
  sections without wrapping the propositions in a numbered section as well.
- The footnote on the heading "Introduction*" hangs on the first word, "Archimedes" (PDF 291).
- The quotation of Archimedes' preface opens before "Archimedes to Dositheus" (PDF 291) and
  closes after the Definitions (PDF 297); it spans paragraphs, so `<lq/>` … `<rq/>`.
- Bold defined words in the Introduction and Definitions are `<term>`; "frustum (τόμος) of a
  cylinder" (PDF 296) is two `term`s around the Greek, as the bold is printed.
- Each "Proposition N." heading is a `proposition`; grouped headings ("Propositions 13, 14.",
  "19, 20.", "21, 22.", "25, 26.", "27, 28, 29, 30.", "31, 32.") are one block each, with ids
  `conoids-spheroids-prop-13-14` etc. PreTeXt prints chapter-prefixed sequential numbers (lemmas
  and corollaries share the counter), so the printed numbers are only in the `Original` comments.
  References inside the entry to "Prop. 22", "Props. 27, 28", "Props. 29, 30", "Prop. 13" point
  at the grouped block, keeping the printed words as link text.
- No "Proof" is printed: arguments are plain paragraphs after the block.
- Props. 15 and 16 (PDF 318–320) have several italic enunciations, (1), (2), (3), each followed by
  its proof. Only (1) is in the block's `statement`; (2) and (3) are paragraphs with the italic
  words in `<em>`. Props. 3, 11 and 27–30 have their parts consecutive, so all are in the statement.
- Prop. 10 (PDF 313) has no separate enunciation: roman text with the propositions in italics.
  The whole is the block's statement, the italic phrases in `<em>`. (PreTeXt sets a statement in
  italics in print, so there the emphasis comes out upright: a reviewer may prefer otherwise.)
- Cor. 1 to the Lemma to Prop. 2 (PDF 301): the italic statement is followed by roman reasoning
  and then a further italic sentence "It follows from the proposition that … (2)". The corollary
  block holds the first part; the roman reasoning and the italic sentence (in `<em>`) follow as
  paragraphs.
- The Lemma to Prop. 2 has the title "to Proposition 2" (PreTeXt prints "Lemma N (to Proposition 2)");
  the centred "[On Spirals, Prop. 10.]" below the heading is the first paragraph of the statement.
- Lead words beside displays ("Therefore", "whence", "and", "or") are text before the `md`, or
  `intertext` between rows of one `md`, as in other entries.
- Bracketed references set at the right margin of a display line ("[Prop. 4]", "[Prop. 3 (1)]",
  "[Prop. 2]", "[Lemma preceding Prop. 1]", "[Props. 29, 30]") cannot be an `xref` inside math, so
  each follows its `md` as an `xref` in the paragraph, with a comment saying which line carries it
  (PDF 307, 316, 325, 331, 332, 338, 341). References to labels inside displays ("by (β) above",
  PDF 331, 332, 338) stay as text in the math.
- Displays in footnotes (PDF 304 footnote to "conics*") are inline `<m>` with
  `<!-- displayed in the original -->`, paragraph breaks as comments, following book-of-lemmas.
- Quotations containing a footnote mark (PDF 303 "elements of conics*.", 304 "in the conics*.")
  use `<lq/>`/`<rq/>`, since `fn` cannot go in `q`.
- Now (1) … (2) on PDF 317 is set with a hanging indent: an `ol marker="(1)"` inside the paragraph.
- The footnote mark * is printed twice on PDF 295 (end of (2) and end of (3)) for one footnote: the
  note is attached to the first, and the second mark is recorded in a comment.
- Figures without captions: empty `caption` and a `description`. Figures beside the text
  (PDF 319, 327) follow the paragraph they stand beside; the figure at the foot of PDF 316 follows
  the paragraph that runs over to PDF 317 (comment in the source).
- PDF 322: a short horizontal rule before the closing quotation "Having set out these
  preliminary propositions …" is recorded in a comment only.

## Displays

Every formula set on its own line is an `mrow` of an `md` (lines joined by lead words such as
"and", "or", "whence" share one `md` with `intertext`), except the displays of the footnote on
PDF 304, which are inline (see above). Pages with no displays: 291–296, 311, 314, 318–321, 326.
The displays were checked against the page as each page was written, line by line; I did not
make a separate tally afterwards, so a reviewer's count per page is still worth doing.

## Judgments for the reviewer

1. **PDF 304, footnote**: "pp. liii, 39" — the OCR read "89"; the zoom shows 39.
2. **PDF 309 / 310, Prop. 8**: ". This is possible" — a speck before "This" (not a character).
3. **PDF 332**: a stray ink mark at the left of "= S : (ap + p²)" — not transcribed (comment).
4. **PDF 336**: a speck just after the minus in "A′D . AD − ND . (A′D − AN)" — read as the minus
   alone (comment).
5. **PDF 338**: the plus in "R₁ + R₂" is worn — kept as + (comment).
6. **PDF 301 and 302**: the old vinculum "n − 1|²" and "a . n − 1 x" with an overline is written
   `\overline{n - 1}|^2` and `\overline{n - 1}\, x`.
7. **PDF 323**: the OCR has "Lot F" and "ZF"; the page has "Let EF" and "EF".
8. **PDF 324**: "whose axis is LM" (OCR "L.").
9. **Greek** (all zoomed): παραμάκεα, ἐπιπλατέα (291); ἅπτεται (292); περιέχων τὸ κωνοειδές,
   ποτεοῦσα τῷ ἄξονι, ἀπότμαμα κώνου (293); παραμᾶκες σφαιροειδές, ἐπιπλατὺ σφαιροειδές (294);
   ἐπιτάγματα, τόμος (296); εἴ κα...παρ᾽ ἑκάσταν αὐτᾶν παραπέσῃ τι χωρίον ὑπερβάλλον εἴδει
   τετραγώνῳ (302 fn); δῆλον (316 fn). "ποτεοῦσα" is as printed (the usual form would be
   ποτέουσα); kept.
10. **Signs**: every relation was read on the page; only <, >, = occur (no struck-through signs).
11. Line-end hyphens: "circum-scribed" (PDF 335) joined as "circumscribed" (the entry's spelling);
    "semi-diameter" (PDF 328) is hyphenated mid-line and kept, while "semidiameter" (same page,
    statement) is printed solid and kept.

## Looks wrong in the original

Nothing confirmed as a misprint on the page.

## Renumbered divisions

None (no divisions). The propositions take PreTeXt's chapter-prefixed numbers; the printed
numbers are in comments and in the link text of every reference.

## Conventions to add

- Grouped proposition headings ("Propositions 13, 14.") are one `proposition` with id
  `<entry>-prop-13-14`; references to either number point at it.
- A bracketed reference printed at the right of a display line follows the `md` as an `xref` in
  the paragraph, with a comment naming the line.
- Bold defined terms in the treatises' definitions are `<term>`.
- Equation labels that restart in each proposition are `\tag{\alpha}` etc., with ids
  `<entry>-pN-eq-alpha`.

## References into other entries

- `spirals` (Props. 10, 11), `sphere-cylinder-1` (I. 6, Lemma 1, preface), `quadrature-parabola`
  (Props. 17, 24), `ch3` (§§ 3, 4): `xref` to the entry with `<!-- XREF: … -->`.
- Other entries already point here: ch3 (Props. 3, 31, 32), ch7 (Props. 2, 4, 25, 26; the Lemma
  on pp. 107–9, PDF 299–301, now `conoids-spheroids-lemma-2`). Their XREF comments can now become
  `xref`s to `conoids-spheroids-prop-3`, `-prop-31-32`, `-prop-2`, `-prop-4`, `-prop-25-26`,
  `-lemma-2`, `-fig-15`.
