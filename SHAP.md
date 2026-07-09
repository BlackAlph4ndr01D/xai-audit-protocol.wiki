**SHAP (SHapley Additive exPlanations) – Penjelasan Detail untuk Halaman Wiki**

### **Apa itu SHAP?**

**SHAP** adalah metode Explainable AI (XAI) yang paling populer dan akurat saat ini. Dikembangkan berdasarkan **teori permainan Shapley Value** (Lloyd Shapley, 1953), SHAP menghitung kontribusi setiap fitur terhadap prediksi model AI secara adil dan konsisten.

**Inti SHAP**:  
Setiap fitur diberi nilai kontribusi (Shapley value) yang menjelaskan seberapa besar ia mendorong prediksi model naik atau turun dari baseline (rata-rata prediksi).

### **Mengapa SHAP Sangat Penting untuk Audit Militer AI Israel?**

SHAP memungkinkan kita membongkar “black box” sistem seperti **Lavender**, **Gospel**, **SITS**, dan **Wolf Pack** dengan cara:
- Menunjukkan faktor apa yang paling memengaruhi vonis mati.
- Membuktikan adanya **bias sistemik** (misalnya etnis, usia, lokasi).
- Memberikan bukti forensik yang kuat untuk pengadilan internasional.

### **Cara Kerja SHAP (Tahapan Audit Protocol)**

1. **Persiapan Model & Data**  
   - Ambil model AI target (jika memungkinkan) atau gunakan surrogate model.
   - Siapkan dataset input (contoh: fitur lokasi HP, pola komunikasi, usia, jenis kelamin).

2. **Hitung Baseline**  
   - Baseline = rata-rata prediksi model pada dataset background.

3. **Perhitungan Shapley Value**  
   - Untuk setiap prediksi, SHAP menghitung kontribusi setiap fitur dengan mempertimbangkan semua kemungkinan kombinasi fitur (menggunakan sampling untuk efisiensi).

4. **Visualisasi Hasil**  
   - Force Plot, Summary Plot, Dependence Plot, Waterfall Plot.

5. **Evaluasi & Interpretasi**  
   - Cek konsistensi, stabilitas, dan bias.
   - Bandingkan dengan domain knowledge (misalnya: apakah lokasi di Gaza lebih berpengaruh daripada keberadaan senjata?).

### **Tools Audit SHAP**

- **Python Library Utama**: `shap` (dari Scott Lundberg)
- **Integrasi**: TensorFlow, PyTorch, scikit-learn, XGBoost, LightGBM
- **Visualisasi**: Matplotlib, Seaborn, Plotly
- **Tools Pendukung**: SHAP Explainer (TreeExplainer, DeepExplainer, KernelExplainer)

### **Contoh Simulasi Code Python**

```python
import shap
import xgboost as xgb
import pandas as pd
import matplotlib.pyplot as plt

# Contoh dataset (simulasi data Lavender)
data = pd.DataFrame({
    'lokasi_hotspot': [1, 0, 1, 1],
    'pola_komunikasi_malam': [1, 1, 0, 1],
    'usia': [25, 19, 34, 22],
    'jenis_kelamin_pria': [1, 1, 1, 0],
    'target': [1, 1, 0, 1]  # 1 = target mati
})

X = data.drop('target', axis=1)
y = data['target']

# Training model sederhana
model = xgb.XGBClassifier().fit(X, y)

# SHAP Explainer
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X)

# Visualisasi 1: Force Plot (satu prediksi)
shap.initjs()
shap.force_plot(explainer.expected_value, shap_values[0], X.iloc[0])

# Visualisasi 2: Summary Plot (global)
shap.summary_plot(shap_values, X)

# Visualisasi 3: Dependence Plot
shap.dependence_plot('lokasi_hotspot', shap_values, X)
```

**Interpretasi Contoh**:
- Jika `lokasi_hotspot` memiliki SHAP value tinggi positif → fitur ini sangat mendorong vonis mati.
- Ini bisa membuktikan bias geografis di sistem Lavender.

### **Evaluasi Hasil SHAP**

- **Global Interpretation**: Summary Plot menunjukkan fitur mana yang paling berpengaruh secara keseluruhan.
- **Local Interpretation**: Force Plot menjelaskan satu kasus (satu target).
- **Konsistensi**: SHAP values harus stabil terhadap perubahan kecil data.
- **Bias Detection**: Jika fitur “etnis” atau “lokasi Gaza” memiliki kontribusi sangat tinggi, itu bukti bias sistemik.

### **Manfaat & Batasan**

**Manfaat**:
- Bukti ilmiah yang kuat untuk ICC/ICJ.
- Membongkar narasi “AI presisi”.
- Membantu aktivis memahami logika mesin pembunuh.

**Batasan**:
- Membutuhkan akses ke model atau data training (sulit didapat).
- Komputasi berat untuk model sangat besar.
- Israel kemungkinan besar menggunakan teknik anti-explainability.

**Kesimpulan Tajam**:

SHAP adalah salah satu alat forensik paling tajam untuk membongkar genosida algoritmik.  
Dengan SHAP, kita tidak lagi hanya menghitung korban, tapi bisa membuktikan **bagaimana algoritma memilih siapa yang harus mati**.

Ini adalah perang data melawan mesin kematian.

---
 ## [[LIME]]