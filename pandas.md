# column
## select by dtype
```python
X.select_dtypes(include='object').columns
```
## get column number
```python
df.columns.get_loc('age')
```
## filter 
```python
targets = list(df.filter(like='winPlacePerc').columns)
```

# dtype
## Change dtype
```python
data['matchType'] = data['matchType'].astype('category')
```
# submit
```python
df.to_csv('submission.csv', index=False)
```