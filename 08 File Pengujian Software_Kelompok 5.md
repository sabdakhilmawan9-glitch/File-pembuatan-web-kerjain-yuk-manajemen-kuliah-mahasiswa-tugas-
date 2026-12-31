# Test Case (Black-Box Testing)

Dokumen ini melengkapi automated unit test di folder `tests/` (`npm test`) dengan skenario pengujian fungsional level aplikasi, ditulis dalam format yang lazim dipakai untuk laporan RPL.

## Modul Autentikasi & Verifikasi Email

| ID | Skenario | Langkah | Data Uji | Hasil Diharapkan | Status |
|---|---|---|---|---|---|
| TC-01 | Register dengan data valid | Isi form register + captcha, submit | nama="Raja", email="raja@test.com", password="password123" | Akun terbuat **belum aktif**, muncul pesan "cek email untuk verifikasi", **belum** login otomatis | ✅ Lolos |
| TC-01b | Register dengan captcha salah | Isi form lengkap tapi jawaban captcha salah | - | Ditolak, error "Jawaban captcha salah atau kedaluwarsa" | ✅ Lolos |
| TC-02 | Register dengan email sudah terpakai | Register dua kali dengan email sama | email="raja@test.com" (dua kali) | Muncul error "Email sudah terdaftar" | ✅ Lolos |
| TC-03 | Register dengan password < 8 karakter | Isi password singkat | password="123" | Ditolak, pesan "Password minimal 8 karakter" | ✅ Lolos |
| TC-04a | Login sebelum verifikasi email | Login dengan akun yang belum diklik link verifikasinya | - | Ditolak 403, flag `unverified: true`, tombol "kirim ulang" muncul | ✅ Lolos |
| TC-04b | Verifikasi email lalu login | Klik link verifikasi (atau dev-link di mode demo), lalu login | - | Email terverifikasi, langsung login otomatis, lalu bisa login manual kapan pun | ✅ Lolos |
| TC-05 | Login dengan password salah | Isi password salah | - | Error "Email atau password salah", status 401 | ✅ Lolos |
| TC-06a | Brute-force login per-IP | Kirim 10x request login gagal dari IP yang sama dalam 1 menit | - | Setelah percobaan ke-9, server membalas 429 | ✅ Lolos |
| TC-06b | Brute-force ke satu akun dari banyak IP (rate limit per-akun) | Kirim >8 percobaan login gagal ke email yang sama dalam 15 menit | - | Ditolak 429 walau IP berganti-ganti (rate limit terpisah per-email) | ✅ Lolos |
| TC-07 | Lupa password → reset password (dengan captcha) | Isi captcha, minta reset, buka link, set password baru | - | Password berhasil diganti, password lama tidak bisa dipakai lagi, sesi lama dibatalkan, tautan reset lain dinonaktifkan | ✅ Lolos |
| TC-07b | Token reset sekali pakai | Pakai kembali token reset yang sudah berhasil digunakan | Token lama | Ditolak 400; tidak ada perubahan password tambahan | ✅ Lolos |
| TC-08 | Akses halaman dashboard tanpa login | Buka `/dashboard` tanpa cookie sesi | - | Diarahkan (redirect) ke `/login` | ✅ Lolos |
| TC-09 | Token lama dipakai lagi setelah logout | Logout, lalu pakai cookie lama untuk akses `/dashboard` | - | Ditolak / diarahkan ke login (token di-blacklist) | ✅ Lolos |
| TC-09b | Aksi ubah data tanpa header CSRF | Panggil POST/PUT/DELETE tanpa `X-CSRF-Token` memakai cookie sesi valid | - | Ditolak 403 "Permintaan tidak valid (CSRF)" | ✅ Lolos |

## Modul Mata Kuliah

| ID | Skenario | Langkah | Hasil Diharapkan | Status |
|---|---|---|---|---|
| TC-10 | Tambah mata kuliah valid | Isi nama_mk, dosen, sks, submit | Mata kuliah muncul di daftar aktif | ✅ Lolos |
| TC-11 | Tambah mata kuliah tanpa nama | Kosongkan nama_mk, submit | Ditolak, error "Nama mata kuliah wajib diisi" | ✅ Lolos |
| TC-12 | Edit mata kuliah | Ubah dosen/SKS, simpan | Data terupdate di daftar | ✅ Lolos |
| TC-13 | Arsipkan mata kuliah | Klik tombol Arsipkan | Pindah ke daftar "Diarsipkan" | ✅ Lolos |
| TC-14 | Hapus mata kuliah yang punya tugas | Hapus mata kuliah dengan tugas terkait | Mata kuliah & semua tugas terkait terhapus (cascade) | ✅ Lolos |

## Modul Tugas & Sub-tugas

| ID | Skenario | Langkah | Hasil Diharapkan | Status |
|---|---|---|---|---|
| TC-15 | Tambah tugas valid | Isi judul, deadline, prioritas, submit | Tugas muncul di daftar, status default "belum" | ✅ Lolos |
| TC-16 | Tambah tugas tanpa judul | Kosongkan judul | Ditolak dengan error | ✅ Lolos |
| TC-17 | Edit tugas | Ubah judul/deadline/prioritas, simpan | Data terupdate | ✅ Lolos |
| TC-18 | Ubah status tugas | Pilih status "selesai" dari dropdown | Status berubah, statistik dashboard ikut update | ✅ Lolos |
| TC-19 | Tambah & centang sub-tugas | Tambah sub-tugas, centang salah satu | Progress "x/y selesai" muncul di kartu tugas | ✅ Lolos |
| TC-20 | Hapus tugas oleh non-pemilik | User anggota kelompok coba hapus tugas via API | Ditolak (404/403), tugas tidak terhapus | ✅ Lolos |
| TC-21 | Ekspor kalender (.ics) | Klik "Ekspor Kalender" di halaman Tugas maupun Kalender | File `.ics` terunduh, berisi seluruh deadline tugas | ✅ Lolos |
| TC-21b | Cari & filter tugas | Ketik kata kunci di kolom cari, pilih filter mata kuliah, ganti sorting | Daftar tugas terupdate sesuai kriteria, pagination menyesuaikan | ✅ Lolos |
| TC-21c | Aksi massal | Centang beberapa tugas, klik "Tandai Selesai" / "Hapus" | Semua tugas terpilih berubah status/terhapus sekaligus; tombol Hapus nonaktif jika ada tugas bukan milik sendiri di antara yang dipilih | ✅ Lolos |
| TC-21d | Tampilan kalender bulanan | Buka halaman Kalender, klik salah satu tanggal yang punya deadline | Muncul daftar tugas pada tanggal tsb; navigasi bulan sebelumnya/berikutnya berfungsi | ✅ Lolos |
| TC-21e | Templat dan pengulangan tugas | Pilih templat, atur pengulangan mingguan/bulanan, lalu simpan | Form terisi dari templat dan setiap deadline dibuat sebagai tugas mandiri; input invalid ditolak | ✅ Otomatis (E2E + unit) |

## Modul Kolaborasi Kelompok

| ID | Skenario | Langkah | Hasil Diharapkan | Status |
|---|---|---|---|---|
| TC-22 | Tambah anggota dengan email terdaftar | Pemilik tugas input email anggota | Anggota langsung bisa melihat & mengedit tugas | ✅ Lolos |
| TC-23 | Tambah anggota dengan email tidak terdaftar | Input email yang belum punya akun | Ditolak dengan pesan jelas | ✅ Lolos |
| TC-24 | Anggota kirim komentar | Anggota (bukan pemilik) menulis komentar | Komentar tersimpan dan terlihat oleh pemilik melalui SSE; browser mencoba menyambung ulang jika koneksi terputus | ✅ Lolos |
| TC-25 | Anggota coba tambah anggota lain | Anggota (bukan pemilik) memanggil endpoint tambah anggota | Ditolak, hanya pemilik yang boleh | ✅ Lolos |
| TC-26 | Keluar dari grup secara mandiri | Anggota menghapus dirinya sendiri dari grup | Berhasil, tugas tidak lagi muncul di daftar tugas anggota tsb | ✅ Lolos |
| TC-26b | Riwayat aktivitas per-tugas | Buka tab "Riwayat" di detail tugas setelah beberapa aksi (buat tugas, komentar, upload) | Semua aksi tercatat dengan nama pelaku dan waktu, urut terbaru dulu | ✅ Lolos |

## Modul Lampiran

| ID | Skenario | Langkah | Hasil Diharapkan | Status |
|---|---|---|---|---|
| TC-27 | Unggah file valid (< 10MB) | Pilih file, unggah | File tersimpan, muncul di daftar lampiran dengan nama & ukuran benar | ✅ Lolos |
| TC-28 | Unggah file > 10MB | Unggah file besar | Ditolak dengan status 413 | Manual (logika ukuran diverifikasi di kode, belum diuji file sungguhan >10MB) |
| TC-28b | Kuota penyimpanan 100MB/akun terlampaui | Total lampiran akun sudah mendekati 100MB, unggah file baru yang melampauinya | Ditolak 413 "Kuota penyimpanan penuh" | ✅ Lolos (diverifikasi via kode & unit test batas konstanta) |
| TC-29 | Unduh lampiran | Klik nama file di daftar lampiran | File terunduh dengan isi identik dengan yang diunggah | ✅ Lolos |
| TC-29b | Preview gambar/PDF | Unggah file gambar, buka tab Lampiran | Thumbnail gambar tampil inline tanpa perlu diunduh dulu | ✅ Lolos |
| TC-30 | User tanpa akses coba unduh lampiran | Panggil endpoint attachment milik tugas orang lain | Ditolak 404 | Manual (pola sama dengan TC-20) |
| TC-30b | Upload file executable dengan ekstensi asli | Unggah file `.exe`/`.bat`/`.js` | Ditolak 400 "Tipe file tidak diizinkan" (terdeteksi dari daftar ekstensi terblokir) | ✅ Lolos |
| TC-30c | Upload file executable yang di-*rename* jadi `.pdf` | Ubah nama file `.exe` jadi `.pdf` lalu unggah | Tetap ditolak 400 (terdeteksi dari isi/magic bytes, bukan cuma nama ekstensi) | ✅ Lolos |

## Modul Akun & Privasi

| ID | Skenario | Langkah | Hasil Diharapkan | Status |
|---|---|---|---|---|
| TC-31 | Ekspor data pribadi | Buka halaman Akun, klik "Unduh Semua Data Saya" | File `.json` terunduh berisi profil, mata kuliah, tugas milik sendiri, komentar, lampiran, **dan keanggotaan di tugas kelompok orang lain** | ✅ Lolos |
| TC-32 | Hapus akun sendiri | Klik "Hapus Akun Saya", konfirmasi | Akun & seluruh data miliknya terhapus (termasuk file fisik lampiran, baik yang dia unggah ke tugas manapun maupun yang diunggah orang lain ke tugasnya), tidak bisa login lagi | ✅ Lolos |
| TC-33 | Halaman kebijakan privasi & ketentuan layanan dapat diakses | Buka `/privacy` dan `/terms` tanpa login | Kedua halaman tampil (status 200) | ✅ Lolos |
| TC-33a | Preferensi kanal pengingat | Atur H-7/Hari-H serta aktifkan/nonaktifkan kanal email dan aplikasi | Preferensi tersimpan, lonceng mengikuti kanal aplikasi, email mengikuti kanal email dan konfigurasi SMTP | ✅ Otomatis (E2E) |
| TC-33b | Verifikasi dua langkah | Aktifkan TOTP, keluar, lalu masuk menggunakan kode pemulihan | Login berhasil; kode pemulihan hanya dapat digunakan sekali | ✅ Otomatis (E2E) |

## Operasional

| ID | Skenario | Langkah | Hasil Diharapkan | Status |
|---|---|---|---|---|
| TC-34 | Health check | GET `/api/health` | Mengembalikan `{status: "ok", db: "ok"}` selama database bisa diakses | ✅ Lolos |
| TC-35 | Security headers terpasang | Cek response header di halaman manapun | `X-Frame-Options`, `Content-Security-Policy`, `Strict-Transport-Security`, dll. muncul di header | ✅ Lolos |
| TC-36 | PWA dan halaman offline | Buka manifest, tunggu service worker aktif, lalu buka halaman saat offline | Manifest/icon tersedia dan navigasi offline hanya menampilkan halaman bantuan; data akun tidak disimpan dalam cache | ✅ Otomatis (E2E) |
| TC-37 | Ringkasan progres mingguan | Buka dashboard setelah membuat dan menyelesaikan tugas | Dashboard menampilkan jumlah tugas baru/selesai serta grafik per hari dalam zona waktu Jakarta | ✅ Otomatis (E2E) |
| TC-38 | Pemulihan tugas massal | Pilih beberapa tugas di Sampah lalu klik "Pulihkan terpilih" | Tugas yang berhasil dipulihkan kembali ke daftar; kegagalan per tugas dilaporkan dan tidak membatalkan tugas lain | Manual |
| TC-39 | Preferensi notifikasi aktivitas kolaborasi | Bisukan notifikasi aktivitas dari detail tugas, lalu lakukan aktivitas oleh anggota lain | Akun yang membisukan tidak menerima notifikasi aktivitas tugas tersebut; preferensi anggota lain tidak berubah | Manual |
| TC-40 | Status backup server | Buka halaman Akun dengan snapshot valid, tanpa snapshot, dan manifest tidak valid | UI menampilkan status terbaru/integritas atau keterangan belum tersedia/gagal tanpa membeberkan lokasi file server | Manual |
| TC-41 | Pemeriksaan dan edit draft offline | Simpan tugas offline, pulihkan koneksi, lalu periksa draft yang ditolak validasi | Draft tetap tersimpan, menunjukkan alasan, dapat diedit, dan hilang setelah berhasil dikirim atau dihapus | Manual |

## Cakupan Automated Test (`npm test`)

108 tes otomatis Vitest dalam 14 berkas, mencakup:
- `tests/access.test.js` — kontrol akses kepemilikan vs kelompok
- `tests/captcha.test.js` — captcha sekali-pakai
- `tests/csrf.test.js` — verifikasi double-submit CSRF token
- `tests/dates.test.js` — tanggal dan zona waktu
- `tests/ics.test.js` — ekspor kalender iCalendar
- `tests/password-reset.test.js` — pembatalan sesi dan token reset sekali pakai
- `tests/rateLimit.test.js` — rate limiting
- `tests/recurrence.test.js` — pengulangan tugas mingguan/bulanan
- `tests/request.test.js` — batas dan pembacaan request
- `tests/studyPlan.test.js` — rencana belajar
- `tests/theme-contrast.test.js` — kontras warna dan sinkronisasi tema
- `tests/totp.test.js` — TOTP, enkripsi secret, dan kode pemulihan
- `tests/uploads.test.js` — blocklist ekstensi dan deteksi magic bytes
- `tests/validate.test.js` — validasi masukan, ID, tanggal, dan SKS

`npm test` menjalankan tes unit/integrasi. `npm run test:e2e` membangun aplikasi dan menjalankan tiga alur browser: daftar/verifikasi sampai membuat mata kuliah dan tugas (termasuk pencarian global, rencana/timer fokus, anggota kelompok, pengaturan pengingat, TOTP, PWA/offline, serta CSP nonce); alur bimbingan mahasiswa; dan tinjauan dosen bersama mahasiswa. Pemindai antivirus dalam E2E adalah server fixture lokal yang hanya mengembalikan hasil bersih untuk berkas uji; aplikasi produksi tetap menolak unggahan jika ClamAV tidak dikonfigurasi. Skenario TC lain tetap menjadi checklist manual dan tidak semuanya diklaim sebagai cakupan E2E.
