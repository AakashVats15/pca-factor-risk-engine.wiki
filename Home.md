# **PCA Factor Risk Engine**

Welcome to the documentation wiki for the **PCA Factor Risk Engine** — a modular, production‑aligned framework for building, analysing, and interpreting factor‑based risk models using Principal Component Analysis (PCA).  
This project is designed to mirror the structure and workflow used in real quantitative research teams, with a strong emphasis on clarity, reproducibility, and extensibility.

---

## **📌 What This Project Does**

The PCA Factor Risk Engine provides:

- A full **PCA pipeline** for extracting latent factors from asset returns  
- A **multi‑factor regression engine** for estimating exposures and idiosyncratic risk  
- A **risk decomposition module** for systematic vs. idiosyncratic variance  
- A **risk contribution engine** for portfolio attribution  
- Clean, timestamped **visualisations** for diagnostics and reporting  
- A modular architecture that supports extension into new factor models

Whether you're exploring PCA for the first time or building a research‑grade risk model, this repository gives you a complete, transparent foundation.

---

## **📂 Repository Structure**

```
pca-factor-risk-engine/
│
├── src/                # Core library code
├── tests/              # Unit tests
├── docs/               # Documentation
├── data/               # Raw + processed datasets
└── visuals/            # Auto‑generated plots
```

Each module has a single responsibility, making the system easy to understand, test, and extend.

---

## **📘 Documentation Overview**

This wiki is organised into the following sections:

### **1. Architecture**
A high‑level overview of the system design, directory layout, and module responsibilities.

### **2. Methodology**
The mathematical foundations of the PCA factor model, written in clean Unicode math.

### **3. Interpretation**
How to read PCA outputs, factor exposures, risk decomposition, and portfolio attribution.

### **4. Pipelines**
End‑to‑end workflows for running PCA, factor regression, and risk analysis.

### **5. Visuals**
Examples of scree plots, loadings heatmaps, factor returns, and risk contribution charts.

### **6. API Reference**
Documentation for each class and method in the `src/` directory.

---

## **🚀 Getting Started**

### **1. Install dependencies**
```
pip install -r requirements.txt
```

### **2. Run the PCA pipeline**
```
python src/pipelines/run_pca_pipeline.py
```

### **3. Run the factor model**
```
python src/pipelines/run_factor_model.py
```

### **4. View generated visuals**
All plots are saved automatically in:

```
visuals/
```

with timestamped filenames.

---

## **🧪 Testing**

Unit tests are located in:

```
tests/
```

Run them individually:

```
pytest tests/test_pca.py -q
pytest tests/test_factor_returns.py -q
pytest tests/test_risk_decomposition.py -q
```

---

## **🎯 Project Goals**

This project aims to:

- Provide a clean, educational reference implementation of PCA‑based risk modelling  
- Demonstrate hedge‑fund‑style modular architecture  
- Serve as a foundation for more advanced factor models (e.g., statistical, macro, style factors)  
- Offer a transparent, reproducible research workflow  

---

## **💬 Contributing**

Contributions, improvements, and extensions are welcome.  
Feel free to open issues, submit pull requests, or propose enhancements.