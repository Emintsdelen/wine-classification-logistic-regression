# Wine Classification with Logistic Regression

This is my first mini project in my journey into machine learning. I built a supervised classification model using Logistic Regression to predict wine classes based on their chemical properties.

The purpose of this project is to practice the fundamentals of machine learning, from preparing a dataset to training a model and evaluating its performance.

## Dataset

The Wine dataset contains 178 samples, 13 numerical features and three wine classes. The features include alcohol content, magnesium, flavanoids and color intensity.

## Workflow

- Load the CSV dataset with pandas.
- Separate the input features and target labels.
- Split the dataset into training (80%) and testing (20%) sets using stratified sampling.
- Standardize the features and train a Logistic Regression model using a scikit-learn pipeline.
- Evaluate the model using accuracy and a confusion matrix.

## Results

The model achieved **97.2% test accuracy**, correctly classifying 35 out of 36 test samples.

| Actual / Predicted | Class 0 | Class 1 | Class 2 |
| --- | ---: | ---: | ---: |
| Class 0 | 12 | 0 | 0 |
| Class 1 | 0 | 14 | 0 |
| Class 2 | 0 | 1 | 9 |

## Technologies

- Python
- pandas
- scikit-learn
- Jupyter Notebook

## Getting Started

Install the dependencies:

```bash
pip install pandas scikit-learn notebook
```

Place `wine_classification.csv` in the same directory as the notebook. Open `wine_classification.ipynb` in Jupyter and run the cells. Run the cell defining `X` and `y` before executing `print(X.shape)`.

## Author

Emin Taşdelen
