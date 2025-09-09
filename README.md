#  Predicting Effective Porosity from Well Logs in JAY FIELD Using Machine Learning


This project uses machine learning techniques in python to predict the **effective porosity (PHIE)** log curve using other available well logs from **JAY 1, JAY 2, and JAY 3 wells** of JAY FIELD, NIGER DELTA NIGERIA.

---

##  Dataset Description
- **Source**: LAS files from JAY FIELD wells
- **Logs used**:
  - GR (Gamma Ray)
  - RES (Resistivity, log-transformed)
  - RHOB (Bulk Density)
  - NEU (Neutron Porosity)
  - PHIE (Effective Porosity — target variable)

---

##  Workflow Summary

### 1. **Data Loading & Preprocessing**
- LAS files loaded using `petrolib`
- Renamed columns for consistency
- Visualized logs using `plotLogs`
- Filtered depths to remove missing values
- Merged data from all three wells
- Log-transformed resistivity values
- Standardized features using `StandardScaler`

### 2. **Data Splitting**
- **Training**: JAY 2
- **Validation**: JAY 3
- **Testing**: JAY 1

### 3. **Modeling**
- Trained **ExtraTreesRegressor** as the primary model
- Saved and reloaded model using `pickle`
- Compared performance with:
  - `RandomForestRegressor`
  - `XGBRegressor` (XGBoost)

### 4. **Evaluation Metrics**
- **R² Score**: Measures how well predictions match actual values
- **RMSE**: Quantifies prediction error magnitude

---

##  Results

| Model                  | R² Score | RMSE     |
|------------------------|----------|----------|
| ExtraTreesRegressor    | 0.91     | Low      |
| RandomForestRegressor  | 0.89     | Moderate |
| XGBRegressor           | 0.87     | Moderate |

- **ExtraTreesRegressor** gave the best performance.
- Visual comparison of predicted vs. actual PHIE log confirms model reliability.

---

##  Technologies Used
- Python
- Pandas, NumPy, Matplotlib
- Scikit-learn
- XGBoost
- Petrolib (for LAS file handling and log plotting)

---


