# Penjelasan block-by-block: `functions.php`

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

## Mengambil data pengguna (baris 1–15)

```php
<?php

function getUsers(PDO $pdo): array
{
    return $pdo->query("SELECT id, username, display_name FROM users ORDER BY id")
               ->fetchAll();
}

function getCurrentUser(PDO $pdo, int $id): ?array
{
    $stmt = $pdo->prepare("SELECT id, username, display_name FROM users WHERE id = ?");
    $stmt->execute([$id]);
    $user = $stmt->fetch();
    return $user ?: null;
}
```

**Fungsi:** Menyediakan fungsi daftar pengguna dan lookup pengguna berdasarkan ID.

**Manfaat:** Query pengguna dapat dipakai ulang dan lookup memakai parameter terikat.

**Kegunaan dalam aplikasi:** Dipakai index untuk dropdown dan menentukan pengguna aktif.

## Membaca aktivitas Personal atau Shared (baris 17–40)

```php
/* ============ READ ============ */

function getTodos(PDO $pdo, int $userId, string $view): array
{
    $order = "ORDER BY t.is_completed ASC, t.created_at DESC";

    if ($view === 'shared') {
        $sql = "SELECT t.*, u.display_name AS owner_name
                FROM todos t
                JOIN users u ON u.id = t.user_id
                WHERE t.is_shared = 1
                $order";
        return $pdo->query($sql)->fetchAll();
    }

    $sql = "SELECT t.*, u.display_name AS owner_name
            FROM todos t
            JOIN users u ON u.id = t.user_id
            WHERE t.user_id = ?
            $order";
    $stmt = $pdo->prepare($sql);
    $stmt->execute([$userId]);
    return $stmt->fetchAll();
}
```

**Fungsi:** Memilih query sesuai mode, menggabungkan nama pemilik, mengurutkan aktivitas belum selesai lebih dulu, dan memakai parameter user ID untuk Personal.

**Manfaat:** Satu fungsi menyediakan dua tampilan dengan urutan yang konsisten.

**Kegunaan dalam aplikasi:** Dipanggil index saat menyusun daftar aktivitas.

## Mencari satu aktivitas (baris 42–52)

```php
function getTodoById(PDO $pdo, int $id): ?array
{
    $stmt = $pdo->prepare(
        "SELECT t.*, u.display_name AS owner_name
         FROM todos t JOIN users u ON u.id = t.user_id
         WHERE t.id = ?"
    );
    $stmt->execute([$id]);
    $todo = $stmt->fetch();
    return $todo ?: null;
}
```

**Fungsi:** Mengambil aktivitas berdasarkan ID dengan nama pemilik menggunakan prepared statement.

**Manfaat:** Aksi update/delete/toggle dapat memeriksa record dan kepemilikannya.

**Kegunaan dalam aplikasi:** Dipakai controller sebelum mengubah record.

## Menyimpan aktivitas baru (baris 54–69)

```php
function createTodo(
    PDO $pdo,
    int $userId,
    string $title,
    string $desc,
    ?string $notify,
    ?string $imagePath,
    int $isShared
): int {
    $stmt = $pdo->prepare(
        "INSERT INTO todos (user_id, title, description, notify_time, image_path, is_shared)
         VALUES (?, ?, ?, ?, ?, ?)"
    );
    $stmt->execute([$userId, $title, $desc, $notify, $imagePath, $isShared]);
    return (int) $pdo->lastInsertId();
}
```

**Fungsi:** Menyiapkan INSERT, mengikat nilai aktivitas, mengeksekusi query, dan mengembalikan ID hasil insert.

**Manfaat:** Input tidak digabung langsung ke SQL dan controller bisa membuka todo baru.

**Kegunaan dalam aplikasi:** Dipanggil aksi `add`.

## Memperbarui detail aktivitas (baris 71–86)

```php
function updateTodo(PDO $pdo, int $id, array $data): void
{
    $stmt = $pdo->prepare(
        "UPDATE todos
         SET title = ?, description = ?, notify_time = ?, is_completed = ?, is_shared = ?
         WHERE id = ?"
    );
    $stmt->execute([
        $data['title'],
        $data['description'],
        $data['notify_time'],
        $data['is_completed'],
        $data['is_shared'],
        $id,
    ]);
}
```

**Fungsi:** Menyiapkan UPDATE untuk judul, deskripsi, waktu, status, Shared, dan ID.

**Manfaat:** Parameter query dipisahkan dari SQL.

**Kegunaan dalam aplikasi:** Dipanggil aksi `update` setelah otorisasi.

## Membalik status todo (baris 88–92)

```php
function toggleTodo(PDO $pdo, int $id): void
{
    $pdo->prepare("UPDATE todos SET is_completed = 1 - is_completed WHERE id = ?")
        ->execute([$id]);
}
```

**Fungsi:** Mengubah 0 menjadi 1 atau 1 menjadi 0 dalam satu query.

**Manfaat:** Toggle dilakukan tanpa perlu membaca status lama dahulu.

**Kegunaan dalam aplikasi:** Dipanggil aksi toggle.

## Menghapus todo dan lampirannya (baris 94–104)

```php
function deleteTodoWithImage(PDO $pdo, int $id): void
{
    $todo = getTodoById($pdo, $id);
    if ($todo && !empty($todo['image_path'])) {
        $file = __DIR__ . '/' . $todo['image_path'];
        if (is_file($file)) {
            @unlink($file);
        }
    }
    $pdo->prepare("DELETE FROM todos WHERE id = ?")->execute([$id]);
}
```

**Fungsi:** Mengambil path gambar, menghapus file jika benar-benar ada, lalu menghapus row todo.

**Manfaat:** Menjaga folder upload agar file yang tak lagi dipakai tidak tertinggal.

**Kegunaan dalam aplikasi:** Dipanggil aksi delete untuk record yang sudah lolos cek pemilik.

## Memvalidasi dan menyimpan lampiran (baris 106–147)

```php
function handleImageUpload(): ?string
{
    if (!empty($_FILES['image_file']['tmp_name'])
        && is_uploaded_file($_FILES['image_file']['tmp_name'])) {

        $tmp  = $_FILES['image_file']['tmp_name'];
        $size = (int) ($_FILES['image_file']['size'] ?? 0);

        $allowed = [
            'image/jpeg' => 'jpg',
            'image/png'  => 'png',
            'image/webp' => 'webp',
        ];

        $finfo = new finfo(FILEINFO_MIME_TYPE);
        $mime  = $finfo->file($tmp);

        if (isset($allowed[$mime]) && $size > 0 && $size <= MAX_UPLOAD_BYTES) {
            $filename = 'todo_' . uniqid('', true) . '.' . $allowed[$mime];
            if (move_uploaded_file($tmp, UPLOAD_DIR . $filename)) {
                return UPLOAD_URL . $filename;
            }
        }
    }

    $dataUrl = $_POST['image_data'] ?? '';
    if (is_string($dataUrl) && $dataUrl !== ''
        && preg_match('#^data:image/(jpeg|png|webp);base64,#', $dataUrl, $m)) {

        $payload = substr($dataUrl, strpos($dataUrl, ',') + 1);
        $binary  = base64_decode($payload, true);

        if ($binary !== false && strlen($binary) > 0 && strlen($binary) <= MAX_UPLOAD_BYTES) {
            $filename = 'todo_' . uniqid('', true) . '.' . $m[1];
            if (file_put_contents(UPLOAD_DIR . $filename, $binary) !== false) {
                return UPLOAD_URL . $filename;
            }
        }
    }

    return null;
}
```

**Fungsi:** Mendukung unggahan multipart dan data URL kamera; memeriksa file upload, MIME, tipe yang diizinkan, base64, dan ukuran sebelum menyimpan dengan nama unik.

**Manfaat:** Menerima dua sumber gambar dengan batas tipe/ukuran dan path hasil yang konsisten.

**Kegunaan dalam aplikasi:** Aksi add menyimpan URL relatif untuk ditampilkan kembali.

## Menormalkan tanggal dan waktu (baris 149–157)

```php
function normalizeDateTime(?string $value): ?string
{
    if ($value === null || trim($value) === '') {
        return null;
    }
    $value = str_replace('T', ' ', $value);
    $ts = strtotime($value);
    return $ts === false ? null : date('Y-m-d H:i:s', $ts);
}
```

**Fungsi:** Mengubah nilai datetime-local menjadi format MySQL atau null bila kosong/tidak valid.

**Manfaat:** Penyimpanan database mendapat format tanggal yang seragam.

**Kegunaan dalam aplikasi:** Dipakai saat membuat dan mengubah pengingat.

## Memformat waktu pengingat (baris 159–172)

```php
function formatNotify(?string $datetime): string
{
    if (!$datetime) {
        return 'Tidak diatur';
    }
    $ts = strtotime($datetime);
    if (!$ts) {
        return 'Tidak diatur';
    }
    $bulan = [1 => 'Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun',
              'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'];
    return date('j', $ts) . ' ' . $bulan[(int) date('n', $ts)] . ' ' . date('Y', $ts)
        . ', ' . date('H.i', $ts);
}
```

**Fungsi:** Memeriksa waktu lalu menyusun tanggal dengan nama bulan Indonesia dan jam.

**Manfaat:** Waktu tampil lebih mudah dibaca daripada timestamp database.

**Kegunaan dalam aplikasi:** Dipakai panel detail.

## Mengelola pesan flash sekali tampil (baris 174–187)

```php
function flash(string $message, string $type = 'success'): void
{
    $_SESSION['flash'] = ['message' => $message, 'type' => $type];
}

function getFlash(): ?array
{
    if (empty($_SESSION['flash'])) {
        return null;
    }
    $flash = $_SESSION['flash'];
    unset($_SESSION['flash']);
    return $flash;
}
```

**Fungsi:** Menyimpan pesan di session dan mengambil lalu menghapusnya.

**Manfaat:** Pesan tetap muncul sesudah redirect tetapi tidak terus-menerus.

**Kegunaan dalam aplikasi:** Controller menulis hasil aksi; content menampilkannya.

---

Catatan: nomor baris merujuk pada versi sumber saat dokumen ini dibuat. Jika file sumber diedit, rentang baris dapat bergeser.
