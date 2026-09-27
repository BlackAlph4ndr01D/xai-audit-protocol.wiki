**XAI × AI kill-list**

### Hubungan singkat
**AI kill-list** (contoh Lavender) = mesin mengisi daftar target.  
**XAI (Explainable AI)** = teknik untuk menjawab: *mengapa nama ini masuk daftar / skor ini?*

Tanpa XAI, kill-list = **kotak hitam**: skor keluar, manusia klik, tidak ada penjelasan fitur per kasus.  
Dengan XAI, secara teori bisa diurai: fitur mana yang mendorong skor, seberapa besar, dan apa yang harus berubah agar skor turun.

---

### Apa yang XAI bisa (dan tidak bisa) pada kill-list

| Pertanyaan forensik | Teknik XAI relevan | Kegunaan pada kill-list |
|---------------------|--------------------|-------------------------|
| Mengapa orang X skor 87? | **SHAP**, **LIME** | Kontribusi tiap fitur (lokasi HP, pola kontak, perangkat, dll.) |
| Fitur apa yang paling dominan di model? | **Feature importance**, **SHAP global** | Deteksi bias sistemik (mis. pola yang lebih menandai populasi tertentu) |
| Apa yang harus beda agar tidak jadi target? | **Counterfactual** | “Jika tidak di rumah jam Y / tidak pakai perangkat Z → skor di bawah ambang” |
| Apakah model stabil di data baru? | **PDP / ICE**, audit drift | Cek apakah perang urban mengubah makna fitur |
| Apakah keputusan acak atau sistematis? | Gabungan XAI + log | Bedakan error sporadis vs desain volume + ambang |

**Yang XAI tidak lakukan:**  
Menghentikan serangan.  
Mengganti tanggung jawab hukum.  
Bekerja tanpa akses model, data, dan log — yang militer biasanya **tidak buka**.

---

### Kill-list tanpa XAI (kondisi yang dilaporkan)

Dari investigasi terbuka soal Lavender-class:

- Output = skor / nama.  
- Review manusia sering **detik**, bukan audit fitur.  
- Tidak ada penjelasan publik “fitur A 40%, fitur B 25%”.  
- False positive (~10% internal) **tidak** otomatis memicu penjelasan per kasus.

Akibat: operator mengesahkan **hasil**, bukan **alasan**. Itu human-on-the-loop sebagai stempel, bukan penjelasan.

---

### Kill-list + XAI (skenario audit / resistensi forensik)

Jika model + data bisa diaudit (peneliti, pengadilan, leak terverifikasi):

1. **SHAP per target** → bukti fitur mana yang “membunuh” skor.  
2. **Counterfactual** → tunjukkan jalur non-letal yang model anggap cukup.  
3. **Global importance** → bukti bias dataset (proxy sipil vs kombatan).  
4. **LIME lokal** → penjelasan satu keputusan untuk berkas hukum / PBB.

Ini senjata **epistemik**: mengubah “mesin bilang target” menjadi “mesin bilang target **karena** fitur X, Y, Z dengan bobot …”.

---

### Tabel satu layar

| | **AI kill-list** | **+ XAI** |
|--|------------------|-----------|
| Output | Nama / skor / bangunan | Nama + **mengapa** |
| Manusia | Setuju / tolak cepat | Bisa menolak dengan alasan fitur |
| Error | Statistik (~10%) | Bisa dilacak ke fitur / bias |
| Akuntabilitas | Kabur (“mesin + klik”) | Jejak keputusan lebih bisa digugat |
| Realita Gaza (laporan terbuka) | Kill-list jalan | XAI **tidak** dilaporkan dipakai operasional untuk menjelaskan tiap nama |

---

### Satu kalimat arsip
**XAI pada AI kill-list** = alat forensik untuk membongkar *mengapa* seseorang masuk daftar mati; di medan yang dilaporkan, kill-list (Lavender-class) berjalan tanpa penjelasan fitur publik per target — XAI menjadi kebutuhan audit dan hukum, bukan fitur yang sudah terbukti dipakai IDF untuk menahan tembakan.