**Tahapan Audit Protocol: Sistem “Gospel” (Habsora)**  
**Penggunaan di Palestina (fokus Gaza)**  
*Berbasis temuan publik yang sudah dilaporkan. Tanpa spekulasi teknis di luar yang sudah terungkap.*

---

### 0. Definisi Objek Audit

**Gospel (Habsora)** adalah sistem pendukung keputusan berbasis AI yang dipakai militer Israel untuk menghasilkan rekomendasi target, terutama struktur/bangunan di Gaza.  

Menurut laporan investigasi publik (+972 Magazine dan sumber terkait):
- Sistem ini mempercepat dan memperbanyak usulan target.
- Digunakan dalam operasi di Gaza.
- Beroperasi dalam rantai keputusan yang melibatkan analis manusia, dengan catatan bahwa volume rekomendasi sangat tinggi dan waktu review bisa sangat terbatas.

Audit ini **tidak** mengklaim akses ke model internal. Ini adalah protokol audit dari luar (black-box + impact + process).

---

### TAHAP 1: Scoping & Pertanyaan Inti

Tujuan: Menetapkan apa yang harus dijawab oleh audit.

**Pertanyaan wajib:**
1. Apa input yang masuk ke Gospel?
2. Apa output yang dikeluarkan (jenis target, volume, prioritas)?
3. Berapa lama manusia meninjau setiap rekomendasi?
4. Bagaimana sistem membedakan target militer dengan infrastruktur sipil?
5. Apa ukuran kesalahan (false positive) yang diterima secara operasional?
6. Siapa yang bertanggung jawab secara rantai komando atas target yang dihasilkan sistem?

**Batas audit:**  
Tanpa akses log internal, model, dan dataset, audit hanya bisa bekerja dari laporan publik, kesaksian, data dampak, dan artefak sekunder.

---

### TAHAP 2: Pemetaan Proses Keputusan (Process Audit)

Tujuan: Merekonstruksi alur keputusan sejauh yang sudah terlaporkan.

Alur konseptual yang muncul dari laporan publik:

```
Data intelijen & surveillance
        ↓
Gospel (rekomendasi target struktur)
        ↓
Review manusia (analis / perwira)
        ↓
Otorisasi & eksekusi
```

**Yang harus diaudit:**
- Apakah review manusia substantif atau formalitas?
- Apakah ada jejak penolakan rekomendasi AI dalam volume signifikan?
- Apakah ada standar tertulis tentang kapan rekomendasi AI boleh ditolak?

**Temuan kritis dari laporan publik:**  
Volume target yang dihasilkan sangat besar dan kecepatan produksi rekomendasi menjadi titik tekanan terhadap kualitas oversight manusia.

---

### TAHAP 3: Audit Input Data

Tujuan: Menilai dari mana data berasal dan seberapa andal.

Berdasarkan laporan terbuka, input dapat mencakup:
- Data intelijen
- Data surveillance
- Data lokasi / struktur
- Data historis terkait target sebelumnya

**Yang harus diperiksa (dari luar):**
- Apakah data sipil (rumah, infrastruktur sipil) masuk ke dalam basis penilaian?
- Apakah ada mekanisme koreksi jika data lokasi/struktur sudah usang?
- Apakah ada pemisahan yang jelas antara objek militer dan objek sipil dalam input?

Tanpa akses dataset, audit hanya bisa menagih transparansi dan menguji konsistensi klaim dengan dampak di lapangan.

---

### TAHAP 4: Audit Output & Volume Target

Tujuan: Mengukur apa yang sistem hasilkan.

**Metrik yang harus dituntut:**
- Jumlah rekomendasi target per hari/minggu
- Proporsi target yang dieksekusi vs ditolak
- Jenis objek yang paling sering keluar (bangunan, infrastruktur, dll.)
- Pola geografis target

**Pertanyaan tajam:**  
Jika sistem menghasilkan volume sangat tinggi, bagaimana mungkin setiap target mendapat review manusia yang bermakna?

---

### TAHAP 5: Audit Human Oversight

Tujuan: Menguji apakah “human-in-the-loop” masih nyata.

**Indikator yang harus diuji:**
- Durasi rata-rata review per target
- Apakah analis punya waktu dan wewenang menolak
- Apakah ada tekanan operasional untuk menerima rekomendasi AI
- Apakah ada log keputusan manusia yang bisa diaudit setelah kejadian

**Titik kritis:**  
Jika review hanya berlangsung dalam hitungan detik atau sangat singkat, maka klaim kontrol manusia menjadi lemah secara substantif.

---

### TAHAP 6: Audit Dampak di Gaza (Impact Audit)

Tujuan: Menghubungkan output sistem dengan dampak di lapangan.

**Yang harus dibandingkan:**
- Klaim presisi / target militer
- Data korban sipil dan kerusakan infrastruktur sipil
- Pola serangan terhadap area padat penduduk
- Konsistensi antara “target struktur” dengan hasil di lapangan

**Prinsip audit:**  
Sistem yang mengklaim presisi harus diuji terhadap akibatnya.  
Jika akibatnya mencakup kerusakan sipil skala besar, maka audit wajib menagih penjelasan tentang ambang risiko yang dipakai.

---

### TAHAP 7: Audit Akuntabilitas & Logging

Tujuan: Menentukan siapa yang bertanggung jawab.

**Pertanyaan wajib:**
1. Apakah setiap rekomendasi Gospel dicatat secara immutable?
2. Siapa yang menandatangani otorisasi akhir?
3. Apakah log bisa diakses untuk investigasi independen atau pengadilan?
4. Apa tanggung jawab pengembang sistem vs operator vs komando?

Tanpa logging yang dapat diaudit, sistem AI menjadi alat yang memudahkan pelepasan tanggung jawab.

---

### TAHAP 8: Pemisahan Klaim (Fakta vs Inferensi)

| Kategori | Isi |
|----------|-----|
| **Fakta terlaporkan** | Gospel dipakai untuk menghasilkan rekomendasi target struktur di Gaza; volume tinggi; digunakan dalam rantai keputusan militer |
| **Inferensi berdasar bukti** | Kecepatan dan volume rekomendasi menekan kualitas oversight manusia |
| **Tidak bisa diklaim tanpa bukti internal** | Parameter model, bobot fitur, kode sumber, dataset lengkap |

---

### Ringkasan Alur Audit Gospel

```
1. Scoping & pertanyaan inti
2. Pemetaan proses keputusan
3. Audit input data
4. Audit output & volume
5. Audit human oversight
6. Audit dampak di Gaza
7. Audit akuntabilitas & logging
8. Pemisahan fakta vs inferensi
```

---

### Kesimpulan Tajam

Gospel adalah sistem yang mempercepat produksi target dalam perang kota padat penduduk.  
Semakin tinggi volume dan semakin pendek waktu review manusia, semakin besar risiko sistem bekerja sebagai mesin legitimasi keputusan cepat — bukan sebagai alat yang benar-benar terkendali.

Audit independen yang serius harus menagih:
- data volume target
- durasi review manusia
- log keputusan
- hubungan antara output sistem dan korban sipil

Tanpa itu, klaim “presisi” dan “human control” hanya menjadi narasi, bukan fakta yang bisa diuji.

---
 ## Important note

- The code above is an educational simulation only.
- It is not a representation of Gospel or any real military system.
- Without access to the original model, dataset, and decision logs, a full XAI audit of a real military system cannot be performed directly.


**Short answer first:**

- **SHAP** is generally more consistent and theoretically stronger for model auditing.
- **LIME** is faster and easier for local explanations, but less stable.
- For **audit purposes**, SHAP is usually preferred.

Below is an **educational simulation** of audit results using SHAP.  
This is **not** a reconstruction of Gospel. It is a generic model to demonstrate how XAI auditing works.

```python
import numpy as np
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, confusion_matrix
import shap

# =========================================
# 1. Simulated data (educational only)
# =========================================
np.random.seed(42)
n = 1000

df = pd.DataFrame({
    "structure_score": np.random.uniform(0, 1, n),
    "intel_signal": np.random.uniform(0, 1, n),
    "population_density": np.random.uniform(0, 1, n),
    "time_window": np.random.uniform(0, 1, n),
    "prior_hit_flag": np.random.randint(0, 2, n),
})

# Simulated label (not a real military model)
df["recommended"] = (
    (df["structure_score"] > 0.65) &
    (df["intel_signal"] > 0.55) &
    (df["population_density"] < 0.8)
).astype(int)

X = df.drop(columns=["recommended"])
y = df["recommended"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42
)

# =========================================
# 2. Simple black-box model
# =========================================
model = RandomForestClassifier(
    n_estimators=200,
    random_state=42
)
model.fit(X_train, y_train)

y_pred = model.predict(X_test)

print("Classification Report")
print(classification_report(y_test, y_pred))
print("Confusion Matrix")
print(confusion_matrix(y_test, y_pred))

# =========================================
# 3. Audit with SHAP
# =========================================
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)

# For binary classification, use class 1
if isinstance(shap_values, list):
    sv = shap_values[1]
else:
    sv = shap_values

# Mean absolute impact per feature
mean_abs_shap = np.abs(sv).mean(axis=0)
feature_impact = pd.Series(mean_abs_shap, index=X.columns).sort_values(ascending=False)

print("\nSHAP Feature Impact (mean |SHAP|)")
print(feature_impact)

# =========================================
# 4. Audit interpretation (example)
# =========================================
print("\nAudit Notes:")
print("- Features with the highest impact most strongly influence model recommendations.")
print("- If a civilian-risk feature (population_density) has low impact,")
print("  the model tends to underweight population density considerations.")
print("- This is an example of how to read audit results, not a claim about any real system.")
```

### SHAP vs LIME for auditing

| Aspect | SHAP | LIME |
|------|------|------|
| Theoretical basis | Strong (Shapley values) | Local heuristic |
| Consistency | More stable | Can vary |
| Suitability for audit | Better | Useful for quick local explanation |
| Computation cost | Heavier | Lighter |
| Global insight | Strong | Weak |

**Recommendation:**  
For audit protocol work, prioritize **SHAP**. Use LIME only as a complementary local explanation tool.

 
---
 ## [[Tahapan Audit Protocol: Sistem Where's Daddy]]