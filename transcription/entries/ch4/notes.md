# Notes: ch4, Arithmetic in Archimedes (printed pp. lxviii–xcix, PDF 72–103)

## What was done

- Pass 1: read all 32 pages (OCR text beside the page images); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch4.ptx`. Prose from the OCR, checked against 300-dpi zooms of
  every paragraph; every display, Greek word and Greek numeral read from zooms (450–600 dpi for
  the multiplication tables on PDF 76, the radicals on PDF 82, and α/a on PDF 98).
  Page comments `<!-- page N (PDF M) -->` at each printed page.
- Added one macro to `source/main.ptx`: `\myriad{#1}` (myriad sign M with the number of myriads above).
- Two figures cropped, not redrawn: `assets/ch4-figure-1` (PDF 80), `assets/ch4-figure-2` (PDF 83).
- Pass 3: `./scan validate` is clean; every reference has its target.
- The entry ends at the foot of PDF 103; ch5 begins on PDF 104.

## Display count per page (original = file)

PDF 72: 0, 73: 1, 74: 1, 75: 1, 76: 3, 77: 2, 78: 1, 79: 1, 80: 2, 81: 1, 82: 0,
83: 1 in the text (+13 in the footnote, see below), 84: 3, 85: 9, 86: 4, 87: 9, 88: 1, 89: 3,
90: 3, 91: 3, 92: 4, 93: 4, 94: 5, 95: 6, 96: 4, 97: 16, 98: 14, 99: 8, 100: 7, 101: 6,
102: 12, 103: 4.
Displays of several lines (the (1)–(7) list on PDF 88, the S/D scheme on PDF 100, the a₃/a₄
pairs on PDF 95, etc.) are one `md` with an `mrow` per line. No display is split by a page break.

## Differences from the original a reviewer should know

- **Greek numerals.** In prose: `<foreign xml:lang="grc">` with keraia U+0374 (ʹ), lower-left
  thousands sign U+0375 (͵), stigma ϛ, koppa ϟ (U+03DF; the print has the old "Ϙ"-like form), sampi ϡ;
  fractions with a double accent are written with ″ (U+2033). Where a numeral needs a stacked
  myriad, an overline, the half sign or sits in an equation, the whole is mathematics with the
  Greek in `\text{...}`. Overlined numerals (ᾱ, ρ̅ν̅γ̅ on PDF 73) are `\overline{\text{...}}`.
- **The arithmetic tables** (addition PDF 75, subtraction and Eutocius' two multiplications PDF 76,
  Theon's division PDF 78) are `array`s in a display. Horizontal rules spanning the table are
  `\hline`; the short rules under single entries in Theon's division are `\underline`. The short
  vertical rules beside the quotient terms on PDF 78 are omitted (typography). The horizontal
  positions of the columns are approximated, not copied. In multiplication (2), the printed
  "(2)" stands on a line of its own above the table, as in the array.
- **Footnote on PDF 83** (Aristarchus): it holds 13 displayed formulas, several paragraphs, two
  labels (α), (β) and a figure. PreTeXt allows neither `md`, `p` nor `figure` in `fn`, so (as ch3
  did) the displays are inline `<m>` each followed by `<!-- display in the original -->`, the
  labels are written `\qquad (\alpha)` inside the formula (the dotted leaders dropped), paragraph
  breaks are comments, and the figure follows the paragraph with the footnote mark in the text,
  with a comment.
- **Footnote on PDF 86–87** (Hunrath, Tannery): one footnote continued across the page; a comment
  marks the page turn inside it. "2<sup>e</sup> série" written "2e série", with a comment.
- **Unheaded proposition on PDF 86** ("If a² ± b is a whole number …", italic): marked up as
  `theorem` (ch4-theorem-hultsch) per the standing rule; PreTeXt prints a "Theorem 4.1" heading the
  original does not.
- **Labels (1)–(7) on PDF 88** are printed at the left of the lines; written `\tag{1}` … `\tag{7}`
  at the right (mrows ch4-eq-1 … ch4-eq-7). "the particular case (1)" (PDF 89) is an `xref`
  with `text="custom"`. The headings "(2) √3380929." … "(7) √5472132 1/16." (PDF 91–93) are
  `paragraphs` titles; they are not linked to the tags.
- **Heron's labels (a), (b), (c)** on PDF 74 are at the left of the lines and are written there,
  in the display, since they are not cited.
- **Relation and other signs**: the looped "approximately equal" sign (PDF 86, 101, 102) is
  `\backsim`; the half sign ∟ with a hooked foot (PDF 74, 76) is `\llcorner`; Heron's half sign,
  printed like a thin "C", is `\mathrm{C}`; the "sign similar to a capital S", printed as a bold
  sans-serif S, is `\mathsf{S}`; the degree sign μ with a ring is `\mathring{\text{μ}}`;
  ≡ on PDF 98 is `\equiv` (as printed).
- The Note on alternative hypotheses (PDF 94–103) is printed unnumbered, with an italic heading,
  in smaller type; it is section 4.9 here (see Renumbered divisions). Its italic sub-headings are
  `paragraphs` titles. "Rodet's method" (PDF 102) is italic words opening a paragraph, kept as `<em>`.
- Small-capital roman numerals of books and volumes (Eucl. II. 4, Rep. VIII., Pappus VII., Vol. V.,
  XXXIX., XXVIII., IV.) are written in capitals, as ch2 and ch3 do. "147 D", "546 B, C" likewise.
- Italic titles in footnotes and text (including articles in journals and encyclopaedias, and
  Plato's Theaetetus, Rep.) are `<pubtitle>`; "Measurement of a circle" and "Sand-reckoner" in the
  text are `<em>` inside an `xref` to the entry.

## Readings checked on zooms

- PDF 73: the numeral scheme; koppa and sampi (600 dpi).
- PDF 76: every Greek numeral of the two multiplications (450–500 dpi), e.g. ϡ and γ over the two
  M's in "MM͵θ͵αφψνʹ", ϡη over M in the product.
- PDF 82: "√50 − 1" first with the vinculum over 50 − 1 (rational diagonal), then printed short
  (vinculum over 50 only) in "the first approximation √50 − 1 for √50"; supplied over 50 − 1, as
  the sense (7) and the first occurrence require, with a comment. PDF 84: "√49 − 1" in the text is
  likewise short; supplied over 49 − 1 as in the display just below, with a comment.
- PDF 90: "√(a² ± b) < a ± b/2a" — the sign is < (600 dpi).
- PDF 98–99: α, not a, in p₁ = αp + βq, "déterminer α, β, γ, δ", the brace systems and α = 2: the
  glyph is an open loop with no stem; the Latin a of x² − ay² on the same page has a stem.
- PDF 100–101: Heilermann's a is Latin (stem).
- Chains of < and > on PDF 99 (De Lagny) and 103 read one by one.

## Looks wrong in the original (kept as printed)

- PDF 91: "√3380929 = 1838² + 2685 = 1839² − …": the root sign over 3380929 is printed, though the
  equation is of the number itself (zoomed). Kept, with a comment.

Checked and not misprints: "10″ . 60 = 10′" (PDF 78); "√3 = (5/3 + 1/m)" with no exponent (PDF 102,
the squaring is in the next words); D₀ = S₀ = 1 then D₀ = 2, S₀ = 1 (PDF 100, two different cases).

## Judgments for the reviewer

- Greek numerals as text with Unicode numeral signs vs. mathematics (see above); one choice for the
  book is needed (Conventions to add).
- The (1), (2) labels at the head of the two multiplication tables and the Divisor/Dividend/Quotient
  headings are inside the arrays.
- Paragraph division inside the Note follows the indentation of the original; the list of
  Günther's three heads (PDF 94–95) is an `ol` with markers (1), (2), (3).
- "(cf. p. lxxviii above)" (PDF 96) is an `xref` with the printed words to the paragraph
  ch4-p-plato-diagonal, which begins on PDF 81 and contains the passage on PDF 82.

## Conventions to add

- Greek numerals: keraia U+0374, lower numeral sign U+0375, ϛ ϟ ϡ, fraction accent ″ U+2033; in
  mathematics as `\text{...}`; myriad with number above `\myriad{...}`; overlined numerals
  `\overline{\text{...}}`.
- Half sign ∟ (Archimedes, Eutocius): `\llcorner`.
- Looped "is approximately equal to" sign: `\backsim`.
- Degree sign μ̊: `\mathring{\text{μ}}`.
- Hand labels printed at the left of display lines: `\tag{n}` at the right.
- Volume and book numbers in small capitals written in capitals (as ch2, ch3).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | 4.1 | ch4-section-greek-numeral-system |
| § 2 | 4.2 | ch4-section-addition-subtraction |
| § 3 | 4.3 | ch4-section-multiplication |
| § 4 | 4.4 | ch4-section-division |
| § 5 | 4.5 | ch4-section-square-root |
| § 6 | 4.6 | ch4-section-early-surds |
| § 7 | 4.7 | ch4-section-archimedes-root-3 |
| § 8 | 4.8 | ch4-section-large-roots |
| Note on alternative hypotheses … (unnumbered) | 4.9 | ch4-section-note-alternative-hypotheses |

No § of this chapter is cited by number in the entry.

## References to other entries

`measurement-circle` and `sand-reckoner` are `xref`s where the works are named (PDF 72, 76, 81, 84, 88,
and the PDF 83 footnote). "Prop. 3 of Archimedes' Measurement of a circle" (PDF 83 fn) carries
`<!-- XREF: Measurement of a circle, Prop. 3 (entry measurement-circle) -->`.
