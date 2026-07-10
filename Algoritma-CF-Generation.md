**✅ Algoritma Counterfactual Generation (CF Generation)**

**Counterfactual Generation** adalah proses mencari atau menghasilkan **skenario alternatif** (counterfactual) yang dapat mengubah keputusan model AI dari satu output menjadi output lain dengan perubahan input yang seminimal mungkin.

Ini adalah salah satu teknik XAI yang paling intuitif karena menjawab pertanyaan manusiawi:  
**“Apa yang harus berubah agar AI memberikan keputusan yang berbeda?”**

### **Algoritma Utama CF Generation**

Berikut beberapa algoritma populer untuk menghasilkan counterfactual:

1. **DiCE (Diverse Counterfactual Explanations)**
2. **Growing Spheres**
3. **Counterfactuals using Genetic Algorithms**
4. **MACE (Multi-Objective Counterfactuals)**

**DiCE** adalah yang paling sering digunakan karena mudah dan fleksibel.

---

### **Contoh Simulasi Code Python (Menggunakan DiCE)**

```python
import dice_ml
import pandas as pd
import xgboost as xgb

# Simulated dataset for Lavender-like Threat Scoring
data = pd.DataFrame({
    'location_hotspot': [1, 0, 1, 1, 0, 1, 0],
    'night_communication': [1, 1, 0, 1, 1, 0, 1],
    'age': [25, 19, 34, 22, 28, 31, 45],
    'male': [1, 1, 1, 0, 1, 1, 0],
    'target': [1, 1, 0, 1, 1, 0, 0]  # 1 = High Threat (to be killed)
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

explainer = dice_ml.Dice(d, m, method="random")

# Select one instance to explain
query_instance = X.iloc[0:1]

# Generate Counterfactuals
counterfactuals = explainer.generate_counterfactuals(
    query_instance,
    total_CFs=4,                    # number of alternative scenarios
    desired_class="opposite",       # want the opposite prediction
    features_to_vary=['age', 'location_hotspot', 'night_communication']
)

# Show results
counterfactuals.visualize_as_dataframe()

# Save to file
counterfactuals.to_json('counterfactual_results.json')
```

### **Contoh Interpretasi Hasil**

**Original Input** (High Threat):
- location_hotspot = 1
- night_communication = 1
- age = 25

**Counterfactual 1**:
- location_hotspot = **0**
- night_communication = 1
- age = 25  
→ Prediksi berubah menjadi Low Threat

**Counterfactual 2**:
- location_hotspot = 1
- night_communication = **0**
- age = **32**  
→ Prediksi berubah menjadi Low Threat

### **Relevansi untuk Palestina**

Counterfactual Generation sangat kuat untuk membuktikan:
- Banyak warga sipil dibunuh hanya karena fitur yang sebenarnya tidak berbahaya.
- Sistem AI bersifat **arbitrary** dan diskriminatif.
- Ada kemungkinan “apa yang harus dilakukan agar tidak dibunuh” — sesuatu yang mustahil dilakukan di bawah pendudukan.

Ini menjadi bukti kuat bahwa keputusan mati-hidup bukan berdasarkan ancaman nyata, melainkan berdasarkan pola data yang bias.
 ---
**✅ Evaluasi Metrik Kualitas Counterfactual**

Untuk menilai apakah sebuah **Counterfactual Explanation** berkualitas baik atau tidak, kita menggunakan beberapa metrik evaluasi standar. Berikut penjelasan detail dan tajam:

### **Metrik Utama Evaluasi Counterfactual**

| Metrik                        | Penjelasan                                                                 | Rumus / Cara Hitung                          | Kualitas yang Baik |
|-------------------------------|----------------------------------------------------------------------------|---------------------------------------------|--------------------|
| **Proximity / Distance**      | Seberapa kecil perubahan yang dibutuhkan untuk mengubah prediksi          | Euclidean / Manhattan distance              | Semakin kecil semakin baik |
| **Sparsity**                  | Jumlah fitur yang diubah (semakin sedikit semakin baik)                   | Jumlah fitur yang berubah                   | Rendah (ideal 1-3 fitur) |
| **Plausibility**              | Seberapa realistis counterfactual tersebut di dunia nyata                  | Distance ke data training terdekat          | Semakin dekat semakin baik |
| **Diversity**                 | Seberapa berbeda antar counterfactual yang dihasilkan                     | Rata-rata jarak antar CF                    | Semakin tinggi semakin baik |
| **Validity**                  | Apakah counterfactual benar-benar mengubah prediksi model                 | Apakah output berubah ke kelas yang diinginkan | Harus 100% valid |
| **Stability**                 | Seberapa stabil penjelasan terhadap sedikit perubahan input               | Varians hasil pada input yang sedikit berbeda | Semakin rendah varians semakin baik |
| **Actionability**             | Seberapa mungkin perubahan tersebut bisa dilakukan oleh manusia           | Subyektif (apakah fitur bisa diubah)       | Fitur yang bisa dikontrol |

### **Contoh Evaluasi Code Python**

```python
import numpy as np
from sklearn.metrics.pairwise import euclidean_distances

# Contoh: 3 counterfactuals yang dihasilkan
original = np.array([[1, 1, 25, 1]])  # location, comm, age, male

cfs = np.array([
    [0, 1, 25, 1],   # CF1
    [1, 0, 32, 1],   # CF2
    [0, 0, 28, 1]    # CF3
])

# 1. Proximity (Distance)
distances = euclidean_distances(original, cfs)
print("Proximity (Distance):", distances[0])

# 2. Sparsity (Jumlah fitur yang berubah)
sparsity = np.sum(cfs != original, axis=1)
print("Sparsity (features changed):", sparsity)

# 3. Validity (apakah berhasil mengubah prediksi)
# Asumsi: semua CF berhasil mengubah prediksi menjadi Low Threat
validity = [True, True, True]
print("Validity:", validity)

# 4. Diversity (rata-rata jarak antar CF)
diversity = np.mean(euclidean_distances(cfs))
print("Diversity:", diversity)
```

### **Interpretasi Metrik untuk Audit Militer AI**

- **Proximity rendah** → Perubahan kecil saja sudah bisa mengubah vonis mati (menunjukkan sistem sangat sensitif dan arbitrary).
- **Sparsity rendah** → Hanya sedikit fitur yang memengaruhi (misalnya hanya “lokasi hotspot”).
- **Plausibility rendah** → Counterfactual tidak realistis (contoh: “harus pindah ke luar Gaza”).
- **Diversity tinggi** → Ada banyak cara berbeda untuk menghindari vonis mati.

### **Kesimpulan**

Evaluasi metrik kualitas counterfactual sangat penting untuk:
- Membuktikan bahwa sistem AI Israel bersifat **diskriminatif** dan **arbitrary**.
- Menunjukkan betapa mudahnya seseorang menjadi target hanya karena perubahan kecil pada fitur tertentu.
- Memberikan bukti ilmiah yang kuat untuk laporan forensik dan pengadilan.

Metrik ini membantu kita bergerak dari “banyak orang mati” menjadi **“mengapa dan bagaimana mereka mati oleh algoritma”**.
 
---
  ## [[DiCE (Diverse Counterfactual Explanations)]] 
  