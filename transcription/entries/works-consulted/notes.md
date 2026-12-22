# Notes: List of the principal works consulted (works-consulted)

PDF 15–16, printed xi–xii.

## What was done
- Read both page images; read every line of the list on 295-dpi zooms
  (`zoom/p15a`, `p15b`, `p15c`, `p16a`, `p16b`) against the OCR text, which had many
  errors in italics and small capitals (e.g. "Eutocti", "wvon", "tibersetzt", "Futocii",
  "Huurscn", "17 periodo", "Maxnranieny Marig", "Terminologic", "Alexandrinerzedt",
  "Gdometrie", "Premitre", "Geschichie", "vm Altertum"). All words taken from the image.
- Wrote `source/entries/works-consulted.ptx`: two `ul marker=""` lists (one per printed
  group), one `li` per work, 5 + 19 = 24 works. Page comments at xi (PDF 15) and
  xii (PDF 16; the page turns between the Hultsch "Arithmetica" and Hultsch "Heronis"
  entries, so the comment sits between those two items).
- `./scan validate`: clean, every reference has its target.

## Judgments for the reviewer
- **Structure** (PDF 15): the short rule between the first five works and the rest is
  shown by splitting the list into two lists; the rule itself is not reproduced (comment
  in the source).
- **Small capitals** (PDF 15–16): authors' names (caps and small caps) are in ordinary
  case. The small-capital roman numerals "ii. 1" (Hultsch, twice, PDF 15) and "Band i"
  (Cantor, PDF 15; Susemihl, PDF 16) are written as capitals "II", "I", with a comment;
  "Tome I." (Marie, PDF 16) is printed as a full capital.
- **Title markup**: book and encyclopaedia titles are `pubtitle`. The encyclopaedia
  article names "Archimedes" and "Arithmetica" (PDF 15, italic after "Article") are `em`,
  not `articletitle`, since `articletitle` would add quotation marks the page does not
  print. The full stop after a title is printed italic but is placed outside the
  `pubtitle`.
- **Line-end hyphens**: "Asca-/lonitae" → "Ascalonitae", "Anmerk-/ungen" → "Anmerkungen"
  (PDF 15), "Copen-/hagen" → "Copenhagen" (PDF 16, spelled whole elsewhere in the list).
- Date ranges "1880–1", "1883–8", "1876–8" and page ranges use `ndash`, as printed with
  en rules.
- No `biblio` elements and no `foreign` language tags on the titles.

## Unreadable
Nothing.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- Small-capital roman numerals in prose (volume numbers "Band i", "ii. 1") are written
  as capital roman numerals.
