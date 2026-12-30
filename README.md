# Video Game Industry Analytics (BigQuery SQL & Looker Studio)

An end-to-end data analytics project analyzing global sales of **11,562 video games** (**8,920.3M copies sold** total) to identify regional market trends, publisher performance, and the impact of critic scores.

## Tech Stack
- **Database:** Google BigQuery (Standard SQL)
- **Visualization:** Looker Studio
- **Dataset:** Video Game Sales with Ratings (Kaggle)

## Interactive Dashboard
- **Live Report:** [Open Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/f0d35c4f-380a-41dd-b718-b938267ff2e7)

## Data Notes
- Sales columns (`NA_Sales`, `JP_Sales`, `Global_Sales`) represent **millions of copies sold** (unit sales, not revenue in USD).
- Each row in the dataset represents a game **release on a specific platform**, so Task 3 identifies each top publisher's best-selling **single-platform release**.
- Games with missing `Critic_Score` values were excluded when calculating score-tier averages (Task 2).

## Tasks & SQL Queries

### Task 1: Regional Preferences (NA vs. JP)
**Logic:** Used CTEs and `ROW_NUMBER()` to rank and compare the top 3 genres in North America vs. Japan.

```sql
WITH na_genres AS (
    SELECT
        genre,
        ROUND(SUM(NA_Sales), 2) AS na_sales,
        ROW_NUMBER() OVER (ORDER BY SUM(NA_Sales) DESC) AS genre_rank
    FROM `united-catfish-467316-u5.portfolio_games.video_games`
    GROUP BY genre
),
jp_genres AS (
    SELECT
        genre,
        ROUND(SUM(JP_Sales), 2) AS jp_sales,
        ROW_NUMBER() OVER (ORDER BY SUM(JP_Sales) DESC) AS genre_rank
    FROM `united-catfish-467316-u5.portfolio_games.video_games`
    GROUP BY genre
)
SELECT
    na.genre_rank AS rank_place,
    na.genre AS na_top_genre,
    na.na_sales,
    jp.genre AS jp_top_genre,
    jp.jp_sales
FROM na_genres AS na
JOIN jp_genres AS jp
    ON na.genre_rank = jp.genre_rank
WHERE na.genre_rank <= 3
ORDER BY rank_place;
```

### Task 2: Impact of Critic Scores
**Logic:** Segmented games into rating tiers (`Hit`: 90–100, `Mid-Tier`: 70–89, `Low-Rated`: <70) using `CASE WHEN` and calculated sample size and average global copies sold.

```sql
SELECT
    CASE
        WHEN Critic_Score >= 90 THEN 'Hit'
        WHEN Critic_Score >= 70 THEN 'Mid-Tier'
        ELSE 'Low-Rated'
    END AS score_tier,
    COUNT(*) AS games_count,
    ROUND(AVG(Global_Sales), 2) AS avg_global_sales
FROM `united-catfish-467316-u5.portfolio_games.video_games`
WHERE Critic_Score IS NOT NULL
GROUP BY score_tier
ORDER BY avg_global_sales DESC;
```

### Task 3: Top Publishers & Bestselling Releases
**Logic:** Used `ROW_NUMBER()` with `PARTITION BY` to extract the #1 best-selling single-platform release for each of the top 10 publishers.

```sql
WITH top_publishers AS (
    SELECT
        Publisher,
        ROUND(SUM(Global_Sales), 2) AS total_global_sales
    FROM `united-catfish-467316-u5.portfolio_games.video_games`
    GROUP BY Publisher
    ORDER BY total_global_sales DESC
    LIMIT 10
),
ranked_releases AS (
    SELECT
        Publisher,
        Name,
        ROUND(Global_Sales, 2) AS release_global_sales,
        ROW_NUMBER() OVER (PARTITION BY Publisher ORDER BY Global_Sales DESC) AS game_rank
    FROM `united-catfish-467316-u5.portfolio_games.video_games`
)
SELECT
    tp.Publisher,
    tp.total_global_sales,
    rr.Name AS top_single_platform_release,
    rr.release_global_sales
FROM top_publishers AS tp
JOIN ranked_releases AS rr
    ON tp.Publisher = rr.Publisher
WHERE rr.game_rank = 1
ORDER BY tp.total_global_sales DESC;
```

## Key Insights
- **NA vs. JP Market Divergence:** Action (879M copies) and Sports (684M) lead North American sales, whereas Role-Playing (RPG) dominates Japan with 355M copies — more than double its second-place genre.
- **Critic Scores Impact:** "Hit" games (90–100 score) average 2.83M copies sold globally — 3.3x higher than "Mid-Tier" games (0.86M) and nearly 9x higher than "Low-Rated" titles.
- **Publisher Market Concentration:** Nintendo leads total sales with 1.79B copies (top release: *Wii Sports*), followed by Electronic Arts (1.12B, *FIFA 16*) and Activision (731M, *Call of Duty: Modern Warfare 3*).

## Takeaways
- **Regional strategy:** Genre demand differs sharply between Western and Japanese markets, making localization and region-specific marketing essential.
- **Quality over volume:** High critic scores strongly correlate with higher average sales per release (though outliers like bundled hits such as *Wii Sports* in the Mid-Tier can lift category averages).



