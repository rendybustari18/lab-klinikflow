# Dokumentasi Inventaris KlinikFlow

## 1. Gambaran sistem

KlinikFlow adalah aplikasi administrasi klinik untuk dua klinik contoh. Sistem mencakup pendaftaran pasien, pencatatan kunjungan, tarif layanan, tagihan dan pembayaran, klaim asuransi, laporan, serta pengelolaan staf.

> **Batas penggunaan:** repositori ini adalah lab secure coding lokal dengan data dummy. README melarang deployment ke internet atau produksi.

## 2. Inventaris aset

| Aset | Data atau fungsi |
|---|---|
| Akun pengguna | Nama, email, hash kata sandi, role, klinik, dan nomor telepon |
| Data pasien | MRN, nama, tanggal lahir, gender, alamat, dan nomor telepon |
| Kunjungan | UUID, pasien, dokter, tanggal, status, dan catatan |
| Katalog layanan | Kode, kategori, tarif, status aktif, dan klinik |
| Tagihan dan pembayaran | Nomor tagihan, rincian layanan, nominal, metode, status, dan referensi pembayaran |
| Klaim asuransi | Nomor klaim, penjamin, nominal, status, catatan, dan waktu pengajuan/persetujuan |
| Lampiran klaim | UUID, nama dan tipe berkas, path, pengunggah, serta waktu unggah |
| Undangan staf | Email, role undangan, token, klinik, dan status penggunaan |
| Laporan | Ringkasan transaksi/tagihan dan kunjungan; utilitas ekspor laporan |
| Infrastruktur | Web, API Bun, API PHP, MySQL, konfigurasi, dan volume data Docker |

Skema relasional ada di `database/01_schema.sql`; data awal ada di `database/02_seed.sql`.

## 3. Role dan fitur

Menu di bawah mengikuti konfigurasi tampilan `web/src/App.vue`. Ini adalah daftar menu UI, bukan jaminan bahwa backend membatasi akses dengan role yang sama.

| Role | Tanggung jawab | Fitur/menu yang terlihat |
|---|---|---|
| `admin` | Mengelola administrasi dan pengaturan operasional klinik; meninjau data lintas klinik. | Dashboard, Pasien, Kunjungan, Tarif Layanan, Tagihan & Kasir, Klaim Asuransi, Laporan, Staf & Undangan |
| `manager` | Mengoordinasikan operasional klinik, tarif, laporan, dan pengelolaan staf. | Dashboard, Pasien, Kunjungan, Tarif Layanan, Tagihan & Kasir, Klaim Asuransi, Laporan, Staf & Undangan |
| `staff` | Menangani pendaftaran pasien, administrasi kunjungan, dan berkas klaim. | Dashboard, Pasien, Kunjungan, Klaim Asuransi |
| `cashier` | Menangani tagihan dan pencatatan pembayaran pasien. | Dashboard, Pasien, Tagihan & Kasir, Klaim Asuransi |
| `patient` | Sebagai pemilik data pasien; tanggung jawab layanan mandiri belum diimplementasikan. | Dashboard saja; tidak ada menu atau API layanan mandiri pasien di implementasi saat ini |

Hak fungsi yang tampak di menu:

- **Dashboard:** ringkasan jumlah pasien, kunjungan, tagihan belum lunas, klaim diajukan, dan kunjungan terbaru.
- **Pasien:** pencarian dan pendaftaran pasien.
- **Kunjungan:** melihat dan mencatat kunjungan, dokter, tanggal, serta catatan awal.
- **Tarif Layanan:** melihat katalog dan mengubah tarif.
- **Tagihan & Kasir:** melihat tagihan dan mencatat simulasi pembayaran.
- **Klaim Asuransi:** melihat dan menyetujui klaim dan mencari lampiran berdasarkan UUID.
- **Laporan:** melihat arsip tagihan/kunjungan dan menjalankan ekspor laporan.
- **Staf & Undangan:** admin/manajer membuat undangan staf, menampilkan atau menyalin link penerimaan, melihat daftar staf, dan aktivasi akun lewat link publik.

## 4. Sistem dan teknologi

| Komponen | Teknologi dan tanggung jawab |
|---|---|
| Frontend (`web/`) | Vue 3, Vue Router, TypeScript, Vite. Menampilkan UI berbahasa Indonesia dan menyimpan token sesi di sisi klien. |
| Reverse proxy / web server | Nginx di container web; UI tersedia pada port host `8080`, API diproksi melalui `/api`. |
| BFF / API gateway (`bun-api/`) | Bun + TypeScript, `mysql2`, `jsonwebtoken`. Menangani login, JWT, pasien, kunjungan, tarif, tagihan, pembayaran, staf, dan routing ke PHP. Port host `3000`. |
| Legacy API (`php-api/`) | PHP 8.3 + Apache + PDO. Menangani klaim, lampiran, laporan, dan ekspor. Dipanggil oleh Bun melalui jaringan Docker internal. |
| Database (`database/`) | MySQL 8.0. Skema InnoDB relasional, seed otomatis saat volume database pertama dibuat. |
| Infrastruktur (`docker-compose.yml`) | Empat service: `web`, `bun-api`, `php-api`, `mysql`; jaringan bridge internal dan volume persisten `klinikflow_mysql_data`. |

Alur request umum: browser → Nginx/web → Bun API → MySQL. Untuk laporan, klaim, lampiran, dan ekspor: browser → Bun API → proxy PHP → MySQL.

## 5. Proses operasional

1. **Login:** frontend mengirim email dan kata sandi ke `POST /api/auth/login`. Bun mencocokkan akun di MySQL, memverifikasi hash kata sandi, lalu memberi JWT berlaku 24 jam. `GET /api/auth/me` membaca profil berdasar token.
2. **Registrasi pasien:** staf operasional mengisi identitas; API membuat MRN dan menyimpan data pasien ke tabel `patients`.
3. **Pencatatan kunjungan:** pilih pasien, isi dokter/tanggal/catatan; API memberi UUID dan menyimpan status awal `registered` pada `visits`.
4. **Tarif:** pengguna membuka katalog layanan. Perubahan tarif memperbarui `services.fee`.
5. **Tagihan dan pembayaran:** UI menampilkan invoice dan rincian. Kasir memilih metode dan mengirim pembayaran; API menambah baris `payments` dan mengubah status invoice menjadi `paid`.
6. **Klaim:** klaim terkait invoice ditampilkan. Pengguna dapat meminta persetujuan; PHP mengubah status klaim menjadi `approved` dan invoice menjadi `paid`. UI juga mencari lampiran menggunakan UUID.
7. **Pelaporan:** API PHP menyajikan data transaksi/kunjungan dengan filter; endpoint ekspor menerima tipe, format, dan filter.
8. **Pengelolaan staf:** admin/manajer membuat undangan dengan email dan role. Sistem menghasilkan token dan menampilkan link penerimaan di popup dengan parameter `token` dan `role`. Undangan membuka halaman publik; staf mengisi nama, kata sandi, dan konfirmasi kata sandi. Setelah akun dibuat, halaman mengarahkan staf ke login.

## 6. Alur bisnis utama

```text
Login
  → Registrasi atau pencarian pasien
  → Catat kunjungan (registered)
  → Layanan klinik dan tarif dicatat dalam item invoice
  → Invoice menunggu pembayaran
  → Pembayaran kasir atau proses klaim penjamin
  → Invoice berstatus paid
  → Data masuk laporan operasional
```

Status kunjungan yang disediakan skema: `registered` → `examined` → `billed` → `settled`; `cancelled` juga tersedia. Implementasi UI/API saat ini membuat kunjungan berstatus `registered`, tetapi tidak menyediakan transisi pemeriksaan atau pembuatan invoice secara otomatis. Invoice dan item layanan tersimpan terpisah.

Alur klaim: invoice → klaim (`draft` / `submitted`) → verifikasi dan persetujuan (`approved`) atau penolakan (`rejected`). Skema mendefinisikan status tersebut; implementasi persetujuan yang tersedia mengubah klaim menjadi `approved` dan invoice menjadi `paid`.

## 7. Catatan batas akses dan implementasi

- Menu disaring berdasarkan role di frontend. Router hanya memeriksa keberadaan token, bukan role untuk setiap halaman.
- Backend belum menerapkan pemeriksaan role dan cakupan klinik secara konsisten pada endpoint. Contohnya, beberapa handler pasien, kunjungan, invoice, pembayaran, tarif, klaim, dan lampiran tidak memverifikasi role pemanggil.
- Endpoint daftar staf memeriksa role `admin` atau `manager`; endpoint daftar undangan dan penerimaan undangan tidak menerapkan pemeriksaan role serupa.
- Kode lab menandai celah seperti perubahan tarif tanpa cek role, penerimaan role dari payload undangan, pemrosesan pembayaran berulang, dan akses objek klaim/lampiran. Perlakukan semua data sebagai dummy dan jalankan hanya di lingkungan terisolasi.
- Catatan ini mendeskripsikan kode yang ada; istilah “fitur role” merujuk pada menu UI, bukan matriks otorisasi backend yang telah ditegakkan.
