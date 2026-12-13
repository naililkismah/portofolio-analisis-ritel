# Analisis Perilaku Pelanggan & Performa Penjualan Ritel (RFM & Sales Dashboard)

Proyek analisis data ritel end-to-end menggunakan dataset transaksi **Online Retail II** untuk memetakan tren pendapatan, mengidentifikasi produk serta pasar paling menguntungkan, dan mengelompokkan pelanggan berdasarkan tingkat loyalitas menggunakan metode **RFM (Recency, Frequency, Monetary)**.

🔗 **[Lihat Dashboard Interaktif (Looker Studio)](https://datastudio.google.com/reporting/4402c9e2-f1a7-41a3-a48b-d2fe56818e75)**

![Preview Dashboard](https://datastudio.google.com/reporting/4402c9e2-f1a7-41a3-a48b-d2fe56818e75)

---

## 1. Latar Belakang & Tujuan Bisnis
Perusahaan ritel daring yang menjual produk hadiah dan suvenir (*all-occasion giftware*) ingin mengevaluasi performa penjualan serta memahami pola belanja pelanggan guna menyusun strategi retensi dan promosi yang lebih tepat sasaran.

Pertanyaan bisnis utama yang dijawab dalam proyek ini:
1. Bagaimana tren pertumbuhan pendapatan bulanan serta kapan puncak waktu transaksi terjadi?
2. Negara dan produk mana yang memberikan kontribusi pendapatan terbesar?
3. Bagaimana pembagian segmen pelanggan berdasarkan kebaruan (*Recency*), frekuensi (*Frequency*), dan nilai belanja (*Monetary*), serta strategi apa yang tepat untuk setiap segmen?

---

## 2. Tools & Struktur Proyek
* **Pengolahan & Pembersihan Data:** Python (`pandas`, `numpy`) di Google Colab / Jupyter Notebook
* **Visualisasi & Dashboarding:** Google Looker Studio

```text
portofolio-analisis-ritel/
├── data_raw/               # Dataset mentah asli (tidak dimodifikasi)
├── data_clean/             # Dataset bersih (online_retail_clean.csv & rfm_customers.csv)
├── scripts/                # Notebook Python untuk data profiling, cleaning, dan perhitungan RFM
├── dashboard/              # Tangkapan layar tampilan akhir dashboard
└── README.md               # Dokumentasi lengkap proyek & temuan bisnis
