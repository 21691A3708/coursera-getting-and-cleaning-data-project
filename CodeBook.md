# Code Book for Getting and Cleaning Data Project

## Transformations
1. Merged training and test datasets.
2. Extracted only mean and standard deviation measurements.
3. Replaced activity IDs with descriptive names (WALKING, etc.).
4. Labeled the dataset with descriptive variable names.
5. Created a second tidy dataset with the average of each variable.

## Variables
* subject: ID of the subject (1 to 30)
* activity: Type of activity performed
* Measurements: Averaged values for each feature (mean and std only)