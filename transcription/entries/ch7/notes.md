# Notes: ch7, Anticipations by Archimedes of the integral calculus

Printed pp. cxlii–cliv, PDF 146–158. Written to `source/entries/ch7.ptx`.

## What was done

- Pass 1: read every page image with the OCR text (`./scan pagetext 146 158`); manifest in
  `manifest.md` (divisions, the two tagged displays, display count per page).
- Pass 2: prose from the OCR checked against the page images; every display read from
  300–600 dpi zooms (in `zoom/`). Hyphenated line ends joined ("smallness", "magnitudes",
  "Accordingly", "correspondingly", "trigonometrical", "investigation", "intercepted",
  "progression", "circumscribed"); "reductio ad absurdum" is split "ab-/surdum" at a line end.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted per page on the scan and in the file: 147: 4, 148: 2, 149: 3, 150: 5,
  151: 3, 152: 8, 153: 10, 154: 9, 155: 7, 156: 7, 157: 6, 158: 6 (agree).

## Structure

- The opening text before "1." is the chapter's `introduction`.
- The eight numbered cases "1." to "8." (italic titles) are sections `ch7-section-1` to
  `ch7-section-8`; PreTeXt numbers them 7.1–7.8, the printed number after the chapter
  prefix, so nothing is renumbered in a way a reference needs. Nothing cites them.
- Section 7's "(1)", "(2)", "(3)" are kept as the opening words of their paragraphs.
- In § 1 the lettered lines (*a*), (*b*) (PDF 148–149) are each set on a line of their own
  in the original; they are kept as words of their sentence (formulae inside them are
  inline, as they are text lines, not displays). The two proportions after "(a) for the
  circle" / "(b) for the segment" are displays.
- On PDF 151, "(1)" and "and (2)" stand at the left of two displays; they are enumeration
  words, kept in the prose before each display, not equation tags.

## Hand-labelled displays

- "(α)", PDF 151: `ch7-eq-alpha`, two lines joined by a right brace, `\tag{\alpha}`; "and"
  at the left of the second line is kept inside the array. The label is Greek α (open
  loop, no stem, zoomed at 600 dpi), unlike the italic *a* of the (*a*)/(*b*) lines on
  PDF 148 (stemmed).
- "(β)", PDF 152: `ch7-eq-beta`, likewise, with "then"/"and" at the left. Cited on PDF 153
  ("the results (β) above"), an `xref` with `text="custom"`.
- Dotted leaders before the tags are dropped (typography).

## References to other entries

All written as printed with an `<!-- XREF: ... -->`; the work titles are `xref`s to the
whole entry, as ch6 does. Page references, printed → PDF (offset +192):
pp. 38, 51 → 230, 243; pp. 33, 47 → 225, 239 (sphere-cylinder-1); p. 137 → 329,
p. 142 → 334, pp. 107—9 → 299–301 (conoids-spheroids; the lemma there is the one the text
calls "On Spirals, Prop. 10"); p. 236 → 428, p. 242 → 434, p. 244 → 436
(quadrature-parabola). Bracketed "[I. 24, 35]" etc. are On the sphere and cylinder I;
bare "[Props. ...]" belong to the treatise named in the surrounding section (Conoids in
§§ 4–6, Spirals in § 7, Quadrature in § 8). The XREF comments say which entry; the
reviewer may check the guessed figure/proposition targets of the page references.

## Looks wrong in the original (kept as printed, confirmed on zooms)

- PDF 153 (p. cxlix): `\int_0^b (ax - x^2),` printed with no `dx` (400-dpi zoom
  `p153d`).
- PDF 158 (p. cliv): the triangles "QqF, QO₁R₁, QO₂D₁, ..." — D₁ is clearly printed (zoom
  `p158d`); the pattern suggests R₂. Kept.

## Faint marks (kept at their sensible reading)

- PDF 155: the closing parenthesis of "(nh)²" in the first lemma line is broken.
- PDF 156: a speck below the line after "say," (before "where c > b"); read as the comma.

## Judgments for the reviewer

- Small case fractions (½, ⅓, ¾, ³⁄₂) in displays as `\tfrac`, built-up fractions as
  `\frac`; inline as `\frac` (PDF 147–158).
- Product dot "." written `\,.\,`, following ch6 (PDF 150, 152, 154, 158).
- Division by a large bracket "(a + nh) / (a/2 + nh/3)" written with `\Big/` (PDF 152–154).
- Integrals: `\int_0^c x \, dx` with a thin space before d, where the page sets "x dx"
  close (PDF 152–158).
- The three-line chain on PDF 157 ("limit of h[...] = ... = ...") is aligned at the
  equals signs, the first line ending in an empty alignment cell.
- On PDF 154 the A of "if A denote the area of the triangle EqQ" is italic Latin A
  (zoomed; the same letter as in "A = nΔ").

## Conventions to add

- Small printed case fractions in displays: `\tfrac{p}{q}`.
- Large solidus between bracketed terms: `\Big/`.

## Renumbered divisions

None.

## Unreadable

None.
