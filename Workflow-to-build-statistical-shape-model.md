1. ### Extract surfaces from labeled binary images
ssm-extract-surface --config config.ini

2. ### Align shapes 
ssm-align-surfaces --config config.ini

3. ### Build reference shape to establish correspondence
ssm-build-reference --config config.ini

4. ### Establish correspondence between shapes using refernce shape
ssm-establish-correspondence --config config.ini

5. ### Build PCA-based statistical shape model
ssm-build-shapemodel --config config.ini

6. ### Perform cross validation test
ssm-cross-validation --config config.ini

7. ### Compute specificity for built shape model
ssm-specificity  --config config.ini
