**✅ Counterfactuals using Genetic Algorithms**

**Genetic Algorithms (GA)** adalah salah satu metode paling kuat untuk menghasilkan **Counterfactual Explanations** yang berkualitas tinggi, terutama ketika kita menginginkan **diversity**, **realism**, dan **optimasi multi-objective**.

Metode ini terinspirasi dari evolusi biologis (seleksi alam, crossover, mutasi).

### **Cara Kerja Genetic Algorithms untuk Counterfactual**

1. **Inisialisasi Populasi**  
   Buat banyak kandidat counterfactual secara acak di sekitar instance asli.

2. **Evaluasi Fitness**  
   Setiap kandidat dievaluasi berdasarkan beberapa kriteria:
   - Validity (apakah mengubah prediksi?)
   - Proximity (seberapa mirip dengan original?)
   - Sparsity (seberapa sedikit fitur yang diubah?)
   - Plausibility (seberapa realistis?)

3. **Seleksi, Crossover, Mutasi**  
   Kandidat terbaik direproduksi, dikawinkan, dan dimutasi untuk generasi berikutnya.

4. **Iterasi**  
   Proses diulang sampai ditemukan counterfactual yang optimal.

---

### **Contoh Simulasi Code Python (Genetic Algorithm for Counterfactual)**

```python
import numpy as np
from sklearn.metrics.pairwise import euclidean_distances

def fitness(candidate, original, model, target_class):
    # Predict
    pred = model.predict(candidate.reshape(1, -1))[0]
    validity = 1 if pred == target_class else 0
    
    # Proximity
    proximity = 1 / (1 + euclidean_distances(original.reshape(1, -1), candidate.reshape(1, -1))[0][0])
    
    # Sparsity (how many features changed)
    sparsity = np.sum(np.abs(candidate - original) > 0.01) / len(original)
    
    # Combined fitness
    return 0.5 * validity + 0.3 * proximity + 0.2 * (1 - sparsity)

def genetic_algorithm_counterfactual(model, original, target_class=0, 
                                   population_size=50, generations=100, 
                                   mutation_rate=0.1):
    # Initialize population
    population = original + np.random.normal(0, 0.5, (population_size, len(original)))
    
    for gen in range(generations):
        # Evaluate fitness
        fitness_scores = np.array([fitness(ind, original, model, target_class) for ind in population])
        
        # Select best
        best_idx = np.argsort(fitness_scores)[-population_size//2:]
        parents = population[best_idx]
        
        # Crossover + Mutation
        new_population = []
        for i in range(population_size):
            parent1, parent2 = parents[np.random.randint(0, len(parents), 2)]
            child = (parent1 + parent2) / 2
            # Mutation
            if np.random.rand() < mutation_rate:
                child += np.random.normal(0, 0.3, len(child))
            new_population.append(child)
        
        population = np.array(new_population)
    
    # Return best counterfactual
    best_idx = np.argmax([fitness(ind, original, model, target_class) for ind in population])
    return population[best_idx]

# Example usage (assuming previous XGBoost model)
query = X.iloc[0].values
cf = genetic_algorithm_counterfactual(model, query, target_class=0)

print("Original:", query)
print("Best Counterfactual:", cf)
```

### **Relevansi untuk Palestina**

Genetic Algorithm sangat berguna untuk:
- Menghasilkan banyak skenario alternatif yang realistis (“apa yang harus dilakukan agar tidak menjadi target”).
- Membuktikan bahwa sistem AI Israel sangat sensitif dan sewenang-wenang.
- Memberikan bukti yang kuat dan beragam untuk laporan investigasi atau pengadilan.

Metode ini lebih fleksibel dibanding Growing Spheres, tapi lebih berat komputasinya.
 


## [[MACE (Multi-Objective Counterfactuals)]]
