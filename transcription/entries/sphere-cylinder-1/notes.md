# Notes: On the sphere and cylinder, Book I (entry `sphere-cylinder-1`)

Printed pages 1-55, PDF 193-247. File: `source/entries/sphere-cylinder-1.ptx`. Figures: `assets/sphere-cylinder-1-figure-1` ... `-35`.

## What was done

- Pass 1: I read every page image with its OCR text beside it and wrote `manifest.md`.
- Pass 2: I transcribed page by page. The prose comes from the OCR, checked against the page image. All mathematics comes from the page image, with 300-dpi zooms of the dense displays, the Greek, and the footnotes (in `zoom/`). Each printed page has a page comment. Every proposition, corollary, figure and tagged display has its `Original` comment. Every reference to a proposition, lemma, assumption, corollary or tagged equation in this entry is an `xref` with the printed words as custom text.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count: on every page I counted the displays on the page and in the file, and the counts agree. The one exception is the Eutocius footnote (PDF 234), explained below.
- Figures: I cropped all 35 figures with `./scan crop`. Each has an empty caption, as in the original, and a description written from the picture. I opened every crop and checked it against the page. Where a first box cut off a label or took in a line of text, I cropped again with a box set from `./scan lines` and opened the result:
   - labels cut off: figures 2, 3, 4, 10, 12, 13, 14, 15, 30, 35;
   - text taken in: figures 9, 13, 18, 20, 21, 23, 25, 26, 27, 32;
   - bottom too tight: figure 6.

   Every crop now holds the whole figure with all its labels and no running text.

## Judgments a reviewer should check

1. **Definitions, Assumptions, Lemmas** (PDF 194-196, 214) are titled `paragraphs` holding a numbered `ol`, with an `xml:id` on each item. This follows the postulates of `equilibrium-planes-1`. The page prints only Assumption 1 in italics and all five Lemmas in italics; these are marked `em`. They are not made `definition`, `assumption` or `lemma` blocks because those blocks would take the book's proposition counter. Other entries can cite them as `sphere-cylinder-1-lemma-1` and so on. (`conoids-spheroids`, in a footnote to its Prop. 10, cites Lemma 1 with an XREF comment that can now become an xref.)
2. **The prefatory letter** (PDF 193-194) is plain paragraphs at the head of the chapter. The first paragraph has `xml:id="sphere-cylinder-1-preface"`, as the target for other entries' "preface" references. The quotation opens with `<lq/>` at "Archimedes" and closes with `<rq/>` at the end of the Assumptions (PDF 196), as printed.
3. **Propositions with no italic enunciation**: Props. 23 (PDF 222), 28 (PDF 227), 39 (PDF 239) and 41 (PDF 242). Each heading is followed by roman text, the construction, and the result is printed in italics later in the text. I put the construction paragraph(s) in the `statement`, which PreTeXt sets in italics. The later italic results are `em` in ordinary paragraphs. This is the same open question as `conoids-spheroids` Prop. 10.
4. **Roman words inside italic enunciations** are marked `em`, so that they come out upright as printed:
   - "i.e." in Props. 7, 8, 13 and 32 (PDF 202, 208, 230);
   - "Similarly we can show that," in Prop. 6 (PDF 201);
   - "From what has been proved it follows that" in Prop. 34, Cor. (PDF 235).
5. **Prop. 6** (PDF 201): I put only the first quoted paragraph in the statement. The second and third quoted paragraphs, with their italic parts as `em`, are ordinary paragraphs, followed by Heath's proof.
6. **References printed at the right of a display** (e.g. "[Prop. 15]" on PDF 215, 217, 225, 229, 231, 232, 237, 238, 243, 244, 247) are placed after the `md` as `[xref]`, each with a comment saying which line carries it.
7. **Footnotes whose mark is inside a display** (PDF 234 and 247) hang just after the display, with a comment.
8. **The Eutocius footnote** (PDF 234) prints its working as aligned display lines. A `fn` can hold no `md`, so each line is set inline, one sentence after another. The words and the mathematics are complete.
9. **Paragraph-opening formulas** "Also △LFN = ▱EL = surface of prism (excluding bases)." (PDF 210) and "Therefore (cone OAB) = (cone FGH) + (rhombus ODCE)," (PDF 218) begin an indented paragraph line, not a centred display, so they are inline. The other formulas set on lines of their own are `md`.
10. **Corollaries of Prop. 40** carry the titles "1" and "2", for "Cor. 1." and "Cor. 2.".
11. **Lower-case points** a, a′, l, m, n, b, k (PDF 227-247) are italic Latin. I checked the shape of "a" against the convention on PDF 227. It has a closed bowl with a stem, not α.

## Faint or doubtful marks (kept at their sensible reading)

- PDF 247, footnote: the page prints "p. 42.." with a stray second point. I wrote "p. 42" with a comment.

## What looks wrong in the original (kept as printed)

- PDF 204: "(surface OAGHC)" where the argument needs OAGEHC. Zoomed: the page prints OAGHC.
- PDF 245: "greater than S: which is impossible" prints a colon. Zoomed and kept.

## Renumbered divisions

None. The entry has no divisions with printed numbers.

## Conventions to add

- **Product of two lines** ("CD . EF", "OA . AC"): written `CD \cdot EF`. The book is mixed so far (`\cdot` in some entries, `\,.\,` in others), so it needs one rule.
- **Angle sign ∠**: `\angle` (PDF 198).
- **Small built-up fractions** ½, ⅔: `\tfrac{1}{2}`, `\tfrac{3}{2}` (PDF 223, 224, 235, 236, 241).
- **Roman words inside an italic enunciation** are marked `em` so that they print upright (see judgment 4). This should be settled for the whole book, together with the question of propositions that have no enunciation.

## For other entries

Ids now available in this entry:
- the letter: `sphere-cylinder-1-preface`;
- Propositions: `sphere-cylinder-1-prop-1` ... `-44`;
- Lemmas: `sphere-cylinder-1-lemma-1` ... `-5`;
- Assumptions: `sphere-cylinder-1-assumption-1` ... `-5`;
- Definitions: `sphere-cylinder-1-def-1` ... `-6`;
- the Lemmas division: `sphere-cylinder-1-lemmas`;
- Eutocius' note to Prop. 34 (page 42): `sphere-cylinder-1-fn-eutocius`;
- figures: `sphere-cylinder-1-figure-prop-N`.

The XREF comments in `ch1`, `ch3`, `ch7`, `conoids-spheroids` and others that name this entry can now become xrefs.
