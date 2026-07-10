**✅ Multi-Head Attention Mechanism – Penjelasan Lengkap**

**Multi-Head Attention** adalah peningkatan dari Single-Head Attention. Daripada hanya menggunakan satu set perhatian, model menjalankan **beberapa attention head secara paralel**. Setiap head bisa mempelajari pola dan hubungan yang berbeda dalam data.

### **Mengapa Perlu Multi-Head?**

- Satu head saja terlalu terbatas untuk menangkap berbagai jenis hubungan.
- Dengan banyak head, model bisa secara bersamaan memperhatikan:
  - Hubungan sintaksis
  - Hubungan semantik
  - Hubungan spasial (pada gambar)
  - Hubungan temporal (urutan waktu)

Ini membuat representasi yang dihasilkan jauh lebih kaya dan powerful.

### **Cara Kerja Multi-Head Attention**

1. **Linear Transformation**  
   Input diubah menjadi Query (Q), Key (K), dan Value (V) menggunakan matriks bobot yang berbeda untuk setiap head.

2. **Scaled Dot-Product Attention**  
   Setiap head menjalankan perhitungan attention secara independen.

3. **Concatenation**  
   Hasil dari semua head digabungkan.

4. **Final Linear Layer**  
   Hasil gabungan dilewatkan ke lapisan linear untuk menghasilkan output akhir.

<img width="max" height="max" alt="Screenshot 2026-07-10 8 28 57 AM" src="https://github.com/user-attachments/assets/69cf63fc-8969-409c-88df-6d872b6476d0" />
---

### **Contoh Simulasi Code Python**

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class MultiHeadAttention(nn.Module):
    def __init__(self, d_model, num_heads):
        super().__init__()
        self.num_heads = num_heads
        self.d_model = d_model
        self.d_k = d_model // num_heads
        
        # Linear layers for Q, K, V
        self.W_q = nn.Linear(d_model, d_model)
        self.W_k = nn.Linear(d_model, d_model)
        self.W_v = nn.Linear(d_model, d_model)
        self.W_o = nn.Linear(d_model, d_model)
    
    def forward(self, query, key, value, mask=None):
        batch_size = query.size(0)
        
        # Linear projections
        Q = self.W_q(query)
        K = self.W_k(key)
        V = self.W_v(value)
        
        # Split into multiple heads
        Q = Q.view(batch_size, -1, self.num_heads, self.d_k).transpose(1, 2)
        K = K.view(batch_size, -1, self.num_heads, self.d_k).transpose(1, 2)
        V = V.view(batch_size, -1, self.num_heads, self.d_k).transpose(1, 2)
        
        # Scaled Dot-Product Attention
        scores = torch.matmul(Q, K.transpose(-2, -1)) / torch.sqrt(torch.tensor(self.d_k, dtype=torch.float32))
        
        if mask is not None:
            scores = scores.masked_fill(mask == 0, float('-inf'))
        
        attention_weights = F.softmax(scores, dim=-1)
        context = torch.matmul(attention_weights, V)
        
        # Concatenate heads and final projection
        context = context.transpose(1, 2).contiguous().view(batch_size, -1, self.d_model)
        output = self.W_o(context)
        
        return output, attention_weights

# Contoh penggunaan
d_model = 512
num_heads = 8
seq_len = 10

query = torch.randn(1, seq_len, d_model)
key = torch.randn(1, seq_len, d_model)
value = torch.randn(1, seq_len, d_model)

model = MultiHeadAttention(d_model, num_heads)
output, attn_weights = model(query, key, value)

print("Output Shape:", output.shape)
print("Attention Weights Shape (per head):", attn_weights.shape)
```

### **Relevansi untuk Militer AI Israel**

- Di **SITS**, Multi-Head Attention memungkinkan drone untuk fokus pada berbagai aspek sekaligus (wajah, gerakan, objek, pola kerumunan).
- Di **Muse Spark** (Meta Glasses), ia membantu AI memahami konteks visual dan perintah suara secara bersamaan.

**Kesimpulan**:
- Multi-Head Attention adalah salah satu alasan mengapa model Transformer sangat powerful.
-  Ia memungkinkan AI “melihat” dari banyak perspektif sekaligus — sesuatu yang sangat berbahaya ketika digunakan untuk targeting dan surveillance di Palestina.


 **✅ Perbandingan Multi-Head Attention vs Self-Attention**

Berikut perbandingan yang jelas dan tajam antara **Self-Attention** dan **Multi-Head Attention**:

### **1. Pengertian Dasar**

- **Self-Attention**  
  Mekanisme perhatian di mana model memperhatikan **hubungan antar elemen dalam sequence yang sama**. Query, Key, dan Value berasal dari input yang sama.

- **Multi-Head Attention**  
  Ekstensi dari Self-Attention. Model menjalankan **beberapa Self-Attention secara paralel** (setiap head memiliki bobot sendiri), lalu hasilnya digabungkan.

### **Perbandingan Detail**

| Aspek                        | Self-Attention                                   | Multi-Head Attention                                      |
|-----------------------------|--------------------------------------------------|-----------------------------------------------------------|
| Jumlah Head                 | 1 head                                           | Beberapa head (biasanya 8 atau 12)                        |
| Query, Key, Value           | Berasal dari input yang sama                     | Sama, tapi diproyeksikan secara berbeda per head          |
| Kemampuan Menangkap Pola    | Hanya satu jenis pola                            | Bisa menangkap banyak pola berbeda secara bersamaan       |
| Representasi yang Dihasilkan| Kurang kaya                                      | Lebih kaya dan beragam                                    |
| Kompleksitas Komputasi      | Lebih ringan                                     | Lebih berat (tapi paralel)                                |
| Kekuatan                    | Sederhana, cepat                                 | Lebih powerful, lebih akurat                              |
| Kelemahan                   | Terbatas dalam menangkap berbagai hubungan       | Lebih mahal komputasi                                     |
| Penggunaan Umum             | Encoder sederhana                                | Hampir semua Transformer modern (BERT, GPT, Vision Transformer) |

### **Visualisasi Perbedaan**

- **Self-Attention**: Model hanya punya “satu kacamata” untuk melihat input.
- **Multi-Head Attention**: Model punya “banyak kacamata” (setiap head seperti kacamata khusus) yang melihat input dari sudut pandang berbeda, lalu hasilnya dikombinasikan.

### **Contoh Simulasi Code Python (Perbandingan)**

```python
import torch
import torch.nn.functional as F

# Self-Attention sederhana
def self_attention(x):
    Q = K = V = x
    scores = torch.matmul(Q, K.transpose(-2, -1)) / torch.sqrt(torch.tensor(x.size(-1), dtype=torch.float32))
    weights = F.softmax(scores, dim=-1)
    return torch.matmul(weights, V)

# Multi-Head Attention (simplified)
class MultiHeadAttention(torch.nn.Module):
    def __init__(self, d_model, num_heads):
        super().__init__()
        self.num_heads = num_heads
        self.d_k = d_model // num_heads
        self.W_q = torch.nn.Linear(d_model, d_model)
        self.W_k = torch.nn.Linear(d_model, d_model)
        self.W_v = torch.nn.Linear(d_model, d_model)
        self.W_o = torch.nn.Linear(d_model, d_model)
    
    def forward(self, x):
        Q = self.W_q(x)
        K = self.W_k(x)
        V = self.W_v(x)
        # Split heads (simplified)
        output = self.W_o(torch.matmul(F.softmax(torch.matmul(Q, K.transpose(-2, -1)) / torch.sqrt(torch.tensor(self.d_k, dtype=torch.float32)), dim=-1), V))
        return output

# Contoh penggunaan
x = torch.randn(1, 10, 512)  # batch, sequence length, d_model

self_out = self_attention(x)
multihead_model = MultiHeadAttention(512, 8)
multi_out = multihead_model(x)

print("Self-Attention Output Shape:", self_out.shape)
print("Multi-Head Attention Output Shape:", multi_out.shape)
```

### **Kesimpulan**

**Self-Attention** adalah fondasi dasar.  
**Multi-Head Attention** adalah versi yang jauh lebih kuat karena kemampuannya menangkap berbagai jenis informasi secara paralel.

Dalam sistem seperti **SITS** atau **Muse Spark**, Multi-Head Attention memungkinkan AI untuk melihat dari banyak perspektif sekaligus — membuat targeting dan pengenalan menjadi jauh lebih akurat dan berbahaya.
 

## [[Counterfactual Explanations]] 
 
>> Skala Softmax Attention dan Flash Attention Optimasi