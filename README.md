# GA4 Organic Landing Page Analysis

## Project Overview

This project analyzes organic search landing page performance using Google Analytics 4 (GA4) Demo Account data from the Google Merchandise Store.

The objective is to evaluate how visitors interact with organic landing pages, identify pages with potential performance improvement opportunities, and develop actionable SEO and user experience recommendations.

The analysis uses 100 landing-page records manually collected from GA4 Exploration and processed using Microsoft Excel.

## Project Objectives

- Analyze landing pages receiving traffic from Organic Search.
- Evaluate organic traffic, engagement, and key event performance.
- Identify high-traffic landing pages with relatively low engagement.
- Categorize landing pages based on traffic and engagement.
- Identify potential SEO and user experience improvement opportunities.
- Present findings through an Excel analysis workbook and recommendations document.

## Tools & Technologies

- **Google Analytics 4 (GA4):** Data source and landing-page performance analysis.
- **Microsoft Excel:** Data organization, cleaning, categorization, formulas, and summary dashboard.
- **Git & GitHub:** Version control and project documentation.

## Repository Structure

```text
ga4-organic-landing-page-analysis/
├── README.md
├── data/
│   ├── ga4_organic_landing_pages_raw.csv
│   ├── ga4_landing_page_scored.csv
│   └── ga4_landing_page_scored.xlsx
└── deliverables/
    └── seo_optimization_recommendations.md
```

## Data Source

**Google Analytics 4 Demo Account – Google Merchandise Store**

The data was collected manually from the GA4 Explore section using the following configuration:

- Dimension: Landing page + query string
- Traffic filter: Organic Search
- Date range: Last 90 days
- Records analyzed: First 100 landing-page records

The following metrics were collected:

| Metric | Description |
|---|---|
| Sessions | Number of sessions associated with each landing page |
| Key Events | Number of recorded key events |
| Session Key Event Rate | Percentage of sessions with a key event |
| Engaged Sessions | Number of engaged sessions |
| Engagement Rate | Percentage of engaged sessions |
| Average Engagement Time | Average engagement time per session |

The collected data was manually transcribed into a CSV file and preserved as the raw dataset.

## Project Methodology

### 1. GA4 Data Collection

Configured a GA4 Exploration with an Organic Search filter and collected the first 100 landing-page records along with their performance metrics.

### 2. Data Organization

Organized the collected data in Microsoft Excel, preserving the original dataset and creating a separate analysis worksheet.

### 3. Landing Page Categorization

Classified landing pages into different page types, including:

- Homepage
- Product
- Category/Collection
- Checkout
- Account
- Other
- Unidentified

### 4. Performance Analysis

Used Sessions and Engagement Rate to categorize landing pages.

The following working thresholds were applied:

| Classification Metric | Threshold |
|---|---|
| High Traffic | 500 or more sessions |
| High Engagement | 70% or higher |
| Low Engagement | Below 70% |

Landing pages were assigned to five performance categories:

- Strong Performer
- High Traffic - Low Engagement
- Low Traffic - High Engagement
- Low Traffic - Low Engagement
- Exclude

These thresholds are project-specific analytical criteria, not universal SEO benchmarks.

### 5. Summary Dashboard

Created an Excel summary dashboard containing key performance metrics, category counts, and a bar chart showing the landing-page performance distribution.

### 6. SEO Recommendations

Reviewed the underperforming high-traffic pages and prepared recommendations covering search intent, page content, metadata, internal linking, and product discovery.

## Key Findings

The analysis of 100 landing-page records produced the following results:

| Metric | Result |
|---|---:|
| Landing Page Records | 100 |
| Total Organic Sessions | 151,702 |
| Total Key Events | 138,263 |
| Average Engagement Rate | 75.66% |

### Performance Breakdown

| Performance Category | Number of Pages |
|---|---:|
| Strong Performer | 11 |
| High Traffic - Low Engagement | 6 |
| Low Traffic - High Engagement | 53 |
| Low Traffic - Low Engagement | 28 |
| Exclude | 2 |

### Important Observations

- 11 pages were classified as strong performers based on the selected thresholds.
- 6 pages received at least 500 sessions but had engagement rates below 70%.
- 53 pages had relatively low traffic but engagement rates of at least 70%.
- 28 pages had both relatively low traffic and low engagement.
- 2 unidentified `(not set)` records were excluded from page-specific performance evaluation.

Five category and collection pages were selected for further SEO investigation. One checkout page was treated separately as a potential user experience investigation.

## Project Deliverables

### 1. Raw Dataset

`data/ga4_organic_landing_pages_raw.csv`

Contains the manually collected GA4 landing-page metrics.

### 2. Excel Analysis Workbook

`data/ga4_landing_page_scored.xlsx`

Contains three worksheets:

- **Raw Data:** Original collected GA4 metrics.
- **Analysis:** Page types, performance metrics, and performance classifications.
- **Summary:** Key metrics, performance breakdown, and chart visualization.

### 3. SEO Recommendations

`deliverables/seo_optimization_recommendations.md`

Contains the analysis findings and potential recommendations for improving organic landing-page performance.

## Limitations

- The analysis covers only the first 100 records displayed in GA4 Exploration.
- Data was manually transcribed rather than directly exported.
- Two `(not set)` records could not be evaluated as individual landing pages.
- Some historical Google Merchandise Store URLs currently redirect to a regional shopping destination.
- Current on-page SEO elements could not be reliably inspected for those inaccessible URLs.
- Recommendations are potential improvement opportunities based on GA4 performance data and require further validation.

## Skills Demonstrated

- Google Analytics 4 exploration and reporting
- Organic traffic analysis
- Landing-page performance evaluation
- Data cleaning and organization
- Excel formulas and conditional categorization
- KPI analysis and summary dashboard creation
- SEO performance interpretation
- Business insight generation
- Git and GitHub version control

## Conclusion

This project demonstrates how Google Analytics 4 data can be used to evaluate organic landing-page performance and identify opportunities for further SEO and user experience investigation.

By combining GA4 data collection, Excel-based analysis, performance categorization, and actionable recommendations, the project follows a practical analytics workflow from raw data to business insights.