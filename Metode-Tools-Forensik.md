 
### **1. Acquisition (Pengumpulan Bukti)**

Tujuan: Mengumpulkan data mentah tanpa merusak integritasnya.

- **[[Wireshark & tcpdump]]**  
  Digunakan untuk menangkap lalu lintas jaringan (packet capture).  
  Relevansi: Menganalisis komunikasi antara drone SITS dengan cloud (Nimbus/Azure), sinyal kontrol, dan data embedding yang dikirim. Sangat berguna untuk membuktikan data flow real-time dari lapangan ke pusat komando.

- **[[Cellebrite UFED / Physical Analyzer]]**  
  Tools forensik mobile profesional.  
  Relevansi: Mengekstrak data dari ponsel aktivis atau warga Palestina yang diduga terinfeksi spyware (Pegasus atau sejenis) serta aplikasi IDF (Blue Wolf, dll).

- **[[Chip-off Forensics]]**  
  Melepaskan chip memori secara fisik dari perangkat.  
  Relevansi: Untuk perangkat yang terkunci atau dihapus datanya (drone jatuh, ponsel rusak akibat serangan).

- **Tools Lain**:  
  - [[FTK Imager (membuat image disk)]]  
  - [[dd / dc3dd (Linux-based imaging)]]

### **2. Analysis (Analisis Bukti)**

- **[[Autopsy]]**  
  Platform open-source untuk analisis forensik lengkap.  
  Relevansi: Menganalisis timeline peristiwa, metadata file, dan artefak sistem dari perangkat yang disita.

- **[[Volatility]]**  
  Framework memory forensics.  
  Relevansi: Menganalisis RAM dari server atau perangkat yang ditangkap untuk melihat proses AI yang sedang berjalan (misalnya proses Lavender atau SITS).

- **[[Ghidra / IDA Pro]]**  
  Tools reverse engineering binary.  
  Relevansi: Membongkar binary atau firmware drone Israel untuk melihat algoritma targeting.

- **[[ExifTool]]**  
  Untuk membaca dan menganalisis metadata foto/video.  
  Relevansi: Membuktikan bahwa video serangan drone mengandung data geolokasi, timestamp, dan device signature.

- **[[SHAP]] / [[LIME]] (Explainable AI)**  
  Teknik untuk menjelaskan keputusan model AI “black box”.  
  Relevansi: Membuktikan bahwa keputusan Lavender atau SITS didasarkan pada bias dataset, bukan ancaman nyata.

- **[[FAISS Inspection]]**  
  Menganalisis index pencarian similarity.  
  Relevansi: Membongkar bagaimana NameTag atau Wolf Pack melakukan matching wajah secara cepat.

### **3. Network Forensics**

- **[[Analisis Komunikasi Drone-Cloud]]**  
  Menangkap protokol komunikasi antara SITS (edge) dengan Project Nimbus/Azure.  
  Relevansi: Membuktikan bahwa data korban dikirim secara real-time untuk recursive learning.

- **[[Data Diode Analysis]]**  
  Memeriksa sistem one-way data transfer yang digunakan Israel untuk menjaga keamanan.  
  Relevansi: Menemukan celah meski sistem diklaim “air-gapped”.

### **4. AI Model Forensics**

- **[[Membongkar Black Box]]**  
  Menggunakan teknik XAI (Explainable AI) seperti SHAP, LIME, Integrated Gradients, dan Attention Visualization.  
  Relevansi: Membuktikan bahwa keputusan mematikan AI didasarkan pada pola bias (misalnya “pria Palestina usia 18-45 = ancaman tinggi”).

- **[[Model Extraction]]**  
  Mencoba mengekstrak atau mereplikasi model AI Israel jika ada akses ke perangkat.

### **5. Visual & Video Forensics**

- **[[Deepfake Detection]]**  
  Tools seperti Microsoft Video Authenticator atau algoritma berbasis CNN.  
  Relevansi: Membongkar propaganda Hasbara yang menggunakan deepfake.

- **[[Frame Analysis & Enhancement]]**  
  Menganalisis setiap frame video serangan untuk membuktikan penggunaan AI targeting.

- **[[Geolocation & Photogrammetry]]**  
  Menentukan lokasi pasti serangan dari video.  
  Relevansi: Membantah klaim Israel bahwa target adalah “markas Hamas”.

### **Rekomendasi Strategis**

- **[[Kolaborasi]]**: Gabungkan forensik digital dengan OSINT, testimoni saksi, dan bukti fisik.
- **[[Keamanan]]**: Aktivis forensik harus menggunakan sistem operasi aman (GrapheneOS, Qubes OS) dan teknik opsec ketat.
- **[[Tujuan Akhir]]**: Bukan hanya dokumentasi, tapi bukti yang bisa digunakan di pengadilan internasional untuk membongkar **genosida algoritmik**.

---
# PHASE 

Here is a structured, highly scannable infographic copy and layout blueprint in English. It is designed to be clean, punchy, and ready to be plugged directly into a design tool like Canva, Adobe Illustrator, or Figma.

---

# INFOGRAPHIC BLUEPRINT: DIGITAL & AI FORENSICS METHODOLOGY

### *Unmasking Algorithmic Warfare and Surveillance*

---

## 🛑 PHASE 1: DATA ACQUISITION

**Objective:** Gather raw, unaltered digital evidence while preserving absolute data integrity.

* **Wireshark & tcpdump** *(Network Packet Capture)*
* **Relevance:** Intercepts real-time communication between tactical edge systems (e.g., SITS drones) and cloud infrastructure (Project Nimbus/Azure). Proves data flow from the field to command centers.


* **Cellebrite UFED / Physical Analyzer** *(Mobile Forensics)*
* **Relevance:** Extracts deep data from devices targeted by Pegasus-grade spyware or running occupation surveillance apps (e.g., Blue Wolf).


* **Chip-off Forensics** *(Hardware Extraction)*
* **Relevance:** Desoldering memory chips physically to recover data from locked, wiped, or physically damaged hardware (e.g., downed drones, crushed phones).


* **Other Essential Imaging Tools:**
* `FTK Imager` (Disk imaging) | `dd` / `dc3dd` (Linux-based forensic duplication).

<img width="nax" height="max" alt="Gemini_Generated_Image_sea75bsea75bsea7" src="https://github.com/user-attachments/assets/0c187137-dd0f-49ac-8512-f37ce00d0462" />


 
## 🔍 PHASE 2: EVIDENCE ANALYSIS

**Objective:** Dissect files, memory, and code to reconstruct the digital timeline.

* **Autopsy** *(Open-Source Forensic Platform)*
* **Relevance:** Analyzes master event timelines, file metadata, and system artifacts from seized or recovered storage drives.


* **Volatility** *(Memory Forensics Framework)*
* **Relevance:** Analyzes live RAM dumps from captured servers or devices to identify active, running military AI processes (e.g., Lavender or SITS algorithms).


* **Ghidra / IDA Pro** *(Reverse Engineering)*
* **Relevance:** Decompiles binary files and drone firmware to expose target-selection logic and autonomous code execution.


* **ExifTool** *(Metadata Extraction)*
* **Relevance:** Extracts geolocations, precise timestamps, and device signatures from strike footage to verify exact combat variables.


* **SHAP & LIME** *(Explainable AI - XAI)*
* **Relevance:** Decodes "black box" AI decisions to prove that targeting systems rely on systematic dataset bias rather than verified military threats.


* **FAISS Inspection** *(Vector Similarity Analytics)*
* **Relevance:** Audits rapid facial-recognition matching indexes used by mass surveillance grids like NameTag and Wolf Pack.

<img width="max" height="max" alt="Gemini_Generated_Image_tv7suftv7suftv7s" src="https://github.com/user-attachments/assets/bd32c8bb-faf2-48a6-be92-6d594dc93177" />


 
## 🌐 PHASE 3: NETWORK FORENSICS

**Objective:** Map out the infrastructure driving automated operations.

* **Drone-to-Cloud Comms Mapping**
* Tracks edge-computed target data transmitted to Project Nimbus/Azure servers, proving it is used for immediate, recursive machine learning loop updates.


* **Data Diode Vulnerability Analysis**
* Inspects one-way data transfer protocols designed to safeguard military networks, isolating security leaks even within supposedly "air-gapped" systems.


<img width="max" height="max" alt="Gemini_Generated_Image_mcwnfmcwnfmcwnfm" src="https://github.com/user-attachments/assets/7fbaf704-fc62-4d6f-bba1-d9554bd6d5cc" />

 
## 🤖 PHASE 4: AI MODEL FORENSICS

**Objective:** Auditing the logic of algorithmic execution.

* **Unpacking the Black Box**
* Utilizes XAI techniques (SHAP, LIME, Integrated Gradients, Attention Visualization) to legally prove that AI targeting logic equates demographic profiles (e.g., "Palestinian male, aged 18-45") directly to a high threat index.


* **Model Extraction**
* Reverse-engineers or replicates operational AI models using hardware access to demonstrate internal systemic bias in a controlled sandbox.

<img width="max" height="max" alt="Gemini_Generated_Image_3ioeei3ioeei3ioe" src="https://github.com/user-attachments/assets/0c0002fe-3890-4a4e-a2e8-361636af860a" />

 
## 📷 PHASE 5: VISUAL & VIDEO FORENSICS

**Objective:** Debunking psychological operations and verifying physical strikes.

* **Deepfake Detection Platforms**
* Deploys CNN-based algorithms and tools like Microsoft Video Authenticator to expose and neutralize synthetic media and Hasbara propaganda campaigns.


* **Frame-by-Frame Optimization**
* Enhances and analyzes tactical video frames to verify whether weapon systems engaged targets via autonomous AI tracking profiles.


* **Geolocation & Photogrammetry**
* Cross-references structural landmarks and camera angles to map precise impact coordinates, directly debunking false claims regarding target profiles.

<img width="max" height="max" alt="Gemini_Generated_Image_xj8sysxj8sysxj8s" src="https://github.com/user-attachments/assets/a8d8606b-5a1e-4d19-98ec-73f954fad53f" />


---

## 🛡️ STRATEGIC RECOMMENDATIONS

* **Cross-Domain Collaboration:** Always merge digital forensic data with OSINT investigations, verified eyewitness testimonies, and physical battlefield ballistics.
* **Hardened OPSEC Protocols:** Forensic researchers must operate entirely within hyper-secure environments (e.g., Qubes OS, GrapheneOS) to neutralize counter-surveillance or zero-day retaliatory exploits.
* **The Ultimate Objective:** Transform raw digital data into airtight, court-admissible evidence capable of prosecuting algorithmic genocide in international tribunals.
---
 # [[Explainable AI]]