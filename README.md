# Diabetes Data Mining Project 🥼⛏️

This project explores the **Diabetes 130-Hospitals Dataset** (1999-2008) to uncover clinical insights and predict patient outcomes using advanced data mining techniques. The analysis covers the entire data science lifecycle, from Exploratory Data Analysis (EDA) to complex modeling using Clustering, Fuzzy Logic, and Genetic Algorithms.

## Project Overview

The primary objective is to analyze clinical records from 130 US hospitals to understand patient readmission patterns and resource intensity. The project implements a multi-faceted approach to data mining, integrating traditional clustering with intelligent systems.

## Key Tasks & Features

1.  **Data Selection & Inspection:** Analysis of 101,766 instances with 50 attributes, including demographics, diagnoses, and medications.
2.  **Exploratory Data Analysis (EDA):** Visualizing distributions, identifying missing values ('?'), and understanding feature correlations.
3.  **Data Preprocessing:** 
    - Handling missing data and clinical outliers.
    - Removing structurally non-readmittable cases (e.g., expired patients).
    - Feature encoding and scaling.
4.  **K-Medoids Clustering:** Robust clustering suitable for categorical medication features and clinical outliers.
5.  **Hierarchical Clustering:** Building dendrograms to understand patient groupings at different granularity levels.
6.  **Fuzzy Logic System:** Implementing a fuzzy inference system to predict a **"Resource Intensity Score"** based on lab procedures and hospital stay duration.
7.  **Genetic Algorithm (GA):** Utilizing GA for feature selection or parameter optimization within the large clinical feature space.
8.  **Integrated System Implementation:** Combining the above techniques into a cohesive analytical framework.

## Dataset

The project uses the **Diabetes 130-Hospitals Dataset** from the UCI Machine Learning Repository.
- **Instances:** 101,766
- **Attributes:** 50 (Numeric, Categorical, Ordinal)
- **Target:** Readmission status and Resource Intensity.

## Technologies Used

- **Python:** Core programming language.
- **Pandas & NumPy:** Data manipulation and numerical analysis.
- **Matplotlib & Seaborn:** Data visualization.
- **Scikit-learn & Scikit-extra:** Machine learning and K-Medoids implementation.
- **SciPy:** Hierarchical clustering and spatial distances.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/diabetes-data-mining.git
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Dataset Requirement:**
    Ensure `diabetic_data.csv` and `IDS_mapping.csv` are placed in the project directory.

## Results & Conclusion

The project demonstrates the power of combining traditional data mining with soft computing (Fuzzy Logic) and optimization (Genetic Algorithms) to handle complex, high-dimensional clinical data.

## License

This project is open-source and available under the [MIT License](LICENSE).
