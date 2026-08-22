


Peta jalan (*roadmap*) rekayasa AI Agent  menunjukkan bahwa setiap sistem otonom dibangun atas lapisan-lapisan yang dapat diaudit. Ketika arsitektur ini diterapkan pada sistem militer AI seperti **Lavender, Habsora (Gospel), dan Where's Daddy**, audit teknis dilakukan dengan membedah kegagalan di setiap lapisan komponen tersebut.

<img width="max" height="max" alt="WhatsApp Image 2026-08-22 at 17 43 51" src="https://github.com/user-attachments/assets/dcb7d7a4-80f9-43c6-b71c-c9514b8006c2" />


**1. Perception Layer vs. Data Ingestion (Krisis Provenance)**

* **Roadmap Agent:** Memproses input mentah (sensor, log, dokumen) menjadi *embeddings*.
* **Audit Militer AI:** Sistem menyedot data penyadapan masif (CDR seluler, lokasi GPS, grup WhatsApp, pergerakan BSSID Wi-Fi). Kegagalan audit terjadi di *ingestion layer*: sistem tidak memverifikasi *data provenance* (apakah sinyal ponsel dimiliki oleh kombatan atau warga sipil yang membeli ponsel bekas). *Noise* lingkungan langsung dikonversi menjadi input data tanpa filter semantik.

**2. Memory Layer & Knowledge Graph (Poisoning Graph)**

* **Roadmap Agent:** Menyimpan konteks jangka panjang menggunakan *Vector Database* dan *Knowledge Graph* untuk menghubungkan entitas.
* **Audit Militer AI:** Sistem membuat grafik hubungan antar-individu. Audit menemukan bahwa algoritma seperti Lavender menggunakan variabel asosiasi yang cacat: jika seseorang berada di grup percakapan yang sama atau menggunakan Wi-Fi yang sama dengan subjek bernilai tinggi, skor risikonya (*similarity score*) di *Vector DB* melonjak naik, mengidentifikasi seluruh jaringan keluarga sebagai target.

**3. Reasoning Layer vs. Ambang Batas Probabilitas**

* **Roadmap Agent:** Model mengevaluasi kondisi, memecah masalah, dan menghasilkan *reasoning log*.
* **Audit Militer AI:** *Reasoning layer* pada sistem penargetan bekerja secara probabilistik ($0.0 - 1.0$). Audit XAI membuktikan bahwa pengembang tidak mengevaluasi logika internal secara rinci, melainkan hanya menurunkan *threshold* (ambang batas skor) saat membutuhkan kuantitas target lebih banyak, sehingga kriteria kepastian ditukar dengan kecepatan otomatisasi.

**4. Safety, Control & Action Layer (Bypass Human-in-the-Loop)**

* **Roadmap Agent:** *Guardrails*, batas biaya, dan *Human-in-the-Loop* (HITL) untuk mencegah eksekusi berbahaya.
* **Audit Militer AI:** Dalam *pipeline* eksekusi (menghubungkan skor risiko ke sistem penjatuhan bom/Fire Factory), kontrol HITL hancur total. Audit operasional mengonfirmasi bahwa operator manusia hanya diberi waktu 20–30 detik per target—bukan untuk menguji keabsahan data (*validation*), melainkan sekadar melakukan stempel persetujuan (*rubber-stamping*).

**5. Observability & Evaluation Stack (Ketiadaan Feedback Loop)**

* **Roadmap Agent:** Pelacakan *tracing* (LangSmith/LangFuse), evaluasi bias, dan matriks *groundedness*.
* **Audit Militer AI:** *Observability stack* militer hanya mengukur metrik kuantitas eksekusi per hari, bukan ketepatan kualitatif *post-strike*. Ketika >60% korban adalah non-kombatan, tidak ada mekanisme *feedback loop* otomatis yang menghentikan model (*circuit breaker*), karena variabel toleransi dampak kerugian (*collateral damage allowance*) secara sengaja diatur tinggi di tingkat kebijakan.

## [[Penerapan Audit Protocol Rekayasa AI Agent pada Militer AI Zionist Israel]]