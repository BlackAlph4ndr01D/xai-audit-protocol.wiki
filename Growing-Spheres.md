**✅ Growing Spheres (GS)**

**Growing Spheres** adalah salah satu algoritma sederhana namun efektif untuk menghasilkan **Counterfactual Explanations**. Metode ini dikembangkan untuk mencari perubahan minimal pada input agar prediksi model berubah.

### **Cara Kerja Growing Spheres**

1. Mulai dari titik data asli (query instance).
2. Buat “bola” (sphere) dengan radius kecil di sekitar titik tersebut.
3. Sampling titik-titik secara acak di dalam bola tersebut.
4. Perbesar radius bola secara bertahap sampai menemukan titik yang membuat prediksi model berubah (counterfactual).
5. Pilih titik dengan perubahan paling kecil (minimal edit).

**Kelebihan**:
- Sangat intuitif dan mudah diimplementasikan.
- Cocok untuk data tabular.
- Tidak memerlukan gradient (bisa dipakai pada model black-box).

**Kekurangan**:
- Kurang efisien untuk dimensi tinggi (curse of dimensionality).
- Kadang menemukan counterfactual yang tidak realistis.
- Kurang diverse dibanding DiCE.

---

### **Contoh Simulasi Code Python (Growing Spheres)**

```python
import numpy as np
from sklearn.neighbors import NearestNeighbors

def growing_spheres(model, query_instance, target_class=0, max_radius=10.0, step=0.1, n_samples=100):
    """
    Simple Growing Spheres implementation
    """
    original_pred = model.predict(query_instance)[0]
    radius = step
    counterfactual = None
    
    while radius <= max_radius:
        # Generate samples around query
        noise = np.random.normal(0, radius, size=(n_samples, query_instance.shape[1]))
        candidates = query_instance + noise
        
        # Predict
        preds = model.predict(candidates)
        
        # Find first sample that changes prediction
        changed_idx = np.where(preds != original_pred)[0]
        if len(changed_idx) > 0:
            counterfactual = candidates[changed_idx[0]]
            break
        
        radius += step
    
    return counterfactual, radius

# Example usage with previous XGBoost model
# Assuming 'model' and 'X' from previous examples

query = X.iloc[0:1].values
cf, radius = growing_spheres(model, query, target_class=0)

print("Original:", query[0])
print("Counterfactual found:", cf)
print("Radius needed:", radius)
```

### **Relevansi untuk Palestina**

Growing Spheres bisa digunakan untuk:
- Menunjukkan **perubahan minimal** yang dibutuhkan agar seseorang tidak menjadi target Lavender (misalnya: pindah beberapa kilometer dari hotspot).
- Membuktikan betapa **sewenang-wenangnya** sistem AI Israel dalam menentukan siapa yang harus mati.
- Memberikan bukti visual yang mudah dipahami untuk laporan forensik.

Metode ini sederhana sehingga cocok untuk aktivis yang memiliki keterbatasan komputasi.
 

## [[Counterfactuals using Genetic Algorithms]]
  
