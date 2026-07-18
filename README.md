**fairness face recognition**

## Overview

This project presents a fairness evaluation framework for face verification using the **FaceNet-512** model on the **DemogPairs** dataset. The objective is to investigate whether the model performs consistently across different demographic groups and to analyze the impact of demographic-specific threshold adjustment on fairness.

The framework evaluates fairness using global, demographic-wise, and intersectional analyses.

---

## Objectives

- Evaluate FaceNet-512 for face verification.
- Generate genuine and impostor face pairs.
- Extract 512-dimensional face embeddings.
- Compute cosine similarity scores.
- Evaluate biometric performance.
- Analyze fairness across gender, ethnicity, and intersectional groups.
- Compare global and demographic-specific thresholds.
- Study challenging verification cases through hard impostor pair analysis.

---

## Dataset

**Dataset:** DemogPairs

The dataset contains facial images with demographic annotations.

### Demographic Groups

**Ethnicity**
- Asian
- Black
- White

**Gender**
- Male
- Female

Balanced genuine and impostor pairs are generated for fair evaluation across demographic groups.

> **Note:** The DemogPairs dataset is used for academic and research purposes. Please obtain the dataset from the original source if required.

---

## Project Structure

```text
fairness_face_recognition/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── metadata/
│
├── pairs/
│   ├── genuine_pairs.csv
│   ├── impostor_pairs.csv
│   └── final_pairs.csv
│
├── embeddings/
│
├── results/
│   ├── metrics/
│   ├── plots/
│   └── reports/
│
├── notebooks/
│   ├── 01_dataset_analysis.ipynb
│   ├── 02_embedding_extraction.ipynb
│   ├── 03_performance_evaluation.ipynb
│   └── 04_fairness_analysis.ipynb
│
├── report/
│   └── final_report.pdf
│
├── README.md
├── requirements.txt
├── LICENSE
```

---

## Methodology

The project follows the workflow below:

1. Dataset preprocessing
2. Metadata processing
3. Genuine and impostor pair generation
4. Face embedding extraction using FaceNet-512
5. Cosine similarity computation
6. Global biometric performance evaluation
7. Fairness evaluation across demographic groups
8. Threshold sensitivity analysis
9. Group-specific threshold optimization
10. Hard impostor pair analysis

---

## Performance Metrics

The following biometric metrics are evaluated:

- Accuracy
- False Match Rate (FMR)
- False Non-Match Rate (FNMR)
- True Accept Rate (TAR)
- Equal Error Rate (EER)
- ROC Curve
- DET Curve

---

## Fairness Metrics

The fairness analysis includes:

- Gender-wise evaluation
- Ethnicity-wise evaluation
- Intersectional evaluation
- Maximum FMR Gap
- Maximum FNMR Gap
- Worst-group Accuracy
- Standard Deviation of Accuracy
- Equalized Odds Gap

---

## Threshold Analysis

The project compares:

- Global Threshold
- Group-specific Thresholds

to evaluate the trade-off between biometric performance and demographic fairness.

---

## Hard Impostor Pair Analysis

The project investigates the **Top 10 Hard Impostor Pairs**, which are non-matching face pairs with the highest cosine similarity scores.

This analysis helps identify challenging verification cases that are most likely to produce false matches and provides additional insight into demographic fairness.

The analysis includes:

- Ranking impostor pairs by cosine similarity score
- Visualization of the Top 10 Hard Impostor Pairs
- Interpretation of their impact on false match errors

---

## Results

The evaluation demonstrates that FaceNet-512 achieves strong overall verification performance while exhibiting measurable demographic disparities.

The project includes:

- Global biometric performance evaluation
- Gender-wise analysis
- Ethnicity-wise analysis
- Intersectional fairness analysis
- Threshold sensitivity analysis
- Global vs Group-specific threshold comparison
- Hard impostor pair analysis
- Comprehensive fairness evaluation and discussion

---

## Technologies Used

- Python
- Google Colab
- DeepFace
- FaceNet-512
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Report

A detailed research-style report describing the methodology, experiments, analysis, and conclusions is available in the **report/** directory.

---

## Future Improvements

Possible extensions of this project include:

- Evaluation using ArcFace and AdaFace
- Experiments on RFW and BFW datasets
- Bias-aware model training
- Cross-dataset fairness evaluation
- Interactive fairness dashboard

---

## License

This project is released under the **MIT License**.

---

## Acknowledgements

- FaceNet (Schroff et al., CVPR 2015)
- DeepFace Library
- DemogPairs Dataset

---

## Author

**Vidhi**

B.Tech Student

Face Recognition Fairness Evaluation Project
