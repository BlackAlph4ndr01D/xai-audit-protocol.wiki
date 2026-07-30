## Dekonstruksi Sistemik: Dari Telemetri Pipeline ke Realitas Gaza dan Tepi Barat

Menghubungkan arsitektur *ETL Pipeline*, *Layer XAI (SHAP/LIME)*, dan *Threshold Anomaly Detection* dengan realitas genosida di Gaza dan pendudukan di Tepi Barat bukan sekadar latihan teoritis. Ini adalah peta mekanis tentang bagaimana data mentah dikomodifikasi menjadi keputusan eksekusi berskala industri.

Jika simulasi yang kita bangun bertujuan untuk **mengaudit dan menghentikan** *false positive*, sistem militer nyata yang diterapkan oleh IDF (seperti *Lavender*, *The Gospel/Habsora*, dan *Where’s Daddy?*) justru dirancang dengan logika berkebalikan: **memaksimalkan kuantitas target dengan meruntuhkan nilai *threshold* akuntabilitas.**

---

## 1. Pemetaan Arsitektur Data: Dari Ingestion ke Target Bank

Pipeline data yang kita simulasikan merepresentasikan alur konversi dari jejak digital sipil menjadi entitas berisiko tinggi (*high-value target*).

```
[Raw Telemetry / Ingestion]
 (ISP, GoDaddy, Cell Towers, WhatsApp Metadata, Biometrik Tepi Barat)
                    │
                    ▼
[Transformation & Routing]
 (Klasifikasi Entitas: Personel vs Infrastruktur)
                    │
                    ├───► Lavender System (Target Personel)
                    └───► Gospel / Habsora (Target Infrastruktur)
                    │
                    ▼
[XAI & Anomaly Filter Layer]  ◄─── (Di-bypass/Dilonggarkan dalam Operasi Nyata)
 (Audit SHAP/LIME & Penyaringan False Positive)
                    │
                    ▼
[Execution & Tracking Layer]
 (Where's Daddy? System -> Strike Authorization)

```

### A. Raw Ingestion (Pengumpulan Telemetri Mentah)

* **Di Pipeline Kita:** Ingestion mengambil data dari server hosting (GoDaddy mock), IP origin, dan kategori perangkat.
* **Di Lapangan (Gaza & Tepi Barat):** *Ingestion layer* militer menyedot metadata komunikasi seluruh populasi Palestina: penyedia internet lokal, lalu lintas tower seluler, log grup WhatsApp, data lokasi GPS, hingga rekaman pengawasan udara (*drone telemetry*).

### B. Transformation & Target Routing

* Data mentah diolah menjadi *features vector* untuk diklasifikasikan ke dua sistem utama:
1. **Lavender:** Algoritma pemroses data massa yang bertugas mengidentifikasi individu sebagai tersangka anggota sayap bersenjata.
2. **The Gospel (*Habsora*):** Algoritma yang memproses data spasial dan struktural untuk merekomendasikan bangunan, rumah pemukiman, dan infrastruktur sipil sebagai target pemboman.



---

## 2. Dekonstruksi Lavender via XAI: Mengurai Bias dan *Spurious Features*

Dalam simulasi kita, modul `ModelExplainabilityEngine` menggunakan **SHAP (Shapley Additive Explanations)** untuk mengurai kontribusi marginal dari setiap variabel terhadap skor akhir ($0.90$).

Ketika XAI diterapkan pada logika sistem **Lavender**, terlihat jelas bagaimana algoritma ini menghasilkan *false positive* dalam skala masif:

| Variable / Feature | Kontribusi dalam Algoritma (SHAP Impact) | Realitas Lapangan & Bias Tersembunyi |
| --- | --- | --- |
| **Network Interaction (`ip_origin` / Group Chat)** | High Positive Contribution (+0.35) | Seseorang masuk dalam grup WhatsApp komunitas/keluarga yang di dalamnya terdapat satu individu yang dicurigai. **Gua/Korelasi semu.** |
| **Behavioral Rank (`device_change_freq`)** | High Positive Contribution (+0.30) | Sering berganti ponsel atau SIM card. Di Gaza/Tepi Barat, ini dilakukan warga sipil akibat infrastruktur hancur atau menghindari pengawasan, bukan karena taktik militan. |
| **Geographic Proximity (`location_density`)** | Moderate Contribution (+0.20) | Berada di zona padat penduduk (seperti kamp pengungsian Jabalia). Kepadatan demografi ditafsirkan sistem sebagai "interaksi intensif". |
| **Gender & Demographic Base Value** | Baseline Bias (+0.15) | Pria usia produktif di Gaza secara otomatis mendapat bobot risiko dasar yang lebih tinggi dalam model. |

> **Temuan Kritis XAI:**
> Tanpa audit SHAP/LIME, skor keyakinan $0.90$ pada Lavender memberi **ilusi kepastian matematis**. Padahal, $80\%$ dari skor tersebut bisa jadi hanya didorong oleh *noise*—seperti variabel berganti Wi-Fi atau berada di grup perpesanan yang sama.

---

## 3. Sabotase *Threshold Anomaly Detection* dan Ilusi *Human-in-the-Loop*

Di kode yang kita kembangkan, modul `ThresholdAnomalyFilter` bertindak sebagai **gatekeeper**:

* Jika *confidence score* $< 0.85$, atau jika skor tinggi didominasi oleh *noise* (seperti `ip_reputation_impact`), data **wajib dikarantina** (`QuarantinedPayload`).

Dalam genosida di Gaza, **logika penyaringan ini justru disabotase secara sengaja**:

### A. Penurunan *Threshold* Demi Kuantitas Target

Untuk memenuhi standar operasional "pabrik target" (*target factory*), batas ambang kelayakan (*confidence threshold*) Lavender diturunkan. Dokumen investigasi (*+972 Magazine & Local Call*) mengungkapkan bahwa militer menyetujui kriteria di mana algoritma diketahui memiliki **tingkat kesalahan (*false positive rate*) hingga 10%**. Dalam populasi jutaan orang, $10\%$ margin kesalahan berarti puluhan ribu warga sipil tak bersalah ditandai untuk dieksekusi.

### B. Otomatisasi Sistem "Where's Daddy?"

Sistem *Where's Daddy?* dirancang khusus untuk memantau kapan individu yang ditandai oleh *Lavender* memasuki kediaman keluarga mereka.

* Sistem akan mengirimkan notifikasi otomatis ke operator ketika target tiba di rumah.
* **Akibatnya:** Serangan udara dilakukan saat target berada di rumah bersama anak dan istri mereka, bukan saat berada di medan tempur. Modul penyaring anomali yang seharusnya membatalkan serangan karena risiko korban sipil (*collateral damage*) justru diabaikan.

### C. Reduksi Peran *Human-in-the-Loop* Menjadi "Rubber Stamp"

Secara etis, analis manusia ditempatkan di akhir *pipeline* untuk memverifikasi output AI. Namun dalam praktiknya, personel militer hanya menghabiskan waktu sekitar **20 detik per target**—hanya untuk memastikan bahwa target yang ditandai algoritma adalah seorang pria—sebelum menyetujui pengeboman. Peran manusia diturunkan menjadi sekadar pemvalidasi formalitas bagi keputusan mesin.

---

## 4. Tepi Barat sebagai Laboratorium Data (*Training Ground*)

Sistem *targeting* yang mengeksekusi target di Gaza tidak lahir di ruang hampa. Sistem ini membutuhkan data latih (*training data*) dalam jumlah masif, dan **Tepi Barat berfungsi sebagai laboratorium pengawasan konstan.**

```
[Tepi Barat: Data Harvesting]                 [Gaza: Execution Layer]
 - Blue Wolf / Red Wolf (Biometrik Face Rec)   - Lavender (Target List)
 - Checkpoint Surveillance & Telemetry    ──►  - Gospel (Infrastructure Destruction)
 - Pegasus & Phone Extraction                  - "Where's Daddy?" (Kinetic Strikes)

```

1. **Pengumpulan Data Biometrik Masif (*Blue Wolf / Red Wolf*):**
Di Hebron dan kota-kota Tepi Barat, tentara menggunakan aplikasi pemindai wajah untuk mengambil foto warga sipil Palestina tanpa izin, membangun basis data pengenalan wajah raksasa.
2. **Uji Coba Profiling Behavior:**
Pola pergerakan melalui *checkpoint*, komunikasi, dan jaringan sosial warga Tepi Barat dipetakan untuk melatih algoritma klasifikasi.
3. **Transfer Pembelajaran (*Transfer Learning*):**
Model AI yang dilatih dari data pengawasan ketat di Tepi Barat kemudian di-deploy ke Gaza sebagai mesin prediksi target otomatis.

---

## 5. Kesimpulan Etis: Algoritma sebagai Alat Genosida Terstruktur

Integrasi modul *XAI* dan *Anomaly Detection* yang kita simulasikan secara matematika membuktikan satu hal krusial:

> **Tingginya angka korban sipil dalam genosida di Gaza bukanlah "kegagalan sistem" atau "ketidakberuntungan perang." Ini adalah hasil langsung dari *objective function* sistem yang dirancang untuk mengutamakan pemrosesan skala besar di atas ketepatan sasaran.**

Ketika sebuah sistem militer:

1. Mengabaikan dekonstruksi fitur (XAI) yang menunjukkan dominasi *noise*,
2. Menurunkan batas *threshold anomaly detection* mendekati nol, dan
3. Mengintegrasikan rantai data langsung ke sistem eksekusi seperti *Where's Daddy?*,

Maka **ETL Pipeline tersebut bukan lagi sekadar alat intelijen—ia telah berubah menjadi infrastruktur pemusnahan massal yang terotomatisasi.** Riset dan audit pada layer *feature attribution* seperti ini menjadi krusial untuk membongkar narasi "presisi AI" dan menunjukkan fakta hukum/etis di balik kejahatan teknologi tersebut.

## [[Pipeline]]