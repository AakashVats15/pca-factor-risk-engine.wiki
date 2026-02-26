This page explains how to run the PCA Factor Risk Engine from start to finish. Each pipeline represents a complete research workflow — from loading data to generating factors, computing risk, and producing visuals.

The goal is to make the system reproducible, transparent, and easy to extend.

---

# **1. Overview of the Pipeline Philosophy**

The engine follows a simple but powerful pattern:

```
Data → PCA → Factor Returns → Regression → Risk Decomposition → Visuals
```

Each stage is implemented as a clean, modular component inside `src/`, and the pipelines orchestrate them into a full workflow.

---

# **2. Running the PCA Pipeline**

The PCA pipeline extracts latent factors from asset returns and generates diagnostics.

### **Run the pipeline**

```
python src/pipelines/run_pca_pipeline.py
```

### **What this pipeline does**

1. Loads returns from `data/raw/`  
2. Cleans and preprocesses them  
3. Computes the covariance matrix  
4. Runs PCA  
5. Outputs:
   - eigenvalues  
   - loadings  
   - factor returns  
6. Saves visuals:
   - scree plot  
   - loadings heatmap  
   - factor return time series  

### **Outputs saved to**

```
visuals/pca/
```

with timestamped filenames for reproducibility.

---

# **3. Running the Factor Model Pipeline**

This pipeline computes factor returns and exposures using PCA loadings.

### **Run the pipeline**

```
python src/pipelines/run_factor_model.py
```

### **What this pipeline does**

1. Loads cleaned returns  
2. Loads PCA loadings  
3. Computes factor returns:

```
F = R̃ L
```

4. Runs multi‑factor regression to estimate exposures  
5. Computes idiosyncratic variance  
6. Saves:
   - factor return plots  
   - exposure heatmaps  
   - idiosyncratic risk diagnostics  

### **Outputs saved to**

```
visuals/factor_model/
```

---

# **4. Full Risk Decomposition Workflow**

This workflow decomposes each asset’s variance into:

- systematic risk  
- idiosyncratic risk  

### **Systematic variance**

```
Var_sys(Rⱼ) =  Σ (λᵢ · Lⱼᵢ²)
               i=1..K
```

### **Idiosyncratic variance**

```
Var_id(Rⱼ) = Var(R_id,ⱼ)
```

### **Run the workflow**

Risk decomposition is typically triggered inside the factor model pipeline, but can also be run independently using:

```
python src/pipelines/run_risk_decomposition.py
```

(if you choose to add this optional script)

---

# **5. Portfolio Risk Attribution Workflow**

Given portfolio weights **w**, the engine computes:

### **Systematic variance**

```
σ²_sys = wᵀ L Λ Lᵀ w
```

### **Idiosyncratic variance**

```
σ²_id = wᵀ D w
```

### **Per‑factor contribution**

```
RCᵢ = wᵀ Lᵢ λᵢ Lᵢᵀ w
```

This workflow is typically embedded in the factor model pipeline, but can be run separately if you add a dedicated script.

---

# **6. Visualisation Pipeline**

All pipelines automatically generate visuals, including:

- Scree plot  
- Loadings heatmap  
- Factor return time series  
- Exposure heatmap  
- Systematic vs. idiosyncratic risk bar charts  
- Portfolio risk contribution charts  

### **Where visuals are saved**

```
visuals/
    pca/
    factor_model/
    risk/
```

Each file is timestamped for auditability.

---

# **7. Custom Pipelines**

Because the architecture is modular, you can easily build new workflows:

- rolling PCA  
- sector‑neutral PCA  
- PCA on residual returns  
- macro‑enhanced factor models  
- hybrid statistical + economic factor models  

A custom pipeline typically looks like:

```
from src.data.loaders import ...
from src.factors.pca import ...
from src.factors.risk import ...
from src.utils.plotting import ...

# Load → Clean → PCA → Factors → Risk → Visuals
```

---

# **8. Recommended Workflow for New Users**

If you're new to the project:

1. Run the PCA pipeline  
2. Inspect the visuals  
3. Run the factor model pipeline  
4. Inspect exposures and idiosyncratic risk  
5. (Optional) Run portfolio risk attribution  

This gives you a complete understanding of the factor structure.