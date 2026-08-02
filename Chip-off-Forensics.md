 **Chip-off Forensics – Penjelasan**

**Chip-off forensics** adalah teknik forensik digital tingkat lanjut di mana chip memori (biasanya NAND flash) **dilepaskan secara fisik** dari papan sirkuit perangkat, lalu datanya dibaca langsung dengan peralatan khusus.

### Kapan teknik ini dipakai

Teknik ini biasanya menjadi pilihan terakhir ketika metode biasa gagal, misalnya:

- Perangkat terkunci penuh dan tidak bisa diakses lewat software
- Data sudah dihapus atau perangkat di-reset
- Perangkat rusak fisik (jatuh, terbakar, terkena ledakan, air, dll.)
- Ponsel atau drone yang sudah tidak bisa dihidupkan normal

### Relevansi yang kamu sebut

| Situasi | Relevansi Chip-off |
|---------|--------------------|
| **Ponsel rusak/terkunci** | Bisa mencoba mengambil data yang tersisa di chip memori meskipun perangkat tidak bisa dibuka secara normal |
| **Perangkat yang dihapus** | Data yang “terhapus” kadang masih bisa dipulihkan sebagian dari memori fisik, tergantung metode penghapusan dan kondisi chip |
| **Drone jatuh / perangkat dari medan** | Jika drone atau perangkat elektronik rusak akibat benturan atau serangan, chip-off menjadi salah satu cara untuk mencoba mengambil log, video, koordinat, atau data lain yang tersimpan |

### Cara kerja secara konseptual (tingkat tinggi)

1. Chip memori dilepas dari board.
2. Chip dibaca dengan programmer/reader khusus.
3. Dump memori mentah dianalisis.
4. File system dan data direkonstruksi sejauh mungkin.

Proses ini membutuhkan keahlian, peralatan mahal, dan lingkungan lab yang terkendali. Risiko merusak chip sangat tinggi jika dilakukan tanpa pengalaman.

### Keterbatasan penting

- Tidak selalu berhasil (chip bisa rusak total, data terenkripsi, atau sudah tertimpa).
- Enkripsi perangkat modern (terutama jika kunci tidak bisa diambil) sering membuat data yang diekstrak tetap tidak bisa dibaca.
- Membutuhkan rantai barang bukti yang jelas agar hasilnya bisa diterima dalam konteks legal/investigatif.
- Bukan metode rutin — hanya untuk kasus bernilai tinggi karena biayanya mahal dan merusak perangkat.

### Kesimpulan

Chip-off forensics relevan untuk perangkat yang **tidak bisa diakses secara logis** (terkunci, rusak, atau sudah dihapus), termasuk ponsel dan drone dari medan.  
Ia memberikan peluang untuk mengambil sisa data secara fisik, tetapi keberhasilannya tidak dijamin dan sangat bergantung pada kondisi chip serta enkripsi yang dipakai.

Mau dilanjutkan ke perbandingan chip-off vs metode forensik lain 
## [[ JTAG]]