# Dokumentasi Kode Todo App

Dokumen ini menjelaskan struktur dan implementasi aplikasi Todo List berbasis PHP, MySQL, JavaScript, CSS, dan PWA. Penjelasan file kode dibagi menurut tanggung jawab serta bagian-bagian pentingnya.

## Daftar Isi

- [Struktur proyek](#struktur-proyek)
- [Diagram alur aplikasi](#diagram-alur-aplikasi)
- [Penjelasan file PHP](#penjelasan-file-php)
- [Penjelasan file CSS](#penjelasan-file-css)
- [Penjelasan file JavaScript](#penjelasan-file-javascript)
- [File pendukung](#file-pendukung)
- [Folder aset](#folder-aset)
- [Catatan implementasi](#catatan-implementasi)

## Struktur proyek

```text
todo-app2/
├── actions.php
├── config.php
├── content.php
├── data.sql
├── functions.php
├── index.php
├── manifest.json
├── menubar.php
├── offline.html
├── sw.js
├── assets/
│   ├── script.js
│   ├── style.css
│   ├── icons/
│   │   ├── icon-192x192.png
│   │   ├── icon-512x512.png
│   │   ├── icon-maskable-192x192.png
│   │   └── icon-maskable-512x512.png
│   └── screenshots/
│       ├── desktop.png
│       └── mobile.png
└── uploads/
```

## Diagram alur aplikasi

```mermaid
flowchart TD
    A[Browser meminta index.php] --> B[config.php: session, konstanta, koneksi PDO]
    B --> C[functions.php: definisi fungsi data dan utilitas]
    C --> D[actions.php: periksa metode permintaan]
    D --> E{Metode POST?}
    E -- Ya --> F[Periksa action dan input]
    F --> G{Operasi data}
    G -->|Tambah, ubah, hapus, toggle| H[functions.php menjalankan query PDO]
    G -->|Ganti pengguna| I[Perbarui user_id di session]
    H --> J[Set pesan flash dan redirect]
    I --> J
    J --> A
    E -- Tidak --> K[index.php memvalidasi view]
    K --> L[Ambil pengguna dan aktivitas]
    L --> M[Pilih aktivitas dan mode detail/edit]
    M --> N[Render menubar.php dan content.php]
    N --> O[Browser menampilkan halaman]
    O --> P[style.css mengatur presentasi]
    O --> Q[script.js mengatur interaksi browser]
    Q --> R[sw.js: cache dan fallback offline]
    S[data.sql: skema dan data contoh] -. disiapkan lebih dulu .-> H
    T[manifest.json: identitas PWA] -. dibaca browser .-> O
```

### Alur penanganan formulir

```mermaid
sequenceDiagram
    actor Pengguna
    participant Browser
    participant Index as index.php
    participant Actions as actions.php
    participant Functions as functions.php
    participant DB as MySQL
    participant Uploads as uploads/

    Pengguna->>Browser: Isi dan kirim formulir
    Browser->>Index: POST action, data, dan mungkin gambar
    Index->>Actions: Memuat pemroses sebelum HTML
    Actions->>Actions: Validasi action, judul, ID, dan hak pemilik
    opt Ada gambar pada aktivitas baru
        Actions->>Functions: handleImageUpload()
        Functions->>Uploads: Simpan file yang lolos pemeriksaan
    end
    Actions->>Functions: Jalankan fungsi perubahan data
    Functions->>DB: Query prepared statement
    DB-->>Functions: Hasil operasi
    Actions->>Index: Redirect ke tampilan yang sesuai
    Index-->>Browser: Halaman terbaru dan pesan flash
```

## Penjelasan file PHP

### `index.php` — pengendali halaman dan perakit tampilan

File ini menghubungkan konfigurasi, data, pemrosesan aksi, dan template tampilan.

1. **Memuat komponen aplikasi**

   ```php
   require_once __DIR__ . '/config.php';
   require_once __DIR__ . '/functions.php';
   require_once __DIR__ . '/actions.php';
   ```

   `__DIR__` menunjuk direktori file saat ini. `require_once` memastikan masing-masing file wajib dimuat satu kali. `actions.php` dimuat sebelum keluaran HTML supaya dapat mengirim redirect HTTP.

2. **Menentukan tampilan**

   Membaca parameter `view` dari URL. Hanya `personal` dan `shared` yang diterima; nilai lain dikembalikan ke `personal`.

3. **Menentukan pengguna aktif**

   `getUsers($pdo)` mengambil daftar pengguna, sementara `getCurrentUser($pdo, $currentUserId)` mengambil pengguna yang ID-nya tersimpan di session. Jika pengguna itu tidak ada tetapi daftar pengguna tersedia, pengguna pertama dijadikan pengguna aktif dan ID session diperbarui.

4. **Mengambil aktivitas sesuai tampilan**

   `getTodos($pdo, $currentUserId, $view)` mengambil aktivitas personal milik pengguna atau semua aktivitas dengan penanda Shared.

5. **Menentukan aktivitas terpilih**

   Parameter `id` dari URL diubah menjadi integer. ID hanya dipakai jika ada di daftar yang sedang ditampilkan. Jika tidak, aktivitas pertama dipilih; jika daftar kosong, `$selectedId` menjadi `null`. Loop berikutnya mengisi `$selectedTodo` dengan data aktivitas tersebut.

6. **Menentukan mode edit**

   `$editMode` bernilai benar bila parameter `edit` ada, aktivitas terpilih tersedia, dan `user_id` aktivitas sama dengan pengguna aktif. Pemeriksaan otorisasi untuk perubahan tetap dilakukan lagi di `actions.php`.

7. **Menyiapkan data JavaScript**

   `$todosForJs` berisi subset data yang diperlukan untuk notifikasi: ID, judul, catatan, dan waktu pengingat dalam format tanggal ISO (`date('c', ...)`).

8. **Membuat dokumen HTML**

   Bagian `<head>` menetapkan bahasa, encoding, viewport, warna tema, judul, tautan manifest, ikon, dan stylesheet. `<body>` membentuk header, area aplikasi, serta footer.

9. **Memasukkan template**

   `menubar.php` menyusun navigasi dan pemilih pengguna; `content.php` menyusun form, daftar, serta panel detail. Variabel PHP yang sudah disiapkan tersedia di kedua file karena keduanya di-include dalam konteks yang sama.

10. **Mengirim data dan memuat JavaScript**

    `$todosForJs` diubah menjadi JSON di `window.__TODOS__`. Opsi `JSON_HEX_TAG`, `JSON_HEX_AMP`, `JSON_HEX_APOS`, dan `JSON_HEX_QUOT` mengubah karakter khusus menjadi bentuk aman untuk konteks HTML. Terakhir, browser memuat `assets/script.js`.

### `config.php` — konfigurasi, session, dan koneksi database

- Memanggil `session_start()` hanya bila session belum aktif.
- Mendefinisikan konstanta koneksi database: `DB_HOST`, `DB_NAME`, `DB_USER`, dan `DB_PASS`.
- Mendefinisikan `UPLOAD_DIR` untuk path filesystem, `UPLOAD_URL` untuk URL gambar, dan `MAX_UPLOAD_BYTES` sebesar 3 MB.
- Membuat objek PDO ke MySQL dengan charset `utf8mb4`. Atribut PDO mengaktifkan exception untuk error, associative array sebagai bentuk hasil fetch, dan prepared statement native.
- Jika koneksi gagal, proses dihentikan dengan pesan kegagalan yang di-escape menggunakan `htmlspecialchars()`.
- Memastikan folder `uploads/` tersedia dengan `mkdir()` bila belum ada.
- Mengisi `$_SESSION['user_id']` dengan nilai awal `1` bila belum ditetapkan, kemudian menyimpannya di `$currentUserId` sebagai integer.
- Mendefinisikan `e($value)`, pembantu untuk meng-escape teks sebelum ditampilkan sebagai HTML dengan `ENT_QUOTES` dan UTF-8.

### `functions.php` — operasi data dan fungsi pembantu

#### Pengguna

- `getUsers(PDO $pdo): array`: mengambil ID, username, dan nama tampilan seluruh pengguna dengan urutan ID.
- `getCurrentUser(PDO $pdo, int $id): ?array`: mengambil satu pengguna berdasarkan ID melalui prepared statement. Mengembalikan `null` bila tidak ditemukan.

#### Membaca aktivitas

- `getTodos(PDO $pdo, int $userId, string $view): array`: pada tampilan Shared, memilih semua aktivitas dengan `is_shared = 1`; pada Personal, membatasi query dengan `user_id = ?`. Keduanya menggabungkan tabel pengguna agar nama pemilik tersedia. Urutan hasil menempatkan yang belum selesai lebih dulu, lalu berdasarkan waktu dibuat terbaru.
- `getTodoById(PDO $pdo, int $id): ?array`: mengambil satu aktivitas dan nama pemilik berdasarkan ID.

#### Menulis dan menghapus aktivitas

- `createTodo(...)`: menyimpan pemilik, judul, catatan, waktu pengingat, path gambar, dan penanda Shared. Mengembalikan ID baru dari `lastInsertId()`.
- `updateTodo(PDO $pdo, int $id, array $data)`: memperbarui judul, catatan, waktu pengingat, status penyelesaian, dan penanda Shared.
- `toggleTodo(PDO $pdo, int $id)`: membalik nilai `is_completed` dengan operasi `1 - is_completed`.
- `deleteTodoWithImage(PDO $pdo, int $id)`: mengambil aktivitas, menghapus file lampiran jika file ditemukan, kemudian menghapus baris aktivitas.

Query tulis menggunakan prepared statement untuk mengikat nilai masukan sebagai parameter.

#### Unggahan gambar

`handleImageUpload(): ?string` mempunyai dua jalur:

1. Memeriksa file unggahan normal. `is_uploaded_file()` memastikan file berasal dari mekanisme upload PHP. MIME diperiksa menggunakan `finfo`; hanya JPEG, PNG, dan WebP dengan ukuran di atas nol dan tidak melebihi batas yang diterima. File diberi nama unik lalu dipindahkan ke `uploads/`.
2. Jika tidak ada file normal, fungsi memeriksa `image_data` berbentuk data URL dengan tipe MIME yang diizinkan, memecahkan base64 secara ketat, memeriksa ukuran hasil, dan menyimpan file.

Jika tidak ada gambar valid atau penyimpanan gagal, fungsi mengembalikan `null`.

#### Waktu dan pesan sementara

- `normalizeDateTime(?string $value): ?string`: mengubah nilai dari input tanggal/waktu menjadi `Y-m-d H:i:s`. Input kosong atau tidak dapat diparse menjadi `null`.
- `formatNotify(?string $datetime): string`: mengubah waktu database ke format seperti `19 Nov 2026, 08.30`; nilai kosong/tidak valid menjadi `Tidak diatur`.
- `flash(string $message, string $type = 'success')`: menyimpan satu pesan status ke session.
- `getFlash(): ?array`: mengambil pesan tersebut sekali lalu menghapusnya dari session.

### `actions.php` — controller untuk perubahan data

Bagian awal menghentikan file jika metode request bukan `POST`. Kemudian file mengambil `action`, membatasi `view` ke `personal` atau `shared`, dan menyiapkan alamat redirect.

`switch` memilih operasi berdasarkan nilai `action`:

- **`switch_user`**: mengubah masukan `user_id` menjadi integer, memastikan ID itu ada di database, lalu memperbarui session.
- **`add`**: memotong spasi judul dan catatan, memvalidasi judul wajib, menormalkan waktu pengingat, membaca checkbox Shared, memproses foto, kemudian membuat baris aktivitas. ID aktivitas baru disertakan ke URL redirect.
- **`update`**: mengambil aktivitas berdasarkan ID, memastikan aktivitas ditemukan dan dimiliki pengguna aktif, memastikan judul tidak kosong, kemudian memperbarui kolom yang dapat diedit. Checkbox yang tidak dicentang menghasilkan nilai Shared `0`.
- **`delete`**: memastikan aktivitas ada dan dimiliki pengguna aktif, kemudian memanggil fungsi yang menghapus lampiran dan baris database.
- **`toggle`**: aktivitas dapat ditandai oleh pemiliknya atau oleh pengguna yang melihat aktivitas Shared. Aktivitas milik orang lain yang tidak dibagikan tidak dapat diubah lewat jalur ini.
- **Aksi lain**: tidak menjalankan perubahan khusus.

Setiap operasi menetapkan pesan flash. Di akhir, aplikasi mengirim `Location` untuk kembali ke halaman yang sesuai, lalu `exit` untuk menghentikan proses. Pola redirect setelah POST menghindari pengiriman ulang formulir ketika browser memuat ulang halaman.

### `content.php` — form, daftar, dan detail aktivitas

Bagian pertama membentuk panel kiri:

- Judul panel berubah sesuai `personal` atau `shared`.
- Pesan flash ditampilkan dan diberi kelas berdasarkan jenisnya.
- Form tambah memakai `multipart/form-data`, input tersembunyi `action`, `view`, dan `image_data`.
- Input yang tersedia: judul wajib, catatan, waktu pengingat, checkbox Shared, kamera, dan file gambar dengan accept JPEG/PNG/WebP.
- Daftar aktivitas menampilkan pesan jika kosong. Untuk setiap aktivitas, kode menghitung ID, apakah terpilih, apakah dimiliki pengguna aktif, dan apakah sudah selesai.
- Checkbox status berada di form tersendiri. JavaScript mengirim form saat checkbox berubah; `<noscript>` menyediakan tombol alternatif jika JavaScript tidak aktif.
- Tautan judul memilih aktivitas untuk panel detail. Pada daftar Shared, aktivitas milik pengguna lain diberi nama pemilik.
- Tombol Edit dan Hapus hanya ditampilkan untuk pemilik. Form hapus meminta konfirmasi browser.

Panel kanan menampilkan salah satu dari tiga keadaan:

1. Tidak ada aktivitas terpilih.
2. Form edit jika `$editMode` benar, termasuk judul, status, pengingat, catatan, dan checkbox Shared.
3. Detail aktivitas jika bukan mode edit: judul, status, pemilik, pengingat, catatan, serta gambar lampiran bila ada.

Nilai teks keluaran HTML umumnya diproses dengan `e()` untuk menghindari interpretasi sebagai markup. Catatan menggunakan `nl2br(e(...))` agar baris baru tampil sambil tetap melakukan escape.

### `menubar.php` — navigasi aplikasi

- Menampilkan nama/brand aplikasi.
- Membuat tautan ke halaman Personal dan Shared, menambahkan kelas `active` dan atribut `aria-current` pada tampilan yang sedang dipilih.
- Menyediakan form pilihan pengguna. Perubahan dropdown langsung mengirim form; tombol fallback ditampilkan saat JavaScript tidak tersedia.
- Menampilkan nama pengguna aktif dari `$currentUser`.

Form ini meminta aksi `switch_user`, yang diproses di `actions.php`.

## Penjelasan file CSS

### `assets/style.css` — aturan tampilan seluruh aplikasi

CSS mengatur susunan, warna, keterbacaan, responsivitas, dan keadaan interaktif. Bagian-bagiannya:

1. **Reset dan aksesibilitas**: selector universal menyamakan margin, padding, dan model box. `:focus-visible` memberi indikator fokus keyboard. `.sr-only` menyembunyikan teks secara visual namun mempertahankannya untuk pembaca layar.
2. **Body dan header**: menentukan font, warna dasar, layout tinggi penuh, header berwarna teal, judul, serta tombol tema dan install.
3. **Header responsif**: `.header-actions` menyusun tombol tema/instalasi; media query memindahkan kontrol agar tidak menumpuk di layar sempit.
4. **Layout aplikasi**: `.app-shell` menyusun sidebar dan area konten dengan lebar maksimum. `.sidebar` mengatur brand, menu, pilihan pengguna, dan identitas pengguna.
5. **Panel utama**: `.container`, `.panelLeft`, dan `.panelRight` menyusun daftar/form serta detail dalam dua panel berdampingan.
6. **Pesan flash**: `.flash.success` dan `.flash.error` membedakan pesan berhasil dan gagal.
7. **Form**: aturan untuk label, input, textarea, select, checkbox, catatan bantuan, dan tanda wajib.
8. **Kamera dan tombol**: pratinjau video/gambar dibatasi tinggi dan dipotong sesuai kotak; kelas tombol memberi warna dan perilaku hover yang berbeda.
9. **Daftar**: `.item` menyusun aktivitas, `.selected` menandai pilihan, `.completed` memberi coretan judul selesai, dan `.badge-owner` menampilkan identitas pemilik pada Shared.
10. **Detail dan editor**: kelas status membedakan In Progress dan Completed; `.kotak-catatan` menampilkan catatan; `.form-edit` dan tombol simpan/batal mengatur panel penyuntingan.
11. **Mode gelap**: kelas `body.dark-mode` mengubah warna body, sidebar, panel, formulir, daftar, status, pesan, dan footer. JavaScript memasang/melepas kelas ini.
12. **Tata letak responsif**: pada lebar maksimal 900 px sidebar menjadi baris di atas konten; pada maksimal 640 px panel ditumpuk dan header disusun vertikal.
13. **Tombol instalasi**: aturan akhir menyesuaikan tombol install dan header actions, termasuk pada layar ponsel.

## Penjelasan file JavaScript

### `assets/script.js` — perilaku sisi browser

Seluruh kode berada dalam IIFE (`(function () { ... })();`) agar variabel lokal tidak mencemari ruang global. Mode strict diaktifkan dengan `'use strict'`.

#### Referensi elemen dan pengumuman aksesibilitas

Di awal, `getElementById()` mengambil tombol tema, elemen pengumuman pembaca layar, kontrol kamera, elemen pratinjau, input gambar, dan form. Variabel `mediaStream` menyimpan stream kamera; `objectUrl` menyimpan URL sementara untuk pratinjau file.

`announceToSR(message)` mengosongkan lalu mengisi elemen `aria-live`, sehingga perubahan tertentu diumumkan oleh teknologi bantu.

#### Mode terang/gelap

- `applyThemeState(isDark)` mengubah teks tombol, `aria-pressed`, dan label aksesibilitas.
- `initTheme()` membaca nilai `theme` dari `localStorage` lalu memasang kelas `dark-mode` pada body jika perlu.
- Event klik tombol mengubah kelas tersebut, menyimpan pilihan sebagai `dark` atau `light`, dan mengumumkan perubahan.

#### Kamera dan lampiran gambar

- `stopCamera()` menghentikan setiap track stream, mengosongkan sumber video, menyembunyikan video/tombol ambil, dan menampilkan tombol buka kamera.
- Klik **Buka Kamera** meminta kamera depan melalui `navigator.mediaDevices.getUserMedia()`. Jika disetujui, stream ditampilkan di elemen video; jika gagal, pesan error ditampilkan.
- Klik **Ambil Foto** menggambar frame video ke canvas, mengubahnya menjadi JPEG data URL, memasukkannya ke input tersembunyi `image_data`, lalu menampilkan pratinjau. Kamera kemudian dihentikan.
- Klik **Hapus Foto** mengosongkan data URL dan input file, menyembunyikan pratinjau, mencabut object URL sementara jika ada, dan menghentikan kamera.
- Saat file gambar dipilih, data kamera yang mungkin ada dikosongkan, kamera dihentikan, dan `URL.createObjectURL()` membuat URL pratinjau lokal. File aslinya dikirim melalui form multipart ke PHP.

#### Status tugas dan pesan flash

Setiap `.toggle-checkbox` diberi listener `change` yang mengirim form induknya. Pesan flash yang tampil dibacakan melalui `announceToSR()`.

#### Pengingat notifikasi

- `showNotification(todo)` menyusun judul dan isi notifikasi. Jika service worker aktif, notifikasi ditampilkan melalui registration; jika tidak, browser Notification API digunakan.
- `scheduleOne(todo)` menghitung selisih waktu pengingat dengan waktu saat ini dan membuat `setTimeout()` hanya jika waktunya masih mendatang dan masih dalam batas integer timer browser.
- `initNotifications()` membaca `window.__TODOS__`. Bila izin telah diberikan, semua pengingat dijadwalkan. Bila izin masih default, klik pertama pada body meminta izin lalu menjadwalkan pengingat jika disetujui.

Timer ini berjalan di halaman browser yang sedang terbuka; ia tidak menjamin pengingat tetap diproses ketika browser/halaman ditutup.

#### Service worker dan pemasangan PWA

- `registerServiceWorker()` memeriksa dukungan browser, lalu mendaftarkan `sw.js` setelah event `load`. Kegagalan dicatat ke console.
- Handler `beforeinstallprompt` menahan prompt browser dan menampilkan tombol instalasi.
- Klik tombol memanggil prompt, membaca pilihan pengguna, lalu menyembunyikan tombol.
- Event `appinstalled` juga menyembunyikan tombol setelah aplikasi terpasang.

Di akhir IIFE, `initTheme()`, `initNotifications()`, dan `registerServiceWorker()` dijalankan untuk menginisialisasi fitur saat halaman dimuat.

## File pendukung

### `data.sql` — skema dan data awal database

Membuat database `todo_app`, tabel `users` dan `todos`, relasi foreign key, indeks pencarian, serta data contoh pengguna dan aktivitas. Skrip melakukan `DROP TABLE IF EXISTS` untuk tabel `todos` dan `users` sebelum membuatnya kembali. Menjalankannya ulang akan menghapus data tabel yang ada.

### `manifest.json` — metadata PWA

Menyediakan nama aplikasi, nama singkat, deskripsi, URL awal, scope, mode `standalone`, warna tema, orientasi, ikon biasa dan maskable, serta screenshot desktop dan mobile.

### `sw.js` — service worker PWA

- Mendefinisikan nama cache dan daftar app shell yang disimpan saat instalasi.
- Saat aktivasi, menghapus cache lama dan mengambil kendali atas halaman klien.
- Hanya menangani request `GET`.
- Untuk navigasi, mencoba network-first; bila gagal, mengambil cache permintaan atau `offline.html`.
- Untuk aset lain, memakai cache bila ada dan mencoba memperbarui cache dari jaringan (pola stale-while-revalidate).
- Saat notifikasi diklik, menutup notifikasi, lalu memfokuskan jendela aplikasi yang ada atau membuka jendela baru.

### `offline.html` — halaman tanpa koneksi

Halaman HTML mandiri dengan CSS internal. Menjelaskan koneksi terputus dan menyediakan tombol untuk memuat ulang. Halaman ini tidak memuat data tugas dari database.

## Folder aset

- `assets/icons/`: ikon PWA 192×192 dan 512×512, termasuk varian maskable.
- `assets/screenshots/`: gambar pratinjau tampilan desktop dan mobile yang dirujuk manifest.
- `uploads/`: tempat file foto aktivitas disimpan. File lampiran dihapus oleh `deleteTodoWithImage()` saat tugas pemilik dihapus. Folder dapat kosong sebelum ada foto.

## Catatan implementasi

- Sesuaikan kredensial MySQL pada `config.php` dengan lingkungan tempat aplikasi dijalankan.
- Database perlu disiapkan sebelum halaman dapat mengambil atau menyimpan aktivitas.
- Pemilih pengguna bukan autentikasi: kode yang ditinjau tidak menyediakan login dengan kata sandi.
- Aktivitas Shared dapat ditandai selesai oleh pengguna lain, tetapi edit dan hapus dibatasi bagi pemilik.
- Kamera dan service worker membutuhkan browser yang mendukung API terkait; kamera umumnya memerlukan HTTPS atau localhost.
- Notifikasi dijadwalkan menggunakan timer browser ketika halaman aktif, bukan scheduler server.
- Cache service worker membantu menyajikan halaman cadangan dan aset. Operasi data PHP tetap memerlukan konektivitas ke server/database.
