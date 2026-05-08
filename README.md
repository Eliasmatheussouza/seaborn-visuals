# 📊 Data Visualization with Python

Advanced data visualization module built with **Seaborn** and **Matplotlib**, featuring distribution analysis, correlation heatmaps, pairwise relationships, and a full exploratory dashboard — demonstrated on the classic Iris dataset.

---

## Visualizations

### 1. Multi-Distribution Comparison
Violin plot combined with strip plot and internal box plot, comparing Normal, Gamma, and Exponential distributions across categories.

### 2. Correlation Heatmap
Annotated lower-triangle heatmap using a diverging colormap to highlight positive and negative feature correlations.

### 3. Pairwise Relationship Plot
Pairplot with KDE on the diagonal and scatter plots colored by class, revealing feature separability across groups.

### 4. Summary Dashboard (2×2)
Single-figure overview combining:
- Boxplot by class
- Correlation heatmap
- Class distribution countplot
- KDE density per feature

---

## Stack

| Library | Purpose |
|---|---|
| `seaborn` | Statistical visualization |
| `matplotlib` | Figure layout and customization |
| `pandas` | Data manipulation |
| `numpy` | Numerical operations |
| `scikit-learn` | Iris dataset loader |

---

## Setup

```bash
pip install seaborn matplotlib pandas numpy scikit-learn
```

---

## Usage

```python
from data_visualization import (
    create_distribution_plot,
    create_correlation_heatmap,
    create_pairplot,
    create_summary_dashboard
)
import pandas as pd

# Load your own DataFrame
df = pd.read_csv("your_data.csv")

# Correlation heatmap
create_correlation_heatmap(df)

# Summary dashboard
create_summary_dashboard(df, hue_col="your_target_column")
```

Or run directly with the built-in Iris dataset:

```bash
python data_visualization.py
```

---

## Functions

| Function | Description |
|---|---|
| `create_distribution_plot(n_samples, save_path)` | Violin + strip plot for distribution comparison |
| `create_correlation_heatmap(df, save_path)` | Annotated lower-triangle correlation heatmap |
| `create_pairplot(df, hue_col, save_path)` | Pairwise scatter + KDE diagonal |
| `create_summary_dashboard(df, hue_col, save_path)` | 2×2 EDA overview dashboard |

All functions accept an optional `save_path` parameter to export figures as PNG (300 DPI).

---

## Project Structure

```
data-visualization-python/
│
├── data_visualization.py   # Main visualization module
└── README.md
```
