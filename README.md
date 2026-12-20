# Optimasi Pemrosesan Data Transaksi E-Commerce Skala Besar Tanpa Memory Crash Menggunakan PySpark, Partitioning, dan Parquet

Proyek akhir mata kuliah Big Data (Kategori A: Batch ETL & Parquet Benchmark).

## Anggota Kelompok
Hamzah Amirullah 241011042 [Lead Data Engineer ]
Nuranita 241011116 [Transformasi data ]
Rahma Auliah 241011103 [Penyimpanan Parquet ]
Mujahidatus sholeha 241011109 [Benchmarking ]
AHMAD MUAHYAT 221011086 [Dokumentasi & Video ]

## Dataset
eCommerce Behavior Data from Multi-Category Store (REES46), data Oktober + November 2019.
Sumber: https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store

- Ukuran CSV: 14 GB (2019-Oct.csv 5,3 GB, 2019-Nov.csv 8,4 GB)
- Jumlah baris: 109.950.743
- Dataset tidak disertakan di repositori karena ukurannya besar.

## Environment
Google Colab (PySpark 4.2.1)

## Struktur Repositori
- `notebooks/` : notebook analisis (urut: 01_ingestion_eda, 02_etl, 03_benchmark, 04_viz)
- `results/` : hasil benchmark dan grafik
- `logbook.md` : catatan progres mingguan

## Cara Menjalankan
1. Unduh dataset dari Kaggle ke `/content/data` (butuh `kaggle.json`).
2. Jalankan notebook secara berurutan sesuai nomor.
