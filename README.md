# Anomaly Detection System Design Projects

A central index for anomaly detection studies, from unsupervised baselines to alert-budget policies. The project tracks below are planned; no dataset has been validated yet, so there are no reported model results.

## System design overview

The diagram is a reference architecture, not an implemented service.

```mermaid
flowchart LR
    A["Events and time-series observations"] --> B["Ingest, validate and time-align"]
    B --> C["Versioned observations and features"]
    C --> D["Fit unsupervised or seasonal baseline"]
    D --> E["Anomaly scores and residuals"]
    C --> E
    E --> F["Validation: select alert-budget threshold"]
    F --> G["Score incoming observations"]
    G --> H["Threshold, deduplicate and prioritize alerts"]
    H --> I["Analyst review"]
    I --> J["Delayed labels and feedback"]
    J --> K["Monitor recall, alert rate and drift"]
    G --> K
    K --> L["Re-evaluate and retrain"]
    L --> D
```

## Project tracks

| ID | Project | Question | Planned method | Status |
|---|---|---|---|---|
| AD01 | Isolation Forest baseline | What does a standard unsupervised detector achieve on labelled tabular data? | Isolation Forest scores evaluated against held-out labels | Planned; dataset not selected |
| AD02 | Density-detector benchmark | Can density-based detectors outperform Isolation Forest on the same split? | Local Outlier Factor and one-class SVM, compared on identical data and metrics | Planned; dataset not selected |
| AD03 | Time-series residual detection | Can seasonal-baseline residuals flag labelled anomaly periods? | STL or rolling-median baseline with robust residual z-scores | Planned; dataset not selected |
| AD04 | Alert-budget policy | Which score threshold meets an alert budget while retaining useful recall? | Select threshold on validation data, report once on test data | Planned; dataset not selected |

## Evaluation and data rules

- Use real observations with a documented binary anomaly label; never use labels to fit unsupervised detectors.
- Verify the source, license, dataset identifier, and label definition before use. Do not commit raw datasets.
- Use time-ordered splits for dated data; otherwise use a stated stratified split.
- Report PR-AUC as the primary metric, plus recall at a fixed alert rate and a confusion matrix at the chosen threshold.
- Fix random seeds, keep train/validation/test roles separate, and add tests for reusable scoring or threshold logic.
- Every study should include a reproducible notebook and a README stating the decision supported and one limitation.

The first release is intentionally an index only. Project repositories and results will be linked here after a real, licensed dataset is validated.