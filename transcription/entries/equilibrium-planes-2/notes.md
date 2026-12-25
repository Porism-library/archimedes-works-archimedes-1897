# Notes: On the equilibrium of planes, Book II (equilibrium-planes-2)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, figures.md, identifiers.md), the book's
  `conventions.md`, and Book I (`equilibrium-planes-1.ptx`) for the house style of this
  treatise (propositions as `proposition` blocks with the argument as plain paragraphs after
  them, bracketed references as `xref`s with the printed text, `<lq/>`…`<rq/>` for a quotation
  that runs over several paragraphs).
- Pass 1: OCR of PDF 395–412, every page image, manifest written.
- Pass 2: the whole entry in `source/entries/equilibrium-planes-2.ptx`. Prose from the OCR checked
  against the page; all mathematics read from the page images and from 300/600-dpi zooms
  (every display on PDF 398, 401, 404, 406–412 zoomed; relation signs read on zooms).
  Eleven figures cropped (`assets/equilibrium-planes-2-figure-1` … `-11`), each checked by rendering
  the crop.
- Pass 3: `./scan validate` clean; every reference has its target.

## Judgments for the reviewer

1. **"Definition and lemmas preliminary to Proposition 2"** (PDF 396–397) is a bold heading set
   like the proposition headings. Marked up as a `definition` titled with that heading, holding
   the quoted definition and the three properties (1)–(3) as an `ol` whose items have ids
   (`equilibrium-planes-2-lemma-1` …), so that "Lemma (3)" etc. can be `xref`s. This follows
   quadrature-parabola's `definition`. Consequence: the definition takes a number in
   PreTeXt's shared counter, so the build calls Propositions 2–10 by numbers one higher than
   printed (the `Original` comments keep the printed numbers). If the reviewers prefer, the
   definition could become plain paragraphs.
2. The italic words of (1)–(3) are `<em>`, since PreTeXt sets a definition upright; the roman
   "that" and the bracketed "[the length adjacent to]" are left outside the emphasis, as printed.
3. "inscribed in the recognised manner" printed bold in the definition (PDF 396): `<term>`.
4. Footnote on PDF 395: its mark is printed after "CD" inside the display of Prop. 1; PreTeXt
   allows no footnote in mathematics, so it hangs on "relation" just before the display
   (comment in the source).
5. Bracketed references printed at the right margin of a display ("[Prop. 6]", "[I. 6, 7]",
   "[Lemma (3)]", "[Prop. 7]") are placed in the prose right after the display, as `xref`s,
   since an `xref` cannot sit in mathematics. "[Lemma (3)]" on PDF 407 is printed beside the
   first line of a two-line display; it follows the whole display (comment in the source).
6. References like "by (1)", "by (4)" printed inside a display are kept as `\text{}` in the
   mathematics (no link); those in prose are `xref`s to the tagged rows.
7. Rows of leader dots before the equation labels (1), (2), … are typography and are dropped;
   the labels are `\tag{n}`.
8. Words printed to the left of a display ("Now", "But", "Therefore", "whence", "[Hence",
   "and, componendo,") are prose before the `md`, or `intertext` between rows where they stand
   between lines of one aligned chain.
9. "p. 206" in Prop. 8 (PDF 407) is an `xref` with custom text to the paragraph that proves
   Lemma (3) on printed page 206 (`equilibrium-planes-2-lemma-3-proof`).
10. Prop. 9 (PDF 408): the second line of the hypothesis begins with italic "and" inside the
    display; written `\text{and}\quad`. The key line "AB = a, ΓB = b, …, ΔO = z.]" is set on
    its own line, so it is a display, with the Greek capitals upright (`\mathrm`, `\Gamma`,
    `\Delta`, `\Theta`), as printed.
11. Product dots in Prop. 10 ("BO² . (2PN + BO)", "(ao : aq) . (aq : an)") and in
    "5/3 · 3/2" (PDF 410) are raised dots on the zoom: `\cdot`.
12. Small fractions ("⅓ AV", "³⁄₅ (a − c)") are `\tfrac`; the full-size ones in Prop. 9's
    chains are `\frac`.
13. Figure 3 (PDF 400) and figure 8 (PDF 406) each show two segments side by side with no
    lettering of panels; each is cropped as one image, as Book I does with paired drawings.
    The survey lists the PDF 400 figure under Prop. 4; it belongs to Prop. 3 (it is printed
    in the middle of Prop. 3's proof, and shows the letters l, m, n / L, M, N).
14. Figure 10 (PDF 408) is printed in the margin beside the bracketed paragraph; it is placed
    after that paragraph.

## Faint marks (kept at their sensible reading)

- PDF 409, the numerator "5 (a + d) + 10 (b + c)" in the display after "And, by hypothesis,":
  a speck above the 0 of "10". Read as 10 (comment in the source).
- PDF 401: a speck in the right margin beside "recognised" is not part of the text.

## Looks wrong in the original

Nothing found. The OCR's oddities ("deternuned", "rs nearer", "Prop. 8" for "Prop. 3" on PDF
405, "VO" for "NO" on PDF 399–400, "38" for ³⁄₂) were all checked on the image and are the OCR's.

## Latin or Greek letters

None in doubt: the mathematics uses Latin italic letters only, apart from the Greek capitals
of Archimedes' figure on PDF 408.

## Renumbered divisions

None.

## Conventions to add

- A bracketed reference printed in the right margin of a display goes in the prose right after
  the `md`.
- Raised dots used as a product sign in ratios: `\cdot`.

## Display count by page (file agrees with the page)

395: 1 · 396: 1 (one aligned chain with "But", "Therefore") · 398: 3 · 399: 2 · 401: 2 ·
403: 1 · 404: 4 · 405: 1 · 406: 4 (one chain "And, by Prop. 3 … impossible") + Prop. 8's 1 ·
407: several, each printed line accounted for · 408: 12 lines in 8 displays · 409: 13 ·
410: 9 + Prop. 10's display + (1)(2) + (3) · 411: 4 · 412: 10.
Every line the page sets apart is a display row in the file.
