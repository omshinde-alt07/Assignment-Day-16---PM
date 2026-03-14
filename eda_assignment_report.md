# EDA Assignment Report

Dataset: **eda_assignment_data.csv**\
Rows: \~1200\
Columns: 10 mixed-type variables

------------------------------------------------------------------------

# Part A --- Exploratory Data Analysis

## Distribution Plots

### Histogram + KDE (Feature 1)

Insight: 1. Describe skewness or symmetry of the distribution. 2.
Identify potential outliers or heavy tails.

### Histogram + KDE (Feature 2)

Insight: 1. Describe how spread compares to Feature 1. 2. Mention
whether distribution appears normal or skewed.

### Histogram + KDE (Feature 3)

Insight: 1. Identify clusters or multimodal behaviour. 2. Mention
potential transformations (log, sqrt) if skewed.

------------------------------------------------------------------------

## Relationship Plots

### Scatter Plot with Regression (Feature A vs Feature B)

Insight: 1. Identify positive, negative, or weak relationship. 2.
Mention if regression line indicates strong predictive relationship.

### Scatter Plot with Regression (Feature A vs Target)

Insight: 1. Explain direction and strength of correlation. 2. Mention
possible business interpretation.

------------------------------------------------------------------------

## Correlation Heatmap

Insight: 1. Identify the strongest positive correlation pair. 2.
Identify any near‑zero correlations indicating independence.

------------------------------------------------------------------------

## Box Plot (Metric across Categories)

Insight: 1. Compare medians across categories. 2. Identify which
category shows highest variability or outliers.

------------------------------------------------------------------------

# Part B --- Plotly Interactive Charts

Charts recreated using Plotly Express and exported as HTML.

Interactive advantages: 1. Ability to hover to see precise values. 2.
Ability to zoom to detect clusters or outliers.

Files: - interactive_histogram.html - interactive_scatter.html -
interactive_box.html

------------------------------------------------------------------------

# Part C --- Interview Ready

## Q1 --- Violin Plot vs Box Plot

A violin plot combines a box plot with a kernel density estimate.\
It shows the **full distribution shape**, revealing multimodal patterns
or density peaks that a box plot hides.

------------------------------------------------------------------------

## Q2 --- Function: plot_numerical_eda(df)

Produces histogram, box plot, and QQ plot for every numeric column and
saves output as **eda_numerics.png**.

------------------------------------------------------------------------

## Q3 --- Chart Critique

### (a) 3D Pie Chart with 12 Segments

Problem: Hard to compare slice sizes and 3D distorts perception.\
Better: Sorted horizontal bar chart.

### (b) Line Chart for Unordered Categories

Problem: Line charts imply continuity.\
Better: Bar chart or dot plot.

### (c) Scatter Plot with 500k Points

Problem: Severe overplotting hides structure.\
Better: Hexbin plot or density scatter plot.

------------------------------------------------------------------------

# Part D --- AI Augmented Task

Prompt: "Generate a complete Python EDA script for a retail sales
dataset. Include distributions, correlations, time trends, category
comparisons, and one unusual chart."

Evaluation: 1. Check axis labels and titles. 2. Confirm charts
communicate insights clearly. 3. Ensure unusual chart (e.g., treemap or
radar) actually adds insight.

Portfolio improvement suggestions: - Use consistent theme/style. - Add
statistical annotations. - Include short written insights for each
figure.
