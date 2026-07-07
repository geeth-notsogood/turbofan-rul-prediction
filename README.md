# Turbofan Engine RUL Prediction

Predictive maintenance model that estimates the Remaining Useful Life (RUL)
of jet engines from multivariate sensor data, using the NASA C-MAPSS
turbofan degradation dataset (FD001, 100 engines).

## Approach
- Dropped constant/uninformative sensors (7 of 21) based on variance
- Capped RUL at 125 cycles — sensors only reveal degradation near end of life
- Split train/test **by engine** (80/20) to prevent data leakage
- Random Forest regressor (scikit-learn)

## Results
**MAE: 12.5 cycles** on engines the model has never seen.

![Predicted vs actual](pred_vs_actual.png)

The model is most accurate at low RUL — exactly when maintenance
decisions matter most.

![Sensor importance](sensor_importance.png)

Sensor 11 dominates, consistent with its visible drift during data
exploration.

## Data
Download the C-MAPSS dataset from the NASA Prognostics Data Repository
and place train_FD001.txt in the project folder. (Not included here to
respect NASA's distribution terms.)

## Next steps
- Rolling-window features to capture degradation trends
- Gradient boosting comparison
- Extend to FD002-FD004 (multiple operating conditions)
