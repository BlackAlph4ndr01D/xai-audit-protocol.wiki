**JTAG dalam Kerangka Forensik Audit Protocol – Penggunaan Militer AI di Palestina**

 **JTAG sebagai salah satu alat dalam rantai forensik** untuk mengaudit penggunaan sistem AI militer di Palestina — bukan sekadar teknik hardware biasa.

### Posisi JTAG dalam Audit Protocol

Audit sistem AI militer (Lavender, Where’s Daddy?, SITS, Blue Wolf, dll.) dari luar sangat terbatas karena black box dan kerahasiaan. Karena itu, forensik sering mengandalkan **perangkat di lapangan** yang pernah berinteraksi dengan sistem tersebut.

JTAG masuk di tahap **akuisisi data hardware** ketika perangkat tidak bisa diakses secara normal.

```
[Perangkat dari lapangan]
(ponsel, drone, edge device, modul komunikasi)
        │
        ▼
[Metode akses data]
- Software extraction (gagal)
- Logical / file system (gagal)
- JTAG  ← di sini
- Chip-off (jika JTAG gagal)
        │
        ▼
[Data mentah / dump]
        │
        ▼
[Analisis forensik]
- Log
- Artefak aplikasi
- Jejak komunikasi
- Konfigurasi
- Sisa data sensor / biometrik
        │
        ▼
[Masuk ke Audit Protocol]
- Apakah perangkat terhubung ke sistem AI?
- Ada jejak data yang dikirim ke cloud / command?
- Ada artefak surveillance / targeting support?
```

### Relevansi Khusus untuk Audit AI Militer di Palestina

| Jenis Perangkat | Apa yang mungkin dicari lewat JTAG | Kaitan dengan sistem AI |
|-----------------|------------------------------------|-------------------------|
| **Ponsel warga / aktivis** | Jejak aplikasi, log, data yang mungkin tersentuh surveillance | Blue Wolf, pengumpulan biometrik, spyware |
| **Drone / residual drone** | Log penerbangan, konfigurasi, sisa data sensor | SITS, ISR, edge AI |
| **Perangkat edge / komunikasi** | Konfigurasi jaringan, buffer data, jejak koneksi | Integrasi ke cloud (Nimbus/Azure) atau pusat komando |
| **Perangkat yang rusak / terkunci** | Data yang tidak bisa diambil metode biasa | Bukti sekunder untuk audit rantai keputusan |

### Peran JTAG dalam Audit Protocol (bukan penargetan)

JTAG **tidak** membuktikan secara langsung bahwa suatu sistem AI memutuskan tembakan.  
Yang bisa ia bantu:

1. **Mendapatkan artefak** dari perangkat yang sebelumnya tidak bisa dibuka
2. **Melacak jejak data** yang pernah ada di perangkat (log, cache, konfigurasi)
3. **Mendukung bukti sekunder** dalam audit: apakah ada indikasi perangkat dipakai dalam rantai surveillance / data collection yang mengalir ke sistem AI
4. **Menguji klaim** tentang apa yang tersimpan atau terhapus di perangkat lapangan

### Batasan realistis

- Enkripsi modern sering membuat dump JTAG tetap tidak bisa dibaca tanpa kunci
- Banyak perangkat militer atau baru sudah menonaktifkan / melindungi antarmuka JTAG
- Tanpa konteks dan bukti pendukung, data dari JTAG hanya potongan
- Audit independen hampir selalu bekerja dengan perangkat yang sudah tidak dalam kontrol operator asli → data bisa tidak lengkap

### Kesimpulan

Dalam **XAI / forensic audit protocol** terhadap penggunaan militer AI di Palestina, JTAG berfungsi sebagai **alat akuisisi tingkat rendah** untuk perangkat yang terkunci atau rusak.  

Ia membantu mendapatkan data yang kemudian dianalisis untuk mencari jejak keterhubungan dengan sistem surveillance, pengumpulan biometrik, atau rantai data yang mendukung AI targeting — bukan sebagai tools untuk mengoperasikan sistem AI itu sendiri.

  [Posisi JTAG](https://github.com/BlackAlph4ndr01D/xai-audit-protocol/wiki/Tahapan-Audit-Protocol---Penggunaan-Militer-AI-di-Palestina) dalam tahapan Audit Protocol (bersama Cellebrite, chip-off, Wireshark, XAI, dll.)?

## [[ISP]]