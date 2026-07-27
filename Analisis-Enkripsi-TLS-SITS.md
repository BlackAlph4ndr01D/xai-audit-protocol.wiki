 **Analisis Enkripsi TLS pada SITS (Server in the Sky)**

**TLS (Transport Layer Security)** adalah protokol enkripsi standar yang digunakan untuk melindungi data yang dikirim melalui jaringan. Dalam sistem seperti **SITS**, TLS hampir pasti digunakan untuk mengamankan komunikasi antara drone/edge AI dengan cloud backend (Project Nimbus, Azure, atau infrastruktur militer Israel).

### **Peran TLS di SITS**

1. **Enkripsi Data in Transit**  
   Data visual, embedding biometrik, koordinat, dan sinyal kontrol yang dikirim dari drone di Gaza/Tepi Barat ke cloud dilindungi TLS agar tidak bisa dibaca jika disadap di tengah jalan.

2. **Autentikasi**  
   TLS memastikan bahwa drone hanya berkomunikasi dengan server yang sah (bukan server palsu). Ini mencegah man-in-the-middle attack.

3. **Integritas Data**  
   Memastikan data yang diterima cloud tidak diubah selama pengiriman.

### **Karakteristik Teknis yang Umum**

- Versi TLS yang digunakan biasanya **TLS 1.2 atau TLS 1.3** (lebih aman dan cepat).
- Cipher suite kuat (AES-GCM, ChaCha20-Poly1305).
- Certificate pinning sering diterapkan di sistem militer agar lebih sulit disusupi.
- Perfect Forward Secrecy (PFS) biasanya diaktifkan.

### **Implikasi Forensik**

- Karena data dienkripsi dengan TLS, **packet capture biasa (Wireshark/tcpdump)** hanya bisa melihat metadata (IP sumber/tujuan, ukuran paket, timing, SNI jika ada), **bukan isi datanya**.
- Untuk membaca isi komunikasi, dibutuhkan akses ke private key, endpoint (drone atau server), atau teknik yang jauh lebih kompleks (dan biasanya tidak realistis tanpa akses internal).
- Metadata tetap berharga: pola frekuensi komunikasi, volume data, dan timing bisa menunjukkan kapan operasi targeting sedang berlangsung.

### **Kesimpulan Tajam**

TLS pada SITS membuat isi komunikasi sangat sulit dibaca dari luar.  
Namun, pola metadata-nya tetap bisa dianalisis untuk memahami **kapan dan seberapa intens** data dari Gaza/Tepi Barat mengalir ke sistem AI Israel.

Enkripsi ini adalah salah satu alasan mengapa sistem seperti SITS sulit diaudit secara terbuka — data sensitif dilindungi dengan baik, sementara dampaknya di lapangan tetap nyata.
 
---
# Analisis Metadata TLS SITS

**Analisis Metadata TLS pada SITS**

Meskipun **isi** komunikasi SITS dilindungi enkripsi TLS (sehingga tidak bisa dibaca), **metadata** TLS tetap bisa dianalisis dan memberikan informasi berharga untuk forensik digital.

### **Apa Saja yang Bisa Diekstrak dari Metadata TLS?**

| Jenis Metadata              | Informasi yang Bisa Didapat                          | Relevansi di Gaza / Tepi Barat                  |
|----------------------------|-------------------------------------------------------|------------------------------------------------|
| **IP Address**             | Alamat sumber (drone/edge) dan tujuan (cloud)        | Menunjukkan server cloud mana yang dipakai (Nimbus/Azure) |
| **Port**                   | Port komunikasi (biasanya 443)                       | Konfirmasi penggunaan HTTPS/TLS                |
| **SNI (Server Name Indication)** | Nama domain yang dituju (jika tidak dienkripsi) | Bisa mengungkap hostname cloud yang digunakan  |
| **TLS Version**            | TLS 1.2 atau 1.3                                     | Menunjukkan tingkat keamanan komunikasi        |
| **Cipher Suite**           | Algoritma enkripsi yang dipakai                      | Menunjukkan seberapa kuat proteksi data        |
| **Certificate Info**       | Issuer, validity, fingerprint                        | Bisa digunakan untuk fingerprinting infrastruktur |
| **Timing & Frequency**     | Kapan dan seberapa sering komunikasi terjadi         | Pola operasi real-time targeting               |
| **Packet Size & Volume**   | Ukuran data yang dikirim                             | Indikasi pengiriman video/embedding biometrik  |
| **JA3 / JA4 Fingerprint**  | Fingerprint unik dari client TLS                      | Bisa mengidentifikasi software/drone tertentu  |

### **Nilai Forensik Metadata TLS**

1. **Pola Operasional**  
   Frekuensi dan timing komunikasi bisa menunjukkan kapan SITS sedang aktif melakukan surveillance atau targeting di Gaza/Tepi Barat.

2. **Infrastruktur Mapping**  
   IP dan SNI bisa membantu memetakan server cloud mana yang digunakan (Google, Amazon, Microsoft, atau infrastruktur militer khusus).

3. **Volume Data**  
   Lonjakan ukuran paket bisa mengindikasikan pengiriman data visual atau biometrik dalam jumlah besar.

4. **Client Fingerprinting**  
   JA3/JA4 fingerprint bisa membedakan jenis perangkat atau software yang digunakan di lapangan.

### **Batasan**

- Metadata **tidak** mengungkapkan isi data (wajah, koordinat, perintah serangan).
- Sistem militer biasanya memakai teknik tambahan (domain fronting, encrypted ClientHello di TLS 1.3, certificate pinning) untuk mengurangi kebocoran metadata.
- Analisis metadata paling berguna jika ada akses ke titik observasi jaringan (misalnya dari kebocoran, open source, atau perangkat yang tertangkap).

**Kesimpulan Tajam:**

Meskipun TLS melindungi isi komunikasi SITS, **metadata-nya tetap berbicara**.  
Pola timing, volume, dan tujuan komunikasi bisa digunakan untuk memahami bagaimana data dari Gaza dan Tepi Barat mengalir ke mesin AI Israel — tanpa harus membaca isinya.

Ini adalah salah satu celah forensik yang masih tersedia meski enkripsi kuat.

## [[JA3/JA4 fingerprint]]