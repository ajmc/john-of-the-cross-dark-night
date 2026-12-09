# St. John of the Cross, The Dark Night of the Soul (Lewis–Zimmerman translation)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762087.svg)](https://doi.org/10.5281/zenodo.24762087)

St. John of the Cross's *The Dark Night of the Soul* (c. 1585), his poem and commentary on the purification of the soul, in David Lewis's translation as revised by Benedict Zimmerman.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 47,385 words.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, breaks words across lines, and is not divided into the book's own parts. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with other editions and translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** The free texts online (CCEL and others) are mostly E. Allison Peers's later translation. No corrected text of the Lewis–Zimmerman translation was found.

## Source

- **Edition:** Translated by David Lewis, revised by Benedict Zimmerman, O.C.D. (London: Thomas Baker, 1916; 1924 printing). In the public domain.
- **Scans** on the Internet Archive:
  - https://archive.org/details/darknightofsoul01john
  - https://archive.org/details/bwb_Y0-BYN-878

## Files

| File | What |
|---|---|
| `book.json` | `title`, `author`, `written`, `edition` and `chapters`, each with `part`, `title`, `subtitle` and `paragraphs` |
| `book.txt` | The same, as plain text |

## Method

The OCR of every scan was compared word by word by a script. Where the scans disagree, the reading most of them give is kept, or, with two scans, the one that is a real word. Most OCR errors are random, so two scans rarely misread the same word in the same way, and comparing them removes most errors. Running heads, page numbers and words broken across lines were then removed, and the typeface's usual misreadings repaired.

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `bwb_Y0-BYN-878` | 5.01% |
| The Internet Archive's OCR of scan `darknightofsoul01john` | 5.35% |
| **This text** | **2.33%** |

This is a rough upper bound on the errors: it also counts British spellings, old words, Latin and names. The scans' OCR also includes front matter and indexes.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain.** The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- The Spanish of the stanzas is kept as printed, which counts against the measure below.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762087](https://doi.org/10.5281/zenodo.24762087), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762088](https://doi.org/10.5281/zenodo.24762088)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
