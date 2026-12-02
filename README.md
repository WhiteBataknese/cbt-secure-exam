# CBT Secure Exam

Aplikasi ujian berbasis komputer (CBT) dalam satu file HTML, siap dijalankan langsung di browser tanpa server.

## Fitur

- Login peserta dengan nama dan pilihan kelas **VII** atau **VIII**
- Bank soal PJOK per kelas: **40 pilihan ganda + 5 uraian**
- Penilaian otomatis pilihan ganda: **2 poin per jawaban benar** (maks. 80)
- Koreksi uraian oleh guru/pemilik: **0–4 poin per soal** (maks. 20)
- Nilai akhir otomatis: **PG + Uraian = maks. 100**
- Timer ujian bawaan **120 menit** (dapat diubah di Panel Pemilik)
- Mode keamanan (deteksi pindah tab, alarm, dan pengawasan)
- Panel pemilik dengan PIN untuk koreksi nilai dan unduh CSV
- Integrasi Google Form / Google Spreadsheet melalui Google Apps Script (opsional)
- Penyimpanan lokal sebagai fallback (mode simulasi)

## Demo

GitHub Pages: https://whitebataknese.github.io/cbt-secure-exam/

## Cara Pakai

1. Buka tautan demo di atas.
2. Login sebagai peserta, atau masuk ke Panel Pemilik untuk mengatur durasi, sumber soal, dan mengoreksi nilai uraian.
3. Setelah peserta mengirim ujian, buka **Panel Pemilik → Data Spreadsheet → Koreksi**, lalu isi skor 0–4 untuk setiap soal uraian.
4. Nilai akhir akan dihitung otomatis dan dapat diunduh melalui tombol **Unduh CSV**.

## Integrasi Google Spreadsheet (Opsional)

1. Buka Spreadsheet, pilih **Ekstensi > Apps Script**.
2. Tempel template kode yang tersedia di Panel Pemilik.
3. Deploy sebagai **Aplikasi Web** dengan akses **Siapa saja**.
4. Salin URL `/exec` ke kolom konfigurasi di Panel Pemilik.

> Catatan: konfigurasi (URL Apps Script, PIN, dan data lokal) disimpan di `localStorage` browser masing-masing perangkat, bukan di server.
