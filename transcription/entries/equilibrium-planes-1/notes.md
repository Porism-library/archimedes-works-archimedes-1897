# Notes: On the equilibrium of planes, Book I (`equilibrium-planes-1`)

Printed pages 189–202, PDF 381–394. From the heading on PDF 381 to the footnote at the foot
of PDF 394; Book II begins on PDF 395.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 381 394`); manifest in
  `manifest.md` (items, identifiers, figure boxes).
- Pass 2: prose from the OCR checked against the page images; every formula read from the
  page image, the dense displays zoomed at 300 dpi (PDF 382, 384, 385, 386, 389, 391, 393,
  394). Eleven figures cropped (`assets/equilibrium-planes-1-figure-1` … `-11`), each crop
  checked on a zoom of the same box; each has a `description`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts

- Postulates 1–7 (list items), 14 proposition blocks (Props. 6 and 7 are one block, as
  printed), 2 corollaries, 11 figures, 1 footnote.
- Display blocks per page: 384: 2 (the second with "But" as intertext, holding three printed
  lines); 385: 1; 386: 2; 389: 8 (the last with three lines; "Also … while, from above, …"
  is one block with intertext); 391: 5; 393: 2; 394: 3. Pages 381–383, 387, 388, 390, 392
  have none.

## OCR errors corrected from the image (not misprints)

Among others: "A4"/"4" for *A* throughout; "COF" for *CE* and "£H" for *EH* (PDF 384);
"AL" for *AE* (PDF 387, confirmed on a zoom); "OF" for *OE* in "will lie on *OE*" (PDF 393,
zoom); "04" for *CA* (PDF 391); "similurly" is "similarly" on the page (PDF 392, zoom);
"«"/"@" are the italic *a* of *(A + a)* (PDF 385–386, zoomed: closed bowl with a stem, so
Latin *a* per the conventions file, not α); "wncline", "jotning", "ts", "vs" are the OCR's
readings of italic words.

## Looks wrong in the original (kept as printed)

- PDF 383: "Cor 1." is printed without a period after "Cor" (Cor. 2 has one). Kept in the
  `Original` comment only; PreTeXt prints its own heading.
- PDF 382: "take away from *A* the weight (*A* − *B*.)" — the period stands inside the
  parenthesis. Kept, with a comment.
- PDF 384: "the two" with a broken e; transcribed "the" (comment).

## Judgments for the reviewer

1. **Postulates** (PDF 381–382): printed as a numbered list inside one quotation, with no
   heading. Transcribed as a `p` holding `<lq/>I postulate the following:` and an `ol`
   (marker "1."), each `li` with an id so that "[*Post.* 3]" etc. are `xref`s; `<rq/>` at the
   end of item 7. `<lq/>/<rq/>` rather than `<q>` because the quotation spans a list.
2. **Propositions 6, 7** (PDF 384): one `proposition` block, as conoids-spheroids does for
   its combined propositions. Parts I and II are paragraphs with ids `-prop-6` and `-prop-7`,
   which the statement's "[Prop. 6]", "[Prop. 7]" and the later "[Prop. 6]" (PDF 386) point to.
   Consequence: PreTeXt's numbers for Prop. 8 onward (and the corollaries, which share the
   counter) are not the printed numbers; the printed labels are in the `Original` comments.
3. **Proposition 14** (PDF 393): the page sets "It follows at once from the last
   proposition that" in roman and only the rest in italics. All of it is in the `statement`
   (no `em` inversion), so the build sets the whole sentence italic. Same open question as
   the reviewers raised for conoids-spheroids Prop. 10.
4. **"Alternative proof."** (PDF 387, 391): italic run-in line on its own; transcribed as a
   paragraph `<em>Alternative proof.</em>`, not a `proof` element (no proof is so marked
   elsewhere in the entry).
5. **"Q. E. D."** (PDF 394), set flush right in small capitals: a paragraph "Q.E.D.".
6. **Flush-right references** "[Prop. 11]" (PDF 392), "[Prop. 13]", "[Prop. 8]" (PDF 393)
   are kept at the end of their sentences, with a comment.
7. **Figures placed mid-text**: fig. 5 (PDF 387) is printed inside a sentence ("less / than
   *KH*") and fig. 6 (PDF 388) is set beside two paragraphs; both are placed after the
   paragraph, with a comment.
8. **Proof text** after each proposition is plain paragraphs (no "Proof" is printed).
9. "[Proved from Prop. 3 …]" (PDF 383): Greek προδέδεικται and περὶ ζυγῶν read on a zoom;
   *On levers* is a `pubtitle`.
10. "in-/commensurable" (PDF 384, line break) joined as "incommensurable", as printed
    unbroken on PDF 385.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- The angle sign ∠ (PDF 389): `\angle`.
- The small fraction ⅓ (PDF 393, 394): `\tfrac{1}{3}`.
- "Alternative proof." as an italic paragraph, not a `proof` (see judgment 4).
- Postulates printed as a numbered list are an `ol` with `li` ids, cited "[*Post.* n]" by
  `xref text="custom"` with *Post.* in `em`.

## Unreadable

Nothing.
