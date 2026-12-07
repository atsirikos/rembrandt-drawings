# What do curators write about Rembrandt's drawings?

A small corpus of short museum descriptions of drawings by Rembrandt van Rijn,
scraped from the Rijksmuseum's online collection, with an annotation task on the
main focus of each description.

> **TODO before submitting:** replace every `[...]` below and delete this note.

## Files

| File | Contents |
|---|---|
| `pilot.csv` | 20 descriptions copied by hand, with `label_1` (me) and `label_2` (classmate), labelled with guidelines v1 |
| `urls.txt` | URLs of the ~50 drawings for the main corpus (collected by hand, no pilot URLs) |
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
are disallowed, I collected the object URLs by hand instead of scraping the search page.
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

I scraped the English object pages of [N] drawings by Rembrandt from the Rijksmuseum's
catalogue of Rembrandt drawings (the collection search filtered on that catalogue). I collected
the URLs by hand and stored them in `urls.txt`. The notebook waits 1.5 seconds between requests
and keeps only the short description under the title of each page.

The description sits in a `<p class="preferred-description">` tag in the page source, so no
cleaning of menus was needed beyond collapsing spaces.

Problems I found while collecting the pilot, and what I did about them:

- **Empty descriptions.** Only drawings by Rembrandt himself have a description. Drawings
  catalogued as "school of", "manner of", "follower of" or "attributed to" another artist have an
  empty description, and so do some versos (backs of sheets), such as RP-T-1930-54(V). I left
  these out of `urls.txt`.
- **Shared descriptions.** Some descriptions cover two drawings shown together in the gallery, so
  two pages have exactly the same text (e.g. RP-T-1930-37 and RP-T-1930-40). I kept only one page
  of each pair.
- **Dutch text.** At least one English page has a Dutch description (RP-T-1964-127(V)).
- **References to the gallery.** Some texts refer to the museum room ("the nearby print",
  "hanging elsewhere in this gallery"), which makes less sense outside the museum.
- **Corpus size.** The assignment asks for about 50 texts, but this source cannot provide that
  many. The online catalogue describes only about 58 sheets. Only drawings by Rembrandt himself
  have a description: sheets catalogued as "school of", "attributed to" or "follower of" have an
  empty description field. Some descriptions are shared by two drawings, so I kept only one of
  each pair. After removing the 20 pilot drawings and the 3 guideline examples, [N] usable texts
  remained for `data.csv`. I discussed this with the course instructor, who agreed that I could
  continue with the smaller corpus and explain it here.

[Add anything else you notice in the scrape.ipynb output.]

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

[Classmate] and I each labelled the 20 texts in `pilot.csv` with `guidelines_v1.md`, without
discussing them.

- Agreement: [x] of 20 texts ([x]%), Cohen's kappa = [x] ([slight / fair / moderate / substantial]).
- Label use: [e.g. I used SUBJECT 9 times, my classmate 12 times].
- Main disagreements (see the confusion matrix in `analysis.ipynb`): [e.g. most disagreements
  were between SUBJECT and CONTEXT for descriptions that name the sitter, such as pilot_7].
- What this says about the guidelines: [e.g. the SUBJECT / MAKING border was clear, but the
  guidelines did not say whether naming the person shown counts as SUBJECT or CONTEXT].
- Changes in `guidelines_v2.md`: [list them].

## The main round

I labelled 20 texts from `data.csv` with `guidelines_v2.md` (`main.csv`).
[Were the revised guidelines easier to apply? Give one example, with its id, where the new rule
helped, or where it was still hard to choose.]

## Classmate and AI use

Pilot annotator: [name].

AI use: I used Claude (Anthropic) to draft the scraping and analysis notebooks, the first version
of the guidelines and this README, and to collect the 20 pilot texts from the object pages through
my browser (one page every 1.5 seconds). I checked the texts against the website, labelled all
texts myself, and [describe what you changed or rewrote].
