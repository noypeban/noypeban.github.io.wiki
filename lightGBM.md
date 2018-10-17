# Simple usage
## Classifier
```python
from lightgbm import LGBMClassifier
model = LGBMClassifier(n_jobs=-1,random_state=0,num_leaves=2**7-1,boosting_type="dart")
model.fit(X_train, y_train, eval_set=(X_test, y_test), eval_metric='mse',
        verbose=True, 
        early_stopping_rounds=10
       )
y_pred = model.predict(X_test)
```
## Regressor
```python
from lightgbm import LGBMRegressor
model = LGBMRegressor(n_jobs=-1,random_state=0,num_leaves=2**7-1,boosting_type="dart")
model.fit(X_train, y_train, eval_set=(X_test, y_test), eval_metric='mse',
        verbose=True, 
        early_stopping_rounds=10
       )
y_pred = model.predict(X_test)
```
# Parameters
## Instance

## Fit

# Use case
## Plot Feature Importance

## Plot Learning History

## Select Feature From Importance
