# Web Analytics Final Report: Event-Driven Dynamic Pricing

The Web Analytics Final Project addresses the business problem of structural revenue loss due to static pricing during high-velocity events. By creating an event-outcome data fusion architecture, we can shift to dynamic pricing based on real-time demand triggers. The following sections detail the data sources, analytical models, and scraping tools developed to solve this business problem.

## Project Design and Analytical Framework

The project was built using two primary data sources: competitor e-commerce data and Formula 1 event data. Product-level information such as pricing, availability, and retailer activity was collected through web scraping, while Formula 1 race schedules, results, standings, and event outcomes were integrated through external APIs. Online discussions from platforms such as Reddit were also incorporated to capture consumer sentiment and fan engagement surrounding major race events.

To prepare the data for analysis, multiple datasets were merged using date-based joins to align pricing behavior with Formula 1 event timelines. Scraped data was cleaned and standardized to create a unified dataset containing pricing metrics, race outcomes, and sentiment indicators. Event windows were then established across pre-race, race week, and post-race periods to isolate changes in consumer demand and pricing behavior over time.

Several analytical techniques were applied to identify trends and business insights. Time-series analysis was used to detect pricing fluctuations and demand patterns, while sentiment analysis measured fan engagement across online discussions. Additional feature engineering and KPI tracking allowed the project to evaluate retailer responsiveness, demand spike duration, and whether pricing strategies appeared proactive or reactive following major Formula 1 events.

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

## [Sentiment Analysis and Demand Signal Construction](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Reddit%20scraper)

Building on the Reddit scraping pipeline, this phase transforms unstructured fan discussions into structured demand signals that can be used for pricing strategy. Using Aspect-Based Sentiment Analysis (ABSA), we extract not only overall sentiment but also the specific drivers of engagement, such as performance, controversy, and brand-related discussions.

The process begins by scanning Reddit post titles for predefined aspects (e.g., driver, win, crash, hype). When an aspect is detected, a contextual window of surrounding words is analyzed to compute a sentiment polarity score. These aspect-level sentiments are then weighted by engagement (upvotes) to reflect both intensity and visibility of discussion. Finally, results are aggregated at the race level to construct composite metrics including Hype Score, Controversy Score, and an overall Demand Score.

## [Demand Signal Insights](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Reddit%20Sentiment%20Analysis/sentiment_graphs)
**Demand Signal by Race**
![Demand Signal](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Reddit%20Sentiment%20Analysis/sentiment_graphs/demand_signal_by_race.png)

The demand signal shows that fan interest is highly event-driven rather than evenly distributed across the season. Certain races, such as Miami and Abu Dhabi, exhibit strong spikes in demand, while others generate minimal engagement. This confirms that demand is concentrated around key race weekends and moments.

**Hype vs. Controversy Positioning**
![Hype vs Controversy](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Reddit%20Sentiment%20Analysis/sentiment_graphs/hype_vs_controversy.png)

This chart separates races based on whether attention is driven by positive hype (e.g., strong performances) or negative controversy (e.g., crashes or penalties). Most races cluster near low controversy, while a few outliers (such as Monaco) show high controversy with relatively low hype. This distinction highlights that not all engagement translates into positive demand.

**Average Sentiment by Aspect**
![Average Sentiment](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Reddit%20Sentiment%20Analysis/sentiment_graphs/average_sentiment_by_aspect.png)

Aspect-level sentiment reveals that performance-related topics such as “win,” “team,” and “pace” generate the strongest positive sentiment. In contrast, aspects such as “penalty” and “overtake” tend to be neutral or negative. This indicates that positive performance outcomes are the primary drivers of favorable fan engagement.

**Sentiment vs. Performance**
![Sentiment vs Performance](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Reddit%20Sentiment%20Analysis/sentiment_graphs/sentiment_vs_performance.png)

Comparing sentiment with race performance shows a weak but observable relationship: strong performance can generate positive sentiment, but not consistently across all races. This suggests that narrative, media coverage, and unexpected events also play a role in shaping demand beyond pure results.

## [Network Analysis Insights](https://github.com/coconutcacti16/WebAnalytics-Final/tree/main/F1%20Reddit%20Sentiment%20Analysis/network_graphs)
**Driver Relationship Network**
![Network Graph](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Reddit%20Sentiment%20Analysis/network_graphs/f1_relationship_graph.png)

This network graph shows how frequently drivers and teams are mentioned together, with larger nodes indicating higher visibility and more central roles in fan discussions. Key drivers like Verstappen, Norris, and Piastri sit at the center of dense connections, suggesting they dominate conversation and act as primary drivers of overall fan attention.

**Gephi Network Model**
![Gephi Graph](https://raw.githubusercontent.com/coconutcacti16/WebAnalytics-Final/main/F1%20Reddit%20Sentiment%20Analysis/network_graphs/gephi_visual_model.png)

The network analysis visualizes how drivers and teams are discussed together within fan conversations. Highly connected nodes, such as Verstappen and Norris, indicate central figures in fan discourse, suggesting higher visibility and merchandising potential. Clusters reveal natural groupings of drivers and teams, which can inform bundling strategies and targeted promotions.

## Key Findings
* Demand is highly event-driven, with significant spikes around key race weekends
* Performance generates the strongest positive sentiment and demand signals
* Controversy drives attention but does not consistently translate into positive demand
* Fan engagement is concentrated around a small set of highly visible drivers and teams
* Demand is influenced by both performance outcomes and narrative-driven discussion

---

## Final Recommendations

* Demand is event-driven ⟶ vendors should use dynamic pricing, adjusting prices by race weekend and focusing on high-demand races
* Performance drives positive demand ⟶ vendors should raise prices after strong results to increase prices post-win and highlight the winning drivers in merchandise listings
* Controversy drives attention but not purchases ⟶ vendors should avoid pricing increases based on controversy and instead use it for engagement or promotion
* Demand is concentrated in a few key races ⟶ vendors should prioritize inventory and pricing strategies around high-impact race weekends
* Demand is team-driven (top teams dominate) ⟶ vendors should segment pricing by team popularity, using premium pricing for top teams and competitive pricing for smaller teams
* Apparel is the most consistent high-performing category ⟶ vendors should prioritize apparel inventory and optimize pricing for core items like jerseys and hoodies
* Demand peaks in the post-race period ⟶ vendors should adjust prices immediately after races to capture peak demand and avoid early discounting