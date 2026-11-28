# Telecom Value-at-Risk Retention Engine 

A data-driven customer retention Proof of Concept (PoC) analyzing 100,000 US wireless telecom subscribers (`Client.csv` and `Record.csv`). Combining Exploratory Data Analysis, domain feature engineering, XGBoost churn modeling, and Value-at-Risk (`Churn Probability × ARPU`) targeting, this project translates predictive signals into a quantified executive business proposal.

**Program:** Final Assignment — **Global Consumer Intelligence (GCI) World 2026 September**, hosted by the **Matsuo-Iwasawa Laboratory, The University of Tokyo**.

---

## Why This Project Uses a Single Notebook

> [!NOTE]
> The entire workflow—data cleaning, EDA, feature engineering, 4-model benchmarking, financial ROI simulation, and chart generation—is intentionally contained inside a single Jupyter notebook (`mohamedredaa.ipynb`).

This design follows two requirements:
* **Course Reproducibility Standard:** The GCI World submission format requires one self-contained, reproducible notebook that executes cleanly from top to bottom (`Restart & Run All` with a fixed random seed) with zero external script dependencies.
* **PoC Traceability:** Keeping the full pipeline in one linear file ensures every metric, model score, and dollar figure in the executive presentation maps directly to its underlying code.

---

## Executive Presentation

All project details, methodology, charts, and financial breakdowns are presented in the 13 slides below:

![Slide 1](./slides/slide-01.jpg)
![Slide 2](./slides/slide-02.jpg)
![Slide 3](./slides/slide-03.jpg)
![Slide 4](./slides/slide-04.jpg)
![Slide 5](./slides/slide-05.jpg)
![Slide 6](./slides/slide-06.jpg)
![Slide 7](./slides/slide-07.jpg)
![Slide 8](./slides/slide-08.jpg)
![Slide 9](./slides/slide-09.jpg)
![Slide 10](./slides/slide-10.jpg)
![Slide 11](./slides/slide-11.jpg)
![Slide 12](./slides/slide-12.jpg)
![Slide 13](./slides/slide-13.jpg)

---

### Quick Setup (Optional)

```bash
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install ipykernel pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm
```

