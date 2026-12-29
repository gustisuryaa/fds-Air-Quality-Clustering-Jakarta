# Segmentasi Kualitas Udara DKI Jakarta

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gustisuryaa/fds-Air-Quality-Clustering-Jakarta/blob/main/fds_Air_Quality_Clustering_Jakarta.ipynb)

Tugas Proyek **Segmentasi Data dengan Clustering (Unsupervised Learning)**, mata kuliah Fundamental Data Science, Universitas Islam Indonesia.

## Deskripsi

Membangun dan membandingkan dua model clustering (K-Means dan Hierarchical Clustering) untuk mengelompokkan pola kualitas udara harian di DKI Jakarta berdasarkan konsentrasi polutan tanpa menggunakan label kategori ISPU.

## Dataset

| Komponen | Keterangan |
|---|---|
| Nama | Air Quality Index in Jakarta (`ispu_dki_all.csv`) |
| Sumber | [Kaggle](https://www.kaggle.com/datasets/senadu34/air-quality-index-in-jakarta-2010-2021), data asli dari Satu Data Jakarta |
| Cakupan | Harian, Januari 2010 sampai Februari 2025, 5 stasiun pemantau |
| Jumlah baris | 5.538 (data mentah) |
| Fitur clustering | `pm10`, `so2`, `co`, `o3`, `no2` |
| Evaluasi | Silhouette Score dan Davies–Bouldin Index |

## Anggota Kelompok

| No | Nama | NIM | Peran |
|---|---|---|---|
| 1 | Gusti Surya Aditama | 25523053 | Ketua |
| 2 | Muhammad Lutfi Syarif | 25523021 | Anggota |
| 3 | Wahyu Nurgholib Razak | 25523057 | Anggota |
| 4 | Muahammad Ziaul Haq | 25523065 | Anggota |

## Proyek Sebelumnya

[Proyek 1: Klasifikasi Kategori Kualitas Udara (ISPU) DKI Jakarta](https://github.com/gustisuryaa/fds-Air-Quality-Index-Jakarta)
