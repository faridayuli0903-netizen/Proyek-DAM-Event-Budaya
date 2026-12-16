# Dataset Event Budaya Bali (BIFP-243)

Repositori dataset transaksi tiket event seni dan budaya di Bali beserta alur transformasi data (Pertemuan 9) dan penyusunan dataset final berversi (Pertemuan 10).

## Identitas & Metadata
- **Penanggung Jawab:** Yuliana Farida (NIM: 2501010372)
- **Institusi:** INSTIKI - Program Studi Informatika
- **Mata Kuliah:** Data Acquisition & Management (BIFP-243)
- **Versi Dataset Final:** `1.0.1` (`data/final/dataset_event_budaya_v1.0.1.csv`)
- **Periode Data:** 2026-01-03 s.d. 2026-11-06 (150 baris, 32 kolom)
- **Lisensi:** CC BY-NC 4.0

## Struktur Repositori
- `Untitled8.ipynb` — Notebook transformasi data dan pembuatan dataset final berversi
- `data/raw/` — Salinan data mentah (`event_budaya_raw_2026-12-16.csv`)
- `data/interim/` — Data bersih (`event_budaya_bersih.csv`)
- `data/processed/` — Hasil transformasi, reshape wide/long, dan scaling
- `data/final/` — Dataset final berversi (`dataset_event_budaya_v1.0.0.csv` & `dataset_event_budaya_v1.0.1.csv`)
- `docs/` — Dokumentasi (`metadata.json`, `data_dictionary.csv`, `CHANGELOG.md`, `catatan_transformasi.json`, `mapping_kategori.json`, `peta_nama_kolom.json`, `scaler_params.json`)
