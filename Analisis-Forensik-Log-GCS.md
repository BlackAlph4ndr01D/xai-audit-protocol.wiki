**Analisis Forensik Log GCS**  
*(Ground Control Station — stasiun kendali darat drone/UAV)*

Log GCS adalah rekaman aktivitas di sisi operator/sistem darat: perintah yang dikirim, data yang diterima, dan interaksi manusia–mesin. Dalam forensik digital, ini sering menjadi bukti paling dekat untuk menguji klaim “human-in-the-loop”.

---

### 1. Apa itu log GCS

GCS biasanya mencatat:

| Jenis log | Isi | Kegunaan forensik |
|-----------|-----|-------------------|
| **Session / link** | Connect, disconnect, kualitas sinyal, handover | Timeline kapan drone di bawah kontrol |
| **Command uplink** | Mode terbang, waypoint, sensor, track, arm/fire (jika ada) | Niat operator / sistem |
| **Telemetry** | Posisi, attitude, battery, health | Rekonstruksi jalur & kondisi |
| **Payload / ISR** | Metadata video, mode kamera, footprint | Korelasi visual dengan peristiwa |
| **Alert & AI/DSS messages** | Deteksi, klasifikasi, confidence, rekomendasi track/pass | Jejak sistem otomatis (mis. SITS) |
| **Operator events** | Klik, approve, reject, re-task, mark target | Bukti oversight manusia |
| **System / error** | Lost link, sensor fault, software exception | Anomali & celah bukti |
| **Cue / hand-off** | Kirim ke C2, drone lain, unit darat | Rantai ke sistem lain |

Semakin lengkap kategori di atas, semakin kuat rekonstruksi keputusan.

---

### 2. Tujuan forensik log GCS

1. **Timeline** — urutan detik demi detik: deteksi → notifikasi → aksi manusia → efek.  
2. **Atribusi** — siapa (operator ID / role) melakukan apa.  
3. **Human oversight** — berapa lama review; apakah ada aksi nyata atau hanya auto-forward.  
4. **Integritas** — apakah log diubah, dihapus, atau tidak sinkron waktunya.  
5. **Korelasi** — cocokkan dengan serangan, korban, target bank, atau sumber OSINT.

---

### 3. Tahapan analisis forensik

**Tahap 1 — Integrity & acquisition**  
- Hash file log (SHA-256 dll.).  
- Catat sumber (GCS mana, sorti mana, chain of custody).  
- Verifikasi clock: GPS/UTC di GCS, drone, dan server C2 harus selaras.  
- Cek celah (gap): periode tanpa entri bisa berarti lost link, rotasi file, atau penghapusan.

**Tahap 2 — Parsing & normalisasi**  
- Pecah log multi-format (biner proprietary, syslog-like, database, PCAP jika ada).  
- Samakan timestamp ke UTC.  
- Petakan field: `event_type`, `actor` (human/system), `target_id`, `lat/lon`, `confidence`, `action`.

**Tahap 3 — Session reconstruction**  
- Satu sorti / satu misi = satu timeline.  
- Tandai: takeoff, on-station, ISR aktif, alert AI, operator response, hand-off, RTB/land.

**Tahap 4 — Decision chain**  
Untuk setiap kandidat target:

```
[Alert AI/DSS] → [Tampil di GCS] → [Aksi operator / timeout]
        → [Uplink command / cue ke C2]
        → [Efek: track, hand-off, atau koordinasi serangan]
```

Ukur: latency alert→aksi, rasio approve/reject, frekuensi tanpa aksi manusia.

**Tahap 5 — Statistik & pola**  
- Distribusi waktu review.  
- Operator mana yang paling sering approve cepat.  
- Burst alert sebelum gelombang aktivitas kinetik.  
- Hand-off otomatis vs manual.

**Tahap 6 — Cross-validation**  
- Samakan dengan: log drone (jika ada), log C2, citra/video, laporan lapangan, OSINT waktu serangan.  
- Cari inkonsistensi (mis. “approved” di GCS tapi tidak ada track uplink).

---

### 4. Indikator forensik penting

| Temuan di log | Makna potensial |
|---------------|-----------------|
| Approve berulang < 20–30 detik | Oversight tipis / rubber stamp |
| Alert AI → auto-track tanpa event operator | Human-on-the-loop, bukan in-the-loop |
| Banyak “pass to C2” tanpa reject | Sistem cenderung meneruskan |
| Gap log di jendela kritis | Bukti tidak lengkap; perlu sumber lain |
| Clock drift antar node | Timeline bisa digugat di pengadilan |
| Operator ID generik / shared | Sulit atribusi individu |
| Tidak ada field “reason / evidence linked” | Keputusan tidak terdokumentasi alasannya |

---

### 5. Tantangan teknis

- Format log **proprietary** (vendor drone/GCS) — butuh spesifikasi atau reverse engineering legal.  
- Enkripsi at-rest / access control — tanpa wewenang, file tidak bisa dibaca.  
- Rotasi & retensi — log lama bisa terhapus sesuai kebijakan militer.  
- Multi-GCS / relay — jejak terpecah di beberapa stasiun.  
- AI onboard (SITS-class) — sebagian keputusan sudah terjadi di udara; GCS hanya menerima ringkasan.

---

### 6. Output yang diharapkan dari analisis

1. **Timeline misi** (detik).  
2. **Tabel keputusan** per target candidate: waktu alert, aksi manusia, latency, output.  
3. **Statistik oversight** (median waktu review, % tanpa aksi manusia).  
4. **Graf alur** GCS ↔ drone ↔ C2.  
5. **Temuan integritas** (gap, hash mismatch, clock issue).  
6. **Korelasi eksternal** dengan peristiwa di lapangan (jika data ada).

---

### 7. Konteks realitas (IDF / SITS)

Log GCS operasional sistem seperti Hermes + SITS **tidak tersedia di publik**.  
Kerangka di atas adalah metode standar forensik yang dipakai jika log diperoleh lewat:

- proses hukum / discovery,  
- audit internal yang dibuka,  
- atau kebocoran yang bisa diverifikasi integritasnya.

Tanpa file log + chain of custody, yang bisa dilakukan hanya analisis arsitektur (dari dokumen seperti laporan Haaretz soal SITS) dan korelasi OSINT — bukan forensik log dalam arti teknis penuh.

---

**Ringkas:**  
Forensik log GCS = membongkar jejak di stasiun darat untuk membuktikan urutan deteksi → notifikasi → aksi manusia → efek, serta menguji apakah kontrol manusia nyata atau formal.  
Intinya ada di field **alert/DSS + operator event + timestamp yang andal**.  
Tanpa itu, klaim “decision support dengan human control” sulit diuji secara forensik.

## [[Forensik Log Drone Onboard]]