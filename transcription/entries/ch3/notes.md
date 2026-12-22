# Notes: ch3, The relation of Archimedes to his predecessors (PDF 43–71)

## What was done

- Pass 1: read all 29 pages (OCR text beside the page images); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch3.ptx`. Prose from the OCR, checked against the page images;
  every display and every Greek phrase read from zooms (300 dpi, 400–600 dpi where α/a or
  accents had to be settled). Page comments `<!-- page N (PDF M) -->` at each printed page.
- Six figures cropped (`assets/ch3-figure-1` … `-6`), not redrawn.
- Pass 3: `./scan validate` is clean; every reference has its target.

Display count per page (original = file): PDF 45: 5, 46: 2, 47: 6, 48: 6, 49: 5, 50: 9,
51: 6, 56: 1, 57: 6, 58: 2, 59: 2, 60: 4, 61: 7, 62: 1 in the text (+6 in the footnote,
see below), 71: 1. (The pair y² = px / y² = px ∓ … on PDF 45 is one display of two lines.)

## Differences from the original a reviewer should know

- **Footnote on PDF 62** (to "not similar*"): it holds six displayed formulas and several
  paragraphs. PreTeXt allows neither `md` nor `p` in `fn` (validation rejects `md`), so the
  displays are inline `<m>\displaystyle …</m>` each followed by `<!-- display in the original -->`,
  the label (1) is written `\qquad (1)` inside its formula, and paragraph breaks are comments.
- **Footnote ‡ on PDF 66**: the mark stands inside Tannery's quotation after "given in
  position"; PreTeXt allows no `fn` inside `q`, so the footnote follows the closing quotation
  mark, with a comment at the printed position.
- **PDF 66 footnote †**: "2<sup>e</sup> Série" written "2e Série" (PreTeXt has no superscript
  in text), with a comment.
- Hand tags (α), (β), (γ) (PDF 49) and (α) (PDF 61) are `\tag{$\alpha$}` etc.; the dotted
  leaders and the comma printed after each label are dropped (typography). References to them
  ("by hypothesis (α)", "from (β)", "the hyperbola (α)") are `xref text="custom"`; the "by (α)",
  "by (γ)" inside displays are plain text in the formula (no `xref` possible in math).
- Figures are unnumbered and uncaptioned in the original; each is a `figure` with an empty
  `caption`, placed after the paragraph in which the original prints it, with a comment.
  PDF 59 prints two figures; they are cropped separately (figures 3 and 4).
- The numbered propositions (1)–(8) of § 2 and theorems 1–4 of § 4 are clauses of the running
  text (italic statements, "(1) that any pyramid …, and"), not headed blocks; kept as
  paragraphs, not `theorem` blocks. Reviewer may wish to check this judgment.
- Italic run-in headings "1. Section of a paraboloid …" etc. (PDF 58–62) are `paragraphs`
  with titles (PreTeXt adds the final period). "First lemma to the Surface-loci of Euclid*"
  (PDF 66) and "Second lemma to the Surface-loci" (PDF 68) are paragraphs with `em` for the
  italic words and `pubtitle` for "Surface-loci", which is roman inside the italic line.

## Readings checked on zooms

- PDF 62 footnote: α (Greek, open loop, no stem) in x' = αz, (κ − α²), √(1 + α²), α² < κ,
  κ(1 + α²)/(κ − α²); Latin a in κ(z² − a²), κa², and the final "· a²" of CA'² (600 dpi).
- PDF 49–51: the labels are (α), (β), (γ), Greek.
- PDF 50: vinculum over a − x in z − \overline{a − x} (three times), as printed.
- PDF 71: δ, ϵ (lunate, written `\epsilon` per the conventions); exponents 1/3.
- PDF 53: "AD in F, G, E … BC, BD, BA in H, K, F" (F twice, as printed; the figure on PDF 54
  also has a point L not named in the text).
- PDF 65: τόποι πρὸς ἐπιφανείᾳ — the accent of the last word is worn and seems to sit over
  the final alpha; transcribed in the usual form ἐπιφανείᾳ, with a comment. Not a question
  of sense.
- Relations read on zooms: < on PDF 57 (AT < AN), 61 (PO . Op < PU . Up, > C'U² − C'A'²),
  62 (<), 62 fn (α² < κ), 71 (β³/δ³ < β/γ, β > γ); PDF 48 (a > b > c > d).

## Looks wrong in the original (kept as printed)

- PDF 51 (p. xlvii): "as having being proved" — the page prints it so (zoomed).

## Conventions to add

- Rectangle product printed with a baseline dot (x . x₁, AD . DB): `x \,.\, x_1`.
  A dot between fractions, set at the fraction bar (PDF 47, 48, 49): `\cdot`.
- Book and proposition numbers of Euclid and Archimedes printed in small capitals
  ("xii. 2", "On the Sphere and Cylinder ii. 4"): written in capitals, "XII. 2", "II. 4",
  as ch2 does for volume numbers.
- Difference sign ∼ (x² ∼ a², PDF 62): `\sim`.
- Hand labels (α), (β): `\tag{$\alpha$}`.
- Ranges: en-dash where the page prints a short dash (Props. 12–14, 15–17), em-dash where it
  prints a long one (pp. 98—102 in footnotes), as ch2.

## Renumbered divisions

- § 1–§ 5 print as Sections 3.1–3.5 (`ch3-section-traditional-methods`,
  `ch3-section-quadrature-cubature`, `ch3-section-conic-sections`,
  `ch3-section-surfaces-second-degree`, `ch3-section-mean-proportionals`); the printed
  number is in the `<!-- Original: § N -->` comment. No § is cited by number in this entry.

## References to other entries

Whole works are `xref`s to their entries (sphere-cylinder-1/2, spirals, equilibrium-planes-2,
conoids-spheroids, quadrature-parabola, floating-bodies-2); propositions inside them carry
`<!-- XREF: … -->`. "the note to On the Sphere and Cylinder I. 34 (p. 42)" (PDF 71 fn) has
`<!-- XREF: page 42 (PDF 234), … -->`.
