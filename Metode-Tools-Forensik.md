 
### **1. Acquisition (Pengumpulan Bukti)**

Tujuan: Mengumpulkan data mentah tanpa merusak integritasnya.

- **Wireshark & tcpdump**  
  Digunakan untuk menangkap lalu lintas jaringan (packet capture).  
  Relevansi: Menganalisis komunikasi antara drone SITS dengan cloud (Nimbus/Azure), sinyal kontrol, dan data embedding yang dikirim. Sangat berguna untuk membuktikan data flow real-time dari lapangan ke pusat komando.

- **Cellebrite UFED / Physical Analyzer**  
  Tools forensik mobile profesional.  
  Relevansi: Mengekstrak data dari ponsel aktivis atau warga Palestina yang diduga terinfeksi spyware (Pegasus atau sejenis) serta aplikasi IDF (Blue Wolf, dll).

- **Chip-off Forensics**  
  Melepaskan chip memori secara fisik dari perangkat.  
  Relevansi: Untuk perangkat yang terkunci atau dihapus datanya (drone jatuh, ponsel rusak akibat serangan).

- **Tools Lain**:  
  - FTK Imager (membuat image disk)  
  - dd / dc3dd (Linux-based imaging)

### **2. Analysis (Analisis Bukti)**

- **Autopsy**  
  Platform open-source untuk analisis forensik lengkap.  
  Relevansi: Menganalisis timeline peristiwa, metadata file, dan artefak sistem dari perangkat yang disita.

- **Volatility**  
  Framework memory forensics.  
  Relevansi: Menganalisis RAM dari server atau perangkat yang ditangkap untuk melihat proses AI yang sedang berjalan (misalnya proses Lavender atau SITS).

- **Ghidra / IDA Pro**  
  Tools reverse engineering binary.  
  Relevansi: Membongkar binary atau firmware drone Israel untuk melihat algoritma targeting.

- **ExifTool**  
  Untuk membaca dan menganalisis metadata foto/video.  
  Relevansi: Membuktikan bahwa video serangan drone mengandung data geolokasi, timestamp, dan device signature.

- **SHAP / LIME (Explainable AI)**  
  Teknik untuk menjelaskan keputusan model AI “black box”.  
  Relevansi: Membuktikan bahwa keputusan Lavender atau SITS didasarkan pada bias dataset, bukan ancaman nyata.

- **FAISS Inspection**  
  Menganalisis index pencarian similarity.  
  Relevansi: Membongkar bagaimana NameTag atau Wolf Pack melakukan matching wajah secara cepat.

### **3. Network Forensics**

- **Analisis Komunikasi Drone-Cloud**  
  Menangkap protokol komunikasi antara SITS (edge) dengan Project Nimbus/Azure.  
  Relevansi: Membuktikan bahwa data korban dikirim secara real-time untuk recursive learning.

- **Data Diode Analysis**  
  Memeriksa sistem one-way data transfer yang digunakan Israel untuk menjaga keamanan.  
  Relevansi: Menemukan celah meski sistem diklaim “air-gapped”.

### **4. AI Model Forensics**

- **Membongkar Black Box**  
  Menggunakan teknik XAI (Explainable AI) seperti SHAP, LIME, Integrated Gradients, dan Attention Visualization.  
  Relevansi: Membuktikan bahwa keputusan mematikan AI didasarkan pada pola bias (misalnya “pria Palestina usia 18-45 = ancaman tinggi”).

- **Model Extraction**  
  Mencoba mengekstrak atau mereplikasi model AI Israel jika ada akses ke perangkat.

### **5. Visual & Video Forensics**

- **Deepfake Detection**  
  Tools seperti Microsoft Video Authenticator atau algoritma berbasis CNN.  
  Relevansi: Membongkar propaganda Hasbara yang menggunakan deepfake.

- **Frame Analysis & Enhancement**  
  Menganalisis setiap frame video serangan untuk membuktikan penggunaan AI targeting.

- **Geolocation & Photogrammetry**  
  Menentukan lokasi pasti serangan dari video.  
  Relevansi: Membantah klaim Israel bahwa target adalah “markas Hamas”.

### **Rekomendasi Strategis**

- **Kolaborasi**: Gabungkan forensik digital dengan OSINT, testimoni saksi, dan bukti fisik.
- **Keamanan**: Aktivis forensik harus menggunakan sistem operasi aman (GrapheneOS, Qubes OS) dan teknik opsec ketat.
- **Tujuan Akhir**: Bukan hanya dokumentasi, tapi bukti yang bisa digunakan di pengadilan internasional untuk membongkar **genosida algoritmik**.

---
 # [[Explainable AI]]