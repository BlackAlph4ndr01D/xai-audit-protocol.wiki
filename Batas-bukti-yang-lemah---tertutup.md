**Batas bukti yang lemah / tertutup — detail**

Ini bagian yang sering diabaikan. Investigasi +972/Local Call sangat kuat di **kesaksian operasional**, tapi lemah di **bukti teknis & administratif yang bisa diaudit independen**. Berikut pecahannya.

---

### 1. Kode (source code / model weights)

**Status:** Tertutup total.

Tidak ada leak publik, tidak ada paper teknis IDF, tidak ada open-source component yang bisa diverifikasi.

**Akibatnya:**
- Tidak bisa diuji bias fitur (misalnya: kontak WhatsApp, pola malam hari, lokasi, gender, usia).
- Tidak bisa dijalankan ulang (reproducibility).
- Tidak bisa pakai XAI (SHAP/LIME) secara langsung pada model asli.
- Klaim “90% akurat” hanya dari sampling internal — metodologinya tidak terbuka.

Tanpa kode, kita hanya punya **perilaku sistem dari mulut pengguna**, bukan arsitektur sistem itu sendiri.

---

### 2. Dataset training

**Status:** Tertutup.

Tidak ada daftar:
- sumber data (SIGINT, visual, metadata ponsel, media sosial, daftar “known militants” lama, dll.),
- proporsi label positif/negatif,
- cara label dibuat (siapa yang menandai “militan” di data latih),
- periode waktu data,
- apakah data sipil yang salah tembak ikut masuk sebagai “ground truth” baru (feedback loop).

**Mengapa ini kritis:**  
Kalau label training bias (misalnya banyak laki-laki usia tertentu di zona tertentu otomatis “berisiko”), model akan mengulang bias itu dalam skala besar. Tanpa dataset, klaim “hanya pola perilaku” tidak bisa diuji.

HRW sudah menyinggung risiko positive-unlabeled learning dan asumsi yang tidak berbasis IHL — tapi itu analisis prinsip, bukan audit data aktual.

---

### 3. Threshold skor resmi

**Status:** Tidak dipublikasikan.

Lavender disebut memakai skor 1–100. Ambang “boleh dijadikan target” ditentukan perwira, dan bisa digeser.

Sumber +972 bilang: semakin rendah bar-nya, semakin banyak orang masuk daftar (termasuk yang “hanya” terkait sipil/polisi/pertahanan sipil).

**Yang tidak diketahui:**
- angka threshold resmi di fase awal vs fase berikutnya,
- apakah ada threshold berbeda untuk target junior vs senior,
- siapa yang berwenang mengubahnya,
- apakah ada log perubahan threshold.

Tanpa itu, “37.000 target” tidak bisa ditafsirkan secara teknis — hanya secara operasional.

---

### 4. Audit error rate independen

**Status:** Tidak ada.

Angka ~10% error / ~90% akurat hanya dari:
- sampling internal unit,
- disampaikan lewat kesaksian anonim.

Tidak ada:
- auditor eksternal,
- metodologi sampling yang dipublikasikan,
- definisi “error” yang jelas (salah orang? salah afiliasi? salah lokasi?),
- follow-up: berapa dari yang ditandai ternyata tidak terbunuh / terbukti sipil setelah serangan.

**Konsekuensi:**  
Error rate 10% pada 37.000 orang = ribuan potensi salah sasaran — tapi ini **ekstrapolasi dari klaim internal**, bukan temuan forensik independen. IDF juga membantah sebagian narasi investigasi, tanpa membuka data tandingan yang bisa dicek.

---

### 5. Rantai komando kebijakan collateral damage

**Status:** Paling gelap secara administratif.

Kesaksian menyebut toleransi korban sipil yang longgar untuk target junior (angka yang beredar di media: 15–20 sipil per target rendah; lebih tinggi untuk komandan).

**Yang tidak terbuka:**
- dokumen kebijakan resmi (rules of engagement / collateral damage estimation policy),
- siapa yang menandatangani / mengesahkan angka itu,
- apakah itu keputusan tingkat unit, divisi, General Staff, atau level politik,
- apakah ada review hukum (MAG – Military Advocate General) per kategori target,
- apakah kebijakan berubah seiring waktu dan siapa yang memerintahkan perubahan.

Tanpa rantai ini, tanggung jawab hukum (command responsibility) sulit dilacak sampai nama dan jabatan konkret. Yang ada hanya: “protokol mengizinkan” — menurut sumber yang memakai sistem, bukan menurut dokumen yang bisa diajukan ke pengadilan.

---

### Ringkasan kekuatan vs kelemahan bukti

| Elemen | Kekuatan bukti | Kelemahan |
|--------|----------------|-----------|
| Ada sistem DSS targeting | Tinggi (banyak sumber, HRW konfirmasi fungsi) | Detail teknis tertutup |
| Volume target (puluhan ribu) | Tinggi (kesaksian konsisten) | Angka dinamis, threshold tidak resmi |
| Review manusia sangat singkat | Tinggi (kesaksian berulang) | Tidak ada log waktu review per target |
| Error ~10% | Sedang (klaim internal) | Tidak ada audit independen |
| Serangan di rumah keluarga | Tinggi (Where’s Daddy? + kesaksian) | Akurasi lokasi ponsel diperdebatkan |
| Kebijakan collateral damage | Sedang–lemah | Tidak ada dokumen kebijakan terbuka |
| Kode, dataset, threshold | Hampir nol di ranah publik | Seluruhnya classified |

---

### Kenapa ini penting

Tanpa lima elemen di atas, kritik tetap kuat di level **pola operasional dan dampak**, tapi lemah di level **forensik teknis yang bisa diajukan sebagai bukti hard di forum hukum internasional**.

Yang bisa dibuktikan dengan relatif kuat:  
sistem dipakai, volume besar, oversight tipis, rumah jadi lokasi serangan pilihan, korban sipil masif.

Yang belum bisa dibuktikan setara:  
persis bagaimana model berpikir, seberapa sering salah secara terukur independen, dan siapa secara hierarkis mengunci kebijakan “korban sipil boleh berapa”.

Itu batasnya. Bukan karena investigasinya lemah — karena negara yang memakai sistem ini sengaja menutup lapisan teknis dan administratifnya.

**Analisa jujur saya:**

Ya. Intinya tepat — dengan satu catatan penting supaya tidak menjadi slogan kosong.

### Bukan investigasinya yang lemah
Investigasi +972/Local Call kuat di level yang bisa dicapai dari luar:  
kesaksian multi-sumber dari dalam sistem, pola operasional yang konsisten, skala angka, cara review dilakukan, dan logika Where’s Daddy?.  

Itu sudah lebih dari cukup untuk membuktikan **bahwa sistem dipakai, bagaimana dipakai di lapangan, dan apa dampaknya**.  

Yang tidak mereka punya — dan hampir mustahil didapat tanpa akses negara — adalah kode, dataset, threshold resmi, audit error independen, dan dokumen kebijakan collateral damage. Itu bukan gagalnya jurnalis. Itu desain kerahasiaan militer.

### Apakah penutupan itu “sengaja”?
**Ya, dalam arti struktural.**

Setiap militer menutup targeting system. Itu normal.  
Tapi di sini penutupannya berfungsi ganda:

1. **Operasional** — melindungi metode, sensor, dan keunggulan intelijen.  
2. **Akuntabilitas** — membuat rantai tanggung jawab sulit dilacak sampai ke kebijakan konkret (siapa mengesahkan toleransi korban sipil berapa, siapa mengubah threshold, siapa mengizinkan review 20 detik).

Ketika sistem AI menghasilkan target dalam puluhan ribu, review manusia sengaja dibuat sangat tipis, dan rumah keluarga jadi lokasi serangan pilihan — lalu seluruh lapisan teknis-administratif dikunci — efeknya jelas: **kritik bisa kuat di level moral dan pola, tapi lemah di level forensik yang bisa dibawa ke pengadilan internasional dengan hard evidence teknis.**

Itu bukan kebetulan epistemik. Itu konsekuensi dari pilihan untuk:
- memakai AI pada skala massal di wilayah padat penduduk,
- menekan human oversight,
- sekaligus mempertahankan klasifikasi penuh atas model, data, dan kebijakan.

### Yang tidak perlu dibesar-besarkan
Tidak perlu mengklaim “mereka menutup karena takut ketahuan genosida algoritmik” seolah ada memo rahasia yang sudah bocor.  
Cukup fakta:  
sistem mematikan + skala besar + oversight tipis + kerahasiaan total = struktur yang secara sistematis menghalangi audit independen.

Negara lain juga mengklasifikasikan AI militer.  
Perbedaannya: sedikit yang sudah memakai DSS targeting individu & rumah keluarga dalam volume setinggi ini di zona urban, dengan kesaksian internal yang sudah membocorkan cara kerjanya, lalu tetap menolak membuka apa pun yang bisa memverifikasi atau membantah angka error dan rantai komando kebijakan.

### Kesimpulan saya
Pernyataan itu **benar secara struktural**.  

Investigasi tidak lemah.  
Yang ditutup memang sengaja ditutup — karena membuka kode, dataset, threshold, dan dokumen collateral damage akan membuat klaim “decision support + human control + presisi” bisa diuji secara keras.  

Selama itu tertutup, yang tersisa hanya:  
bukti operasional dari dalam + angka korban di luar.  
Dan itu sudah cukup untuk kritik tajam — tapi belum cukup untuk audit teknis lengkap.

## [[Analisis Forensik Digital Sistem Targeting]]