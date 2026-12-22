# Notes: The Sand-reckoner (entry `sand-reckoner`)

Printed pages 221-232, PDF 413-424. Model: claude-opus-5-5, skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/sand-reckoner.ptx`. Prose from the OCR checked against the
  page images line by line; every formula, exponent, fraction and relation sign read from
  zooms at 300 dpi (600 dpi for the Greek on PDF 415-416 and the footnote formula on PDF
  418). Page comments at every printed page start.
- Figure: one, cropped from PDF 417 as `assets/sand-reckoner-figure-1` (box 32, 68,
  284 × 201 pt; edges checked against a zoom).
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or
  PDF built (left to the worker and reviewer).

## Structure

- The text before the first bold heading (PDF 413-419) is the chapter's `introduction`.
- Bold headings on lines of their own become sections: "Orders and periods of numbers",
  "Octads", "Application to the number of the sand", "Conclusion". The bold "Theorem." is
  a `theorem` in the Octads section.
- Assumptions 1-4 (unheaded, "1." to "4." with italic statements) and the italic-headed
  "Assumption 5." are `assumption` blocks. The two unheaded italic statements "To prove
  that (on this assumption) ..." (PDF 416) and "The following results can now be proved"
  (PDF 418) are `proposition` blocks; the text later calls them "the last proposition" and
  "the proposition above". No "Proof" is printed, so the arguments are plain paragraphs.

## Renumbered divisions

PreTeXt numbers what the original leaves unnumbered:

| printed label | PreTeXt number | xml:id |
|---|---|---|
| Orders and periods of numbers (unnumbered) | section N.1 | sand-reckoner-section-orders-periods |
| Octads (unnumbered) | section N.2 | sand-reckoner-section-octads |
| Application to the number of the sand (unnumbered) | section N.3 | sand-reckoner-section-application |
| Conclusion (unnumbered) | section N.4 | sand-reckoner-section-conclusion |

The assumptions, propositions and theorem share PreTeXt's block counter, so Assumption 5
does not print as "5". Every printed reference to an assumption in prose is an `xref`
with `text="custom"` and the printed words.

## References

- In prose: "[Assumption 5]" (PDF 422) is an xref; page references "[p. 227]" (PDF 422,
  423, 424) are xrefs with the printed words to Assumption 5 or the "following results"
  proposition; the footnote's "(pp. 224—6)" (PDF 415) is an xref to the chiliagon
  proposition.
- Inside displays ("[Assumption 1]", "[Assumption 2]", "[Assumption 3]" on PDF 417, 419;
  "by (α)", "by (β) above" on PDF 417, 418) a link cannot be made; they are `\text{}`
  as printed, with a comment naming the target id. Reviewer: check this is acceptable.
- Other entries: "[Cf. Measurement of a circle, Prop. 3.]" (PDF 417) written as printed
  with `<!-- XREF: ... (measurement-circle-proposition-3) -->`; footnote on PDF 414
  "Introduction, Chapter II., ad fin." has an xref to `ch2` for "Chapter II." and an XREF
  comment for the note at the end of the list of lost works.

## Judgments for the reviewer

1. PDF 413-415: the treatise's opening quotation runs from "There are some" to
   "ὄψει)." across paragraphs and assumption blocks: `<lq/>` and `<rq/>`, as in
   equilibrium-planes-1.
2. PDF 418: the footnote mark * is printed in a display, after "CF : EQ"; the `fn` is
   placed right after the display. The footnote's formula, set on its own line in the
   print, is inline `<m>` with `\dfrac`, since a footnote cannot hold a display.
3. PDF 417 and 422: two displays with a right brace: written with
   `\left.\begin{aligned}...\end{aligned}\right\}`. On PDF 422 the brace covers the
   second to last lines; the first line is a separate `mrow`, and "grains of sand." is
   an `array` beside the brace.
4. Displays where several lines have different words at the left ("Hence", "so that",
   "or", ...): the words are `\text{}` at the head of each `mrow`, aligned on the
   relation. On PDF 419 "(2) (Perimeter of earth) ⊁ 3,000,000 stadia." begins a paragraph
   and is set in the same display as the lines after it.
5. Labels (α), (β) (PDF 417, 418) and (1) (PDF 422) are `\tag{}` as printed, like the
   cattle-problem entry, not PreTeXt numbers. The dot leaders before them are left out.
6. PDF 420-421: the scheme of periods and orders is one bare `tabular` (4 columns), with
   the ditto marks as „ (as in cattle-problem), vertical dots as `\vdots`, and the period
   headings, printed in small capitals, as ordinary text ("First period.").
7. PDF 423: the table of diameters is a bare `tabular` with a minor rule after the
   diameter column; each printed line of the right column is a row; lines broken in print
   ("(10th term of / series)", "second / order.") are kept whole.
8. Multiplication dot printed "." between factors (A_m . A_n, P . 10^8, 8 . (10^8 − 1),
   (10,000)^3 . ('universe')) written `\,.\,`, as in conoids-spheroids.
9. Italic statements: words printed upright inside them ("(on this assumption)", PDF
   416; "(sphere of the)", PDF 415; the bracketed text in the Theorem, PDF 421) are plain
   text, since PreTeXt sets the statement itself. In the italic sentences of PDF 423-424,
   the numbers are upright and are left outside the `em`.
10. "100,000,000th order" (PDF 420): only "th order" is italic in print, so the digits
    are outside `em`.
11. Assumption 5 (PDF 419): its heading is printed in italics, unlike 1-4; both its
    paragraphs are put in the statement.

## Faint or broken marks (kept at their sensible reading)

- PDF 421, "first period": the e of "period" is broken in the print (OCR "pariod").
- PDF 423, row (2): a speck beside "<" before "22nd term"; read as "<".
- PDF 419: a mark over the D of the running head (not transcribed).

## What looks wrong in the original

Nothing found. "10^{56+7} = 10^{63}" (PDF 424) and the other numbers were read on zooms and
match the print.

## Greek

Read at 300-600 dpi: τὰ γραφόμενα (413); Ἀρχαί (414 fn); ὀργανικῶς, τὰν γωνίαν, εἰς ἂν ὁ
ἅλιος ἐναρμόζει τὰν κορυφὰν ἔχουσαν ποτὶ τᾷ ὄψει (415); τοῦ ἀμοῦ πατρὸς, τοῦ Ἀκούπατρος
(415 fn); κανών, ἐπεὶ αἱ ὄψιες οὐκ ἀφ᾽ ἑνὸς σαμείου βλέποντι, ἀλλὰ ἀπό τινος μεγέθεος
(416); αἱ μυριακισμυριοστᾶς περιόδου μυριακισμυριοστῶν ἀριθμῶν μυρίαι μυριάδες (420; the
line-end hyphen in μυρια-κισμυριοστῶν joined). A reviewer who knows Greek should check the
breathings on ἂν (415) and αἱ (416, 420).

## Conventions to add

- Printed "not less than" (< with a stroke, PDF 422) is `\not\lt`, as the conventions
  give `\not<`; in XML `\not\gt` / `\not\lt`.
- Single quotation marks inside a display (‘universe’) are typed as Unicode ‘ ’ inside
  `\text{}`, since `sq` cannot go into mathematics.
- Small-capital roman numerals of a journal volume ("cxxvii.", PDF 415) written in
  capitals with a comment, as "Eucl. VI. 3" and "MSS." are elsewhere.
- Ditto marks in tables: „ (following cattle-problem).
