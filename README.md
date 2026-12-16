# sirenstra
Sistem Informasi Rencana Strategis (SIRenstra) Pimpinan Daerah Ikatan Pelajar Muhammadiyah (PD IPM) Kabupaten Magelang Periode 2026–2028. Dikemas sebagai Progressive Web App (PWA) berbasis Google Apps Script &amp; Google Sheets yang dapat di-install langsung sebagai aplikasi desktop di laptop/PC.

# SIRenstra PD IPM Kabupaten Magelang (2026–2028)

**Sistem Informasi Rencana Strategis (SIRenstra)** adalah aplikasi manajemen perencanaan program kerja, penganggaran, dan struktur personalia **Pimpinan Daerah Ikatan Pelajar Muhammadiyah (PD IPM) Kabupaten Magelang** untuk Periode Kepengurusan **2026–2028**.

Repositori ini menyediakan antarmuka **Progressive Web App (PWA)** ringan yang terhubung langsung dengan mesin backend **Google Apps Script** dan database **Google Spreadsheet**, sehingga sistem dapat di-install dan dijalankan layaknya aplikasi desktop mandiri pada laptop maupun PC.

---

## Fitur Utama

### 1. Portal Bidang (12 Bidang)
Setiap bidang memiliki akun akses mandiri untuk menyusun dan mengelola **5 Aspek Renstra**:
* **Aspek 1 — Tupoksi & Masalah:** Identitas personalia bidang, tupoksi utama Tanfidz/AD-ART, serta analisis akar masalah dan potensi bidang.
* **Aspek 2 — Theory of Change (ToC) & Risiko:** Pemetaan *Input, Activities, Output, Outcome, Impact*, serta analisis risiko dan strategi mitigasi.
* **Aspek 3 — Matriks Renstra:** Penyusunan program kerja, indikator keberhasilan (KPI), estimasi anggaran, serta penjadwalan lintas triwulan (**TW 1 s.d. TW 4**).
* **Aspek 4 — Proposal & RAB:** Penyusunan kerangka acuan kegiatan unggulan beserta rincian Rencana Anggaran Biaya (RAB) otomatis.
* **Aspek 5 — Mitra NGO & Fundraising:** Pemetaan jejaring mitra strategis serta perencanaan aksi kemandirian dana (*fundraising*).

### 2. Portal KSB (Ketua, Sekretaris, Bendahara)
* **Dashboard Rekapitulasi Daerah:** Pemantauan progres kelengkapan borang dari seluruh bidang secara *real-time*.
* **Kurasi Program Prioritas:** Peninjauan matriks program bidang dan penetapan status Program Prioritas PD IPM Kabupaten Magelang.
* **Rekap Jadwal & Anggaran 1 Periode:** Akumulasi jadwal kegiatan (Desember 2026 – Desember 2028) serta neraca kebutuhan biaya terhadap proyeksi pemasukan.
* **Manajemen Personalia & Export PDF SK:** Pengelolaan data pimpinan lengkap dengan fitur cetak otomatis dokumen **Surat Keputusan (SK) Struktural** berformat A4 siap unduh.

### 3. Keamanan & Dukungan Multi-User
* Dilengkapi mekanisme antrean penulisan data berbasis `LockService` pada Google Apps Script sehingga aman digunakan secara bersamaan oleh seluruh bidang saat rapat pleno berlangsung.

---

## Arsitektur & Struktur File

```text
sirenstra-pd-ipm/
├── index.html          # PWA Shell & loader layar penuh
├── manifest.json       # Konfigurasi identitas aplikasi desktop (nama & ikon)
├── sw.js               # Service Worker untuk dukungan instalasi PWA
├── logo-ipm-192.png    # Ikon aplikasi ukuran 192x192 px
├── logo-ipm-512.png    # Ikon aplikasi ukuran 512x512 px
└── README.md           # Dokumentasi repositori
