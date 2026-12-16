# CHANGELOG Dataset Event Budaya Bali

Format mengikuti Keep a Changelog; versi mengikuti Semantic Versioning (MAJOR.MINOR.PATCH).

## [1.0.1] - 2026-12-16
### Diperbaiki
- Nilai kolom `hari` diterjemahkan ke bahasa Indonesia (`Senin`–`Minggu`) atas kebutuhan pelaporan lokal.
- Struktur kolom tetap sama (**PATCH**: 1.0.0 -> 1.0.1).

## [1.0.0] - 2026-12-16
### Ditambahkan
- Rilis awal dataset final: 150 record, 32 kolom, periode 2026-01-03 s.d. 2026-11-06.
- 22 kolom baru hasil transformasi Pertemuan 9 (lihat `docs/catatan_transformasi.json`).
- Data dictionary lengkap (`docs/data_dictionary.csv`), metadata (`docs/metadata.json`), dan peta nama kolom (`docs/peta_nama_kolom.json`).

## Skenario Versioning pada Dataset Event Budaya
- **PATCH (`1.0.0` -> `1.0.1`):** Koreksi atau penyeragaman isi nilai tanpa mengubah struktur kolom (misalnya mengubah nama hari `Monday`–`Sunday` menjadi `Senin`–`Minggu`).
- **MINOR (`1.0.1` -> `1.1.0`):** Penambahan kolom fitur baru atau penambahan baris data event baru untuk bulan berikutnya yang tetap kompatibel dengan skema lama.
- **MAJOR (`1.1.0` -> `2.0.0`):** Perubahan struktur skema yang tidak kompatibel ke belakang, seperti menghapus kolom `*_raw` atau mengganti nama kolom utama.
