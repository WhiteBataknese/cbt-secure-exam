# CBT Secure Exam

Aplikasi ujian berbasis komputer (CBT) dalam satu file HTML, siap dijalankan langsung di browser tanpa server aplikasi sendiri.

## Fitur

- Login peserta dengan nama dan pilihan kelas **VII** atau **VIII**
- Bank soal PJOK per kelas: **40 pilihan ganda + 5 uraian**
- Penilaian otomatis pilihan ganda: **2 poin per jawaban benar** (maks. 80)
- Koreksi uraian oleh guru/pemilik: **0–4 poin per soal** (maks. 20)
- Nilai akhir otomatis: **PG + Uraian = maks. 100**
- Timer ujian bawaan **120 menit** (dapat diubah di Panel Pemilik)
- Mode keamanan (deteksi pindah tab, alarm, dan pengawasan)
- Panel pemilik dengan PIN untuk koreksi nilai dan unduh CSV
- **Penyimpanan hasil ujian online langsung ke Google Spreadsheet** melalui Google Apps Script
- Tautan ujian siswa otomatis membawa alamat penyimpanan, sehingga tidak perlu mengatur URL di setiap HP

## Demo

GitHub Pages: https://whitebataknese.github.io/cbt-secure-exam/

## Cara Pakai

1. Buka tautan aplikasi di atas.
2. Login sebagai peserta, atau masuk ke Panel Pemilik untuk mengatur durasi dan menyiapkan koneksi Spreadsheet.
3. Setelah peserta mengirim ujian, buka **Panel Pemilik → Data Spreadsheet → Muat Ulang**, lalu klik **Koreksi** untuk mengisi skor 0–4 setiap soal uraian.
4. Nilai akhir dihitung otomatis, dikirim ke Spreadsheet, dan dapat diunduh melalui tombol **Unduh CSV**.

## Integrasi Google Spreadsheet

Hasil ujian **wajib** tersimpan online. Aplikasi tidak memakai penyimpanan lokal sebagai sumber data hasil.

### 1. Siapkan Spreadsheet dan Apps Script

1. Buat atau buka Google Spreadsheet.
2. Pilih **Ekstensi → Apps Script**.
3. Hapus isi `Code.gs`, lalu tempel kode dari **Panel Pemilik → Pengaturan → Skrip Google Apps Script** (tombol **Salin Kode**).
4. Simpan proyek Apps Script.

### 2. Deploy sebagai Web App

1. Klik **Terapkan (Deploy) → Aplikasi Web**.
2. Isi:
   - **Jalankan sebagai:** *Saya (Me)*
   - **Siapa yang memiliki akses:** *Siapa saja (Anyone)*
3. Klik **Terapkan**, lalu salin URL yang berakhiran **`/exec`**.

> Setiap kali kode Apps Script diubah, lakukan **Deploy → Kelola deployment → Edit → Versi baru** agar perubahan aktif.

### 3. Hubungkan Aplikasi

1. Buka **Panel Pemilik** (PIN awal: `202699`).
2. Tempel URL `/exec` ke kolom **URL Web App Google Apps Script**, lalu klik **Simpan Pengaturan**.
3. Klik **Tes Koneksi Spreadsheet** untuk memastikan koneksi berhasil.
4. **Disarankan:** isi `OWNER_KEY` di bagian atas kode Apps Script dengan kunci rahasia, deploy ulang, lalu masukkan kunci yang sama di kolom **Kunci Pemilik Spreadsheet**. Kunci ini melindungi data hasil dan koreksi nilai dari siswa yang mengetahui URL Web App. Jika `OWNER_KEY` kosong, data hasil dapat dibaca oleh siapa pun yang memiliki URL tersebut.
5. Klik **Salin Tautan** pada bagian **Tautan Ujian untuk Siswa**, lalu bagikan tautan tersebut ke seluruh siswa.

Tautan siswa berbentuk:

```text
https://whitebataknese.github.io/cbt-secure-exam/?gas=https%3A%2F%2Fscript.google.com%2Fmacros%2Fs%2F...%2Fexec&dur=120&ch=2
```

Parameter `dur` adalah durasi ujian dalam menit dan `ch` adalah batas kesempatan keamanan. Saat tautan dibuka, aplikasi menyimpan pengaturan tersebut di perangkat siswa lalu menghapus parameter tautan dari address bar. Semua jawaban siswa akan masuk ke sheet **Hasil** yang dibuat otomatis.

### 4. Format Sheet Hasil

Sheet **Hasil** dibuat otomatis dengan kolom:

`ID, Waktu, Nama, Kelas, Kelas Kode, Skor PG, PG Maks, PG Benar, PG Salah, PG Kosong, Jawaban PG (JSON), Skor Uraian, Uraian Maks, Nilai Akhir, Status Koreksi, Skor Per Uraian (JSON), Uraian Terjawab, Total Uraian, Jawaban Uraian (JSON), Durasi, Pelanggaran, Status, Log Pelanggaran, Waktu Koreksi`

Sheet lama yang formatnya berbeda akan diganti namanya menjadi `Hasil_Lama_<tanggal>` agar datanya tidak hilang.

### 5. Menghapus Data

Hapus baris data langsung di Google Spreadsheet. Tombol hapus dari aplikasi sengaja tidak disediakan agar data tidak bisa terhapus tanpa sengaja.

## Catatan Teknis

- Aplikasi adalah halaman statis; koneksi ke Spreadsheet memakai **JSONP** untuk membaca data dan **POST `no-cors`** untuk mengirim data.
- URL Web App disimpan di `localStorage` perangkat pemilik dan perangkat siswa yang membuka tautan ujian.
- PIN Pemilik dan pengaturan durasi juga disimpan di `localStorage` perangkat masing-masing. PIN awal: `202699` (segera ubah melalui tab **Ubah PIN Pemilik**).
- Bank soal utama tertanam di `index.html`; gambar soal Kelas VII berada di folder `assets/`.
- Sheet **Soal** bersifat opsional. Jika ada, soal dapat dimuat dari Spreadsheet melalui tombol **Muat Soal dari Google Sheet Sekarang**.
