# Predicting Bank Term Deposit Subscriptions Using Machine Learning

## Project overview

This project uses supervised machine learning to investigate whether a bank customer is likely to subscribe to a term deposit. It uses the Bank Marketing dataset from the UCI Machine Learning Repository and compares several classification models.

The target variable is `y`, which records whether a customer subscribed (`yes`) or did not subscribe (`no`).

## Dataset

- **Name:** Bank Marketing dataset (`bank-full.csv`)
- **Source:** UCI Machine Learning Repository
- **DOI:** https://doi.org/10.24432/C5K306
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Rows:** 45,211
- **Columns:** 17, including the target variable

The `duration` feature was excluded from the main predictive model because call duration is only known after a customer has been contacted.

## Project structure

```text
Bank_Marketing_ML_Project/
├── Dataset/
│   └── bank-full.csv
├── Notebooks/
├── Reports/
│   └── Bank_Marketing_ML_Report.docx
├── Results/
│   ├── subscription_distribution.png
│   ├── model_comparison.png
│   ├── tuned_confusion_matrix.png
│   └── feature_importance.png
├── 01_Data_Exploration.ipynb
└── README.md
```

The notebook is currently in the main project folder, rather than inside `Notebooks`. It is intentionally shown there because the notebook uses relative paths from the project root.

## Models used

The project compares these classification models:

1. Dummy Classifier (baseline)
2. Logistic Regression
3. Decision Tree
4. Random Forest

The Random Forest model was also tuned using GridSearchCV with three-fold cross-validation.

## Evaluation

The models were evaluated using accuracy, precision, recall and F1-score. The dataset has fewer `yes` examples than `no` examples, so accuracy was not considered on its own.

The data was split into training and testing sets using an 80:20 stratified split. A random state of 42 was used to make the split reproducible.

## Requirements

The notebook uses Python and the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

Install the required libraries with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to run the project

1. Extract the project folder if it has been provided as a ZIP file.
2. Open a terminal and change directory to the `Bank_Marketing_ML_Project` folder.
3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `01_Data_Exploration.ipynb` from the project root.
5. Run the notebook cells from top to bottom.

Keep the `Dataset` and `Results` folders in their existing locations because the notebook uses relative paths to read the dataset and save figures.

## Results

The `Results` folder contains the visualisations generated during the analysis:

- Subscription distribution
- Comparison of the initial classification models
- Confusion matrix for the tuned Random Forest
- Feature importance for the tuned Random Forest

## Reproducibility

The notebook contains the code used for data exploration, preprocessing, model training, evaluation and visualisation. The training/testing split uses `random_state=42`.

## References

Moro, S., Rita, P. and Cortez, P. (2014) *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306.

Moro, S., Cortez, P. and Rita, P. (2014) 'A data-driven approach to predict the success of bank telemarketing', *Decision Support Systems*, 62, pp. 22–31. https://doi.org/10.1016/j.dss.2014.03.001.

Pedregosa, F. et al. (2011) 'Scikit-learn: Machine learning in Python', *Journal of Machine Learning Research*, 12, pp. 2825–2830. https://jmlr.org/papers/v12/pedregosa11a.html.
