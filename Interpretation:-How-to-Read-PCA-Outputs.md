This page explains how to interpret the outputs of the PCA Factor Risk Engine — eigenvalues, loadings, factor returns, and risk decomposition. The goal is to help you understand what each component means, how to diagnose model quality, and how to use PCA factors in real analysis.

---

# **1. Eigenvalues (λ₁, λ₂, …)**

Eigenvalues represent the **variance explained** by each principal component.

- Large λᵢ → factor explains a lot of systematic variation  
- Small λᵢ → factor is weak or noise  
- λᵢ always sorted:  
  ```
  λ₁ ≥ λ₂ ≥ … ≥ λₙ
  ```

### **How to interpret them**

- **λ₁** is usually the “market mode” — broad co‑movement across assets  
- **λ₂, λ₃, …** capture sector, style, or cluster‑specific structure  
- A sharp drop after λₖ suggests a natural cutoff for K factors

### **Scree plot interpretation**

A scree plot shows λᵢ vs. i.

Look for:

- **Elbow point** → where variance drops sharply  
- **Long tail** → noise components  
- **Flat region** → idiosyncratic structure  

---

# **2. Loadings (L)**

Loadings tell you **how each asset loads onto each factor**.

If Lⱼᵢ is large:

- Asset j is strongly exposed to factor i  
- The sign indicates direction of co‑movement  
- Magnitude indicates sensitivity

### **How to read loadings**

- **Factor 1 loadings** often have the same sign → broad market factor  
- **Factor 2+ loadings** often show clusters:
  - positive group vs. negative group  
  - sector splits  
  - regional splits  
  - style splits (growth vs. value, etc.)

### **Heatmap interpretation**

A loadings heatmap helps you see:

- clusters of assets  
- opposing groups  
- factor structure  
- outliers  

---

# **3. Factor Returns (F)**

Factor returns are the time series:

```
F = R̃ L
```

They represent the **realized return** of each PCA factor.

### **How to interpret them**

- High volatility → factor explains large swings  
- Smooth or stable → factor captures slow structural trends  
- Spikes → regime shifts or market events  
- Correlation between factors should be ≈ 0 (by construction)

### **Common patterns**

- Factor 1 often tracks the market index  
- Factor 2 may track sector rotation  
- Factor 3+ may track style or regional effects  

---

# **4. Systematic vs. Idiosyncratic Risk**

For each asset j:

```
Var(Rⱼ) = systematic + idiosyncratic
```

Where:

- **Systematic** = explained by PCA factors  
- **Idiosyncratic** = asset‑specific noise

### **Interpretation**

- High systematic risk → asset moves with the market or clusters  
- High idiosyncratic risk → asset behaves independently  
- Low idiosyncratic risk → model fits the asset well  
- High idiosyncratic risk → model may need more factors or better preprocessing  

---

# **5. Portfolio Risk Contribution**

Given weights w:

- Systematic variance:  
  ```
  σ²_sys = wᵀ L Λ Lᵀ w
  ```

- Idiosyncratic variance:  
  ```
  σ²_id = wᵀ D w
  ```

### **Interpretation**

- If σ²_sys ≫ σ²_id → portfolio is dominated by factor exposures  
- If σ²_id is large → portfolio is dominated by stock‑specific risk  
- Per‑factor contributions (RCᵢ) show which PCA factors drive risk

### **Typical patterns**

- Factor 1 often dominates risk  
- Higher factors contribute less but may explain sector/style tilts  
- A diversified portfolio spreads risk across multiple factors  

---

# **6. Diagnostics and Red Flags**

### **Good signs**

- Clear elbow in scree plot  
- Loadings show interpretable clusters  
- Factor returns are uncorrelated  
- Idiosyncratic risk is small for most assets  

### **Red flags**

- No elbow → PCA not capturing structure  
- Loadings look random → noise dominates  
- Factor returns highly correlated → numerical issues  
- Idiosyncratic risk dominates → too few factors or poor data quality  

---

# **7. Practical Interpretation Tips**

- PCA factors are **statistical**, not economic  
- Interpretation comes from **patterns**, not labels  
- Factor signs are arbitrary — only relative signs matter  
- PCA is sensitive to:
  - scaling  
  - outliers  
  - missing data  
  - non‑stationarity  

Use PCA as a **diagnostic tool**, not a final economic model.