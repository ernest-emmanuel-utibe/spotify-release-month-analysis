# Does Release Month Relate to Track Popularity on Spotify?

An end-to-end data analysis project: from a written question to a published dashboard.

**Live dashboard:** https://public.tableau.com/app/profile/emmanuel.ernest/viz/Spotify_17962046412210/Dashboard

**Author:** Ernest Emmanuel Utibe

## The 30-second summary

I tested whether the month a track is released relates to how popular it is on Spotify. My hypothesis was that November and December releases would do best. The data only partly agreed: December was above average, November was below it, and May and March led overall. Month differences were statistically significant, but this shows association, not cause.

## 1. Define the problem

- **Question:** Does the month a track is released relate to how popular it is on Spotify?
- **Who benefits:** A record label or independent artist deciding when to release music.
- **Type of analysis:** Descriptive, with a simple statistical test.
- **Hypothesis (written before analysing):** Tracks released in November and December will be more popular than tracks released in other months, because of holiday listening.

## 2. Find the data

- **Dataset:** `spotify_data_clean.csv`, 8,582 tracks with release date, track popularity (0 to 100), artist popularity and followers, genres and album details.
- **Source:** (https://www.kaggle.com/datasets/wardabilal/spotify-global-music-dataset-20092025?resource=download)
- **Not available:** stream counts. Track popularity is Spotify's score, based mostly on recent plays, so it measures current popularity, not first-month streams.

## 3. Clean and prepare

- Checked for duplicate tracks (none) and missing values (artist genres and 3 artist names).
- Split release dates into year, month number, month name and day.
- Flagged 667 tracks dated January 1, which looks like a placeholder date on older albums.
- Filtered to tracks released 2015 to 2024 (4,797 tracks) so very old and very new releases do not distort the result.

## 4. Analyse and visualise

- Compared average track popularity by release month.
- Tested whether month differences remain after adjusting for release year and artist popularity.
- Built a Tableau Public dashboard with average popularity by month, tracks per month and artist popularity vs. track popularity.

## 5. Findings

| Month | Avg. popularity |
|-------|-----------------|
| Jan | 48.3 |
| Feb | 47.3 |
| Mar | 55.3 |
| Apr | 52.4 |
| May | 57.2 |
| Jun | 52.1 |
| Jul | 51.0 |
| Aug | 53.6 |
| Sep | 54.1 |
| Oct | 52.7 |
| Nov | 49.3 |
| Dec | 54.2 |

- Month differences are statistically significant (p < 0.001), including after adjusting for release year and artist popularity.
- November and December combined average 51.2 against 52.7 for other months. This gap is not significant (p about 0.09), so my hypothesis was only partly supported.

## 6. Limitations

- Popularity reflects listening today, not the first 30 days after release.
- The sample is mostly well-known artists, so results may not apply to unknown artists.
- Placeholder January 1 dates probably lower January's average.
- Tracks on the same album share a release date, so observations are not fully independent.
- Association is not causation.

## 7. What I would do next

- Get real first-month stream counts, for example through the Spotify API.
- Compare genres separately.
- Repeat the analysis in SQL or Python to check the Tableau results.

## Files

- `data/spotify_data_clean.csv`: original data
- `data/spotify_prepared_for_tableau.csv`: cleaned data used in Tableau
- `images/dashboard.png`: screenshot of the dashboard
- `README.md`: this write-up

## Tools

Tableau Public, Excel or Google Sheets for checking data, and Python (pandas) for the statistical tests.
