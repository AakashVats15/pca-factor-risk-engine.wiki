This page provides a high‑level overview of the system design, module responsibilities, and the rationale behind the project’s structure. The goal is to make the codebase intuitive for contributors, researchers, and reviewers.

---

## **📁 Directory Layout**

```
pca-factor-risk-engine/
│
├── src/
│   ├── data/              # Data loading + preprocessing
│   ├── factors/           # PCA, regression, risk models
│   ├── utils/             # Shared utilities (stats, plotting, config)
│   ├── pipelines/         # End‑to‑end workflows
│   └── __init__.py
│
├── tests/                 # Unit tests for each module
├── docs/                  # Methodology + interpretation notes
├── data/                  # Raw and processed datasets
└── visuals/               # Auto‑generated plots
```

---

## **🔧 Core Design Principles**

### **1. Modularity**
Each component has a single responsibility:

- PCA model  
- Factor returns  
- Loadings  
- Regression  
- Risk decomposition  
- Plotting utilities  
- Data loaders  

This mirrors real quant research engines used in hedge funds and banks.

### **2. Pipeline‑Driven**
All workflows are orchestrated through:

```
src/pipelines/
```

This ensures:

- reproducibility  
- clean separation between research and execution  
- easy extension into new models  

### **3. Testability**
Every major module has a corresponding test:

```
tests/test_pca.py
tests/test_factor_returns.py
tests/test_risk_decomposition.py
```

This enforces correctness and prevents regressions.

### **4. Extensibility**
The architecture is designed so you can easily add:

- new factor models  
- new risk engines  
- new data sources  
- new visualisation modules  

without touching existing code.

---

## **📦 Module Overview**

### **1. `data/`**
Handles:

- loading returns  
- cleaning data  
- preprocessing  
- validation  

### **2. `factors/pca/`**
Implements:

- PCA model  
- factor loadings  
- factor returns  
- eigenvalue diagnostics  

### **3. `factors/regression/`**
Implements:

- multi‑factor regression  
- exposure estimation  
- idiosyncratic variance  

### **4. `factors/risk/`**
Implements:

- variance decomposition  
- systematic vs. idiosyncratic risk  
- risk contribution  

### **5. `utils/`**
Shared utilities:

- statistical helpers  
- plotting functions  
- configuration management  

### **6. `pipelines/`**
End‑to‑end workflows:

- run PCA  
- run factor model  
- generate visuals  
- save outputs  

---

## **🧩 How the Pieces Fit Together**

1. **Data Loader**  
   → loads returns

2. **PCA Model**  
   → extracts latent factors  
   → computes loadings + eigenvalues

3. **Factor Returns**  
   → projects returns onto loadings

4. **Regression Engine**  
   → estimates exposures  
   → computes idiosyncratic risk

5. **Risk Decomposition**  
   → splits variance into systematic + idiosyncratic

6. **Risk Contribution**  
   → computes per‑factor contribution to portfolio risk

7. **Visuals**  
   → scree plot  
   → loadings heatmap  
   → factor return series  
   → risk attribution charts  

---

## **📈 Data Flow Diagram**

```
Returns → PCA → Loadings → Factor Returns → Regression → Risk Decomposition → Visuals
```

---

## **🎯 Why This Architecture Works**

- Mirrors real quant research workflows  
- Easy to test  
- Easy to extend  
- Clean separation of concerns  
- Production‑friendly  
- Research‑friendly  