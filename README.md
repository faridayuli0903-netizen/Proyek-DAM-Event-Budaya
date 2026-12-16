# Dataset Event Budaya Bali — dari Data Mentah sampai Dataset Final

BIFP-243 Akuisisi dan Manajemen Data · Program Studi Informatika INSTIKI  
Penanggung Jawab: Yuliana Farida (NIM: 2501010372) · @faridayuli0903-netizen

> Seluruh data dalam proyek ini adalah data transaksi tiket event seni dan budaya di Bali untuk keperluan praktikum (tidak memuat data pribadi pengunjung).

## Kondisi awal proyek

Di awal, `data/raw/` berisi data sumber mentah. Folder lain terisi bertahap sesuai alur transformasi data (Pertemuan 9) dan penyusunan dataset final berversi (Pertemuan 10) di [Untitled8.ipynb](https://colab.research.google.com/drive/1D-6PxtSsEdbNOL79NPJpbnz9tpaIHlB-).

```text
Proyek-DAM-Event-Budaya/
├── data/
│   ├── raw/
│   │   ├── event_budaya_raw_2026-12-16.csv    (150 baris, salinan mentah)
│   │   └── event_budaya_bersih.xlsx           (berkas sumber praktikum)
│   ├── interim/
│   │   └── event_budaya_bersih.csv            ← diisi tahap pembersihan awal
│   ├── processed/
│   │   ├── event_budaya_transformed.csv       ← diisi transformasi & 22 kolom baru
│   │   ├── rekap_event_wide.csv               ← rekapitulasi format wide
│   │   └── rekap_event_long.csv               ← rekapitulasi format long
│   └── final/
│       ├── dataset_event_budaya_v1.0.0.csv    ← rilis awal (32 kolom)
│       └── dataset_event_budaya_v1.0.1.csv    ← patch final (hari bahasa Indonesia)
├── docs/
│   ├── metadata.json                          (metadata, lisensi & SHA-256)
│   ├── data_dictionary.csv                    (kamus lengkap 32 kolom)
│   ├── CHANGELOG.md                           (riwayat versi 1.0.0 -> 1.0.1)
│   ├── catatan_transformasi.json              (ringkasan kolom & transformasi)
│   ├── mapping_kategori.json                  (aturan mapping & fallback kategori)
│   ├── peta_nama_kolom.json                   (pemetaan nama kolom snake_case)
│   └── scaler_params.json                     (parameter min-max & z-score)
├── Untitled8.ipynb                            (notebook transformasi & versioning)
└── README.md                                  (dokumentasi utama repositori)
