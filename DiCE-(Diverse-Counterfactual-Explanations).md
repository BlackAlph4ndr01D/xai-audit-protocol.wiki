**✅ DiCE (Diverse Counterfactual Explanations)**

**DiCE** adalah salah satu framework paling populer dan powerful untuk menghasilkan **Counterfactual Explanations**. Dikembangkan oleh Microsoft Research, DiCE dirancang khusus untuk menghasilkan counterfactual yang **diverse** (beragam), **realistis**, dan **actionable**.

### **Keunggulan DiCE**

- Dapat menghasilkan beberapa counterfactual sekaligus (bukan hanya satu).
- Mendukung **optimasi multi-objective** (proximity, sparsity, plausibility).
- Bisa digunakan untuk model tabular, image, dan text.
- Sangat fleksibel dan mudah diintegrasikan.

### **Cara Kerja DiCE**

1. Ambil satu instance (data input) yang ingin dijelaskan.
2. Generate banyak kandidat counterfactual dengan mengubah fitur secara acak atau terarah.
3. Optimasi menggunakan gradient atau genetic algorithm agar memenuhi kriteria:
   - Valid (mengubah prediksi)
   - Proximity (perubahan seminimal mungkin)
   - Sparsity (ubah sedikit fitur)
   - Diversity (berbeda satu sama lain)

---

### **Contoh Simulasi Code Python (DiCE)**

```python
import dice_ml
import pandas as pd
import xgboost as xgb

# Simulated dataset (Lavender-like Threat Scoring)
data = pd.DataFrame({
    'location_hotspot': [1, 0, 1, 1, 0, 1, 0],
    'night_communication': [1, 1, 0, 1, 1, 0, 1],
    'age': [25, 19, 34, 22, 28, 31, 45],
    'male': [1, 1, 1, 0, 1, 1, 0],
    'target': [1, 1, 0, 1, 1, 0, 0]  # 1 = High Threat
})

X = data.drop('target', axis=1)
y = data['target']

# Train model
model = xgb.XGBClassifier(random_state=42)
model.fit(X, y)

# Setup DiCE
d = dice_ml.Data(dataframe=data, 
                 continuous_features=['age'], 
                 outcome_name='target')

m = dice_ml.Model(model=model, backend="sklearn")

# Create Explainer
explainer = dice_ml.Dice(d, m, method="random")

# Select one instance to explain
query_instance = X.iloc[0:1]

# Generate Diverse Counterfactuals
counterfactuals = explainer.generate_counterfactuals(
    query_instance,
    total_CFs=5,                    # jumlah skenario alternatif
    desired_class="opposite",       # ingin kelas berlawanan (Low Threat)
    features_to_vary=['age', 'location_hotspot', 'night_communication'],
    proximity_weight=0.5,           # bobot kedekatan
    sparsity_weight=1.0,            # bobot sparsity
    diversity_weight=1.0            # bobot diversity
)

# Show results
counterfactuals.visualize_as_dataframe()

# Save results
counterfactuals.to_json('dice_counterfactuals.json')
```

### **Interpretasi Hasil DiCE**

DiCE akan menghasilkan beberapa skenario, misalnya:
- “Jika usia 5 tahun lebih tua dan tidak di hotspot → Low Threat”
- “Jika tidak komunikasi malam hari → Low Threat”

Ini sangat berguna untuk membuktikan bahwa sistem AI Israel sangat sensitif terhadap fitur-fitur tertentu yang sebenarnya tidak adil.

### **Relevansi untuk Palestina**

DiCE memungkinkan kita menunjukkan:
- Betapa mudahnya seseorang menjadi “target mati” hanya karena perubahan kecil.
- Bahwa keputusan AI bersifat **arbitrary** dan **diskriminatif**.
- Bukti kuat untuk laporan forensik dan pengadilan internasional.
 

## [[Growing Spheres]]
  