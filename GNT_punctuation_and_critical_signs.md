# Punctuation & Critical Signs in the Greek New Testament

Documented from the GNT text stored in this project's morphology database
(books 40–66 = Matthew–Revelation, 7,941 verses, 138,013 words — verse text in
the `original` table, word tokens in `morphology.Word`).

**Base text:** OGNT v3.3 (Open Greek New Testament base text, compiled from the
Berean Greek Bible / Nestle 1904 — see
[eliranwong/OpenGNT](https://github.com/eliranwong/OpenGNT)). The OGNT base
file itself contains **no punctuation, no dashes, no brackets and no digits**
(verified: zero occurrences in all word fields) — all punctuation, editorial
brackets and annotation signs described here were applied in **this extended
project's refinement**, mapped one-to-one onto OGNT's own word-level
annotation columns (see "Provenance check" below).

---

## 1. Word tokens are punctuation-free

The `morphology.Word` column contains **no punctuation characters at all** —
all words are clean Greek tokens. Punctuation exists only in the
`original` verse text.

## 2. Standard punctuation — always after the word

| Character | Unicode / name | Occurrences | Style |
|---|---|---|---|
| `,` | comma | 7,823 | attached to the preceding word, space after |
| `.` | full stop | 5,800 | attached to the preceding word |
| `·` | Greek *ano teleia* (U+0387) | 3,720 | raised dot, functions as Greek semicolon; also introduces direct speech |
| `؛` | Greek question mark (U+037E) | 958 | attached to the preceding word |

**Placement rule (verified over the full text): every one of these 18,281
marks comes *after* the word it closes and is separated from the following
word by a space. Zero tokens begin with punctuation.** Example flow:
`Ἀβραὰμ δὲ ἐγέννησεν τὸν Ἰσαάκ, Ἰσαὰκ δὲ ἐγέννησεν τὸν Ἰακώβ, ...`

Direct speech is **not quoted** — it follows the standard Greek convention of
introducing speech after a comma / raised dot with a capital letter:
`τῷ παραλυτικῷ· Ἐγερθεὶς ἆρόν σου τὴν κλίνην ...`

## 3. No quotation marks at all

There are **no «», "“ ”, ‘ ’ quotation marks anywhere in the text.** Dialogue,
citations and OT quotations are carried purely by the punctuation above (and
by the OGNT `OTquotation` annotation column, whose `<ot>…</ot>` markers live in
the source data, not the running text).

The only characters that ever stand **before** a word are the `[[` editorial
brackets (§5).

## 4. Em dash `—` (42 occurrences)

A rhetorical/pause dash. **All 42 attach after the word** (word`—` + space),
never before a word. It marks a break or emphasis inside a sentence, e.g.:

- Mt 9:6 `ἐξουσίαν ἔχει ὁ Υἱὸς τοῦ ἀνθρώπου ἐπὶ τῆς γῆς ἀφιέναι ἁμαρτίας— τότε λέγει τῷ παραλυτικῷ·`
- Lk 2:35 `καὶ σοῦ δὲ αὐτῆς τὴν ψυχὴν διελεύσεται ῥομφαία— ὅπως ἂν ἀποκαλυφθῶσιν ...`
- 1 Jn 2:19 `εἰ γὰρ ἐξ ἡμῶν ἦσαν, μεμενήκεισαν ἂν μεθ᾽ ἡμῶν— ἀλλ᾽ ἵνα φανερωθῶσιν ...`

It is **not** a quotation dash: direct speech is not bracketed by dashes
anywhere.

## 5. Double square brackets `[[ … ]]` — the only pre-word marks

Used exactly like NA27/NA28's double brackets: **editorial enclosure of
passages absent from the earliest witnesses.** Three spans:

| Span | Passage |
|---|---|
| Mark 16:9 — 16:20 (`[[Ἀναστὰς δὲ πρωῒ ...`) | the longer ending of Mark |
| Mark 16:20 — 16:20 (`]] [[πάντα δὲ τὰ παρηγγελμένα ...`) | verse-level boundary inside the ending (bracket end + bracket start within one verse) |
| John 7:53 — 8:11 (`[[Καὶ ἐπορεύθησαν ἕκαστος ...`) | the Pericope Adulterae |

Closing `]]` always attaches after the final word of the enclosed span. These
are the only occurrences of `[`/`]` outside the three plain-square-bracket
pairs of Mark 16 (same enclosure, single brackets).

## 6. The small apparatus convention: `=`, `*`, `+`

Three ASCII signs follow words (after any punctuation, e.g. `πᾶσι=`,
`,=`, `.*`, `,+`). Each maps **one-to-one** onto a marker in OGNT v3.3's
`〔Note｜Mvar｜Mlexeme｜Mrmac｜Msn｜MTBESG〕` column (semantics per
[OpenGNT fileDescription.md](https://github.com/eliranwong/OpenGNT/blob/master/fileDescription.md)):

| Sign in our text | OGNT marker | Count | Meaning |
|---|---|---|---|
| `=` | `＝` (U+FF1D) | **267** | The word is **identical to the corresponding NA28 word except for a minor orthographical difference** (spelling/elision/movable-nu style). The OGNT `Mvar` column gives the *NA28 spelling*: e.g. text `ἀλλὰ` → NA28 `ἀλλ᾽`; text `πᾶσι` → NA28 `πᾶσιν`. |
| `*` | `＊` (U+FF0A) | **61** | The text **differs from NA28 by choosing a different word/reading**. `Mvar` records the NA28 alternative, with its lexeme, morphology (RMAC) and Strong number: e.g. Mt 4:16 text `σκοτίᾳ*` vs NA28 `σκότει`; Mt 7:14 text `ὅτι*` vs NA28 `τί`. |
| `+` | `＋BHP` (53) / `＋BYZ` (3) | **56** | A word **not present in the original Berean Greek data, adopted into the text from the Bunning Heuristic Prototype (BHP)** (53 words) **or from the Byzantine textform** (3 words). These are additions required to reach the NA28-equivalent text, e.g. the clause-opening `Καὶ+` of Mt 8:8 (Byzantine), `ἰδὼν+` of Mt 9:4 (BHP). |

These are the three note types OGNT's file description defines
("'＋' means a Greek word not in the original Berean Greek data …; '＊' means
the main word is different from NA28; '＝' means the main word is identical to
the corresponding word in NA28, with minor orthographical difference").

> Note: OpenGNT's fileDescription says "3 words adapted from Byzantine text,
> 2 from BHP" — that description is out of date; the published v3.3 data
> actually contains **53 `＋BHP`** and **3 `＋BYZ`** words (counted directly
> from `OpenGNT_version3_3.csv`).

### Complete occurrence lists

Every occurrence is listed in full, with its OGNT alternate reading:

- [`apparatus_equals_signs.tsv`](apparatus_equals_signs.tsv) — 267 rows
- [`apparatus_asterisk_signs.tsv`](apparatus_asterisk_signs.tsv) — 61 rows
- [`apparatus_plus_signs.tsv`](apparatus_plus_signs.tsv) — 56 rows (BHP/Byzantine marked per row)

Columns: `Book, Chapter, Verse, GNTword (sign included), Sign,
OGNT_note_marker, Alternate_reading_in_OGNT_Mvar (Mvar｜lexeme｜rmac｜strong)`.
Book numbers follow the database convention (40 = Matthew … 66 = Revelation).

Distribution highlights:
- `=` concentrates in Pauline/Acts usage (Acts 42, Romans 26, 1 Cor 27,
  Galatians 24 — mostly the `ἀλλὰ`/`ἀλλ᾽` elision and movable-nu forms).
- `*` peaks in Acts (15) — genuine reading choices.
- `+` appears across Gospels/Acts/Romans/Revelation (Mt 7, Lk 10, Rev 4).

## 7. Other markup (not punctuation)

- `<grk> … </grk>` — wraps **every** verse (7,941 pairs). These are the only
  characters that can appear "before a word" in the XML sense.
- `/` — exactly one per verse (7,941), part of the `original` row format, not
  verse text.
- Trailing footnote digits — 3 verses carry a stray digit directly after a
  word during processing (`χεῖρα2`, `ἔχοντι3`, `ξηράν1` Mk 3:3; `ταῦτα2 δὲ1`
  Lk 18:4; `ὁ3 Παῦλος4 μεγάλῃ1` Acts 16:28). Worth cleaning in a future
  refinement pass.

## 8. How direct speech is signaled

The text uses **no quotation marks at all**; direct speech is identified by
three cooperating cues (the standard Greek editorial, Nestle/BFBS-family
convention):

1. **The introductory verb** — λέγει, εἶπεν, εἶπαν, ἔφη, ἀποκριθείς/ἀπεκρίθη, ἔλεγεν …
2. **Punctuation closing the introduction** — almost always the *ano teleia*
   (raised dot `·`), sometimes a comma or nothing:
   `εἶπεν·` 162×, `λέγει·` 46×, `εἶπαν·` 43×, `ἔφη·` 22×.
3. **A capitalized first letter on the spoken words**, even mid-verse:

   - Mt 9:6 `... ἀφιέναι ἁμαρτίας— τότε λέγει τῷ παραλυτικῷ· **Ἐ**γερθεὶς ἆρόν σου τὴν κλίνην ...`

Counts (full-text audit):

| Cue | Count |
|---|---|
| Speech verb + (optional `·`) + **capitalized** next word | 317 |
| Speech verb + **lowercase** next word | 655 — *not* speech starts (object/connective follows: `εἶπεν αὐτοῖς`, `λέγει δὲ`) |
| Mid-verse capitals directly following the ano teleia | 458 (of 1,163 mid-verse capitals) |
| Speech-start capitals following the Greek question mark `؛` | 14 — a reply opens the speech: Mk 8:29 `τίνα με λέγετε εἶναι؛ **Ἀ**ποκριθεὶς ὁ Πέτρος λέγει αὐτῷ ...` |

**Caveat:** a mid-verse capital alone does *not* identify speech — 1,163
mid-verse capitalized words exist, many of them proper names (e.g. the
genealogy `... ἐκ τῆς Θάμαρ, **Φ**αρὲς δὲ ...` after a comma). The reliable
in-text signature is *introductory verb + closing punctuation + capital*.

**Machine-readable alternative:** the OGNT source data itself carries explicit
speech boundaries — the `reportedSpeech` (`<rs>`/`</rs>`), `embeddedReportedSpeech`
(`<ers>`/`</ers>`) and `OTquotation` (`<ot>`/`</ot>`) word-level columns of
[OpenGNT_keyedFeatures.csv](https://github.com/eliranwong/OpenGNT/blob/master/OpenGNT_keyedFeatures.csv.zip),
so downstream readers can mark speech spans without any capital-letter
heuristics.

## 9. Other uses of capital letters

14,031 capitalized words appear in the text. Beyond the direct-speech starts
of §8, capitals serve five purposes:

### 9.1 Sentence / paragraph starts — capitals mark sentences, not verses

- **3,833 verse-initial capitals** — but capitals do *not* track verses:
  **3,873 verses begin lowercase**, because they continue the previous
  verse's sentence (Nestle/NA run-on flow):
  Mt 1:21 opens mid-sentence with `τέξεται δὲ υἱὸν ...`, continuing Mt 1:20.
- **186 mid-verse capitals directly after a full stop** — a new sentence
  inside a verse.
- 955× capitalized `Καὶ` (vs 8,025 lowercase) — sentence/paragraph openers
  (`Καὶ ἐγένετο ...`).

### 9.2 Proper names — the largest group

1,413 distinct word forms **never appear lowercase** (Ἰησοῦς, Πέτρος, Δαυὶδ,
Βηθλέεμ, Ἰουδαίοι, Δαυὶδ ...). The largest mid-verse group: 7,709 capitals
follow an ordinary word with no intervening punctuation — mid-clause proper
names (`τὸν Ἰακώβ`, `καὶ ἐν Βηθλέεμ`).

### 9.3 Divine names / titles (nomina-sacra-style capitalization)

The most distinctive feature of this text (Nestle-1904 style): words
referring to God / Christ / the Spirit are **capitalized even mid-sentence**
—including the article:

| Form | Capitalized | Lowercase |
|---|---|---|
| θεός (θεός/θεοῦ/θεῷ/θεόν/θεάν…) | 1,285 | 24 |
| κύριος (κύριος/κυρίου/κυρίῳ/κύριε…) | 628 | 63 |
| χριστός (all case-forms) | 526 | 1 |
| πνεῦμα (all case-forms) | 214 | 109 |
| υἱός (all case-forms) | 199 | 106 |
| article Ὁ/Ὃ (sentence-initial before a divine title) | 359 | — |

Examples: Mt 1:20 `ἄγγελος **Κ**υρίου`, Mt 3:16 `εἶδεν τὸ **Π**νεῦμα τοῦ
**Θ**εοῦ`, Mt 2:14 `**Ὁ** δὲ ἐγερθεὶς παρέλαβεν ...`. The lowercase
occurrences are the meaningful exceptions — human `κύριος` (a landowner:
`κυρίῳ τῆς ἀμπέλου`), human/evil `πνεύματα`, human `υἱοί` (sons of Zebedee) —
the capital cleanly disambiguates the referent.

### 9.4 Questions

`τί` is capitalized 124× when opening a question/speech (`Τί ζητεῖτε;`) vs
220 lowercase (`τίνα με λέγετε εἶναι;`), and 89 capitals follow the Greek
question mark, opening a reply speech.

### 9.5 Appendix signs (trivial)

13 capitals directly after the apparatus marks `=` `*` `+` — a sentence or
paragraph happens to start there (e.g. Mt 5:44 `Ἀλλὰ= **Ἐ**ὰν πεινᾷ ...`).

## 10. Provenance check (how this was verified)

The word-level text of the database was reconstructed verse-by-verse from
OGNT v3.3 (`OpenGNT_version3_3.csv`, column `〔OGNTk｜OGNTu｜OGNTa｜lexeme｜rmac｜sn〕`,
field `OGNTa`) and compared with the database verse text with punctuation
stripped: **7,938 of 7,941 verses match exactly**; the 3 exceptions are the
trailing digits of §7. All 267 `=` / 61 `*` / 56 `+` signs align with the
OGNT `Note`-column markers (`＝`/`＊`/`＋BHP`/`＋BYZ`) at the correct verse and
word position with **zero mismatches**.

*Analysis date: 2026-12-13; source: `21_new_lxx_updates/morphology.sqlite`
books 40–66 in the LXX-Rahlfs-1935 workspace.*
