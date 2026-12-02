# Closing Opportunity Gaps: Economic Need and Academic Achievement in NYC Public Schools

## Project Overview

This capstone examines the relationship between economic need and
academic achievement across New York City public schools using the
**2016 PASSNYC School Explorer dataset**. Using Python, SQL, Excel, and
Tableau, the project analyzes how the Economic Need Index (ENI) relates
to English Language Arts (ELA) and mathematics proficiency, compares
outcomes across boroughs, and identifies high-need schools performing
above their peer-group average.

The project also develops predictive machine learning models to forecast
academic proficiency for 2027 and identifies **167 schools for priority
review** based on projected performance and economic need.

## Research Question

**How is a school's Economic Need Index (ENI) related to its average ELA
and mathematics proficiency scores in the 2016 PASSNYC dataset?**

## Project Objectives

-   Analyze the relationship between ENI and ELA, mathematics, and
    Composite Proficiency.
-   Compare academic outcomes across economic-need categories and NYC
    boroughs.
-   Identify high-need schools performing above their peer-category
    average.
-   Develop predictive machine learning models to forecast 2027 academic
    proficiency.
-   Identify schools for priority review and translate findings into
    recommendations.

## Dataset

The original 2016 PASSNYC School Explorer dataset contained **1,272
school records and 161 variables**. After data preparation, **1,217
schools** remained, representing all five NYC boroughs and 32 school
districts. Fifty-five records were excluded because required ELA and
mathematics proficiency data were missing.

Key variables: - **Economic Need Index (ENI):** School-level measure of
economic need. - **ELA Proficiency:** Average school proficiency in
English Language Arts. - **Math Proficiency:** Average school
proficiency in mathematics. - **Composite Proficiency:** Average of a
school's ELA and mathematics proficiency scores. - **Borough and
District:** Geographic information used for comparisons.

### Project-Defined ENI Categories

  Category              ENI range
  ---------- --------------------
  Low                  Below 0.40
  Moderate     0.40 to below 0.70
  High             0.70 or higher

These categories were created for this project and are not official NYC
Public Schools classifications.

## Tools and Technologies

-   **Python:** Data preparation, statistical analysis, regression, and
    machine learning.
-   **SQL:** Data querying and analysis.
-   **Microsoft Excel:** Data review, organization, and summaries.
-   **Tableau:** Interactive dashboards and data visualizations.

## Methodology

1.  Reviewed the dataset and selected variables relevant to the research
    question.
2.  Assessed missing values and filtered records with incomplete
    required proficiency data.
3.  Created Composite Proficiency by averaging ELA and mathematics
    proficiency.
4.  Grouped schools by project-defined ENI categories.
5.  Used Pearson correlation and linear regression to examine
    relationships between ENI and academic proficiency.
6.  Calculated Proficiency Delta to compare each school's Composite
    Proficiency with its ENI-category average.
7.  Built Tableau visualizations to explore school-level and
    borough-level patterns.
8.  Developed predictive machine learning models to forecast 2027
    academic proficiency and identify schools for priority review.

## Key Findings

### ENI and Academic Proficiency

  Measures compared                 Pearson correlation
  ------------------------------- ---------------------
  ENI and ELA proficiency                        -0.806
  ENI and Math proficiency                       -0.716
  ENI and Composite Proficiency                  -0.767

ELA had the strongest negative correlation with ENI among the academic
measures examined, suggesting that it warrants particular attention in
further investigation and support planning. These correlations show
association, not causation.

The simple linear regression equation for Composite Proficiency was:

**Composite Proficiency = 3.602 − 1.491(ENI)**

**R² = 0.589**

In this model, ENI accounted for approximately 58.9% of the variation in
Composite Proficiency.

### Composite Proficiency by Economic-Need Category

  Category        Schools   Average Composite Proficiency
  ----------- ----------- -------------------------------
  Low                 168                           3.196
  Moderate            366                           2.742
  High                683                           2.380
  **Total**     **1,217**                             ---

Average Composite Proficiency decreased as economic need increased. The
difference between Low- and High-Need schools was 0.816 points.

### High-Need Schools Above Their Peer-Group Average

Of the 683 high-need schools: - **263 schools (38.5%)** had a positive
Proficiency Delta. - **111 schools** had a Proficiency Delta of at least
+0.25 points.

A positive Proficiency Delta means a school scored above the average
Composite Proficiency for its ENI category. The +0.25 threshold is an
exploratory project measure, not an official proficiency standard or a
measure of statistical significance.

### Borough Comparisons

The Bronx had the highest average ENI and the lowest average Composite
Proficiency. Queens had the highest average Composite Proficiency. These
are descriptive comparisons, and borough group sizes should be
considered when interpreting results.

### Predictive Modeling

Predictive machine learning models were developed to forecast academic
proficiency for 2027. The analysis identified **167 schools for priority
review** based on projected performance and economic need. These schools
are candidates for further investigation, not a definitive ranking or
judgment of school quality. Predictions should be validated with updated
data before being used to guide decisions.

## Tableau Dashboard

The Tableau visualizations include: - ENI versus Composite
Proficiency. - ENI versus ELA Proficiency. - ENI versus Math
Proficiency. - Academic proficiency comparisons across NYC boroughs. -
High-need schools performing above their peer-category average. -
School-level lookup and exploration.

Add Tableau screenshots or dashboard exports to the repository if you
want visitors to preview the visualizations.

## Conclusion

The analysis found a strong negative association between economic need
and academic achievement, with ELA showing the strongest negative
correlation among the academic measures examined. However, many
high-need schools performed above their peer-category average,
demonstrating that schools serving communities with similar economic
conditions can have different outcomes.

By combining statistical analysis, Tableau visualizations, and
predictive machine learning, this project demonstrates how school-level
data can help identify achievement gaps and guide further investigation.
The 167 schools identified for priority review provide a starting point
for examining where additional support may be needed. Future work should
use updated, multi-year data and evaluate model accuracy, fairness, and
potential bias before applying predictions to resource-allocation
decisions.

## Limitations

-   The dataset is a historical snapshot from 2016 and does not
    represent current school conditions.
-   Fifty-five schools were excluded because required proficiency data
    were missing.
-   The analysis uses school-level data and cannot explain individual
    student experiences or outcomes.
-   Correlation does not establish causation.
-   ENI categories are project-defined analytical groupings.
-   Predictive results are estimates and should be validated using
    updated data.

## References

PASSNYC. (2016). *2016 PASSNYC School Explorer* \[Data set\]. Dataset
provided for the COOP Cohort C676 / NYU SPS capstone project.

## Suggested Repository Structure

``` text
.
├── data/                 # Dataset files, subject to source permissions
├── notebooks/            # Data cleaning, analysis, and modeling notebooks
├── sql/                  # SQL queries
├── tableau/              # Tableau workbook and dashboard exports
├── visuals/              # Charts and dashboard screenshots
└── README.md
```

Adjust this structure to match the files actually included in the
repository. Do not upload restricted or sensitive data.

## Author

**Sabine Wancique**\
COOP Cohort C676 \| NYU SPS Accelerated Data Analytics
