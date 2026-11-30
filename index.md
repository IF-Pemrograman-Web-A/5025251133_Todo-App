# Penjelasan block-by-block: `index.php`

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

## Memuat fondasi aplikasi (baris 1–4)

```php
<?php
require_once __DIR__ . '/config.php';
require_once __DIR__ . '/functions.php';
require_once __DIR__ . '/actions.php';
```

**Fungsi:** Memasukkan konfigurasi, fungsi database, dan pemroses form sebelum halaman menghasilkan HTML.

**Manfaat:** Memisahkan tanggung jawab dan menjaga redirect POST tetap bisa dikirim sebelum output.

**Kegunaan dalam aplikasi:** Menyiapkan koneksi serta fungsi yang dipakai oleh semua bagian index.

## Memvalidasi mode tampilan (baris 6–9)

```php
$view = $_GET['view'] ?? 'personal';
if (!in_array($view, ['personal', 'shared'], true)) {
    $view = 'personal';
}
```

**Fungsi:** Membaca parameter view dan hanya mengizinkan personal atau shared.

**Manfaat:** URL tidak dapat memilih mode yang tidak dikenali.

**Kegunaan dalam aplikasi:** Menentukan daftar aktivitas yang akan dimuat.

## Memastikan pengguna aktif tersedia (baris 11–18)

```php
$users       = getUsers($pdo);
$currentUser = getCurrentUser($pdo, $currentUserId);

if (!$currentUser && !empty($users)) {
    $currentUserId       = (int) $users[0]['id'];
    $_SESSION['user_id'] = $currentUserId;
    $currentUser         = $users[0];
}
```

**Fungsi:** Mengambil daftar pengguna dan pengguna session; bila tidak valid, memilih pengguna pertama.

**Manfaat:** Halaman tetap memiliki identitas aktif yang valid selama data pengguna tersedia.

**Kegunaan dalam aplikasi:** Menampilkan nama pengguna dan menentukan kepemilikan aktivitas.

## Memuat dan memilih aktivitas (baris 20–39)

```php
$todos = getTodos($pdo, $currentUserId, $view);

$selectedId = isset($_GET['id']) ? (int) $_GET['id'] : null;
$todoIds    = array_map(static fn($t) => (int) $t['id'], $todos);

if ($selectedId === null || !in_array($selectedId, $todoIds, true)) {
    $selectedId = !empty($todoIds) ? $todoIds[0] : null;
}

$selectedTodo = null;
foreach ($todos as $t) {
    if ((int) $t['id'] === $selectedId) {
        $selectedTodo = $t;
        break;
    }
}

$editMode = isset($_GET['edit'])
    && $selectedTodo
    && (int) $selectedTodo['user_id'] === $currentUserId;
```

**Fungsi:** Mengambil todo sesuai view, memvalidasi ID pilihan, memilih todo pertama sebagai default, lalu mengecek hak untuk membuka mode edit.

**Manfaat:** Panel detail selalu diarahkan ke aktivitas yang berada dalam daftar aktif dan mode edit dibatasi pada pemilik.

**Kegunaan dalam aplikasi:** Menyiapkan `$todos`, `$selectedTodo`, dan `$editMode` untuk template.

## Menyusun data untuk notifikasi browser (baris 41–50)

```php
$todosForJs = array_map(static function ($t) {
    return [
        'id'         => (int) $t['id'],
        'title'      => $t['title'],
        'desc'       => $t['description'] ?? '',
        'notifyTime' => $t['notify_time']
            ? date('c', strtotime($t['notify_time']))
            : '',
    ];
}, $todos);
```

**Fungsi:** Memetakan setiap todo ke ID, judul, catatan, dan waktu ISO yang dipakai JavaScript.

**Manfaat:** Browser menerima hanya data yang dibutuhkan fitur notifikasi.

**Kegunaan dalam aplikasi:** Mengisi `window.__TODOS__` di bagian HTML.

## Membangun metadata dan head HTML (baris 52–65)

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#20b2aa">
  <title>To Do List Organizational Edition</title>

  <!-- PWA Manifest & Icons -->
  <link rel="manifest" href="manifest.json">
  <link rel="apple-touch-icon" href="assets/icons/icon-192x192.png">

  <link rel="stylesheet" href="assets/style.css">
</head>
```

**Fungsi:** Mendefinisikan dokumen Indonesia, viewport, warna tema, judul, manifest, ikon, dan stylesheet.

**Manfaat:** Mendukung tampilan lintas perangkat serta metadata instalasi PWA.

**Kegunaan dalam aplikasi:** Browser membaca pengaturan halaman sebelum merender isi.

## Membuat header dan kontrol global (baris 66–96)

```html
<body>

  <header role="banner">
    <div class="header-content">
      <h1 id="appTitle">( ͡° ͜ʖ ͡°) - To Do List - ( ͡° ͜ʖ ͡°)</h1>
      
      <div class="header-actions">
        <!-- Tombol Install PWA -->
        <button
          id="pwaInstallBtn"
          type="button"
          class="btn-install"
          hidden
          aria-label="Install Aplikasi PWA"
        >
          📲 Install App
        </button>

        <!-- Tombol Dark Mode -->
        <button
          id="themeToggleBtn"
          type="button"
          class="btn-theme"
          aria-pressed="false"
          aria-label="Beralih ke Mode Gelap"
        >
          To Dark Mode
        </button>
      </div>
    </div>
  </header>
```

**Fungsi:** Menampilkan judul aplikasi, tombol instalasi PWA, dan tombol tema.

**Manfaat:** Aksi global tersedia di area yang konsisten dan tombol memiliki label aksesibilitas.

**Kegunaan dalam aplikasi:** JavaScript mencari tombol melalui ID untuk menambahkan interaksi.

## Merakit kerangka halaman (baris 100–112)

```html
  <div class="app-shell">
    <?php require __DIR__ . '/menubar.php'; ?>

    <main class="container" role="main">
      <?php require __DIR__ . '/content.php'; ?>
    </main>
  </div>

  <footer role="contentinfo">
    <p>&copy; Garda Putra Brahmantya | 5025251133 Organizational Todo App (PHP + MySQL)</p>
  </footer>

  <div id="srAnnouncement" class="sr-only" aria-live="polite" aria-atomic="true"></div>
```

**Fungsi:** Memasukkan sidebar dan konten utama, lalu menampilkan footer dan area pengumuman screen reader.

**Manfaat:** Struktur halaman terbagi menjadi navigasi, konten, dan informasi aksesibilitas.

**Kegunaan dalam aplikasi:** `menubar.php` dan `content.php` merender isi sesuai variabel yang sudah disiapkan.

## Menghubungkan data PHP dengan JavaScript (baris 114–122)

```html
  <script>
    window.__TODOS__ = <?= json_encode(
        $todosForJs,
        JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT
    ) ?>;
  </script>
  <script src="assets/script.js"></script>
</body>
</html>
```

**Fungsi:** Mengubah data todo menjadi JSON aman dan memuat file script.

**Manfaat:** Fitur browser dapat menjadwalkan notifikasi tanpa mengambil data ulang dari server.

**Kegunaan dalam aplikasi:** `assets/script.js` memakai `window.__TODOS__` untuk pengingat.

---

Catatan: nomor baris merujuk pada versi sumber saat dokumen ini dibuat. Jika file sumber diedit, rentang baris dapat bergeser.
