# Penjelasan block-by-block: `style.css`

Dokumen ini menjelaskan potongan kode berdasarkan tanggung jawabnya. Setiap bagian menampilkan kode sumber terkait, lalu menjelaskan fungsi, manfaat, dan kegunaannya. Diagram Mermaid di bawah merangkum alur file ini.

## Flowchart

```mermaid
flowchart TD
 A[HTML memiliki elemen dan class] --> B[Selector CSS mencocokkan elemen]
 B --> C[Terapkan warna, ukuran, jarak, dan layout]
 C --> D{Viewport atau class keadaan}
 D --> E[Tampilan responsif dan tema yang sesuai]
 E --> Z[Hasil terlihat atau tersimpan]
```

## Reset, fokus aksesibilitas, dan dasar halaman (baris 1–19)

```css
* { margin: 0; padding: 0; box-sizing: border-box; }

:focus-visible { outline: 3px solid #3182ce; outline-offset: 2px; }

.sr-only {
  position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
  overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0;
}

body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
               Oxygen, Ubuntu, Cantarell, sans-serif;
  background-color: #f4f6f8;
  color: #1a202c;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  transition: background-color 0.25s ease, color 0.25s ease;
}
```

**Fungsi:** Menyamakan box model, memberi indikator fokus, menyembunyikan teks hanya secara visual, dan mengatur font serta layout dasar body.

**Manfaat:** Tampilan lebih konsisten dan kontrol keyboard/pembaca layar lebih mudah digunakan.

**Kegunaan dalam aplikasi:** Menjadi dasar semua komponen.

## Header dan tombol tema/install (baris 21–99)

```css
/* ---------------- HEADER ---------------- */
header {
  background-color: lightseagreen;
  color: #ffffff;
  padding: 16px 20px;
  position: relative;
  text-align: center;
}

.header-content {
  display: flex;
  justify-content: center;
  align-items: center;
}

.header-content h1 {
  font-size: 1.4rem;
}

/* Styling Tombol di Mode Desktop */
.btn-theme,
.btn-install {
  position: absolute;
  right: 20px;
  top: 50%;
  transform: translateY(-50%);
  white-space: nowrap !important; /* Mencegah teks terlipat 2 baris */
  background-color: #ffffff;
  color: #1a202c;
  border: 2px solid #cbd5e0;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: bold;
  font-size: 0.85rem;
}

.btn-theme:hover,
.btn-install:hover {
  background-color: #edf2f7;
}

/* Jika tombol dibungkus di dalam div .header-actions */
.header-actions {
  position: absolute;
  right: 20px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  gap: 8px;
  align-items: center;
}

.header-actions .btn-theme,
.header-actions .btn-install {
  position: static;
  transform: none;
}

/* Mode Gelap */
body.dark-mode .btn-theme,
body.dark-mode .btn-install {
  background-color: #1e293b;
  color: #f8fafc;
  border-color: #475569;
}

/* RESPONSIVE (MOBILE) */
@media (max-width: 640px) {
  header { padding: 15px 10px; }
  .header-content { flex-direction: column; gap: 12px; }
  
  .btn-theme,
  .btn-install,
  .header-actions {
    position: static;
    transform: none;
  }
}
```

**Fungsi:** Mengatur warna header, judul, tombol, hover, header-actions, serta posisi mobile.

**Manfaat:** Kontrol utama tertata di desktop dan tidak bertabrakan pada layar kecil.

**Kegunaan dalam aplikasi:** Mendandani header HTML pada index.php.

## Kerangka konten aplikasi (baris 101–109)

```css
/* ---------------- LAYOUT ---------------- */
.app-shell {
  display: flex;
  flex: 1;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  align-items: stretch;
}
```

**Fungsi:** Menata app-shell sebagai flex container dengan lebar maksimal dan perataan tengah.

**Manfaat:** Menjaga aplikasi memiliki lebar baca yang nyaman di layar lebar.

**Kegunaan dalam aplikasi:** Membungkus sidebar dan main.

## Sidebar, menu, dan pemilih pengguna (baris 111–158)

```css
/* ---------------- SIDEBAR / MENUBAR ---------------- */
.sidebar {
  width: 250px;
  flex-shrink: 0;
  background-color: #ffffff;
  border-right: 1px solid #cbd5e0;
  padding: 20px 16px;
  display: flex;
  flex-direction: column;
  gap: 22px;
  transition: background-color 0.25s ease, border-color 0.25s ease;
}

.brand { font-weight: 800; font-size: 1.1rem; color: lightseagreen; }
.brand small {
  display: block; font-weight: 400; font-size: 0.72rem;
  color: #718096; margin-top: 2px;
}

.menu-list { list-style: none; display: flex; flex-direction: column; gap: 6px; }

.menu-link {
  display: flex; align-items: center; gap: 8px;
  padding: 10px 12px; border-radius: 6px;
  text-decoration: none; color: #2d3748;
  font-weight: 600; font-size: 0.95rem;
  border: 1px solid transparent;
  transition: background-color 0.15s ease;
}
.menu-link:hover { background-color: #edf2f7; }
.menu-link.active {
  background-color: lightseagreen; color: #ffffff; border-color: #0f766e;
}

.user-switcher { display: flex; flex-direction: column; gap: 6px; }
.user-switcher label {
  font-size: 0.72rem; font-weight: 700; color: #718096;
  text-transform: uppercase; letter-spacing: 0.04em;
}
.user-switcher select {
  width: 100%; padding: 8px 10px;
  border: 1px solid #a0aec0; border-radius: 4px;
  font-family: inherit; font-size: 0.9rem;
  background-color: #ffffff; color: #1a202c;
}

.sidebar-user { font-size: 0.82rem; color: #4a5568; line-height: 1.5; }
.sidebar-user strong { color: lightseagreen; }
```

**Fungsi:** Mendandani panel sidebar, brand, link navigasi, dropdown pengguna, hover, dan user aktif.

**Manfaat:** Navigasi jelas dan konsisten dengan identitas tema.

**Kegunaan dalam aplikasi:** Selector berasal dari menubar.php.

## Panel konten utama (baris 160–185)

```css
/* ---------------- MAIN CONTAINER ---------------- */
.container {
  display: flex;
  gap: 20px;
  padding: 20px;
  flex: 1;
  min-width: 0;
}

.panelLeft, .panelRight {
  background-color: #ffffff;
  border: 1px solid #cbd5e0;
  border-radius: 8px;
  padding: 20px;
  flex: 1;
  min-width: 0;
  transition: background-color 0.25s ease, border-color 0.25s ease;
}

h2 {
  font-size: 1.2rem;
  margin-bottom: 15px;
  color: #1a365d;
  border-bottom: 2px solid #e2e8f0;
  padding-bottom: 8px;
}
```

**Fungsi:** Menyusun panel daftar dan detail berdampingan, memberi padding, border, radius, dan gaya heading.

**Manfaat:** Membuat hirarki visual dua kolom dan panel mudah dibedakan.

**Kegunaan dalam aplikasi:** Selector dipakai oleh container/content.php.

## Pesan flash (baris 187–193)

```css
/* ---------------- FLASH ---------------- */
.flash {
  padding: 10px 12px; border-radius: 6px; font-size: 0.88rem;
  margin-bottom: 14px; border: 1px solid transparent;
}
.flash.success { background-color: #dcfce7; border-color: #86efac; color: #166534; }
.flash.error   { background-color: #fee2e2; border-color: #fca5a5; color: #991b1b; }
```

**Fungsi:** Menetapkan bentuk dasar pesan dan warna berbeda untuk success/error.

**Manfaat:** Hasil aksi mudah dikenali secara sekilas.

**Kegunaan dalam aplikasi:** Diterapkan ke elemen `.flash` dari content.php.

## Form dan field input (baris 195–230)

```css
/* ---------------- FORM ---------------- */
.form-todo { display: flex; flex-direction: column; gap: 12px; margin-bottom: 20px; }
.form-group { display: flex; flex-direction: column; gap: 4px; }
.form-group label { font-weight: 600; font-size: 0.9rem; }

.required { color: #e53e3e; }
.help-text { font-size: 0.75rem; color: #718096; }

.form-todo input,
.form-todo textarea,
.form-todo select,
.edit-group input,
.edit-group textarea,
.edit-group select {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #a0aec0;
  border-radius: 4px;
  font-family: inherit;
  font-size: 0.9rem;
  background-color: #ffffff;
  color: #1a202c;
}

.form-group.checkbox-group,
.edit-group.checkbox-group {
  flex-direction: row;
  align-items: center;
  gap: 8px;
}
.form-group.checkbox-group label,
.edit-group.checkbox-group label { font-weight: 500; font-size: 0.9rem; }
.form-group.checkbox-group input[type="checkbox"],
.edit-group.checkbox-group input[type="checkbox"] {
  width: 18px; height: 18px; padding: 0; flex-shrink: 0; cursor: pointer;
}
```

**Fungsi:** Mengatur layout vertikal form, label, input, textarea, select, checkbox, teks bantuan, dan tanda wajib.

**Manfaat:** Field konsisten dan label/input mudah dipindai.

**Kegunaan dalam aplikasi:** Mendandani form tambah dan edit.

## Lampiran dan pratinjau kamera (baris 232–249)

```css
/* ---------------- CAMERA ---------------- */
.camera-section {
  border: 1px dashed #cbd5e0;
  padding: 12px;
  border-radius: 6px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.camera-section legend { font-weight: bold; font-size: 0.85rem; padding: 0 4px; }

.camera-preview-wrapper video,
.camera-preview-wrapper img {
  width: 100%; max-height: 200px; object-fit: cover;
  border-radius: 4px; border: 1px solid #e2e8f0;
}

.camera-controls { display: flex; gap: 8px; flex-wrap: wrap; }
```

**Fungsi:** Membingkai fieldset kamera, legend, ukuran video/gambar preview, dan tombol kamera.

**Manfaat:** Pratinjau gambar tidak mendominasi panel dan kontrol dapat membungkus.

**Kegunaan dalam aplikasi:** Diterapkan pada fasilitas kamera di content.php.

## Gaya tombol dan state hover (baris 251–273)

```css
/* ---------------- BUTTONS ---------------- */
.btn-submit {
  padding: 10px; background-color: lightseagreen; color: #ffffff;
  border: none; border-radius: 4px; cursor: pointer; font-weight: bold;
}
.btn-submit:hover { background-color: #0f766e; }

.btn-secondary {
  padding: 6px 12px; background-color: #e2e8f0; color: #2d3748;
  border: 1px solid #cbd5e0; border-radius: 4px; cursor: pointer;
}

.btn-action {
  border: none; padding: 6px 10px; border-radius: 4px;
  font-size: 0.75rem; font-weight: 600; cursor: pointer;
  text-decoration: none; display: inline-block; line-height: 1.5;
}

.btn-edit   { background-color: #e2e8f0; color: #2d3748; }
.btn-edit:hover { background-color: #cbd5e0; }

.btn-delete { background-color: #fed7d7; color: #9b2c2c; }
.btn-delete:hover { background-color: #feb2b2; }
```

**Fungsi:** Membedakan tombol submit, sekunder, edit, dan hapus dengan warna, ukuran, serta cursor.

**Manfaat:** Jenis aksi dapat dikenali tanpa membaca seluruh label.

**Kegunaan dalam aplikasi:** Kelas dipakai pada form dan daftar.

## Daftar dan item aktivitas (baris 275–316)

```css
/* ---------------- LIST ---------------- */
.list-aktivitas { list-style: none; }

.item-empty {
  padding: 12px; text-align: center; color: #718096; font-style: italic;
}

.item {
  display: flex; align-items: center; justify-content: space-between;
  gap: 10px; padding: 10px;
  border: 1px solid #e2e8f0; border-radius: 4px;
  margin-bottom: 8px; background-color: #fafafa;
  transition: all 0.2s ease;
}

.item.selected { border-color: #2b6cb0; background-color: #ebf8ff; font-weight: bold; }

.item-left {
  display: flex; align-items: center; gap: 10px;
  flex: 1; overflow: hidden; flex-wrap: wrap;
}

.toggle-form { display: inline-flex; align-items: center; }
.toggle-form input[type="checkbox"] {
  width: 18px; height: 18px; cursor: pointer; accent-color: lightseagreen;
}

.item-title {
  word-break: break-word; cursor: pointer;
  text-decoration: none; color: inherit; font-weight: 600;
}
.item-title:hover { text-decoration: underline; }

.item.completed .item-title { text-decoration: line-through; color: #718096; }

.item-actions { display: flex; gap: 6px; align-items: center; }
.item-actions form { display: flex; }

.badge-owner {
  font-size: 0.68rem; background-color: #e0f2fe; color: #075985;
  padding: 2px 7px; border-radius: 999px; white-space: nowrap;
}
```

**Fungsi:** Mengatur empty state, baris todo, pilihan aktif, checkbox, judul selesai, tombol aksi, dan badge pemilik.

**Manfaat:** Status serta pilihan item terlihat jelas, judul panjang dapat membungkus.

**Kegunaan dalam aplikasi:** Diterapkan ke list todo Personal/Shared.

## Panel detail (baris 318–342)

```css
/* ---------------- DETAIL ---------------- */
.isi-detail p { margin-bottom: 10px; font-size: 0.95rem; }

.status-in-progress {
  color: #15803d; background-color: #dcfce7;
  padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 0.85rem;
}
.status-completed {
  color: #1d4ed8; background-color: #dbeafe;
  padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 0.85rem;
}

.kotak-catatan {
  background-color: #f7fafc; border: 1px solid #e2e8f0;
  border-radius: 4px; padding: 10px; font-size: 0.9rem;
  line-height: 1.4; color: #2d3748; white-space: pre-line;
  margin-bottom: 15px;
}

.detail-image-container img {
  width: 100%; max-height: 220px; object-fit: cover;
  border-radius: 6px; border: 1px solid #cbd5e0; margin-top: 6px;
}

.text-muted { color: #718096; font-size: 0.85rem; }
```

**Fungsi:** Mengatur jarak teks detail, warna badge status, kotak catatan, ukuran gambar, dan teks muted.

**Manfaat:** Status dan lampiran mudah dibaca dalam panel kanan.

**Kegunaan dalam aplikasi:** Dipakai tampilan detail di content.php.

## Form edit (baris 344–358)

```css
/* ---------------- EDIT FORM ---------------- */
.form-edit { display: flex; flex-direction: column; gap: 12px; }
.edit-actions { display: flex; gap: 8px; margin-top: 5px; }

.btn-save {
  flex: 1; padding: 8px 12px; background-color: #2b6cb0; color: #ffffff;
  border: none; border-radius: 4px; font-weight: bold; cursor: pointer;
}
.btn-save:hover { background-color: #205081; }

.btn-cancel {
  padding: 8px 12px; background-color: #e2e8f0; color: #4a5568;
  border: 1px solid #cbd5e0; border-radius: 4px; cursor: pointer;
  text-decoration: none; text-align: center; display: inline-block;
}
```

**Fungsi:** Menyusun field editor dan tombol simpan/batal.

**Manfaat:** Aksi utama dan pembatalan mudah dibedakan.

**Kegunaan dalam aplikasi:** Diterapkan saat editMode aktif.

## Footer (baris 360–364)

```css
/* ---------------- FOOTER ---------------- */
footer {
  text-align: center; padding: 15px; background-color: #e2e8f0;
  font-size: 0.85rem; color: #4a5568;
}
```

**Fungsi:** Mengatur perataan, padding, warna latar, font, dan warna teks footer.

**Manfaat:** Footer tetap terpisah dari isi utama.

**Kegunaan dalam aplikasi:** Bagian bawah halaman.

## Palet mode gelap (baris 366–420)

```css
/* ================= DARK MODE ================= */
body.dark-mode { background-color: #0f172a; color: #f8fafc; }

body.dark-mode .btn-theme {
  background-color: #1e293b; color: #f8fafc; border-color: #475569;
}
body.dark-mode .sidebar {
  background-color: #1e293b; border-right-color: #334155;
}
body.dark-mode .brand { color: #5eead4; }
body.dark-mode .brand small { color: #94a3b8; }

body.dark-mode .menu-link { color: #e2e8f0; }
body.dark-mode .menu-link:hover { background-color: #334155; }
body.dark-mode .menu-link.active { background-color: lightseagreen; color: #ffffff; }

body.dark-mode .user-switcher select {
  background-color: #0f172a; border-color: #475569; color: #f8fafc;
}
body.dark-mode .sidebar-user { color: #94a3b8; }
body.dark-mode .sidebar-user strong { color: #5eead4; }

body.dark-mode .panelLeft,
body.dark-mode .panelRight { background-color: #1e293b; border-color: #334155; }

body.dark-mode h2 { color: #60a5fa; border-bottom-color: #334155; }

body.dark-mode .form-todo input,
body.dark-mode .form-todo textarea,
body.dark-mode .form-todo select,
body.dark-mode .edit-group input,
body.dark-mode .edit-group textarea,
body.dark-mode .edit-group select {
  background-color: #0f172a; border-color: #475569; color: #f8fafc;
}

body.dark-mode .item { background-color: #0f172a; border-color: #334155; }
body.dark-mode .item.selected { border-color: #3b82f6; background-color: #1e3a8a; }

body.dark-mode .btn-edit { background-color: #475569; color: #f8fafc; }
body.dark-mode .btn-delete { background-color: #7f1d1d; color: #fef2f2; }

body.dark-mode .kotak-catatan {
  background-color: #0f172a; border-color: #334155; color: #e2e8f0;
}

body.dark-mode .status-in-progress { background-color: #14532d; color: #bbf7d0; }
body.dark-mode .status-completed { background-color: #1e3a8a; color: #bfdbfe; }

body.dark-mode .flash.success { background-color: #14532d; border-color: #166534; color: #bbf7d0; }
body.dark-mode .flash.error   { background-color: #7f1d1d; border-color: #991b1b; color: #fecaca; }

body.dark-mode .badge-owner { background-color: #0c4a6e; color: #bae6fd; }

body.dark-mode footer { background-color: #0f172a; color: #94a3b8; }
```

**Fungsi:** Mengganti warna body, sidebar, navigasi, panel, field, daftar, tombol, catatan, badge, flash, dan footer saat body memiliki kelas dark-mode.

**Manfaat:** Kontras disesuaikan pada tema gelap tanpa mengubah struktur HTML.

**Kegunaan dalam aplikasi:** Kelas diaktifkan oleh assets/script.js dan disimpan di localStorage.

## Responsivitas sidebar dan panel (baris 422–440)

```css
/* ================= RESPONSIVE ================= */
@media (max-width: 900px) {
  .app-shell { flex-direction: column; }
  .sidebar {
    width: 100%; border-right: none; border-bottom: 1px solid #cbd5e0;
    flex-direction: row; flex-wrap: wrap; align-items: center; gap: 14px;
  }
  body.dark-mode .sidebar { border-bottom-color: #334155; }
  .menu-list { flex-direction: row; flex-wrap: wrap; flex: 1; }
  .menu-link { flex: 1 1 auto; justify-content: center; }
  .user-switcher { flex: 1 1 200px; }
}

@media (max-width: 640px) {
  header { padding: 15px 10px; }
  .header-content { flex-direction: column; gap: 12px; }
  .btn-theme { position: static; transform: none; }
  .container { flex-direction: column; padding: 15px; }
}
```

**Fungsi:** Pada breakpoint 900px sidebar berpindah ke atas dan menu menjadi horizontal; pada 640px header serta panel ditumpuk.

**Manfaat:** Konten tetap dapat dibaca pada tablet dan ponsel.

**Kegunaan dalam aplikasi:** Browser memilih aturan berdasarkan lebar viewport.

## Aturan tambahan tombol install (baris 442–481)

```css
.header-actions {
  position: absolute;
  right: 20px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  gap: 8px;
  align-items: center;
}

.btn-install {
  background-color: #ffffff;
  color: #0f766e;
  border: 2px solid #cbd5e0;
  padding: 8px 14px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: bold;
  font-size: 0.85rem;
  transition: background-color 0.2s ease;
}

.btn-install:hover {
  background-color: #edf2f7;
}

body.dark-mode .btn-install {
  background-color: #1e293b;
  color: #5eead4;
  border-color: #475569;
}

@media (max-width: 640px) {
  .header-actions {
    position: static;
    transform: none;
    margin-top: 10px;
    justify-content: center;
  }
}
```

**Fungsi:** Menata ulang header-actions dan tombol install, termasuk warna dark mode serta posisi mobile.

**Manfaat:** Mendukung tombol instalasi yang ditambahkan ke header.

**Kegunaan dalam aplikasi:** Digunakan oleh event PWA di script.js.

---

Catatan: nomor baris merujuk pada versi sumber saat dokumen ini dibuat. Jika file sumber diedit, rentang baris dapat bergeser.
