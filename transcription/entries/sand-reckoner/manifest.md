# Manifest: The Sand-reckoner (entry `sand-reckoner`)

Printed pages 221-232, PDF pages 413-424. Root element `chapter`. The entry begins at the
heading THE SAND-RECKONER. on PDF 413 (an opening page, no running head) and ends at the
foot of PDF 424; Quadrature of the parabola begins on PDF 425.

## 1. Front matter

Heading only: "THE SAND-RECKONER." in capitals, followed by a short rule. No author line,
date or abstract. Title stored as "The Sand-reckoner" (the book's title-case convention,
as `survey.yml` and the placeholder give it).

## 2. Divisions

The text before the first bold heading (PDF 413-419) is the chapter's `introduction`.
Bold run-in headings on lines of their own become unnumbered-in-print sections:

| printed heading | page (PDF) | element | xml:id |
|---|---|---|---|
| Orders and periods of numbers. | 227 (419) | section | sand-reckoner-section-orders-periods |
| Octads. | 229 (421) | section | sand-reckoner-section-octads |
| Application to the number of the sand. | 230 (422) | section | sand-reckoner-section-application |
| Conclusion. | 232 (424) | section | sand-reckoner-section-conclusion |

The bold "Theorem." (229, PDF 421) is a block inside the Octads section, not a division.

## 3. Numbered and unnumbered items

| original | page (PDF) | class | xml:id |
|---|---|---|---|
| Assumption 1 (numbered "1.", italic) | 222 (414) | assumption | sand-reckoner-assumption-1 |
| Assumption 2 | 223 (415) | assumption | sand-reckoner-assumption-2 |
| Assumption 3 | 223 (415) | assumption | sand-reckoner-assumption-3 |
| Assumption 4 | 223 (415) | assumption | sand-reckoner-assumption-4 |
| unheaded italic statement "To prove that ... chiliagon" | 224 (416) | proposition | sand-reckoner-proposition-chiliagon |
| unnumbered figure | 225 (417) | figure | sand-reckoner-figure-sun |
| display labelled (α) | 225 (417) | md, \tag{\alpha} | sand-reckoner-eq-alpha |
| display labelled (β) | 226 (418) | md, \tag{\beta} | sand-reckoner-eq-beta |
| unheaded italic statement "The following results can now be proved" | 226 (418) | proposition | sand-reckoner-proposition-universe |
| "Assumption 5." (italic heading) | 227 (419) | assumption | sand-reckoner-assumption-5 |
| "Theorem." (bold heading) | 229 (421) | theorem | sand-reckoner-theorem-product |
| display labelled (1) | 230 (422) | md, \tag{1} | sand-reckoner-eq-1 |
| table of diameters and grains | 231 (423) | tabular (bare) | sand-reckoner-table-diameters |

Footnotes: 414 (*), 415 (*, †), 418 (*). Ids sand-reckoner-fn-principles, -fn-pheidias,
-fn-assumption, -fn-proposition.

## 4. Numbering

Book numbering, chapter-prefixed, as PreTeXt gives it. Assumptions, propositions and the
theorem share PreTeXt's block counter, so "Assumption 5" will print as a different number:
the printed labels are kept in `Original` comments, and every printed reference
("[Assumption 2]") is an `xref` with `text="custom"` and the printed words. Displays with
printed labels (α), (β), (1) carry `\tag`.

## 5. Macros and notation

No new macros. Signs: `\not\gt` (printed > with a stroke, "not greater than"),
`\not\lt` (< with a stroke, PDF 422), `\angle`, ratio colon, `.` as multiplication
(`A_m \,.\, A_n`, `P\,.\,10^8`). Subscripts d_u, d_s, d_e, d_m.

## 6. Bibliography

None. In-text references: Blass, Jahrb. f. Philol. cxxvii (footnote, PDF 415);
Measurement of a circle, Prop. 3 (PDF 417; another entry, XREF comment).

## 7. Figures

One figure, PDF 417: circle of the earth (C, H, L, E), circle of the sun (O, F, K, G, P, Q),
arc of the great circle AOB, tangents. Cropped as `sand-reckoner-figure-1` (box 32, 68,
284 × 201 pt).

## 8. Render risks

Polytonic Greek in text and footnotes (`foreign xml:lang="grc"`); `\not\gt`; Unicode
curly quotes inside `\text{}` in displays; nested `aligned` with a brace.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original

Nothing confirmed. "p∂riod" (PDF 421, "first period") is a broken e in the print.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (public-domain book).
