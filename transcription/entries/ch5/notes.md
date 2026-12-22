# Notes: ch5, On the problems known as νεύσεις (PDF 104–126, pp. c–cxxii)

## What was done

- Pass 1: read every page's OCR beside its page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch5.ptx`. Prose from the OCR, checked against 300-dpi zooms of
  every paragraph and footnote; every display, every Greek word and every italic passage read
  from zooms. Page comments `<!-- page N (PDF M) -->` at each printed page. The entry runs from
  the chapter heading on PDF 104 to the end of PDF 126 (ch6 begins on PDF 127).
- Eleven figures cropped (`assets/ch5-figure-1` … `-11`), each checked against a zoom of the
  same box; not redrawn.
- Pass 3: `./scan validate` is clean; every reference has its target.

Displays per page (original = file): PDF 106: 5, 107: 1, 112: 6, 113: 2, 114: 4, 115: 9,
116: 3, 121: 9, 122: 6, 123: 1, 125: 6, 126: 3. No displays on the other pages.
(r = a + b sec θ on PDF 111 and EK : KH = DC : CB on PDF 122 are printed in the line of
text, and are inline.)

## Structure and judgments for the reviewer

- **Sections.** § 1–§ 6 are run-in numbers with no title: `section` with `<title/>`, so PreTeXt
  prints only 5.1 … 5.6. The text before § 1 is the chapter's `introduction`.
- **Lemmas (1), (2)** of Pappus (PDF 112), set as numbered paragraphs, are `lemma` blocks with
  titles "(1)", "(2)" (PreTeXt prints "Lemma 5.1 (1)" etc.). Their proofs ("For draw AD …",
  "Let O be …") are plain paragraphs, since no "Proof" is printed. "by the first lemma", "by
  the second lemma" (PDF 113) are `xref`s to them.
- **Italic proposition** "Given a rhombus AD …" (PDF 120) is printed inside a paragraph, after
  "enunciated in the following form†."; made a `theorem` block per the standing rule, followed
  by the words "The proof is as follows." as their own paragraph.
- **Heraclitus' lemma** "ABCD being a square … To prove that CF² = BC² + HE²" (PDF 125,
  italic) is a `lemma` block.
- **Italic clauses inside sentences** (PDF 105 "if A be any point …", Prop. 8 of the Liber
  Assumptorum, PDF 116–117 "Given the rectangle ADBC …", PDF 117 the general νεῦσις, PDF 122,
  PDF 123 the construction "If k be the given length …") are `em` in the paragraph, as ch3
  did, not blocks. On PDF 123 the italic construction is split around its display.
- **Hand tags** (α), (β) are `\tag{$\alpha$}`, `\tag{$\beta$}` on single `mrow`s holding a
  braced `aligned` pair; the dotted leaders are dropped. References "(α)" (PDF 107) and "(β)"
  (PDF 113) are `xref text="custom"`. The text's "(α)" on PDF 107 is the Greek glyph (open
  loop, as in the tag on PDF 106).
- **PDF 115** "= MA : AL / = LC : CK }, by parallels": the brace is an `aligned` inside the
  second row.
- **Footnote inside a quotation** (PDF 107, ‡ after "parabola" in Pappus' words, which run on
  to PDF 108): PreTeXt allows no `fn` in `q`; the footnote follows the closing quotation mark,
  with a comment at the printed position.
- **Figure in a footnote** (PDF 124, footnote *): PreTeXt allows no figure in `fn`; the figure
  is `ch5-figure-10`, placed after the paragraph that carries the footnote, with comments.
- Figures are unnumbered and uncaptioned in the original: `figure` with empty `caption`,
  placed after the paragraph in which the page prints them (comment gives the place). Widths
  are the crop's share of the text block (about 335 pt).
- **Page reference** "Cf. p. ciii above" (PDF 119 footnote) is an `xref text="custom"` to the
  paragraph on p. ciii about Pappus' classification of problems (`ch5-p-classes-of-problems`),
  which contains the passage on Apollonius' parabola problem.
- Small-capital roman numerals (Pappus vii., iv., Eucl. ii. 6, i. 43, "On the Sphere and
  Cylinder ii. 4") are written in capitals, as ch1–ch4 do. "mss." (small capitals) written
  "MSS." with a comment.
- Page ranges printed with a long dash (pp. 61—68) are `<mdash/>`, as ch1 does.
- "2ᵉ série" (PDF 110 footnote) written "2e" with a comment (PreTeXt has no superscript in
  text), as ch3 did.
- Book titles in footnotes and text (Zeuthen, Bretschneider, Horsley, d'Omerique, Ghetaldi,
  Huygens, "Comment. in Aristot. Phys.", "Quadrature of lunes", "Apollonius of Perga") are
  `pubtitle`; "History of Geometry" (PDF 107) is printed roman and kept plain. Latin and German
  quotations are `foreign` (la, de); "op. cit.", "Ibid.", "a fortiori", "componendo",
  "inclinatio" are italic `em` in `foreign xml:lang="la"`.

## Readings checked on zooms

- PDF 106: "BO produced" (not BC) in the italic clause at the top — the page prints O.
- PDF 106: √ covers b² + (x − a)² (overline printed).
- PDF 110: "OD, OE" (OCR read OF); "CD, FE are equal".
- PDF 112: "QN² : A′N . A″N"; "QN′² = OR² = OC² − BR . RC = k . (KO − RQ) = k . KN′".
- PDF 113: "QN² = AN . A′N" (prime on the second factor only, as printed).
- PDF 115: AB = 2AD, BC = ½HC.
- PDF 122: "draw NE at right angles to KH" (OCR read AH); in "= ∠EHK = ∠EKH" the page shows a
  dot over the first =, a speck; read as = with a comment.
- Relations read on zooms: BD > DC (PDF 105), CF > CD and BC . CF > CD² (PDF 126); no other
  inequality signs in the entry.
- Greek on zooms: νεῦσις, νεύσεις, νεύειν, γωνίαν, ἐπίπεδα, εὕρεσιν, στερεά, γραμμικόν,
  διορισμός/-οί, κανών, πόλος, διάστημα, παραθεωρούμενον, λῆμμα χρήσιμον εἰς τὸ ἐπὶ τετραγώνων
  ποιούντων τὰ αὐτὰ τῷ ῥόμβῳ.
- PDF 104 footnote †: a speck over the first e of "Kegelschnitten"; read as plain e, with a
  comment.

## Looks wrong in the original (kept as printed)

- PDF 118, footnote §: "(Conics, v. 58, 62" has no closing parenthesis (zoomed; comment in file).
- PDF 120, footnote *: Zeuthen's German quotation has "AIBC also ein Quadrat"; the text calls
  the figure ACBD. Kept as printed (it is Zeuthen's quoted lettering or a misprint).

## Cross-references to other entries (XREF comments)

On Spirals Props. 5–9 (entry `spirals`); Liber Assumptorum Prop. 8 (entry `book-of-lemmas`);
On the Sphere and Cylinder II. 1, II. 4 and the note on Eutocius' fragment (entry
`sphere-cylinder-2`). Whole-work titles are `xref`s to those entries with the printed words.

## Renumbered divisions

None beyond the chapter's own sections: printed § 1–§ 6 are sections 5.1–5.6
(`ch5-section-1` … `ch5-section-6`); the numbers agree.

## Conventions to add

- Angle sign "∠" (printed as a small slanted angle): `\angle` (as other entries already do).
- Hand labels in Greek: `\tag{$\alpha$}`, referred to by `xref text="custom"` with "(α)".
- A displayed line of words with mathematics in it (PDF 126 "CF is given, and therefore BF is
  given.") is an `md` with `\text{}`.

## Not settled / for the reviewer

- Whether the lemma titles "(1)", "(2)" should stay (PreTeXt adds "Lemma 5.n" before them).
- Whether the italic proposition on PDF 120 is better left in its paragraph than set as a
  `theorem` block (it was printed inline after "in the following form†.").
