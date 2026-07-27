**Analisis Gait pada Drone (Gait Analysis)**

**Gait analysis** adalah teknik biometrik yang mengenali seseorang berdasarkan **cara berjalan**. Berbeda dengan pengenalan wajah, gait tidak membutuhkan wajah yang jelas dan bisa dilakukan dari jarak jauh atau sudut yang tidak ideal.

### **Bagaimana Gait Analysis Bekerja pada Drone**

1. **Pengambilan Data Visual**  
   Drone merekam video orang yang sedang berjalan dari udara (biasanya sudut tinggi).

2. **Ekstraksi Fitur**  
   Algoritma mengekstrak ciri khas gaya berjalan, seperti:
   - Panjang langkah
   - Irama / cadence
   - Ayunan tangan dan kaki
   - Postur tubuh
   - Kecepatan dan pola pergerakan sendi

3. **Pembuatan Gait Signature**  
   Ciri-ciri tersebut diubah menjadi vektor unik (gait embedding).

4. **Matching**  
   Vektor tersebut dicocokkan dengan database yang sudah ada (misalnya data dari checkpoint, CCTV, atau rekaman sebelumnya).

### **Kelebihan Gait Analysis di Konteks Drone**

- Bisa dilakukan dari jarak jauh.
- Tidak membutuhkan wajah yang terlihat jelas (berfungsi meski pakai masker atau penutup kepala).
- Sulit disamarkan sepenuhnya (cara berjalan seseorang relatif stabil).
- Bisa digunakan di malam hari jika digabung dengan thermal.

### **Keterbatasan**

- Akurasi menurun di kerumunan padat.
- Terpengaruh kondisi medan (reruntuhan, tanah tidak rata di Gaza).
- Perubahan pakaian tebal, luka, atau kelelahan bisa mengurangi akurasi.
- Membutuhkan resolusi video yang cukup baik.

### **Penerapan di Palestina**

Di Gaza dan Tepi Barat, gait analysis pada drone berguna untuk:
- Melacak individu yang mencoba menghindari pengenalan wajah.
- Mengidentifikasi orang yang sama di lokasi berbeda dalam waktu berbeda.
- Melengkapi sistem seperti Blue Wolf dan Wolf Pack ketika wajah tidak terlihat jelas.

**Kesimpulan Tajam:**

Gait analysis membuat pengawasan drone menjadi lebih sulit dihindari.  
Bahkan jika seseorang menutup wajah atau menghindari kamera depan, cara berjalannya tetap bisa menjadi “sidik jari” yang dikenali sistem AI.

Ini adalah salah satu alasan mengapa surveillance biometrik di Palestina semakin menyeluruh — bukan hanya wajah, tapi juga gerakan tubuh.

## [[Sistem Identifikasi Biometrik pada Drone]] >> [[Teknis Ektrasi fitur Gait]] -- [[Algoritma Pengenalan Pola Gerakan]]