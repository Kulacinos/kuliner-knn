# Kuliner KNN

Sistem rekomendasi kuliner berbasis lokasi, harga, rating, dan kategori untuk dewasa muda di Jabodetabek dan Bandung.
Aplikasi web yang merekomendasikan tempat makan dari katalog GoFood yang sudah dibersihkan (10.261 restoran, 18 kota, 21 kategori). Mesinnya memakai *content-based nearest-neighbour retrieval*: filter keras (radius, anggaran, rating) lalu peringkat dengan jarak Euclidean berbobot.

**Demo:** [https://kuliner-knn.streamlit.app/](https://kuliner-knn.streamlit.app/)

## Tampilan

<p align="center">
  <img src="docs/images/beranda.png" alt="Beranda: form lokasi dan preferensi" width="720">
</p>
<p align="center"><em>Beranda — form lokasi, preferensi, dan nilai bawaan Kota Depok–Beji.</em></p>

<p align="center">
  <img src="docs/images/hasil.png" alt="Hasil rekomendasi beserta peta Folium" width="720">
</p>
<p align="center"><em>Hasil pencarian — daftar peringkat, rincian skor, dan peta Folium.</em></p>

## Ringkasan

Memilih tempat makan di kawasan perkotaan sering terhambat oleh katalog yang besar, jarak, anggaran, dan preferensi kategori. Kuliner KNN membantu pengguna dewasa muda di Jabodetabek dan Bandung merangking tempat makan yang menaati kendala itu, tanpa membutuhkan riwayat kunjungan atau data kolaboratif.

Lokasi ditentukan lewat kota/kecamatan, koordinat, atau klik peta. Sistem menyaring kandidat, mengurutkan 10 teratas, lalu menampilkan daftar, peta, dan tautan Google Maps.

Proyek ini dikembangkan sebagai Tugas Kelompok 2 mata kuliah Sains Data, Program Studi Informatika, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Udayana.

## Fitur

- Menentukan lokasi lewat kota/kecamatan (sentroid), koordinat, atau klik peta. GPS peramban tidak dipakai (keterbatasan platform Streamlit).
- Mengisi preferensi: radius 1/3/5/10 km, tingkat anggaran 1–4, rating minimum, dan kategori (boleh kosong atau lebih dari satu).
- Menyaring kandidat menurut jarak, harga, dan rating, lalu mengurutkan 10 teratas dengan skor KNN jarak berbobot.
- Menampilkan daftar hasil, peta Folium, rincian komponen skor, dan tautan Google Maps; pesan ramah jika hasil kosong.
- Mencari merchant berdasarkan potongan nama, dengan filter kota dan hasil berhalaman.
- Mengukur waktu respons dan membandingkannya dengan ambang NFR-01 (≤ 2 detik).
- Tab **Evaluasi Pengguna**: penilaian relevansi 0/1/2 dan kuesioner System Usability Scale (SUS), plus tombol unduh CSV.
- Login dan pengelolaan data admin belum tersedia (tab Admin masih placeholder).

## Cara kerja

```mermaid
flowchart LR
  A[CSV bersih<br/>data/processed] -->|pertama kali, jika .db belum ada| B[SQLite<br/>data/kuliner.db]
  B --> C[Katalog di memori]
  A -.->|cadangan| C
  D[Preferensi pengguna] --> E[Filter keras<br/>radius, anggaran, rating]
  C --> E
  E --> F[Skor KNN<br/>jarak berbobot D]
  F --> G[Top-k, peta, rincian skor]
  G --> H[Penilaian 0/1/2 + SUS]
```

1. Katalog dibaca dari SQLite. Jika `data/kuliner.db` belum ada (berkas ini diabaikan Git, jadi tidak ikut terunggah ke Cloud), aplikasi membangunnya sendiri dari `data/processed/gofood_clean.csv`.
2. Pengguna mengisi lokasi dan preferensi, lalu menekan **Cari Rekomendasi**.
3. Sistem memfilter kandidat, menghitung skor, dan menampilkan daftar serta peta.
4. Responden dapat menilai hasil dan mengisi SUS; petugas mengunduh CSV sebelum sesi Cloud berakhir.

Rekomendasi bersifat *content-based nearest-neighbour retrieval*, bukan klasifikasi. Filter keras diterapkan lebih dahulu: jarak Haversine (inklusif) terhadap radius, `price_level` ≤ anggaran, dan rating minimum. Rating 0 pada data mentah berarti **belum dinilai**, bukan rating buruk; merchant belum dinilai hanya ikut jika tidak ada ambang rating, atau jika opsi penyertaan diaktifkan.

Setiap kandidat diubah menjadi vektor 0–1 (0 = ideal), lalu dihitung jarak Euclidean berbobot ke titik ideal (0, 0, 0, 0):

$$
D = \sqrt{w_{\text{lokasi}}(d/R)^2 + w_{\text{kategori}}(1-J)^2 + w_{\text{rating}}\,g^2 + w_{\text{harga}}\bigl((p-1)/3\bigr)^2}
$$

Bobot bawaan (jumlah = 1):

| Komponen | Rumus ringkas | Bobot |
| --- | --- | ---: |
| Lokasi | jarak Haversine / radius | 0,35 |
| Kategori | \(1 - \mathrm{Jaccard}\) | 0,30 |
| Rating | selisih satu arah terhadap rating terbaik (1,0 jika belum dinilai) | 0,20 |
| Harga | \((p-1)/3\) | 0,15 |

Jika pengguna tidak memilih kategori, bobot kategori dinolkan lalu dinormalisasi ulang. Peringkat diurutkan menaik menurut \(D\), lalu jarak, lalu `id` (deterministik).

## Dataset

| | |
| --- | --- |
| Sumber | I. Narsa, *GoFood Merchant on Jabodetabek and Bandung*, [Kaggle](https://www.kaggle.com/datasets/iannarsa/gofood-merchant-on-jabodetabek-and-bandung), Februari 2024 |
| Lisensi sumber | **Unknown** (tidak dicantumkan secara spesifik di halaman Kaggle) |
| Mentah | `data/raw/` — 10.372 baris |
| Bersih | `data/processed/gofood_clean.csv` — 10.261 restoran, 18 kota, 21 kategori |
| Basis data | `data/kuliner.db` (dibangun otomatis, tidak diunggah ke Git) |

Data hanya dipakai untuk keperluan akademik nonkomersial, sumbernya selalu disitasi, dan aplikasi tidak menyediakan unduhan massal katalog.

## Tumpukan teknologi

| Lapisan | Teknologi |
| --- | --- |
| Bahasa | Python 3.10–3.13 (dicoba pada 3.13) |
| Antarmuka | Streamlit, Folium, streamlit-folium |
| Data | pandas, SQLAlchemy 2.0, SQLite |
| Mesin skor | NumPy (jarak Euclidean berbobot) |
| Evaluasi | SciPy (Wilcoxon), Matplotlib |
| Uji | pytest, GitHub Actions (`.github/workflows/tests.yml`) |

Dependensi dipin di [`requirements.txt`](requirements.txt). Paket `scikit-learn` tercantum, tetapi runtime mesin rekomendasi tidak mewajibkannya.

## Struktur proyek

```
kuliner-knn/
  app.py                            antarmuka Streamlit (berkas utama Cloud)
  .streamlit/config.toml            tema hijau, mode headless
  .github/workflows/tests.yml       uji pytest pada push/PR
  data/raw/                         CSV mentah
  data/processed/                   CSV bersih (10.261 baris)
  data/evaluasi/                    skenario, templat, dan berkas contoh (bukan data nyata)
  data/evaluasi/hasil/              jawaban responden (diabaikan Git)
  src/kuliner/                      paket Python (mesin, UI, evaluasi, SUS, DB)
  scripts/load_db.py                membangun data/kuliner.db secara manual
  scripts/demo_rekomendasi.py       contoh kueri Monas / Beji
  scripts/evaluasi_offline.py       evaluasi luring dengan relevansi proksi
  scripts/hitung_relevansi.py       P@10 / NDCG@10 dari penilaian manusia
  scripts/hitung_sus.py             ringkasan skor SUS
  scripts/uji_black_box.py          tabel uji kotak hitam
  scripts/buat_lembar_penilaian.py
  notebooks/TK2_Evaluasi_Offline.ipynb
  reports/                          luaran evaluasi luring, pengguna, dan uji kotak hitam
  docs/images/                      tangkapan antarmuka untuk README
  docs/evaluasi_pengguna.md         panduan responden dan petugas
  docs/black_box_testing.md         tabel kasus uji kotak hitam
  docs/deployment.md                langkah deploy dan pemecahan masalah
  tests/                            uji pytest
  requirements.txt                  dependensi pin
```

Kategori disimpan dua cara: kolom teks `kategori` pada tabel `restoran` (dipisah `|`) dan tabel normalisasi `kategori` + `restoran_kategori`.

## Instalasi dan menjalankan secara lokal

Python 3.10–3.13 (dicoba pada 3.13). Jalankan perintah di folder repositori ini.

Membuat lingkungan virtual:

```bash
python -m venv .venv
```

**Windows (Command Prompt)**, termasuk jika Python berasal dari Laragon (pastikan `python` dikenali, atau panggil jalur lengkap seperti `C:\laragon\bin\python\python-3.13\python.exe`):

```bat
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python scripts\load_db.py
python -m pytest
streamlit run app.py
```

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python scripts\load_db.py
python -m pytest
streamlit run app.py
```

Jika eksekusi skrip dinonaktifkan di PowerShell, jalankan dulu:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

**Linux / macOS:**

```bash
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python scripts/load_db.py
python -m pytest
streamlit run app.py
```

Setelah `streamlit run app.py`, buka alamat yang tampil di terminal (biasanya <http://localhost:8501>). Form bawaan: Kota Depok–Beji, radius 5 km, anggaran tingkat 2, rating ≥ 4,5, kategori Bakmie. Tekan **Cari Rekomendasi**. Kueri ini menempatkan Bakmi Roxy, Depok, di peringkat pertama.

`scripts/load_db.py` bersifat idempotent. Di Cloud (dan juga secara lokal jika `.db` hilang), langkah ini tidak wajib: aplikasi akan membangun basis data sendiri pada start pertama.

Demo mesin tanpa antarmuka:

```bat
python scripts\demo_rekomendasi.py
python scripts\demo_rekomendasi.py --contoh beji
```

```python
from kuliner.recommender import rekomendasi

hasil = rekomendasi(
    lat=-6.1754,
    lon=106.8272,
    radius_km=5,
    budget_maks=2,
    rating_min=4.5,
    kategori_pilihan=["Bakmie"],
    k=10,
)
print(hasil[["peringkat", "nama", "jarak_km", "skor"]])
```

## Pengujian

Dari akar repositori, setelah dependensi terpasang:

```bash
python -m pytest
```

Saat ini ada **118 uji** yang mencakup pra-pemrosesan, SQLite, mesin rekomendasi, pembantu UI, AppTest Streamlit, metrik evaluasi, SUS, penilaian, uji kotak hitam, dan bangun basis data otomatis. Alur CI yang sama dijalankan GitHub Actions pada setiap push dan *pull request* (lihat [`.github/workflows/tests.yml`](.github/workflows/tests.yml)).

Uji kotak hitam: 11 kasus otomatis lulus; BB-01 (GPS peramban) dilewati; BB-11–14 (admin) ditunda. Rincian ada di [`docs/black_box_testing.md`](docs/black_box_testing.md). Menjalankan ulang tabel status:

```bash
python scripts/uji_black_box.py
```

## Evaluasi

### Evaluasi luring

Evaluasi luring memakai 40 kueri di 18 kota (`data/evaluasi/skenario.csv`) dan **relevansi proksi**, bukan penilaian manusia. Aturan proksi tidak memakai harga, sehingga cenderung menguntungkan peringkat yang menekankan kategori. Angka di bawah ini tidak boleh diklaim sebagai mutu akhir sistem.

| Metode | P@10 | NDCG@10 | Cakupan | Diversitas | Jarak rata-rata |
| --- | ---: | ---: | ---: | ---: | ---: |
| S1 jarak saja | 0,1950 | 0,3458 | 3,53% | 0,848 | 0,71 km |
| S2 jarak + kategori | 0,8075 | 0,9037 | 3,70% | 0,515 | 1,80 km |
| S3 jarak + kategori + rating | 0,7975 | 0,9167 | 3,70% | 0,523 | 1,79 km |
| S4 skor penuh (usulan) | 0,7850 | 0,9106 | 3,68% | 0,530 | 1,80 km |
| Baseline rating saja | 0,2175 | 0,4233 | 2,94% | 0,809 | 2,23 km |

S4 unggul secara signifikan terhadap S1 dan baseline rating (uji Wilcoxon signed-rank, α = 0,05). S2 dan S3 sedikit lebih tinggi pada metrik proksi; hal ini selaras dengan sifat proksi yang mengabaikan harga, bukan bukti bahwa komponen harga merugikan pengguna. Waktu respons kueri contoh memenuhi ambang ≤ 2 detik (sekitar 0,01 s pada kueri Beji).

Menjalankan ulang dan meninjau keluaran:

```bash
python scripts/evaluasi_offline.py
```

Notebook [`notebooks/TK2_Evaluasi_Offline.ipynb`](notebooks/TK2_Evaluasi_Offline.ipynb) memuat hasil yang sama. Grafik dan tabel lengkap ada di `reports/evaluasi_offline/`.

## Deployment

Aplikasi sudah berjalan di [https://kuliner-knn.streamlit.app/](https://kuliner-knn.streamlit.app/). Penerapan memakai Streamlit Community Cloud dari repositori [Kulacinos/kuliner-knn](https://github.com/Kulacinos/kuliner-knn), berkas utama `app.py`, cabang `main`.

Jika perlu men-deploy ulang, pilih **Python 3.13** pada *Advanced settings* (Cloud tidak memakai `runtime.txt`; bawaan platform saat ini 3.12). Jangan unggah `data/kuliner.db` atau jawaban di `data/evaluasi/hasil/`. Start pertama membangun basis data dari CSV. Langkah lengkap dan pemecahan masalah: [`docs/deployment.md`](docs/deployment.md).

## Keterbatasan dan pengembangan lanjutan

- GPS peramban tidak dipakai; lokasi dipilih lewat kota/kecamatan, koordinat, atau klik peta.
- Fitur login dan pengelolaan data admin belum diimplementasikan.
- Penyimpanan Streamlit Community Cloud bersifat sementara: jawaban evaluasi harus diunduh sebagai CSV, atau akan hilang saat instans diganti.
- Metrik Precision@10 dan NDCG@10 luring memakai relevansi proksi yang mengabaikan harga; evaluasi manusia masih perlu dikumpulkan sebelum bobot bawaan ditinjau ulang.
- Lisensi kode belum ditetapkan; lisensi dataset sumber tercatat Unknown.

Pekerjaan yang masuk akal selanjutnya: menyelesaikan pengumpulan P@10/NDCG@10 manusia dan SUS, membandingkannya dengan metrik proksi, mengimplementasikan modul admin, dan menambahkan cadangan jawaban evaluasi di lingkungan Cloud.

## Tim

| Nama | NIM | Peran |
| --- | --- | --- |
| Kadek Ezra Mahanaim | 2408561052 | Ketua kelompok |
| Ketut Indhira Ayu Maheswari | 2408561010 | Anggota |
| Ida Ayu Prami Suari | 2408561040 | Anggota |
| I Kadek Dillon Satria Prabawa | 2408561141 | Anggota |
