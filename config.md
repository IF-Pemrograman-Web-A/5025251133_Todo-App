# Penjelasan block-by-block: `config.php`

Dokumen ini menjelaskan potongan kode berdasarkan tanggung jawabnya. Setiap bagian menampilkan kode sumber terkait, lalu menjelaskan fungsi, manfaat, dan kegunaannya. Diagram Mermaid di bawah merangkum alur file ini.

## Flowchart

```mermaid
flowchart TD
 A[Request masuk] --> B[Siapkan konfigurasi/data]
 B --> C{Aksi POST?}
 C -- Ya --> D[Validasi dan jalankan perubahan]
 D --> E[Database atau berkas unggahan]
 E --> F[Redirect dan tampilkan hasil]
 C -- Tidak --> G[Render halaman/template]
 F --> G
 E --> Z[Hasil terlihat atau tersimpan]
```

## Mengaktifkan session (baris 1–5)

```php
<?php

if (session_status() === PHP_SESSION_NONE) {
    session_start();
}
```

**Fungsi:** Memulai session hanya jika belum aktif.

**Manfaat:** Mencegah pemanggilan session berulang dan menyediakan tempat menyimpan pengguna serta pesan.

**Kegunaan dalam aplikasi:** Session dipakai untuk current user dan flash message.

## Membaca konfigurasi environment dan unggahan

```php
// Variabel dari server (misalnya Railway) diutamakan.
// File .env hanya dibaca untuk pengembangan lokal.
$dbHost = getenv('DB_HOST');
$dbName = getenv('DB_NAME');
$dbUser = getenv('DB_USER');
$dbPass = getenv('DB_PASS');
$dbPort = getenv('DB_PORT');

define('UPLOAD_DIR', __DIR__ . '/uploads/');
define('UPLOAD_URL', 'uploads/');
define('MAX_UPLOAD_BYTES', 3 * 1024 * 1024); // 3 MB
```

**Fungsi:** Membaca pengaturan koneksi dari environment variables, lalu mendefinisikan lokasi file dan batas ukuran gambar.

**Manfaat:** Kredensial database tidak ditulis di kode. File `.env` lokal tidak di-commit; `.env.example` hanya mendokumentasikan nama variabel yang diperlukan. Di Railway, isi variabel pada pengaturan service aplikasi.

**Kegunaan dalam aplikasi:** Koneksi dan fungsi upload memakai konstanta ini.

## Membuka koneksi PDO

```php
try {
    $pdo = new PDO(
        'mysql:host=' . DB_HOST . ';port=' . DB_PORT . ';dbname=' . DB_NAME . ';charset=utf8mb4',
        DB_USER,
        DB_PASS,
        [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ]
    );
} catch (PDOException $ex) {
    error_log('Database connection failed: ' . $ex->getMessage());
    die('Koneksi database gagal. Periksa konfigurasi database aplikasi.');
}
```

**Fungsi:** Membuat koneksi MySQL menggunakan host, port, nama database, dan kredensial dari environment; mengaktifkan UTF-8, mode exception, fetch associative, serta prepared statement native.

**Manfaat:** Query dapat memakai parameter, detail kegagalan dicatat di log server, dan pesan koneksi yang ditampilkan tidak membocorkan detail internal.

**Kegunaan dalam aplikasi:** Objek `$pdo` dipakai seluruh fungsi data.

## Menyiapkan folder dan pengguna session (baris 31–38)

```php
if (!is_dir(UPLOAD_DIR)) {
    @mkdir(UPLOAD_DIR, 0775, true);
}

if (!isset($_SESSION['user_id'])) {
    $_SESSION['user_id'] = 1;
}
$currentUserId = (int) $_SESSION['user_id'];
```

**Fungsi:** Membuat folder upload bila perlu, menetapkan user awal, dan mengisi `$currentUserId`.

**Manfaat:** Upload memiliki tujuan yang tersedia dan halaman memiliki identitas awal.

**Kegunaan dalam aplikasi:** Nilai ID digunakan oleh operasi dan pemeriksaan pemilik.

## Mengamankan teks HTML (baris 40–43)

```php
function e($value): string
{
    return htmlspecialchars((string) $value, ENT_QUOTES, 'UTF-8');
}
```

**Fungsi:** Membungkus `htmlspecialchars` dalam helper `e()` dengan UTF-8 dan quote escaping.

**Manfaat:** Memisahkan data teks dari markup saat ditampilkan, membantu mencegah HTML/script injection.

**Kegunaan dalam aplikasi:** Template memanggil `e()` untuk judul, catatan, nama, dan atribut.

---

Catatan: nomor baris merujuk pada versi sumber saat dokumen ini dibuat. Jika file sumber diedit, rentang baris dapat bergeser.
