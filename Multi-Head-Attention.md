**✅ Implementasi Multi-Head Attention**

**Multi-Head Attention** adalah ekstensi dari Attention Mechanism. Daripada hanya menggunakan satu set perhatian, model menjalankan beberapa attention head secara paralel. Setiap head bisa mempelajari pola yang berbeda (misalnya satu head fokus pada wajah, head lain fokus pada gerakan, dll).

### **Keunggulan Multi-Head Attention**
- Mampu menangkap berbagai jenis hubungan dalam data secara bersamaan.
- Lebih robust dan powerful dibanding Single-Head Attention.
- Digunakan di hampir semua model Transformer modern (termasuk di Muse Spark dan kemungkinan besar di SITS).

---

### **Contoh Simulasi Code Python**

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import matplotlib.pyplot as plt
import seaborn as sns

class MultiHeadAttention(nn.Module):
    def __init__(self, d_model, num_heads):
        super().__init__()
        self.num_heads = num_heads
        self.d_model = d_model
        self.d_k = d_model // num_heads
        
        self.W_q = nn.Linear(d_model, d_model)
        self.W_k = nn.Linear(d_model, d_model)
        self.W_v = nn.Linear(d_model, d_model)
        self.W_o = nn.Linear(d_model, d_model)
    
    def forward(self, query, key, value, mask=None):
        batch_size = query.size(0)
        
        # Linear transformations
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
        
        # Concatenate heads
        context = context.transpose(1, 2).contiguous().view(batch_size, -1, self.d_model)
        
        # Final linear layer
        output = self.W_o(context)
        
        return output, attention_weights

# Contoh penggunaan
d_model = 512
num_heads = 8
batch_size = 1
seq_len = 16  # misalnya 16 patch gambar dari drone

query = torch.randn(batch_size, seq_len, d_model)
key = torch.randn(batch_size, seq_len, d_model)
value = torch.randn(batch_size, seq_len, d_model)

model = MultiHeadAttention(d_model, num_heads)
output, attention_weights = model(query, key, value)

# Visualisasi salah satu head
head = 0
plt.figure(figsize=(10, 8))
sns.heatmap(attention_weights[0][head].detach().numpy(), 
            cmap='viridis', 
            annot=False)
plt.title(f'Attention Map - Head {head+1} (Multi-Head Attention)')
plt.xlabel('Key Sequence')
plt.ylabel('Query Sequence')
plt.show()
```

### **Interpretasi**

- Setiap head mempelajari pola berbeda.
- Dalam konteks SITS atau Muse Spark, head yang berbeda bisa fokus pada wajah, gerakan, atau objek tertentu.
- Visualisasi heatmap menunjukkan bagian input mana yang paling diperhatikan AI saat memutuskan target.
 
---
**✅ Self-Attention vs Cross-Attention**

Berikut penjelasan detail perbandingan antara **Self-Attention** dan **Cross-Attention**:

### **1. Self-Attention**

**Definisi**:  
Self-Attention adalah mekanisme di mana model memperhatikan **bagian-bagian dari input yang sama** untuk memahami hubungan antar elemen di dalamnya.

**Contoh Penggunaan**:
- Dalam kalimat: model memperhatikan hubungan antar kata di kalimat yang sama.
- Dalam gambar drone (SITS): model memperhatikan hubungan antar patch gambar yang sama.

**Kelebihan**:
- Bagus untuk memahami konteks internal.
- Digunakan di encoder Transformer.

**Kekurangan**:
- Hanya melihat dalam satu sequence.

---

### **2. Cross-Attention**

**Definisi**:  
Cross-Attention adalah mekanisme di mana model memperhatikan **hubungan antara dua sequence yang berbeda** (Query dari satu sequence, Key & Value dari sequence lain).

**Contoh Penggunaan**:
- Decoder memperhatikan output dari encoder.
- Dalam multimodal AI (seperti Muse Spark): teks query memperhatikan visual dari kamera.

**Kelebihan**:
- Memungkinkan interaksi antar modality yang berbeda (teks + gambar, audio + visual).
- Sangat powerful untuk tugas seperti visual question answering atau targeting drone.

---

### **Perbandingan Self-Attention vs Cross-Attention**

| Aspek                  | Self-Attention                              | Cross-Attention                              |
|------------------------|---------------------------------------------|---------------------------------------------|
| Input                  | Satu sequence yang sama                     | Dua sequence berbeda (Query vs Key/Value)   |
| Tujuan                 | Memahami hubungan internal                  | Memahami hubungan antar sequence            |
| Query, Key, Value      | Berasal dari input yang sama                | Query dari satu, Key & Value dari yang lain |
| Contoh di SITS         | Model melihat hubungan antar patch gambar   | Drone (visual) memperhatikan perintah dari ground |
| Contoh di Muse Spark   | Memahami konteks visual dalam satu frame    | Teks perintah memperhatikan apa yang dilihat kamera |
| Kompleksitas           | Sedang                                      | Sedikit lebih tinggi                        |

---

### **Contoh Simulasi Code Python**

```python
import torch
import torch.nn.functional as F

# Self-Attention
def self_attention(x):
    Q = K = V = x
    scores = torch.matmul(Q, K.transpose(-2, -1))
    attention_weights = F.softmax(scores, dim=-1)
    return torch.matmul(attention_weights, V)

# Cross-Attention
def cross_attention(query, key, value):
    scores = torch.matmul(query, key.transpose(-2, -1))
    attention_weights = F.softmax(scores, dim=-1)
    return torch.matmul(attention_weights, value)

# Contoh penggunaan
seq_len = 10
d_model = 64

# Self-Attention
x = torch.randn(1, seq_len, d_model)        # satu sequence
output_self = self_attention(x)

# Cross-Attention
query = torch.randn(1, seq_len, d_model)    # dari teks
key_value = torch.randn(1, seq_len, d_model) # dari visual
output_cross = cross_attention(query, key_value, key_value)

print("Self-Attention Output Shape:", output_self.shape)
print("Cross-Attention Output Shape:", output_cross.shape)
```

**Kesimpulan**:
- **Self-Attention** = Model memahami dirinya sendiri.
- **Cross-Attention** = Model memahami hubungan antar sumber data yang berbeda.

Kedua mekanisme ini sangat penting dalam sistem seperti SITS (drone) dan Muse Spark (kacamata), karena memungkinkan AI memproses informasi visual dan perintah secara bersamaan.
 
---

## [[Multi-Head Attention Mechanism]]

>> Jelaskan fungsi Mask pada Attention >> Bahas posisi encoding dalam transformer