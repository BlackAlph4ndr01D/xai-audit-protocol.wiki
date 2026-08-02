**Cara Mendeteksi Pegasus (tingkat tinggi & berdasarkan sumber publik)**

Deteksi Pegasus **tidak mudah** dan biasanya tidak bisa dilakukan hanya dengan antivirus biasa. Kebanyakan temuan berasal dari analisis forensik khusus oleh laboratorium atau peneliti seperti Amnesty International dan Citizen Lab.

### 1. Pendekatan yang sudah dipublikasikan

**a. Mobile Verification Toolkit (MVT) – Amnesty International**  
Amnesty merilis tools open-source bernama **MVT** untuk membantu memeriksa indikasi infeksi spyware (termasuk Pegasus) pada backup ponsel.  
Ini salah satu metode yang paling sering dirujuk secara publik.

- Bekerja dengan menganalisis backup iPhone (dan dukungan terbatas untuk Android).
- Mencari **indicators of compromise (IOCs)** yang sudah dipublikasikan peneliti.
- Tidak 100% sempurna, tapi menjadi rujukan utama untuk pemeriksaan awal.

**b. Analisis forensik profesional**  
Laboratorium digital forensik memakai tools lebih mendalam (termasuk tools komersial) untuk:
- Memeriksa proses yang berjalan
- Meneliti file sistem dan log
- Mencari jejak koneksi ke server yang terkait dengan operator spyware
- Membandingkan dengan IOC terbaru

**c. Indikator umum yang sering dicari (tingkat tinggi)**
- Proses atau file sistem yang tidak biasa
- Jejak jaringan ke domain/IP yang sudah diidentifikasi peneliti sebagai infrastruktur spyware
- Ketidaksesuaian di sistem yang tidak bisa dijelaskan oleh aplikasi normal
- Pada iPhone: analisis dari backup yang diambil dalam kondisi tertentu

### 2. Keterbatasan penting

- Pegasus dirancang agar sulit dideteksi. Versi baru bisa menghindari indikator lama.
- Deteksi yang andal biasanya membutuhkan **backup perangkat + tools khusus + keahlian**.
- Tidak ada aplikasi “scan sekali langsung pasti ketahuan” yang 100% akurat untuk publik.
- Hasil positif palsu dan negatif palsu tetap mungkin terjadi.

### 3. Langkah praktis yang disarankan (umum)

1. Jangan mengandalkan antivirus biasa saja.
2. Jika ada dugaan kuat (target jurnalis/aktivis, gejala aneh, peringatan dari organisasi tepercaya), prioritaskan pemeriksaan dengan tools seperti MVT atau lab forensik yang berpengalaman.
3. Ikuti panduan resmi dari Amnesty / Citizen Lab karena mereka secara rutin memperbarui indikator.
4. Pertimbangkan penggantian perangkat dan pengamanan akun jika risiko tinggi, sambil menunggu hasil analisis.

### 4. Sumber yang layak dirujuk

- Amnesty International – Mobile Verification Toolkit & laporan teknis Pegasus
- Citizen Lab – laporan investigasi spyware
- Dokumentasi IOC yang dipublikasikan peneliti keamanan

**Kesimpulan singkat:**  
Deteksi Pegasus mengandalkan analisis forensik dengan indikator yang terus diperbarui, bukan scan sederhana. Tools publik seperti MVT menjadi titik awal yang paling sering direkomendasikan, sementara kasus berisiko tinggi sebaiknya ditangani lab yang berpengalaman.

Next  ringkasan panduan resmi Amnesty soal MVT (versi publik) atau bahas batasan deteksi di Android vs iPhone?

## [[Cara Kerja Pegasus]]