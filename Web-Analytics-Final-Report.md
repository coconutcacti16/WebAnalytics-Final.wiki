# Web Analytics Final Report: Event-Driven Dynamic Pricing

The Web Analytics Final Project addresses the business problem of structural revenue loss due to static pricing during high-velocity events. By creating an event-outcome data fusion architecture, we can shift to dynamic pricing based on real-time demand triggers. The following sections detail the data sources, analytical models, and scraping tools developed to solve this business problem.

## [F1 Schedule, Placement, and Products Scraper](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Schedule:Placement:Products%20scraper)

This folder contains the tactical tools used to construct the foundational datasets connecting physical products to real-world racing events.

- **Content:** Contains individual team-level combined data files and robust scraping/mapping scripts (`f1_team_scraper.py`, `generate_team_results.py`) with full test suites.
- **Business Value:** Provides the automated pipeline required to continually ingest competitive information and event outcomes. Keeping the correlation layer updated with fresh placements and product rankings reduces Competitive Information Blindness and ensures the dynamic pricing engine relies on accurate, up-to-date data.

---

## [F1 Historical Product & Performance Data](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Historical%20Product%20%26%20Performance%20Data)

This directory links specific product performance to F1 team race outcomes, establishing the historical baseline for demand-price elasticity.

- **Content:** Contains the master product datasets (2021-2025) and the core scraping scripts (`f1_team_scraper.py`, `generate_team_results.py`) that map Amazon top products to race results.
- **Business Value:** By fusing product metrics with race outcomes, the system trains its correlation logic (e.g., mapping a "Historic Win" to "Licensed Apparel"). This historical baseline is crucial for predicting the magnitude of the demand shift when a similar event occurs in real-time.

---

## [F1 Product Analysis & Visuals](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Product%20Analysis%20%26%20Visuals)

This section focuses on the historical price dynamics, demographic distributions, and team-specific product trends that inform pricing strategy.

- **Content:** Contains scripts (`analyze_prices.py`, `analyze_all_years.py`) and visualizations depicting historical price changes, combined price dynamics, and gender distribution trends.
- **Business Value:** Provides the empirical evidence of how prices have historically behaved (or failed to behave) during events. Analyzing past price fluctuations and their impact on rank/demand helps establish the elasticity coefficients required for the real-time pricing engine's logic flow.

#### Visualization: Historical Price Dynamics
This chart maps the historical price fluctuations of top F1 merchandise relative to major race weekends. The data reveals that retail prices have remained largely static despite massive demand surges during races, highlighting a significant "surplus capture failure" and lost margin opportunity for retailers. Furthermore, the analysis indicates that more popular F1 teams exhibit greater price volatility, as they more aggressively utilize dynamic pricing methods to capitalize on high-velocity fan interest.
![Historical Price Dynamics](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Product%20Analysis%20&%20Visuals/combined_historical_price_dynamics.png)

#### Visualization: Gender Distribution Trends
This visualization tracks the shifting demographic appeal of F1 merchandise over recent seasons. The results indicate a broadening fan base with a notable increase in the popularity of female-oriented and unisex products, suggesting that dynamic pricing strategies must account for a more diverse consumer demand profile.
![Gender Distribution Trends](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Product%20Analysis%20&%20Visuals/gender_distribution_trends.png)

#### Visualization: Top Products per Team (2025)
This visualization highlights the most successful merchandise for each F1 team during the 2025 season. The data underscores the direct link between on-track performance and product sell-through rates, with winning teams seeing significantly higher volume for their core apparel lines.
![Top Products 2025](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Product%20Analysis%20&%20Visuals/top_products_per_team_2025.png)

---

## [F1 Product Prediction Models & Analysis](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Product%20Prediction%20Models%20%26%20Analysis)

This module operationalizes the data by forecasting future best-selling products using various machine learning models.

- **Content:** Contains outputs from six different ML models (NN, XGBoost, KMeans, etc.) predicting 2026 top products, alongside the scripts that generated them (`predict_2026_nn.py`). 
- **Business Value:** Predictive modeling moves the business from reactive to proactive inventory management. By forecasting which specific SKUs are most likely to experience demand surges, the system can prioritize these items for automated Price Probes and dynamic laddering during an event.

#### Visualization: Model Comparison Matrix
This matrix compares the performance metrics of six distinct machine learning architectures (such as Neural Networks, XGBoost, and DBSCAN) used to forecast best-selling products. The analysis demonstrates that advanced models, particularly Neural Networks, yield the highest predictive accuracy, enabling retailers to proactively stage inventory for impending demand spikes.
![Model Comparison Matrix](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Product%20Prediction%20Models%20&%20Analysis/model_comparison_matrix.png)

---

## [F1 Google Trends & Analysis](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Google%20Trends%20%26%20Analysis)

This module captures the macroeconomic and search-driven demand signals by analyzing global F1 Google Trends from 2021-2025.

- **Content:** Contains aggregated monthly interest metrics, race weekend search trends, and top queries, along with python visualization scripts (`visualize_top_queries.py`).
- **Business Value:** Identifying historical spikes in Top-of-Funnel (ToF) velocity during race weekends allows the dynamic pricing engine to anticipate demand curves. Understanding which queries spike during which events helps calibrate the web analytics integration for real-time monitoring.

#### Visualization: Top Queries
This visualization illustrates the dominant global search queries related to F1 from 2021 to 2025 across Web, Shopping, and YouTube platforms. The analysis concludes that fan engagement and purchase intent are highly reactive, with massive spikes in specific driver or team searches tightly correlated with high-visibility race events.
![Top Queries](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Google%20Trends%20&%20Analysis/f1_top_queries_visual_improved.png)

---

## [F1 Reddit Scraper](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Reddit%20scraper)

This tool extracts community sentiment, discussions, and hype/controversy signals from social platforms.

- **Content:** Contains raw Reddit text data (`F1_2025_Reddit_Data.csv`) and scraping tools (`reddit_scraper.py`, `historical_f1_scraper.py`) to extract unstructured fan sentiment.
- **Business Value:** Social volume and sentiment act as the "Trigger Layer" in our architecture. By running Aspect-Based Sentiment Analysis on this data, the system can assess the magnitude and sentiment (Positive Win vs. Negative Disqualification) in real-time, executing Step A of the dynamic pricing engine logic.

---

## Sentiment Analysis and Demand Signal Construction

This component builds directly on the F1 Reddit scraper by transforming unstructured Reddit discussions into measurable demand signals. While the scraper captures high-engagement posts across race weekends, the objective here is to interpret what those discussions mean in a business context. Specifically, this stage extracts structured insights from fan sentiment and translates them into indicators that can inform pricing decisions.

By focusing on the top 30 most upvoted posts per race weekend, the analysis isolates moments of peak fan attention. This ensures that the resulting signals reflect meaningful engagement rather than background noise, making them more relevant for understanding demand fluctuations in an event-driven retail environment.

### Methodology

An Aspect-Based Sentiment Analysis (ABSA) pipeline is applied to the Reddit data. Post titles are first processed using natural language processing techniques to break the text into meaningful components while preserving context.

A structured set of aspects is then defined to align with the business problem:

* Performance: wins, results, pace
* Risk: crashes, penalties
* Brand: drivers, teams
* Commercial: merchandise, promotions

Sentiment is calculated at the aspect level rather than at the overall post level. This allows a single post to contribute both positive and negative signals depending on what is being discussed.

The results are aggregated across posts for each race weekend, incorporating both sentiment and engagement. Upvotes are used as a proxy for importance, producing weighted scores that reflect not only how fans feel, but also how much attention each topic receives.

These outputs are then translated into higher-level demand indicators:

* Hype Score: performance and brand-driven sentiment
* Controversy Score: risk-related sentiment
* Demand Score: combined signal representing overall fan-driven demand

---

## Key Takeaways

- **Event-Driven Demand:** Fan attention and purchase intent are highly episodic and concentrated around key race outcomes.
- **Data Fusion is Essential:** Solving price-demand asynchronicity requires fusing structured product data with unstructured social/search signals.
- **Proactive Scaling:** Predictive models and real-time scrapers enable a dynamic pricing engine to capture margin surplus that static pricing misses.
- **Automated Response:** The infrastructure established across these modules provides the foundation for an automated system that detects events, probes price elasticity, and adjusts prices faster than competitors.

---

## Final Recommendations

* Demand is event-driven ⟶ vendors should use dynamic pricing, adjusting prices by race weekend and focusing on high-demand races
* Performance drives positive demand ⟶ vendors should raise prices after strong results to increase prices post-win and highlight the winning drivers in merchandise listings
* Controversy drives attention but not purchases ⟶ vendors should avoid pricing increases based on controversy and instead use it for engagement or promotion
* Demand is concentrated in a few key races ⟶ vendors should prioritize inventory and pricing strategies around high-impact race weekends
* Demand is team-driven (top teams dominate) ⟶ vendors should segment pricing by team popularity, using premium pricing for top teams and competitive pricing for smaller teams
* Apparel is the most consistent high-performing category ⟶ vendors should prioritize apparel inventory and optimize pricing for core items like jerseys and hoodies
* Demand peaks in the post-race period ⟶ vendors should adjust prices immediately after races to capture peak demand and avoid early discounting