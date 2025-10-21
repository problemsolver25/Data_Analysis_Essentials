# **Project Title**

**Which Streaming Service Has the Best Original Shows?**
A data analytics project investigating audience ratings of Netflix, Disney+, and Prime Video original shows released from 2019–2024 to identify which platform consistently delivers the highest-rated content.


# **Demo Link**

*(No working demo yet — visualizations and final report will be uploaded once analysis is complete.)*

# **Table of Contents**

- Business Understanding
- Data Understanding
- Visualizations / Results
- Technologies
- Setup
- Approach
- Status
- Credits

## **Business Understanding**

The goal of this project is to compare the quality and reception of original content across major streaming platforms (Netflix, Disney+, and Prime Video).

- **Why this project?** Streaming services dominate the entertainment industry, yet competition is fierce. Viewers want to know where to spend their subscription money, and platforms want to know how they measure up against rivals.
- **Objectives:**

  - Identify which streaming service produces the highest-rated original shows.
  - Discover trends in audience preferences over time.
  - Provide insights into whether critical reviews align with audience ratings.
- **Challenges:**

  - Limited access to some proprietary streaming data (e.g., actual viewership hours).
  - Cleaning large and inconsistent datasets (different rating systems, missing values).

## **Data Understanding**

- **Data Sources:**

  - [IMDb Open Datasets](https://www.imdb.com/interfaces/) — titles, ratings, metadata.
  - [Kaggle datasets](https://www.kaggle.com/datasets) — curated collections for Netflix, Disney+, Prime Video.
  - Rotten Tomatoes & Metacritic — critics’ scores and reviews.

- **Rationale:** IMDb and Kaggle datasets provide comprehensive, open access data for shows and ratings, making them reliable for descriptive analysis.

- **Future Enhancements:**

  - Incorporate Google Trends data for popularity over time.
  - Collect social media sentiment (Twitter, Reddit) to supplement reviews.

## **Screenshots of Visualizations/Results**

*(To be added later, examples might include:)*

- Bar chart of average ratings per platform.
- Line chart of rating trends from 2019–2024.
- Scatter plot comparing critics’ scores vs. audience scores.

## **Technologies**

- **Python** (Pandas, NumPy, Matplotlib, Seaborn)
- **Jupyter Notebook** (for exploration and documentation)
- **SQL** (for querying structured datasets)
- **Tableau/Power BI** (for interactive visualizations)

## **Setup**

1. Clone the repository.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Download datasets from IMDb and Kaggle.
4. Run Jupyter Notebook to reproduce analysis.

## **Approach**

- **Step 1:** Define the question (*Which service has the best-rated shows?*).
- **Step 2:** Collect and clean datasets (remove missing values, standardize rating scales).
- **Step 3:** Perform **descriptive analytics** to summarize ratings.
- **Step 4:** Use **predictive analytics** to forecast future trends.
- **Step 5:** Visualize results with charts and dashboards.
- **Step 6:** Present findings with actionable insights for viewers and industry stakeholders.

## **Status**

Currently: **In Progress**

- ✅ Question defined
- ✅ Data sources identified
- 🔄 Data collection & cleaning
- ⬜ Analysis & visualization
- ⬜ Final report

## **Credits**

- IMDb Open Datasets Team
- Kaggle Contributors (Netflix, Disney+, Prime Video datasets)
- Rotten Tomatoes & Metacritic (critics’ reviews)
- Inspiration from data analysis learning modules and online data viz projects
