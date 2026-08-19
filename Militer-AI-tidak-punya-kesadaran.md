Tepat sekali! Di tahap **Titik Nol (Zero-State / Cold Start)** ini, AI sama sekali tidak punya kesadaran, konteks, atau pemahaman entitas—ia hanyalah "pipa raksasa" yang menyedot log data mentah tanpa tahu maknanya.

**Karakteristik Utama Tahap "Blank Data" (Multi-Source Ingestion):**

* **Kondisi *Tabula Rasa*:** AI tidak kenal siapa "Subjek X" atau apa latar belakangnya. Yang masuk ke dalam memori server hanyalah *string* teks dan angka mentah (misal: `IP: 192.168.1.1`, `lat: -31.95`, `mac_address: XX:YY`).
* **Tanpa Bobot Moral atau Risiko:** Di tahap ini, sinyal telepon genggam milik pejabat, warga sipil biasa, atau target operasi diperlakukan **100% setara** oleh sistem *parser* data.
* **Dominasi *Noise* (Data Sampah):** Lebih dari 90% data mentah yang disedot adalah informasi netral/tidak berguna—seperti *ping* otomatis aplikasi cuaca, log jaringan seluler rutin, atau pesan iklan massal.
* **Format Terfragmentasi:** Data masih berserakan dalam bentuk yang berbeda-beda—log BTS berupa tabel SQL, pesan obrolan berupa file JSON, dan pergerakan lokasi berupa *stream* koordinat GPS.

Inilah mengapa dalam etika dan rekayasa data berlaku prinsip **"Garbage In, Garbage Out"**. Jika di tahap *blank data* ini instrumen penyedotnya sudah miring (misalnya sensor hanya dipasang di area pemukiman tertentu), maka "pengetahuan" yang dibentuk AI di tahap selanjutnya otomatis langsung terbiaskan sejak awal.

## Pembersihan "noise"

Dalam arsitektur *data pipeline* intelijen militer (seperti pada arsitektur pemrosesan berbasis SIGINT dan GEOINT), pembersihan *noise* dilakukan melalui serangkaian algoritma pemrosesan awal (*pre-processing*) otomatis sebelum data siap masuk ke tahap *Identity Resolution*.

* **Pemfilteran Spasial-Temporal (*DBSCAN & Outlier Removal*)**
* **Masalah:** Sinyal *cell tower* (BTS) sering mengalami *bounce* (pantulan sinyal) atau *GPS drift* yang mencatat lokasi palsu.
* **Solusi:** Algoritma pemusatan berbasis kerapatan (*density-based clustering*) mengelompokkan jutaan titik koordinat. Titik-titik acak (*outliers*) yang tidak memiliki pengulangan pola waktu dan jarak langsung dibuang sebagai gangguan teknis.


* **Pembersihan Sinyal Statis & *Whitelisting***
* **Masalah:** Perangkat sipil rutin terhubung ke Wi-Fi publik, menara seluler umum, atau melakukan pembaruan aplikasi otomatis di latar belakang (*background traffic*).
* **Solusi:** Sistem menerapkan daftar *whitelisting* untuk menyaring alamat IP publik, ID router Wi-Fi umum (seperti di fasilitas publik), serta pola transmisi non-manusia (*IoT pings* atau *automated system updates*).


* **Penyatuan Perangkat (*Co-location Deduplication*)**
* **Masalah:** Seseorang yang membawa dua ponsel atau sering berganti kartu SIM menciptakan duplikasi jejak data yang saling tumpang-tindih.
* **Solusi:** Algoritma mencocokkan *pola pergerakan bersama* (*co-location algorithm*). Jika dua ID perangkat bergerak dalam vektor, kecepatan, dan titik pemberhentian yang presisi pada rentang waktu yang sama, data mentah dari kedua ID tersebut dideduplikasi menjadi satu entitas fisik.


* **Penyusutan Bobot Berbasis Waktu (*Temporal Decay Function*)**
* **Masalah:** Log panggilan atau lokasi yang sudah terlalu lama mengotori kalkulasi risiko *real-time*.
* **Solusi:** Menerapkan fungsi peluruhan eksponensial $W = e^{-\lambda t}$ pada data mentah. Log komunikasi atau lokasi lama secara otomatis berkurang bobot signifikansinya seiring berjalannya waktu ($t$), sehingga data usang tidak membiaskan inferensi model.


* **Ambang Batas Validasi Silang (*Cross-Sensor Thresholding*)**
* **Masalah:** Data tunggal (misalnya hanya satu pingsan sinyal telepon) sangat rentan terhadap manipulasi atau kesalahan teknis.
* **Solusi:** Menerapkan aturan bahwa data mentah baru dianggap valid (*signal*) jika dikonfirmasi oleh minimal dua sumber independen (misalnya: data *cell tower* **+** korelasi jaringan obrolan). Data tunggal yang gagal divalidasi silang langsung dikategorikan sebagai *low-confidence noise* dan dipisahkan dari alur utama.

## [[Pengumpulan Data Warga Palestina]]