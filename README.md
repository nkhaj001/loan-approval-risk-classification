# Loan Approval Risk Classification

A statistical classification analysis predicting loan approval and credit 
risk using multiple machine learning methods, implemented in R.

## Overview

This project applies and compares a range of classification and clustering 
approaches to a large loan approval dataset, with the goal of predicting 
loan acceptance and assessing borrower risk. Conducted collaboratively with 
a team of four researchers, each applying independent methodologies to the 
same dataset, allowing for direct comparison of model performance across 
approaches.

## Methodology

- **SVM (Support Vector Machine):** Tested multiple kernels; linear kernel 
  yielded the best performance at 99% accuracy. Due to the size of the 
  dataset, the data was split into four batches for training, which may 
  introduce some variance in results.
- **QDA (Quadratic Discriminant Analysis):** Initial runs were unstable due 
  to collinearity among numerical variables. Two collinear variables were 
  omitted to stabilize the model, yielding 98% accuracy.
- **Neural Network (reference):** Due to time constraints, a pre-trained 
  neural network sourced from Kaggle was used as a benchmark comparison, 
  achieving 99% accuracy.
- **Additional methods** were applied by collaborating team members for 
  cross-method comparison.

## Tools & Libraries

- **Language:** R
- **Libraries:** e1071 (SVM), ggplot2 (visualization), MASS (QDA), caret 
  (model training & evaluation), dplyr (data manipulation)

## Key Findings

- Linear SVM achieved the highest accuracy at 99%, though batch splitting 
  due to dataset size introduces a potential source of result variance.
- QDA achieved 98% accuracy after addressing multicollinearity by omitting 
  two numerical variables.
- Neural network benchmark (Kaggle) matched SVM at 99% accuracy
- Collaborative comparison across methods provided a broader view of 
  model performance tradeoffs on this dataset.

## Files

- `M502BFinalProjectReport.pdf` — full technical report including methodology, 
  findings, and code appendix
- `M502B Project Presentation.pdf` — visual summary of findings 
  and model comparisons across all team methods

## Context

This project was completed collaboratively as part of graduate coursework 
in Computational Applied Mathematics at California State University, 
Fullerton (Fall 2024).
