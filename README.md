# Segmentasi Kreator Afiliasi Kategori Pakaian & Dalaman Wanita di TikTok Shop dengan K-Means Clustering

Repositori ini berisi data hasil (sudah dianonimkan) dan skrip analisis untuk artikel:

> Anam, M. Z., Arifin, M. I., Kholil, M., & Kamal, M. R. Segmentasi kreator afiliasi kategori Pakaian & Dalaman Wanita di TikTok Shop menggunakan algoritma K-Means clustering. *JDBIM (Journal of Digital Business and Innovation Management)*.

## Isi repositori

| File | Keterangan |
|---|---|
| `data/hasil_klaster_kreator.csv` | 993 kreator afiliasi kategori Pakaian & Dalaman Wanita setelah pembersihan, beserta label klaster. Nama akun diganti dengan `ID KREATOR` (K0001–K0993). |
| `data/profil_klaster.csv` | Median empat fitur dan jumlah anggota setiap klaster (k = 5). |
| `notebook/segmentasi_kreator_afiliasi.ipynb` | Skrip Google Colab lengkap: pemahaman data, pembersihan, EDA, transformasi log dan standardisasi, pemilihan k, K-Means, validasi (ARI, uji tanpa fitur interaksi, uji data acak), dan PCA. Output sel sudah dihapus. |

## Kolom pada `hasil_klaster_kreator.csv`

| Kolom | Keterangan |
|---|---|
| `LEVEL AKUN` | Level akun kreator yang ditampilkan platform |
| `KATEGORI` | Kategori produk utama kreator |
| `PENONTON` | Jumlah penonton (angka) |
| `KATEGORI PENONTON` | Gender penonton dominan |
| `PERSENTASE PENONTON` | Persentase penonton dominan (teks asli platform) |
| `RENTAN UMUR` | Rentang umur penonton dominan |
| `LENCANA AKUN` | Lencana akun (misalnya Star Creator); kosong jika tidak ada |
| `GMV` | Gross merchandise value (teks asli; `Rp1JT+` berarti disembunyikan kreator) |
| `PRODUK TERJUAL` | Jumlah produk terjual (angka) |
| `RATA RATA TAYANGAN` | Rata-rata tayangan video (angka) |
| `INTERAKSI` | Tingkat interaksi dalam persen |
| `KLUSTER` | Nomor klaster model utama (k = 5, 4 fitur) |
| `NAMA KLUSTER` | Nama klaster yang dipakai di artikel |
| `KLUSTER 3 FITUR` | Nomor klaster pada uji sensitivitas tanpa fitur interaksi (k = 4) |
| `ID KREATOR` | Kode anonim pengganti nama akun |

## Catatan data mentah

Data dikumpulkan melalui web scraping TikTok Shop pada 25 November 2026 (1.028 baris). Data mentah **tidak dipublikasikan** karena memuat nama akun kreator. Notebook membaca data mentah tersebut, sehingga untuk menjalankan ulang dari awal diperlukan file mentah dengan struktur kolom yang sama. Seluruh hasil dari tahap pemodelan dapat diperiksa menggunakan `data/hasil_klaster_kreator.csv`.

## Lingkungan

Python 3 di Google Colab dengan pustaka pandas, NumPy, scikit-learn, dan Matplotlib. K-Means memakai `n_init = 10` dan `random_state = 42`.

Hasil utama yang dapat direproduksi: k = 5, silhouette 0,277, Davies-Bouldin Index 1,087, ARI 0,962–0,998.
