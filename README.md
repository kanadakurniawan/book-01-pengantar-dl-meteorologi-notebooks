# Notebook dan Data — *Pengantar Deep Learning untuk Meteorologi*

Repositori ini berisi notebook Google Colab, data pendukung, dan skrip unduh untuk buku berbayar
*Pengantar Deep Learning untuk Meteorologi* karya Kanada Kurniawan dan Dedy Suryadi
(CV Bravo Press Indonesia).

Naskah lengkap buku tidak dipublikasikan di repositori ini. Repositori ini hanya memuat
bagian praktik: 10 notebook bab, data yang dipakai notebook, dan skrip untuk mengunduh ulang
data mentah.

Repositori ini diperbarui otomatis dari repositori kerja buku melalui GitHub Actions.

## Notebook

| Bab | Notebook | Buka di Colab |
|---|---|---|
| 1 | `notebooks/ch-01-00_fondasi_tensorflow.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-01-00_fondasi_tensorflow.ipynb) |
| 2 | `notebooks/ch-02-01_regresi_pasang_surut.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-02-01_regresi_pasang_surut.ipynb) |
| 3 | `notebooks/ch-03-02_klasifikasi_hujan.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-03-02_klasifikasi_hujan.ipynb) |
| 4 | `notebooks/ch-04-03_optimasi_callbacks.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-04-03_optimasi_callbacks.ipynb) |
| 5 | `notebooks/ch-05-04_metrik_walkforward.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-05-04_metrik_walkforward.ipynb) |
| 6 | `notebooks/ch-06-05_persiapan_data.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-06-05_persiapan_data.ipynb) |
| 7 | `notebooks/ch-07-06_lstm_gru.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-07-06_lstm_gru.ipynb) |
| 8 | `notebooks/ch-08-07_studi_kasus_pasang_surut.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-08-07_studi_kasus_pasang_surut.ipynb) |
| 9 | `notebooks/ch-09-08_studi_kasus_curah_hujan_terbuka.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-09-08_studi_kasus_curah_hujan_terbuka.ipynb) |
| 10 | `notebooks/ch-10-09_operasional_arah_riset.ipynb` | [Open in Colab](https://colab.research.google.com/github/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks/blob/main/notebooks/ch-10-09_operasional_arah_riset.ipynb) |

Semua notebook memakai sel setup yang sama. Jika dibuka lewat Google Colab tanpa clone repo,
sel setup akan meng-clone repositori ini secara otomatis.

## Menjalankan secara lokal

```bash
git clone https://github.com/kanadakurniawan/book-01-pengantar-dl-meteorologi-notebooks.git
cd book-01-pengantar-dl-meteorologi-notebooks
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt
jupyter lab notebooks/
```

## Struktur repositori

```text
notebooks/         10 notebook bab + runner Colab
data/              data yang dipakai notebook
scripts/           skrip unduh data dan pembuat data sampel
requirements.txt   dependensi notebook
LICENSE            ketentuan penggunaan kode dan notebook
NOTICE             atribusi dan lisensi data pihak ketiga
```

Data dibagi menurut bab:

- `data/bab-08-pasang-surut/`: observasi IOC Cilacap, turunan harmonik, PSMSL, dan sampel sintetik.
- `data/bab-09-curah-hujan/`: ERA5/ERA5-Land, GHCN-Daily, CHIRPS harian, dan indeks ONI/MEI/RMM.

Arsip mentah CHIRPS (`chirps_raw`) tidak disimpan di repositori ini. Gunakan skrip unduh di
`scripts/` bila membutuhkannya.

## Lisensi dan atribusi

- Kode dan notebook: hak cipta dilindungi. Baca `LICENSE`.
- Data pihak ketiga: mengikuti lisensi masing-masing penyedia. Baca `NOTICE` dan `data/README.md`.
- Data turunan IOC Cilacap berlisensi CC BY-NC 4.0 dan tidak boleh dipakai untuk produk atau jasa komersial.

## Buku

*Pengantar Deep Learning untuk Meteorologi: Dari Praktisi untuk Praktisi di Indonesia*
diterbitkan oleh CV Bravo Press Indonesia. Naskah lengkap tersedia dalam edisi berbayar.
