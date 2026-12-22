# Notes: Quadrature of the parabola (printed pp. 233–252, PDF 425–444)

## What was done
- Pass 1: every page read against its OCR text (`./scan pagetext 425 444`); manifest written.
- Pass 2: `source/entries/quadrature-parabola.ptx` written from the heading (PDF 425) to the
  end of Prop. 24 (PDF 444, the entry's last page; *On floating bodies, Book I* starts on
  PDF 445). Prose from the OCR checked line by line against the page images; every display,
  every relation sign, every Greek word read from zooms. Page comments for pp. 233–252.
- 19 figures cropped (`assets/quadrature-parabola-figure-1` … `-19`), each crop box checked
  on a zoom of the same box before cropping; each has a `description`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Counts (from the file)
24 propositions in 19 `proposition` blocks (grouped as printed: 6–7, 8–9, 10–11, 12–13,
14–15), 1 `definition`, 1 `corollary`, 19 images in 18 `figure`s, 6 footnotes, 6 hand-tagged
display rows. Displays were counted page by page against the scan.

## Judgments for the reviewer
1. **Heading footnote** (PDF 430): the * on "Propositions 6, 7*." hangs on the first words of
   the enunciation ("Suppose a lever"), since PreTeXt allows no footnote in a title.
   Recorded in the Original comment.
2. **Grouped propositions** (PDF 430–434) are one `proposition` each, as in
   *On conoids and spheroids* (`conoids-spheroids-prop-21-22`). The footnote's "Prop. 6",
   "Prop. 7", "Props. 6, 7" all link to `quadrature-parabola-prop-6-7`.
3. **Props. 14, 15** (PDF 433–434): the enunciation is set in roman, with only "It is required
   to prove that" and the two results in italics. The whole is the `statement`, so PreTeXt
   sets it all in italics. This is the same open question as *Conoids* Prop. 10 in that
   entry's review: how does the book treat a proposition whose enunciation is roman?
   The two results (1), (2) are one display of two rows, with the labels "(1)", "(2)"
   written at the left as printed (they are not cited as equations).
4. **Prop. 17 and the Cor. to Prop. 20** (PDF 438, 440): the page sets "It is now manifest
   that" / "It follows that" in roman and the rest in italics. Each is the whole `statement`
   with no `em`; a comment records it.
5. **Def.** (PDF 438, small capitals "Def.", after a short rule) is a `definition`; its bold
   words base, height, vertex are `term`. "by the definition" (PDF 439) links to it.
6. **Italic words inside displays of enunciations** ("but", "and", "trapezium", "area of
   segment", "sum of trapezia") are `\textit{}`, to match the italic page; in proof
   displays words are `\text{}`, and "a fortiori" `\textit{}`.
7. **References printed at the right of a display** ([Props. 6, 7] PDF 435; [Props. 14, 15]
   PDF 437; [Prop. 2] PDF 438; [Prop. 23] PDF 444) are written after the display as an `xref`
   with a comment. "[by means of Prop. 5]" (PDF 435) is inside a row of a multi-row display,
   so it stays text in the display, unlinked, with a comment.
8. **Row of dots** (PDF 442, after "C + c = ⅓B.") is an extra display row `\ldots\ldots…`.
9. **Two drawings of Prop. 4** (PDF 428) are cut into two `image`s in a `sidebyside`, unlettered
   as in the original.
10. **Quotation marks** that span paragraphs or hold a footnote ("Archimedes to Dositheus …
    Farewell." PDF 425–426; "And these propositions … conics.*" PDF 427; "For this is
    proved†." PDF 430) are `<lq/>`…`<rq/>`, since a `q` may not hold an `fn`.
11. **Line-end hyphens:** "life-/time" (PDF 425) → "lifetime" (the word occurs only here);
    "right-/angled" → "right-angled" (printed hyphenated mid-line on the same page);
    "afore-/said" → "aforesaid" (printed whole on PDF 426); "dis-/covered", "con-/tinually",
    "submul-/tiple", "in-/cluding", "re-/spectively", "seg-/ment", "dia-/meter", "re-/maining",
    "com-/bined" joined.
12. **"ad fin."** in the † footnote on PDF 430 is italic on the page: `em`. "Chapter II." links
    to the entry `ch2`.
13. **Faint mark** (PDF 438, footnote *): after "(at the end of the proposition)" the stop sits
    low, below the line, like a comma or a dropped period. Read as a period ("Moreover"
    follows with a capital); a comment in the file says so. Does not change the sense.

## References to other entries
- "[On the equilibrium of planes, I. 15]" (PDF 432): `xref` to the entry
  `equilibrium-planes-1`, with `<!-- XREF: On the equilibrium of planes I, Prop. 15 … -->`.
- "the Introduction, Chapter II., ad fin." (PDF 430): `xref` to `ch2`.

## Renumbered divisions
None.

## Conventions to add
- Words inside a display in an italic enunciation: `\text{\textit{...}}`; in a roman proof:
  `\text{...}` (the `conoids-spheroids` entry does the same).
- ≯ and ≮ as `\not\gt`, `\not\lt` (already in the conventions as `\not>`, `\not<`).

## What looks wrong in the original
Nothing confirmed as a misprint. The OCR errors ("Lalf", "puvabolo", "propostitions", "1s",
"wn", "tts" …) are the OCR's; the page prints the words correctly.

## Unreadable
None.
