**Tahapan Audit Protocol  
Penggunaan Militer AI di Palestina (Gaza & Tepi Barat)**

Kerangka ini dirancang untuk audit dari luar (akses terbatas). Fokusnya pada bukti sekunder, artefak perangkat, infrastruktur, dan dampak — bukan akses langsung ke model militer.

---

### TAHAP 1: Scoping & Framing
**Tujuan:** Menentukan apa yang diaudit dan batasannya.

- Sistem apa yang masuk lingkup (Lavender, Where’s Daddy?, Gospel, SITS, Wolf Pack/Blue Wolf, dll.)
- Pertanyaan audit utama:
  - Siapa yang memutuskan?
  - Data apa yang masuk?
  - Seberapa bermakna human oversight?
  - Bagaimana jejak data dari lapangan ke keputusan?
- Pisahkan: fakta terlaporkan vs spekulasi

---

### TAHAP 2: Infrastruktur & Yurisdiksi
**Tujuan:** Memetakan di mana data mengalir dan di bawah hukum siapa.

- Cloud / vendor terkait (contoh: infrastruktur yang pernah dilaporkan)
- Platform penyimpanan data lapangan (jika ada)
- Yurisdiksi (AS, lokal, dll.)
- Risiko akses formal maupun informal terhadap data

**Output:** Peta infrastruktur + catatan risiko yurisdiksi

---

### TAHAP 3: Akuisisi Data Lapangan (Device Forensics)
**Tujuan:** Mengambil artefak dari perangkat yang pernah berada di lapangan.

| Metode | Kapan dipakai |
|--------|----------------|
| **Cellebrite UFED / Physical Analyzer** | Ponsel yang masih bisa diakses secara logis/fisik terbatas |
| **JTAG** | Perangkat terkunci / tidak bisa lewat software |
| **Chip-off** | Perangkat rusak, drone jatuh, memori perlu dibaca langsung |
| **Logical / manual extraction** | Backup, ekspor data, log yang tersedia |

**Yang dicari:**  
log, cache aplikasi, jejak biometrik, konfigurasi, sisa data sensor, artefak komunikasi

---

### TAHAP 4: Analisis Jaringan & Komunikasi
**Tujuan:** Memahami aliran data (sejauh terlihat).

- **Wireshark / tcpdump** (jika ada capture)
- Analisis metadata TLS (bukan isi terenkripsi)
- Pola koneksi, timing, volume, tujuan

**Output:** Indikasi apakah data bergerak ke cloud / pusat, dan polanya

---

### TAHAP 5: Analisis Artefak & Provenance
**Tujuan:** Menelusuri asal-usul data dan jejak sistem.

- Dari mana data berasal (ponsel, drone, checkpoint, aplikasi)
- Apakah ada jejak aplikasi surveillance / pengumpulan biometrik
- Rekonstruksi timeline kejadian dari artefak

---

### TAHAP 6: XAI & Audit Keputusan (Black-Box)
**Tujuan:** Menguji perilaku sistem sejauh bisa diamati dari luar.

- Observasi input → output (keputusan / dampak)
- Feature attribution (SHAP/LIME) **hanya jika** ada model atau proxy yang bisa diuji
- Analisis false positive / pola kesalahan dari data sekunder
- Pemeriksaan human oversight: berapa lama review, apakah hanya formalitas

---

### TAHAP 7: Impact & Accountability
**Tujuan:** Menghubungkan sistem dengan dampak di lapangan.

- Data korban sipil & pola serangan (sumber terbuka)
- Kesesuaian antara klaim “presisi” dengan dampak
- Rantai tanggung jawab: pengembang → operator → komando
- Apakah ada log keputusan yang bisa diminta/diverifikasi

---

### TAHAP 8: Dokumentasi & Pemisahan Klaim
**Tujuan:** Menjaga integritas audit.

- Tabel: **Fakta terbukti** vs **Inferensi** vs **Spekulasi**
- Simpan rantai barang bukti (jika ada perangkat)
- Catat batasan audit (apa yang tidak bisa diakses)
- Susun temuan tanpa melebihkan klaim

---

### Ringkasan Alur

```
Scoping
  → Infrastruktur & Yurisdiksi
    → Akuisisi Perangkat (Cellebrite / JTAG / Chip-off)
      → Analisis Jaringan (metadata)
        → Artefak & Provenance
          → XAI / Black-box Observation
            → Impact & Accountability
              → Dokumentasi (Fakta vs Spekulasi)
```

---

Ini kerangka kerja audit yang realistis untuk kondisi akses terbatas.  

## [[Chip off Forensics]]
 