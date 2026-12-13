# Feature Inventory: What the GNT Carries Beyond Pure Text

The Greek New Testament in this project (books 40–66 = Matthew–Revelation,
7,941 verses, **138,013 word rows**) is far more than a plain Greek text. This
document inventories every feature attached to it, with coverage figures.

Text source: OGNT v3.3 (see
[GNT_punctuation_and_critical_signs.md](GNT_punctuation_and_critical_signs.md)
for the punctuation/apparatus audit and OGNT provenance check).

---

## 1. Verse-level tables

Three verse-level tables, all covering all 7,941 verses (books 40–66):

| Table | Content |
|---|---|
| `original` | the Greek verse text with punctuation and apparatus signs |
| `lexicalEntry` | the verse's Strong numbers **in word order**: Mt 5:3 → `G3107,G3588,G4434,G3588,G4151,G3754,G846,G1510,G3588,G932,G3588,G3772,` (Μακάριοι οἱ πτωχοὶ τῷ πνεύματι...) |
| `interlinear` | ready-made **clickable HTML interlinear**, one verse per row: `<grk onclick="w(40,1682)">Μακάριοι</grk><gloss>Blessed [are]</gloss> <grk onclick="w(40,1683)">οἱ</grk><gloss>the</gloss> ...` — each Greek word links to its word ID — drop-in for any reader front-end |

## 2. Per-word linguistic features (`morphology` table, 138,013 rows)

| Feature | Coverage | Notes |
|---|---|---|
| `Word` | 100% | clean token — **no punctuation** (punctuation lives in verse text only) |
| `LexicalEntry` | 100% | lexical form + Strong number (`G4151,`) |
| `MorphologyCode` | 100% | RMAC codes (`N-NSF`) |
| `Morphology` | 100% | human-readable parse (`Noun,Nominative,Singular,Feminine`) |
| `Lexeme` | 100% | dictionary form (lemma) |
| `Transliteration` | 100% | romanization of every word |
| `Pronunciation` | 100% | for reading / audio alignment |
| `Gloss` | 100% | per-word English gloss |
| `Translation` | 100% | Berean-style literal rendering (e.g. Mt 1:1 → `[This is the] record`) |
| `BDAGContextSpecific` | 100% | **BDAG dictionary senses keyed to the specific occurrence** |
| `LSJContextSpecific` | 98.6% (136,101) | LSJ senses, same principle |
| `eStrongContextSpecific` | per row | extended-Strong cross references |
| `GlobalID` | 100% | stable word keys (`w1`, `w2`, ...) bridging the whole OpenGNT resource ecosystem — Levinsohn discourse features, OpenText linguistic annotations, keyed features, interlinear translations all map through this ID |
| `ClauseID` | 100% | word → clause assignment; **26,612 clause segments** across the NT — full clause segmentation without external tools |

## 3. Discourse & reading-experience flags

| Feature | Column | Present usage |
|---|---|---|
| **Words of Jesus (red-letter)** | `JesusWords` (0/1) | **414 words in 27 verses** — currently applied to the Beatitudes (Mt 5:3–12) and the Nicodemus discourse (Jn 3:3–21), the two most-quoted teaching passages |
| **Section headings** | `Heading` | 4, attached to the section's first word: Mt 5:3 *The Blessings*; Jn 3:1 *Born from Above*; Jn 3:22 *In the Judean Land*; Jn 3:31 *From Above and from the Earth* |
| **Linebreak** | `Linebreak` (0/1) | 20 rows — poetic-parallel line breaks inside Mt 5:3–6 (each beatitude's clause end: `πνεύματι`, `οὐρανῶν`, `πενθοῦντες`, ...) |
| **Paragraph** | `Paragraph` (0/1) | 3 rows (Mt 5:2, Jn 3:21, Jn 3:30) — paragraph-break hooks |
| `ABT` / `InterlinearABT` | per row | Amazing Bible Timeline cross-reference hooks |

## 4. Apparatus & in-text signs (summary — full details in
[GNT_punctuation_and_critical_signs.md](GNT_punctuation_and_critical_signs.md))

- `= ` **267 words** — identical to NA28 save minor orthography (OGNT `＝`,
  Mvar records the NA28 spelling)
- `*` **61 words** — reading differs from NA28 (OGNT `＊`, Mvar records the
  NA28 reading + RMAC + Strong)
- `+` **56 words** — adopted from BHP (53) / Byzantine textform (3),
  not present in the Berean base
- `[[ … ]]` — editorial enclosures: the longer ending of Mark (16:9–20) and
  the Pericope Adulterae (John 7:53–8:11)
- `—` em dash 42×, all word-final, rhetorical pause marks

## 5. Punctuation & capital conventions (summary)

- 18,281 standard marks (`,` 7,823 · `.` 5,800 · ano teleia 3,720 · Greek
  question mark 958) — **all word-final**, zero pre-word exceptions
- no quotation marks anywhere; direct speech = introductory verb + closing
  punctuation (ano teleia) + **capitalized first word** of the speech
- capitals additionally mark: sentence starts (3,833 verse-initial vs 3,873
  lowercase-initial continuation verses), proper names (1,413 never-lowercase
  forms), divine titles in nomina-sacra style (θεός 1,285, κύριος 628,
  χριστός 526, πνεῦμα 214, υἱός 199 + capitalized article 359), and
  questions (`τί` 124×)

## 6. How to verify / reanalyze

All figures in this file derive from `morphology.sqlite` books 40–66:

```sql
SELECT COUNT(*) FROM morphology WHERE Book BETWEEN 40 AND 66;              -- 138,013 words
SELECT COUNT(*) FROM morphology WHERE Book BETWEEN 40 AND 66 AND JesusWords=1;  -- 414
SELECT COUNT(*) FROM morphology WHERE Book BETWEEN 40 AND 66 AND Heading<>'';   -- 4
```

*Analysis date: 2026-12-13.*
