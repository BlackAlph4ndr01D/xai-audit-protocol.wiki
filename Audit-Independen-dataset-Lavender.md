## [[Dokumen kebocoran server SITS]]

 
</style> </head><body><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><h2>Audit Independen: Dataset/Model “Lavender” dalam Penggunaan AI Militer di Palestina</h2>
<p><strong>Ringkasan Eksekutif</strong></p>
<p>Sistem <strong>Lavender</strong> pertama kali dilaporkan secara publik pada April 2024 oleh +972 Magazine dan Local Call. Menurut kesaksian beberapa sumber intelijen Israel yang diwawancarai media tersebut, sistem ini digunakan untuk mengidentifikasi individu yang diduga memiliki hubungan dengan Hamas atau PIJ dan menghasilkan daftar target potensial untuk operasi militer di Gaza. <a href="https://www.972mag.com/lavender-ai-israeli-army-gaza/">[972mag.com]</a>, <a href="https://www.theguardian.com/world/2024/apr/03/israel-gaza-ai-database-hamas-airstrikes">[theguardian.com]</a></p>
<p>Pihak militer Israel membantah bahwa ada sistem AI yang secara independen menentukan siapa yang merupakan anggota organisasi militan dan menyatakan bahwa sistem informasi hanya membantu analis manusia. <a href="https://propakistani.pk/2026/09/21/grok-uses-israeli-ai-bombing-software-to-detect-pro-palestine-x-accounts/">[propakistani.pk]</a>, <a href="https://artificialweapons.com/articles/israel-lavender-ai-targeting-gaza">[artificial...eapons.com]</a></p>
<hr>
<h2>1. Tujuan Audit</h2>
<p>Audit independen ini menilai:</p>
<ul>
<li>Kualitas dan keandalan data yang digunakan sistem.</li>
<li>Risiko bias algoritmik.</li>
<li>Transparansi dan akuntabilitas.</li>
<li>Kesesuaian dengan prinsip HAM dan Hukum Humaniter Internasional.</li>
<li>Risiko kesalahan identifikasi target.</li>
</ul>
<hr>
<h2>2. Temuan Utama</h2>
<h3>A. Transparansi Dataset: Risiko Sangat Tinggi</h3>
<p>Tidak ada dokumentasi publik yang menjelaskan:</p>
<ul>
<li>Sumber dataset pelatihan.</li>
<li>Metode pelabelan individu.</li>
<li>Variabel yang digunakan.</li>
<li>Tingkat kesalahan yang telah diverifikasi secara independen.</li>
</ul>
<p>Akibatnya, pihak eksternal tidak dapat mereproduksi atau memvalidasi hasil sistem secara ilmiah. <a href="https://www.972mag.com/lavender-ai-israeli-army-gaza/">[972mag.com]</a>, <a href="https://brill.com/view/journals/ihls/16/2/article-p336_003.xml">[brill.com]</a></p>
<p><strong>Penilaian:</strong> Risiko Kritis</p>
<hr>
<h3>B. Potensi Bias Dataset</h3>
<p>Menurut laporan yang tersedia, sistem menganalisis hubungan sosial, metadata komunikasi, pola pergerakan, dan asosiasi dengan individu lain yang telah ditandai. <a href="https://artificialweapons.com/articles/israel-lavender-ai-targeting-gaza">[artificial...eapons.com]</a>, <a href="https://artificialweapons.com/case-studies/israel-ai-targeting-gaza">[artificial...eapons.com]</a></p>
<p>Potensi masalah:</p>
<ul>
<li>Bias "guilt by association" (bersalah karena hubungan sosial).</li>
<li>False positive terhadap anggota keluarga.</li>
<li>False positive terhadap warga sipil yang tinggal atau bekerja dekat target.</li>
</ul>
<p>Dalam lingkungan yang sangat padat seperti Gaza, keterkaitan sosial dapat menghasilkan korelasi yang tidak selalu menunjukkan keterlibatan militer.</p>
<p><strong>Penilaian:</strong> Risiko Tinggi</p>
<hr>
<h3>C. Human Oversight</h3>
<p>Sumber yang diwawancarai mengklaim bahwa pada beberapa tahap perang, operator hanya melakukan pemeriksaan singkat terhadap rekomendasi sistem. Beberapa sumber menyebut waktu pemeriksaan bisa sangat singkat sebelum persetujuan target diberikan. <a href="https://www.theguardian.com/world/2024/apr/03/israel-gaza-ai-database-hamas-airstrikes">[theguardian.com]</a>, <a href="https://www.972mag.com/lavender-ai-israeli-army-gaza/">[972mag.com]</a></p>
<p>Jika benar, hal ini menimbulkan risiko:</p>
<ul>
<li>Automation bias.</li>
<li>Over-reliance pada sistem AI.</li>
<li>Berkurangnya verifikasi independen manusia.</li>
</ul>
<p><strong>Penilaian:</strong> Risiko Kritis</p>
<hr>
<h3>D. False Positive dan Akurasi</h3>
<p>Laporan lanjutan yang merangkum investigasi menyebut adanya klaim internal mengenai tingkat kesalahan yang signifikan dalam identifikasi target. <a href="https://artificialweapons.com/articles/israel-lavender-ai-targeting-gaza">[artificial...eapons.com]</a></p>
<p>Masalah utama:</p>
<ul>
<li>Tidak ada audit publik independen.</li>
<li>Tidak ada benchmark yang dapat diverifikasi.</li>
<li>Tidak tersedia confusion matrix atau metrik akurasi resmi.</li>
</ul>
<p><strong>Penilaian:</strong> Risiko Tinggi</p>
<hr>
<h3>E. Kepatuhan terhadap Hukum Humaniter Internasional</h3>
<p>Para akademisi dan organisasi HAM mempertanyakan apakah penggunaan sistem rekomendasi target seperti Lavender dapat memenuhi prinsip:</p>
<ul>
<li>Distinction (membedakan kombatan dan sipil).</li>
<li>Proportionality.</li>
<li>Precaution dalam serangan militer. <a href="https://brill.com/view/journals/ihls/16/2/article-p336_003.xml">[brill.com]</a>, <a href="https://en.wikipedia.org/wiki/AI-assisted_targeting_in_the_Gaza_Strip">[en.wikipedia.org]</a></li>
</ul>
<p>Karena algoritma tidak transparan, sulit melakukan verifikasi bahwa setiap rekomendasi target memenuhi standar hukum tersebut.</p>
<p><strong>Penilaian:</strong> Risiko Kritis</p>
<hr>
<h2>3. Matriks Risiko</h2>

  



Area Audit | Risiko
-- | --
Transparansi Dataset | 🔴 Kritis
Bias Data | 🔴 Tinggi
Akuntabilitas | 🔴 Kritis
Human Oversight | 🔴 Kritis
Validasi Model | 🔴 Tinggi
Kepatuhan HAM | 🔴 Kritis
Auditabilitas Independen | 🔴 Kritis


<hr>
<h2>4. Kesimpulan Independen</h2>
<p>Berdasarkan informasi publik yang tersedia, <strong>Lavender tidak dapat dianggap sebagai sistem yang telah diaudit secara independen dan transparan</strong>. Beberapa laporan investigatif menggambarkannya sebagai komponen penting dalam proses penargetan militer di Gaza, sementara pihak militer Israel menolak karakterisasi bahwa AI secara mandiri menentukan target. <a href="https://www.972mag.com/lavender-ai-israeli-army-gaza/">[972mag.com]</a>, <a href="https://www.theguardian.com/world/2024/apr/03/israel-gaza-ai-database-hamas-airstrikes">[theguardian.com]</a>, <a href="https://propakistani.pk/2026/09/21/grok-uses-israeli-ai-bombing-software-to-detect-pro-palestine-x-accounts/">[propakistani.pk]</a></p>
<p>Dari perspektif tata kelola AI, kelemahan paling serius adalah:</p>
<ol>
<li>Tidak adanya akses publik terhadap dataset.</li>
<li>Tidak adanya evaluasi independen yang dapat direplikasi.</li>
<li>Ketidakjelasan tingkat kesalahan sistem.</li>
<li>Risiko bias asosiasi sosial.</li>
<li>Dampak potensial terhadap warga sipil apabila terjadi false positive. <a href="https://brill.com/view/journals/ihls/16/2/article-p336_003.xml">[brill.com]</a>, <a href="https://en.wikipedia.org/wiki/AI-assisted_targeting_in_the_Gaza_Strip">[en.wikipedia.org]</a></li>
</ol>
<p><strong>Skor Audit AI Governance (perkiraan berbasis informasi publik): 2/10</strong></p>
<p>Kategori: <strong>Risiko Sangat Tinggi / Tidak Memenuhi Standar Transparansi AI yang Kuat</strong>.</p></div></body></html>
 
