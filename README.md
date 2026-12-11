# Machine Learning & Image Processing — University of Latvia

Practical assignments and final project completed in English during my Erasmus+ exchange year (2026–2027) at the **University of Latvia (Riga)**.

All notebooks include full code, rendered outputs, visualizations, and written analysis, focusing on implementing core algorithms **from scratch** with NumPy as well as building end-to-end pipelines with `scikit-learn`, `OpenCV`, and `scikit-image`.

## Repository Structure

### `machine-learning/`
| Notebook | Topic & Highlights |
| --- | --- |
| [`01_eda_and_feature_engineering_iris.ipynb`](machine-learning/01_eda_and_feature_engineering_iris.ipynb) | Exploratory Data Analysis, geometric feature engineering (sepal/petal area), and 2D/3D interactive visualizations (`matplotlib`, `plotly`, `pandas`). |
| [`02_knn_from_scratch.ipynb`](machine-learning/02_knn_from_scratch.ipynb) | **k-Nearest Neighbors implemented from scratch** with Euclidean (L2) and Manhattan (L1) distance metrics, hyperparameter sweep ($k \in \{1, 3, 5, 7\}$), and macro accuracy/precision/recall evaluation. |
| [`03_linear_regression_from_scratch.ipynb`](machine-learning/03_linear_regression_from_scratch.ipynb) | **Linear Regression & MSE loss implemented from scratch** without built-in solvers, evaluating feature-pair correlations and regression fits. |
| [`04_final_assignment_wine_quality.ipynb`](machine-learning/04_final_assignment_wine_quality.ipynb) | **Final Project (UCI Red Wine Quality)**: 36-cell end-to-end ML pipeline covering EDA, duplicate/distribution analysis, preprocessing, cross-validation, model comparison, and evaluation (`scikit-learn`, `seaborn`, `matplotlib`). Dataset included at [`winequality-red.csv`](machine-learning/winequality-red.csv). |

### `image-processing/`
| Notebook | Topic & Highlights |
| --- | --- |
| [`01_grayscale_quantization.ipynb`](image-processing/01_grayscale_quantization.ipynb) | Bit-depth reduction and custom 1-bit / 3-bit grayscale quantization (`OpenCV`, `NumPy`, `PIL`). |
| [`02_bicubic_interpolation_from_scratch.ipynb`](image-processing/02_bicubic_interpolation_from_scratch.ipynb) | **Bicubic image interpolation implemented from scratch** using custom cubic spline weighting kernels (`OpenCV`, `NumPy`). |
| [`03_histogram_equalisation.ipynb`](image-processing/03_histogram_equalisation.ipynb) | **Histogram equalisation** implementation, contrast analysis, and written performance evaluation (`OpenCV`, `scikit-image`, `NumPy`). |

## Tech Stack
- **Languages:** Python 3
- **ML & Data:** `NumPy`, `Pandas`, `scikit-learn`, `Matplotlib`, `Seaborn`, `Plotly`
- **Computer Vision / Image Processing:** `OpenCV (cv2)`, `scikit-image`, `Pillow`

## Author
**Jesús Huete Cobos** — Software Engineering Student (University of Seville) | Erasmus+ at University of Latvia
- [LinkedIn](https://www.linkedin.com/in/jes%C3%BAs-huete-cobos-7883ba1a4/) · [GitHub](https://github.com/BVV7892)
