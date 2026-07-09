 
 
# 📖 Dokumentasi Teknis: Protokol Forensik Digital, Audit XAI, dan Resistensi Algoritmik Sipil

Dokumentasi ini merinci arsitektur taktis, metodologi *Explainable AI* (XAI), pemanfaatan instrumen *open-source*, serta prosedur pengumpulan data (OSINT) yang digunakan sebagai sistem pertahanan sipil, audit forensik, dan dokumentasi hukum terhadap penggunaan sistem penargetan otomatis (*automated targeting systems*) di wilayah konflik.

---

## 1. Pendahuluan & Batasan Sistem

Dokumentasi ini berfokus pada **aspek defensif, audit forensik, dan pemetaan data** sebagai respons terhadap meluasnya implementasi sistem penargetan berbasis AI ofensif (seperti arsitektur deteksi anomali massa dan pengenalan pola geografis). Protokol sipil diorientasikan pada tiga pilar utama:

* **Sovereignty Data:** Pengumpulan data primer secara independen dari intervensi jaringan luar.
* **Algorithmic Auditing (XAI):** Melakukan *reverse-engineering* teoretis dan praktis terhadap bias serta akurasi sistem penargetan otomatis untuk membongkar mekanisme pengambilan keputusan *black-box* militer.
* **Evidentiary Archiving:** Standardisasi penyimpanan metadata digital agar valid sebagai bukti hukum internasional di hadapan Mahkamah Pidana Internasional (ICC/ICJ).

---

## 2. Taksonomi & Definisi Operasional

* **Resistensi Algoritmik Sipil:** Prosedur mitigasi dampak *algorithmic warfare* melalui deteksi pasif, pengacakan sinyal lokal, dan audit proksimal terhadap model klasifikasi target.
* **Explainable AI (XAI) dalam Forensik:** Kumpulan metode dan teknik untuk mengurai model prediktif tertutup, guna memahami faktor, fitur, dan bias apa saja yang paling memengaruhi *output* keputusan penargetan otomatis.
* **Automated Target Generation (ATG) Audit:** Proses pembuktian *false-positive rate* dari sistem militer dengan cara mencocokkan data citra satelit historis dan log kerusakan di lapangan.
* **Passive Acoustic/Visual Detection:** Metode pengenalan objek udara tanpa memancarkan gelombang aktif (radar), melainkan memanfaatkan sensor optik dan mikrofon yang diproses di level *edge*.

---

## 3. Metodologi Audit: Teknik Explainable AI (XAI) Utama

Untuk membuktikan adanya bias sistemik atau tingkat kesalahan (*error rate*) pada model ofensif kontemporer, protokol forensik ini mengadopsi taksonomi teknik XAI berikut sebagai instrumen evaluasi empiris:

| Teknik | Tingkat Kesulitan | Cara Kerja Operasional | Kelebihan Analisis | Kegunaan Spesifik pada Audit Sistem Militer |
| --- | --- | --- | --- | --- |
| **LIME** | Rendah-Sedang | Membangun model linier lokal yang sederhana di sekitar satu titik prediksi spesifik. | Cepat diimplementasikan untuk verifikasi kasus per kasus. | Menganalisis akurasi penetapan status satu target individu pada model *Threat Scoring* (misal: Lavender). |
| **SHAP** *(Shapley Values)* | Sedang-Tinggi | Menghitung kontribusi marginal setiap fitur data berdasarkan pendekatan Teori Permainan (*Game Theory*). | Sangat akurat, konsisten, dan memiliki landasan teoretis yang kuat. | Mengukur seberapa besar pengaruh variabel koordinat seluler, pola komunikasi, atau data demografis terhadap hasil skor target. |
| **Feature Importance** | Rendah | Mengukur nilai penurunan variansi global untuk mengurutkan fitur yang paling dominan. | Proses komputasi sangat cepat untuk dataset skala besar. | Melakukan skrining awal terhadap bias struktural di dalam dataset pelatihan (*training dataset*). |
| **Counterfactual Explanations** | Sedang | Menghitung jarak gangguan minimum pada input untuk mengubah status *output* kelas model. | Sangat intuitif dalam pembuktian hukum (pendekatan kondisi kausalitas). | Menganalisis kondisi minimal yang dibutuhkan oleh suatu objek sipil agar tidak terklasifikasi sebagai target militer. |
| **Attention Visualization** | Tinggi | Mengekstraksi bobot lapisan atensi (*attention weights*) untuk memetakan fokus piksel/teks. | Memberikan visualisasi spasial/konteks yang jelas. | Mengaudit model visi komputer pada UAV/drone pengintai (misal: sistem SITS) untuk mendeteksi *false-positive*. |
| **Partial Dependence Plot (PDP)** | Sedang | Menunjukkan efek marginal dari satu atau dua fitur terpilih terhadap nilai prediksi model. | Mudah divisualisasikan dalam grafik linear atau kontur. | Menganalisis korelasi antara faktor demografis tertentu (misal: usia/gender) dengan fluktuasi skor ancaman. |

---

## 4. Arsitektur Komputasi & Instrumen Teknis (Real Tools Stack)

Sistem pertahanan dan dokumentasi ini dikonstruksikan menggunakan *stack* teknologi terbuka (*open-source*) untuk memastikan transparansi kode serta replikabilitas sistem:

### A. Deteksi Objek & Klasifikasi Udara (Sipil/Pasif)

* **Framework Inti:** `TensorFlow` / `PyTorch` (dioptimalkan untuk arsitektur *low-power embedded systems*).
* **Computer Vision:** `YOLOv8` / `YOLOv5` yang dilatih khusus menggunakan dataset taksonomi UAV (Unmanned Aerial Vehicle) sipil/komersial untuk mengenali pola geometri sayap dan baling-baling secara *real-time*.
* **Pemrosesan Audio (Acoustic Signature):** Pustaka `Librosa` (Python) untuk ekstraksi fitur *Mel-Frequency Cepstral Coefficients* (MFCC) guna mendeteksi frekuensi mesin drone pengintai pada spektrum suara latar belakang.

### B. Analisis Geospasial & OSINT (Open-Source Intelligence)

* **Geographical Information System:** `QGIS` (Quantum GIS) untuk pemetaan titik impak bombardemen dan pelacakan garis perimeter evakuasi.
* **Satelit & Citra:** Integrasi API `Sentinel-Hub` dan *historical imagery* dari penyedia data terbuka untuk analisis kerusakan struktural (*damage assessment mapping*).
* **Scraping & Verifikasi Linimasa:** Framework `Playwright` / `BeautifulSoup` untuk mengarsipkan *feed* media sosial lokal secara otomatis, mendeteksi stempel waktu (*timestamps*), dan melakukan ekstraksi *EXIF metadata* guna validasi lokasi.

---

## 5. Alur Kerja Fungsional (Functional Workflows)

### Prosedur 1: Sistem Deteksi Dini Pasif (Edge-AI)

1. **Input Capture:** Kamera keamanan IP lokal menangkap *feed* video mentah.
2. **Local Inference:** Mini-komputer (misal: Jetson Nano atau laptop lokal) memproses *frame* menggunakan model YOLO tanpa membutuhkan koneksi internet (offline).
3. **Trigger Alert:** Jika *confidence score* objek > 85%, sistem mengirimkan notifikasi lokal (*mesh network*) ke area sekitar.

### Prosedur 2: Protokol Dokumentasi Forensik (Chain of Custody)

1. **Ingestion:** Mengumpulkan video, foto, atau log digital dampak serangan dari lapangan.
2. **Hashing:** Membuat nilai hash unik (SHA-256) pada file mentah sesaat setelah diterima untuk menjamin data tidak dimanipulasi sepanjang siklus audit.
3. **Metadata Stripping & Storage:** Memisahkan metadata sensitif dari pengunggah (untuk proteksi identitas), lalu menyinkronkan file ke server penyimpanan terdistribusi (IPFS / media penyimpanan lokal terenkripsi).

---

## 6. Matriks Komparasi Infrastruktur Teknologi

| Parameter Evaluasi | Infrastruktur Ofensif Kontemporer (e.g., Lavender, Gospel, SITS) | Infrastruktur Defensif / Forensik Sipil (XAI & OSINT) |
| --- | --- | --- |
| **Model Utama** | Sistem Prediktif Klasifikasi Target (Massive Dataset, Otomatisasi Skala Besar) | Sistem Deteksi Anomali, Audit Transparansi, & Verifikasi Fakta Lapangan |
| **Arsitektur Jaringan** | Cloud-Scale GPU Clusters, Sentralisasi Data Korporat | Edge Computing, Server Lokal Terisolasi, Mesh Topology |
| **Metodologi Kerja** | Probabilitas Statistik (Pendekatan Kuantitatif Target / Kecepatan *Output*) | Validasi Deterministik (Pencocokan Bukti Fisik, Geometris, & Atribusi Nilai XAI) |
| **Sumber Kode** | Proprietary, Tertutup (*Black-Box Architecture*, Minim Akuntabilitas) | Open-Source (`GitHub` Verified, Audit Publik Terbuka) |

---

## 7. Audit Dampak Kemanusiaan & Akuntabilitas Algoritma

- Bagian ini mendedikasikan analisis pada fenomena *Algorithmic Erasure* (penghapusan konteks kemanusiaan oleh keputusan mesin). 
- Penggunaan AI ofensif berskala besar memperpendek rantai keputusan penyerangan, yang secara statistik meningkatkan *disparate impact* pada populasi sipil.

- Ketika militer menggunakan platform berbasis AI untuk mempercepat penargetan, tingkat kesalahan (*false-positive*) sering kali diabaikan demi efisiensi operasional. 
- Melalui implementasi instrumen XAI (seperti visualisasi *attention map* untuk membongkar klasifikasi objek pada sistem Gospel, atau SHAP untuk membedah skor anomali pada sistem Lavender), forensik digital sipil dapat menghasilkan **kontra-narasi kuantitatif**. 
- Metrik tandingan ini menyediakan bukti empiris objektif yang mampu menunjukkan apakah suatu keputusan didasarkan pada parameter militer yang valid atau didorong oleh bias algoritma sistemik yang mengarah pada pelanggaran hukum humaniter internasional.

---

## 8. Kesimpulan & Arah Pengembangan (Roadmap)

- Protokol ini membuktikan bahwa teknologi AI tingkat lanjut tidak lagi dimonopoli secara eksklusif oleh entitas dengan anggaran tak terbatas. 
- Dengan memanfaatkan ekosistem open-source (`scikit-learn`, `YOLO`, `QGIS`) serta kerangka kerja akuntabilitas algoritma (XAI), komunitas peneliti independen dan sipil dapat membangun sistem pertahanan berlapis.

- Bertujuan untuk fokus penuh pada **transparansi data, validasi forensik objektif, dan pelindungan hak-hak dasar manusia**. 
- Ini adalah langkah teknis operasional dalam membongkar "kotak hitam" yang mendikte penargetan berbasis data, menggantikannya dengan transparansi, akuntabilitas, dan validitas data yang dapat dipertanggungjawabkan di hadapan hukum global.

## [Forensik Digital](https://github.com/BlackAlph4ndr01D/xai-audit-protocol/wiki/Forensik-Digital.md)