# SIMRS CoreX — core Exchange Jadwal Dokter, BPJS & SIMGOS

> Aplikasi internal yang dibangun dari nol untuk mengelola jadwal dokter rumah sakit dan menyelaraskannya dengan **BPJS Kesehatan** (Antrean RS / HFIS) dan **SIMGOS** (SIMRS rumah sakit). Bagian dari ekosistem SIMRS CoreX yang mencakup modul Rekam Medis, Farmasi, SIMRS Solok, dan Jadwal Dokter.

| | |
|---|---|
| Instansi | RSUD Mohammad Natsir Solok, Instalasi SIMRS |
| Peran saya | Analisis, desain, dan pengembangan end-to-end; operasional di server Docker |
| Status | Produksi, dipakai internal |

## Masalah yang diselesaikan

Jadwal dokter harus sama di tiga tempat: catatan internal rumah sakit, BPJS (dipakai pasien JKN untuk mendaftar online), dan SIMGOS. Setiap tarikan jadwal dari BPJS menimpa pengaturan lokal seperti kapasitas dan poli subspesialis, dan status "terkirim" dari BPJS tidak menjamin jadwal benar-benar berubah. CoreX menjadi satu tempat untuk mengubah jadwal, lalu memastikan perubahan itu benar-benar berlaku di semua sistem.

## Fitur utama

- **Dashboard jadwal hari ini** per poli, dengan jam dan status dokter.
- **Referensi dan update jadwal dokter** ke BPJS, termasuk cuti dokter, dengan pelacakan status setiap operasi.
- **Rekonsiliasi otomatis**: cron harian membaca ulang jadwal dari BPJS dan membandingkan jamnya, karena BPJS memproses perubahan hingga 24 jam dan payload hanya memuat hari dalam seminggu, bukan tanggal.
- **Kapasitas dokter**: default mingguan dan override per tanggal; nilai ditulis ulang otomatis setelah setiap tarikan HFIS.
- **Nilai tetap SIMGOS**: poli subspesialis dan kapasitas default dijaga agar tidak tertimpa data BPJS.
- **Kuota JKN / non-JKN per poli** dengan deteksi konfigurasi ambigu sebelum diubah.
- **Master data** poli dan dokter, log aktivitas, ekspor log ke PDF.
- Notifikasi Telegram untuk otomasi cron.

## Arsitektur

```mermaid
flowchart LR
  U[Petugas SIMRS] --> C[SIMRS CoreX<br/>PHP 8 + Apache]
  C -->|signing + enkripsi| B[BPJS Antrean RS / HFIS]
  C -->|webservice resmi| S[SIMGOS registrasi online]
  C --> DB[(MariaDB bersama)]
  CR[Cron harian] --> RC[reconcile_jadwal] --> B
  RC --> T[Telegram]
```

Prinsip desain: semua penulisan ke SIMGOS lewat webservice resminya, bukan langsung ke database; bagian kriptografi BPJS dipisah ke satu modul bersama agar tidak ada dua versi yang diam-diam gagal mendekripsi.

## Tech stack

| Lapis | Teknologi |
|---|---|
| Aplikasi | PHP 8 (native), JavaScript, jQuery |
| Integrasi | BPJS Antrean RS (HFIS), webservice SIMGOS, LZ-String |
| Data | MariaDB |
| Laporan | Dompdf |
| Deploy | Docker, CI/CD, cron, Telegram bot |

---

> **Catatan kerahasiaan.** Kode sumber aplikasi ini private karena milik/dipakai instansi. Repo ini hanya menjelaskan konteks, fitur, arsitektur, dan peran saya. Tidak ada kode, data pegawai, data pasien, alamat server, maupun kredensial di sini.

**Maizan Insani Akbar** · Software Engineer & System Analyst · [Portfolio](https://izanmaizan.vercel.app) · [LinkedIn](https://www.linkedin.com/in/izanmaizan/) · [GitHub](https://github.com/izanmaizan)
