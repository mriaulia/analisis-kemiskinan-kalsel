# Analisis Statistik Kemiskinan, IPM, Pengangguran, dan Ekonomi 13 Kabupaten/Kota Kalimantan Selatan (2010–2026)

Proyek poster analisis statistik data publik — Statistika dan Probabilitas (TIF1501), Prodi Teknik Informatika, FTI Uniska MAB Banjarmasin.

**Kelompok:** *(isi nama kelompok / nama anggota)*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/NAMA-REPO/blob/main/Analisis_Statistik_Kalsel_BagianABC_revisi.ipynb)

## Pertanyaan penelitian
Bagaimana kemiskinan di 13 kabupaten/kota Kalimantan Selatan berubah, di mana kantongnya, dan apakah IPM yang naik berarti kemiskinan turun?

## Data
- 221 pengamatan (13 kab/kota × 17 tahun, 2010–2026)
- Sumber: BPS Provinsi Kalimantan Selatan (https://kalsel.bps.go.id), tabel statistik/query builder dan buku *Provinsi Kalimantan Selatan Dalam Angka* 2016–2026
- Kamus data lengkap: [`kamus_data_panel_kalsel.md`](kamus_data_panel_kalsel.md)

## Isi repositori
| File | Keterangan |
|---|---|
| `Analisis_Statistik_Kalsel_BagianABC_revisi.ipynb` | Notebook: Bagian A (deskriptif), B (inferensial), C (tiga insight) |
| `panel_kalsel_kabkota_2010_2026.csv` | Dataset panel |
| `kamus_data_panel_kalsel.md` | Kamus data dan catatan kualitas data |
| `poster/` | Gambar insight dan draf teks poster |

## Cara menjalankan
1. Klik tombol **Open in Colab** di atas.
2. Unggah `panel_kalsel_kabkota_2010_2026.csv` lewat panel *Files* di Colab (satu folder dengan notebook).
3. Pilih **Runtime → Run all**.

## Tiga insight utama
1. Kemiskinan turun di hampir semua daerah (rata-rata 4,80% pada 2019 menjadi 3,90% pada 2025) dan jauh di bawah angka nasional.
2. Kantong kemiskinan ada di Hulu Sungai (Banua Enam), tetapi selisihnya dengan Banjarbakula menyempit.
3. IPM naik dan kemiskinan turun, tetapi setelah tren waktu dihilangkan, hubungannya belum terbukti (data observasional, bukan sebab-akibat).
