# Aplikasi Graph Coloring untuk Penjadwalan Shift Patroli

Proyek tugas besar Matematika Diskrit Lanjut ini memodelkan titik-titik yang berdekatan sebagai graf, lalu menggunakan **graph coloring** untuk membagi titik tersebut ke shift patroli. Dua titik yang terhubung oleh sisi konflik akan mendapat warna/shift berbeda.

Aplikasi menyediakan dashboard web untuk melihat graf, menjalankan algoritma pewarnaan, memeriksa event konflik, dan membandingkan hasil algoritma. Model ini adalah simulasi akademik, bukan sistem operasional atau jaminan keamanan.

## Identitas Kelompok

- **Kelompok:** 4
- **Kelas:** 2B
- **Mata Kuliah:** Matematika Diskrit Lanjut
- **Dosen Pengampu:** Trisna Gelar, S.T., M.Kom.

| No. | Nama | NIM | Peran |
|---|---|---|---|
| 1 | Arya Nata Adidjaya | 251524039 | Engine dan visualisasi graf |
| 2 | Fatur Hanafi | 251524043 | Engine dan visualisasi graf |
| 3 | Gebby Rizki Aditya | 251524047 | Pengumpul berita |
| 4 | Raden Muhammad Zehan Fadillah | 251524061 | Analisis masalah dan formulasi graf |

## Tautan

- **GitHub:** [FaturHaan/KEL-4-TAWURAN-PELAJAR](https://github.com/FaturHaan/KEL-4-TAWURAN-PELAJAR)
- **Video YouTube:** [Tonton video proyek](https://www.youtube.com/watch?v=CwkBoA6fr7I)

## Fitur Aplikasi

- Menampilkan graf skenario dan hasil pembagian shift.
- Menjalankan tiga algoritma: **Greedy Coloring**, **Dynamic Welsh-Powell**, dan **DSATUR**.
- Menampilkan jumlah warna/shift, distribusi simpul, langkah pewarnaan, dan perubahan warna setelah event.
- Menyediakan simulasi event konflik dan benchmark perbandingan algoritma.
- Dashboard menggunakan data skenario YAML di `cases/scenarios/`.

Algoritma pewarnaan merupakan pendekatan heuristik. Jumlah warna yang ditampilkan adalah hasil algoritma yang dipilih, dan tidak selalu merupakan jumlah minimum untuk setiap graf.

## Persiapan

Pastikan Python dan pip sudah terpasang. Dari folder utama repository, jalankan perintah berikut di PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Jika PowerShell menolak aktivasi virtual environment, jalankan perintah berikut pada sesi PowerShell tersebut, lalu ulangi aktivasi:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## Tutorial Menjalankan Aplikasi

1. Pastikan virtual environment sudah aktif dan dependensi sudah terpasang.
2. Jalankan server dashboard:

   ```powershell
   python web_server.py
   ```

3. Buka [http://localhost:8080](http://localhost:8080) di browser.
4. Pilih skenario dan algoritma yang ingin dicoba, lalu jalankan pewarnaan untuk melihat pembagian shift pada graf.
5. Gunakan kontrol langkah pewarnaan untuk meninjau proses algoritma. Tab **Simulasi & Insiden** menampilkan simulasi yang tersedia, sedangkan **Benchmark 3 Algoritma** membandingkan algoritma pada skenario terpilih.
6. Untuk menghentikan server, tekan `Ctrl+C` pada terminal.

Dashboard saat ini memuat dua skenario:

- `case_05_graf_1_persimpangan.yaml` — graf jaringan persimpangan dengan 23 simpul.
- `case_05_graf_2_google_maps.yaml` — graf rute Sukabumi dengan 38 simpul.

Simulasi insiden khusus tersedia untuk Graf 2. Konten simulasi tersebut merupakan rekonstruksi akademik berdasarkan sumber yang dicantumkan di aplikasi.

## Benchmark dari Terminal (Opsional)

Untuk membandingkan ketiga algoritma pada skenario default:

```powershell
python -m scripts.run_benchmark --compare-all
```

Hasil ringkasan disimpan sebagai `output/benchmark_summary.md` dan `output/benchmark_summary.csv`. Untuk menjalankan benchmark pada seluruh file skenario:

```powershell
python -m scripts.run_benchmark --all --compare-all
```

## Cara Kerja Singkat

1. `ScenarioLoader` membaca simpul, sisi, dan event dari YAML.
2. `SpatialGraphModel` membangun graf menggunakan NetworkX.
3. `AlgorithmRegistry` memilih algoritma pewarnaan.
4. Algoritma memberikan warna/shift sehingga simpul yang bertetangga tidak memakai shift yang sama.
5. Dashboard menampilkan hasil dan metrik; event konflik dapat memicu pewarnaan ulang.

Event yang digunakan skenario mencakup konflik pada simpul (`CONFLICT_NODE_TRIGGER`) dan konflik pada sisi (`CONFLICT_EDGE_TRIGGER`). Pada algoritma pewarnaan, sisi diperlakukan sebagai hubungan ketetanggaan: kedua simpul yang dihubungkan harus memiliki warna berbeda.

## Struktur Proyek

```text
algorithms/coloring/   Implementasi Greedy, Welsh-Powell, dan DSATUR
cases/scenarios/       Data skenario graf dalam YAML
config/                Konfigurasi aplikasi
core/                  Model graf, runner, observer, dan visualisasi
scripts/               Runner simulasi dan benchmark
tests/                 Pengujian otomatis
tracer/                Utilitas trace dan analisis
visualizer/            Dashboard web dan aset tampilannya
web_server.py          Server lokal untuk dashboard
```

## Menjalankan Pengujian

Setelah dependensi terpasang, jalankan:

```powershell
python -m pytest
```
