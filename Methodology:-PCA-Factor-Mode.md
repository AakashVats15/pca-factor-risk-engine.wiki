This page explains the mathematical foundations of the PCA Factor Risk Engine using clean, readable Unicode mathematics. It covers the full workflow from raw returns to factor extraction, factor returns, and risk decomposition.

---

## **1. Data Setup**

Let:

- **R** ∈ ℝᵀˣᴺ be the matrix of asset returns  
  - T = number of time periods  
  - N = number of assets  

We demean returns:

```
R̃ = R − E[R]
```

This ensures PCA captures covariance structure rather than mean effects.

---

## **2. Covariance Matrix**

The sample covariance matrix is:

```
Σ = (1 / (T − 1)) · R̃ᵀ R̃
```

Σ is an N × N matrix describing how assets co‑move.

---

## **3. PCA Decomposition**

PCA solves the eigenvalue problem:

```
Σ vᵢ = λᵢ vᵢ
```

where:

- λᵢ = variance explained by factor i  
- vᵢ = eigenvector (loading direction)

Eigenvalues are sorted:

```
λ₁ ≥ λ₂ ≥ … ≥ λₙ
```

If we keep the top K components:

- Loadings matrix:  
  ```
  L = [ v₁  v₂  …  vₖ ]   (N × K)
  ```

- Eigenvalue matrix:  
  ```
  Λ = diag(λ₁, …, λₖ)
  ```

These represent the **systematic structure** of returns.

---

## **4. Factor Returns**

Factor returns are projections of returns onto the loading directions:

```
F = R̃ L
```

where:

- F ∈ ℝᵀˣᴷ  
- Columns of F are uncorrelated factor return series

---

## **5. Return Reconstruction**

PCA provides a low‑rank approximation:

```
R̃ ≈ F Lᵀ
```

This decomposes returns into:

- Systematic component:  
  ```
  R_sys = F Lᵀ
  ```

- Idiosyncratic component:  
  ```
  R_id = R̃ − F Lᵀ
  ```

---

## **6. Variance Decomposition**

For each asset j:

```
Var(Rⱼ) =  Σ (λᵢ · Lⱼᵢ²)  +  σ²_id,ⱼ
           i=1..K
```

where:

```
σ²_id,ⱼ = Var(R_id,ⱼ)
```

This splits total variance into:

- systematic variance  
- idiosyncratic variance  

---

## **7. Portfolio Risk Contribution**

Given portfolio weights **w** ∈ ℝᴺ:

### Systematic variance

```
σ²_sys = wᵀ L Λ Lᵀ w
```

### Idiosyncratic variance

Let D = diag(σ²_id,₁, …, σ²_id,ₙ):

```
σ²_id = wᵀ D w
```

### Total variance

```
σ²_total = σ²_sys + σ²_id
```

### Per‑factor risk contribution

For factor i:

```
RCᵢ = wᵀ Lᵢ λᵢ Lᵢᵀ w
```

This quantifies how much each PCA factor contributes to portfolio risk.

---

## **8. Why PCA Works for Risk Models**

PCA is widely used in quantitative finance because it:

- extracts latent risk drivers  
- produces orthogonal factors  
- captures maximum variance with minimal dimensions  
- decomposes risk cleanly  
- is computationally efficient  

This makes it a strong baseline for statistical factor models.

---

## **9. Limitations**

PCA has known limitations:

- factors are statistical, not economic  
- loadings may be unstable out‑of‑sample  
- sensitive to scaling and outliers  
- interpretation requires care  

These issues are discussed in the **Interpretation** page.