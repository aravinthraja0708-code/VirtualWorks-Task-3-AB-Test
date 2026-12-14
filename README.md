A/B Test Analysis with Hypothesis Testing
Project Overview
This project analyses an A/B testing experiment for a fictional online shop. The objective is to determine whether a new landing page performs better than the existing landing page.
Experiment Details
Control Group: Old landing page (old_page)
Treatment Group: New landing page (new_page)
Experiment Duration: 1–21 September 2026
Primary Metric: Conversion Rate
Significance Level: 0.05
Tools and Technologies
Python
Google Colab
Pandas
NumPy
Matplotlib
Seaborn
SciPy
Statsmodels
Data Cleaning
The dataset was checked for:
Exact duplicate rows
Users appearing in both experiment groups
Mismatches between assigned groups and landing pages
After cleaning:
Original records: 120,995
Cleaned records: 118,628
Removed records: 2,367
Analysis Performed
Dataset inspection
Data quality checking
Data cleaning
Conversion rate calculation
Hypothesis formulation
Two-proportion Z-test
95% confidence interval calculation
Conversion rate visualization
Business recommendation
Initial Results
Group	Conversion Rate
Control	11.97%
Treatment	12.56%
Observed improvement: Approximately 0.59 percentage points.
Business Recommendation
Although the new landing page shows a statistically significant improvement, the observed lift is below the manager's required 1 percentage-point target.
Therefore, the recommendation is not to adopt the new landing page yet.
Conclusion
This project demonstrates how statistical hypothesis testing can support data-driven business decisions using Python.
