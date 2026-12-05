# SPOTIFY-DATA-EXPLORATION
An Excel project that cleans a public dataset of Spotify tracks and uses pivot tables and charts to compare song popularity across genres, energy and danceability.

I built it to practise the two things every analysis depends on: getting the data clean first, then summarising it so the patterns are easy to see.

## Questions

1. Which genres are the most popular on average, and which are the least?
2. Do high-energy songs tend to be more popular than low-energy ones?
3. How do energy and danceability vary from genre to genre?

## Dataset

- **Source:** [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) on Kaggle
- **Size:** [X] rows before cleaning
- **Columns used:**

| Column | Meaning |
| --- | --- |
| `track_id` | Spotify's unique ID for each song |
| `artists` | The artist or artists on the track |
| `track_name` | The song title |
| `popularity` | A score from 0 to 100, based on how often and how recently the song has been played |
| `danceability` | How suitable the song is for dancing, from 0 to 1 |
| `energy` | How intense and active the song feels, from 0 to 1 |
| `track_genre` | The genre the song was collected under |

The raw dataset isn't included in this repository. Download it from the Kaggle link above.

## Tools

Microsoft Excel: tables, Remove Duplicates, filters, PivotTables, PivotCharts, conditional formatting, and the `IF` and `CORREL` functions.

## Process

### 1. Preparation

- Saved the CSV as an Excel workbook and worked only in the `.xlsx` copy.
- Deleted the unnamed index column. Because it numbered every row, it made each row look unique and would have stopped Remove Duplicates from finding real duplicates.
- Converted the data to an Excel table and froze the header row.

### 2. Cleaning

| Step | Rule | Rows removed |
| --- | --- | --- |
| Blank rows | Deleted rows missing `track_name` or `artists` | [X] |
| Exact duplicates | Removed rows with the same `track_id` **and** `track_genre` | [X] |
| One row per song | On the Songs sheet only, removed repeats of `track_id` | [X] |

**Why two sheets?** Many songs are listed under more than one genre, for example a track tagged as both pop and dance. That isn't an error: the song really belongs to both. So I kept two versions of the data:

- **Genres:** one row per song per genre, used to compare genres fairly.
- **Songs:** one row per song, used for song-level questions such as energy, so that no song is counted twice.

If I had removed duplicates on `track_id` alone, I would have deleted real genre information and skewed the genre comparison.

**Songs with 0 popularity:** [X] songs have a popularity score of 0. I kept them, because they are real songs that simply aren't being streamed, and removing them would make every genre look more popular than it is.

### 3. Analysis

**Pivot 1: popularity by genre** (from the Genres sheet)

- Average popularity for each genre, to 1 decimal place, sorted from highest to lowest.
- A count of songs for each genre alongside it, because a genre with very few songs can have a misleading average.
- A bar chart of the top 10 genres.
- Average energy and danceability added to the same pivot, with colour scales so high and low values stand out.

**Pivot 2: popularity by energy level** (from the Songs sheet)

- A new `energy_level` column grouping each song into simple, even bands:

  ```excel
  =IF([@energy]>=0.7,"High",IF([@energy]>=0.4,"Medium","Low"))
  ```

- Average popularity and song count for each band, shown as a column chart.
- A correlation check between energy and popularity:

  ```excel
  =CORREL(Songs[energy],Songs[popularity])
  ```

## Findings

1. **Cleaning:** I started with [X] rows, removed [X] blank rows and [X] duplicates, and found [X] extra genre listings for songs that belong to more than one genre.
2. **Most popular genres:** [Genre] ([X]), [Genre] ([X]) and [Genre] ([X]) had the highest average popularity. [Genre] had the lowest, at [X].
3. **Energy and popularity:** high-energy songs averaged [X] popularity, compared with [X] for low-energy songs. The correlation between energy and popularity was [X], so energy on its own [barely / moderately / strongly] predicts popularity.
4. **Something unexpected:** [for example, how many songs had 0 popularity, or a genre that is high-energy but not popular].

## Limitations

- Popularity is a snapshot from when the data was collected, so it doesn't show how songs perform over time.
- Each genre was sampled separately, so the dataset shows how genres compare with each other, not what's most popular on Spotify overall.
- The energy bands use simple, even cut-offs rather than statistically derived ones.

## What I'd do next

- Check data quality with `COUNTIF` or a pivot table before deleting anything, and log each cleaning step as I go.
- Redo the duplicate check in SQL with `GROUP BY` and `HAVING`.
- Build an interactive version of the charts in Power BI.

## Repository contents

| File | Description |
| --- | --- |
| `Spotify Project.xlsx` | Workbook with the Summary, Genres, Songs and pivot sheets |
| `README.md` | This file |
| `images/` | Screenshots of the charts (optional) |
