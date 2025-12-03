# abk-quiz
https://username.github.io/abk-quiz/
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>UAS Latihan — Penanganan Anak Berkebutuhan Khusus (50 Soal) — Mode Ujian</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#fffaf8;
    --card:#fff;
    --accent:#e6bcc8;
    --accent-2:#f5e9df;
    --text:#3b2f2f;
    --muted:#7a6b6b;
    --gold:#c2a36b;
    --shadow: 0 8px 30px rgba(59,47,47,0.08);
    --radius:14px;
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    font-family:'Poppins', system-ui, -apple-system, "Segoe UI", Roboto, Arial;
    background: linear-gradient(180deg,var(--bg),#fff7f6 60%);
    color:var(--text);
    padding:28px;
  }
  .wrap{max-width:1080px;margin:0 auto}
  header{display:flex;gap:18px;align-items:center;margin-bottom:18px}
  .logo{width:88px;height:88px;border-radius:16px;background:linear-gradient(135deg,var(--accent),#f7dfe6);box-shadow:var(--shadow);display:flex;align-items:center;justify-content:center;font-family:'Playfair Display', serif;font-size:28px;color:#fff;border:4px solid rgba(255,255,255,0.6)}
  h1{margin:0;font-family:'Playfair Display', serif;font-size:22px}
  p.lead{margin:6px 0 0 0;color:var(--muted);font-size:14px}

  .controls-top{display:flex;justify-content:space-between;gap:12px;align-items:center;margin-bottom:14px}
  .card{background:var(--card);border-radius:var(--radius);padding:20px;box-shadow:var(--shadow)}
  .meta{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
  .meta .hint{color:var(--muted);font-size:13px}
  .timer{background:linear-gradient(90deg,var(--accent-2),#fff);padding:8px 12px;border-radius:12px;font-weight:600;color:var(--text);border:1px solid rgba(0,0,0,0.04)}
  .question{
    margin-top:14px;padding:16px;border-radius:12px;border:1px solid rgba(0,0,0,0.04);
    background:linear-gradient(180deg,#fff,#fffefc);
  }
  .qhead{display:flex;justify-content:space-between;align-items:center;gap:12px}
  .qtext{font-family:'Playfair Display', serif;font-weight:600;font-size:18px;color:var(--text);margin-top:8px}
  .opts{margin-top:10px;display:grid;gap:10px}
  .opt{
    display:flex;align-items:flex-start;gap:12px;padding:12px;border-radius:10px;border:1px solid rgba(0,0,0,0.04);
    cursor:pointer;background:#fff;
  }
  .radio{width:34px;height:34px;border-radius:8px;background:var(--accent-2);display:flex;align-items:center;justify-content:center;font-weight:700;font-family:'Playfair Display',serif}
  .opt label{cursor:pointer;flex:1}
  .actionbar{display:flex;justify-content:space-between;align-items:center;margin-top:14px;gap:12px}
  .btn{padding:10px 16px;border-radius:12px;border:0;cursor:pointer;font-weight:700}
  .btn-primary{background:linear-gradient(90deg,var(--accent),#f2a7bf);color:#fff}
  .btn-ghost{background:transparent;border:1px solid rgba(59,47,47,0.06);color:var(--text)}
  .scorebox{margin-top:16px;padding:16px;border-radius:12px;background:linear-gradient(180deg, rgba(242,167,191,0.06), rgba(255,255,255,0.4));border:1px solid rgba(0,0,0,0.03);display:none}
  .review{margin-top:14px;display:none}
  .review .item{padding:12px;border-radius:10px;border:1px solid rgba(0,0,0,0.04);background:var(--accent-2);margin-bottom:8px}
  .small{font-size:13px;color:var(--muted)}
  footer{margin-top:18px;text-align:center;color:var(--muted);font-size:13px}
  @media(max-width:720px){.meta{flex-direction:column;align-items:flex-start}}
</style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">KA</div>
      <div>
        <h1>UAS Latihan — Penanganan Anak Berkebutuhan Khusus</h1>
        <p class="lead">Mode: <strong>Ujian</strong> — Feedback muncul setelah menekan SUBMIT. 50 soal pilihan ganda.</p>
      </div>
    </header>

    <div class="controls-top">
      <div class="meta">
        <div class="hint">Instruksi: Jawab semua soal. Setelah selesai tekan <strong>SUBMIT</strong> untuk melihat skor dan review.</div>
        <div class="timer" id="timer">Waktu: —</div>
      </div>
      <div>
        <button class="btn btn-ghost" id="btnReset">Kosongkan Jawaban</button>
        <button class="btn btn-primary" id="btnSubmit">SUBMIT & Lihat Nilai</button>
      </div>
    </div>

    <section class="card" aria-live="polite" id="quizCard">
      <form id="quizForm">
        <!-- Questions will be injected here -->
      </form>

      <div class="actionbar">
        <div class="small">Total soal: <strong>50</strong> · Mode: <strong>Ujian (feedback di akhir)</strong></div>
        <div style="display:flex;gap:8px">
          <button class="btn btn-ghost" id="btnPrev" disabled>⟵ Sebelumnya</button>
          <button class="btn btn-ghost" id="btnNext">Selanjutnya ⟶</button>
        </div>
      </div>

      <div class="scorebox" id="scoreBox" aria-live="polite">
        <h2 id="scoreText">Skor: —</h2>
        <p id="scoreMsg">—</p>
        <button class="btn btn-primary" id="btnReview">Tampilkan Review Jawaban</button>
        <button class="btn btn-ghost" id="btnRetake">Ulangi Ujian (Reset)</button>
      </div>

      <div class="review" id="reviewArea">
        <h3>Review Jawaban</h3>
        <div id="reviewList"></div>
      </div>

    </section>

    <footer>
      Dibuat berdasarkan topik umum modul Penanganan ABK — gunakan untuk latihan UAS UT.
    </footer>
  </div>

<script>
/* ========= DATA: 50 SOAL (pilihan + jawaban + penjelasan) =========
   Structure: {q, choices:[], answer: index, explain}
*/
const QUIZ = [
{ q:"1. Apa definisi paling tepat dari 'Anak Berkebutuhan Khusus' (ABK)?",
  choices:["Anak yang tidak ingin bersekolah.","Anak yang memiliki kebutuhan pendidikan berbeda karena hambatan fisik, intelektual, sosial-emosional, atau sensorik.","Anak yang pintar di atas rata-rata.","Anak yang hanya butuh dukungan ekonomi."],
  answer:1,
  explain:"ABK memerlukan layanan pendidikan khusus karena kondisi yang memengaruhi proses belajar — bukan sekadar motivasi atau ekonomi."
},
{ q:"2. Manakah contoh tunggal dari gangguan perkembangan komunikasi?",
  choices:["Disleksia","Gangguan bicara/wicara (speech disorder)","Lambat tumbuh","Gangguan motorik halus"],
  answer:1,
  explain:"Gangguan bicara/komunikasi termasuk kesulitan memproduksi suara, artikulasi, fluency, atau penggunaan bahasa."
},
{ q:"3. Tujuan utama IEP (Individualized Education Program) adalah:",
  choices:["Menetapkan hukuman pada siswa bermasalah.","Menetapkan tujuan pendidikan individual serta strategi intervensi dan penilaian.","Membuat semua siswa mengikuti kurikulum umum tanpa adaptasi.","Mencatat absensi harian."],
  answer:1,
  explain:"IEP merancang tujuan, adaptasi, metode, dan cara penilaian sesuai kebutuhan anak."
},
{ q:"4. Manakah strategi paling sesuai untuk anak berkebutuhan penglihatan rendah?",
  choices:["Gunakan font kecil dan papan tulis jauh.","Gunakan bahan kontrast tinggi, audio, taktil, dan beri waktu tambahan.","Mengurangi materi menjadi materi read-only.","Hanya gunakan gambar tanpa teks."],
  answer:1,
  explain:"Adaptasi visual (kontras), audio, materi taktil, serta waktu tambahan membantu akses belajar."
},
{ q:"5. Penilaian yang adil untuk ABK sebaiknya bersifat:",
  choices:["Sama untuk semua tanpa pengecualian.","Fleksibel dengan adaptasi alat dan metode penilaian sesuai kebutuhan.","Hanya berdasarkan kehadiran.","Tanpa penilaian sama sekali."],
  answer:1,
  explain:"Penilaian inklusif memberi adaptasi sehingga kompetensi dinilai valid dan adil."
},
{ q:"6. Contoh teknologi bantu bagi anak dengan kesulitan bicara/komunikasi:",
  choices:["Alat pembaca dokumen.","AAC (augmentative and alternative communication) seperti papan komunikasi atau aplikasi bergambar.","Alat pengukur tekanan darah.","Alat olahraga."],
  answer:1,
  explain:"AAC membantu anak yang sulit berbicara mengekspresikan kebutuhan dan gagasan."
},
{ q:"7. Yang bukan tanda khas ADHD adalah:",
  choices:["Kesulitan mempertahankan perhatian.","Perilaku impulsif dan hiperaktivitas.","Perkembangan bahasa sangat cepat.","Susah menunggu giliran."],
  answer:2,
  explain:"Perkembangan bahasa sangat cepat bukan ciri ADHD; ADHD biasanya gangguan perhatian/aktivitas."
},
{ q:"8. Diferensiasi pembelajaran berarti:",
  choices:["Memberi tugas persis sama untuk seluruh siswa.","Menyesuaikan tujuan, proses, atau produk pembelajaran berdasarkan kebutuhan siswa.","Menghapus ujian untuk semua siswa.","Memberi tugas ekstra pada ABK saja."],
  answer:1,
  explain:"Diferensiasi menyesuaikan konten/proses/produk agar semua siswa dapat belajar sesuai tingkatannya."
},
{ q:"9. Langkah pertama saat guru menemukan tanda masalah belajar pada siswa adalah:",
  choices:["Segera merujuk ke psikolog tanpa observasi.","Amati, dokumentasikan, diskusi dengan orang tua, dan lakukan intervensi awal di kelas.","Hukuman agar anak disiplin.","Memindahkan siswa keluar kelas."],
  answer:1,
  explain:"Pendekatan sistematis: observasi, dokumentasi, komunikasi dan intervensi kelas dulu sebelum rujukan."
},
{ q:"10. Prinsip pendidikan inklusif adalah:",
  choices:["Segregasi anak berdasarkan label.","Memberikan akses dan kesempatan belajar yang setara bagi semua Anak.","Menempatkan semua ABK di sekolah khusus.","Mengabaikan kebutuhan non-akademik."],
  answer:1,
  explain:"Inklusi menekankan akses, partisipasi, dan penghargaan terhadap keberagaman."
},
{ q:"11. Kapan sebaiknya dilakukan rujukan ke layanan spesialis (psikolog/terapis)?",
  choices:["Saat guru kurang sabar.","Jika intervensi kelas tidak cukup dan diperlukan asesmen/terapi profesional.","Hanya saat ujian akhir.","Saat siswa berperilaku baik."],
  answer:1,
  explain:"Rujukan diperlukan bila kebutuhan melampaui kapasitas intervensi sekolah."
},
{ q:"12. Apa perbedaan antara adaptasi dan modifikasi?",
  choices:["Adaptasi mengubah tujuan, modifikasi hanya mengubah waktu.","Adaptasi mengubah cara/alat tanpa mengubah tujuan; modifikasi mengubah tujuan atau materi.","Tidak ada perbedaan.","Modifikasi hanya untuk ABK fisik."],
  answer:1,
  explain:"Adaptasi mempertahankan tujuan tapi mengubah cara/alat; modifikasi mengubah tujuan/standar."
},
{ q:"13. Functional Behavior Assessment (FBA) bertujuan untuk:",
  choices:["Menentukan hukuman yang tepat.","Memahami fungsi perilaku bermasalah sehingga bisa dirancang intervensi efektif.","Menilai kecerdasan anak.","Melatih guru memberi reward."],
  answer:1,
  explain:"FBA mengidentifikasi pemicu, konsekuensi, dan fungsi perilaku untuk intervensi berbasis fungsi."
},
{ q:"14. Positive Behavior Support (PBS) menekankan:",
  choices:["Hukuman sebagai strategi utama.","Pencegahan, pengajaran keterampilan pro-sosial, dan perubahan lingkungan.","Mengisolasi anak bermasalah.","Memberi hadiah terus-menerus tanpa pengajaran."],
  answer:1,
  explain:"PBS fokus pada pencegahan, pengajaran keterampilan pengganti, dan dukungan lingkungan."
},
{ q:"15. Dalam menyusun tujuan pembelajaran pada IEP sebaiknya tujuan bersifat:",
  choices:["Sangat umum dan tidak terukur.","Spesifik, terukur, dapat dicapai, relevan, dan berbatas waktu (SMART).","Hanya berbasis tingkah laku.","Bersifat rahasia tanpa orangtua."],
  answer:1,
  explain:"Tujuan SMART memudahkan pemantauan kemajuan dan evaluasi hasil intervensi."
},
{ q:"16. Manakah intervensi yang tepat untuk anak dengan gangguan pendengaran ringan sampai sedang?",
  choices:["Memberi materi eksklusif tanpa bantuan.","Gunakan alat bantu dengar, posisi duduk strategis, penggunaan visual, dan cek rutin pendengaran.","Mengurangi jam belajar.","Hanya catatan tertulis."],
  answer:1,
  explain:"Kombinasi teknologi bantu, lingkungan, dan strategi komunikasi membantu akses belajar."
},
{ q:"17. Apa fungsi tim multidisiplin dalam pelayanan ABK?",
  choices:["Mengambil alih tugas orang tua sepenuhnya.","Berkolaborasi untuk asesmen, perencanaan IEP, intervensi, dan evaluasi hasil.","Membuat keputusan administratif tanpa konsultasi.","Memberi nilai ujian."],
  answer:1,
  explain:"Tim lintas disiplin menyatukan keahlian untuk layanan terkoordinasi bagi anak."
},
{ q:"18. Salah satu prinsip etika dalam layanan ABK adalah:",
  choices:["Membocorkan data siswa di grup chat.","Menjaga kerahasiaan, menghormati hak dan martabat anak serta keluarga.","Mengabaikan persetujuan orang tua.","Berbicara buruk tentang keluarga siswa."],
  answer:1,
  explain:"Etika menuntut kerahasiaan, informed consent, dan perlakuan bermartabat."
},
{ q:"19. Contoh intervensi yang sesuai untuk anak dengan disleksia adalah:",
  choices:["Latihan visual saja.","Pendekatan multisensori (mis. Orton-Gillingham), pelatihan fonemik, pengajaran terstruktur.","Menghapus bacaan sama sekali.","Mengharuskan membaca keras-keras di depan kelas."],
  answer:1,
  explain:"Pendekatan multisensori dan pengajaran terstruktur terbukti efektif untuk disleksia."
},
{ q:"20. Transisi sekolah-ke-lingkungan berikutnya (mis. SMP, kerja) untuk ABK sebaiknya:",
  choices:["Dilakukan tanpa perencanaan.","Diperencanakan sejak dini dengan tujuan, keterampilan, dukungan, dan koordinasi layanan.","Hanya tergantung pada orangtua.","Dilakukan setelah anak lulus saja."],
  answer:1,
  explain:"Perencanaan transisi melibatkan kesiapan keterampilan, dukungan dan koordinasi pihak terkait."
},
{ q:"21. Apa peran orang tua dalam IEP?",
  choices:["Hanya menandatangani dokumen.","Terlibat dalam perencanaan, memberi informasi riwayat, menyetujui rencana, dan bekerja sama memantau perkembangan.","Dibiarkan tidak tahu.","Menentukan semua tujuan sendiri tanpa guru."],
  answer:1,
  explain:"Kolaborasi orang tua penting untuk membuat IEP relevan dan berkelanjutan."
},
{ q:"22. Teknik pengajaran 'scaffolding' berarti:",
  choices:["Memberi hukuman agar anak cepat belajar.","Memberi dukungan sementara yang ditarik seiring kemampuan anak meningkat.","Memberi tugas ekstra tanpa bantuan.","Mengulang materi tanpa variasi."],
  answer:1,
  explain:"Scaffolding memberikan bantuan yang dikurangi secara bertahap saat kemampuan tumbuh."
},
{ q:"23. Manakah tindakan yang sesuai ketika anak mengalami meltdown (autism):",
  choices:["Meninggalkan anak sendirian di tempat ramai.","Menjaga keselamatan, memberikan ruang aman, menenangkan, dan mengurangi rangsangan.","Memaksa bicara saat meltdown.","Mengabaikan sampai berhenti."],
  answer:1,
  explain:"Fokus pada keselamatan, de-eskalasi, dan pengurangan stimulus adalah tindakan tepat."
},
{ q:"24. Penilaian berulang pada IEP biasanya dilakukan:",
  choices:["Sekali seumur hidup anak.","Secara periodik (mis. tiap semester) untuk memantau kemajuan dan menyesuaikan rencana.","Setiap jam pelajaran.","Hanya jika anak nakal."],
  answer:1,
  explain:"Penilaian berkala memungkinkan pemantauan dan penyesuaian intervensi."
},
{ q:"25. Contoh program pendukung sosial-emosional untuk ABK meliputi:",
  choices:["Pelatihan keterampilan sosial, pengelolaan emosi, dan kelompok bermain terstruktur.","Memaksa anak berkompetisi setiap hari.","Mengisolasi anak selama jam istirahat.","Memberi nilai tambahan."],
  answer:0,
  explain:"Program SKS dan pelatihan keterampilan membantu interaksi sosial dan regulasi emosi."
},
{ q:"26. Penempatan 'inklusif' berarti:",
  choices:["Semua siswa ABK diajarkan di kelas reguler dengan dukungan yang sesuai.","ABK ditempatkan di sekolah terpisah saja.","ABK tidak boleh ikut kegiatan ekstrakurikuler.","Semua siswa dipisah berdasarkan kemampuan."],
  answer:0,
  explain:"Inklusi memungkinkan siswa berkebutuhan belajar bersama teman sebaya dengan dukungan perlu."
},
{ q:"27. Manakah tanda awal autisme pada anak balita?",
  choices:["Perkembangan bicara lebih cepat daripada teman sebayanya.","Kesulitan interaksi sosial, kontak mata terbatas, dan pola main berulang.","Minat tinggi pada buku bacaan.","Meningkatnya berat badan."],
  answer:1,
  explain:"Autisme sering ditandai gangguan interaksi sosial, komunikasi, dan pola perilaku terbatas/berulang."
},
{ q:"28. Skema asesmen formal yang sering digunakan untuk menilai kecerdasan adalah:",
  choices:["Observasi di kelas saja.","Tes IQ standar seperti WISC.","Hanya nilai ujian akhir.","Panjang lengan."],
  answer:1,
  explain:"WISC dan tes intelijen lain digunakan untuk asesmen kognitif formal."
},
{ q:"29. 'Universal Design for Learning' (UDL) bertujuan untuk:",
  choices:["Menciptakan lingkungan belajar yang satu cara untuk semua.","Menyediakan multiple means of engagement, representation, and expression agar materi dapat diakses beragam siswa.","Mengurangi materi menjadi sangat sederhana.","Menghilangkan evaluasi."],
  answer:1,
  explain:"UDL menciptakan kurikulum yang fleksibel untuk memenuhi kebutuhan beragam siswa."
},
{ q:"30. Penanganan terhadap gangguan motorik halus dapat melibatkan:",
  choices:["Terapi okupasi, latihan keterampilan tangan, penggunaan alat bantu adaptif.","Memberi latihan lari panjang.","Hanya obat-obatan.","Menghindari menulis selamanya."],
  answer:0,
  explain:"Terapi okupasi dan latihan spesifik membantu keterampilan motorik halus."
},
{ q:"31. Apa yang dimaksud 'least restrictive environment' (LRE) dalam pendidikan inklusif?",
  choices:["Tempat paling sedikit fasilitas.","Lingkungan pendidikan yang memungkinkan ABK belajar bersama teman sebaya sebanyak mungkin sambil menerima dukungan yang diperlukan.","Lingkungan paling menyulitkan.","Ruang khusus yang terpisah jauh dari teman."],
  answer:1,
  explain:"LRE menjamin akses maksimum dalam pengaturan paling inklusif yang efektif bagi anak."
},
{ q:"32. Ketika menggunakan AAC (alat komunikasi), yang paling penting adalah:",
  choices:["Menggunakan perangkat termurah.","Mengajarkan penggunaan AAC konsisten dan melibatkan keluarga serta teman sebaya.","Hanya mengandalkan AAC tanpa intervensi bicara.","Membiarkannya rusak."],
  answer:1,
  explain:"Keberhasilan AAC tergantung pada pengajaran, konsistensi, dan dukungan lingkungan."
},
{ q:"33. Contoh adaptasi lingkungan kelas untuk siswa sensori over-responsive:",
  choices:["Menambah lampu yang terang dan musik keras.","Memberi area tenang, headphone peredam suara, dan pengurangan stimulus visual.","Menyuruh berdiri terus.","Mengubah jadwal tanpa info."],
  answer:1,
  explain:"Modifikasi lingkungan mengurangi overstimulasi dan membantu regulasi sensori."
},
{ q:"34. Intervensi awal (early intervention) penting karena:",
  choices:["Hanya untuk statistik.","Perkembangan otak cepat pada usia dini; intervensi awal meningkatkan outcome jangka panjang.","Untuk menunda sekolah.","Supaya anak selalu di rumah."],
  answer:1,
  explain:"Intervensi dini berdampak besar karena plastisitas otak di masa awal kehidupan."
},
{ q:"35. Ketika menyusun tujuan IEP untuk kemampuan berkomunikasi, indikator keberhasilan harus:",
  choices:["Tidak terukur dan umum.","Spesifik dan terukur (mis. 'menggunakan 5 kata untuk meminta bantuan dalam 4 dari 5 kesempatan').","Terlalu tinggi sehingga tidak mungkin dicapai.","Hanya ditulis oleh psikolog."],
  answer:1,
  explain:"Indikator terukur memudahkan pemantauan dan bukti kemajuan."
},
{ q:"36. Prinsip 'least intrusive intervention' menyarankan:",
  choices:["Menggunakan intervensi paling keras dulu.","Memilih strategi yang paling sedikit mengganggu hak/kenyamanan anak tapi efektif.","Menghukum di depan kelas.","Mengisolasi anak setiap kali terjadi masalah."],
  answer:1,
  explain:"Pilih intervensi yang efektif namun minim dampak negatif atau invasif."
},
{ q:"37. Manakah contoh instruksi efektif untuk anak dengan kesulitan memproses bahasa?",
  choices:["Memberi instruksi panjang sekaligus.","Memberi instruksi singkat, jelas, langkah demi langkah, dan didampingi visual.","Mengabaikan mereka.","Meminta mereka belajar sendiri."],
  answer:1,
  explain:"Instruksi sederhana dan visual membantu pemahaman pada anak dengan processing difficulties."
},
{ q:"38. 'Response to Intervention' (RTI) adalah:",
  choices:["Sebuah model untuk pemberian intervensi bertingkat berdasarkan respons murid.","Sebuah metode hukuman.","Program olahraga.","Sebuah jenis tes."],
  answer:0,
  explain:"RTI memberikan dukungan bertingkat (tiered) berdasarkan kebutuhan dan respons siswa."
},
{ q:"39. Ketika menyusun soal ujian untuk ABK, guru perlu:",
  choices:["Membuat soal setara tapi mempertimbangkan adaptasi waktu, alat, atau format agar aksesif.","Memberi soal lebih susah agar adil.","Menghilangkan semua soal bacaan tanpa alasan.","Membiarkan siswa menyontek."],
  answer:0,
  explain:"Soal harus valid namun disertai akomodasi agar semua siswa dapat menunjukkan kompetensi."
},
{ q:"40. Fungsi pendokumentasian perkembangan siswa ABK adalah:",
  choices:["Hanya untuk arsip.","Memantau kemajuan, menginformasikan penyesuaian intervensi, dan komunikasi dengan orangtua/spesialis.","Untuk menghakimi keluarga.","Untuk iklan sekolah."],
  answer:1,
  explain:"Dokumentasi mendukung evaluasi efektivitas intervensi dan komunikasi antar pihak."
},
{ q:"41. Intervensi untuk anak dengan kesulitan penyesuaian sosial bisa melibatkan:",
  choices:["Kelompok keterampilan sosial, pelatihan role-play, dan bimbingan terpimpin.","Mengisolasi mereka agar tidak berinteraksi.","Memberikan tugas akademik tambahan.","Memberi hadiah tanpa panduan."],
  answer:0,
  explain:"Intervensi sosial membantu pengembangan keterampilan interaksi melalui latihan terstruktur."
},
{ q:"42. Saat menulis laporan asesmen, elemen penting yang harus ada adalah:",
  choices:["Teks panjang tanpa ringkasan.","Ringkasan eksekutif, temuan, rekomendasi, dan saran intervensi praktis.","Hanya daftar nilai.","Hanya diagnosa."],
  answer:1,
  explain:"Laporan perlu ringkasan, temuan, interpretasi, dan rekomendasi implementable."
},
{ q:"43. Peran komunitas dan layanan publik dalam mendukung ABK mencakup:",
  choices:["Memberikan layanan terapi, dukungan keluarga, pelatihan kerja, dan aksesibilitas.","Mengabaikan sekolah.","Hanya memberi donasi uang tanpa koordinasi.","Membatasi akses anak ke fasilitas umum."],
  answer:0,
  explain:"Layanan komunitas melengkapi dukungan pendidikan lewat terapi, pelatihan, dan akses layanan sosial."
},
{ q:"44. Dalam konteks ABK, 'bias budaya' pada asesmen berarti:",
  choices:["Asesmen dipilih acak.","Alat asesmen mungkin kurang valid jika tidak mempertimbangkan budaya/ bahasa anak, menyebabkan interpretasi keliru.","Semua tes adil untuk semua budaya.","Asesmen selalu akurat."],
  answer:1,
  explain:"Asesmen harus sensitif budaya dan bahasa agar hasil valid dan tidak merugikan anak tertentu."
},
{ q:"45. Saat anak ABK mengalami kecemasan di sekolah, strategi pertama guru adalah:",
  choices:["Merefensikan ke rumah sakit jiwa segera.","Memberi lingkungan tenang, validasi perasaan, dan strategi coping sederhana.","Mengabaikan supaya terbiasa.","Memberi tugas tambahan agar lupa kecemasan."],
  answer:1,
  explain:"Respons suportif yang menenangkan serta pengajaran strategi koping efektif untuk kecemasan."
},
{ q:"46. Manakah pendekatan yang sesuai untuk anak dengan gangguan spektrum autisme dalam pembelajaran sains?",
  choices:["Metode ekspositori panjang tanpa visual.","Penggunaan visual supports, jadwal rutin, tugas terstruktur, dan aktivitas praktis.","Diskusi panjang tanpa struktur.","Hanya membaca teori."],
  answer:1,
  explain:"Anak ASD sering mendapat manfaat dari visual, rutinitas, dan kegiatan hands-on."
},
{ q:"47. Kapan intervensi farmakologis (obat) dipertimbangkan?",
  choices:["Sebagai pilihan pertama untuk semua kasus.","Dipertimbangkan setelah asesmen medis dan sebagai bagian dari rencana luas bersama profesional kesehatan.","Setiap kali guru merasa repot.","Hanya untuk perilaku biasa."],
  answer:1,
  explain:"Obat harus berdasarkan rekomendasi medis, mempertimbangkan manfaat/risiko, dan terkoordinasi dengan tim."
},
{ q:"48. Bagaimana sebaiknya sekolah menanggapi kebutuhan ABK selama kegiatan ekstrakurikuler?",
  choices:["Mengecualikan mereka dari kegiatan.","Memberikan akomodasi dan dukungan sehingga ABK dapat berpartisipasi sesuai kemampuan.","Memberi kegiatan terpisah tanpa integrasi.","Tidak memberi informasi orangtua."],
  answer:1,
  explain:"Partisipasi inklusif di ekstrakurikuler meningkatkan keterlibatan sosial dan perkembangan holistik."
},
{ q:"49. Salah satu indikator keberhasilan program ABK adalah:",
  choices:["Jumlah anak yang dikeluarkan dari sekolah.","Perbaikan fungsional dalam kemandirian akademik/sosial dan kepuasan keluarga.","Banyaknya dokumen administrasi.","Banyaknya hukuman yang diberikan."],
  answer:1,
  explain:"Keberhasilan diukur lewat outcome fungsional, partisipasi, dan kepuasan stakeholder."
},
{ q:"50. Jika guru merasa belum cukup kompeten menangani kasus ABK tertentu, langkah paling tepat adalah:",
  choices:["Menghindar dan berharap masalah hilang.","Mencari dukungan: berdiskusi dengan kolega, orangtua, dan merujuk ke spesialis sambil belajar lebih lanjut.","Mengkritik orangtua di depan anak.","Memecat anak dari kelas."],
  answer:1,
  explain:"Respons profesional melibatkan kolaborasi, rujukan, dan peningkatan kompetensi."
}
];

/* ========== App Logic ========== */
const form = document.getElementById('quizForm');
const btnSubmit = document.getElementById('btnSubmit');
const btnReset = document.getElementById('btnReset');
const btnPrev = document.getElementById('btnPrev');
const btnNext = document.getElementById('btnNext');
const btnReview = document.getElementById('btnReview');
const btnRetake = document.getElementById('btnRetake');
const scoreBox = document.getElementById('scoreBox');
const scoreText = document.getElementById('scoreText');
const scoreMsg = document.getElementById('scoreMsg');
const reviewArea = document.getElementById('reviewArea');
const reviewList = document.getElementById('reviewList');
const timerEl = document.getElementById('timer');

let currentIndex = 0;
let total = QUIZ.length;
let userAnswers = Array(total).fill(null);
let submitted = false;

/* Optional: simple timer (not enforced) */
let startTime = Date.now();
function updateTimer(){
  const diff = Math.floor((Date.now()-startTime)/1000);
  const m = String(Math.floor(diff/60)).padStart(2,'0');
  const s = String(diff%60).padStart(2,'0');
  timerEl.textContent = `Waktu: ${m}:${s}`;
}
setInterval(updateTimer,1000);

/* Render questions as paginated (one per page) */
function renderQuestion(i){
  form.innerHTML = '';
  const item = QUIZ[i];
  const qBox = document.createElement('div');
  qBox.className = 'question';
  qBox.innerHTML = `
    <div class="qhead">
      <div class="small">Soal ${i+1} / ${total}</div>
      <div class="small">ID: Q${i+1}</div>
    </div>
    <div class="qtext">${item.q}</div>
    <div class="opts" id="opts"></div>
  `;
  form.appendChild(qBox);

  const opts = document.getElementById('opts');
  item.choices.forEach((ch, idx) => {
    const id = `q${i}_opt${idx}`;
    const wrapper = document.createElement('div');
    wrapper.className = 'opt';
    wrapper.innerHTML = `
      <div class="radio">${String.fromCharCode(65+idx)}</div>
      <label for="${id}">${ch}</label>
      <input type="radio" name="q${i}" id="${id}" value="${idx}" style="display:none">
    `;
    // clicking wrapper selects radio
    wrapper.addEventListener('click', ()=>{
      if(submitted) return;
      const input = wrapper.querySelector('input');
      input.checked = true;
      userAnswers[i] = Number(input.value);
    });
    // restore if previously chosen
    opts.appendChild(wrapper);
  });

  // if user had answer, set it checked visually
  if(userAnswers[i] !== null){
    const chosen = userAnswers[i];
    const input = document.getElementById(`q${i}_opt${chosen}`);
    if(input) input.checked = true;
  }

  // update prev/next disabled
  btnPrev.disabled = (i === 0);
  btnNext.disabled = (i === total-1);
  // update URL hash
  location.hash = `q${i+1}`;
}

/* initial render */
renderQuestion(currentIndex);

/* navigation */
btnPrev.addEventListener('click', ()=>{
  if(currentIndex > 0){
    currentIndex--;
    renderQuestion(currentIndex);
  }
});
btnNext.addEventListener('click', ()=>{
  if(currentIndex < total-1){
    currentIndex++;
    renderQuestion(currentIndex);
  }
});

/* submit */
btnSubmit.addEventListener('click', ()=>{
  if(submitted) return;
  // check at least one answered? but mode Ujian expects full; allow partial but warn
  const unanswered = userAnswers.reduce((acc,val,idx)=> acc.concat(val===null? idx+1:[]), []);
  if(unanswered.length > 0){
    if(!confirm(`Masih ada ${unanswered.length} soal belum dijawab (mis. soal ${unanswered.slice(0,5).join(', ')}). Tetap submit?`)) return;
  }
  evaluate();
});

/* reset */
btnReset.addEventListener('click', ()=>{
  if(confirm('Kosongkan semua jawaban dan mulai ulang?')){
    userAnswers = Array(total).fill(null);
    submitted = false;
    currentIndex = 0;
    startTime = Date.now();
    renderQuestion(0);
    scoreBox.style.display = 'none';
    reviewArea.style.display = 'none';
  }
});

/* retake (same as reset + scroll) */
btnRetake.addEventListener('click', ()=>{
  btnReset.click();
  window.scrollTo({top:0,behavior:'smooth'});
});

/* Evaluate and show score + prepare review data */
function evaluate(){
  submitted = true;
  // compute score
  let score = 0;
  for(let i=0;i<total;i++){
    if(userAnswers[i] === QUIZ[i].answer) score++;
  }
  scoreText.textContent = `Skor: ${score} / ${total} (${Math.round(score/total*100)}%)`;
  let msg = '';
  const pct = Math.round(score/total*100);
  if(pct >= 85) msg = 'Hebat — penguasaan materi sangat baik.';
  else if(pct >= 65) msg = 'Baik — ada beberapa area untuk ditingkatkan.';
  else msg = 'Perlu pengulangan materi terutama strategi dan intervensi.';
  scoreMsg.textContent = msg;
  scoreBox.style.display = 'block';
  // build review list (but hidden until user klik Tampilkan Review)
  reviewList.innerHTML = '';
  QUIZ.forEach((item, idx) => {
    const user = userAnswers[idx];
    const correct = item.answer;
    const el = document.createElement('div');
    el.className = 'item';
    el.innerHTML = `
      <div style="display:flex;justify-content:space-between;gap:12px">
        <div><strong>Soal ${idx+1}.</strong> ${item.q}</div>
        <div class="small">${user === null ? 'Belum dijawab' : (user===correct ? '✅ Benar' : '❌ Salah')}</div>
      </div>
      <div style="margin-top:8px">
        <div class="small"><strong>Jawabanmu:</strong> ${user===null? '-': String.fromCharCode(65+user) + '. ' + item.choices[user]}</div>
        <div class="small" style="margin-top:4px"><strong>Jawaban benar:</strong> ${String.fromCharCode(65+correct)}. ${item.choices[correct]}</div>
        <div style="margin-top:8px;color:var(--muted)"><em>Penjelasan:</em> ${item.explain}</div>
      </div>
    `;
    reviewList.appendChild(el);
  });

  // scroll to score
  scoreBox.scrollIntoView({behavior:'smooth'});
}

/* show review on demand */
btnReview.addEventListener('click', ()=>{
  reviewArea.style.display = 'block';
  reviewArea.scrollIntoView({behavior:'smooth'});
});

/* allow keyboard selection (A-D) for current question */
document.addEventListener('keydown', (e)=>{
  if(submitted) return;
  const key = e.key.toUpperCase();
  if(['A','B','C','D'].includes(key)){
    const idx = ['A','B','C','D'].indexOf(key);
    // select radio if exists
    const input = document.getElementById(`q${currentIndex}_opt${idx}`);
    if(input){
      input.checked = true;
      userAnswers[currentIndex] = idx;
    }
  }
  if(e.key === 'ArrowLeft') btnPrev.click();
  if(e.key === 'ArrowRight') btnNext.click();
});

/* Persist selections visually when navigating: we need to set checked states on render.
   We already set input.checked when rendering if userAnswers present, but after user clicks wrapper,
   the input is checked but we need to ensure that when we move to next/prev the selection remains. 
   This is handled by userAnswers array.
*/

/* Before unload warn if not submitted */
window.addEventListener('beforeunload', function (e) {
  if(!submitted && userAnswers.some(a=>a!==null)){
    e.preventDefault();
    e.returnValue = '';
  }
});
</script>

</body>
</html>
