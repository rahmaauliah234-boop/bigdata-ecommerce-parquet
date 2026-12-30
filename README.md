# Optimasi Pemrosesan Data Transaksi E-Commerce Skala Besar Tanpa Memory Crash Menggunakan PySpark, Partitioning, dan Parquet

Proyek akhir mata kuliah Big Data (Kategori A: Batch ETL & Parquet Benchmark).

## Anggota Kelompok
| Nama | NIM | Peran |
|---|---|---|
| Hamzah Amirullah | 241011042 | Lead Data Engineer |
| Nuranita | 241011116 | Transformasi Data |
| Rahma Auliah | 241011103 | Penyimpanan Parquet |
| Mujahidatus Sholeha | 241011109 | Benchmarking |
| Ahmad Muahyat | 221011086 | Dokumentasi & Video |

## Dataset
[eCommerce Behavior Data from Multi-Category Store (REES46)](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store), Oktober dan November 2019.

- Ukuran CSV: 14 GB (2019-Oct.csv 5,3 GB, 2019-Nov.csv 8,4 GB)
- Jumlah baris: 109.950.743
- Dataset tidak disertakan di repositori karena ukurannya besar.

## Environment
Google Colab (PySpark)

## Struktur Repositori
- `01_ingestion_eda.ipynb` : pembacaan data dan eksplorasi awal
- `02_transformasi.ipynb` : pembersihan dan agregasi data
- `03_parquet.ipynb` : penyimpanan Parquet tanpa dan dengan partisi
- `04_benchmark.ipynb` : benchmark CSV vs Parquet dan Pandas vs PySpark
- `results/` : tabel dan grafik hasil benchmark
- `logbook.md` : catatan progres mingguan

## Cara Menjalankan
1. Buka notebook di Google Colab, lalu jalankan sesuai urutan nomor.
2. Notebook 01 dan 03 meminta file `kaggle.json`. Notebook 02 dan 04 mengunduh data dengan `kagglehub`.

## Hasil Benchmark
Median waktu dari tiga percobaan (detik):

| Kueri | CSV | Parquet tanpa partisi | Parquet berpartisi |
|---|---|---|---|
| Hitung baris | 256,69 | 1,03 | 2,58 |
| Agregasi per event | 264,89 | 13,14 | 14,11 |
| Filter 1 tanggal | 374,09 | 1,47 | 1,57 |

| Jumlah baris | Pandas | PySpark |
|---|---|---|
| 1.000.000 | 1,15 | 1,99 |
| 5.000.000 | 6,61 | 10,38 |
| 10.000.000 | 13,23 | 22,57 |

Catatan: waktu CSV mencakup proses pembersihan data.
