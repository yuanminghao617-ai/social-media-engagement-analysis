# Social Media Content Performance & Audience Engagement Analysis
> Portfolio Project for **HKBU MSc in AI and Digital Media**
> Author:YuanMingHao- BCDA undergraduate, HKBU
> Last Updated: 2026-12-22

## Project Overview
This exploratory data analysis project investigates social media reach and audience engagement across six mainstream social platforms. By analysing a dataset of 5000 social media posts, I explore how platform choice, content format, creator tier, posting time, text sentiment and hashtag quantity influence audience interaction metrics including likes, comments, shares and saves.

## Dataset
- File: `social_media_engagement_dataset.csv`
- Scale: 5,000 posts × 20 feature fields
- Platforms covered: Instagram, TikTok, YouTube, Facebook, Twitter, LinkedIn
- Variables: Platform, Content_Type, Category, Likes, Comments, Shares, Views, Saves, Follower_Count, Hour_of_Day, Day_of_Week, Hashtag_Count, Content_Length, Sentiment, Influencer_Tier, Has_Media, Is_Verified

## Workflow
1. **Data cleaning** — type conversion, duplicate Post_ID check, missing-value audit, removal of invalid zero-reach / zero-follower records, 99th-percentile winsorisation for outlier mitigation.
2. **Feature engineering** — compute total interaction, engagement rate (%), save rate, share rate, comment rate, interaction per 1000 followers, engagement tier segmentation, time-of-day posting buckets.
3. **Segmentation analysis** — performance comparison grouped by platform, content type, influencer tier, sentiment tone and posting time window.
4. **Correlation analysis** — quantify relationships between reach, engagement, content length and hashtag count.
5. **Data visualisation** — generate publication-quality charts stored under `/figures`.

## Key Findings
| Finding | Supporting Evidence |
|---|---|
| Reach and engagement are negatively correlated | Correlation between `Views` and engagement rate = **-0.24** |
| Large platforms achieve higher reach; smaller platforms deliver stronger engagement efficiency | YouTube ≈ 491k avg views but 9.8% engagement rate; Instagram 25k average views but 47.5% engagement rate |
| Visual low-production content formats yield superior engagement | Carousel 49.9%, Reel 48.8%, Photo 47.1% vs Article 20.8%, Thread 16.7% |
| Nano-influencers have highest engagement efficiency | Nano creators: 2,590 interactions per 1k followers; Macro creators: only 37.6 interactions per 1k followers |
| Longer text content does not improve audience engagement | `Content_Length` vs Views = -0.26; `Content_Length` vs Likes = -0.30 |
| Hashtag count has negligible impact on performance | Correlation with all engagement metrics ≈ 0.00 |
| Negative-sentiment posts trigger slightly higher audience interaction | Negative 32.2% vs Neutral 28.6% vs Positive 27.3% |

## Project File Structure
- `README.md`
- `Social_Media_Analysis.ipynb`
- `social_media_engagement_dataset.csv`
- `social_media_engagement_cleaned.csv`
- `figures/`



## Environment & Reproduction
### Dependencies
```bash
pip install pandas numpy matplotlib

Open Social_Media_Analysis.ipynb and run all cells.

Skills Demonstrated
Python｜Pandas｜Exploratory Data Analysis｜Data cleaning & outlier treatment｜Feature engineering｜Segmentation analysis｜Correlation analysis｜Matplotlib visualisation｜Media-oriented data interpretation

Limitation & Future Improvement
- This dataset is sourced from Kaggle; it is algorithm‑simulated synthetic data rather than real‑world data crawled from social‑media platforms. Suitable for data‑analysis practice, but conclusions cannot be directly generalised to real‑world social‑media ecosystems.
- This analysis identifies correlational relationships instead of causal effects, without A/B testing validation.
- Future improvement: build supervised machine‑learning models to predict content engagement for digital‑media content planning.
