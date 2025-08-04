# Support Vector Regression (SVR) with Python and R

This repository demonstrates Support Vector Regression (SVR) using two implementations: one in **Python** and the other in **R**. The goal is to predict salaries based on a person's level within a company using a non-linear regression model.

## 📁 Project Structure

```
├── Position_Salaries.csv               # Dataset used for both projects
├── support_vector_regression.ipynb     # Python implementation using scikit-learn
├── svr_r_version.R                     # R implementation using e1071
├── README.md                           # Project documentation
```

---

## 📊 Dataset

The dataset used (`Position_Salaries.csv`) contains two columns:
- **Level**: Position level (e.g., 1 to 10)
- **Salary**: Corresponding salary for the level

---

## 📌 Objective

Apply SVR to learn the non-linear relationship between position level and salary, and visualize the regression curve and prediction at level 6.5.

---

## 🧪 Requirements

### Python
- Python 3.x
- `numpy`
- `matplotlib`
- `pandas`
- `scikit-learn`

Install dependencies:
```bash
pip install numpy matplotlib pandas scikit-learn
```

### R
- R 4.x
- `e1071`
- `ggplot2`

Install R packages:
```R
install.packages("e1071")
install.packages("ggplot2")
```

---

## 🚀 How to Run

### Python Version
1. Open `support_vector_regression.ipynb` in Jupyter Notebook or any IDE.
2. Run all cells to train the SVR model and visualize results.

### R Version
1. Open `svr_r_version.R` in RStudio.
2. Run the entire script to:
   - Train the SVR model
   - Predict a new result at level 6.5
   - Visualize the regression curve

---

## 📈 Output

Both scripts will produce a plot showing:
- Red dots: Actual salary data points
- Blue curve: SVR prediction curve
- An estimated salary prediction for level **6.5**

---

## 🧠 Concepts Covered

- Support Vector Machines for regression (`SVR`)
- Radial Basis Function (RBF) kernel
- Non-linear modeling
- Data visualization with `matplotlib` (Python) and `ggplot2` (R)
