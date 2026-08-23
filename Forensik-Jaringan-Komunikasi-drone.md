**Forensik Jaringan Komunikasi Drone**

Fokus: bagaimana jejak komunikasi antara drone, ground control, relay, dan pusat komando bisa dianalisis secara forensik — termasuk dalam konteks sistem seperti Hermes + SITS.

---

### 1. Arsitektur komunikasi yang relevan

Drone militer (tipe MALE seperti Hermes 450/900) biasanya punya beberapa jalur:

| Jalur | Fungsi | Karakter forensik |
|-------|--------|-------------------|
| **C2 / Command & Control** | Perintah terbang, mode misi, override | Enkripsi kuat, frekuensi militer, sering anti-jam |
| **Video / ISR downlink** | Feed kamera, metadata sensor | Bandwidth tinggi; kadang terkompresi + metadata (timestamp, geolocation, sensor ID) |
| **Telemetry** | Posisi, attitude, health, battery, link quality | Periodik, pola teratur — berguna untuk rekonstruksi timeline |
| **Relay / mesh / satcom** | Jika beyond-line-of-sight | Bisa lewat UAV lain, ground relay, atau satelit |
| **Onboard AI → C2** (SITS-style) | Hasil deteksi/klasifikasi, keputusan track/pass | Bukan video mentah saja, melainkan **pesan keputusan** + metadata target |

SITS menambah lapisan: selain stream sensor, ada **output algoritmik** (target candidate, class, confidence, action recommendation) yang dikirim ke komando atau unit lain.

---

### 2. Objek forensik di jaringan drone

1. **Packet / frame capture** (jika ada akses ke link atau recorder)  
2. **Log ground control station (GCS)** — perintah yang dikirim, waktu, operator ID  
3. **Onboard flight logs** — jika black box / crash recovery / maintenance download  
4. **Metadata video** — timestamp, koordinat, sensor mode, kadang target overlay  
5. **Pesan decision-support** — “target detected / classified / handed off” (jika protokol tercatat)  
6. **Hand-off log antar-drone** — kapan tracking dipindah ke platform lain  
7. **RF environment** — frekuensi, hopping, jamming indicators (dari sisi spectrum monitoring)

---

### 3. Metode forensik jaringan (tingkat prinsip)

**A. Acquisition**  
- Mirror traffic di ground segment (GCS, relay station, C2 server) jika legal/authorized.  
- Ambil image storage GCS + drone (jika drone mendarat/dirawat).  
- Rekam spektrum (bukan untuk decode isi enkripsi, tapi untuk timeline aktivitas link).  
- Kumpulkan time-sync dari GPS/NTP di semua node.

**B. Analysis**  
1. **Timeline reconstruction**  
   - Kapan link up/down  
   - Kapan mode ISR → track → strike coordination  
   - Latency antara deteksi onboard dan perintah dari darat  

2. **Flow analysis**  
   - Siapa berbicara ke siapa (drone ↔ GCS ↔ C2 ↔ unit lain)  
   - Volume data: video vs telemetry vs “decision messages”  
   - Pola burst saat klasifikasi target (indikasi SITS aktif)  

3. **Metadata & content (jika terdekripsi / plain di segmen tertentu)**  
   - Koordinat target yang dikirim  
   - Class label / confidence  
   - Operator approval timestamp  

4. **Anomaly**  
   - Perintah tanpa video pendukung  
   - Track hand-off otomatis tanpa konfirmasi manusia  
   - Drop link tepat sebelum/ sesudah peristiwa kinetik  

5. **Correlation**  
   - Samakan timestamp komunikasi dengan:
     - waktu serangan di lapangan  
     - log Where’s Daddy? / target bank  
     - citra satelit / laporan korban  

**C. Tools umum (ranah sipil / lab)**  
Wireshark/tcpdump (jika capture IP-based), analisis PCAP, parser telemetry proprietary (butuh spesifikasi), tools video forensics (Exif, frame timing), spectrum analyzers untuk aktivitas RF.  
Untuk link militer terenkripsi: forensik sering berhenti di **metadata & timing**, bukan isi payload.

---

### 4. Tantangan khusus sistem militer (Hermes/SITS-class)

| Tantangan | Dampak forensik |
|-----------|------------------|
| Enkripsi end-to-end / link militer | Isi perintah & video sering tidak bisa dibaca tanpa kunci |
| Frequency hopping / LPI | Sulit di-intercept secara pasif |
| Air-gapped / private network segmen | Tidak ada “internet trail” |
| Onboard processing (SITS) | Keputusan sudah diambil di udara; yang turun ke darat bisa hanya ringkasan |
| Multi-path (mesh, satcom) | Rantai bukti terpecah di banyak node |
| Klasifikasi dokumen | Log lengkap jarang keluar ke auditor independen |

Kesimpulan praktis: tanpa akses ke GCS logs, kunci, atau recorder resmi, forensik publik **hampir tidak bisa membongkar isi komunikasi**. Yang masih mungkin:  
- rekonstruksi **kapan** drone aktif di sektor mana (OSINT + spektrum + kesaksian),  
- korelasi waktu serangan dengan pola operasi drone,  
- analisis dokumen internal (seperti yang didapat Haaretz soal SITS) sebagai bukti arsitektur.

---

### 5. Forensik dalam konteks targeting (Gaza / multi-teater)

Alur yang relevan untuk audit:

```
Sensor drone
    ↓
SITS onboard (deteksi + klasifikasi + putuskan track/pass)
    ↓
Pesan ke C2 / pilot / ground  (+ video/metadata)
    ↓
Integrasi target bank / DSS lain (Lavender/Gospel layer)
    ↓
Keputusan serangan + eksekusi
```

Pertanyaan forensik kunci:
- Apakah ada log “SITS recommended → human approved”?  
- Berapa lama jeda deteksi → serangan?  
- Apakah hand-off antar-drone tercatat?  
- Apakah metadata lokasi target berasal dari ponsel, visual, atau fusion — dan apakah itu cukup untuk distinction IHL?

Dokumen Haaretz memperkuat bahwa **lapisan onboard sudah melakukan klasifikasi dan keputusan teruskan**. Forensik jaringan idealnya membuktikan apakah keputusan itu hanya saran atau de facto pemicu rantai kinetik.

---

### 6. Apa yang bisa dilakukan tanpa akses militer

1. **OSINT temporal-spatial** — petakan jam terbang, zona, korelasikan dengan serangan.  
2. **Document forensics** — analisis laporan internal yang bocor/didapat media (SITS, dll.).  
3. **Victim & strike database** — bangun timeline independen.  
4. **Policy gap analysis** — bandingkan klaim “decision support” dengan absennya log audit publik.  
5. Siapkan kerangka akuisisi **jika** suatu saat log GCS, black box, atau traffic capture tersedia lewat proses hukum / leak.

---

### Ringkas

**Forensik jaringan komunikasi drone** = rekonstruksi siapa bilang apa, kapan, lewat jalur mana, dan bagaimana output AI onboard (SITS) masuk ke rantai targeting.

Pada sistem militer terenkripsi, isi payload biasanya tertutup.  
Nilai forensik terbesar saat ini ada pada:  
**metadata & timing**, **dokumen arsitektur (Haaretz SITS)**, **korelasi dengan dampak di lapangan**, dan **kesaksian operasional**.

Tanpa log GCS + kunci + recorder resmi, black box komunikasi tetap hitam — tapi pola “drone sebagai generator target real-time” sudah cukup terdokumentasi untuk analisis forensik tingkat arsitektur dan dampak.

## [[Analisis log GCS]]