# Notes: ch1, Chapter I. Archimedes (pp. xv-xxii, PDF 19-26)

## What was done

- Pass 1: read the eight page images with the OCR text beside them; manifest in
  `manifest.md`. The entry starts at "CHAPTER I. / ARCHIMEDES." on PDF 19 (the
  "INTRODUCTION." heading above it is the part's) and ends at the foot of PDF 26.
- Pass 2: `source/entries/ch1.ptx`, ten paragraphs and 31 footnotes. Prose from the OCR
  checked against the page images; every Greek passage (all of it OCR garbage) read from
  zooms at 300-600 dpi, accent by accent. Page comments at each printed page.
- Pass 3: `./scan validate` clean, every reference has its target.
- No mathematics, no displays, no figures, no macros added to `main.ptx`.

## Markup choices (reviewer, please check)

- **Greek** is `<foreign xml:lang="grc">`, in polytonic Unicode with breathings on
  capitals (`Ἀρχιμήδης` for the printed 'Αρχιμήδης). Latin quotations (Livy, PDF 21
  footnote §; "unicus spectator caeli siderumque", PDF 25) are `<foreign xml:lang="la">`.
- **Greek elision** (δ', δι', PDF 24 footnote *) is written with U+0027, because the
  validator warns on U+2019.
- **Quotations containing a footnote mark.** PreTeXt allows no `fn` inside `q`. Where the
  scan prints the mark inside the quotation (PDF 20 "diversions … play†,", Plutarch's
  "he possessed … life‡."; PDF 21 "Shall we not … mythology?†", "if they did but see …
  siege‡."; PDF 21-22 Plutarch "Marcellus was most … slew him*."; PDF 23 "And when
  Hieron … sea§.", "from that day … say||."; PDF 24 Tzetzes "Give me … χαριστίων||"),
  the quotation marks are `<lq/>` … `<rq/>` so that the footnote stays where it is
  printed. All other quotations are `<q>` (and one `<sq>`, PDF 21).
- **Small capitals.** "A LIFE" (opening words, PDF 19) is set "A life". Small-capital
  roman numerals in citations ("Vol. ii.", "viii.", "xxiv.") and "B.C." are written in
  capitals: "Vol. II.", "VIII.", "B.C.". Lower-case numerals printed as such ("xxvi. i. 8",
  PDF 25 footnote ||) are kept lower-case for the "i.".
- **Dashes in ranges** follow the print: the long dash of "363—370", "723—733" (PDF 19),
  "7—8", "15—17" (PDF 21) is `<mdash/>`; the short one of "207 a–b" (PDF 24), "21–22"
  (PDF 25), "39–41" (PDF 26) is `<ndash/>`.
- **Titles.** Italic titles of books, ancient works and journals are `<pubtitle>`
  (Conics, Marcellus, Chil., Tusc., Hist., Architect., ad Il., Coll. med., in Hippocr. De
  artic., Comm. in Aristot. Phys., Zeitschrift f. Math. u. Physik, On Sphere-making, etc.).
  The encyclopaedia article *Archimedes* (by Hultsch) (PDF 19 footnote †) is `<em>`, not
  `<articletitle>`, so that it stays italic without added quotation marks. "hist. litt.
  Abth." (PDF 25 footnote ‡) is `<em>`. "ibid.", "Ibid.", "ad fin.", "helix", "loculus
  Archimedius" and the italic problem *To move a given weight by a given force* (PDF 23)
  are `<em>`.
- "…" between two Greek phrases (PDF 19 footnote §) is `<ellipsis/>`.
- Spaces printed before ";" and ":" are typography and dropped.

## References to other entries

- `xref` to whole entries, with the printed words as custom text: Measurement of the
  circle (PDF 19 fn *, `measurement-circle`), On Spirals (PDF 19 fn *, `spirals`),
  Sand-reckoner (PDF 19 fn §, PDF 25, `sand-reckoner`), Cattle-problem (PDF 20,
  `cattle-problem`). The link text is plain (no `pubtitle` inside the `xref`), so these
  italic titles are not italic in the build.
- Printed with `<!-- XREF -->`: "[On the Sphere and Cylinder, I. 33, 34]" (PDF 22,
  Props. 33-34 of `sphere-cylinder-1`); "On floating bodies, I. 7 (p. 259 sq.)" (PDF 23
  fn †, page 259 = PDF 451, the note after Prop. 7 of `floating-bodies-1`). Once those
  entries exist these can become `xref`s.

## Readings settled on zooms (no question left)

- PDF 19 fn *: ὥς φησιν (rough breathing with acute, as printed); Ἡράκλειος.
- PDF 19 fn §: τοῦ ἀμοῦ πατρὸς with smooth breathing (as printed).
- PDF 20 fn §: ἓν μόνον; σφαιροποιΐαν with diaeresis and acute; καίτοι lower-case after a
  full stop, as printed. PDF 25: περὶ σφαιροποιΐας likewise.
- PDF 23: "well-known" is hyphenated mid-line (OCR "wellknown").
- PDF 24 fn *: εὑρὼν (rough), εὐδοκίμησέ (as printed, with the second acute).
- PDF 24 fn ¶: ὅπα (breathing and acute as printed).
- PDF 24 body and fn **: πᾶ βῶ printed without iota subscript; ταύτῃ … τῇ ἀναλογίᾳ with
  iota subscripts.
- PDF 25 fn ‡: "Math. u. Physik" (OCR "w."); fn †: "Instit., II. 5, 18" (OCR "1.").
- Words broken at line ends joined: Archi-medes' (PDF 20), geo-metrical (PDF 21),
  every-thing (PDF 23), how-ever, par-ticular, τρί-σπαστος (PDF 24), arrange-ment (PDF 25),
  Archi-medius (PDF 26).

## Looks wrong in the original

Nothing confirmed as a misprint. (The OCR's "Meusure-ment", "circumseribing", "ficures",
"DMacrobius", "Airchimedes" are its own; the page prints the words correctly.)

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- Greek: `<foreign xml:lang="grc">`, polytonic Unicode, breathing on the capital
  (Ἀ for printed 'Α); Greek elision with U+0027.
- Latin quotations: `<foreign xml:lang="la">`.
- Small-capital roman numerals in citations and "B.C." written as capitals.
- Range dashes as printed: long dash `<mdash/>`, short dash `<ndash/>`.
- A quotation containing a footnote mark uses `<lq/>`/`<rq/>` instead of `<q>`.
