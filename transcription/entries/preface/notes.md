# Notes: Preface (printed pp. v–ix, PDF 9–13)

## What was done

- Pass 1: read all five pages next to the OCR; wrote `manifest.md`.
- Pass 2: transcribed the whole preface, from the heading "PREFACE." (PDF 9) to the date "March, 1897." (PDF 13), into `source/entries/preface.ptx`. Page comments for v–ix. Prose comes from the OCR, checked line by line against the page images. I zoomed into the Greek word, π, the dates and the Latin inscription.
- Pass 3: `./scan validate` reports a clean result, and every reference has its target.

There are no displays, figures, footnotes or numbered items. The only mathematics is the inline <m>\pi</m> (PDF 10), and no macros were added.

## OCR errors corrected (the page prints the right word)

rarve → rare (PDF 11); Archimedus → Archimedis, Mwray → Murray, Thesawrus → Thesaurus (PDF 13); PREFACE, → PREFACE. and vil → vii (running heads, which I left out).

## Looks wrong in the original

Nothing.

## Judgments for the reviewer

- **Signature (PDF 13).** "T. L. HEATH." (flush right, capitals) and "*March*, 1897." (left) are two plain paragraphs, with a comment recording where they sit on the page. PreTeXt's `preface` has no signature element that I could confirm.
- **Cross-references (PDF 12).** "Much of the Introduction" is an `xref` to `introduction`. In "one chapter on the so-called νεύσεις", the word "chapter" is an `xref` to `ch5`. The earlier mention, "in the Introduction or at the bottom of the page", is generic and left as plain text.
- **Italics.** *Geometry of Forms and Situations*, *Geometry of Measurements* and *integrations* (PDF 9), and *deliberation* (PDF 10) are `em`. *inclinationes* (PDF 12) and the inscription *Archimedis effigies marmorea in veteri anaglypho Romae asservato* (PDF 13) are `foreign xml:lang="la"` wrapping `em`, as ch5 does. The *Conics* (PDF 11) and *Thesaurus Graecarum Antiquitatum* (PDF 13) are `pubtitle`. "Apollonius on Conic Sections" (PDF 9) is roman in print and stays plain.
- **Greek.** νεύσεις (PDF 12) is `foreign xml:lang="grc"`, as ch5 does.
- **Hyphens.** Line-end hyphens are joined: Apollonius, quadrature (PDF 9), hydrostatics (PDF 11), Introduction, propositions (PDF 12) and reluctantly (PDF 13). "to-day" (PDF 9) and "title-page" (PDF 13) are hyphenated mid-line, so the hyphens are kept. "anyone" (PDF 11) and "any one" (PDF 10, 13) are kept as printed.
- **Dates.** "1880–1" (PDF 11) uses `<ndash/>`.
- **Margin marks.** The pencil marks in the left margin of PDF 9 (and the sideways OCR noise) belong to the library, not the book; they are not transcribed.

## Renumbered divisions

None.

## Conventions to add

- A Latin phrase printed in italic: `<foreign xml:lang="la"><em>…</em></foreign>`. ch5 already does this.
