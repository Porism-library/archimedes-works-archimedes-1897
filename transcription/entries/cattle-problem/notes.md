# Notes: The Cattle-problem (printed pp. 319–326, PDF 511–518)

## What was done
- Pass 1: read all eight pages (OCR text beside the page images), zoomed every display and
  the Greek; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/cattle-problem.ptx`: prose from the OCR checked against
  the image, every formula from 300-dpi zooms (Greek accents at 600 dpi). Added one macro to
  `source/main.ptx`: `\digitframe`.
- Pass 3: `./scan validate` clean, every reference has its target. (After the first run,
  two curly apostrophes U+2019 were replaced by `'` as the validator asked.)
- The entry runs from the heading on p. 319 to "660 pages!]" on p. 326. The printer's imprint
  at the foot of p. 326 (PDF 518) is the book's colophon and is not transcribed (a comment
  marks where it is).

## Arithmetic checks (evidence for the readings, nothing corrected)
All products in (α′)–(η′) (PDF 512–513), the eight values of (A) (PDF 513), 3³·4349 = 117423,
7·117423 = 821961, 353·4657 = 1643921, 2471·4657·117423 = 1351238949081, the factors
1409076 and 1485583, W = 1217263415886 and the printed sum 5916837175686 (PDF 515),
n = 4456749ξ², W = 46200808287018ξ² (PDF 516), and 2·3·7·11·29·353 = 4729494 (PDF 517) agree
with the printed figures. The other values of PDF 516 were read on a zoom and are clear.

## Display count (printed = file)
PDF 511: 2 · 512: 6 · 513: 5 · 514: 5 · 515: 4 · 516: 6 · 517: 6. Margin words between lines
of a display ("and", "or", "so that", "that is,") are `<intertext>`; "Thus" before the Y+Z
display on PDF 515 is ordinary text before a new display.

## Judgments for the reviewer
- **Divisions** (PDF 512, 516): the bold headings "Wurm's Problem." and "The complete
  problem." are `section`s (`cattle-problem-wurm`, `cattle-problem-complete`); the opening text
  is the chapter's `introduction`. The original prints them unnumbered; PreTeXt numbers them.
- **Heath's square brackets**: the bracket opened at "[There is an ambiguity" (PDF 512) closes
  only at "pages!]" (PDF 518); both kept as printed characters.
- **Labels (I), (II)** (PDF 511) and **(1)–(8)** of the sixteen alternative pairs (PDF 514)
  stand at the left of the lines and are never cited: kept as `\text{(I)}` etc. inside the
  display, not as tags.
- **Greek-letter labels** (α)…(ι), (α′)…(η′), (A): hand `\tag`s; every citation is an `xref`
  with `text="custom"`.
- **(A)** (PDF 513): an array closed by a right brace `\right\}` with `\tag{A}`; the dotted
  leader is dropped (typography).
- **Order of primed labels** (PDF 513): (ε′) is the y-equation, (ζ′) the z-equation, (η′) the
  x-equation, as printed.
- **Ditto table** (PDF 511): a `tabular` with the ditto marks set as „ (U+201E); the page
  prints a small double comma. The row "Let W, w be the numbers of white bulls and cows
  respectively," is a paragraph before it.
- **Hexagonal digit frame** (PDF 517): the original encloses 206541 in an elongated
  pointed frame meaning "206541 more digits". Rendered by the new macro
  `\digitframe{206541}` = ⟨ over/underlined 206541 ⟩. A reviewer should look at it in the
  built HTML and PDF.
- **Underline** under the value of z above "and the sum" (PDF 515): `\underline{...}` on the
  number, as printed (the rule spans only the number column).
- **Greek** (PDF 512): ἔμπεδον, ἰσόμετροι εἰς βάθος εἰς εὖρός τε, πλήθους, πλίνθου, read at
  600 dpi, in `<foreign xml:lang="grc">`. The original sets them in its (sloping) Greek type:
  not marked as italic.
- **Journal title** (PDF 512): `<pubtitle>Zeitschrift für Math. u. Physik</pubtitle>` with
  "(Hist. litt. Abtheilung)" as `<em>` in parentheses; the volume "XXV." is printed in small
  capitals, written as capitals.
- **Comma after (α)** on PDF 516 ("(α), (β),…(η), (θ)"): faint, read at 600 dpi as a comma.
- **"(1)" and "(2)"** on PDF 512 begin paragraphs at the left margin; kept as words of
  those paragraphs, not a list.

## Conventions to add
- **Product dot**: the book's "2 . 3 . 7", "3³ . 11" (a dot between factors) is written
  `\cdot` (2\cdot 3\cdot 7).
- **Ditto mark** in tables: „ (U+201E).
- **Digit frame** (Cattle-problem only so far): `\digitframe{...}` macro in `main.ptx`.
- **Printed equation labels at the left of a line** that are never cited ((I), (II), (1)–(8)):
  `\text{(…)}` inside the display rather than `\tag`.

## Renumbered divisions
| printed label | PreTeXt number | xml:id |
|---|---|---|
| Wurm's Problem (unnumbered) | section 1 of the chapter | `cattle-problem-wurm` |
| The complete problem (unnumbered) | section 2 of the chapter | `cattle-problem-complete` |

## Unreadable
None.

## Looks wrong in the original
Nothing found: every figure checked agrees, and the OCR's oddities ("cquation", "valuc",
"Onc", "1t", "ease") are the OCR's, not the page's.
