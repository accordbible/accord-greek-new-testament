# Accord Greek New Testament

Accord Greek New Testament — base text &amp; enhanced datasets · new uploads coming soon

This is an extended project of the original repository
[eliranwong/OpenGNT](https://github.com/eliranwong/OpenGNT)
([Open Greek New Testament Project](https://OpenGNT.com)). The original
project has already done a lot of amazing work — far beyond just providing the
base text: it offers **OGNT** ([Open Greek New Testament
Base Text](https://github.com/eliranwong/OpenGNT/blob/master/OpenGNT_BASE_TEXT.zip)),
a FREE NA-equivalent text of the Greek New Testament that is
[the closest equivalent to the text of NA28 / NA27](https://github.com/eliranwong/OpenGNT/tree/master/CompareOGNTwithNA28),
aligned with a wide range of high-quality, open-source scholarly materials —
including Tyndale Amalgamated NT Tagged texts, OpenText Linguistic
Annotations, Levinsohn Greek New Testament discourse features, Berean
interlinear translations, Mounce Greek-English dictionary and more — together
with an online reader for FREE ACCESS of the major resources integrated in
that project.

This extended project brings that work further: it integrates new corrections,
enhancements and additional features, built for **academic studies** and for
use with the [AccordBible](https://accordbible.org) project
([GitHub](https://github.com/accordbible)).

## New datasets coming soon 🚧

Uploads of new datasets will be available in this repository soon. Please
check back for updates, or watch/star this repository to get notified.

## Documentation already available 📖

- **[Punctuation & Critical Signs in the Greek New Testament](GNT_punctuation_and_critical_signs.md)** —
  a full audit of the punctuation style of the GNT text (books 40–66 in the
  project's morphology database): the word-final punctuation convention, the
  em dash, the `[[ ]]` editorial enclosures of the Longer Ending of Mark and
  the Pericope Adulterae, and the complete provenance check against OGNT v3.3.
- Complete occurrence lists of the small apparatus signs, each row carrying
  the OGNT alternate reading it maps to:
  - [`apparatus_equals_signs.tsv`](apparatus_equals_signs.tsv) — 267 words marked `=` (minor orthographical difference from NA28)
  - [`apparatus_asterisk_signs.tsv`](apparatus_asterisk_signs.tsv) — 61 words marked `*` (reading differs from NA28)
  - [`apparatus_plus_signs.tsv`](apparatus_plus_signs.tsv) — 56 words marked `+` (adopted from BHP / Byzantine textform)
- **[Feature Inventory: What the GNT Carries Beyond Pure Text](GNT_feature_inventory.md)** —
  every annotation layer of the database's GNT: verse-level tables (Strong
  chains, clickable HTML interlinear), per-word linguistic features (clause
  segmentation, BDAG/LSJ context-specific senses, transliteration,
  pronunciation, RMAC parsing, GlobalIDs), red-letter / heading / linebreak /
  paragraph flags, and the apparatus and capital-letter conventions.

## Datasets and derivative works

> **TODO:** descriptions of the datasets and derivative works included in
> this project will be added here as they are uploaded.

<!-- Placeholder: describe each dataset / derivative work below, e.g.
     - name / filename
     - source work it derives from
     - corrections and enhancements applied
     - format(s) provided
     - intended use (academic study, AccordBible integration, ...)
-->

---

## Based on the Open Greek New Testament Project (OGNT)

The base text used in this project is the base text of the Open Greek New
Testament Project
([OGNT](https://github.com/eliranwong/OpenGNT/blob/master/OpenGNT_BASE_TEXT.zip)),
the latest base text (version 3) of that project. Read below for descriptions
of the original project and its source materials.

The base text of the original project, OGNT, was compiled from
[Berean Greek Bible](https://greekbible.org) and its associated database,
which is primarily based on the Greek New Testament, Η ΚΑΙΝΗ ΔΙΑΘΗΚΗ,
edited by Eberhard Nestle, published in 1904 by the British and Foreign Bible
Society. The Greek New Testament (Nestle, 1904) is a public domain document
worldwide, without any limitations for use or copyright issues.

As the Greek New Testament (Nestle, 1904) shares the same heritage with later
NA texts (e.g. NA27, NA28), OGNT is a very good candidate for bridging a free
Greek New Testament text with resources originally keyed to the text of
NA27 / NA28.

The base text and the rest of the original Open Greek New Testament Project
are released under the license described below, which applies to the datasets
in this extended project as well.

## License of the base project (OGNT)

The main text of the Open Greek New Testament Project, OGNT in short, is
released under the following license:

<span property="dct:title">Open Greek New Testament Project</span> by
[Eliran Wong](https://marvel.bible) is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).
Based on a work at [https://github.com/eliranwong/OpenGNT](https://github.com/eliranwong/OpenGNT).
Online Readers are available at [https://app.biblemate.ai](https://app.biblemate.ai)
and [https://OpenGNT.com](https://OpenGNT.com). Permissions beyond the scope
of this license may be available at
[https://marvel.bible/contact/contactform.php](https://marvel.bible/contact/contactform.php).

## Other Credits of the base project

**STEPBible-Data**: "Tyndale House, Cambridge"
[www.TyndaleHouse.com](https://www.TyndaleHouse.com), and "STEP Bible"
[www.STEPBible.org](https://www.STEPBible.org), and source at
[tyndale.github.io/STEPBible-Data/](https://tyndale.github.io/STEPBible-Data/)

**Bunning Heuristic Prototype Greek New Testament**: Bunning, Alan, ed. (2017)
Bunning Heuristic Prototype Greek New Testament. Preliminary Draft,
December 29, 2017. [https://github.com/greekcntr/BHP](https://github.com/greekcntr/BHP)

**Berean Interlinear Bible**: The Holy Bible,
[Berean Interlinear Bible](https://interlinearbible.com), BIB. Copyright
©2016, 2018 by Bible Hub. Used by Permission. All Rights Reserved Worldwide.
- [berean.bible](https://berean.bible) — Berean Bible Homepage
- [interlinearbible.com](https://interlinearbible.com) — Berean Interlinear Bible
- [literalbible.com](https://literalbible.com) — Berean Literal Bible
- [bereanbible.com](https://bereanbible.com) — Berean Study Bible
- [emphasizedbible.com](https://emphasizedbible.com) — Berean Emphasized Bible

**The OpenText.org Syntactically Annotated Greek New Testament**: Stanley E.
Porter, Matthew Brook O'Donnell, Jeffrey T. Reed. Source:
[GNT Annotation (version 1.0)](https://github.com/OpenText-org/GNT_annotation_v1.0).
This annotation was completed in 2006 and was made available for viewing on
the OpenText.org website and also implemented in Logos bible search software.
The annotation data has been migrated to a new, inline XML format by
Christopher Land and the base text has been corrected and updated to the NA28
by Christopher Land and Ryder Wishart.

**Levinsohn's Greek New Testament Discourse Features**: Stephen Levinsohn's
complete discourse features markup of the Greek New Testament (UBS4/NA27).
This data was originally developed in BART and follows principles Levinsohn
documented in his volume of Discourse Features of New Testament Greek.
Source: [https://github.com/biblicalhumanities/levinsohn](https://github.com/biblicalhumanities/levinsohn).
©2016 SIL International. [License](https://github.com/biblicalhumanities/levinsohn/blob/master/LICENSE.md).
Released by: Paul O'Rear, Associate Coordinator, International Translation,
SIL International.

**NET Bible Copyright 2nd Edition (2017)**: The NET Bible® verse text (no
Notes) can be used by anyone and integrated into your non-commercial project
or publication upon condition of proper Biblical Studies Press copyright and
organizational acknowledgments
([http://netbible.com/net-bible-copyright](http://netbible.com/net-bible-copyright)).
Copyright and organizational acknowledgments: NET Bible® Copyright THE NET
BIBLE®, New English Translation (NET) Scripture quoted by permission.
Quotations designated (NET) are from the NET Bible® copyright ©1996-2016 by
Biblical Studies Press, L.L.C. [http://netbible.com](http://netbible.com) All
rights reserved. The names: THE NET BIBLE®, NEW ENGLISH TRANSLATION COPYRIGHT (c) 1996 BY
BIBLICAL STUDIES PRESS, L.L.C. NET Bible® IS A REGISTERED TRADEMARK. THE NET BIBLE® LOGO, SERVICE MARK COPYRIGHT (c) 1997
BY BIBLICAL STUDIES PRESS, L.L.C. ALL RIGHTS RESERVED. SATELLITE IMAGERY
COPYRIGHT (c) RØHR PRODUCTIONS LTD. AND CENTRE NATIONAL D'ÉTUDES SPATIALES.
PHOTOGRAPHS COPYRIGHT (c) RØHR PRODUCTIONS LTD.

**The CHINESE STANDARD BIBLE© Simplified and Traditional texts**: The CHINESE
STANDARD BIBLE© Simplified and Traditional texts and audio versions of the
same, Copyright © 2005, 2008, 2011 by Global Bible Initiative are licensed
under the Creative Commons Attribution-Non Commercial-No Derivatives 4.0
International License. To view a copy of this license, visit
[http://creativecommons.org/licenses/by-nc-nd/4.0/](http://creativecommons.org/licenses/by-nc-nd/4.0/)
or send a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042,
USA. Permissions beyond the scope of this license may be available and may be
requested by contacting
[Permissions@GlobalBibleInitiative.org](mailto:Permissions@GlobalBibleInitiative.org).
Learn more at [https://www.globalbibleinitiative.org/](https://www.globalbibleinitiative.org/).
*Remarks:* The OpenGNT project confirmed with Ken Stephens, Director of
Publishing and Donor Engagement of Global Bible Initiative, that aligning the
text of CSB with a Greek text, without changing its wordings, is permitted.

**Chinese Equivalent Koine Grammar And Syntax (中文代表字原文新約聖經 · 基礎文法 及 經文結構分析)**:
Copyright 2005~2018 by BRSI (聖經研讀學會 Bible Research Study Institute).
Permission to all Christians for use, study or share. Source:
[http://www.ssjcbc.com/bibleresearch/bible_reaserch2.html](http://www.ssjcbc.com/bibleresearch/bible_reaserch2.html)

**Chinese translation by [Stephen Ku](https://github.com/stephen-ku) and
Eliran Wong**: RMAC's description; OpenText Linguistic Annotations.

**Korean translation by Kevin Kim**: RMAC's description.

**Mounce Concise Greek-English Dictionary**: Source:
[https://github.com/billmounce/dictionary](https://github.com/billmounce/dictionary).
Used with the following attribution: Mounce Concise Greek-English Dictionary,
Copyright 1993 All Rights Reserved, www.teknia.com/greek-dictionary.

**Spanish Literal Translation**: La traducción al español fue mapeada y
ajustada por E. Barrientos al texto del Proyecto OGNT del módulo para el
Programa E-Sword del Proyecto GALEED 2017 "Una traducción literal palabra por
palabra al español" auspiciado por Biblioteca Hispana, Última Revisión:
01 de febrero de 2017 que contiene una traducción literal del Texto Griego
Maestro NA27. [The translation into Spanish was mapped and adjusted by
E. Barrientos to the text of the OGNT Project of the module for the E-Sword
Program of the GALEED Project 2017 "A literal translation word for word into
Spanish" sponsored by Biblioteca Hispana, Last Revision: February 1 of 2017
that contains a literal translation of the Greek Text Master NA27.]

**Morphological Lexicon of the Greek New Testament**: Source:
[https://github.com/morphgnt/morphological-lexicon](https://github.com/morphgnt/morphological-lexicon).
It is used to process data for mapping purposes.

**The Copenhagen Alliance for Open Biblical Language Resources**:
[http://copenhagen-alliance.org](http://copenhagen-alliance.org). Advice
about licensing.
