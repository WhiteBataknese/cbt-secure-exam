# CBT Secure Exam

Aplikasi ujian berbasis komputer (CBT) dalam satu file HTML, siap dijalankan langsung di browser tanpa server.

## Fitur

- Login peserta dengan nama dan kelas
- Bank soal pilihan ganda dan esai
- Timer ujian, batas kesempatan, dan pengacakan soal
- Mode keamanan (deteksi pindah tab, alarm, dan pengawasan)
- Panel pemilik dengan PIN
- Integrasi Google Form / Google Spreadsheet melalui Google Apps Script (opsional)
- Penyimpanan lokal sebagai fallback (mode simulasi)

## Demo

GitHub Pages: https://whitebataknese.github.io/cbt-secure-exam/

## Cara Pakai

1. Buka tautan demo di atas.
2. Login sebagai peserta, atau masuk ke Panel Pemilik untuk mengatur soal, durasi, dan sumber data.
3. Untuk menghubungkan Google Spreadsheet:
   - Buka Spreadsheet, pilih **Ekstensi > Apps Script**.
   - Tempel template kode yang tersedia di Panel Pemilik.
   - Deploy sebagai **Aplikasi Web** dengan akses **Siapa saja**.
   - Salin URL `/exec` ke kolom konfigurasi di Panel Pemilik.

> Catatan: konfigurasi (URL Apps Script, PIN, dan data lokal) disimpan di `localStorage` browser masing-masing perangkat, bukan di server.
