# Social Media Content Performance & Audience Engagement Analysis
> Portfolio Project for **HKBU MSc in Artificial Intelligence and Digital Media (AIDM)**
> Author: YuanMingHao — BCDA undergraduate, HKBU
> Last Updated: 2026-12-22

## Project Overview
This project combines exploratory data analysis with lightweight AI modelling to study social media reach and audience engagement across six mainstream platforms. Using 5,000 social media posts, it examines how platform choice, content format, creator tier, posting time, sentiment tone and hashtag usage relate to interaction metrics such as likes, comments, shares and saves.

Beyond descriptive analysis, a pure-NumPy AI pipeline is implemented to support digital media content planning: K-Means clustering for content ecology segmentation, L2-regularised logistic regression for high-engagement prediction, linear regression for continuous engagement rate, feature-importance analysis, and a prototype content-combination recommender.

## Dataset
- File: `social_media_engagement_dataset.csv`
- Scale: 5,000 posts × 20 feature fields
- Platforms: Instagram, TikTok, YouTube, Facebook, Twitter, LinkedIn
- Variables: Platform, Content_Type, Category, Likes, Comments, Shares, Views, Saves, Follower_Count, Hour_of_Day, Day_of_Week, Hashtag_Count, Content_Length, Sentiment, Influencer_Tier, Has_Media, Is_Verified

## Workflow
1. **Data cleaning** — type conversion, duplicate Post_ID check, missing-value audit, removal of invalid zero-reach / zero-follower records, and 99th-percentile winsorisation for outlier mitigation.
2. **Feature engineering** — total interaction, engagement rate (%), save/share/comment rate, interaction per 1,000 followers, quantile-based engagement tiers, and time-of-day posting buckets.
3. **Digital media segmentation** — performance comparison by platform, content type, influencer tier, sentiment tone and posting window.
4. **Correlation analysis** — relationships between reach, engagement, content length and hashtag count.
5. **Data visualisation** — Fig 1–Fig 7 saved under `figures/`.
6. **Cleaned data export** — writes `social_media_engagement_cleaned.csv` for downstream modelling.
7. **AI-assisted modelling for digital media strategy** (pure NumPy, no scikit-learn/joblib dependency):
   - K-Means clustering (k = 4) to identify content-ecology clusters and their dominant platform, content type, creator tier and engagement level;
   - 80/20 train–test split with standardised numeric features and one-hot categorical features;
   - L2-regularised logistic regression trained via gradient descent to predict High-engagement posts (Accuracy, Precision, Recall, F1);
   - linear regression baseline for continuous engagement rate (R², RMSE);
   - feature-importance interpretation based on logistic regression weights (`fig8_feature_importance.png`);
   - Top-10 platform × content × creator-tier × time-bucket combination ranking as an AI-assisted content strategy prototype (`fig9_content_recommendation.png`).

## Key Findings
| Finding | Supporting Evidence |
|---|---|
| Reach and engagement are negatively correlated | Correlation between `Views` and engagement rate = **-0.24** |
| Large platforms achieve higher reach; smaller platforms deliver stronger engagement efficiency | YouTube ≈ 491k avg views but 9.8% engagement rate; Instagram ≈ 25k avg views but 47.5% engagement rate |
| Visual low-production formats yield stronger engagement | Carousel 49.9%, Reel 48.8%, Photo 47.1% vs Article 20.8%, Thread 16.7% |
| Nano-influencers show the highest follower efficiency | Nano: 2,590 interactions per 1k followers; Macro: 37.6 |
| Longer text content does not improve engagement | `Content_Length` vs Views = -0.26; vs Likes = -0.30 |
| Hashtag count has negligible linear impact | Correlation with engagement metrics ≈ 0.00 |
| Negative-sentiment posts receive slightly higher interaction | Negative 32.2% vs Neutral 28.6% vs Positive 27.3% |
| AI modelling supports content-strategy ranking | K-Means separates distinct content clusters; logistic regression identifies high-engagement drivers and ranks platform–content–creator–time combinations |

## Project File Structure
## Project File Structure
- `README.md`
- `Social_Media_Analysis.ipynb`
- `social_media_engagement_dataset.csv`
- `social_media_engagement_cleaned.csv`
- `figures/`
  - `fig1_platform_performance.png`
  - `fig2_content_type.png`
  - `fig3_tier_mix.png`
  - `fig4_correlation.png`
  - `fig5_posting_window.png`
  - `fig6_influencer_tier.png`
  - `fig7_sentiment.png`
  - `fig8_feature_importance.png`
  - `fig9_content_recommendation.png`



## Environment & Reproduction
### Dependencies
```bash
pip install pandas numpy matplotlib

Skills Demonstrated
Python · Pandas · NumPy · Exploratory Data Analysis · Data cleaning & outlier treatment · Feature engineering · Digital media segmentation · Correlation analysis · K-Means clustering · L2 logistic regression (gradient descent) · Model evaluation (Accuracy/Precision/Recall/F1, R²/RMSE) · Feature-importance interpretation · AI-assisted content strategy prototyping · Matplotlib visualisation

Limitation & Future Improvement
The dataset is Kaggle-sourced synthetic/simulated data rather than real platform logs, so findings are for analytical practice and cannot be directly generalised to real social-media ecosystems.

The analysis captures correlational patterns, not causal effects, and has no A/B testing validation.

The AI models are lightweight linear/logistic baselines implemented in NumPy; they capture main effects but not non-linear interactions or temporal dynamics.

Future work could add multimodal text/video features, transformer-based sentiment analysis, non-linear models, recommendation-system evaluation and fairness/ethics auditing for AI-assisted media planning.

Limitation & Future Improvement
-The dataset is Kaggle-sourced synthetic/simulated data rather than real platform logs, so findings are for analytical practice and cannot be directly generalised to real social-media ecosystems.
-The analysis captures correlational patterns, not causal effects, and has no A/B testing validation.
-The AI models are lightweight linear/logistic baselines implemented in NumPy; they capture main effects but not non-linear interactions or temporal dynamics.
-Future work could add multimodal text/video features, transformer-based sentiment analysis, non-linear models, recommendation-system evaluation and fairness/ethics auditing for AI-assisted media planning.
