# Smartphone Sensor Data Cleaning Pipeline (UCI HAR)

An R pipeline that turns the raw UCI Human Activity Recognition (HAR) dataset into a tidy, analysis-ready table. The raw data is spread over many text files, split into training and test sets, and coded with numeric IDs. The pipeline downloads, merges, labels and summarises it in one reproducible script.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120)

## Pipeline steps (`run_analysis.R`)
1. **Extract:** download the dataset archive and unzip it.
2. **Load:** read the feature names, activity labels, and training and test measurements with their subject IDs.
3. **Merge:** combine the training and test sets into one dataset.
4. **Select:** keep only the mean and standard-deviation measurements.
5. **Label:** replace numeric activity codes with descriptive names (walking, sitting, …) and clean the variable names.
6. **Aggregate:** produce a second tidy dataset with the average of each variable for each subject and activity.

## Output
- A tidy dataset: one row per subject × activity, one column per measurement.
- `code book.txt` describes every variable, its units and the transformations applied.

## How to run
```r
source("run_analysis.R")
```
The script downloads the data itself (about 60 MB). Requires R with `dplyr`.

## Why it matters
This is a small, real-world **ETL** workflow: extract from a raw source, transform with clear and documented rules, and load into a clean, documented output, with every step reproducible from one script.

**Tools:** R · dplyr
