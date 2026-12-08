# TrackIP: Kalkulator IP dan Simulasi Target IPK

Aplikasi web sederhana untuk mahasiswa yang ingin menghitung IP semester, memproyeksikan IPK, dan mengetahui nilai minimal yang dibutuhkan agar target IPK tercapai. Dibuat dengan Python dan Streamlit sebagai Tugas Proyek Akhir mata kuliah Dasar-Dasar Pemrograman (KMIE11002TI), STT Terpadu Nurul Fikri.

**Tautan aplikasi:** https://trackip.streamlit.app/

## Masalah yang diselesaikan

Mahasiswa sering menghitung IP dan IPK secara manual, dan tidak tahu berapa IP semester minimal yang harus dicapai agar target IPK terpenuhi. TrackIP menghitungnya otomatis pada skala 4.00.

## Fitur

1. **Input mata kuliah:** nama, SKS (1-6), dan nilai huruf.
2. **IP semester dan predikat:** dihitung dari total mutu dibagi total SKS.
3. **Proyeksi IPK:** menggabungkan IPK dan SKS lama dengan semester berjalan.
4. **Simulasi target IPK:** menghitung IP semester minimal yang dibutuhkan, beserta status (tercapai, sudah aman, atau tidak tercapai semester ini).
5. **Validasi input dan rekap tabel:** input kosong, SKS tidak valid, atau data lama yang tidak masuk akal ditolak dengan pesan; mata kuliah bisa dihapus atau direset.

## Cara pakai

1. Buka tautan aplikasi di atas.
2. Isi **IPK lama**, **SKS lama**, dan **Target IPK**. Isi 0 untuk IPK dan SKS lama jika kamu masih semester 1.
3. Tambahkan mata kuliah semester ini lewat form (nama, SKS, nilai huruf), lalu klik **Tambah**.
4. Lihat **IP Semester**, **Proyeksi IPK**, dan **IP Semester Minimal** untuk target di panel kanan.
5. Gunakan tombol **Hapus** atau **Reset** untuk memperbaiki daftar mata kuliah.

### Rumus

- Mutu = SKS x bobot nilai
- IP semester = total mutu / total SKS
- Proyeksi IPK = (IPK lama x SKS lama + mutu baru) / (SKS lama + SKS baru)
- IP minimal = (target x (SKS lama + SKS baru) - IPK lama x SKS lama) / SKS baru

## Menjalankan di komputer sendiri

```bash
git clone https://github.com/hanifame/trackip-ddp.git
cd trackip-ddp
pip install -r requirements.txt
streamlit run app.py
```

## Struktur repositori

```
trackip-ddp/
├── app.py            # antarmuka Streamlit
├── logika.py         # class dan fungsi perhitungan
├── requirements.txt  # streamlit
└── README.md         # deskripsi, tautan aplikasi, cara pakai, pembagian tugas
```

## Penerapan konsep DDP

| Konsep | Penerapan |
|---|---|
| Variabel, tipe data, operator | Perhitungan mutu, IP, dan IPK dari input angka |
| Percabangan | Validasi input, predikat IP, status target IPK |
| Perulangan | Menjumlahkan SKS dan menampilkan rekap mata kuliah |
| List dan dictionary | `DAFTAR_MK` (list mata kuliah), `BOBOT_NILAI` (dictionary nilai huruf ke bobot) |
| Fungsi | `hitung_ip_semester()`, `proyeksi_ipk()`, `nilai_minimal_target()`, dan lainnya di `logika.py` |
| Modul | `app.py` (tampilan) terpisah dari `logika.py` (logika) |
| Class dan objek | `Matakuliah` dengan atribut `nama`, `sks`, `nilai_huruf` dan method `ambil_bobot()`, `ambil_mutu()` |
| Rekursif | `hitung_mutu_rekursif()` menjumlahkan mutu seluruh mata kuliah |

## Pembagian tugas

| Anggota | Peran | Kontribusi |
|---|---|---|
| Hanif | Pengembang Antarmuka dan Deploy | `app.py`, repositori GitHub, deploy Streamlit Community Cloud |
| Fahri | Analis dan Perancang | Rancangan fitur, `validasi_input()`, `validasi_data_lama()` |
| Zulfaa | Pengembang Logika | Class `Matakuliah`, fungsi hitung IP, IPK, dan target |
| Juniatun | Penguji dan Dokumentasi | Kasus uji, README, slide presentasi, `tentukan_predikat_ip()` |

## Penggunaan AI

Asisten AI dipakai untuk memahami konsep, mencari penyebab error, dan membantu menyusun dokumentasi (README). Seluruh kode sudah dipahami dan insyaallah dapat dijelaskan oleh anggota kelompok.

## Referensi

- Streamlit Docs: Deploy your app
- Streamlit Docs: Welcome to Streamlit Community Cloud
- RPS Dasar-Dasar Pemrograman KMIE11002TI, STT Terpadu Nurul Fikri, 2026-1