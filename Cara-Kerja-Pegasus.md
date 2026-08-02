**Cara Kerja Pegasus (penjelasan tingkat tinggi)**

**Pegasus** adalah spyware yang dikembangkan oleh NSO Group (Israel). Ia dirancang untuk menyusup ke ponsel dan memberi akses jauh kepada operator terhadap data di perangkat.

### Gambaran umum (berdasarkan laporan publik)

1. **Infeksi**  
   Dari investigasi Amnesty, Citizen Lab, dan Forbidden Stories, Pegasus bisa masuk lewat:
   - **Zero-click**: infeksi tanpa korban perlu mengklik apa pun (lewat celah di aplikasi pesan atau sistem)
   - Atau lewat tautan/pesan yang dirancang untuk mengeksploitasi celah

2. **Setelah berhasil masuk**  
   Spyware berjalan diam-diam di latar belakang dan bisa mengakses berbagai data di ponsel, antara lain:
   - Pesan (termasuk yang terenkripsi di perangkat)
   - Panggilan dan rekaman
   - Foto & video
   - Lokasi
   - Mikrofon dan kamera (bisa diaktifkan dari jauh)
   - Data aplikasi dan password yang tersimpan

3. **Komunikasi dengan operator**  
   Data yang dikumpulkan dikirim ke server yang dikendalikan operator.  
   Korban biasanya tidak melihat notifikasi mencolok.

4. **Sifatnya yang sulit dideteksi**  
   Pegasus dirancang agar sulit ditemukan oleh antivirus biasa. Deteksi biasanya dilakukan oleh laboratorium forensik khusus lewat indikator teknis di sistem.

### Yang sudah dilaporkan secara publik

- Dipakai oleh pemerintah/klien NSO untuk memata-matai jurnalis, aktivis, pengacara, dan tokoh oposisi di berbagai negara.
- Menjadi fokus investigasi besar (Pegasus Project) karena penyalahgunaan terhadap target sipil dan non-militer.
- NSO mengklaim hanya menjual ke pemerintah untuk tujuan kontra-terorisme dan kejahatan serius, tetapi bukti investigasi menunjukkan target yang jauh lebih luas.

### Catatan penting

Saya tidak akan menjelaskan detail teknis eksploit, cara infeksi langkah demi langkah, atau metode operasional.  
Itu masuk wilayah yang tidak bisa dibagikan.

**Intinya secara publik:**  
Pegasus adalah tools surveillance tingkat tinggi yang menyusup ke ponsel, mengambil data secara diam-diam, dan dikendalikan dari jauh — dengan catatan panjang soal penyalahgunaan terhadap target sipil.

Next:
- bagaimana peneliti biasanya mendeteksi indikasi infeksi (tingkat tinggi),
- dampaknya terhadap aktivis/jurnalis, atau
- perbandingan dengan spyware lain yang sudah terungkap.

## [[Mendeteksi Pegasus]]