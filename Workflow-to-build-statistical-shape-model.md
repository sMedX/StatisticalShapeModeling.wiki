**Extract surfaces from labeled binary images**
```
ssm-extract-surface --config config.ini
```

**Align shapes**
```
ssm-align-surfaces --config config.ini
```

**Build reference shape to establish correspondence**
```
ssm-build-reference --config config.ini
```

**Establish correspondence between shapes using refernce shape**
```
ssm-establish-correspondence --config config.ini
```

**Build PCA-based statistical shape model**
```
ssm-build-shapemodel --config config.ini
```

**Perform cross validation test**
```
ssm-cross-validation --config config.ini
```

**Compute specificity for built shape model**
```
ssm-specificity  --config config.ini
```