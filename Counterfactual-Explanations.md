 
**Counterfactual Explanations** adalah salah satu teknik XAI yang paling intuitif dan powerful.  
Alih-alih menjelaskan “mengapa prediksi ini terjadi”, CFE menjawab pertanyaan:  
**“Apa yang harus berubah agar keputusan AI menjadi berbeda?”**

Ini sangat relevan untuk audit militer AI Israel karena bisa menunjukkan **“apa yang seharusnya dilakukan target agar tidak dibunuh”** — membongkar betapa sewenang-wenangnya sistem targeting.

### **Cara Kerja Counterfactual Explanations**

1. Ambil satu instance (satu target).
2. Cari perubahan minimal pada fitur input agar output model berubah (dari “target mati” menjadi “bukan target”).
3. Hasilnya berupa skenario “what if” yang realistis.

**Kelebihan**:
- Sangat mudah dipahami manusia (“kalau umurnya 5 tahun lebih tua, dia tidak akan jadi target”).
- Actionable.
- Bagus untuk membuktikan bias sistemik.

**Kekurangan**:
- Kadang menghasilkan counterfactual yang tidak realistis.
- Komputasi bisa mahal untuk model kompleks.

---

### **Contoh Simulasi Code Python (Counterfactual Explanations)**

```python
# Install jika belum: pip install dice-ml

import dice_ml
import pandas as pd
import xgboost as xgb

# Contoh dataset simulasi Lavender
data = pd.DataFrame({
    'location_hotspot': [1, 0, 1, 1, 0],
    'night_communication': [1, 1, 0, 1, 1],
    'age': [25, 19, 34, 22, 28],
    'male': [1, 1, 1, 0, 1],
    'target': [1, 1, 0, 1, 1]  # 1 = High Threat (target kill)
})

X = data.drop('target', axis=1)
y = data['target']

# Train model
model = xgb.XGBClassifier(random_state=42)
model.fit(X, y)

# Setup DiCE (Diverse Counterfactual Explanations)
d = dice_ml.Data(dataframe=data, 
                 continuous_features=['age'], 
                 outcome_name='target')

m = dice_ml.Model(model=model, backend="sklearn")

# Create explainer
exp = dice_ml.Dice(d, m, method="random")

# Pilih satu instance (contoh: target nomor 0)
query_instance = X.iloc[0:1]

# Generate counterfactuals
counterfactuals = exp.generate_counterfactuals(
    query_instance,
    total_CFs=3,                  # jumlah skenario alternatif
    desired_class="opposite",     # ingin kelas berlawanan
    features_to_vary=['age', 'location_hotspot', 'night_communication']
)

# Tampilkan hasil
counterfactuals.visualize_as_dataframe()

# Simpan ke file
counterfactuals.to_json('counterfactual_results.json')
```

### **Contoh Hasil Interpretasi**

Misalnya hasil counterfactual untuk satu target:

**Original Input**:  
- location_hotspot = 1  
- night_communication = 1  
- age = 25  
- male = 1  
→ Prediksi: **High Threat (Target Kill)**

**Counterfactual 1**:  
- location_hotspot = **0** (berada di luar hotspot)  
- night_communication = 1  
- age = 25  
→ Prediksi berubah menjadi **Low Threat**

**Counterfactual 2**:  
- location_hotspot = 1  
- night_communication = **0**  
- age = **32** (lebih tua)  
→ Prediksi berubah menjadi **Low Threat**

**Interpretasi**:  
Model ini sangat sensitif terhadap lokasi hotspot dan pola komunikasi malam hari. Bahkan perubahan kecil pada fitur tersebut bisa mengubah seseorang dari “target mati” menjadi “bukan target”.

### **Relevansi untuk Palestina**

Counterfactual Explanations sangat kuat untuk membuktikan bahwa:
- Banyak warga sipil dibunuh hanya karena **lokasi** atau **pola komunikasi** biasa.
- Sistem AI bersifat **arbitrary** dan tidak adil.
- Ada kemungkinan besar “apa yang harus dilakukan agar tidak dibunuh” — sesuatu yang mustahil dilakukan di bawah pendudukan.

Ini adalah bukti bahwa keputusan mati-hidup bukan berdasarkan ancaman nyata, melainkan berdasarkan pola data yang bias.

---

 ## [[Attention Visualization]] 