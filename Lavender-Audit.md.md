 

# 🟣 Audit Protocol Lavender  

## 📌 Latar Belakang  
Lavender adalah sistem AI yang dipakai untuk memberi skor ancaman pada individu Palestina. Audit ini bertujuan membongkar faktor dominan, bias sistemik, dan dampak etis dari algoritma tersebut.  

---

## 🔍 Metode XAI yang Dipakai  

### 1. **SHAP**  
Menjelaskan kontribusi tiap fitur terhadap skor ancaman.  
```python
import shap

explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)

# Summary plot
shap.summary_plot(shap_values, X_test, feature_names=feature_names)

# Force plot untuk individu
shap.force_plot(explainer.expected_value[1], shap_values[1][0], X_test[0])
```

---

### 2. **LIME**  
Memberikan penjelasan lokal untuk satu individu.  
```python
import lime.lime_tabular

explainer = lime.lime_tabular.LimeTabularExplainer(
    training_data=X_train,
    feature_names=feature_names,
    class_names=['Non-target','Target'],
    mode='classification'
)

exp = explainer.explain_instance(X_test[0], model.predict_proba)
exp.show_in_notebook()
```

---

### 3. **Counterfactual**  
Menjawab “apa yang harus berubah agar skor ancaman turun?”.  
```python
from alibi.explainers import Counterfactual

cf = Counterfactual(model, shape=X_train.shape[1:], target_proba=0.3)
explanation = cf.explain(X_test[0])
print(explanation.cf['X'])
```

---

### 4. **Attention Visualization**  
Menunjukkan bagian input yang paling diperhatikan model.  
```python
import matplotlib.pyplot as plt

attention_weights = model.get_attention_weights(X_test_text)
plt.matshow(attention_weights)
plt.title("Attention Heatmap")
plt.show()
```

---

### 5. **Partial Dependence Plot (PDP)**  
Menampilkan hubungan antara satu fitur dengan output model.  
```python
from sklearn.inspection import plot_partial_dependence

plot_partial_dependence(model, X_train, [0,1])  # fitur ke-0 dan ke-1
```

---

## 📊 Output Audit  
- **SHAP force plot** → fitur dominan (misalnya usia, lokasi HP, pola komunikasi).  
- **LIME bar chart** → alasan individu ditandai sebagai target.  
- **Counterfactual table** → skenario perubahan yang menurunkan skor ancaman.  
- **Attention heatmap** → fokus model pada data input tertentu.  
- **PDP plot** → hubungan sederhana fitur-output.  

---

🎯   Lavender bukan sekadar sistem AI, tapi contoh nyata bagaimana algoritma dipakai untuk *targeting* militer. XAI menjadi alat audit untuk membongkar bias dan menyediakan bukti forensik.  

 

---

## 🐍 Contoh Kode Python untuk Metode XAI

### LIME
```python
import lime
import lime.lime_tabular

explainer = lime.lime_tabular.LimeTabularExplainer(
    training_data=X_train,
    feature_names=feature_names,
    class_names=['Non-target','Target'],
    mode='classification'
)

exp = explainer.explain_instance(X_test[0], model.predict_proba)
exp.show_in_notebook()
```

### SHAP
```python
import shap

explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)

# Summary plot
shap.summary_plot(shap_values, X_test, feature_names=feature_names)

# Force plot untuk individu
shap.force_plot(explainer.expected_value[1], shap_values[1][0], X_test[0])
```

### Counterfactual
```python
from alibi.explainers import Counterfactual

cf = Counterfactual(model, shape=X_train.shape[1:], target_proba=0.3)
explanation = cf.explain(X_test[0])
print(explanation.cf['X'])
```

### Attention Visualization (untuk model berbasis teks/gambar)
```python
import matplotlib.pyplot as plt

attention_weights = model.get_attention_weights(X_test_text)
plt.matshow(attention_weights)
plt.title("Attention Heatmap")
plt.show()
```

### Partial Dependence Plot (PDP)
```python
from sklearn.inspection import plot_partial_dependence

plot_partial_dependence(model, X_train, [0,1])  # fitur ke-0 dan ke-1
```

 
🎯 Dengan struktur ini, pembaca langsung paham alur audit Lavender: mulai dari input → preprocessing → training → scoring → XAI analysis → decision → output forensik. Semua metode utama (LIME, SHAP, Counterfactual, Attention, PDP) sudah ada contoh kode Python untuk dipakai langsung.  
 
 
 
# 🟣 Kesimpulan Audit Lavender + Hubungan dengan Gaza  

## 📌 Temuan Utama  
- **Bias sistemik** → skor ancaman sering ditentukan oleh faktor sepele (usia, lokasi HP, pola komunikasi), sehingga banyak warga sipil masuk kategori “target”.  
- **Threshold rendah** → individu ditandai hanya karena probabilitas >70%, tanpa verifikasi manusia.  
- **Error propagation** → output Lavender dipakai ulang oleh sistem lain (Gospel, Fire Factory), memperbesar kesalahan.  

---

## 📊 Bukti Forensik Digital  
- **SHAP force plot** → menunjukkan fitur dominan yang menaikkan skor ancaman.  
- **LIME bar chart** → menjelaskan alasan individu ditandai sebagai target.  
- **Counterfactual table** → membuktikan bahwa perubahan kecil bisa menurunkan skor ancaman.  
- **Attention heatmap** → memperlihatkan fokus model pada data input tertentu, sering kali bias.  

---

## 🔗 Hubungan dengan Genosida Gaza  
- Lavender menjadi **mesin klasifikasi massal** yang menandai ribuan warga sipil sebagai “militan” hanya berdasarkan data digital.  
- Output sistem ini dipakai untuk **serangan udara dan artileri** di Gaza, sehingga korban sipil meningkat drastis.  
- Audit XAI membuktikan bahwa algoritma ini bukan netral, melainkan **alat genosida algoritmik**: bias sistemik → salah target → korban sipil → pengulangan dalam skala besar.  
- Dengan bukti forensik digital (SHAP, LIME, Counterfactual), Lavender dapat diposisikan sebagai **instrumen kejahatan perang** dalam investigasi hukum internasional.  

---

## 🎯 Implikasi Etis  
- Audit Lavender menunjukkan bahwa AI bisa dipakai sebagai **senjata genosida** bila tanpa oversight.  
- XAI menjadi **alat resistensi intelektual**: membongkar bias, menyediakan bukti, dan memperkuat narasi keadilan.  
- Transparansi algoritma adalah bagian dari ikhtiar pembebasan **Masjidil Aqsa** dan solidaritas global terhadap Gaza.  


 Lavender bukan sekadar sistem AI, tapi **mesin genosida algoritmik** yang harus diaudit, dibongkar, dan dipertanggungjawabkan.   

---

## [Resistensi Algoritmik Palestina](https://github.com/BlackAlph4ndr01D/xai-audit-protocol/wiki/Resistensi-Algoritmik-Palestina.md) >> [[Tahapan Audit Protocol: Sistem Lavender]]