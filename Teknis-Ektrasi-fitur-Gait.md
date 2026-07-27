**Teknis Ekstraksi Fitur Gait**

Ekstraksi fitur adalah tahap inti dalam gait analysis. Tujuannya adalah mengubah video cara berjalan seseorang menjadi **vektor numerik** yang unik dan bisa dibandingkan.

### **Tahapan Teknis Ekstraksi Fitur Gait**

1. **Preprocessing**
   - Deteksi dan tracking orang dalam video drone.
   - Normalisasi ukuran dan sudut pandang (view normalization).
   - Penghilangan background dan noise.

2. **Silhouette Extraction**
   - Membuat siluet tubuh (hitam-putih) dari setiap frame.
   - Siluet ini menjadi dasar sebagian besar metode gait klasik.

3. **Feature Extraction Methods**

| Metode                        | Cara Kerja                                      | Kelebihan                     | Kekurangan                    |
|-------------------------------|-------------------------------------------------|-------------------------------|-------------------------------|
| **Gait Energy Image (GEI)**   | Rata-rata siluet dari satu siklus berjalan     | Sederhana & cepat            | Hilang detail temporal       |
| **Gait Entropy Image**        | Mengukur variasi siluet antar frame            | Lebih robust terhadap noise  | Lebih berat komputasi        |
| **Joint Trajectory**          | Melacak posisi sendi (lutut, pinggul, bahu)    | Sangat informatif            | Butuh pose estimation akurat |
| **Optical Flow**              | Menghitung gerakan piksel antar frame          | Menangkap dinamika           | Sensitif terhadap noise      |
| **Deep Learning Embedding**   | CNN/Transformer menghasilkan vektor gait       | Akurasi tinggi               | Butuh data training besar    |

4. **Deep Learning Approach (Modern)**
   - Model seperti **GaitSet**, **GaitGL**, atau Vision Transformer digunakan untuk langsung menghasilkan **gait embedding**.
   - Embedding ini biasanya berdimensi 128–512 dan bisa dibandingkan dengan cosine similarity.

5. **Temporal Modeling**
   - Satu siklus berjalan (gait cycle) dianalisis untuk menangkap irama dan koordinasi gerakan.
   - LSTM atau Temporal Convolution sering dipakai untuk memahami urutan gerakan.

### **Fitur yang Biasa Diekstrak**

- Panjang langkah (step length)
- Frekuensi langkah (cadence)
- Lebar sikap (stance width)
- Ayunan tangan
- Sudut sendi (knee, hip, ankle)
- Simetri kiri-kanan tubuh
- Kecepatan dan akselerasi gerakan

### **Tantangan di Lingkungan Gaza / Tepi Barat**

- Sudut pandang drone yang tinggi dan miring.
- Debu, asap, dan reruntuhan mengganggu silhouette.
- Kerumunan padat membuat tracking sulit.
- Perubahan pakaian dan beban yang dibawa mempengaruhi pola.

**Kesimpulan:**

Ekstraksi fitur gait berubah dari metode klasik berbasis siluet menjadi **deep embedding** yang lebih powerful.  
Semakin canggih ekstraksinya, semakin sulit seseorang menyamarkan cara berjalannya dari pengawasan drone.

Next :
- [[Matching gait embedding]]
-  [[Perbandingan metode deep learning vs klasik]]
-  [[Detail GaitSet]] 
-  [[Analisis Gait dari Suara]]