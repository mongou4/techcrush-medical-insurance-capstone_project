# Medical Insurance Cost Prediction — TechCrush Cohort 9 Capstone (Group 4)

## 1. Problem Statement
Medical insurance costs vary widely across individuals depending on age, lifestyle, body mass index (BMI), family size, and region. An insurance provider needs a reliable way to estimate a customer's annual medical charges and understand which factors drive higher costs so it can set fair pricing and design targeted wellness incentives.

**Who uses this solution:** Insurance pricing analysts, underwriting teams, and business decision-makers looking for clear, data-backed guidance on risk and customer pricing.

## 2. Dataset
- **Source:** [Medical Cost Personal Datasets (Kaggle)](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Size:** 1,338 raw records and 7 columns (`age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges`)
- **Target Variable:** `charges` (annual individual medical costs billed by health insurance, in USD)
- **Data Cleaning:** 0 missing values and 0 invalid domain values were found; 1 exact duplicate row was removed, leaving **1,337 clean records**.

## 3. Team Members

The project was completed by the following team members:

1. **Mongou Loic** — GitHub: [@mongou4](https://github.com/mongou4)
2. **Ukwuani Emmanuel Izuchukwu** — GitHub: [@macbenson](https://github.com/macbenson)
3. **Leticia** — GitHub: [@noonooleticia-png](https://github.com/noonooleticia-png)
4. **Lonimi** — GitHub: [@oluwalonimi-tech](https://github.com/oluwalonimi-tech)
5. **Anyanwu Thaddeus Onyemaechi** — GitHub: [@Thaddeus2505](https://github.com/Thaddeus2505)
6. **Njimogu Oluchi Joy** — GitHub: [@Joyousjoy21](https://github.com/Joyousjoy21)
7. **Eseoghene** — GitHub: [@thjosephisrael](https://github.com/thjosephisrael)
8. **Precious Chukwudi** — GitHub: [@preciousc487-eng](https://github.com/preciousc487-eng)
9. **Abisola Salami** — GitHub: [@phenomenabisola](https://github.com/phenomenabisola)
10. **Tiana’s Lure** — GitHub: [@christiana-techpro](https://github.com/christiana-techpro)
11. **Umar Imran** — GitHub: [@imranumarmansur](https://github.com/imranumarmansur)

## 4. Approach
1. **Problem Framing:** Framed annual medical charge estimation as a supervised regression task evaluated with $R^2$, Mean Absolute Error (MAE), and RMSE.
2. **Exploratory Data Analysis (EDA):** Checked data quality, target skewness, univariate distributions, and bivariate relationships against `charges`.
3. **Leak-Free Feature Engineering:** Split the data into 80% training (`1,069` rows) and 20% holdout test (`268` rows) sets (`random_state = 42`) before engineering `obese_smoker` (`smoker == "yes"` and `bmi >= 30`).
4. **Model Benchmarking & Validation:** Compared Baseline Linear Regression, Linear Regression + `obese_smoker`, and Random Forest Regressor using 5-fold cross-validation on the training set and final evaluation on the unseen test set.

## 5. Main Results

| Model | 5-Fold CV R² (Train) | Test R² | Test MAE | Test RMSE |
| --- | :---: | :---: | :---: | :---: |
| Linear Regression (Baseline) | 0.723 | 0.807 | $4,177 | $5,956 |
| **Linear Regression + `obese_smoker` (Winner)** | **0.844** | **0.906** | **$2,392** | **$4,163** |
| Random Forest Regressor (`300` trees, `max_depth=6`) | 0.840 | 0.902 | $2,397 | $4,245 |

- **Smoking is the dominant cost driver:** Smokers have a median charge of **$34,456** (mean **$32,050**), compared to **$7,346** (mean **$8,441**) for non-smokers.
- **Compounding smoker–obesity effect:** In the winning linear model, a smoker with `BMI >= 30` carries an estimated **+$32,747/year** (`$13,292` smoking base + `$19,455` interaction), compared to **+$13,292/year** for a smoker with `BMI < 30`.
- **Steady age progression:** Each additional year of age adds approximately **+$259/year** (~$2,592 per decade), while `sex`, `region`, and `children` have minor standalone effects.
- **Scope & Limitations:** Results reflect statistical associations in this dataset rather than clinical causation; extreme bills above $50,000 are underpredicted because chronic diagnoses and medical history are not recorded.

## 6. Repository Structure

```text
.
├── README.md
├── requirements.txt
├── data/
│   └── insurance.csv
├── notebooks/
│   └── 00_master_capstone.ipynb    # Master end-to-end analysis notebook
└── figures/                        # Saved high-resolution EDA & diagnostic charts
