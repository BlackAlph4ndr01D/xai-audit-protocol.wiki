Arsitektur engine **Identity Resolution** (Penyatuan Identitas) mengolah data dari berbagai sumber yang tidak sejenis (*heterogeneous data*) dengan menggabungkan **Deterministic Matching**, **Probabilistic Inference**, dan **Teori Graf** (*Knowledge Graph*).

---

**1. Data Ingestion & Feature Vectorization (Standardisasi Input)**

Setiap atribut mentah dari sumber berbeda diubah terlebih dahulu menjadi bentuk vektor berstandar:

* **Ad-ID (GAID/IDFA):** Disimpan sebagai *string hash* terstruktur sebagai kunci ID perangkat.
* **Network Probe (BSSID):** Dipetakan ke dalam entitas spasial (*geohash*) dan stempel waktu (*timestamp*).
* **CCTV / Biometrik Fisik:** Ekstraksi fitur wajah oleh *Convolutional Neural Network* (CNN) diubah menjadi *vector embedding* bernilai numerik (misalnya matriks 512 dimensi).

**2. Pembangunan Identity Graph (Graph Store)**

Sistem tidak menyimpan data ini di tabel SQL biasa, melainkan di dalam **Knowledge Graph** (seperti Neo4j atau Amazon Neptune):

* **Node (Simpul):** Setiap fragmen data berdiri sebagai simpul terpisah (Node GAID, Node BSSID, Node Vektor Wajah).
* **Edge (Sisi/Tautan):** Garis penghubung antar-simpul yang memuat **Bobot Keyakinan** (*Confidence Weight*) $W \in [0, 1]$.

**3. Engine Pencocokan Dua Jalur (Dual-Matching Engine)**

| Jalur Matching | Mekanisme Teknis | Contoh Integrasi Multi-Modal |
| --- | --- | --- |
| **Deterministic** | Mengaitkan simpul secara langsung jika terdapat pencocokan kunci keras (*hard key*) 100%. | **GAID + BSSID:** Perangkat dengan GAID tertentu terhubung langsung ke router Wi-Fi (BSSID) yang sama. |
| **Probabilistic** | Menggunakan algoritma *Machine Learning* untuk mengestimasi probabilitas hubungan antar-simpul yang tidak punya kunci bersama. | **BSSID + CCTV:** Mengorelasikan waktu ketersambungan BSSID Wi-Fi dengan *vector embedding* wajah dari CCTV yang berada di koordinat fisik yang sama. |

Model probabilistik menghitung skor keterhubungan antara dua simpul $A$ dan $B$ menggunakan fungsi regresi logistik atau *Graph Neural Network* (GNN):

<img width="max" height="max" alt="Screenshot 2026-08-19 5 27 40 PM" src="https://github.com/user-attachments/assets/96850eb4-2e59-4c99-af4c-1b6466ed8c3d" />

Variabel $X_i$ mengukur kemiripan kosinus (*cosine similarity*) fitur biometrik, tingkat kedekatan ruang-waktu (*spatiotemporal proximity*), dan frekuensi kemunculan bersama (*co-occurrence rate*).

**4. Cluster Consolidation & Entity ID Generation**

Algoritma klastering graf (seperti *Louvain Community Detection* atau *Connected Components*) memindai seluruh *Identity Graph* untuk menemukan kelompok simpul yang terhubung erat:

* Jika akumulasi *Confidence Weight* antar-simpul melampaui ambang batas sistem (misal $> 0.85$), seluruh simpul yang saling terikat (GAID + BSSID + Vektor Wajah) dilebur menjadi satu kelompok.
* Sistem menerbitkan satu kunci identitas tunggal terpadu: **`Entity_ID_X`**.

**5. Temporal Decay & Disambiguation (Pembersihan Dinamis)**

Sistem secara konstan memperbarui struktur graf agar profil tetap akurat:

* **Peluruhan Eksponensial (*Temporal Decay*):** Bobot hubungan antar-simpul meluruh seiring berjalannya waktu jika tidak ada penguatan sinyal baru:

<img width="max" height="max" alt="Screenshot 2026-08-19 5 28 00 PM" src="https://github.com/user-attachments/assets/9ab2bc01-83df-4b9c-8dce-9ac5f146d619" />

* **Pemisahan Entitas (*Disambiguation*):** Jika sebuah `Entity_ID_X` mendadak memancarkan dua sinyal di lokasi yang saling berjauhan pada detik yang sama (*conflicting state*), algoritma secara otomatis memotong *edge* tersebut dan memisahkan simpul menjadi dua profil berbeda.

## [[Kebutaan terhadap integritas data (data provenance)]]