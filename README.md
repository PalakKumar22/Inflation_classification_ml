# Inflation_classification_ml
Predicting high vs low inflation across 76 countries using Logistic Regression, Decision Tree and Random Forest on World Bank data. AI &amp; ML bootcamp capstone

# Predicting High vs Low Inflation with Machine Learning

Capstone project, AI & ML bootcamp conducted by Sidharth Jain, CFA.

## Research question
Can a country's income, trade openness and unemployment predict whether its
average inflation over 2012-2025 was high (above 5%) or low?

## Data
World Bank World Development Indicators (WDI), accessed 19/12/2026.
76 countries (17 high-inflation, 59 low-inflation).

## Methods
Logistic Regression, Decision Tree, Random Forest (scikit-learn); 75/25
stratified split; training-set median imputation; class-weight balancing;
5-fold cross-validation.

## Results (test set, 19 countries)
| Model | Accuracy | Precision | Recall | F1 | CV F1 | Errors |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.684 | 0.400 | 1.000 | 0.571 | 0.567 | 6 |
| Decision Tree | 0.632 | 0.364 | 1.000 | 0.533 | 0.563 | 7 |
| Random Forest | 0.947 | 1.000 | 0.750 | 0.857 | 0.624 | 1 |

![Confusion matrices](confusion_matrices.png)


## How to run
Open the notebook in Google Colab, upload the four Excel files, and run all cells.

## Paper
See White paper.pdf`.

## Limitations
Small sample, three predictors, averaged cross-section, 5% threshold is a
modelling choice, associations not causal effects.

## Acknowledgements
Used Claude (Anthropic) as a coding and writing assistant for debugging and
drafting. Modelling choices and interpretation are my own.

## Data sources

All data come from the World Bank, World Development Indicators (WDI):
https://databank.worldbank.org/source/world-development-indicators
(accessed 19/12/2026).

| Variable | WDI series | Code |
|---|---|---|
| Inflation (target) | Inflation, consumer prices (annual %) | FP.CPI.TOTL.ZG |
| GDP per capita | [name from your file] | [code from your file] |
| Trade openness | Trade (% of GDP) | NE.TRD.GNFS.ZS |
| Unemployment | [name from your file] | [code from your file] |

Period used: average of 2012-2025 for each country.
Files: the four Excel files are the raw WDI downloads, and final_dataset.csv is the
cleaned dataset (76 countries) used in the models.
