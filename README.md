# Udemy Statistical Analysis

A statistical inference project analyzing course pricing data from Udemy, comparing prices between Web Development and Business Finance courses.

## Overview

This project performs statistical analysis on a sample of Udemy course data to investigate differences in pricing between two course subjects: Web Development and Business Finance. The analysis includes descriptive statistics, hypothesis testing, and confidence intervals.

## Dataset

The project uses a sample dataset from Udemy courses, accessed via:
```
https://course-resources.minerva.edu/uploaded_files/mu/00294344-8770/udemy-courses-sample.csv
```

The dataset contains information about various Udemy courses including:
- Course ID and title
- Price and payment status
- Number of subscribers and reviews
- Course level and content duration
- Subject category

## Analysis Components

### 1. Descriptive Statistics
- Summary statistics for both Web Development and Business Finance course prices
- Includes count, mean, median, mode, range, and standard deviation
- Visual comparison using histograms

### 2. Difference of Means Test
- Statistical significance test comparing mean prices between the two subject categories
- Calculates t-statistic, p-value, and Cohen's d (effect size)
- Uses two-tailed test with conservative degrees of freedom

### 3. Confidence Intervals
- 95% confidence intervals for individual subject means
- Confidence interval for the difference between means

## Key Findings

The analysis compares pricing distributions between Web Development and Business Finance courses, examining:
- Whether there is a statistically significant difference in average prices
- The practical significance (effect size) of any observed differences
- Confidence intervals for population parameters

## Technologies Used

- **Python 3**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **SciPy**: Statistical functions and tests
- **Matplotlib**: Data visualization

## Usage

1. Install required dependencies:
```bash
pip install pandas numpy scipy matplotlib
```

2. Open and run the Jupyter notebook:
```bash
jupyter notebook FA50_Statistical_Inference.ipynb
```

3. The notebook will automatically download the dataset and perform all analyses.

## Project Structure

```
udemy-statistical-analysis/
├── README.md
└── FA50_Statistical_Inference.ipynb
```

## References

This project was developed as part of FA50 (Statistical Inference) coursework, with code references from:
- FA50 Session 13.2 Pymonia Investigation Workbook
- FA50 Session 11.1 Money Spent on Groceries Workbook

## License

This project is for educational purposes.

