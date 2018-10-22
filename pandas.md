# column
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

