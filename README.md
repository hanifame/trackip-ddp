# TrackIP: Kalkulator IP dan Simulasi Target IPK

## Deskripsi
TrackIP adalah aplikasi web untuk menghitung IP semester dan proyeksi IPK, serta mensimulasikan IP semester minimal yang dibutuhkan agar target IPK tercapai (skala 4.00). Dibuat dengan Python dan Streamlit untuk Proyek Akhir DDP, STT Terpadu Nurul Fikri.

## Tautan Aplikasi
https://trackip.streamlit.app/

## Fitur
- Tambah, hapus, dan reset daftar mata kuliah (nama, SKS, nilai huruf)
- Hitung IP semester beserta predikatnya
- Proyeksi IPK dari IPK lama, SKS lama, dan mata kuliah semester ini
- Simulasi IP semester minimal untuk mencapai target IPK
- Validasi input (nama kosong, SKS di luar 1-6, nilai huruf tidak valid, data lama tidak konsisten)

## Cara Pakai
1. Buka tautan aplikasi.
2. Isi IPK lama dan SKS lama (isi 0 jika masih semester 1), lalu isi Target IPK.
3. Tambahkan mata kuliah semester ini lewat form: nama, SKS, dan nilai huruf.
4. Lihat IP semester, proyeksi IPK, dan IP minimal untuk target di panel kanan.

## Menjalankan di Komputer Sendiri
```bash
pip install streamlit
streamlit run app.py
```

## Skala Nilai
A = 4.00, A- = 3.75, B+ = 3.50, B = 3.00, B- = 2.75, C+ = 2.50, C = 2.00, C- = 0.00

## Penerapan Konsep DDP
| Konsep | Penerapan |
|--------|-----------|
| Variabel, tipe data, operator | Hitung mutu (SKS x bobot), IP, IPK, dan IP minimal |
| Percabangan | Validasi input, predikat IP, status target tercapai atau tidak |
| Perulangan | hitung_total_sks, rekap mata kuliah di tampilan |
| List dan dictionary | Daftar mata kuliah (list), BOBOT_NILAI (dictionary) |
| Fungsi | validasi_input, hitung_ip_semester, proyeksi_ipk, nilai_minimal_target, dan lainnya |
| Modul | app.py terpisah dari logika.py |
| Class dan objek | Class Matakuliah dengan method ambil_bobot dan ambil_mutu |
| Rekursif | hitung_mutu_Rekursif menjumlahkan mutu seluruh mata kuliah |

## Pembagian Tugas
| Nama | Peran | Kontribusi |
|------|-------|------------|
| Hanif Al Ghifari | Pengembang Antarmuka dan Deploy | app.py, tampilan Streamlit, deploy |
| Fahri Akbar | Analis dan Perancang | Rancangan, fungsi validasi |
| Zulfaa Zauzaa | Pengembang Logika | Class Matakuliah, fungsi perhitungan IP, IPK, dan target |
| Juniatun Tanjung | Penguji dan Dokumentasi | Kasus uji, README, slide, fungsi tentukan_predikat_ip |

## Penggunaan AI
Proyek ini dikerjakan dengan bantuan alat AI sebagai pendukung. Seluruh keluaran AI ditinjau, diuji, dan disesuaikan oleh tim sebelum dipakai, dan tim bertanggung jawab penuh atas hasil akhir proyek.

| Alat AI | Digunakan untuk |
|---------|-----------------|
| Claude | Membantu merancang struktur kode, menjelaskan konsep DDP (class, rekursif, modul), debugging, dan menyusun dokumentasi seperti README |
| Gemini | Brainstorming ide fitur, mencari referensi cara kerja Streamlit, dan memeriksa logika perhitungan IP/IPK |
| Google AI Studio | Bereksperimen dengan prompt dan mencoba contoh kode sebelum diterapkan ke aplikasi |
