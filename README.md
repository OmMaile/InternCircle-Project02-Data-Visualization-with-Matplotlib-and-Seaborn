# Project 02: Data Visualization with Matplotlib & Seaborn

**Internship Track:** Data Science & AI — InternCircle  
**Tools Used:** Python 3, Pandas, Matplotlib, Seaborn, JupyterLab

## Project Overview
This project explores tipping behavior across 244 restaurant meals using Seaborn's `tips` dataset. All visualizations use insight-driven titles, clear axis units, zero-baseline bar charts, and a color-blind friendly palette (`colorblind` + `YlGnBu`).

## Visual Dashboard
![Restaurant Tipping Dashboard](tips_dashboard.png)

## Average Tip Comparison by Day & Meal Time
![Average Tips Bar Chart](tips_barchart_by_day_time.png)

## Key Takeaways
1. **Total Bill Distribution (Histogram):** Most restaurant bills cluster between **$10 and $25**, with a median bill of **$17.80** and a right-skewed tail up to **$50.81**.
2. **Tips by Day & Time (Bar & Box Plots):** Sunday yields the highest average tip (**$3.26**), while Saturday shows the widest spread with tip outliers reaching **$10.00**.
3. **Bill vs. Tip Trend (Scatter Plot):** Larger total bills strongly drive higher tips across both Lunch and Dinner service.
4. **Correlation Heatmap:** `total_bill` and `tip` have the strongest positive relationship (**r = 0.68**), followed by `total_bill` and party `size` (**r = 0.60**).

## How to Run
1. Install dependencies: `pip install pandas numpy matplotlib seaborn jupyter`
2. Open `Tips_Visualization_Project02.ipynb` in JupyterLab and run **Kernel > Restart Kernel and Run All Cells**.
