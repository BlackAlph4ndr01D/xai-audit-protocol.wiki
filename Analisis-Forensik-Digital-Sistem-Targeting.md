**Analisis Forensik Digital — Sistem Targeting AI (Lavender, Gospel, Where’s Daddy?, SITS, dll.)**

Forensik digital di sini = upaya sistematis untuk **mengamankan, merekonstruksi, dan menguji** jejak bagaimana sistem targeting menghasilkan keputusan yang berujung pada serangan. Bukan spekulasi moral, melainkan kerangka teknis-legal.

---

### 1. Objek forensik (apa yang harus diaudit)

| Lapisan | Objek | Status akses publik |
|---------|--------|---------------------|
| **Input data** | SIGINT, metadata ponsel, visual drone, daftar “known militants”, pola komunikasi | Tertutup |
| **Model / DSS** | Lavender (skor individu), Gospel (struktur), Where’s Daddy? (lokasi), SITS (onboard klasifikasi) | Kode & dataset tertutup |
| **Keputusan manusia** | Log review, waktu approval, siapa yang stempel | Tidak terbuka |
| **Keluaran operasional** | Target bank, perintah serangan, CDE (collateral damage estimate) | Sebagian dari kesaksian + dokumen SITS |
| **Dampak di lapangan** | Koordinat serangan, korban, bangunan hancur, waktu | Bisa diaudit lewat OSINT, satelit, laporan korban |

Tanpa akses ke tiga baris atas, forensik publik bekerja di **lapisan keluaran + dampak + kesaksian internal**.

---

### 2. Metodologi forensik yang relevan

**A. Acquisition (pengumpulan bukti yang ada)**  
- Kesaksian multi-sumber (+972 / Local Call / Guardian).  
- Dokumen internal yang didapat media (SITS – Haaretz).  
- Pernyataan IDF (bantahan + pengakuan parsial soal decision-support).  
- OSINT: citra satelit sebelum/sesudah, geolokasi video, log waktu serangan, laporan korban & jurnalis.  
- Metadata publik (jika ada rekaman komunikasi atau file yang bocor di masa depan).

**B. Analysis**  
1. **Timeline reconstruction** — kapan target masuk daftar, kapan di-track, kapan diserang, siapa yang ada di lokasi.  
2. **Pattern analysis** — frekuensi serangan rumah keluarga vs bangunan militer; korelasi skor/daftar dengan korban sipil.  
3. **Error & bias inference** — dari klaim error ~10% + volume 37.000 → estimasi salah sasaran; uji apakah fitur proxy (ponsel, gender, usia, lokasi) mendominasi.  
4. **Human-in-the-loop stress test** — apakah review 20 detik memenuhi precaution IHL; apakah ada log yang membuktikan pemeriksaan data mentah.  
5. **XAI forensik (jika model pernah bocor)** — SHAP/LIME/Counterfactual untuk menjelaskan fitur mana yang mendorong skor tinggi.

**C. Network / edge forensics (lapisan SITS)**  
- Alur: sensor drone → SITS onboard → klasifikasi → teruskan ke C2 / ground.  
- Pertanyaan forensik: apakah keputusan “track / pass” tercatat; apakah ada human override log; latency dan gatekeeper otomatis.

**D. Attribution & command**  
- Siapa yang menetapkan threshold skor.  
- Siapa yang mengesahkan kebijakan CDE (collateral damage).  
- Apakah MAG (Military Advocate General) mereview per kategori atau hanya sampel.

---

### 3. Temuan yang sudah bisa ditegakkan dari bukti terbuka

1. **Sistem DSS targeting individu & struktur dipakai dalam skala besar** di Gaza (Lavender + Gospel).  
2. **Where’s Daddy?** mengarahkan serangan ke saat target berada di rumah — meningkatkan risiko korban keluarga.  
3. **Review manusia sering sangat singkat** (kesaksian: ±20 detik, kadang hanya cek gender).  
4. **SITS** membuktikan otomatisasi klasifikasi di edge (drone), dengan rekomendasi/keputusan AI onboard.  
5. **Error rate internal ~10%** disebut sumber — tanpa audit independen.  
6. Infrastruktur AI/data yang diasah di Gaza diperluas ke teater lain (dokumen & laporan operasional).

Ini cukup untuk **pola operasional** dan **risiko IHL** (distinction, precaution, proportionality).  
Belum cukup untuk **forensik model lengkap** atau **command responsibility nama-per-nama** tanpa dokumen kebijakan.

---

### 4. Celah forensik yang sengaja sulit ditutup

- Tidak ada chain of custody untuk model & dataset.  
- Tidak ada export log keputusan per target yang bisa diaudit pihak ketiga.  
- Klasifikasi penuh menghalangi expert witness independen menjalankan model ulang.  
- Bantahan resmi tanpa data tandingan yang bisa diuji = deadlock epistemik.

Akibatnya: forensik digital publik kuat di **dampak + proses di lapangan**, lemah di **black box teknis**.

---

### 5. Kerangka audit yang bisa dipakai (jika akses terbuka / bocor)

```
1. Hash & image model + dataset (integrity)
2. Feature inventory & data lineage
3. Threshold & policy versioning (siapa ubah, kapan)
4. Replay: input → skor → rekomendasi → approval log → strike
5. XAI: SHAP/LIME per sampel target
6. False positive audit pada ground-truth independen
7. CDE policy vs actual civilian harm (statistik)
8. Command chain mapping (unit → MAG → political)
```

Tanpa langkah 1–3 dan 8, audit hanya bisa parsial.

---

### 6. Kesimpulan forensik

**Sistem targeting AI IDF (Lavender–Gospel–Where’s Daddy?–SITS) sudah terbukti secara operasional** lewat kesaksian internal dan dokumen yang didapat media.  

**Forensik digital publik saat ini:**  
- mampu merekonstruksi **cara kerja di lapangan** dan **dampak**,  
- tidak mampu membongkar **model, data latih, threshold resmi, dan surat kebijakan CDE** karena lapisan itu diklasifikasikan.

Itu bukan kegagalan metode forensik.  
Itu hasil dari arsitektur yang memisahkan **efek mematikan di dunia nyata** dari **bukti teknis yang bisa diuji di pengadilan atau oleh auditor independen**.

Forensik yang masih bisa digarap sekarang: OSINT timeline serangan, korelasi pola rumah keluarga, dokumentasi korban, dan penyusunan berkas yang siap jika suatu saat log/model bocor atau dipaksa dibuka lewat proses hukum internasional.  

## [[Analisa Forensik Kesaksian Intelijen Lavender]] 