 
1. **Panen Data Mentah (Multi-Source Data Ingestion):**
Di tahap awal, sistem belum paham siapa siapa. Komputer hanya menyedot jutaan data mentah dari berbagai sumber infrastruktur:

* **SIGINT (Sinyal):** Log koneksi menara seluler (*Cell Tower Pings*), catatan panggilan (*CDR/Call Detail Records*), dan histori pergantian SIM card/IMEI HP.
* **OSINT (Siber/Sosial):** Log keanggotaan dalam grup perpesanan terbuka/tertutup (seperti WhatsApp atau Telegram), daftar kontak, serta data profil publik.
* **GEOINT (Lokasi):** Koordinat GPS dan titik keberadaan perangkat pada jam-jam tertentu.


2. **Penyatuan Identitas (Identity Resolution):**
Data mentah di atas masih terpisah-pisah dalam bentuk potongan informasi tak terstruktur (misal: "Nomor HP A", "Akun WA B", "Sinyal Tower C").

Sistem menggunakan algoritma pemutus rantai identitas (*Identity Resolution*) untuk menggabungkan potongan-potongan tersebut menjadi satu profil entitas tunggal: **"Subjek X"**.


3. **Pengestrakan Fitur (Feature Engineering & Tabularization):**
Model AI berjenis *tabular* (seperti Lavender) tidak bisa membaca narasi teks biasa; AI hanya mengerti angka dan status boolean (`True`/`False` atau `1`/`0`).

Maka, data perilaku Subjek X diterjemahkan menjadi variabel/fitur kuantitatif:

* `ganti_sim_card` = **3 kali** (angka)
* `frekuensi_lokasi_sama_dengan_target_lain` = **0.85** (skor rasio)
* `anggota_grup_wa_risiko` = **1** (artinya `True` / Ya)
* `pria_usia_20_30` = **1** (artinya `True` / Ya)


4. **Penyimpanan ke Feature Store (Database Terstruktur):**
Baris-baris variabel angka dari jutaan orang tadi disimpan ke dalam basis data khusus yang disebut **Feature Store**. Di tabel inilah profil Subjek X tersimpan rapi sebagai satu baris data (*row*) yang memuat puluhan kolom variabel (*columns*).


5. **Eksekusi Skor oleh Model (Inference Phase):**
API model AI memanggil baris data Subjek X dari *Feature Store*. Model menghitung seluruh kombinasi angka variabel tersebut menggunakan rumus internalnya, lalu menyemburkan satu angka akhir di ujung pipa: **Skor Risiko = 88%**.


6. **Pintu Masuk Audit XAI (SHAP / LIME):**
Di sinilah auditor mulai masuk! Auditor menarik data dari **Step 4** (input variabel) dan **Step 5** (skor 88%), lalu memasang SHAP/LIME untuk membongkar: *"Variabel mana di Step 4 yang paling berdosa membuat skor di Step 5 melonjak jadi 88%?"*

#   Bias pada tahap awal pengumpulan data 

Tahap pengumpulan hingga penguraian data mentah adalah titik paling rawan karena setiap kesalahan di sini akan mengalami *compounding error* (efek bola salju)—membuat model AI terbaik sekalipun mengolah "sampah" menjadi keputusan yang salah.

**Step 1: Panen Data Mentah (Data Ingestion)**

* **Sampling/Selection Bias (Bias Pengawasan Sebelah Pihak):** Data hanya ditangkap dari wilayah atau populasi yang diawasi secara intensif. Akibatnya, orang yang berada di area tersebut secara matematis jauh lebih sering masuk ke database, menciptakan ilusi seolah-olah area tersebut berisi populasi paling berisiko.
* **Data Contamination & Hardware Noise (Sinyal Palsu & Nomor Bekas):** Nomor HP lama yang didaur ulang (*recycled SIM*), HP yang dipinjamkan, atau sinyal GPS yang terpantul/terganggu (*GPS spoofing/drift*) mencatat aktivitas orang lain, tetapi tercatat atas nama pemilik lama.
* **Temporal Misalignment (Anakronisme Data):** Menggabungkan log sinyal bulan lalu dengan log keanggotaan grup hari ini. Perubahan status sosial atau lokasi seseorang dalam realitas tidak tersinkronisasi secara *real-time* di database.

**Step 2: Penyatuan Identitas (Identity Resolution)**

* **Entity Contamination (Penggabungan Profil Keliru):** Algoritma penyatuan identitas menggabungkan 2–3 orang berbeda menjadi satu profil "Subjek X" hanya karena mereka pernah terhubung ke Wi-Fi publik yang sama, menggunakan perangkat bekas yang sama, atau memiliki nama yang mirip.
* **Guilt by Association (Asosiasi Grafik Hubungan):** Algoritma mengasumsikan bahwa semua node (orang) yang terhubung dalam satu jaringan grafis memiliki bobot risiko yang sama. Seseorang yang secara pasif dimasukkan ke grup perpesanan massal (seperti grup warga, alumni, atau jual-beli) langsung terseret skor risikonya.

**Step 3: Rekayasa Fitur (Feature Engineering)**

* **Proxy Discrimination (Penggunaan Variabel Perantara yang Menyesatkan):** Mengubah variabel netral menjadi penanda niat jahat. Misalnya, variabel `ganti_sim_card = 3` diinterpretasikan oleh perekayasa data sebagai "usaha menghindari pelacakan", padahal realitasnya orang tersebut mengganti kartu demi mencari paket data murah atau sinyal yang lebih kuat.
* **Reduksionisme Biner (Kehilangan Konteks Perilaku):** Memaksa konteks sosial yang rumit menjadi angka tunggal `0` atau `1`. Variabel `anggota_grup_wa_risiko = 1` tidak bisa menjelaskan apakah orang tersebut adalah anggota aktif yang menyebarkan konten, pembaca pasif, atau bahkan seseorang yang dimasukkan tanpa izin dan belum sempat keluar (*leave group*).

## [[Militer AI tidak punya kesadaran]]