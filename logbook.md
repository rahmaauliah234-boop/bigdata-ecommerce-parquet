# Logbook Proyek Akhir Big Data

## Pekan 9 – Pembentukan Kelompok dan Topik
- Topik: Batch ETL dan Parquet Benchmark (Kategori A)
- Dataset: REES46 eCommerce (Oktober + November 2019)
- Peran: Hamzah (Lead), Nuranita (Transformasi), Rahma (Parquet), Mujahidatus (Benchmarking), Ahmad (Dokumentasi & Video)

## Pekan 10 – Ingestion dan EDA Awal
- Data CSV 14 GB berhasil dibaca: 109.950.743 baris
- Waktu EDA pada CSV: 13 menit (Colab gratis)
- Nilai kosong: category_code 35.413.780 (~32%), brand 15.331.243 (~14%), user_session 12
- event_type: view 104.335.509, cart 3.955.446, purchase 1.659.788
- Catatan: data sangat tidak seimbang, purchase ~1,5%

## Pekan 11–12 – ETL Pipeline dan Benchmarking (Logbook Progress #1)
- Transformasi PySpark: pembersihan data, agregasi per kategori, tiga merek teratas, dan transaksi per jam
- Penyimpanan Parquet:

| Format | Waktu tulis | Ukuran disk | Jumlah file |
|---|---|---|---|
| CSV (asli) | - | 14 GB | 2 |
| Parquet flat | 855 detik | 3,8 GB | 110 |
| Parquet partisi (event_date) | 827 detik | 3,7 GB | 170 (61 folder tanggal) |

- Benchmark CSV vs Parquet dan Pandas vs PySpark (hasil di folder `results/`)

## Pekan 13 – Visualisasi dan Finalisasi (Logbook Progress #2)
- Grafik benchmark dibuat
- README.md diperbarui
- Draft laporan akhir disusun
- Temuan: Parquet jauh lebih cepat dari CSV; partisi tanggal tidak mempercepat filter pada pengujian ini; Pandas lebih cepat dari PySpark sampai 10 juta baris
