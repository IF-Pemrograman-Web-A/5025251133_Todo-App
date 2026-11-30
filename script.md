# Penjelasan block-by-block: `script.js`

Dokumen ini menjelaskan potongan kode berdasarkan tanggung jawabnya. Setiap bagian menampilkan kode sumber terkait, lalu menjelaskan fungsi, manfaat, dan kegunaannya. Diagram Mermaid di bawah merangkum alur file ini.

## Flowchart

```mermaid
flowchart TD
 A[JavaScript dimuat] --> B[Ambil elemen dan siapkan state]
 B --> C[Pasang event listener dan inisialisasi fitur]
 C --> D{Aksi pengguna atau browser}
 D --> E[Kamera, gambar, status, tema, notifikasi, PWA]
 E --> Z[Hasil terlihat atau tersimpan]
```

## Ruang lingkup dan referensi elemen (baris 1–18)

```js
(function () {
  "use strict";

  const themeToggleBtn       = document.getElementById("themeToggleBtn");
  const srAnnouncement       = document.getElementById("srAnnouncement");

  const cameraVideo          = document.getElementById("cameraVideo");
  const cameraCanvas         = document.getElementById("cameraCanvas");
  const capturedImagePreview = document.getElementById("capturedImagePreview");
  const btnStartCamera       = document.getElementById("btnStartCamera");
  const btnCapture           = document.getElementById("btnCapture");
  const btnClearImage        = document.getElementById("btnClearImage");
  const imageDataInput       = document.getElementById("imageData");
  const fileInput            = document.getElementById("todoInputFile");

  let mediaStream = null;
  let objectUrl   = null;

```

**Fungsi:** Membungkus kode dalam IIFE strict mode, mengambil elemen DOM, dan menyiapkan state kamera/object URL.

**Manfaat:** Menghindari variabel global yang tidak perlu dan menyimpan referensi untuk fitur berikutnya.

**Kegunaan dalam aplikasi:** Fondasi fitur tema, kamera, upload, dan aksesibilitas.

## Pengumuman screen reader (baris 19–23)

```js
  function announceToSR(message) {
    if (!srAnnouncement) return;
    srAnnouncement.textContent = "";
    window.setTimeout(function () { srAnnouncement.textContent = message; }, 60);
  }
```

**Fungsi:** Memperbarui area aria-live setelah jeda singkat.

**Manfaat:** Perubahan UI penting dapat diumumkan teknologi bantu.

**Kegunaan dalam aplikasi:** Dipanggil setelah tema, kamera, atau lampiran berubah.

## Mode terang dan gelap (baris 25–48)

```js
  function applyThemeState(isDark) {
    if (!themeToggleBtn) return;
    themeToggleBtn.textContent = isDark ? "To Light Mode" : "To Dark Mode";
    themeToggleBtn.setAttribute("aria-pressed", isDark ? "true" : "false");
    themeToggleBtn.setAttribute(
      "aria-label",
      isDark ? "Beralih ke Mode Terang" : "Beralih ke Mode Gelap"
    );
  }

  function initTheme() {
    const isDark = localStorage.getItem("theme") === "dark";
    document.body.classList.toggle("dark-mode", isDark);
    applyThemeState(isDark);
  }

  if (themeToggleBtn) {
    themeToggleBtn.addEventListener("click", function () {
      const isDark = document.body.classList.toggle("dark-mode");
      localStorage.setItem("theme", isDark ? "dark" : "light");
      applyThemeState(isDark);
      announceToSR(isDark ? "Mode Gelap diaktifkan" : "Mode Terang diaktifkan");
    });
  }
```

**Fungsi:** Menyinkronkan label tombol/ARIA, membaca preferensi localStorage, mengganti kelas dark-mode, dan menyimpan pilihan saat tombol diklik.

**Manfaat:** Preferensi tema bertahan saat halaman dibuka ulang dan status tombol terkomunikasikan.

**Kegunaan dalam aplikasi:** Menghubungkan tombol di header dengan aturan CSS dark mode.

## Membuka dan menghentikan kamera (baris 50–79)

```js
  function stopCamera() {
    if (mediaStream) {
      mediaStream.getTracks().forEach(function (track) { track.stop(); });
      mediaStream = null;
    }
    if (cameraVideo) {
      cameraVideo.srcObject = null;
      cameraVideo.hidden = true;
    }
    if (btnCapture) btnCapture.hidden = true;
    if (btnStartCamera) btnStartCamera.hidden = false;
  }

  if (btnStartCamera && cameraVideo) {
    btnStartCamera.addEventListener("click", async function () {
      try {
        mediaStream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: "user" }
        });
        cameraVideo.srcObject = mediaStream;
        cameraVideo.hidden = false;
        if (btnCapture) btnCapture.hidden = false;
        btnStartCamera.hidden = true;
        announceToSR("Kamera diaktifkan. Tekan Ambil Foto untuk mengambil gambar.");
      } catch (err) {
        alert("Tidak dapat mengakses kamera: " + err.message);
        announceToSR("Gagal mengakses kamera.");
      }
    });
  }
```

**Fungsi:** Menghentikan track kamera serta menangani permintaan akses kamera depan dan error.

**Manfaat:** Stream kamera dilepas setelah digunakan sehingga tidak terus mengakses perangkat.

**Kegunaan dalam aplikasi:** Tombol buka kamera menampilkan stream ke elemen video.

## Mengambil foto (baris 81–99)

```js
  if (btnCapture && cameraVideo && cameraCanvas && capturedImagePreview) {
    btnCapture.addEventListener("click", function () {
      const ctx = cameraCanvas.getContext("2d");
      cameraCanvas.width  = cameraVideo.videoWidth  || 320;
      cameraCanvas.height = cameraVideo.videoHeight || 240;
      ctx.drawImage(cameraVideo, 0, 0, cameraCanvas.width, cameraCanvas.height);

      const dataUrl = cameraCanvas.toDataURL("image/jpeg", 0.85);
      if (imageDataInput) imageDataInput.value = dataUrl;

      capturedImagePreview.src = dataUrl;
      capturedImagePreview.hidden = false;
      if (btnClearImage) btnClearImage.hidden = false;
      if (fileInput) fileInput.value = "";

      stopCamera();
      announceToSR("Foto berhasil diambil dan siap dilampirkan.");
    });
  }
```

**Fungsi:** Menggambar frame video pada canvas, mengubahnya ke JPEG data URL, menampilkan preview, dan mematikan kamera.

**Manfaat:** Foto dapat dilampirkan tanpa memilih file dari galeri.

**Kegunaan dalam aplikasi:** Data URL akan diproses server oleh handleImageUpload.

## Menghapus lampiran pilihan (baris 101–114)

```js
  if (btnClearImage) {
    btnClearImage.addEventListener("click", function () {
      if (imageDataInput) imageDataInput.value = "";
      if (capturedImagePreview) {
        capturedImagePreview.src = "";
        capturedImagePreview.hidden = true;
      }
      if (fileInput) fileInput.value = "";
      if (objectUrl) { URL.revokeObjectURL(objectUrl); objectUrl = null; }
      btnClearImage.hidden = true;
      stopCamera();
      announceToSR("Lampiran gambar dihapus.");
    });
  }
```

**Fungsi:** Mengosongkan nilai gambar, menyembunyikan preview, mencabut object URL, dan mengatur ulang kontrol kamera.

**Manfaat:** Tidak mengirim lampiran lama yang sudah dibatalkan serta melepas resource browser.

**Kegunaan dalam aplikasi:** Tombol hapus foto pada form.

## Pratinjau file gambar (baris 116–133)

```js
  if (fileInput) {
    fileInput.addEventListener("change", function () {
      if (!fileInput.files || fileInput.files.length === 0) return;

      if (imageDataInput) imageDataInput.value = "";
      stopCamera();

      if (objectUrl) { URL.revokeObjectURL(objectUrl); }
      objectUrl = URL.createObjectURL(fileInput.files[0]);

      if (capturedImagePreview) {
        capturedImagePreview.src = objectUrl;
        capturedImagePreview.hidden = false;
      }
      if (btnClearImage) btnClearImage.hidden = false;
      announceToSR("Berkas gambar dipilih.");
    });
  }
```

**Fungsi:** Memastikan file ada, membersihkan data kamera, menghentikan kamera, membuat object URL, dan menampilkan pratinjau.

**Manfaat:** Pengguna dapat memeriksa file sebelum form dikirim.

**Kegunaan dalam aplikasi:** Menangani event change pada input file.

## Submit toggle dan pengumuman pesan (baris 135–142)

```js
  document.querySelectorAll(".toggle-checkbox").forEach(function (cb) {
    cb.addEventListener("change", function () {
      if (cb.form) cb.form.submit();
    });
  });

  const flash = document.querySelector(".flash");
  if (flash) announceToSR(flash.textContent.trim());
```

**Fungsi:** Mengirim form status saat checkbox berubah dan mengumumkan pesan flash.

**Manfaat:** Toggle terasa langsung tanpa tombol submit tambahan, termasuk dukungan aksesibilitas.

**Kegunaan dalam aplikasi:** Memproses perubahan status melalui request POST.

## Menampilkan notifikasi (baris 144–156)

```js
  function showNotification(todo) {
    const opts = {
      body: todo.desc || "Waktunya menyelesaikan aktivitas ini!",
      tag: "todo-" + todo.id
    };
    if (navigator.serviceWorker && navigator.serviceWorker.controller) {
      navigator.serviceWorker.ready.then(function (reg) {
        reg.showNotification("Pengingat: " + todo.title, opts);
      });
    } else if ("Notification" in window) {
      new Notification("Pengingat: " + todo.title, opts);
    }
  }
```

**Fungsi:** Membentuk isi notifikasi dan menggunakan service worker registration bila tersedia, atau Notification API langsung.

**Manfaat:** Memilih jalur notifikasi yang sesuai dukungan browser.

**Kegunaan dalam aplikasi:** Dipanggil timer pengingat.

## Menjadwalkan satu pengingat (baris 158–164)

```js
  function scheduleOne(todo) {
    if (!todo.notifyTime) return;
    const delay = new Date(todo.notifyTime).getTime() - Date.now();
    if (delay > 0 && delay < 2147483647) {
      window.setTimeout(function () { showNotification(todo); }, delay);
    }
  }
```

**Fungsi:** Menghitung delay dari waktu todo dan membuat timer hanya untuk waktu mendatang dalam jangkauan setTimeout.

**Manfaat:** Pengingat lampau/terlalu jauh tidak dijadwalkan sebagai timer tidak valid.

**Kegunaan dalam aplikasi:** Meneruskan todo ke showNotification ketika timer selesai.

## Meminta izin dan menjadwalkan semua pengingat (baris 166–185)

```js
  function initNotifications() {
    const items = Array.isArray(window.__TODOS__) ? window.__TODOS__ : [];
    if (!items.length || !("Notification" in window)) return;

    const scheduleAll = function () { items.forEach(scheduleOne); };

    if (Notification.permission === "granted") {
      scheduleAll();
    } else if (Notification.permission === "default") {
      document.body.addEventListener(
        "click",
        function () {
          Notification.requestPermission().then(function (perm) {
            if (perm === "granted") scheduleAll();
          });
        },
        { once: true }
      );
    }
  }
```

**Fungsi:** Membaca todo global, mengecek dukungan Notification, lalu menjadwalkan bila izin sudah diberikan atau meminta izin pada klik pertama.

**Manfaat:** Pengguna memberi persetujuan sebelum notifikasi ditampilkan.

**Kegunaan dalam aplikasi:** Menginisialisasi timer untuk daftar yang dikirim index.php.

## Mendaftarkan service worker (baris 187–194)

```js
  function registerServiceWorker() {
    if (!("serviceWorker" in navigator)) return;
    window.addEventListener("load", function () {
      navigator.serviceWorker.register("sw.js").catch(function (err) {
        console.warn("Registrasi Service Worker gagal:", err);
      });
    });
  }
```

**Fungsi:** Memeriksa dukungan lalu mendaftarkan sw.js saat halaman selesai dimuat dan mencatat error.

**Manfaat:** Cache/offline PWA diaktifkan tanpa menghambat browser yang tidak mendukungnya.

**Kegunaan dalam aplikasi:** Menjalankan kemampuan cache dan notifikasi service worker.

## Menjalankan inisialisasi (baris 196–198)

```js
  initTheme();
  initNotifications();
  registerServiceWorker();
```

**Fungsi:** Memanggil inisialisasi tema, notifikasi, dan service worker.

**Manfaat:** Fitur utama mulai aktif ketika script dieksekusi.

**Kegunaan dalam aplikasi:** Titik masuk runtime untuk file JavaScript ini.

## Menampilkan prompt instalasi PWA (baris 200–233)

```js
  // Tambahkan snippet ini ke dalam IIFE di assets/script.js

// Logika Tombol Install PWA
let deferredPrompt = null;
const pwaInstallBtn = document.getElementById("pwaInstallBtn");

window.addEventListener("beforeinstallprompt", (e) => {
  e.preventDefault();
  deferredPrompt = e;
  if (pwaInstallBtn) {
    pwaInstallBtn.hidden = false;
  }
});

if (pwaInstallBtn) {
  pwaInstallBtn.addEventListener("click", async () => {
    if (!deferredPrompt) return;

    deferredPrompt.prompt();
    const { outcome } = await deferredPrompt.userChoice;
    console.log(`User choice outcome: ${outcome}`);

    deferredPrompt = null;
    pwaInstallBtn.hidden = true;
  });
}

window.addEventListener("appinstalled", () => {
  console.log("PWA berhasil diinstall");
  if (pwaInstallBtn) {
    pwaInstallBtn.hidden = true;
  }
});
})();
```

**Fungsi:** Menangkap event beforeinstallprompt, menampilkan tombol install, menjalankan prompt atas klik pengguna, membaca hasil, dan menyembunyikan tombol setelah instalasi.

**Manfaat:** Prompt instalasi muncul lewat kontrol aplikasi sendiri ketika browser mengizinkannya.

**Kegunaan dalam aplikasi:** Menghubungkan event PWA browser ke tombol header.

---

Catatan: nomor baris merujuk pada versi sumber saat dokumen ini dibuat. Jika file sumber diedit, rentang baris dapat bergeser.
