## Pekan 10
- Dataset: REES46 eCommerce (Okt + Nov 2019)
- Jumlah baris: 109.950.743
- Null: category_code 35.413.780 (~32%), brand 15.331.243 (~14%), user_session 12
- event_type: view 104.335.509, cart 3.955.446, purchase 1.659.788
- Waktu eksekusi EDA pada CSV: 13 menit (Colab gratis)
- Catatan: data sangat tidak seimbang, purchase ~1,5%

## Pekan 10
- Pembagian peran: Hamzah (Lead), Nuranita (Transformasi), Rahma (Parquet), Mujahidatus (Benchmark), Ahmad (Dokumentasi & Video)
- EDA selesai pada data CSV 14 GB: 109.950.743 baris, waktu 13 menit
- Null: category_code 35.413.780 (~32%), brand 15.331.243 (~14%), user_session 12
- event_type: view 104.335.509, cart 3.955.446, purchase 1.659.788

Format	Waktu tulis	Ukuran disk	Jumlah file
CSV (asli)	-	14 GB	2
Parquet flat	855 detik (±14 menit)	3,8 GB	110
Parquet partisi (event_date)	827 detik (±14 menit)	3,7 GB	170 (dalam 61 folder tanggal)
