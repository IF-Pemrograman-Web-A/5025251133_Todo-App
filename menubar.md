# Penjelasan block-by-block: `menubar.php`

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

## Sidebar dan identitas aplikasi (baris 1–8)

```php
<aside class="sidebar" aria-labelledby="sidebarHeading">
  <h2 id="sidebarHeading" class="sr-only">Menu Navigasi</h2>

  <div class="brand">
    ( ͡° ͜ʖ ͡°) Todo
    <small>Organizational Edition</small>
  </div>

```

**Fungsi:** Membuat landmark navigasi samping, heading aksesibilitas tersembunyi, dan brand.

**Manfaat:** Navigasi dikenali pembaca layar dan identitas aplikasi selalu terlihat.

**Kegunaan dalam aplikasi:** Kerangka kiri aplikasi.

## Navigasi Personal dan Shared (baris 9–26)

```php
  <nav aria-label="Menu Utama">
    <ul class="menu-list">
      <li>
        <a class="menu-link <?= $view === 'personal' ? 'active' : '' ?>"
           href="index.php?view=personal"
           <?= $view === 'personal' ? 'aria-current="page"' : '' ?>>
          Personal
        </a>
      </li>
      <li>
        <a class="menu-link <?= $view === 'shared' ? 'active' : '' ?>"
           href="index.php?view=shared"
           <?= $view === 'shared' ? 'aria-current="page"' : '' ?>>
          Shared
        </a>
      </li>
    </ul>
  </nav>
```

**Fungsi:** Menampilkan dua tautan, memberi kelas active serta aria-current pada halaman terpilih.

**Manfaat:** Mode aktif mudah dibedakan secara visual dan semantik.

**Kegunaan dalam aplikasi:** Mengganti sumber daftar yang dimuat index.

## Pemilih pengguna aktif (baris 28–41)

```php
  <form method="post" action="index.php" class="user-switcher">
    <input type="hidden" name="action" value="switch_user">
    <input type="hidden" name="view" value="<?= e($view) ?>">
    <label for="userSelect">Pengguna Aktif</label>
    <select id="userSelect" name="user_id" onchange="this.form.submit()">
      <?php foreach ($users as $u): ?>
        <option value="<?= (int) $u['id'] ?>"
          <?= (int) $u['id'] === $currentUserId ? 'selected' : '' ?>>
          <?= e($u['display_name']) ?>
        </option>
      <?php endforeach; ?>
    </select>
    <noscript><button type="submit" class="btn-secondary">Ganti Pengguna</button></noscript>
  </form>
```

**Fungsi:** Mengirim action switch_user beserta ID pilihan dan view saat dropdown berubah; menyediakan tombol tanpa JavaScript.

**Manfaat:** Pergantian identitas tetap tersedia dengan atau tanpa JavaScript.

**Kegunaan dalam aplikasi:** actions.php menyimpan pilihan ke session.

## Menampilkan nama pengguna (baris 43–47)

```php
  <div class="sidebar-user">
    Masuk sebagai<br>
    <strong><?= e($currentUser['display_name'] ?? 'Tidak diketahui') ?></strong>
  </div>
</aside>
```

**Fungsi:** Menampilkan display name pengguna aktif atau teks fallback.

**Manfaat:** Pengguna tahu identitas yang sedang dipakai.

**Kegunaan dalam aplikasi:** Informasi status pada sidebar.

---

Catatan: nomor baris merujuk pada versi sumber saat dokumen ini dibuat. Jika file sumber diedit, rentang baris dapat bergeser.
