# SIMRS CoreX

Modul pendukung sistem informasi rumah sakit: pengelolaan jadwal dokter, kapasitas, dan kuota poli, dengan integrasi ke layanan eksternal.

## Kegunaan

- Mengelola jadwal dokter dan kuota per poli.
- Menyelaraskan data jadwal dengan layanan lain.
- Mencatat aktivitas dan menyediakan ekspor laporan.

## Tech stack

| Lapis | Teknologi |
|---|---|
| Bahasa | PHP |
| Laporan | dompdf |
| Data | MariaDB |
| Infrastruktur | Docker Compose |

## Alur singkat

1. Data jadwal dan kapasitas dimasukkan lewat antarmuka admin.
2. Modul menyelaraskan data dengan layanan terkait.
3. Aktivitas dicatat untuk jejak audit.
4. Laporan diekspor ke PDF.

## Ringkasan

| | |
|---|---|
| Mulai dikembangkan | Oktober 2025 |
| Status | Aktif dipakai internal |

> Kode sumber tidak dipublikasikan. Repo ini hanya menjelaskan kegunaan, stack, dan alur kerja. Tidak ada data pengguna, data pasien, atau kredensial di sini.
