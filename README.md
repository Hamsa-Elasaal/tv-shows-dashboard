# TV Shows Dashboard

A two-page Power BI report on the IMDb Top 250 TV list, rebuilt as a single interactive HTML page: ratings, vote counts, episode counts, decades, series type and age classification.

**Live version:** https://hamsa-elasaal.github.io/tv-shows-dashboard/

## The question

Everyone has an opinion about the best shows ever made. I wanted to see what a ranking actually shows: which shows sit at the top, how the list spreads across decades, whether the "greatest" shows are long-running epics or tight mini-series, and how age classifications line up with ratings.

I watch a lot of TV and I have rated what I watch on Letterboxd for years. I started with English-language films and TV, then anime (*Attack on Titan*, *Death Note*, *Monster*, *One Piece*), then K-dramas including *Mouse*. At some point I decided to point a dashboard at the thing I already spend my evenings on.

## Two versions of one project

**The original is a Power BI report**, with two pages:

- *General Trends & Popularity*: the ranking, the headline figures, and how the list is distributed across decades, status and type.
- *Deep Dive into Episodes & Viewers*: episode counts and audience figures, with filters for classification.

It carries a set of DAX measures, including one that returns the most common classification and one that names the show with the most episodes in a single line of text.

**`index.html` is an HTML adaptation.** Same figures, same questions, rebuilt as one page so the filters can be tried without Power BI installed. It is not a Power BI Service share and not a screenshot: the charts and the counters are recalculated in the browser from the same table, so a filter moves every number on the page at once.

The design is black and yellow, because a dashboard about TV should look like a film poster, not a spreadsheet.

## What the data showed

- **The average is dragged upward by one very long show.** A single outlier pulls the mean episode count far above what a typical show looks like, so the median is the fairer number to quote. The page shows medians for that reason.
- **What looked like viewer figures are counts of user ratings.** They measure engagement, not eyeballs. Calling them viewers would overstate what the chart knows, so they are labelled votes here.
- **A percentage is only meaningful next to its denominator.** When a split adds up to less than the whole, the labels need checking before the number goes in a headline.
- **A top-N chart is a snapshot, not a law of nature.** The list changes, so this is a picture of one moment rather than a permanent ranking.

## How to read the figures

- **Votes, not viewers.** The source column is a count of user ratings. Nothing in this data knows how many people watched a show.
- **The vote counts are rounded.** Every one of the 250 values is a whole thousand, so they are magnitudes, not exact counts.
- **250 rows, 245 titles.** Five names appear twice as different shows: *The Office* (UK 2001, US 2005), *Twin Peaks* (1990 and 2017), *Battlestar Galactica* (2003 mini-series and 2004 series), *Dragon Ball* (1986 and 1995) and *Dragon Ball Z* (1989 and 1996). Counting rows and counting titles give different answers, and the page shows both.
- **43 shows are still running,** so they have no end year rather than an end year of zero.

## Data

One table, 250 rows and 12 fields: rank, show, type (series or mini-series), rating, start year, end year, status (Ended, Ongoing, Single-Year), age classification, vote count, decade, episode count and run length in years. The same table is embedded in `index.html` so the filters work offline.

## Source

Figures come from the IMDb Top 250 TV list. IMDb is the original source of the ratings, vote counts and classifications.

## Tools

Power BI Desktop for the original report, including the DAX measures; HTML, CSS and vanilla JavaScript for the adaptation, which draws its own charts and makes no external requests.

## Run it locally

Download `index.html` and open it in a browser. No build step, no dependencies, no network. Filters can also be set from the address bar, for example `index.html?decade=2010s&type=TV%20Mini%20Series`.

## What is not in this repository

The Power BI file and the report screenshots stay private, so the repository holds the adaptation, the write-up and the method rather than the report itself. No IMDb logo or branding is used.

## What I would add next

- The same analysis over time, instead of one snapshot, to see what moves in and out of the list.
- A cleaner set of measures. The report has more than one measure doing a similar job, and it deserves tidying.
