**Arsitektur Data Wolf Pack**

**Wolf Pack** adalah database biometrik dan intelijen populasi yang digunakan IDF untuk mengelola data warga Palestina di Tepi Barat. Sistem ini berfungsi sebagai “induk” data, sementara **Blue Wolf** adalah antarmuka mobile-nya di lapangan.

### **1. Lapisan Data Utama**

Wolf Pack menyimpan beberapa jenis data yang saling terhubung:

| Jenis Data              | Isi yang Disimpan                                      | Sumber Utama                          |
|-------------------------|--------------------------------------------------------|---------------------------------------|
| **Biometrik**           | Foto wajah, face embedding, kadang data tambahan      | Checkpoint, razia, Blue Wolf         |
| **Identitas Personal**  | Nama, nomor ID, tanggal lahir, alamat                 | Data administrasi + pengumpulan lapangan |
| **Relasi Keluarga**     | Hubungan keluarga, anggota rumah tangga               | Interogasi, data sebelumnya, OSINT   |
| **Lokasi & Pola Hidup** | Tempat tinggal, pergerakan, tempat kerja              | Surveillance, checkpoint, ponsel     |
| **Status Keamanan**     | “Wanted”, riwayat penahanan, catatan intelijen        | Unit intelijen IDF                   |
| **Data Tambahan**       | Foto rumah, kendaraan, akun media sosial              | Pengumpulan lapangan + OSINT         |

### **2. Arsitektur Secara Umum**

```
[Pengumpulan Data]
      ↓
Blue Wolf (Mobile App)  ←→  Checkpoint / Razia / Patrol
      ↓
[Data Ingestion Layer]
      ↓
Wolf Pack Core Database  ←→  Sistem AI lain (Lavender, dll)
      ↓
[Query & Matching Engine]
      ↓
Output ke tentara di lapangan (identitas + status)
```

### **3. Komponen Teknis Utama**

- **Face Recognition Engine**  
  Mengubah foto menjadi face embedding, lalu mencocokkannya dengan database.

- **Relational Database**  
  Menyimpan hubungan antar individu (keluarga, jaringan sosial).

- **Geospatial Layer**  
  Menautkan orang dengan lokasi (rumah, area pergerakan).

- **Mobile Interface (Blue Wolf)**  
  Memungkinkan tentara mengambil foto dan langsung mendapat hasil matching di lapangan.

- **Integration Layer**  
  Terhubung dengan sistem intelijen lain agar data Wolf Pack bisa dipakai untuk targeting atau penahanan.

### **4. Alur Data**

1. Tentara mengambil foto warga lewat Blue Wolf.
2. Foto dikirim ke server pusat.
3. Sistem melakukan face matching terhadap database Wolf Pack.
4. Hasil (nama, status, catatan) dikirim kembali ke perangkat tentara dalam hitungan detik.
5. Data baru (jika ada) ditambahkan atau memperbarui profil yang sudah ada.

### **5. Karakteristik Penting**

- Bersifat **populasi-wide**: bukan hanya “wanted list”, tapi berusaha mencakup sebanyak mungkin warga Tepi Barat.
- Data terus bertambah melalui pengumpulan rutin di lapangan.
- Semakin banyak data biometrik yang masuk, semakin tinggi akurasi matching.
- Digunakan untuk kontrol pergerakan, penahanan, dan pengawasan sehari-hari.

**Kesimpulan:**

Arsitektur Wolf Pack dirancang sebagai **sistem kontrol populasi berbasis biometrik**.  
Ia menggabungkan data wajah, identitas, keluarga, dan lokasi menjadi profil yang bisa diakses cepat oleh tentara di lapangan melalui Blue Wolf.

Sistem ini menjadi salah satu fondasi pengawasan digital Israel di Tepi Barat, dan datanya berpotensi terintegrasi dengan sistem AI targeting yang lebih luas.
 
## [[Integrasi Wolf Pack dengan Lavender]]