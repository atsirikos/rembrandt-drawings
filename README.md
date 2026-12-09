# What do curators write about Rembrandt's drawings?

A small corpus of short museum descriptions of drawings by Rembrandt van Rijn,
scraped from the Rijksmuseum's online collection, with an annotation task on the
main focus of each description.

## Files

| File | Contents |
|---|---|
| `pilot.csv` | 20 descriptions, with `label_1` (me) and `label_2` (classmate), labelled with guidelines v1 |
| `urls.txt` | URLs of the 27 drawings in the main corpus (no pilot URLs), with the excluded drawings and the reasons |
| `scrape.ipynb` | Downloads the pages in `urls.txt`, extracts the descriptions, saves `data.csv` |
| `data.csv` | Scraped corpus: `id`, `url`, `date_scraped`, `text` |
| `main.csv` | 20 rows from `data.csv`, labelled by me with guidelines v2 |
| `analysis.ipynb` | Label checks, label counts, percentage agreement, Cohen's kappa and confusion matrix for the pilot |
| `guidelines_v1.md`, `guidelines_v2.md` | Annotation guidelines before and after the pilot |

To reproduce: `pip install -r requirements.txt`, then run `scrape.ipynb` and `analysis.ipynb`.

## Permission

The texts come from the object pages of the Rijksmuseum collection
(`https://www.rijksmuseum.nl/en/collection/<object number>`).

**robots.txt** (`https://www.rijksmuseum.nl/robots.txt`, checked on 7 December 2026):

```
User-agent: *
Allow: /
Disallow: /nl/rijksstudio/mijn/nieuwsbrieven/*
Disallow: /en/rijksstudio/my/newsletters/*
Disallow: /nl/collectie/zoeken?*
Disallow: /en/collection/search?*
Disallow: /nl/inloggen
Disallow: /en/login
```

The rules for all programs (`User-agent: *`) allow the whole site and only disallow newsletter
pages, login pages and the collection search results. The object pages I scraped
(`/en/collection/RP-T-...`) are not covered by any `Disallow:` line. Because the search results
are disallowed, I did not use the search page to collect URLs. Instead I found the drawings
through the museum's open-data search service (`data.rijksmuseum.nl`), which the Rijksmuseum
offers for reuse of its collection data, and checked each object page.
`scrape.ipynb` also checks every URL with Python's `urllib.robotparser` before downloading it.

**Terms of use.** The website's "Terms and conditions" page refers to the Rijksmuseum's
Information and Data Policy for the reuse of collection data. That policy says that much of the
information and data on the collection website "can be freely used, including for commercial
purposes, without needing to request permission", and that such material is marked
"Public Domain" or CC0 under the copyright notice. On the object pages I used, the
"Copyright" field says **Public domain** (linked to the Creative Commons Public Domain Mark 1.0).
I found nothing in the terms that forbids automated access. The texts are therefore included
in the CSV files of this repository.

## Scraping

I scraped the English object pages of 27 drawings by Rembrandt in the Rijksmuseum. To find
them, I searched the museum's open-data service for drawings made by Rembrandt van Rijn
(64 results), looked up each object number, and kept the drawings with a usable English
description that were not already in the pilot or the guideline examples. The list, and every
excluded drawing with its reason, is in `urls.txt`. The notebook waits 1.5 seconds between
requests and keeps only the short description under the title of each page.

The description sits in a `<p class="preferred-description">` tag in the page source, so no
cleaning of menus was needed beyond collapsing spaces.

Problems I found, and what I did about them:

- **Empty descriptions.** Only drawings by Rembrandt himself have a description. Drawings
  catalogued as "school of", "manner of", "follower of" or "attributed to" another artist have an
  empty description, and so do some versos (backs of sheets), such as RP-T-1930-54(V). I left
  these out of `urls.txt`.
- **Shared descriptions.** Some descriptions cover two drawings shown together in the gallery, so
  two pages have exactly the same text (e.g. RP-T-1930-37 and RP-T-1930-40). I kept only one page
  of each pair.
- **Dutch text.** Three English pages have a Dutch description (RP-T-1961-76(V),
  RP-T-1964-127(V), RP-T-1930-10). I left them out, because the guidelines and labels are in
  English.
- **References to the gallery.** Some texts refer to the museum room ("the nearby print",
  "hanging elsewhere in this gallery"), which makes less sense outside the museum.
- **Corpus size.** The assignment asks for about 50 texts, but this source cannot provide that
  many. Of the 64 drawings by Rembrandt, 20 are in the pilot, 3 are guideline examples, 4 share
  their text with one of those, 7 have no description and 3 have a Dutch one. That leaves 27
  texts in `data.csv`. I discussed this with the course instructor, who agreed that I could
  continue with the smaller corpus and explain it here.

## The annotation task

Each description gets one label for its main focus:

- **SUBJECT**: what or who the drawing shows and what is happening;
- **MAKING**: how the drawing was made (materials, technique, style, condition);
- **CONTEXT**: how the drawing relates to things outside the sheet (purpose, other works,
  pupils, sitter's identity, attribution, history).

Why this is interesting: museum descriptions are short, so curators must choose what to tell
visitors about a drawing. Labelling the main focus shows how the Rijksmuseum frames Rembrandt's
drawings for a general audience: as pictures of 17th-century life, as evidence of his working
method, or as objects in art history. No existing tool labels this directly: it requires
reading each sentence and judging its role, which sentiment or named-entity tools cannot do.

## The pilot

Firat Belli and I each labelled the 20 texts in `pilot.csv` with `guidelines_v1.md`, without
discussing them.

- **Agreement:** 16 of 20 texts (80%), Cohen's kappa = 0.63. On the Landis and Koch scale this
  is "substantial" agreement, but with only 20 texts one changed label moves kappa noticeably,
  so I read it as a rough indication.
- **Label use:** both of us used SUBJECT most often (me 13 times, my classmate 12), then
  CONTEXT (4 each) and MAKING (me 3, my classmate 4). SUBJECT dominates because many
  descriptions start by describing the scene.
- **Main disagreements** (see the confusion matrix in `analysis.ipynb`): three of the four were
  between SUBJECT and CONTEXT, and one between CONTEXT and MAKING:
  - pilot_4 (the actor Ruyter as King Ahasuerus): I chose CONTEXT because the text starts with
    who the actor was; my classmate chose SUBJECT because it then describes his roles.
  - pilot_5 (nude model by a stove): I chose SUBJECT, my classmate CONTEXT. The text is mostly
    about life-drawing sessions in general, not only this drawing.
  - pilot_7 (view from the Blauwbrug): I chose SUBJECT, my classmate CONTEXT. The text mixes where
    Rembrandt stood, what the view shows, and who lived in the tollhouse.
  - pilot_3 (sheets cut by dealers): I chose CONTEXT, my classmate MAKING. The cutting is both
    something dealers did (context) and something visible on the sheet (making).
- **What this says about the guidelines:** the MAKING label was clear: we never confused
  MAKING with SUBJECT. The border between SUBJECT and CONTEXT was not: v1 did not say how to
  treat a real person shown in a role, general statements about the period, or the history of
  a place shown. My classmate also commented that many texts could have more than one label,
  because the descriptions mix the scene, the technique and the background.
- **Changes in `guidelines_v2.md`:** I kept one label per text, as the assignment requires,
  but made the choice of the main label explicit (label each sentence, then count). I added a
  table that assigns a label to each kind of sentence, including the four cases above, and a
  worked example of the tie rule. I did not change the labels in `pilot.csv`.

## The main round

I labelled 20 texts from `data.csv` with `guidelines_v2.md` (`main.csv`): 11 SUBJECT, 6 CONTEXT
and 3 MAKING. Labelling each sentence first and then counting made most choices quicker than in
the pilot, even though, as Firat had observed, most texts mix two or three labels. The rules
helped for main_2 (an actor in the role of Capitano): the text has two sentences about the role
and costume shown (SUBJECT) and two about Rembrandt's interest in theatre and the double meaning
of "tas" (CONTEXT), and the tie rule settled it as CONTEXT.

It was still hard to choose for the biblical scenes. In my first pass I labelled main_6, main_9
and main_12 as CONTEXT, because they retell a Bible story, and main_24 as SUBJECT, because it
starts by describing the sketches. When I checked each sentence against the table again, the
biblical texts mostly describe the moment shown (SUBJECT), and main_24 spends two of its three
sentences on a painting in Bucharest (CONTEXT), so I corrected these four labels. This shows that
the sentence table works when it is applied strictly, but that it is easy to fall back on a
first impression of the whole text. A version 3 should also say what to do with parts of a story
that happen outside the moment shown (for example "Ruth and Boaz would eventually marry" in
main_10). Without a second annotator in this round, I cannot measure whether v2 raised the
agreement.

## Classmate and AI use

Pilot annotator: Firat Belli.

AI use: I used Claude (Anthropic) to help draft the scraping and analysis notebooks, the
annotation guidelines and this README, and to find the drawing URLs through the Rijksmuseum's
open-data search. Claude gathered a first version of the 20 pilot texts from the object pages, and
I then checked every text against its page by hand. I chose the website, agreed on the annotation
task, labelled the pilot (`label_1`) and all texts in `main.csv` myself, and ran `scrape.ipynb`,
which scraped the texts in `data.csv`. Claude also computed a first check of the pilot agreement and
pointed out four main-round labels that did not follow the v2 sentence table; I rechecked those
texts and corrected the labels.
