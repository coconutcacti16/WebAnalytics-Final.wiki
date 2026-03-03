# Design Doc  
## 🏎Event-Driven Pricing Intelligence for F1 Merchandise Retailers💨

---

## 1️⃣ Business Problem

Formula 1 merchandise demand is highly event-driven. Race weekends, podium finishes, and championship momentum create short-term spikes in fan engagement and purchase intent.

Independent online retailers lack a structured way to monitor competitor pricing and align their own pricing strategy with these performance events. Pricing decisions are often reactive and based on intuition rather than measurable signals.

As a result, retailers risk:

- Leaving revenue on the table after strong race results  
- Over-discounting during peak demand periods  
- Being undercut by competitors  
- Experiencing avoidable stockouts  

**Core Question:**  
How can a small F1 merchandise retailer use publicly available race data and competitor pricing signals to optimize digital pricing and promotion timing?

---

## 2️⃣ Use Case Scenario

Following a Red Bull Racing podium finish:

- Online search interest rises  
- Competitor retailers may adjust pricing or launch promotions  
- Demand for team merchandise increases  

Without structured analytics, the retailer cannot determine:

- Whether to increase price or discount  
- When competitors typically react  
- How long post-race demand spikes persist  

This project builds a dashboard that links race events to competitor pricing behavior, enabling informed weekly pricing decisions.

---

## 3️⃣ Data Sources

### A. Competitor E-Commerce Data (Scraped)

Public retail websites selling F1 merchandise.

**Data collected:**
- Product name  
- Price  
- Discount percentage  
- Stock status  
- Review count  
- Scrape date  

**Purpose:**
- Track pricing changes  
- Detect promotion patterns  
- Measure stockout behavior  

---

### B. Formula 1 Event Data (API)

Source: Ergast Developer API (public F1 data)

**Data collected:**
- Race calendar  
- Race results  
- Podium finishes  
- Driver and constructor standings  

**Purpose:**
- Align pricing behavior with race events  
- Identify post-performance pricing adjustments  

---

## 4️⃣ Analytical Approach

We integrate pricing snapshots with race event data using date-based joins and event-window indicators (e.g., race week, post-podium period).

This enables construction of KPIs such as:

- Race Weekend Price Surge Index  
- Post-Win Pricing Adjustment %  
- Promotion Response Lag  
- Stockout Probability After Podium  

The objective is not to build an autonomous agent, but to create a structured event-aware analytics dashboard that supports strategic pricing decisions.

---

## 5️⃣ Scope

To ensure feasibility:

- Focus on one team (Red Bull Racing)  
- Track 10–20 products  
- Monitor 2–3 competitor sites  
- Analyze one full season of race data  

This controlled scope allows for clean execution and defensible insights.