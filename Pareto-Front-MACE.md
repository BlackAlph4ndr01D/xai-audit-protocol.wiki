**✅ Pareto Front dalam MACE (Multi-Objective Counterfactual Explanations)**

**Pareto Front** adalah konsep inti dalam MACE. Ini adalah **kumpulan solusi optimal** yang tidak didominasi oleh solusi lain dalam multi-objective optimization.

### **Apa Itu Pareto Front?**

Bayangkan kamu ingin counterfactual yang:
- **Validity** tinggi (benar-benar mengubah prediksi)
- **Proximity** tinggi (perubahan seminimal mungkin)
- **Sparsity** tinggi (ubah sedikit fitur)
- **Plausibility** tinggi (realistis)

Tidak mungkin satu solusi sempurna di semua objective. Pareto Front adalah **garis depan** solusi terbaik yang memberikan trade-off terbaik.

**Solusi di Pareto Front** = Solusi yang tidak ada yang lebih baik di semua objective sekaligus.

### **Visualisasi Pareto Front**

```
High Proximity
   ↑
   |     • (Solusi A)
   |   •     • (Solusi B)
   | •           • (Solusi C)
   |---------------------→ High Sparsity
   Pareto Front (garis depan solusi optimal)
```

Setiap titik di Pareto Front adalah counterfactual yang valid, tapi memiliki trade-off berbeda.

### **Mengapa Pareto Front Penting di MACE?**

- Memberikan **pilihan beragam** kepada pengguna.
- Menunjukkan bahwa tidak ada satu counterfactual “terbaik”, melainkan beberapa pilihan optimal.
- Membantu audit: kita bisa melihat seberapa fleksibel sistem AI dalam mengubah keputusan.

### **Contoh Simulasi Sederhana Pareto Front**

```python
import numpy as np
import matplotlib.pyplot as plt

# Simulated multi-objective scores
solutions = np.array([
    [0.95, 0.85, 0.6],   # Validity, Proximity, Sparsity
    [0.98, 0.75, 0.8],
    [0.92, 0.9, 0.55],
    [0.85, 0.95, 0.7],
    [0.99, 0.65, 0.85]
])

# Simple Pareto Front calculation (non-dominated sorting)
def is_dominated(sol, others):
    for other in others:
        if all(other >= sol) and any(other > sol):
            return True
    return False

pareto_front = []
for sol in solutions:
    if not is_dominated(sol, solutions):
        pareto_front.append(sol)

pareto_front = np.array(pareto_front)

# Plot
plt.figure(figsize=(10, 7))
plt.scatter(solutions[:,1], solutions[:,2], color='gray', label='All Solutions')
plt.scatter(pareto_front[:,1], pareto_front[:,2], color='red', label='Pareto Front')
plt.xlabel('Proximity')
plt.ylabel('Sparsity')
plt.title('Pareto Front - Multi-Objective Counterfactuals')
plt.legend()
plt.grid(True)
plt.show()
```

### **Relevansi untuk Audit Militer AI Israel**

Dengan Pareto Front pada sistem seperti **Lavender** atau **SITS**, kita bisa membuktikan:
- Ada banyak cara kecil untuk menghindari vonis mati, tapi sistem tetap memilih membunuh.
- Sistem AI bersifat **arbitrary** — banyak solusi yang hampir sama baiknya, tapi hanya satu yang dipilih.
- Bias sistemik sangat kuat (misalnya fitur lokasi Gaza mendominasi).

Ini menjadi bukti kuat bahwa keputusan AI bukanlah “objektif”, melainkan **pilihan yang sangat diskriminatif**.
 
## [[Individual Conditional Expectation]]