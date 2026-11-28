# LA Affordable Housing: Cost & Trends Analysis

Analysis of 20+ years of Los Angeles Housing Department (LAHD) affordable housing projects to understand what drives development costs and how unit delivery has changed over time.

## Key Findings
- **New construction costs about 2x more than rehab**: $28.7M vs. $15.1M average total development cost for family housing, and $29.9M vs. $13.8M for special needs housing. The gap holds per unit (~$434K vs. ~$182K for family housing).
- **Special needs housing has the highest development costs** in most construction types.
- **Unit delivery peaked at 8,678 units in 2006**, then fell 84% by 2009 and has not exceeded 3,300 units in any year since.

## Data
[LAHD Affordable Housing Projects List (2003 to Present)](https://data.lacity.org/d/mymu-zi3s) from the LA Open Data portal: project-level records including construction type, housing type, unit counts, funding, and total development cost.

## Methods
- Cleaned currency and date fields (e.g., `$1,234,567` → numeric) and removed incomplete records using **Pandas**
- Compared average development costs by housing and construction type with grouped bar charts (**Seaborn**) and an animated bar chart (**Plotly**)
- Explored cost distributions with interactive KDE plots and boxplots (**ipywidgets**)
- Tracked annual unit delivery with a time-series line chart (**Matplotlib**)

## Tools
Python · Pandas · Seaborn · Matplotlib · Plotly · ipywidgets · Google Colab

## How to Run
1. Download the dataset as a CSV from the LA Open Data portal (link above).
2. Open the notebook in Google Colab using the **Open in Colab** badge.
3. Run all cells and upload the CSV when prompted.

*Interactive dropdown charts only render in Colab, not in GitHub's notebook preview.*
