**✅ Attention Mechanism – Penjelasan Detail**

**Attention Mechanism** adalah salah satu inovasi paling penting dalam dunia AI modern, terutama pada model Transformer. Intinya adalah memberikan kemampuan kepada model untuk **fokus secara selektif** pada bagian-bagian tertentu dari input data yang paling relevan saat membuat prediksi.

### **Cara Kerja Attention Mechanism**

1. **Query, Key, Value**  
   Input diubah menjadi tiga vektor: Query (pertanyaan), Key (kunci), dan Value (nilai).

2. **Attention Score**  
   Model menghitung seberapa relevan setiap Key dengan Query menggunakan dot product.

3. **Softmax**  
   Attention score diubah menjadi probabilitas (bobot perhatian).

4. **Weighted Sum**  
   Value dikalikan dengan bobot perhatian, lalu dijumlahkan untuk menghasilkan output.

Ini memungkinkan model “memperhatikan” bagian tertentu lebih kuat daripada yang lain.

---

### **Contoh Simulasi Code Python**

```python
import torch
import torch.nn.functional as F
import matplotlib.pyplot as plt
import seaborn as sns

# Simple Scaled Dot-Product Attention
def scaled_dot_product_attention(query, key, value, mask=None):
    d_k = query.size(-1)
    scores = torch.matmul(query, key.transpose(-2, -1)) / torch.sqrt(torch.tensor(d_k, dtype=torch.float32))
    
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float('-inf'))
    
    attention_weights = F.softmax(scores, dim=-1)
    output = torch.matmul(attention_weights, value)
    return output, attention_weights

# Sample data (simulating SITS drone vision patches)
batch_size = 1
seq_len = 8  # 8 image patches
d_k = 64

query = torch.randn(batch_size, seq_len, d_k)
key = torch.randn(batch_size, seq_len, d_k)
value = torch.randn(batch_size, seq_len, d_k)

# Compute Attention
output, attention_weights = scaled_dot_product_attention(query, key, value)

# Visualization
plt.figure(figsize=(10, 8))
sns.heatmap(attention_weights[0].detach().numpy(), 
            annot=True, 
            cmap='viridis',
            xticklabels=[f'Patch {i+1}' for i in range(seq_len)],
            yticklabels=[f'Patch {i+1}' for i in range(seq_len)])
plt.title('Attention Visualization - SITS Drone Vision')
plt.xlabel('Key Patches')
plt.ylabel('Query Patches')
plt.show()
```

### **Interpretasi Contoh**

Pada heatmap di atas:
- Nilai yang lebih terang menunjukkan bagian yang paling “diperhatikan” oleh AI.
- Dalam kasus SITS, ini bisa menunjukkan AI lebih fokus pada area kerumunan warga daripada keberadaan senjata.

**Relevansi untuk Palestina**:
Attention Mechanism memungkinkan kita melihat “apa yang dilihat AI” ketika memutuskan target di Gaza atau Tepi Barat. Ini sangat berguna untuk membuktikan bias visual dan keputusan yang tidak adil.

---
## [[Multi-Head Attention]]

 