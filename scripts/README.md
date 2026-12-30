# Skrip Data

Skrip untuk mengunduh atau membuat ulang data yang dipakai notebook. Data siap pakai ada di
`../data/`; skrip ini berguna bila ingin memperbarui atau memperluas data.

## Peta skrip

| Skrip | Fungsi | Sumber | Butuh akun? |
|---|---|---|---|
| `download_era5.py` | ERA5/ERA5-Land per stasiun dan tahun | Copernicus CDS | Ya, CDS gratis (`~/.cdsapirc`) |
| `download_ghcn.py` | Observasi harian GHCN-Daily | NOAA NCEI | Tidak |
| `download_chirps.py` | Deret hujan harian CHIRPS | CHC UCSB | Tidak |
| `download_indices.py` | Indeks ONI, MEI.v2, RMM | NOAA CPC/PSL, BoM | Tidak |
| `download_ioc.py` | Observasi pasang surut IOC | UNESCO/IOC | Tidak |
| `make_tide_harmonic.py` | Derivasi harmonik 1 tahun dari data IOC | Observasi IOC | Tidak |
| `generate_sample.py` | Membuat data sintetik pasang surut | - | Tidak |

## Contoh

```bash
pip install -r requirements-data.txt

# ERA5-Land harian ke data/bab-09-curah-hujan/era5/
python scripts/download_era5.py --stations jakarta --years 2018-2025 --land --process

# GHCN-Daily dan indeks iklim ke data/bab-09-curah-hujan/raw/
python scripts/download_ghcn.py --outdir data/bab-09-curah-hujan/raw
python scripts/download_indices.py --outdir data/bab-09-curah-hujan/raw

# IOC Cilacap dan derivasi harmonik ke data/bab-08-pasang-surut/raw/
python scripts/download_ioc.py --source ioc --code cili --days 30 \
    --output data/bab-08-pasang-surut/raw/cili_30d.csv
python scripts/make_tide_harmonic.py \
    --input data/bab-08-pasang-surut/raw/cili_30d.csv \
    --output data/bab-08-pasang-surut/raw/cili_1y_hourly_real.csv \
    --days 366 --lat -7.75
```

Data IOC dan turunannya berlisensi CC BY-NC 4.0 (non-komersial). Jangan memakai data tersebut
untuk produk atau jasa komersial.
