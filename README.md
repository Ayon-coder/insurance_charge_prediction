# Insurance Cost Prediction 🏥💰

## Project Overview
This project implements **Linear Regression from scratch** to predict individual medical insurance costs. The goal is to understand the mathematics behind gradient descent by building the algorithm manually and comparing its performance against the industry-standard `scikit-learn` implementation.

## Key Features
- **Custom Gradient Descent**: A manual implementation of the optimization algorithm to find the best-fit line.
- **Feature Engineering**: 
    - Log-transformation of the target variable (`charges`) to normalize the distribution.
    - One-Hot Encoding for categorical variables (`sex`, `smoker`, `region`).
    - StandardScaler implementation from scratch for feature scaling.
- **Model Comparison**: Side-by-side visualization and $R^2$ score comparison between the custom model and `sklearn.linear_model.LinearRegression`.

## Dataset
The dataset (`insurance.csv`) contains medical information for 1,338 individuals.

| Column | Description |
| :--- | :--- |
| `age` | Age of primary beneficiary |
| `sex` | Insurance contractor gender (female, male) |
| `bmi` | Body mass index ($kg / m^2$) |
| `children` | Number of children covered by health insurance |
| `smoker` | Smoking status (yes, no) |
| `region` | Residential area in the US (northeast, southeast, southwest, northwest) |
| `charges` | Individual medical costs billed by health insurance |

## Installation & Usage

1. **Prerequisites**: Ensure you have Python installed with the following libraries:
   ```bash
   pip install pandas numpy matplotlib scikit-learn
   ```

2. **Run the Notebook**:
   Open `insurance_cost_prediction.ipynb` in Jupyter Notebook or VS Code and run all cells.

## Project Structure
```text
.
├── insurance.csv                   # The dataset
├── insurance_cost_prediction.ipynb # Main analysis and implementation notebook
└── README.md                       # Project documentation
```

## Results
The custom Gradient Descent implementation achieves an $R^2$ score nearly identical to Scikit-Learn's implementation, validating the correctness of the manual algorithm. Visualizations at the end of the notebook confirm a strong correlation between the predictions of both models.
