# Prisoner exchanges and military families in Russian-language headlines

Exploratory, one-week project (GDELT, 5 November to 4 December 2026). It combines computational text analysis with a small manual coding exercise.

> **Status:** descriptive and exploratory. It covers headlines only, one month, and one coder. Nothing here is a general claim about Russian media.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/be-scott8923/Prisoner-exchanges-and-military-families-in-Russian-language-headlines-pilot-study/blob/main/soldier_exchanges_headlines_pilot_study.ipynb)

## Quick start

1. Click the badge (or clone the repository and open the notebook in Jupyter).
2. When the notebook is opened on its own in Colab, its first cell fetches the repository files (including `data/`) by itself.
3. Run all cells. No Google Cloud account is needed: without `raw/` the notebook works from the derived files in `data/` and checks that it reproduces the published counts.

## Research question

How do Russian-language news headlines frame prisoner exchanges and military families? Who occupies the media space around exchanges, and do the two topics appear together?

## Data

- **Source:** GDELT Global Knowledge Graph v2 (`gdelt-bq.gdeltv2.gkg_partitioned`, BigQuery), partitions 2026-11-05 to 2026-12-04.
- **Selection:** documents whose source language is Russian (`TranslationInfo LIKE '%srclc:rus%'`).
- **Fields used:** date, source domain, URL, page title (parsed from `Extras`, HTML entities decoded), and the first value of `V2Tone`.
- **Size:** 400,816 rows retrieved, 399,278 with a title (1,538 rows without a title were dropped). About 14-18k titles per weekday and about 8k on Sundays.
- **Cost:** about 5.7 GB scanned in total.
- **Terms:** GDELT is open data; check its terms of use before reuse. This repository contains only derived files (headline, source domain, URL, date), no article text.
- **What it is not:** GDELT provides no article text. Tone is computed by GDELT on an automatic English translation, so it is not used in the analysis below.

## Method

1. **Retrieval.** One BigQuery query (Part A of the notebook) with a dry run and a byte cap. Titles are stored as HTML entities in the table, so regex filtering is done in pandas after decoding, not in SQL.
2. **Group filters (frozen before the analysis).**
   - `exchange`: "обмен" within 40 characters of "пленн", in either order.
   - `families`: seven regex patterns combining kinship terms (mothers, wives, relatives, families, "close ones") with a military or prisoner context, plus "пропавшие без вести" with a military context. Patterns are in the notebook configuration cell.
3. **Quantitative layer.** Daily share of titles per group (to control for weekday and weekend volume), top source domains, and most frequent lemmas (`pymorphy3`, nouns, adjectives and verbs only, document frequency on de-duplicated titles, filter terms excluded because they are circular).
4. **Manual coding of the 53 `families` titles**, one coder, stored in `data/families_coded_v2.csv` (codebook below).
5. **Sensitivity check (exploratory, run separately from the pipeline).** A wider search for kinship terms (female and male: mother, wife, relatives, father, husband, son, brother) within 80 characters of "плен", read by hand. This cell is in the notebook but needs the full monthly CSV, so it does not run from the derived files alone.

### Codebook for the manual coding

- `subject`: `ru_family` (Russian military families), `ukraine` (Ukrainian military losses or Ukrainian families), `foreign`, `other`.
- `frame`:

| Frame | Definition |
|---|---|
| `assistance` | A state or institutional actor gives goods, money or help to the family |
| `support` | The family helps the front, or receives moral or psychological support |
| `fraud` | Scams and crimes involving family members, as victims or suspects |
| `memorial` | Commemoration of the dead |
| `missing` | Search for, or claims about, missing persons |
| `advocacy` | Relatives or family organisations speak or act publicly to demand something |
| `other` | Anything else |

If a title fits two frames, the main topic of the title decides. Intra-coder consistency: not yet measured. A blind recode of 15 randomly sampled titles (seed 42) is planned, and the notebook contains the cells to run it.

## Findings

All statements are descriptive, for this corpus and this month.

- **Exchange coverage is event-driven.** Three peaks (11 Nov, 26 Nov, 2 Dec), the highest at about 0.55% of all daily titles (77 titles). Headlines sampled at the peaks report announcements, preparation of lists and mutual accusations by officials. Figure 1.
- **The vocabulary is diplomatic and official.** After excluding filter terms, the most frequent lemmas include Ukraine, Russia, negotiations, Abu Dhabi, names of negotiators and officials, and "large-scale" and "major" (about 14% and 13% of unique titles). Figure 3.
- **Families are almost absent from exchange headlines.** None of the 53 family titles is also an exchange title. The wider sensitivity check found one exchange headline that mentions families, as recipients of the returns, not as speakers.
- **When military families appear, the frames are mostly fraud and assistance.** Of the 35 titles about Russian families, 16 are fraud, 12 assistance, 3 support, and 1 each missing, advocacy, memorial and other (the remaining 18 of the 53 are Ukrainian, foreign or other; see Figure 4). The recurrent lemmas besides the filter terms are "killed" (about a third of the unique titles), "fraudster" and amounts of money. Below the fourth rank every lemma occurs in only 3 titles, so those are not interpreted. The families that appear are mostly bereaved families, not families of prisoners or missing soldiers.
- **The "missing persons" frame is mostly about Ukraine** (11 of 12 titles), reported by Russian outlets as a claim about the Ukrainian military command, not as the voice of families.
- **Organised family voices are rare.** Three `advocacy` titles: one Russian, one Ukrainian, one foreign. The Ukrainian one (relatives of prisoners sending funeral wreaths to commanders) comes from a single spokesperson quoted by a Russian state news agency and I could not verify it independently.
- **Gender.** The relatives who appear as actors are mothers and wives. This is partly an effect of my search terms; a check with male kin terms found no male relative acting as a relative of a prisoner. With a handful of titles this is an observation about vocabulary, not a result about gender.

### Figures

![Daily share of titles](figures/fig1_daily_shares.png)
![Top source domains](figures/fig2_domains.png)
![Most frequent lemmas](figures/fig3_lemmas.png)
![Manually coded frames](figures/fig4_frames.png)

## Limitations

- **Headlines are not texts.** A topic can be covered in the body of an article without appearing in the title.
- **One month, 3 peaks.** Not enough to separate events from trends.
- **Filters are lexical.** They miss paraphrases (for example families mentioned without kinship words) and they catch false positives: the stem "сво" has no word boundary, and one additional false positive was found on a symmetric variant of one pattern (a foreign institutional event). Precision is checked only by reading samples.
- **Search terms shape the finding on gender** (mothers and wives are in the patterns, fathers and husbands are not).
- **One coder, 53 titles.** No reliability check is reported yet. The planned recode of 15 titles would give a rough consistency figure, not a reliability coefficient.
- **Duplicates.** The same story is reproduced by several outlets: 329 unique titles among 350 on exchanges, 52 unique among 53 on families.
- **Mixed origins.** The corpus includes Ukrainian outlets publishing in Russian (for example two of the top ten domains on exchanges) and aggregators (for example `news.mail.ru`, which republishes agency content). I did not code outlet origin, so statements about "Russian media" are not warranted.
- **Lemmatisation errors.** `pymorphy3` misreads some proper names (for example one official's surname lemmatised as "sand"). One manual correction is applied in the figures and listed in the code.
- **Coverage.** GDELT indexes a subset of outlets and counts depend on indexing and publishing volume.
- **No social media data** in this phase.

## Ethics

Only public headlines and source domains are used. No personal data are collected or published, and headlines naming private individuals are not reproduced in this repository. Officials appear only as they do in published headlines. For any extension to social media: public channels only, aggregate analysis, no identification of individuals, and a documented data-management plan.

## Reproducibility

The notebook has two modes, chosen automatically.

**Without BigQuery (derived mode).** Clone the repository and run `soldier_exchanges_headlines_pilot_study.ipynb` top to bottom. It reads `data/daily_totals.csv`, `data/titles_flagged.csv` and `data/families_coded_v2.csv`. The `assert` cells check that the frozen filters still return 350 `exchange` titles, 53 `families` titles and 399,278 titles in total. Counts, domains, lemmas, frames and the four figures are reproduced. The wider sensitivity check is skipped.

**From scratch (raw mode).**
1. Create a Google Cloud project and set `PROJECT_ID` in the notebook (do not commit it).
2. Set `DOWNLOAD_FROM_BQ = True` for the first run. The dry run reports the scan (about 5.7 GB) and the cap is set in `run_query`. The result is saved to `raw/`, which is git-ignored.
3. Run the rest of the notebook. The derived files in `data/` are rewritten.

The full monthly CSV (about 400,000 headlines) is not in the repository: it is a bulk copy of third-party headlines. It can be regenerated, because the source is a public BigQuery table and the query is in Part A. A Google account is needed; the query scans about 5.7 GB, which should fall within BigQuery's monthly free query allowance (check the current terms). If GDELT has reprocessed the data and the counts differ slightly, the `assert` cells stop the run and name the count that changed.

## Repository structure

```
├── README.md
├── requirements.txt
├── .gitignore
├── soldier_exchanges_headlines_pilot_study.ipynb
├── data/       # derived files only: daily_totals, titles_flagged, families_coded_v2
├── figures/    # fig1_daily_shares, fig2_domains, fig3_lemmas, fig4_frames
└── raw/        # full monthly CSV, created locally, not committed
```

## Possible extensions

- A gender-focused subcase: exchanges involving women prisoners, same pipeline with a changed filter.
- Outlet origin (Russian state, Russian independent, Ukrainian) as a coded variable.
- Full texts of a sample of articles to check the headline-level findings.
- Sentiment or emotion on titles with a Russian model, validated against manual coding.
- A longer window (GDELT in BigQuery goes back years) to separate events from trends.Prisoner exchanges and military families in Russian-language headlines
Exploratory, one-week project (GDELT, 5 November to 4 December 2026). It combines computational text analysis with a small manual coding exercise.
> **Status:** descriptive and exploratory. It covers headlines only, one month, and one coder. Nothing here is a general claim about Russian media.
![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)
Quick start
Click the badge (or clone the repository and open the notebook in Jupyter).
When the notebook is opened on its own in Colab, its first cell fetches the repository files (including `data/`) by itself.
Run all cells. No Google Cloud account is needed: without `raw/` the notebook works from the derived files in `data/` and checks that it reproduces the published counts.
Research question
How do Russian-language news headlines frame prisoner exchanges and military families? Who occupies the media space around exchanges, and do the two topics appear together?
Data
Source: GDELT Global Knowledge Graph v2 (`gdelt-bq.gdeltv2.gkg_partitioned`, BigQuery), partitions 2026-11-05 to 2026-12-04.
Selection: documents whose source language is Russian (`TranslationInfo LIKE '%srclc:rus%'`).
Fields used: date, source domain, URL, page title (parsed from `Extras`, HTML entities decoded), and the first value of `V2Tone`.
Size: 400,816 rows retrieved, 399,278 with a title (1,538 rows without a title were dropped). About 14-18k titles per weekday and about 8k on Sundays.
Cost: about 5.7 GB scanned in total.
Terms: GDELT is open data; check its terms of use before reuse. This repository contains only derived files (headline, source domain, URL, date), no article text.
What it is not: GDELT provides no article text. Tone is computed by GDELT on an automatic English translation, so it is not used in the analysis below.
Method
Retrieval. One BigQuery query (Part A of the notebook) with a dry run and a byte cap. Titles are stored as HTML entities in the table, so regex filtering is done in pandas after decoding, not in SQL.
Group filters (frozen before the analysis).
`exchange`: "обмен" within 40 characters of "пленн", in either order.
`families`: seven regex patterns combining kinship terms (mothers, wives, relatives, families, "close ones") with a military or prisoner context, plus "пропавшие без вести" with a military context. Patterns are in the notebook configuration cell.
Quantitative layer. Daily share of titles per group (to control for weekday and weekend volume), top source domains, and most frequent lemmas (`pymorphy3`, nouns, adjectives and verbs only, document frequency on de-duplicated titles, filter terms excluded because they are circular).
Manual coding of the 53 `families` titles, one coder, stored in `data/families_coded_v2.csv` (codebook below).
Sensitivity check (exploratory, run separately from the pipeline). A wider search for kinship terms (female and male: mother, wife, relatives, father, husband, son, brother) within 80 characters of "плен", read by hand. This cell is in the notebook but needs the full monthly CSV, so it does not run from the derived files alone.
Codebook for the manual coding
`subject`: `ru_family` (Russian military families), `ukraine` (Ukrainian military losses or Ukrainian families), `foreign`, `other`.
`frame`:
Frame	Definition
`assistance`	A state or institutional actor gives goods, money or help to the family
`support`	The family helps the front, or receives moral or psychological support
`fraud`	Scams and crimes involving family members, as victims or suspects
`memorial`	Commemoration of the dead
`missing`	Search for, or claims about, missing persons
`advocacy`	Relatives or family organisations speak or act publicly to demand something
`other`	Anything else
If a title fits two frames, the main topic of the title decides. Intra-coder consistency: not yet measured. A blind recode of 15 randomly sampled titles (seed 42) is planned, and the notebook contains the cells to run it.
Findings
All statements are descriptive, for this corpus and this month.
Exchange coverage is event-driven. Three peaks (11 Nov, 26 Nov, 2 Dec), the highest at about 0.55% of all daily titles (77 titles). Headlines sampled at the peaks report announcements, preparation of lists and mutual accusations by officials. Figure 1.
The vocabulary is diplomatic and official. After excluding filter terms, the most frequent lemmas include Ukraine, Russia, negotiations, Abu Dhabi, names of negotiators and officials, and "large-scale" and "major" (about 14% and 13% of unique titles). Figure 3.
Families are almost absent from exchange headlines. None of the 53 family titles is also an exchange title. The wider sensitivity check found one exchange headline that mentions families, as recipients of the returns, not as speakers.
When military families appear, the frames are mostly fraud and assistance. Of the 35 titles about Russian families, 16 are fraud, 12 assistance, 3 support, and 1 each missing, advocacy, memorial and other (the remaining 18 of the 53 are Ukrainian, foreign or other; see Figure 4). The recurrent lemmas besides the filter terms are "killed" (about a third of the unique titles), "fraudster" and amounts of money. Below the fourth rank every lemma occurs in only 3 titles, so those are not interpreted. The families that appear are mostly bereaved families, not families of prisoners or missing soldiers.
The "missing persons" frame is mostly about Ukraine (11 of 12 titles), reported by Russian outlets as a claim about the Ukrainian military command, not as the voice of families.
Organised family voices are rare. Three `advocacy` titles: one Russian, one Ukrainian, one foreign. The Ukrainian one (relatives of prisoners sending funeral wreaths to commanders) comes from a single spokesperson quoted by a Russian state news agency and I could not verify it independently.
Gender. The relatives who appear as actors are mothers and wives. This is partly an effect of my search terms; a check with male kin terms found no male relative acting as a relative of a prisoner. With a handful of titles this is an observation about vocabulary, not a result about gender.
Figures
![Daily share of titles](figures/fig1_daily_shares.png)
![Top source domains](figures/fig2_domains.png)
![Most frequent lemmas](figures/fig3_lemmas.png)
![Manually coded frames](figures/fig4_frames.png)
Limitations
Headlines are not texts. A topic can be covered in the body of an article without appearing in the title.
One month, 3 peaks. Not enough to separate events from trends.
Filters are lexical. They miss paraphrases (for example families mentioned without kinship words) and they catch false positives: the stem "сво" has no word boundary, and one additional false positive was found on a symmetric variant of one pattern (a foreign institutional event). Precision is checked only by reading samples.
Search terms shape the finding on gender (mothers and wives are in the patterns, fathers and husbands are not).
One coder, 53 titles. No reliability check is reported yet. The planned recode of 15 titles would give a rough consistency figure, not a reliability coefficient.
Duplicates. The same story is reproduced by several outlets: 329 unique titles among 350 on exchanges, 52 unique among 53 on families.
Mixed origins. The corpus includes Ukrainian outlets publishing in Russian (for example two of the top ten domains on exchanges) and aggregators (for example `news.mail.ru`, which republishes agency content). I did not code outlet origin, so statements about "Russian media" are not warranted.
Lemmatisation errors. `pymorphy3` misreads some proper names (for example one official's surname lemmatised as "sand"). One manual correction is applied in the figures and listed in the code.
Coverage. GDELT indexes a subset of outlets and counts depend on indexing and publishing volume.
No social media data in this phase.
Ethics
Only public headlines and source domains are used. No personal data are collected or published, and headlines naming private individuals are not reproduced in this repository. Officials appear only as they do in published headlines. For any extension to social media: public channels only, aggregate analysis, no identification of individuals, and a documented data-management plan.
Reproducibility
The notebook has two modes, chosen automatically.
Without BigQuery (derived mode). Clone the repository and run `soldier_exchanges_headlines_pilot_study.ipynb` top to bottom. It reads `data/daily_totals.csv`, `data/titles_flagged.csv` and `data/families_coded_v2.csv`. The `assert` cells check that the frozen filters still return 350 `exchange` titles, 53 `families` titles and 399,278 titles in total. Counts, domains, lemmas, frames and the four figures are reproduced. The wider sensitivity check is skipped.
From scratch (raw mode).
Create a Google Cloud project and set `PROJECT_ID` in the notebook (do not commit it).
Set `DOWNLOAD_FROM_BQ = True` for the first run. The dry run reports the scan (about 5.7 GB) and the cap is set in `run_query`. The result is saved to `raw/`, which is git-ignored.
Run the rest of the notebook. The derived files in `data/` are rewritten.
The full monthly CSV (about 400,000 headlines) is not in the repository: it is a bulk copy of third-party headlines. It can be regenerated, because the source is a public BigQuery table and the query is in Part A. A Google account is needed; the query scans about 5.7 GB, which should fall within BigQuery's monthly free query allowance (check the current terms). If GDELT has reprocessed the data and the counts differ slightly, the `assert` cells stop the run and name the count that changed.
Repository structure
```
├── README.md
├── requirements.txt
├── .gitignore
├── soldier_exchanges_headlines_pilot_study.ipynb
├── data/       # derived files only: daily_totals, titles_flagged, families_coded_v2
├── figures/    # fig1_daily_shares, fig2_domains, fig3_lemmas, fig4_frames
└── raw/        # full monthly CSV, created locally, not committed
```
Possible extensions
A gender-focused subcase: exchanges involving women prisoners, same pipeline with a changed filter.
Outlet origin (Russian state, Russian independent, Ukrainian) as a coded variable.
Full texts of a sample of articles to check the headline-level findings.
Sentiment or emotion on titles with a Russian model, validated against manual coding.
A longer window (GDELT in BigQuery goes back years) to separate events from trends.
