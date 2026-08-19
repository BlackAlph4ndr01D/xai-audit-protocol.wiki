Pengumpulan data oleh sistem intelijen dari platform media sosial dan Big Tech memang terjadi secara masif, tetapi mekanismenya tidak selalu berupa "kolaborasi terbuka" di mana seluruh perusahaan teknologi menyerahkan basis data pengguna mereka secara langsung.

Proses masuknya data dari ekosistem digital ke dalam sistem militer terjadi melalui beberapa jalur utama:

**1. Penyedotan Data Publik (OSINT Scraping)**
Sistem menggunakan *bot* dan skrip otomatis untuk menyedot (*scrape*) data publik secara masif tanpa memerlukan kerja sama resmi dari platform. Ini mencakup postingan media sosial, foto profil, tautan grup terbuka (seperti Telegram atau grup WhatsApp publik), serta pemetaan jaringan pertemanan yang dapat diakses publik.

**2. Pembelian via Broker Data Komersial**
Banyak data lokasi GPS, riwayat pencarian, dan profil perangkat tidak didapatkan langsung dari pemilik platform, melainkan dibeli dari **Data Broker**. Perusahaan broker data mengumpulkan informasi ini dari *Software Development Kit* (SDK) iklan yang tertanam di berbagai aplikasi seluler biasa (seperti aplikasi cuaca, gim, atau navigasi).

**3. Penyadapan Tingkat Jaringan (SIGINT)**
Akses data sering kali diambil langsung di tingkat infrastruktur telekomunikasi—seperti menara seluler (BTS), kabel serat optik, atau penyedia layanan internet (ISP) di wilayah kerja target. Melalui jalur ini, data lalu lintas jaringan ditangkap langsung sebelum sampai ke atau setelah keluar dari server platform.

**4. Kontrak Infrastruktur Cloud**
Kerja sama resmi antara pihak militer dan perusahaan Big Tech umumnya berfokus pada penyediaan infrastruktur komputasi *cloud*, kapasitas penyimpanan server, serta modul pemrosesan AI. Kontrak ini memberikan alat dan daya tampung server untuk mengolah data, bukan secara otomatis menyerahkan basis data privat seluruh pengguna konsumen global mereka.

**5. Akses Hukum dan Perintah Intelijen**
Untuk data spesifik yang bersifat tertutup atau terenkripsi, akses dapat diminta melalui mekanisme hukum, undang-undang intelijen nasional, atau kewenangan penyadapan khusus (*lawful interception*) yang mewajibkan penyedia layanan lokal memberikan log aktivitas tertentu secara spesifik.

Kombinasi antara *scraping* independen, pembelian data komersial, penyadapan jaringan, dan pengolahan di server *cloud* inilah yang membentuk basis data raksasa sebelum diolah oleh algoritma.

# ADDENDUM

Pengumpulan data di Gaza dan Tepi Barat beroperasi sebagai *surveillance stack* (tumpukan pengawasan) multi-layer yang mengintegrasikan infrastruktur telekomunikasi, lalu lintas data seluler, ekosistem perangkat cerdas, hingga pengenalan biometrik fisik. Data mentah dari seluruh lapisan ini disaring, digabungkan, dan disuapkan ke dalam pipa pembelajaran mesin (*machine learning pipeline*) untuk pelatihan dan penggenerasian target.

---

### 1. Lapisan Infrastruktur & Telekomunikasi (SIGINT/GEOINT)

* **Kontrol Spektrum & Gerbang Jaringan:** Seluruh lalu lintas telekomunikasi seluler dan internet di Gaza dan Tepi Barat melewai gerbang infrastruktur yang dikontrol secara terpusat. Ini memungkinkan pengawasan pasif terhadap lalu lintas data (*data packets*) yang tidak terenkripsi.
* **Log Menara Seluler & CDR:** *Cell Tower Pings* dan *Call Detail Records* (CDR) dikumpulkan secara otomatis. Log ini mencatat siapa menelepon siapa, durasi, serta lokasi menara seluler tempat perangkat terhubung.
* **Deep Packet Inspection (DPI):** Peralatan pemantauan jaringan membaca *header* paket data internet untuk memetakan alamat IP tujuan, aplikasi yang sedang aktif, serta stempel waktu pengguna.

---

### 2. Lapisan Perangkat & Sistem Operasi (Android / iOS / SDK)

* **Pengenal Iklan Seluler (GAID & IDFA):** Sistem operasi Android (Google Advertising ID) dan iOS (Identifier for Advertisers) secara konstan memancarkan ID unik saat aplikasi melakukan lelang iklan (*real-time bidding*). ID ini mengikat perangkat ke profil perilaku tertentu.
* **Penyedotan Lokasi via SDK Pihak Ketiga:** Banyak aplikasi konsumen biasa (seperti aplikasi cuaca, gim, utilitas, atau kompas) menanamkan *Software Development Kit* (SDK) iklan commercial. SDK ini mengambil koordinat GPS, daftar BSSID (Wi-Fi sekitar), dan data Bluetooth, lalu mengirimkannya ke pasar *data broker*.
* **Eksploitasi & Tools Bertarget:** Untuk target spesifik, alat peretasan tingkat lanjut (*zero-day exploits*) digunakan untuk meretas langsung sistem operasi perangkat guna mengekstrak riwayat obrolan terenkripsi, klon mikrofon, dan pustaka foto.

---

### 3. Lapisan BigTech, Platform & Cloud Infrastructure

* **Pasar Broker Data Komersial:** Data agregat lokasi dan profil dari SDK aplikasi dijual secara bebas oleh broker data (*commercial data brokers*). Data ini dibeli oleh entitas intelijen untuk mengisi titik buta pemetaan pergerakan populasi tanpa perlu meminta izin resmi ke platform.
* **Scraping OSINT Massal:** *Bot* pemindai otomatis menyedot data dari platform publik dan semi-publik—seperti postingan media sosial, foto profil, jejaring pertemanan, serta tautan grup obrolan terbuka di Telegram dan WhatsApp.
* **Korelasi Metadata Komunikasi:** Meskipun konten pesan pada platform seperti WhatsApp terenkripsi *end-to-end*, *metadata* (grafik hubungan sosial, waktu pengiriman pesan, keanggotaan dalam grup tertentu, dan nomor telepon terdaftar) tetap terpetakan melalui interaksi atau pencocokan buku alamat (*contact graph matching*).
* **Komputasi Cloud & Data Lake:** Infrastruktur *cloud* skala masif dari penyedia BigTech digunakan sebagai wadah *Data Lake* untuk menyimpan petabyte data mentah tersebut serta menyediakan daya komputasi GPU/TPU yang dibutuhkan untuk melatih model AI.

---

### 4. Lapisan Fisik & Biometrik (CCTV & Drones)

* **Pengenalan Wajah Bertarget (Red Wolf / Blue Wolf):** Di pos pemeriksaan (*checkpoints*) dan sudut kota Tepi Barat, jaringan kamera AI memindai wajah warga secara *real-time*. Citra ini dicocokkan dengan basis data identitas terpusat untuk membangun riwayat pergerakan fisik individu.
* **Pengawasan Udara Kontinu (GEOINT):** Pesawat nirawak (drone) dan citra satelit merekam pergerakan kendaraan, perubahan fisik bangunan, dan pola pergerakan populasi (*Pattern-of-Life analysis*).

---

### 5. Transformasi Data: Dari Data Mentah ke Model Penargetan

Data berskala raksasa dari keempat lapisan di atas tidak bisa dibaca oleh manusia secara manual. Oleh karena itu, data diolah melalui tiga tahap utama pemrosesan AI:

| Tahapan | Proses Teknis | Output Sistem |
| --- | --- | --- |
| **1. Identity Resolution** | Algoritma menggabungkan potongan ID terpisah (nomor HP + ID iklan GAID + foto wajah CCTV + koordinat GPS + keanggotaan grup WA) menjadi satu ID entitas unik. | Profil Tunggal (*Subjek X*) |
| **2. Feature Engineering (Data Pelatihan)** | Profil Subjek X diubah menjadi baris variabel angka dalam *Feature Store* (contoh: `ganti_sim = 4`, `koneksi_target_A = True`, `frekuensi_lokasi_X = 0.92`). Data historis target masa lalu digunakan untuk memหajari bobot antar-fitur ini. | Dataset Terstruktur (*Tabular Matrix*) |
| **3. Machine Learning Inference** | Model AI (seperti arsitektur Lavender atau Gospel/Habsora) membaca baris data Subjek X dan mengevaluasi variabelnya terhadap pola yang dipelajari saat pelatihan. | **Skor Probabilitas Penargetan** (contoh: 87% Keakuratan Target) |

Melalui rantai pasokan data ini, tindakan paling sederhana di dunia digital—seperti mengunduh aplikasi di toko aplikasi resmi, menyalakan GPS, atau bergabung dalam grup pesan singkat—secara bertahap mengalir menjadi variabel angka yang membentuk skor keputusan pada sistem otonom.

## [[Penggabungkan data jadi satu entitas tunggal]]