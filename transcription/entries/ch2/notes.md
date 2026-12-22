# Notes: ch2, Chapter II. Manuscripts and principal editions—order of composition—dialect—lost works (pp. xxiii-xxxviii, PDF 27-42)

## What was done

- Pass 1: read the sixteen page images with the OCR text; manifest in `manifest.md`. The entry
  begins at "CHAPTER II." (PDF 27) and ends at the foot of the text on PDF 42 (rest of the
  page blank).
- Pass 2: `source/entries/ch2.ptx`. Prose from the OCR checked against the page images;
  every Greek word or passage (all OCR garbage) read from zooms at 286-600 dpi; Latin,
  French and German titles read on zooms. Page comments at each printed page; inside long
  footnotes that cross a page, a comment "footnote continues on page ...".
- Two figures cropped: `assets/ch2-figure-1` (stemma, PDF 34, box 27 120 300 128 pt) and
  `assets/ch2-figure-2` (salinon, PDF 37, box 98 366 124 95 pt). Both crops checked.
- Pass 3: `./scan validate` clean; every reference has its target.
- No displays (the chapter has no displayed mathematics). No macros added to `main.ptx`.

## Markup choices (reviewer, please check)

- **Structure.** No divisions: the running heads (MANUSCRIPTS., EDITIONS AND TRANSLATIONS.,
  ...) are not headings in the text.
- **Lists.** The list of treatises in MS order (PDF 35) is an `ol` of items 1-7; item 8 is
  printed after the line "To these should be added", so it is a paragraph beginning "8."
  (PreTeXt cannot restart an `ol` at 8). The chronological list 1-9 (PDF 36) is an `ol`.
  The numbered editions 1-5 (PDF 33-34) and lost works 1-8 (PDF 40-42) are long paragraphs,
  kept as paragraphs with the number in the text.
- **The MS sigla F, B, C** (PDF 28) are each printed as a separate short paragraph: kept so.
- **Greek verse** (PDF 28, two lines) is a `blockquote` of two `p`.
- **N^a, N^b** (names of MSS, PDF 30, 32, 33) are `<m>\mathrm{N}^{\mathrm{a}}</m>`, since PreTeXt
  has no superscript in text.
- **Figure 2 (salinon)** is printed *inside* the footnote on σάλινον (PDF 37), between
  "(1) it does not require any alteration in the word, and" and "(2) the resemblance ...".
  A footnote cannot hold a figure, so the figure follows the paragraph that carries the
  footnote, with a comment at both places.
- **Footnotes of several paragraphs** (the salinum note, PDF 37-38: five paragraphs) are one
  `fn`, since `fn` holds no `p`; each paragraph break is marked by a comment
  `<!-- new paragraph in the original -->`.
- **Figures have no caption** in the original: `<caption></caption>` is empty.
- **Titles of Archimedes' works** that are entries of this book are `xref`s with the printed
  words as custom text (plain, not italic, in the build, as in ch1). Where the reference is
  to a two-book work (On the Sphere and Cylinder, On the Equilibrium of Planes, On floating
  bodies), the link goes to Book I, with an `XREF` comment naming Book II; in the
  chronological list (PDF 36) "I" and "II" are linked to the two books separately.
  "Liber Assumptorum" (PDF 36 body) links to `book-of-lemmas`.
- Latin titles of editions and of the MSS' works (de sphaera et cylindro, arenarius, ...)
  are `<pubtitle>`; editio princeps, polyhedra, salinum, libra etc. are `<em>`.
  Latin, German quotations are `<foreign xml:lang="la">` / `"de"`.
- "Sand-reckoner" in Sturm's entry (PDF 34) refers to Sturm's own translation, so it is
  `<pubtitle>`, not an `xref`.
- **Small capitals**: "A.D.", "B.C.", "Vol. III.", "XXVIII.", "CCCV.", "II." etc. written in
  capitals; "165 E" (Charmides) likewise. Lower-case numerals printed as such ("ch. xiii.",
  "ch. xi.", "p. xxi") are kept lower-case.
- **Dashes** follow the print: "1880—1" and "509—546" (PDF 34) long dash `mdash`; "426–30",
  "356–8" (PDF 31 fn), "I–II" (PDF 31) short dash `ndash`.
- "...In shape" and "epigram...in" (PDF 37, 38 footnotes): `<ellipsis/>`.
- "<ἀριθμῶν>" (PDF 40 fn †): editorial angle brackets typed as `&lt;` `&gt;`.
- Greek numerals "α΄ β΄" (PDF 35): written with U+0374 (ʹ). "τοῦ ᾱ ἰσορροπιῶν" (PDF 35 fn †):
  alpha with macron U+1FB1, as printed (zoomed at 600 dpi).
- Greek elision (ὑπ', ὑφ', κατ') with U+0027, as in ch1.
- ⅔rds (PDF 41) is `<m>\frac{2}{3}</m>rds`; π (PDF 39) `<m>\pi</m>`.

## References to other entries (printed text + XREF comment)

- PDF 32: "de planor. equilib. II. 9" — equilibrium-planes-2, Prop. 9.
- PDF 35 fn †: "Quadrature of the Parabola, Props. 6, 10" — title linked, props commented.
- PDF 36 fn *: "Lemmas 1, 4, 5, 6" — book-of-lemmas.
- PDF 36 fn †: "the note to Prop. 6 (p. 308)" — page 308 (PDF 500), book-of-lemmas.
- PDF 37: "Prop. 8 which bears on ... trisecting" — book-of-lemmas, Prop. 8.
- PDF 39: "quoted Prop. 18" — spirals, Prop. 18.
- PDF 40 fn *: "Prop. 4 of Book II. On the Sphere and Cylinder" — sphere-cylinder-2.
- PDF 41: "Quadrature of the Parabola, Prop. 6"; "On the equilibrium of planes I. 4".
- PDF 42: "(p. xxi)" twice — ch1, page xxi (PDF 25): the paragraph on Archimedes' sphere
  and Hipparchus' remark on the year. ch1 paragraphs have no ids, so these are comments.

## Readings settled on zooms (no question left)

- PDF 27: παλαιοτάτου. PDF 28: εὐτυχοίης λέον γεώμετρα / πολλοὺς εἰς λυκάβαντας ἴοις πολὺ
  φίλτατε μούσαις (λέον lower-case as printed).
- PDF 29: the OCR's "been. Valla's" is a speck after "been", not a stop (comment in source).
  "(p. 4 of Vol. III., ed. Heiberg)" has its closing parenthesis on the page.
- PDF 30: "same fragment of Heron as F has" (OCR "T").
- PDF 32: "Iuphanensis" (OCR "Tuphanensis").
- PDF 33: Ἀρχιμήδους τὰ σωζόμενα μετὰ τῶν Εὐτοκίου Ἀσκαλωνίτου ὑπομνημάτων.
- PDF 36: "with regard to (8)" (OCR "(3)").
- PDF 37: οἷς οἱ σκυτοτόμοι; δέρματα· with raised dot; λίτρα, τριᾶς, τετρᾶς, ἑξᾶς, οὐγκία.
- PDF 38: εὑρὼν with rough breathing; πραγματουμένοις / πραγματευομένοις.
- PDF 40 fn †: ἐν ἀρχῇ (eta with iota subscript and circumflex).
- PDF 42: σφαιροποιΐας with diaeresis and acute; ἐφόδιον.
- Line-end hyphenations joined: Archi-medes, there-fore, dis-sertation, Cas-siani, Regio-montanus,
  Fran-conia, com-parison, Lau-rentius, de-scription, ap-parently, Vena-torius, Cremo-nensis,
  Acced-unt, em-braced, Archi-medes, ex-planations, Sand-reckoner (kept hyphenated: the entry
  prints "Sand-reckoner" mid-line), Theo-dosius, en-titled, no-tation, com-merce, vehun-tur,
  γεγραμ-μένοις, κατονό-μαξις, πραγ-ματουμένοις.

## Looks wrong in the original

Nothing confirmed as a misprint.

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- N with a superscript letter as a MS siglum: `<m>\mathrm{N}^{\mathrm{a}}</m>`.
- A figure printed inside a footnote is placed after the paragraph carrying the footnote,
  with comments at both places.
- A footnote of several paragraphs: one `fn`, with `<!-- new paragraph in the original -->`.
- Titles of two-book works linked to Book I, with an XREF comment for Book II.
- Greek numeral sign (keraia) as U+0374.
