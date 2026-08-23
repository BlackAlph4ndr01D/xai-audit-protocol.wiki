**Dokumen kebocoran / internal SITS — Haaretz (Juni 2026)**

### Apa yang terjadi
Reporter **Haaretz** (termasuk Omer Benjakob) memperoleh **dokumen internal IDF** tentang armada drone dan sistem AI onboard. Laporan utama terbit sekitar **5 Juni 2026**, berjudul variasi dari *“Server in the Sky”: How Israeli Drones Became a ‘Target and Intel Generator’ Over Gaza*.

Ini bukan dump publik penuh (bukan Wikileaks-style PDF lengkap di internet). Media mendapat akses ke dokumen internal, lalu melaporkan isinya. Dokumen aslinya tetap tidak dibuka ke publik secara utuh.

---

### Isi inti yang dilaporkan dari dokumen

**1. Server in the Sky (SITS)**  
- Komputer + software analitik **dipasang di badan drone** (onboard).  
- Bukan hanya streaming video ke darat — pemrosesan AI terjadi di udara.  
- Fungsi menurut dokumen:
  - menganalisis data sensor & kamera secara mandiri,
  - **mendeteksi target**,
  - **mengklasifikasi**,
  - memutuskan: dilacak terus, atau diteruskan ke pusat komando / pilot / pasukan darat.  
- Disebut memberi **“AI-based recommendations and decisions”**, dan digolongkan sebagai bagian dari sistem *decision-support*.

**2. Platform**  
- **Hermes 450** (Zik) dan **Hermes 900** (Kochav) — produksi **Elbit Systems**.  
- Dipakai intensif di Gaza dan Lebanon; kemudian juga teater lain (termasuk Iran menurut pelaporan lanjutan).

**3. Skala operasi**  
- Setelah 7 Oktober 2023, jam terbang drone naik **sekitar 5 kali**.  
- Armada digambarkan sebagai **“highly effective target and intel generator”** — generator target + intelijen, bukan sekadar kamera terbang.

**4. Computer vision & swarm**  
- Swarm drone intel + strike memakai computer vision untuk:
  - menemukan,
  - klasifikasi,
  - pemetaan,
  - berbagi target/video real-time ke unit tempur.  
- Jika satu drone kehilangan visual / menghindar, sistem bisa **mengalihkan tugas tracking** ke drone lain di sektor yang sama (manajemen formasi otomatis).

**5. Sensor tambahan**  
- Dokumen menyebut integrasi dengan ELINT/SIGINT, observation/target-marking, electronic warfare, radar (termasuk IAI), serta sistem wide-area seperti **WAPS** (hingga ±80 km² dari satu pesawat, arsip visual untuk rekonstruksi peristiwa).  
- Di Hermes 900: integrasi **Spectro** untuk deteksi/track drone musuh dari Lebanon/Suriah.

---

### Apa yang **tidak** ada di laporan publik

| Item | Status |
|------|--------|
| PDF/dokumen mentah lengkap | Tidak dipublikasikan |
| Source code SITS | Tidak ada |
| Dataset training / label | Tidak ada |
| Error rate resmi | Tidak disebutkan |
| Rantai siapa yang mengesahkan “otomatisasi klasifikasi” | Tidak terbuka |
| Apakah SITS bisa menembak tanpa manusia | Dokumen menekankan rekomendasi/keputusan analitik + decision-support; bukan klaim full autonomous kill |

Jadi: ini **bukti dokumenter** soal arsitektur onboard AI di drone, lebih kuat dari sekadar rumor — tapi masih disaring lewat jurnalisme, bukan arsip mentah yang bisa diaudit siapa saja.

---

### Hubungan dengan rantai targeting yang lebih luas

SITS berada di **lapisan sensor → klasifikasi → distribusi target**.  

Bukan pengganti Lavender/Gospel (yang lebih ke skor individu & target bank struktur), melainkan **mesin di udara** yang terus mengisi dan menyegarkan aliran intel/target ke komando dan unit di lapangan.  

Di Gaza: intensitas tinggi + generator target.  
Lalu kemampuan serupa dilaporkan dipakai di Lebanon dan diperluas ke teater lain.

---

### Ringkas

**Dokumen Haaretz = internal IDF tentang SITS + armada Hermes**, yang membuktikan:
- AI onboard di drone,
- deteksi & klasifikasi otomatis,
- keputusan teruskan/lacak,
- peran sebagai generator target & intel dalam skala perang Gaza–Lebanon (dan seterusnya).

Bukan leak kode atau kebijakan collateral damage.  
Tapi salah satu bukti dokumenter paling konkret soal **otomatisasi di lapisan drone** yang tersedia di ranah publik sampai sekarang.

Sumber: laporan Haaretz Juni 2026 (dokumen internal yang diperoleh redaksi); ringkasan sekunder di Wikipedia AI-assisted targeting & media yang mengutip Haaretz.

## [Batas Bukti Lemah](https://github.com/BlackAlph4ndr01D/xai-audit-protocol/wiki/Batas-bukti-yang-lemah---tertutup)