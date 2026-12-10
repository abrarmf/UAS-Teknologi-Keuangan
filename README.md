# Dashboard Prediksi Arah Harga Kripto dalam Rupiah (BTC/IDR)

Proyek Ujian Akhir Semester — **Abrar Mohammad Fathur (NIM 12010223140022)**
Program Studi Bisnis Digital, Fakultas Ekonomika dan Bisnis, Universitas Diponegoro

Dashboard interaktif berbasis **Gradio** untuk memprediksi apakah harga **Bitcoin dalam Rupiah (BTC/IDR)** akan **naik atau turun besok**. Prediksi dibuat dengan tiga metode klasifikasi: **Logistic Regression**, **K-Nearest Neighbors (KNN)**, dan **Random Forest**. Data harga harian diambil langsung dari API publik **Indodax**.

- **Jalankan di Google Colab (demo):** https://colab.research.google.com/drive/1OqgBosZkqkyJfrpAygtyB8XQhryzmKvk?usp=sharing
- **Laporan lengkap:** [`laporan/Laporan_UAS_Lab_Fintech_Abrar_Mohammad_Fathur.pdf`](laporan/Laporan_UAS_Lab_Fintech_Abrar_Mohammad_Fathur.pdf)

![Tampilan dashboard](gambar/01_prediksi_besok.png)

## Isi repositori

| Berkas / folder | Keterangan |
|---|---|
| `dashboard_prediksi_kripto_idr.ipynb` | Notebook utama: unduh data, rekayasa fitur, pelatihan model, dashboard Gradio |
| `btcidr_harian.csv` | Snapshot data harian BTC/IDR dari Indodax, 1 Jan 2018 – 10 Des 2026 (3.266 baris), diambil 10 Desember 2026 |
| `contoh_data_harga.csv` | 120 hari terakhir, contoh file untuk tab *Prediksi dari CSV* |
| `requirements.txt` | Daftar library untuk menjalankan secara lokal |
| `gambar/` | Screenshot tiap tab dashboard dan diagram arsitektur |
| `laporan/` | Laporan UAS (PDF dan DOCX) |

## Cara menjalankan

**Google Colab (disarankan)**
1. Buka tautan Colab di atas, atau unggah `dashboard_prediksi_kripto_idr.ipynb` ke Colab.
2. Opsional: unggah `btcidr_harian.csv` ke panel *Files* agar hasilnya sama persis dengan laporan. Tanpa file ini, data terbaru diambil otomatis dari Indodax (cadangan: Yahoo Finance).
3. Pilih **Runtime → Run all**. Dashboard muncul di bawah sel terakhir beserta tautan publik `*.gradio.live` (berlaku ±72 jam).

**Komputer lokal**
```bash
pip install -r requirements.txt jupyter
jupyter notebook dashboard_prediksi_kripto_idr.ipynb
```

## Data dan metode

- **Sumber data:** API publik Indodax, endpoint OHLC History `https://indodax.com/tradingview/history_v2?symbol=BTCIDR&tf=1D&from=<unix>&to=<unix>` ([dokumentasi resmi](https://github.com/btcid/indodax-official-api-docs/blob/master/Public-RestAPI.md#ohlc-history)). Endpoint ini wajib diberi parameter; tanpa parameter, halaman tidak menampilkan data.
- **Fitur (9 indikator teknikal):** return 1/3/7 hari, jarak dari rata-rata 7 dan 30 hari, volatilitas 7 hari, RSI 14 hari, rentang harga harian, rasio volume.
- **Target:** `NAIK_BESOK` = 1 jika harga penutupan besok lebih tinggi dari hari ini.
- **Pembagian data kronologis (tanpa diacak):** 2.588 hari latih (30 Jan 2018 – 1 Mar 2025) dan 647 hari uji (2 Mar 2025 – 8 Des 2026). Nilai k KNN dipilih dengan `TimeSeriesSplit`.

## Hasil pada data uji

| Model | Akurasi | Recall | ROC-AUC | Simulasi strategi* |
|---|---|---|---|---|
| Baseline "selalu naik" | 49,46% | – | 0,500 | −40,3% (beli & tahan) |
| Logistic Regression | 51,62% | 70,00% | 0,514 | −4,5% |
| KNN (k = 97) | 51,62% | 60,00% | 0,527 | +4,5% |
| Random Forest | 51,62% | 62,19% | 0,528 | −17,9% |

\* Modal hanya diinvestasikan pada hari yang diprediksi naik; belum termasuk biaya transaksi.

Ketiga model hanya sedikit lebih baik dari tebakan acak, dan selisihnya tidak signifikan secara statistik (uji binomial, p ≈ 0,43). Hasil ini sejalan dengan hipotesis pasar efisien: arah harga kripto besok sulit ditebak dari pergerakan harga masa lalu.

## Tampilan dashboard

| Coba Skenario | Prediksi dari CSV |
|---|---|
| ![](gambar/02_coba_skenario.png) | ![](gambar/03_prediksi_csv.png) |
| **Eksplorasi Data** | **Kinerja Model** |
| ![](gambar/04_eksplorasi_data.png) | ![](gambar/05_kinerja_model.png) |

![Arsitektur sistem](gambar/arsitektur_sistem.png)

> ⚠️ Proyek ini dibuat untuk keperluan akademik dan **bukan saran investasi**.
