**Forensik Log Drone Onboard**

Log onboard = rekaman yang tersimpan **di dalam drone** (flight computer, mission computer, storage payload), bukan di GCS. Ini “black box” sisi udara: apa yang pesawat alami, apa yang sensor lihat, dan (pada sistem seperti SITS) apa yang AI putuskan sebelum data dikirim ke darat.

---

### 1. Jenis log onboard yang relevan

| Jenis | Isi tipikal | Nilai forensik |
|-------|-------------|----------------|
| **Flight log** | Posisi, attitude, kecepatan, mode autopilot, waypoint | Rekonstruksi jalur terbang |
| **System / health** | Boot, error, reboot, suhu, voltage, link status | Kapan sistem stabil/gagal |
| **Sensor / payload** | Mode kamera, recording on/off, FOV, timestamp frame | Korelasi visual dengan peristiwa |
| **Mission / event** | Mulai misi, zone masuk/keluar, trigger operator | Batas misi resmi |
| **AI / DSS onboard (SITS-class)** | Deteksi, class, confidence, track ID, keputusan track/pass/hand-off | **Inti targeting otomatis** |
| **Comms buffer** | Antrian pesan ke GCS, retry, drop | Apa yang sempat / tidak sempat terkirim |
| **Weapon / effector** (jika ada) | Arm, laser designate, release — jarang di ISR murni | Rantai kinetik langsung |
| **Crash / emergency** | Last seconds, stack fault | Investigasi insiden |

Tidak semua drone menyimpan semua kategori. Semakin “smart” (onboard AI), semakin penting log event AI.

---

### 2. Tujuan forensik log onboard

1. **Rekonstruksi independen dari GCS** — drone sebagai saksi yang tidak bergantung pada operator darat.  
2. **Verifikasi klaim SITS-style** — apakah klasifikasi & keputusan benar-benar terjadi di udara.  
3. **Timeline sensor → keputusan → (mungkin) uplink** — tanpa menunggu log darat.  
4. **Integritas** — apakah data dihapus, ditruncate, atau tidak sinkron.  
5. **Korelasi** dengan serangan, korban, atau log GCS (jika keduanya ada).

---

### 3. Tahapan analisis

**1) Acquisition**  
- Ambil storage secara forensik (image bit-bit, bukan copy file biasa).  
- Hash (SHA-256) seluruh image + partisi.  
- Catat: serial drone, waktu unduh, siapa yang mengakses, rantai custody.  
- Jika drone hancur: chip-off / recovery dari modul yang masih utuh (lab khusus).

**2) Integrity & timebase**  
- Cek clock sumber: GPS time vs internal RTC.  
- Deteksi gap, overwrite (circular buffer), atau wipe.  
- Samakan ke UTC untuk korelasi eksternal.

**3) Parsing**  
- Flight log (sering format vendor: binary, ulog-like, proprietary).  
- Event AI: `t`, `object_id`, `class`, `confidence`, `bbox/geo`, `action` (track/pass/hold).  
- Link events: lost link, reacquire, hand-off request.

**4) Session / sortie rebuild**  
- Takeoff → on station → ISR windows → AI alerts → hand-off → RTB/land/crash.  
- Satu timeline per sorti.

**5) Decision chain onboard**

```
Sensor frame / track
    → Deteksi (model vision)
    → Klasifikasi + confidence
    → Kebijakan onboard (threshold, ROE proxy)
    → Action: track | pass ke GCS/C2 | hand-off ke drone lain | ignore
    → (Opsional) entry di comms buffer / ACK dari darat
```

**6) Statistik**  
- Frekuensi deteksi vs yang diteruskan.  
- Distribusi confidence saat “pass”.  
- Latency deteksi → keputusan onboard.  
- Jumlah hand-off otomatis tanpa command dari GCS.

**7) Cross-check**  
- Cocokkan dengan log GCS (jika ada): apakah setiap “pass” muncul di darat?  
- Cocokkan dengan waktu serangan / OSINT di koordinat terkait.

---

### 4. Indikator forensik penting

| Temuan | Interpretasi |
|--------|--------------|
| Event AI “pass/track” tanpa uplink command terkait | Keputusan edge dominan |
| Confidence rendah tetap di-pass | Threshold longgar / kebijakan agresif |
| Hand-off antar-drone tercatat di log | Manajemen formasi otomatis (sesuai narasi SITS) |
| Buffer penuh / drop pesan ke GCS | Darat tidak selalu terima keputusan penuh |
| Gap log di jendela kritis | Bukti tidak lengkap atau circular overwrite |
| Clock drift vs GCS | Timeline gabungan bisa digugat |
| Tidak ada field operator_id di keputusan | Keputusan murni mesin di udara |

---

### 5. Tantangan khusus

- Format **proprietary** (Elbit/IAI/vendor lain) — parser tidak publik.  
- Enkripsi at-rest / secure element — butuh kunci atau akses maintenance.  
- Circular buffer — data lama tertimpa.  
- Drone hilang/hancur — akuisisi fisik mustahil atau parsial.  
- Kebijakan retensi militer — log bisa di-wipe setelah misi.  
- Klasifikasi — bahkan jika ada, jarang keluar ke auditor independen.

---

### 6. Hubungan dengan SITS (konteks yang sudah dibahas)

Dokumen internal yang dilaporan Haaretz menggambarkan SITS sebagai software onboard yang:
- menganalisis sensor,
- mendeteksi & mengklasifikasi,
- memutuskan track atau teruskan,
- mengelola formasi (hand-off).

**Log onboard** adalah satu-satunya tempat yang secara prinsip menyimpan jejak keputusan itu **sebelum** (atau independen dari) ringkasan yang sampai ke GCS.  

Tanpa log onboard:
- klaim “AI rekomendasi di udara” hanya dari deskripsi dokumen + perilaku sistem,  
- tidak bisa diuji per-event (deteksi X pada t=…, confidence=…, action=…).

Dengan log onboard (jika pernah tersedia):
- bisa diukur seberapa otomatis rantai sensor-to-cue,  
- bisa diuji apakah manusia di darat masih sempat mengintervensi.

---

### 7. Output analisis yang diharapkan

1. Timeline sorti (detik).  
2. Tabel event AI: waktu, class, confidence, action, geo.  
3. Statistik pass/track/ignore + latency.  
4. Daftar hand-off otomatis.  
5. Laporan integritas (gap, hash, clock).  
6. Korelasi dengan GCS / peristiwa lapangan (jika data ada).

---

### 8. Realitas akses

Log onboard armada operasional (Hermes + SITS dan sejenisnya) **tidak tersedia di publik**.  
Kerangka ini adalah metode forensik standar yang dipakai jika:

- drone jatuh dan di-recover oleh pihak yang berwenang,  
- log diunduh dalam audit/investigasi resmi,  
- atau cuplikan bocor dengan chain of custody yang bisa diverifikasi.

Tanpa image storage + parser + waktu yang andal, forensik onboard hanya bisa dibicarakan sebagai **kerangka**, bukan hasil audit konkret.

---

**Ringkas:**  
Forensik log drone onboard = membongkar black box di udara: jalur terbang, sensor, dan terutama jejak keputusan AI (deteksi→klasifikasi→track/pass/hand-off).  
Itu pelengkap wajib bagi forensik log GCS.  
GCS menunjukkan apa yang operator lihat/lakukan; onboard menunjukkan apa yang mesin putuskan sebelum (atau tanpa) campur tangan darat.

## [[Analisis Forensik Log GCS]]