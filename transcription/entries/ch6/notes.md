# Notes: ch6, Chapter VI. Cubic equations

Printed pages cxxiii–cxli, PDF 127–145. Source: `source/entries/ch6.ptx`.
Manifest: `transcription/entries/ch6/manifest.md`.

## What was done

- Pass 1: read every page image (PDF 127–145) beside the OCR (`./scan pagetext`), wrote the
  manifest.
- Pass 2: prose from the OCR, checked line by line against the page images; every
  display, every Greek phrase, and the doubtful exponents and labels read on zooms (300 dpi,
  600 dpi where needed; zooms are in `zoom/`). Page comments at the start of each printed
  page. Line-end hyphens joined: parallel-epipeds, an-other, re-spectively, There-fore,
  syste-matic, hypo-thesis, deter-mining, geo-metrical, propor-tionals (text and footnote),
  some-thing, maxi-mum, dis-covery, in-dependent.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure

- No divisions. The run-in numbered paragraphs ((1)–(3) on PDF 131–133, (1)–(2) on PDF
  137, 1.–6. on PDF 144–145) are plain paragraphs that begin with the printed number, as
  ch5 does with its (1), (2), (3).
- Paragraph breaks follow the indentation: a line after a display that starts flush left
  continues the paragraph (e.g. "The choice between..." PDF 128; "He further explains..."
  PDF 130; "The second equation gives..." PDF 141).
- The short rule at the foot of PDF 136 (before "I have purposely postponed...") is
  recorded in a comment only.

## Displays and labels

- Printed labels (1), (2), (3), (A), (B), (α), (β) are hand tags (`\tag{...}`), as ch3
  and ch4 do, with ids `ch6-eq-1`, `-2`, `-3`, `-A`, `-B`, `-alpha`, `-beta`. Every
  in-text reference to them is an `xref` with `text="custom"` and the printed label. The
  dot leaders before the labels are not reproduced.
- (A) PDF 135: three lines in a right brace; the word "and" printed in the left margin
  of the third line is set inside the display before that line (`\text{and}\qquad`),
  since a brace group cannot be split by an `intertext`. Lines are centred (`gathered`),
  as printed.
- (α) PDF 141 and (α) in the text on PDF 142: read as Greek alpha on 600-dpi zooms
  (open loop, no stem), matching the (β) beside it.
- PDF 141: the bracketed line "[or y³ − 3by² − 3a²y + a²b = 0]." is kept in the same
  display as (β), "[or" as intertext.
- PDF 140, footnote †: the equation <m>y/a = 2\theta/\pi</m> is displayed on its own line
  in the footnote; PreTeXt allows no display inside `fn`, so it is inline there (comment
  in the source). Reviewer: an accepted difference, or another solution?
- Display count per page (PDF): 127: 1; 128: 2; 129: 3; 130: 4 (the parabola and
  hyperbola pair as one display of two lines); 131: 5; 132: 2; 133: 7; 135: 4 (+ (A),
  the pair "(h−k)… and (h′−2a+k)…" as one display with intertext); 136: 6 (+ (B), with
  the line before it in the same display); 138: 1; 141: 4 (the four lines from
  "(x+a):(y+b)" to "[or …]" as one display); 142: 2 (two pairs). The file matches.

## Looks wrong in the original (kept as printed)

- PDF 130: "if b²c = 4/27 a², the curves touch" and "If on the other hand b²c < 4/27 a²":
  both print the exponent of a as 2 (600-dpi zooms `z130d`, `z130e`), where a³ is meant
  (the maximum of x²(a − x) is 4a³/27, and p. cxxvii continues with 4a³). Kept as printed,
  with a comment at each.

## Faint marks (sensible reading kept, comment in source)

- PDF 129, equation (1): a small speck before the fraction m/(m+n); ignored.
- PDF 136, the ellipse's equation: a speck below the minus before x²; ignored.
- PDF 145, item 5: the d of "solid" in "'solid problem' came" is broken; read "solid".

## Judgments for the reviewer

- Greek read on zooms (PDF 128, 130, 137, 138, 140, 141, 142, 144): ἀλόγων πραγματεία;
  διορισμός (and διορισμοί, PDF 144); ἐπίπεδα, στερεά, γραμμικά; τόποι ἐπίπεδοι, τόποι
  στερεοί, τόποι γραμμικοί; ἐξ ἀνοικείου γένους; διὰ τῶν πρὸς ἐπιφανείαις τόπων; στερεοὶ
  τόποι; πρόβλημα τῇ φύσει στερεὸν ὑπάρχον (iota subscript seen at 600 dpi); διὰ τῶν
  ἐπιπέδων; νεῦσις; ἐπίπεδον πρόβλημα; λέγοιτ' ἂν εἰκότως ἐπίπεδα (the elision mark as an
  ASCII apostrophe, since PreTeXt's validation rejects U+2019).
- Latin and French phrases in italic are `foreign` + `em`: eo nomine (la, PDF 129), res
  integra (la, PDF 143), par excellence (fr, PDF 145).
- Book titles as `pubtitle`: On the Sphere and Cylinder, On Conoids and Spheroids (each
  linked to its entry), Conics, Solid Loci (Aristaeus, PDF 142), Apollonius of Perga, Die
  Lehre von den Kegelschnitten. `pubtitle` inside `xref` validates.
- "Aristaeus" on PDF 142 is printed in italic ("in which case *Aristaeus* could hardly
  have appropriated…") and is kept as `em`.
- Roman numerals in small capitals (Eucl. I. 47, Book IV., Pappus VII.) written in
  capitals, as ch5 does; "B.C." likewise.
- Ranges printed with a long dash (Props. 29—32, pp. 250—2) are `<mdash/>`, as ch5 does.
- Products printed with a dot (a² . b, y²x . (3a−x)/(2a−x)) are `\,.\,`, as ch4/ch5 do.

## Cross-references

- To whole entries: `sphere-cylinder-2` (II. 1, 5; II. 2; II. 4 and Eutocius' note),
  `conoids-spheroids` (Props. 25, 26; 29—32; the preface). Proposition numbers are printed
  text with an `<!-- XREF -->` comment.
- PDF 137, footnote †, "p. ciii.": printed words with `<!-- XREF: page ciii (PDF 107) -->`
  naming ch5's paragraph `ch5-p-classes-of-problems` (Pappus on plane, solid and linear
  problems).
- PDF 141, "p. cxii.": printed words with `<!-- XREF: page cxii (PDF 116) -->` naming
  `ch5-figure-7` (the rectangle ADBC with BEF, whose letters DF, FP, EC, DA, DB the text
  uses). These two could become `xref`s with `text="custom"` once the book's conventions
  allow references into another transcribed entry.

## Renumbered divisions

None.

## Conventions to add

- Printed equation labels in the introductory chapters are hand tags (`\tag{1}`,
  `\tag{A}`, `\tag{\alpha}`), as ch3, ch4 and ch6 do, not `number="yes"`.
- Greek elision mark (λέγοιτ') as ASCII apostrophe.

## Unreadable

Nothing.
