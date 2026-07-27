**Integrasi Wolf Pack dengan Lavender**

**Wolf Pack** dan **Lavender** adalah dua sistem berbeda dalam ekosistem intelijen dan AI militer Israel, tetapi keduanya berada dalam arsitektur data yang saling terhubung.

### **Perbedaan Dasar**

| Aspek              | Wolf Pack                              | Lavender                                      |
|--------------------|----------------------------------------|-----------------------------------------------|
| Fokus Utama        | Database populasi & biometrik         | AI targeting (daftar target)                 |
| Wilayah Utama      | Tepi Barat                            | Gaza (terutama)                              |
| Fungsi             | Identifikasi & kontrol populasi       | Memberi skor ancaman & rekomendasi target    |
| Antarmuka Lapangan | Blue Wolf (mobile)                    | Digunakan oleh analis intelijen              |
| Output             | Identitas + status seseorang          | Daftar orang dengan skor ancaman tinggi      |

### **Titik Integrasi yang Logis**

Meskipun tidak ada dokumen publik yang secara rinci membeberkan arsitektur teknis penuh, pola operasi intelijen Israel menunjukkan beberapa titik integrasi yang masuk akal:

1. **Data Biometrik sebagai Identitas Dasar**  
   Wolf Pack menyimpan face embedding dan data identitas. Ketika Lavender menghasilkan nama atau profil target, data biometrik dari Wolf Pack bisa digunakan untuk memastikan identitas orang tersebut di lapangan (terutama jika operasi menyentuh Tepi Barat atau melibatkan pergerakan lintas wilayah).

2. **Pengayaan Profil Target**  
   Lavender bekerja dengan berbagai sumber data (komunikasi, pola pergerakan, jaringan sosial). Data dari Wolf Pack (relasi keluarga, lokasi tinggal, riwayat) bisa dipakai untuk memperkaya profil yang sedang dinilai oleh Lavender.

3. **Shared Intelligence Environment**  
   Kedua sistem berada di bawah ekosistem intelijen IDF (terkait Unit 8200 dan unit terkait). Data dari satu sistem biasanya bisa diakses atau dialirkan ke sistem lain melalui lapisan integrasi pusat (data lake / intelligence fusion).

4. **Dari Identifikasi ke Targeting**  
   - Wolf Pack → “Siapa orang ini?”  
   - Lavender → “Seberapa berbahayakah dia dan apakah layak dijadikan target?”  
   Integrasi memungkinkan transisi dari sekadar mengenali seseorang menjadi menilai dan menargetkannya.

### **Alur Konseptual Integrasi**

```
Wolf Pack (Biometrik + Identitas + Relasi)
        ↓
   Data Fusion / Intelligence Layer
        ↓
Lavender (Threat Scoring + Target List)
        ↓
   Keputusan Operasional (penahanan / serangan)
```

### **Catatan Penting**

- Lavender lebih banyak dilaporkan digunakan di Gaza, sementara Wolf Pack sangat intensif di Tepi Barat. Integrasi paling relevan terjadi ketika ada tumpang tindih (misalnya orang yang bergerak antara wilayah, atau operasi yang melibatkan data dari kedua sisi).
- Tidak ada bukti publik yang menunjukkan bahwa setiap entri Wolf Pack otomatis masuk ke Lavender. Integrasinya lebih bersifat **on-demand** dan melalui lapisan intelijen pusat.
- Semakin lengkap data biometrik dan relasi di Wolf Pack, semakin kuat kemampuan sistem targeting secara keseluruhan.

**Kesimpulan:**

Wolf Pack menyediakan fondasi identitas dan biometrik, sementara Lavender menyediakan mesin penilaian ancaman.  
Integrasi keduanya memperkuat kemampuan Israel untuk bergerak dari “mengenali populasi” menuju “menargetkan individu” secara lebih cepat dan berbasis data.

Next : bagaimana data biometrik dari Blue Wolf/Wolf Pack bisa mempengaruhi akurasi targeting, atau ke sistem lain yang terkait?

## [[Sistem Identifikasi Biometrik pada Drone]]