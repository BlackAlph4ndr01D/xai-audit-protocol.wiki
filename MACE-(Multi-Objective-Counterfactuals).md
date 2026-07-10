**✅ MACE (Multi-Objective Counterfactuals)**

**MACE** adalah salah satu algoritma Counterfactual Explanation yang paling canggih. Singkatan dari **Multi-Objective Counterfactual Explanations**. Metode ini dirancang untuk menghasilkan counterfactual yang memenuhi **beberapa tujuan (objective)** secara bersamaan.

### **Keunggulan MACE**

- Mengoptimasi **multi-objective** (validity, proximity, sparsity, plausibility) sekaligus.
- Menghasilkan counterfactual yang **beragam** dan **realistis**.
- Lebih baik dibandingkan metode sederhana seperti Growing Spheres atau basic GA.

### **Cara Kerja MACE**

1. **Multi-Objective Optimization**  
   Menggunakan pendekatan Pareto optimality — mencari solusi yang tidak didominasi oleh solusi lain di semua objective.

2. **Generasi Kandidat**  
   Menggunakan genetic algorithm atau mixed-integer programming.

3. **Optimasi**  
   Menyeimbangkan trade-off antar objective:
   - Validity (harus mengubah prediksi)
   - Proximity (perubahan seminimal mungkin)
   - Sparsity (ubah sedikit fitur)
   - Plausibility (realistis di dunia nyata)

---

### **Contoh Simulasi Code Python (MACE Style)**

```python
import numpy as np
from sklearn.metrics.pairwise import euclidean_distances

def mace_counterfactual(model, original, target_class=0, 
                       population_size=100, generations=50):
    """
    Simplified MACE-like Multi-Objective Counterfactual
    """
    # Initialize population
    population = original + np.random.normal(0, 0.5, (population_size, len(original)))
    
    for gen in range(generations):
        fitness_scores = []
        for ind in population:
            pred = model.predict(ind.reshape(1, -1))[0]
            validity = 1 if pred == target_class else 0
            proximity = 1 / (1 + euclidean_distances(original.reshape(1, -1), ind.reshape(1, -1))[0][0])
            sparsity = np.sum(np.abs(ind - original) > 0.01) / len(original)
            
            # Multi-objective score (weighted sum)
            score = 0.4 * validity + 0.35 * proximity + 0.25 * (1 - sparsity)
            fitness_scores.append(score)
        
        fitness_scores = np.array(fitness_scores)
        
        # Select best individuals
        best_idx = np.argsort(fitness_scores)[-population_size//2:]
        parents = population[best_idx]
        
        # Crossover + Mutation
        new_pop = []
        for _ in range(population_size):
            p1, p2 = parents[np.random.choice(len(parents), 2, replace=False)]
            child = (p1 + p2) / 2
            if np.random.rand() < 0.3:  # mutation
                child += np.random.normal(0, 0.2, len(child))
            new_pop.append(child)
        
        population = np.array(new_pop)
    
    # Return best counterfactual
    best_idx = np.argmax([fitness(ind, original, model, target_class) for ind in population])
    return population[best_idx]

# Example usage
# query = X.iloc[0].values
# cf = mace_counterfactual(model, query, target_class=0)
```

### **Relevansi untuk Palestina**

MACE sangat berguna karena:
- Dapat menghasilkan banyak skenario alternatif yang realistis.
- Membuktikan bahwa sistem AI Israel sangat sensitif terhadap perubahan kecil pada fitur (misalnya lokasi atau pola komunikasi).
- Memberikan bukti yang kuat bahwa vonis mati bersifat **arbitrary** dan **diskriminatif**.

Metode ini cocok untuk analisis forensik mendalam terhadap Lavender, SITS, atau NameTag.
 
## [[Pareto Front MACE]]