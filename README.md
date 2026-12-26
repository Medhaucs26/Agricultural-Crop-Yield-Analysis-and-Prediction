# Agricultural-Crop-Yield-Analysis-and-Prediction
Github deliverables of the project
# Agricultural Crop Yield Analysis and Prediction

A data science project by **Medha (team lead), Hasini, Arthi and Satyam**
(Skill Lab, final review, November 2026).

## Business problem
Crop yield is hard to forecast because it depends on many interacting
environmental and farming factors. This project analyses one million crop
records to find which factors are associated with yield, and compares
regression models that predict yield in tons per hectare.

## Dataset
Kaggle *Agriculture Crop Yield* (`crop_yield.csv`): 1,000,000 rows and 10
columns (region, soil type, crop, rainfall, temperature, fertilizer used,
irrigation used, weather condition, days to harvest, yield).
See `data/README.md` for the download link.

## Workflow
Business problem -> understand data -> data quality check -> data cleaning ->
EDA -> correlation -> outlier analysis -> visualization -> modelling ->
insights -> recommendations.

## Key findings
- 231 impossible negative yields were removed (all in the driest records with
  no fertilizer or irrigation); 999,769 rows remain.
- Crop, region, soil type and weather barely change average yield
  (group gaps of at most 0.012 tons/ha).
- Rainfall is the strongest factor (r = 0.76). Fertilizer (r = 0.44) and
  irrigation (r = 0.35) add to yield almost additively: 3.31 tons/ha with
  neither, 6.00 with both. Temperature is weak (r = 0.09); days to harvest
  has no effect.
- The only IQR outliers are 28 high yields (9.58 to 9.96 tons/ha), all with
  fertilizer, irrigation and high rainfall.
- The data appears simulated, so findings describe this dataset and may not
  hold on real farms.

## Model results
| Model | R2 | MAE (tons/ha) | RMSE (tons/ha) |
|---|---|---|---|
| Linear Regression (best) | 0.9139 | 0.3961 | 0.4967 |
| Gradient Boosting | 0.9134 | 0.3972 | 0.4983 |
| Random Forest | 0.9108 | 0.4032 | 0.5056 |

Trained on a 200,000-row sample with an 80/20 train-test split.

## Repository structure
```
crop-yield-analysis/
  data/             dataset notes (download link)
  notebooks/        crop_yield_analysis.ipynb
  visualizations/   charts from the notebook
  reports/          final report, presentation, model_results.csv
  README.md
  requirements.txt
```

## How to run
1. Upload `crop_yield.csv` to Google Drive at `CropYield_Project/01_Data/raw/`.
2. Open `notebooks/crop_yield_analysis.ipynb` in Google Colab and choose
   *Runtime > Run all* (about 10 minutes).
3. To run locally, install `requirements.txt` and change the `BASE` path in
   the first cell.

## Limitations
The data looks simulated, there are no year, location, pesticide or
soil-chemistry fields, models used a 200,000-row sample, and the results
show association, not causation.

## Team
Medha (data cleaning, integration), Hasini (yield-pattern EDA),
Arthi (climate and input EDA), Satyam (modelling).
