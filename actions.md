# Penjelasan block-by-block: `actions.php`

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

## Membatasi pemrosesan ke request POST (baris 1–14)

```php
<?php
/**
 * actions.php — Handler seluruh POST (pola Post/Redirect/Get)
 * Di-include paling atas oleh index.php sebelum output apa pun.
 */

if (($_SERVER['REQUEST_METHOD'] ?? '') !== 'POST') {
    return;
}

$action   = $_POST['action'] ?? '';
$view     = in_array($_POST['view'] ?? '', ['personal', 'shared'], true)
            ? $_POST['view'] : 'personal';
$redirect = 'index.php?view=' . $view;
```

**Fungsi:** Mengabaikan request yang bukan POST, membaca action dan view, lalu menyiapkan URL redirect.

**Manfaat:** Request baca halaman tidak menjalankan aksi tulis, dan view redirect dibatasi ke dua nilai valid.

**Kegunaan dalam aplikasi:** Menjadi gerbang untuk seluruh form yang dikirim ke index.php.

## Mengganti pengguna aktif (baris 16–30)

```php
switch ($action) {

    /* ---------- Ganti pengguna aktif ---------- */
    case 'switch_user':
        $uid = (int) ($_POST['user_id'] ?? 0);
        if ($uid > 0) {
            $stmt = $pdo->prepare("SELECT id FROM users WHERE id = ?");
            $stmt->execute([$uid]);
            if ($stmt->fetch()) {
                $_SESSION['user_id'] = $uid;
                flash('Pengguna aktif berhasil diganti.');
            }
        }
        header('Location: index.php?view=' . $view);
        exit;
```

**Fungsi:** Memeriksa ID pengguna, memastikan record ada, memperbarui session, memberi flash, lalu redirect.

**Manfaat:** Session tidak diisi ID sembarang yang tidak terdaftar.

**Kegunaan dalam aplikasi:** Menangani dropdown pengguna pada menu samping.

## Membuat aktivitas baru (baris 32–49)

```php
    /* ---------- CREATE ---------- */
    case 'add':
        $title  = trim($_POST['title'] ?? '');
        $desc   = trim($_POST['description'] ?? '');
        $notify = normalizeDateTime($_POST['notify_time'] ?? null);
        $shared = isset($_POST['is_shared']) ? 1 : 0;

        if ($title === '') {
            flash('Judul aktivitas wajib diisi.', 'error');
            break;
        }

        $imagePath = handleImageUpload(); // file handling
        $newId = createTodo($pdo, $currentUserId, $title, $desc, $notify, $imagePath, $shared);

        flash('Aktivitas baru berhasil ditambahkan.');
        $redirect .= '&id=' . $newId;
        break;
```

**Fungsi:** Membersihkan input, menormalkan waktu, membaca status Shared, memvalidasi judul, menyimpan lampiran dan membuat record.

**Manfaat:** Validasi dan penyimpanan dilakukan di server; ID baru dipakai untuk membuka aktivitas yang baru dibuat.

**Kegunaan dalam aplikasi:** Memproses form tambah aktivitas.

## Memperbarui aktivitas (baris 51–83)

```php
    /* ---------- UPDATE ---------- */
    case 'update':
        $id   = (int) ($_POST['id'] ?? 0);
        $todo = $id > 0 ? getTodoById($pdo, $id) : null;

        if (!$todo) {
            flash('Aktivitas tidak ditemukan.', 'error');
            break;
        }
        if ((int) $todo['user_id'] !== $currentUserId) {
            flash('Anda tidak berhak mengubah aktivitas ini.', 'error');
            $redirect .= '&id=' . $id;
            break;
        }

        $title = trim($_POST['title'] ?? '');
        if ($title === '') {
            flash('Judul tidak boleh kosong.', 'error');
            $redirect .= '&id=' . $id . '&edit=1';
            break;
        }

        updateTodo($pdo, $id, [
            'title'        => $title,
            'description'  => trim($_POST['description'] ?? ''),
            'notify_time'  => normalizeDateTime($_POST['notify_time'] ?? null),
            'is_completed' => ($_POST['is_completed'] ?? '0') === '1' ? 1 : 0,
            'is_shared'    => isset($_POST['is_shared']) ? 1 : 0,
        ]);

        flash('Aktivitas berhasil diperbarui.');
        $redirect .= '&id=' . $id;
        break;
```

**Fungsi:** Memuat todo, memastikan keberadaan dan kepemilikan, memvalidasi judul, lalu mengirim semua nilai yang dapat diubah ke fungsi update.

**Manfaat:** Pengguna lain tidak dapat mengubah detail tugas yang bukan miliknya melalui aksi ini.

**Kegunaan dalam aplikasi:** Memproses form edit dari panel detail.

## Menghapus aktivitas (baris 85–101)

```php
    /* ---------- DELETE ---------- */
    case 'delete':
        $id   = (int) ($_POST['id'] ?? 0);
        $todo = $id > 0 ? getTodoById($pdo, $id) : null;

        if (!$todo) {
            flash('Aktivitas tidak ditemukan.', 'error');
            break;
        }
        if ((int) $todo['user_id'] !== $currentUserId) {
            flash('Anda tidak berhak menghapus aktivitas ini.', 'error');
            break;
        }

        deleteTodoWithImage($pdo, $id); // hapus juga file gambarnya
        flash('Aktivitas berhasil dihapus.');
        break;
```

**Fungsi:** Memastikan todo ada dan dimiliki pengguna aktif, menghapus record beserta gambar terkait, lalu menyimpan pesan.

**Manfaat:** File lampiran tidak tertinggal saat tugas dihapus.

**Kegunaan dalam aplikasi:** Menangani tombol hapus pada daftar.

## Mengubah status selesai (baris 103–125)

```php
    /* ---------- TOGGLE STATUS ---------- */
    case 'toggle':
        $id   = (int) ($_POST['id'] ?? 0);
        $todo = $id > 0 ? getTodoById($pdo, $id) : null;

        if ($todo) {
            $isOwner = (int) $todo['user_id'] === $currentUserId;
            $isShared = (int) $todo['is_shared'] === 1;

            // Pemilik bebas toggle; anggota lain boleh toggle todo Shared
            if ($isOwner || $isShared) {
                toggleTodo($pdo, $id);
                flash('Status aktivitas diperbarui.');
            } else {
                flash('Anda tidak berhak mengubah aktivitas ini.', 'error');
            }
            $redirect .= '&id=' . $id;
        }
        break;

    default:
        break;
}
```

**Fungsi:** Mengecek pemilik dan status Shared; pemilik atau siapa pun pada daftar Shared boleh toggle.

**Manfaat:** Aturan akses status sesuai perilaku kolaborasi yang dirancang.

**Kegunaan dalam aplikasi:** Menangani checkbox selesai/belum selesai di daftar.

## Menyelesaikan pola POST/Redirect/GET (baris 127–128)

```php
header('Location: ' . $redirect);
exit;
```

**Fungsi:** Mengirim redirect ke halaman yang sesuai dan menghentikan skrip.

**Manfaat:** Refresh halaman tidak mengirim ulang operasi POST.

**Kegunaan dalam aplikasi:** Mengembalikan pengguna ke daftar setelah aksi.

---

Catatan: nomor baris merujuk pada versi sumber saat dokumen ini dibuat. Jika file sumber diedit, rentang baris dapat bergeser.
