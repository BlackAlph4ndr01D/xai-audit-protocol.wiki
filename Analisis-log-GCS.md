**Analisis Log GCS × SITS**

GCS = **Ground Control Station** (stasiun kendali darat).  
SITS = **Server in the Sky** (AI onboard di Hermes).  

Log GCS adalah jejak di sisi darat: apa yang dikirim ke drone, apa yang diterima dari drone, dan apa yang operator/sistem lakukan terhadap output SITS.

---

### 1. Apa yang biasanya tercatat di log GCS (arsitektur umum)

| Kategori log | Isi tipikal | Relevansi SITS |
|--------------|-------------|----------------|
| **Link & session** | Waktu connect/disconnect, kualitas link, handover frekuensi/satcom | Kapan drone “hidup” di jaringan |
| **Command uplink** | Mode terbang, waypoint, sensor on/off, track request, weapon enable (jika ada) | Apakah manusia meminta track setelah saran SITS |
| **Telemetry downlink** | Posisi, attitude, health, sensor status | Rekonstruksi posisi saat deteksi |
| **ISR / video metadata** | Timestamp, footprint kamera, mode EO/IR | Korelasi visual dengan klaim target |
| **Pesan decision-support** | Target candidate, class, confidence, “track / pass / hand-off” | **Inti forensik SITS** — output algoritma yang sampai ke darat |
| **Operator action** | Klik approve, reject, re-task, mark target, request strike coordination | Human-in-the-loop nyata atau formalitas |
| **Cue ke sistem lain** | Kirim ke C2, pilot, unit darat, target bank | Apakah SITS memicu rantai lebih luas |
| **Alert & error** | Lost link, sensor fault, SITS timeout | Anomali sebelum/sesudah peristiwa |

Tanpa kategori “pesan decision-support” + “operator action”, log GCS hanya jadi log penerbangan biasa — bukan bukti rantai targeting.

---

### 2. Pertanyaan forensik yang diajukan ke log GCS–SITS

1. **Deteksi → notifikasi**  
   Kapan SITS mengirim “target detected/classified”?  
   Berapa latency ke layar GCS?

2. **Notifikasi → tindakan manusia**  
   Berapa detik/menit sampai operator approve, reject, atau ignore?  
   Apakah ada default “auto-track” tanpa klik?

3. **Tindakan → efek**  
   Apakah setelah approve ada uplink “track this ID”, hand-off ke drone lain, atau cue ke strike cell?

4. **Hand-off otomatis**  
   Dokumen Haaretz menyebut SITS bisa mengalihkan tracking antar-drone.  
   Log GCS harusnya mencatat: drone A lost track → drone B took over — dengan/ tanpa perintah operator.

5. **Korelasi kinetik**  
   Samakan timestamp pesan SITS + aksi GCS dengan waktu serangan di koordinat terkait.

6. **Audit trail completeness**  
   Apakah setiap rekomendasi SITS punya ID unik yang bisa dilacak sampai keputusan akhir?  
   Atau hanya ringkasan yang tidak bisa di-replay?

---

### 3. Pola yang dicari analis (jika log tersedia)

| Pola | Interpretasi forensik |
|------|------------------------|
| Rekomendasi SITS → approve < 30 detik, berulang | Oversight tipis; mirip “rubber stamp” di DSS lain |
| Banyak “pass to C2/ground” tanpa reject tercatat | Sistem cenderung meneruskan, bukan menyaring |
| Hand-off antar-drone tanpa command uplink | Otonomi manajemen formasi (sesuai klaim dokumen) |
| Burst pesan klasifikasi sebelum gelombang serangan | SITS sebagai generator target real-time |
| Lost link / gap log tepat di jendela serangan | Celah bukti; perlu sumber lain (kesaksian, OSINT) |
| Operator ID sama untuk ratusan approval | Beban kognitif ekstrem → risiko formalitas |

---

### 4. Realitas akses (penting)

**Log GCS SITS IDF tidak ada di ranah publik.**

Yang ada:
- deskripsi arsitektur dari **dokumen internal yang didapat Haaretz** (SITS onboard menganalisis, mengklasifikasi, memutuskan track/pass, mengelola formasi),
- kesaksian operasional soal drone sebagai target/intel generator,
- tidak ada file log GCS yang bisa di-hash, di-parse, atau di-replay oleh auditor independen.

Jadi analisis di bawah ini adalah **kerangka forensik** (apa yang *harus* ada di log dan bagaimana membacanya), bukan hasil pembacaan log aktual.

---

### 5. Prosedur analisis jika log suatu saat tersedia

```
1. Integrity
   - Hash file log, verifikasi chain of custody
   - Cek clock sync (GPS/UTC) antar GCS, drone, C2

2. Parsing
   - Pisahkan: link, command, telemetry, SITS messages, operator events
   - Normalisasi timestamp

3. Session reconstruction
   - Satu sorti = satu timeline
   - Tandai setiap SITS alert + respons manusia

4. Decision chain
   - SITS output ID → operator action → uplink/cue → (jika ada) strike coordination

5. Statistics
   - Distribusi waktu approve/reject
   - Rasio auto-hand-off vs manual
   - Frekuensi “pass” tanpa review lanjutan

6. Cross-source
   - Cocokkan dengan target bank, Where’s Daddy?, log serangan, OSINT korban
```

Tanpa langkah 1 dan 6, kesimpulan mudah digugat.

---

### 6. Hubungan dengan accountability

Log GCS adalah salah satu dari sedikit tempat di mana **klaim “human-in-the-loop”** bisa diuji:

- Jika log menunjukkan operator selalu mereview dengan waktu memadai + data mentah → klaim DSS lebih kuat.  
- Jika log menunjukkan approve massal dalam hitungan detik, atau auto-forward tanpa aksi manusia → klaim itu lemah, dan SITS berfungsi lebih dekat ke **filter otomatis dalam kill chain**.

Karena log tidak dibuka, pengujian itu belum bisa dilakukan secara independen.  
Dokumen Haaretz hanya membuktikan **arsitektur** (ada rekomendasi/keputusan AI onboard).  
Log GCS-lah yang akan membuktikan **praktik** (apakah manusia benar-benar mengendalikan atau hanya menandatangani).

---

### Ringkas

**Analisis log GCS SITS** = membedah jejak di stasiun darat: kapan AI onboard mengirim klasifikasi/rekomendasi, apa yang operator lakukan, dan apakah itu memicu track, hand-off, atau rantai serangan.

Secara forensik, log itu krusial untuk menguji human oversight.  
Secara fakta publik: log tersebut **tidak tersedia**; yang tersedia baru deskripsi sistem dari dokumen internal yang dilaporan Haaretz.

Kerangka di atas siap dipakai jika suatu saat log (atau cuplikannya) masuk ke proses hukum, audit, atau kebocoran yang bisa diverifikasi.

## [[Analisis Forensik Log GCS]]