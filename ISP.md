**ISP (In-System Programming) dalam Forensik Digital**

**ISP** di konteks forensik hardware berarti **In-System Programming** (kadang disebut In-Situ Programming).  
Ini adalah metode mengakses chip memori **tanpa melepasnya** dari papan sirkuit.

### Posisi ISP di antara metode lain

| Metode | Tingkat Invasif | Kondisi perangkat | Risiko rusak |
|--------|------------------|-------------------|--------------|
| Software / Logical | Rendah | Masih bisa hidup & diakses | Rendah |
| JTAG | Sedang | Titik JTAG aktif | Sedang |
| **ISP** | Sedang–Tinggi | Chip masih terpasang di board | Sedang–Tinggi |
| Chip-off | Sangat Tinggi | Chip dilepas fisik | Tinggi |

### Cara kerja secara konseptual (tingkat tinggi)

- Teknisi mengakses pin data/memori chip langsung di board (tanpa desolder chip).
- Dipakai ketika JTAG tidak tersedia atau gagal, tetapi chip-off masih ingin dihindari.
- Data dibaca dari flash sambil chip tetap terpasang.

### Relevansi dalam Audit Protocol (Militer AI di Palestina)

ISP masuk di **Tahap Akuisisi Data Lapangan**, khususnya untuk:

- Ponsel atau perangkat yang terkunci / rusak sebagian
- Modul elektronik atau drone residual yang board-nya masih utuh
- Situasi di mana titik JTAG sudah dilindungi atau tidak aktif, tetapi akses langsung ke flash masih mungkin

Dalam kerangka audit:

```
Software extraction gagal
        ↓
JTAG gagal / tidak tersedia
        ↓
ISP  ← mencoba baca memori tanpa melepas chip
        ↓
Chip-off (jika ISP gagal)
```

### Kaitan dengan tujuan audit

Sama seperti JTAG dan chip-off, ISP **bukan** tools untuk mengoperasikan sistem AI.  
Fungsinya:

- Mendapatkan dump memori dari perangkat lapangan
- Mencari artefak (log, konfigurasi, sisa data sensor, jejak aplikasi)
- Mendukung bukti sekunder dalam audit rantai data / surveillance / pengumpulan biometrik

### Keterbatasan

- Tetap membutuhkan keahlian dan peralatan khusus
- Enkripsi perangkat modern sering membuat data tetap tidak terbaca meskipun dump berhasil
- Banyak perangkat baru diproteksi sehingga ISP sulit atau tidak berhasil
- Hasilnya harus didukung konteks dan bukti lain

**Kesimpulan singkat:**  
ISP adalah metode forensik hardware tingkat menengah — lebih invasif dari JTAG, lebih sedikit merusak dari chip-off.  
Dalam Audit Protocol penggunaan militer AI di Palestina, ia menjadi salah satu opsi akuisisi data ketika perangkat tidak bisa diakses secara normal tetapi chip masih berada di board.
 
[[Detailkan prosedur ISP]]

## [[ software extraction]]