# Panduan Instalasi — Capten Care Integrated Management System v2.2.2

> **v2.2.2 (23 Desember 2026)** — frontend **v2.2.2**, server **v1.2.2**.
>
> - **Akun perawat tidak bisa salah tautan.** Form akun hanya menampilkan perawat home care untuk peran Perawat dan perawat home visit untuk peran Home Visit. Server ikut menolak tautan yang salah divisi (bagian 16).
> - **Dashboard perawat** menampilkan penugasan berikutnya beserta tanggal mulainya, dan memberi tahu bila akun belum tersambung ke data perawat home care.
> - **Template Google Docs** cukup ditempel link-nya. Dokumen diperiksa saat disimpan, ada tombol **Pratinjau dari Google Docs**, dan surat yang sudah terbit menampilkan PDF aslinya di layar (bagian 6).
> - **Perbaikan:** tombol **Form publik** di Pipeline CS sekarang membuat tautan formulir data pasien. Sebelumnya keliru menyalin tautan lowongan perawat.
> - Backend berubah di 5 berkas: `Kode.gs`, `Logika_Modul.gs`, `Logika_Bisnis.gs`, `Logika_Dokumen.gs`, `DokumenEngine.gs`. Cara memperbarui ada di bagian "Memperbarui dari v2.2.1 ke v2.2.2".
>
> **Isi v2.2.1 (18 Desember 2026)** — frontend v2.2.1, server v1.2.1:
>
> - **Akses tambahan per akun.** Satu staf bisa memegang lebih dari satu jobdesk, misalnya Home Visit sekaligus Petty Cash. Admin mencentangnya di Pengaturan → Akun & peran (bagian 15).
> - **Perbaikan form akun.** Sub-peran "Admin Petty Cash" kini tersimpan dengan benar. Akun Petty Cash lama yang terlanjur mendapat akses Keuangan penuh otomatis kembali menjadi Staf Petty Cash.
> - Backend berubah di 4 berkas: `Kode.gs`, `Logika_Inti.gs`, `Logika_Modul.gs`, `Logika_Bisnis.gs`. Cara memperbarui ada di bagian "Memperbarui dari v2.2.0 ke v2.2.1".
>
> **Isi v2.2.0 (12 Desember 2026)** — frontend v2.2.0, server v1.2.0:
>
> - **Logo resmi Capten Care** (emblem C-palang + tulisan CAPTEN CARE, cyan) menjadi bawaan di seluruh sistem: sidebar, layar pemuat, halaman masuk, halaman publik, favicon, ikon instal HP (latar putih), kop surat PDF, dan invoice.
> - **Mode tampilan baru "Glassmorphism Bento"** yang bisa dipilih Admin di Pengaturan → Tampilan & branding. Bawaan tetap **Clinical Precision**.
> - **Baris tab** (Pengaturan dan halaman lain) punya panah geser kiri/kanan, tepi memudar, dan tab aktif otomatis digeser ke tengah.
> - **Pratinjau** Halaman masuk, Tampilan & branding, dan editor template dokumen tampil utuh (diperkecil, tidak terpotong) dan berubah seketika saat mengetik. Ada tombol **Perbesar**.
> - Perbaikan validasi: pilihan **Kepadatan: Padat** dan **Animasi: Dikurangi** sekarang benar-benar tersimpan (sebelumnya selalu kembali ke bawaan).
> - Backend berubah di 4 berkas: `Kode.gs`, `Logika_Inti.gs`, `Logika_Bisnis.gs`, `Logika_Dokumen.gs`. Cara memperbarui ada di bagian "Memperbarui dari v2.1.1 ke v2.2.0".

PT. Nusantara Insan Sakti · Homecare & Home Visit

Aplikasi terdiri dari dua bagian yang dipasang terpisah:

| Bagian | Isi | Dipasang di |
| --- | --- | --- |
| **Backend** (REST API) | 11 berkas `.gs` + `appsscript.json` | Google Apps Script, dengan Google Sheets sebagai database dan Google Drive untuk berkas |
| **Frontend** (tampilan) | Isi ZIP `capten-care-frontend.zip` (`index.html`, `css/`, `js/`, `assets/`, …) | GitHub Pages (gratis, HTTPS) |

Frontend memanggil backend lewat alamat Web App `/exec`. Tanpa backend, frontend tetap bisa dicoba dalam **mode demo** (data contoh di peramban).

> **Penting — rahasia.** Token Fonnte, kunci sesi, dan ID spreadsheet/folder hanya disimpan di **Script Properties** Apps Script. Jangan pernah menaruhnya di kode, di Google Sheets, di `js/config.js`, di README, atau di GitHub.

---

## 0. Coba dulu tanpa server (mode demo)

1. Ekstrak ZIP frontend ke sebuah folder, misalnya `capten-care`.
2. Buka terminal di folder itu, jalankan `python3 -m http.server 8080` (atau `npx serve`), lalu buka `http://localhost:8080`.
3. Di halaman masuk klik **Akses Cepat Mode Demo**, pilih peran — form terisi dan Anda langsung masuk. Gunakan dropdown **Peran** di bilah atas untuk berpindah peran — menu langsung berubah.

| Akun demo | Sandi / PIN | Peran |
| --- | --- | --- |
| `direksi` | `capten2026` | Admin / Direksi |
| `koordinator` | `246810` | Keperawatan |
| `perawat` | `246810` | Perawat HC |
| `homevisit` / `perawathv` | `246810` | Koordinator HV / Perawat HV |
| `cs` | `246810` | Customer Service |
| `hrd` | `246810` | HRD |
| `operasional` | `246810` | Operasional |
| `keuangan` / `pettycash` | `capten2026` | Keuangan / Admin Petty Cash |

Data demo dibuat ulang otomatis mengikuti tanggal hari ini; klik chip **DEMO** di bilah atas → **Reset data demo** untuk mengembalikannya ke awal.

---

## 1. Pasang backend (Google Apps Script)

Gunakan **satu akun Google** yang sama untuk Apps Script, spreadsheet, dan folder Drive.

1. Buka <https://script.google.com> → **New project**. Beri nama `Capten Care API`.
2. **Project Settings** (ikon roda gigi) → centang **Show "appsscript.json" manifest file in editor**.
3. Kembali ke **Editor**. Buka `appsscript.json`, ganti seluruh isinya dengan berkas `appsscript.json` yang diberikan.
4. Hapus isi `Code.gs` bawaan, lalu buat berkas berikut (**+ → Script**) dengan nama **persis** seperti ini dan tempel isinya masing-masing:

   | Berkas | Fungsi |
   | --- | --- |
   | `Kode.gs` | Pintu masuk API (doGet/doPost), database Sheets, cache, pemicu |
   | `Setup.gs` | Setup, migrasi skema, data demo, pemulihan akses admin |
   | `Notifikasi.gs` | WhatsApp (Fonnte) & email: antrean, batch, deteksi nomor WA |
   | `DokumenEngine.gs` | Render template Google Docs → PDF ber-QR |
   | `Migrasi.gs` | Membaca Google Sheets lama untuk impor (hanya baca) |
   | `QrLib.gs` | Pembuat QR code mandiri |
   | `Logika_Inti.gs`, `Logika_Modul.gs`, `Logika_Bisnis.gs`, `Logika_Dokumen.gs` | Aturan bisnis (sama persis dengan yang dipakai mode demo) |
   | `DataDemo.gs` | Data contoh — hanya dipakai bila Anda menjalankan `isiDataDemo()` |

   Urutan berkas di editor tidak berpengaruh.
5. Klik **Save** (ikon disket).
6. Pilih fungsi **`setupAppEnvironment`** di dropdown → **Run** → izinkan akses (Review permissions → pilih akun → Advanced → Go to … → Allow).
7. Buka **Execution log**. Anda akan melihat:
   - alamat folder Drive `Capten Care` dan spreadsheet `Database — Capten Care …`,
   - **AKUN ADMIN PERTAMA** — `Username: admin` dan sandi acak. **Catat sekarang**, sandi hanya tampil sekali dan wajib diganti saat login pertama.
8. **Deploy → New deployment** → ikon roda gigi → **Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
   - **Deploy** → salin **Web app URL** yang berakhiran `/exec`.
9. Uji: buka URL `/exec` itu di peramban. Harus tampil JSON `{"ok":true,"data":{"aplikasi":"Capten Care …","siap":true,…}}`.

`setupAppEnvironment()` aman dijalankan ulang: tab/kolom yang belum ada ditambahkan, data dan rahasia yang sudah ada tidak ditimpa.

### Data demo di server (opsional, hanya untuk uji coba)

Jalankan `isiDataDemo()` **hanya** pada spreadsheet uji coba yang masih kosong. Fungsi ini menolak berjalan bila sudah ada data pasien. Akun demo di server wajib mengganti PIN saat login pertama. **Sebelum go-live, nonaktifkan semua akun demo** (Pengaturan → Akun & peran) atau gunakan proyek Apps Script terpisah untuk produksi.

### Script Properties yang dipakai

| Kunci | Diisi oleh | Keterangan |
| --- | --- | --- |
| `SPREADSHEET_ID`, `DRIVE_ROOT_FOLDER_ID`, `FOLDER_*` | `setupAppEnvironment()` | Lokasi database & folder berkas |
| `SESSION_SECRET` | `setupAppEnvironment()` | Kunci tanda tangan token sesi. Jangan dihapus |
| `FONNTE_TOKEN` | Anda, lewat aplikasi (bagian 5) | Token WhatsApp Fonnte |
| `KEEP_WARM`, `BACKUP_TERAKHIR`, `ANTRIAN_*` | Sistem | Status internal |

Lihat di **Project Settings → Script Properties**. Siapa pun yang bisa **mengedit** proyek Apps Script dapat melihat nilai ini — batasi editor proyek hanya untuk orang tepercaya.

---

## 2. Sambungkan frontend ke backend

> **Paket frontend v2.2.0 sengaja tidak berisi `js/config.js`**, supaya isinya bisa langsung ditimpa ke folder repository tanpa menghapus alamat server Anda. Untuk **pasang baru**, buat berkas `js/config.js` di folder frontend lalu isi dengan contoh di bawah.

Buka `js/config.js` di folder frontend dan ubah tiga baris:

```js
window.CONFIG = {
  GAS_API_URL: "https://script.google.com/macros/s/AKfycb.../exec",   // tempel URL /exec Anda
  USE_MOCK: false,          // false = pakai server
  FALLBACK_MOCK: false,     // produksi: false (tidak beralih ke demo bila server tidak terjangkau)
  DEMO_LATENSI_MS: 140
};
```

URL `/exec` **bukan rahasia** — keamanan dijaga token sesi dan pemeriksaan peran di server. Jangan menambahkan token atau sandi apa pun ke berkas ini.

---

## 3. Unggah frontend ke GitHub Pages

### 3.1 Sekali saja

1. Pasang Git: <https://git-scm.com/downloads> (Windows: semua pilihan bawaan). Cek di terminal: `git --version`.
2. Buat akun di <https://github.com>.
3. Buat repository baru: **New repository** → nama `capten-care` → **Public** → **jangan** centang "Add a README" → **Create repository**.
4. Buat token akses (pengganti sandi saat `git push`): **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token** → centang **repo** → salin token (hanya tampil sekali).

### 3.2 Push pertama

Folder yang di-`git init` adalah **folder tempat `index.html` berada langsung** (hasil ekstrak ZIP), bukan folder di atasnya.

```bash
cd path/ke/capten-care          # di dalamnya langsung ada index.html, css/, js/, assets/
git init
git add .
git commit -m "Capten Care v2.0.0"
git branch -M main
git remote add origin https://github.com/NAMA-ANDA/capten-care.git
git push -u origin main
```

Saat diminta: **Username** = nama akun GitHub, **Password** = token dari langkah 3.1.4.

### 3.3 Aktifkan Pages

Repository → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**, folder **/(root)** → **Save**. Tunggu 1–2 menit; alamat situs tampil di atas, misalnya `https://nama-anda.github.io/capten-care/`.

Bila muncul 404: pastikan `index.html` ada di akar repository (bukan di dalam subfolder), lalu tunggu beberapa menit.

### 3.4 Memperbarui tampilan nanti

```bash
cd path/ke/capten-care
git add .
git commit -m "Perbarui tampilan"
git push
```

Setiap rilis, naikkan angka versi `?v=2.1.0` di `index.html` dan `VERSI` di `sw.js` agar peramban pengguna mengambil berkas terbaru. Lalu tekan Ctrl+Shift+R.

---

## 4. Pengaturan pertama setelah online

Masuk sebagai `admin` dengan sandi dari log, lalu ganti sandi. Kemudian buka **Pengaturan**:

1. **Tampilan & branding** → tombol **Pakai alamat halaman ini** pada "Alamat aplikasi" → **Simpan tampilan**. Alamat ini dicetak di QR dokumen & invoice; tanpa ini QR tidak dapat dipindai.
2. **Profil perusahaan** → alamat, nomor izin, rekening, dan **penandatangan per jenis dokumen**.
3. **Gaji & remunerasi** → periksa angka usulan lalu **Simpan versi baru**. Sebelum pengaturan gaji pernah disimpan, hasil hitung gaji bernilai 0 dengan catatan "Lengkapi pengaturan".
4. **Paket layanan**, **SLA & shift**, **Master daftar**, **Penomoran** (lanjutkan nomor terakhir surat/invoice lama).
5. **Akun & peran** → buat akun setiap staf. PIN awal tampil **sekali** di layar; sampaikan langsung dan wajib diganti saat login pertama. Akun perawat wajib ditautkan ke data perawat. Staf yang memegang lebih dari satu jobdesk cukup satu akun dengan **Akses tambahan** (bagian 15).
6. **Modul** → aktifkan modul opsional yang dipakai (Penilaian Klien, Kunjungan Pengawasan, Mess & Antar-Jemput, Penalti Kontrak).
7. **Tampilan & branding** → unggah **Logo aplikasi** dan **Favicon** milik perusahaan (bagian 12).
8. **Halaman masuk** → ganti gambar contoh slideshow dengan foto suasana layanan Anda dan sesuaikan skenario kartu (bagian 11).

---

## 5. WhatsApp (Fonnte) & email

1. Daftar di <https://fonnte.com>, tambahkan device, lalu pindai QR dengan WhatsApp nomor kantor.
2. Salin **token** device.
3. Di aplikasi: **WhatsApp & Notifikasi → Pengaturan & matriks → Token Fonnte** → tempel → **Simpan**. Token disimpan di Script Properties dan hanya tampil tersamar (`ABCD••••••xyz`).
4. Klik **Status perangkat** (harus `connect`), lalu isi nomor Anda di kolom uji → **Kirim uji**.
5. Atur saklar utama WA/Email dan **matriks per kejadian** (kanal + isi pesan), lalu **Simpan pengaturan**.

Pesan dikirim lewat antrean oleh pemicu tiap 1 menit, jadi tombol di aplikasi tetap instan. **Blast** dikirim per batch 10/20/50 dengan jeda acak (mis. `3-8` detik) untuk mengurangi risiko nomor diblokir; kontak opt-out tidak pernah ikut blast. Email memakai kuota Gmail akun pemilik (±100/hari untuk akun Gmail biasa, ±1.500/hari untuk Google Workspace).

---

## 6. Template dokumen

Semua jenis dokumen (Surat Tugas, SPK, SPKWT, Kontrak Layanan, Informed Consent, Surat Peringatan, Invoice) sudah punya template bawaan. Admin dapat mengubahnya di **Dokumen & Surat → Editor template**:

- **Editor bawaan**: susun blok (kop, judul, paragraf, daftar, tabel, tanda tangan), pratinjau langsung, simpan sebagai versi Draf, lalu **Aktifkan**.
- **Google Docs milik Anda**: tulis surat di Google Docs dengan placeholder `{{NOMOR}}`, `{{nama_perawat}}`, `{{QR}}`, dan lainnya, tempel **link dokumennya**, simpan, aktifkan. Saat terbit, server menyalin template (master tidak disentuh), mengisi placeholder, menyisipkan QR, dan menyimpan PDF di folder `Dokumen_PDF`.

Langkah memakai Google Docs (v2.2.2):

1. Siapkan surat sebagai **Google Docs**. Bila masih Word, buka di Google Drive → **File → Simpan sebagai Google Dokumen**.
2. Pastikan dokumen itu milik atau **dibagikan ke akun Google pemilik aplikasi** (akun yang memasang Apps Script).
3. Tulis placeholder di tempat data akan diisi. Klik placeholder di editor untuk menyalinnya, supaya ejaannya persis. Jangan menaruh placeholder di dalam kotak teks atau gambar, karena tidak terbaca.
4. Di **Dokumen & Surat → Editor template → Surat Tugas → Buka editor**, pilih **Google Docs milik Anda**, lalu tempel link dokumen di **Link Google Docs**.
5. Klik **Pratinjau dari Google Docs**. PDF contoh tampil di layar dengan data fiktif dan tulisan "CONTOH PRATINJAU" di kaki halaman. Nomor resmi tidak terpakai dan PDF tidak disimpan ke Drive.
6. Isi catatan perubahan → **Simpan versi baru** → **Aktifkan**.

Saat disimpan dan diaktifkan, server memeriksa dokumen. Penyimpanan ditolak dengan pesan yang jelas bila dokumen tidak bisa dibuka, bukan Google Docs, ada di Sampah, belum berisi placeholder, atau memuat placeholder yang tidak dikenal. Bila `{{NOMOR}}` atau `{{QR}}` belum ada, template tetap tersimpan dengan catatan.

Surat yang memakai Google Docs: sebelum ditandatangani, ada tombol **Pratinjau dari Google Docs** dengan data surat itu. Setelah terbit, layar langsung menampilkan PDF aslinya, dengan tombol **Buka PDF / cetak** dan **Unduh**.

Dokumen yang sudah terbit tidak berubah walaupun template diganti. Nomor, kode verifikasi, dan hash dikunci server saat penandatangan memasukkan PIN.

---

## 7. Memindahkan data dari spreadsheet lama (migrasi)

Spreadsheet lama **hanya dibaca**, tidak pernah diubah. Data dicocokkan berdasarkan **nama kolom**, bukan urutan kolom.

1. **Pengaturan → Impor data** → pilih jenis (Pasien, Perawat, Sales order/invoice lama, Petty cash).
2. Tempel CSV, pilih berkas CSV, **atau** tempel URL/ID Google Sheets lama (harus milik akun Google yang sama) → **Baca** → pilih tab.
3. **Pindai (dry-run)** → periksa jumlah *ditambah / diperbarui / dilewati* dan catatannya.
4. **Jalankan impor**. Menjalankan ulang aman — data yang sama tidak menjadi ganda.

**Cutover (pindah ke aplikasi baru):**

1. Impor semua data → cek pasien, perawat, invoice, dan saldo petty cash.
2. Uji dengan 1–2 akun staf selama beberapa hari.
3. Tepat sebelum pindah: **jalankan impor sekali lagi** untuk menangkap data yang masuk ke sistem lama selama masa transisi.
4. Umumkan alamat baru ke staf (bisa lewat Blast WhatsApp segmen Perawat) dan berhenti memakai spreadsheet lama.

---

## 8. Keamanan & pemeliharaan

| Kebutuhan | Langkah |
| --- | --- |
| Lupa sandi admin | Jalankan `resetAksesAdmin()` di editor Apps Script → sandi baru tampil sekali di log |
| Curiga ada token sesi bocor | Jalankan `rotasiSecretSesi()` → semua pengguna harus login ulang |
| Ganti token Fonnte | WhatsApp & Notifikasi → Token Fonnte → tempel token baru → Simpan |
| Staf keluar | Pengaturan → Akun & peran → ⋯ → Keluarkan dari semua perangkat, lalu Arsipkan |
| Backup | Otomatis tiap Minggu 02.00 (salinan spreadsheet); manual: Pengaturan → Sistem & backup → Backup sekarang |
| Jejak perubahan | Menu **Log Aktivitas** (hanya Admin) mencatat nilai lama & baru |

Data pasien, perawat, kasus, SO, invoice, pembayaran, dan laporan tidak dapat dihapus permanen — hanya diarsipkan.

### Pemicu terjadwal & kuota

`setupAppEnvironment()` memasang 5 pemicu: `pemicuAntrean` (tiap 1 menit, mengirim WA/email dan menjaga cache tetap hangat), `pemicuPengingat` (15 menit), `pemicuSla` (1 jam), `pemicuHarian` (06.00), `pemicuBackup` (Minggu 02.00). Akun Gmail biasa punya kuota waktu pemicu ±90 menit/hari; bila mendekati batas, jalankan `matikanKeepWarm()` (antrean tetap diproses, hanya pemanasan cache yang berhenti). `nyalakanKeepWarm()` untuk menyalakan lagi. `cekPerforma()` menampilkan status sistem di log.

Pemicu dipasang satu per satu. Bila layanan Google menolak sesaat, setiap pemicu dicoba ulang otomatis hingga 4 kali dengan jeda 2,5, 5, dan 7,5 detik. Pemicu yang sudah aktif dilewati, dan pemicu ganda dari versi lama dirapikan. Bila log masih menulis "pemicu belum terpasang", tunggu 2–5 menit lalu jalankan `pasangTrigger()` dari editor. Hanya pemicu yang belum ada yang dipasang, tidak ada yang dobel. Periksa hasilnya di menu **Pemicu** (ikon jam) di editor Apps Script: harus ada tepat 5 pemicu (v2.1.1).

---

## 9. Memperbarui ke versi berikutnya

1. **Backend:** tempel berkas `.gs` versi baru → Save → jalankan `migrasiSkema()` (menambah tab/kolom baru tanpa mengubah data) → **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**. Jangan membuat *New deployment*, karena URL `/exec` akan berubah.
2. **Frontend:** salin berkas baru ke folder repository (jangan timpa `js/config.js` Anda), naikkan `?v=` dan `VERSI` di `sw.js`, lalu `git add . && git commit -m "v1.x" && git push`.

---

## 10. Kendala umum

| Gejala | Penyebab & solusi |
| --- | --- |
| Chip merah "TERPUTUS" di bilah atas | URL `/exec` salah atau deployment belum "Anyone". Buka URL `/exec` langsung di peramban untuk mengecek |
| "Server belum disiapkan" | `setupAppEnvironment()` belum dijalankan |
| "Maaf, ada kesalahan server. Tunggu sebentar dan coba lagi." saat menjalankan `setupAppEnvironment()` atau `pasangTrigger()` | Gangguan sesaat di layanan pemicu Google. Sejak v2.1.1 pemasangan dicoba ulang otomatis. Bila log masih menyebut pemicu belum terpasang, tunggu 2–5 menit lalu jalankan `pasangTrigger()` lagi (pemicu tidak dobel). Pastikan menu **Pemicu** berisi tepat 5 pemicu |
| Login berhasil tapi data lama tidak berubah setelah update backend | Deploy versi baru lewat **Manage deployments**, lalu jalankan `bersihkanCache()` |
| QR dokumen membuka alamat salah | Pengaturan → Tampilan → Alamat aplikasi → Pakai alamat halaman ini → Simpan |
| WA tidak terkirim | Cek Status perangkat Fonnte (`connect`), saklar WA aktif, dan kanal WA di matriks kejadian; lihat tab **Antrean & riwayat** → kolom respons penyedia |
| Halaman GitHub Pages 404 | `index.html` harus di akar repository; tunggu 1–2 menit setelah mengaktifkan Pages |
| Tampilan lama masih muncul | Naikkan `?v=` & `VERSI` di `sw.js`, push, lalu Ctrl+Shift+R |
| `git push` meminta sandi lalu gagal | Gunakan Personal Access Token, bukan sandi akun GitHub |
| Foto profil gagal disimpan, atau hilang setelah halaman dimuat ulang | Backend belum v2.1, atau `migrasiSkema()` belum dijalankan sehingga kolom `foto_url` di tab Users belum ada |
| Gambar slideshow atau logo tidak muncul | Gambar harus diunggah lewat Pengaturan (tersimpan di folder Drive `Aset_Brand`). Berkas yang dipindah keluar dari folder itu tidak dilayani demi keamanan; unggah ulang |
| Favicon di tab sudah berganti, tapi ikon di layar HP belum | Ikon instal (PWA) diambil dari berkas di repositori, bukan dari Pengaturan (bagian 12.2) |
| Staf sudah diberi akses tambahan, tetapi menunya belum muncul | Minta staf memuat ulang aplikasi (Ctrl+Shift+R, atau tutup lalu buka lagi di HP). Pastikan backend sudah v1.2.1 dan frontend v2.2.1 |
| Menu akses tambahan muncul, tetapi saat dibuka tertulis "tidak punya akses" | Frontend masih versi lama. Push frontend v2.2.1 lalu Ctrl+Shift+R |
| Perawat sudah ditugaskan, tetapi di akunnya tidak ada tugas | Lihat Dashboard perawat. "Penugasan berikutnya mulai …" berarti tugas belum mulai. "Akun belum tersambung …" berarti tautannya salah: buka Akun & peran → Ubah data → pilih ulang **Tautkan ke perawat**. Bila keduanya tidak ada, periksa tanggal akhir penugasan |
| Template Google Docs ditolak: "Dokumen tidak bisa dibuka oleh server" | Bagikan dokumen ke akun Google pemilik aplikasi (disebut di pesan), atau periksa link-nya |
| Template Google Docs ditolak: "bukan Google Docs" | Berkas masih Word/PDF. Buka di Google Drive → File → Simpan sebagai Google Dokumen, lalu pakai link yang baru |
| "Aksi "tpl.pratinjauDocs" tidak dikenal" | Backend belum v1.2.2. Tempel ulang 5 berkas `.gs`, lalu Deploy versi baru |
| Logo lama (kotak gelap) masih tampil setelah update | Tekan Ctrl+Shift+R. Bila masih, pastikan `assets/logo.svg`, `assets/logo-ikon.svg`, dan `assets/icons/` dari paket v2.2.0 ikut ter-push |
| Kop surat/invoice masih logo lama | Backend belum v1.2.0: tempel ulang `Logika_Dokumen.gs`, lalu Deploy versi baru |
| Mode Glass terasa berat di HP/komputer lama | Pilih **Clinical Precision** di Pengaturan → Tampilan & branding → Simpan tampilan |

---

## 11. Halaman masuk: slideshow & kartu interaktif

Panel kiri halaman masuk berisi **slideshow gambar** di latar belakang dan **kartu "LIVE · Penugasan aktif"** yang melayang di atasnya. Semua diatur Admin di **Pengaturan → Halaman masuk**, dengan pratinjau langsung di kanan sebelum disimpan.

**Slideshow**

1. Klik **Tambah gambar**, pilih 1 atau beberapa gambar sekaligus (maksimal 8 gambar).
2. Isi **judul** dan **teks keterangan** bila perlu (tampil di kiri bawah). Atur urutan dengan tombol panah, hapus dengan ikon tempat sampah.
3. Atur **Tampil per gambar** (3–30 detik), **Efek transisi** (pudar, geser, atau zoom perlahan), **Kecepatan transisi** (0,6–2,2 detik), dan **Kegelapan lapisan** (30–90%, agar kartu dan teks tetap terbaca).
4. Opsi: urutan acak, indikator gambar, judul & keterangan, jeda saat kursor di panel.
5. Klik **Simpan halaman masuk**. Perubahan berlaku seketika.

Panduan gambar:

| Hal | Ketentuan |
| --- | --- |
| Format | JPG, PNG, atau WebP |
| Ukuran | Mendatar (landscape), disarankan 1600×1100 px atau lebih. Dikompres otomatis di peramban (sisi terpanjang 1.600 px, JPG) |
| Isi | Foto suasana layanan, tim, atau kantor. **Jangan** memakai wajah pasien atau dokumen medis, karena halaman masuk terbuka untuk publik. Pastikan perusahaan berhak memakai foto tersebut |
| Komposisi | Kartu menutupi bagian tengah gambar; letakkan bagian penting di tepi |
| Penyimpanan | Folder Drive `Aset_Brand`. Menghapus gambar dari slideshow tidak menghapus berkasnya di Drive |

**Kartu "LIVE · Penugasan aktif"**

- Berisi 1–5 **skenario contoh** yang ditulis Admin: label, nama pasien, keterangan, status, perawat, tanda vital (maks. 4, beserta riwayat tren dipisah titik koma, misalnya `136/88; 131/84; 128/82`), linimasa (maks. 5 kejadian, masing-masing dengan detail dan nilai progres), serta progres laporan.
- Kartu **selalu berlabel "Pratinjau ilustrasi · data fiktif"**. Jangan isi dengan data pasien asli.
- Admin memilih bagian yang tampil (perawat, tanda vital, linimasa, progres), label atas kartu, putar otomatis (mati atau tiap 5–30 detik), dan efek miring 3D.
- Interaksi pengunjung: ganti skenario dengan panah, titik, geser layar sentuh, atau tombol ← → di keyboard; klik tanda vital untuk grafik tren; klik kejadian linimasa untuk detail dan progres; kartu miring mengikuti kursor. Putar otomatis berhenti selama kartu disentuh atau diarahkan kursor.
- Efek miring dan animasi otomatis dimatikan bila perangkat meminta gerak dikurangi.
- Di layar HP (≤ 860 px) panel kiri disembunyikan; slideshow dan kartu hanya tampil di tablet dan desktop.

---

## 12. Logo, favicon & ikon aplikasi

### 12.1 Dari aplikasi (disarankan)

1. Masuk sebagai Admin → **Pengaturan → Tampilan & branding** → kartu **Identitas aplikasi**.
2. Klik kotak **Logo aplikasi**, pilih berkas. Klik kotak **Favicon**, pilih berkas.
3. Periksa pratinjau (favicon langsung berganti di tab peramban), lalu klik **Simpan tampilan**.
4. Untuk kembali ke logo bawaan Capten Care: klik **Bawaan** di atas kotaknya, lalu **Simpan tampilan**.

| | Logo aplikasi | Favicon |
| --- | --- | --- |
| Format | PNG berlatar transparan atau SVG (JPG/WebP juga diterima) | PNG atau SVG |
| Bentuk & ukuran | Persegi, minimal 256×256 px | Persegi, 64–512 px, bentuk sederhana agar terbaca di 16 px |
| Diolah otomatis | Diperkecil ke maks. 512 px | Dipotong persegi dari tengah, 192 px PNG |
| Batas | SVG maks. ±100 KB; tanpa skrip (SVG berisi skrip ditolak) | sama |
| Dipakai di | Sidebar, halaman masuk, halaman publik (lowongan & verifikasi), kop surat PDF, invoice | Tab peramban |

Tanpa unggahan, aplikasi memakai **logo resmi Capten Care**: emblem C-palang di sidebar, layar pemuat, dan tab; logo lengkap (emblem + tulisan CAPTEN CARE) di halaman masuk, halaman publik, kop surat, dan invoice. Bila Anda mengunggah logo sendiri, halaman masuk dan halaman publik kembali menampilkan logo persegi + nama brand.

Gambar disimpan di folder Drive `Aset_Brand` dan disajikan oleh server; tidak perlu membagikan folder itu ke publik.

### 12.2 Berkas di repositori (ikon instal HP & tampilan awal)

Beberapa ikon dibaca peramban **sebelum** aplikasi memuat pengaturan, jadi tetap diambil dari berkas di repositori GitHub:

| Berkas | Ukuran | Dipakai untuk |
| --- | --- | --- |
| `assets/icons/favicon.svg` | SVG persegi | Favicon sekejap sebelum pengaturan termuat, dan bookmark |
| `assets/icons/icon-192.png`, `icon-512.png` | 192×192 dan 512×512 px PNG | Ikon saat aplikasi diinstal ke layar HP / desktop (PWA) |
| `assets/icons/maskable-192.png`, `maskable-512.png` | 192×192 dan 512×512 px PNG, latar penuh (tidak transparan), logo di 80% bagian tengah | Ikon PWA di Android yang dipotong bulat/kotak membulat |
| `assets/logo.svg` | SVG mendatar (emblem + tulisan) | Logo lengkap di halaman masuk & halaman publik |
| `assets/logo-ikon.svg` | SVG persegi (emblem saja) | Sidebar, layar pemuat, logo cadangan bila logo dari Pengaturan belum termuat |

Bawaan v2.2.0: favicon & `logo-ikon.svg` = emblem cyan berlatar transparan; `icon-*.png` & `maskable-*.png` = emblem cyan di atas **latar putih** (iPhone mengubah latar transparan menjadi hitam, jadi ikon HP wajib berlatar padat). Logo di kop surat & invoice tertanam di `Logika_Dokumen.gs` sebagai PNG, karena konverter PDF Google tidak andal menampilkan SVG.

Langkah:

1. Siapkan berkas pengganti dengan **nama dan format yang sama** (SVG tetap SVG, PNG tetap PNG). Jika favicon Anda hanya ada dalam PNG, simpan sebagai `assets/icons/favicon.png` lalu ubah baris favicon di `index.html` menjadi `<link rel="icon" href="assets/icons/favicon.png" type="image/png">`.
2. Timpa berkas lama di folder repository.
3. Naikkan versi: `?v=2.2.2` di `index.html` (misalnya menjadi `?v=2.2.3`), `VERSI` di `sw.js` (misalnya `cc-2.2.3`), dan `VERSI` di `js/core.js`.
4. `git add . && git commit -m "Ganti ikon" && git push`, lalu tekan Ctrl+Shift+R.
5. Ikon PWA yang sudah terpasang di HP baru berganti setelah aplikasi dihapus dari layar utama lalu dipasang ulang (perilaku Android/iOS).
6. Opsional: ubah `name`, `short_name`, dan `theme_color` di `manifest.webmanifest` bila nama atau warna brand berubah.

---

## 13. Foto profil staf

Setiap staf di semua peran dapat memasang foto profil. Sifatnya **opsional**: tanpa foto, avatar memakai inisial nama.

**Untuk staf (Profil Saya):**

1. Klik nama Anda di kiri bawah → **Profil, foto & PIN** (halaman Profil Saya).
2. Klik **Unggah foto** (atau **Ganti foto**) dan pilih gambar. Di HP, galeri atau kamera bisa dipakai.
3. Foto langsung tampil. Untuk kembali ke inisial, klik **Hapus**.

Panduan foto (juga tersedia di layar, tautan **Panduan foto profil**):

| Hal | Ketentuan |
| --- | --- |
| Format | JPG, PNG, atau WebP, maksimal 8 MB |
| Diolah otomatis | Dipotong persegi dari bagian tengah, diperkecil ke 256×256 px JPG sebelum dikirim. Letakkan wajah di tengah |
| Foto yang baik | Wajah sendiri, tampak depan, terang, latar polos, tanpa kacamata hitam atau masker |
| Dilarang | Foto pasien, keluarga pasien, logo, atau gambar lain |
| Terlihat oleh | Hanya pengguna yang sudah masuk: sidebar, Direktori Perawat, penugasan, daftar akun, dan daftar staf lain. Tidak tampil di halaman masuk, formulir publik, invoice, maupun dokumen PDF |
| Penyimpanan | Folder Drive privat `Foto_Profil`. Foto lama otomatis dihapus saat diganti atau dihapus. Foto di perangkat dibersihkan saat keluar |

**Untuk Admin:** foto yang tidak sesuai dapat dihapus dari **Pengaturan → Akun & peran → ⋯ → Hapus foto profil** (alasan wajib, tercatat di Log Aktivitas). Staf tetap bisa mengunggah foto baru. Admin tidak dapat mengunggah foto atas nama staf lain.

---

## 14. Mode tampilan & baris tab (v2.2)

**Memilih mode.** Admin membuka **Pengaturan → Tampilan & branding**. Kartu paling atas, **Mode arsitektur tampilan**, berisi dua pilihan:

| Mode | Ciri | Cocok untuk |
| --- | --- | --- |
| **Clinical Precision** (bawaan) | Sidebar gelap, kanvas terang, padat & tegas | Pemakaian harian yang padat data, perangkat lama |
| **Glassmorphism Bento** | Latar ambient biru-cyan, sidebar & panel utama mengambang berbahan kaca buram, kartu bento dengan ikon bulat berwarna, kartu akun dengan status Online & tombol Keluar cepat, navigasi bawah HP melayang | Tampilan modern untuk presentasi & manajemen |

Klik salah satu → seluruh aplikasi langsung berubah sebagai pratinjau, termasuk mini aplikasi di kolom kanan. Klik **Simpan tampilan** agar berlaku untuk semua pengguna. Bila Anda pindah menu tanpa menyimpan, tampilan kembali ke versi tersimpan. Pilihan terakhir disimpan di peramban (`cc_gaya_ui`), sehingga saat aplikasi dibuka lagi tidak ada kedipan dari mode lama.

Semua isian di Tampilan & branding (preset warna, pemilih warna, kode hex, font, ukuran, sudut, kepadatan, animasi, nama brand, tagline, nama aplikasi, footer) langsung terlihat di sidebar, judul tab, footer, dan pratinjau sebelum disimpan.

**Baris tab.** Bila tab lebih panjang dari layar, muncul tombol panah bulat di kiri/kanan dan tepi yang memudar. Tab bisa digeser dengan panah, roda mouse, trackpad, atau usap di HP. Tab aktif otomatis digeser ke tengah, dan garis (Clinical) atau pill (Glass) aktif meluncur ke tab yang dipilih.

**Pratinjau.** Pratinjau Halaman masuk dirender pada ukuran panel desktop lalu diperkecil, sehingga logo, kartu, 4 tanda vital, linimasa, progres, kontrol, keterangan slide, dan 3 lencana bawah tampil utuh. Tombol **Perbesar** membukanya di jendela besar. Pratinjau editor template dokumen dirender selebar kertas A4 lalu diperkecil; tombol **Ukuran asli** menampilkan 100% dengan gulir mendatar.

## 15. Akses tambahan — satu staf, beberapa jobdesk (v2.2.1)

Contoh: staf Home Visit yang juga memegang petty cash.

1. Masuk sebagai Admin → **Pengaturan → Akun & peran** → klik akun staf → **Ubah data**.
2. Biarkan **Peran** sesuai jobdesk utamanya (misalnya *HV — Home Visit*).
3. Di **Akses tambahan**, centang jobdesk kedua (misalnya **Staf Petty Cash**) → **Simpan**. Daftar akun akan menampilkan `HV +PC`.
4. Minta staf memuat ulang aplikasi. Sidebar sekarang memuat menu Home Visit **dan** Buku Petty Cash, dan di bawah namanya tertulis "Tim Home Visit + Staf Petty Cash".

Aturannya:

- Setiap halaman dibuka sebagai peran yang memberi menu itu. Di Buku Petty Cash, staf tadi punya hak penuh Staf Petty Cash (isi kas, ajukan pengeluaran, batalkan pengajuannya); persetujuan tetap di Keuangan. Di Home Visit, haknya tetap sebagai Tim Home Visit. Server memeriksa ini di setiap permintaan.
- Bila satu menu dimiliki dua peran sekaligus, menu itu dibuka sebagai **peran utama**. Jadikan peran yang cakupannya paling luas sebagai peran utama.
- Akun Admin dan Perawat Lapangan tidak dapat diberi akses tambahan. Peran yang sejenis dengan peran utama juga tidak bisa dicentang (misalnya akun HV tidak diberi Koordinator HV; gunakan sub-peran).
- Akun yang memegang Keuangan atau Petty Cash (termasuk sebagai akses tambahan) wajib memakai kata sandi minimal 8 karakter saat mengganti atau mereset PIN. PIN lamanya tetap bisa dipakai sampai diganti.
- Notifikasi untuk suatu peran (misalnya pengajuan petty cash) juga dikirim ke staf yang memegangnya sebagai akses tambahan.
- Bila jobdesk berubah, hapus centangnya lalu **Simpan**. Akses langsung tertutup di server.

## 16. Akun perawat — menautkan ke data yang benar (v2.2.2)

Akun terhubung ke penugasan lewat **Tautkan ke perawat**, bukan lewat kesamaan nama.

1. **Pengaturan → Akun & peran** → **Akun baru**, atau klik akun yang ada untuk mengubahnya.
2. Pilih **Peran**. Untuk *PRW — Perawat HC*, daftar hanya memuat perawat home care. Untuk *HV — Home Visit*, hanya perawat home visit.
3. Pilih nama perawat. Tiap pilihan menampilkan divisi dan ID, misalnya `Ns. Rina Marlina, S.Kep · HC · PHC-001`. Bila satu nama muncul dua kali, pilih ID yang dipakai di Penugasan & Rotasi.
4. **Simpan**.

**Akun lama yang terlanjur salah** tidak berubah sendiri. Buka akunnya: di bawah isian tertulis "Sebelumnya tertaut ke …, tidak cocok dengan peran ini. Pilih ulang." Pilih data yang benar, lalu simpan. Di sisi perawat, Dashboard menampilkan "Akun belum tersambung ke data perawat home care" sampai diperbaiki.

## Memperbarui dari v1.0.0 ke v2.0.0

v2.0 hanya mengubah tampilan (frontend). **Backend Apps Script tidak perlu diubah** — tidak ada `.gs` baru, tidak perlu `migrasiSkema()` maupun deployment baru.

1. Salin isi ZIP v2.0 ke folder repository **kecuali `js/config.js`** (pertahankan URL `/exec` dan `USE_MOCK: false` milik Anda).
2. `git add . && git commit -m "v2.0.0" && git push`.
3. Buka aplikasi lalu tekan Ctrl+Shift+R. Versi di kaki halaman harus tertulis **v2.0.0**.

## Memperbarui dari v2.0.0 ke v2.1.0

v2.1 **mengubah backend**. Perbarui backend dulu, baru frontend.

1. **Backend:** di editor Apps Script, timpa isi 5 berkas ini dengan versi v2.1: `Kode.gs`, `Logika_Inti.gs`, `Logika_Modul.gs`, `Logika_Bisnis.gs`, `Logika_Dokumen.gs`. Berkas lain (`Setup.gs`, `DataDemo.gs`, `Notifikasi.gs`, `Migrasi.gs`, `DokumenEngine.gs`, `QrLib.gs`, `appsscript.json`) tidak berubah.
2. **Save**, lalu jalankan `migrasiSkema()`. Fungsi ini menambah kolom `foto_url` di tab Users tanpa mengubah data lama.
3. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy.** Jangan membuat *New deployment*, karena URL `/exec` akan berubah.
4. **Frontend:** salin isi ZIP v2.1 ke folder repository **kecuali `js/config.js`**, lalu `git add . && git commit -m "v2.1.0" && git push`.
5. Buka aplikasi lalu tekan Ctrl+Shift+R. Versi di kaki halaman harus tertulis **v2.1.0**.
6. Atur logo, favicon, dan halaman masuk (bagian 11 dan 12).

Folder Drive `Foto_Profil` dibuat otomatis saat foto pertama diunggah. Tidak ada Script Properties baru.

## Memperbarui dari v2.1.0 ke v2.1.1

v2.1.1 hanya mengubah **satu berkas backend**. Frontend, data, dan Script Properties tidak berubah.

1. Di editor Apps Script, buka `Kode.gs`, hapus seluruh isinya, lalu tempel isi `Kode.gs` dari paket v2.1.1. Klik **Save**.
2. Pilih fungsi `pasangTrigger` di bilah atas, lalu klik **Run**. Log harus berakhir dengan "✅ 5 pemicu terjadwal aktif". Pemicu yang sudah ada tidak dibuat ganda.
3. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy.** Jangan membuat *New deployment*.
4. Frontend **tidak perlu** diubah. Untuk memastikan, klik chip status koneksi di bilah atas aplikasi. Bagian **Versi** harus tertulis "Aplikasi v2.1.0 · server v1.1.1".

Jika Anda masih di v2.0.0, ikuti bagian "Memperbarui dari v2.0.0 ke v2.1.0" memakai berkas dari paket ini. `Kode.gs` di paket ini sudah versi terbaru (server 1.2.2).

## Memperbarui dari v2.1.1 ke v2.2.0

Data, sheet, dan Script Properties **tidak berubah**; tidak perlu `migrasiSkema()`. Isian baru `gaya_ui` di pengaturan branding terisi otomatis dengan bawaan `clinical`.

1. **Backend dulu.** Di editor Apps Script, timpa seluruh isi **4 berkas** dengan versi v2.2.0: `Kode.gs`, `Logika_Inti.gs`, `Logika_Bisnis.gs`, `Logika_Dokumen.gs`. Klik **Save**.
2. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy.** Jangan membuat *New deployment*, karena URL `/exec` akan berubah.
3. **Frontend.** Ekstrak `capten-care-frontend-v2.2.0.zip` lalu salin seluruh isinya ke folder repository (boleh menimpa semua; paket ini tidak berisi `js/config.js`, jadi alamat server Anda aman).
4. `git add .` → `git commit -m "v2.2.0"` → `git push`. Tunggu GitHub Pages/Vercel selesai (±1 menit).
5. Buka aplikasi, tekan **Ctrl+Shift+R**. Kaki halaman harus tertulis **v2.2.0**; klik chip status koneksi di bilah atas → "Aplikasi v2.2.0 · server v1.2.0".
6. Ikon aplikasi yang sudah terpasang di layar HP baru berganti ke logo baru setelah aplikasi dihapus dari layar utama lalu dipasang ulang (perilaku Android/iOS).

Frontend v2.2.0 tetap bisa berjalan dengan backend v1.1.1 (pilihan mode tetap tersimpan), tetapi perbaikan validasi Padat/Dikurangi dan logo baru di kop surat & invoice baru berlaku setelah backend v1.2.0 dipasang.

Bila Anda memperbarui langsung dari v2.1.1 memakai paket v2.2.2, timpa **6 berkas**: `Kode.gs`, `Logika_Inti.gs`, `Logika_Modul.gs`, `Logika_Bisnis.gs`, `Logika_Dokumen.gs`, `DokumenEngine.gs`. Langkah lainnya sama.

## Memperbarui dari v2.2.0 ke v2.2.1

Data dan Script Properties **tidak berubah**. Tidak perlu `migrasiSkema()`: kolom baru `peran_tambahan` di tab `01_USERS_AUTH` dibuat otomatis saat akun pertama kali disimpan.

1. **Backend dulu.** Di editor Apps Script, timpa seluruh isi **4 berkas** dengan versi v2.2.1: `Kode.gs`, `Logika_Inti.gs`, `Logika_Modul.gs`, `Logika_Bisnis.gs`. Klik **Save**.
2. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy.** Jangan membuat *New deployment*, karena URL `/exec` akan berubah.
3. **Frontend.** Ekstrak `capten-care-frontend-v2.2.1.zip` lalu salin seluruh isinya ke folder repository (boleh menimpa semua; paket ini tidak berisi `js/config.js`).
4. `git add .` → `git commit -m "v2.2.1"` → `git push`. Tunggu GitHub Pages/Vercel selesai (±1 menit).
5. Buka aplikasi, tekan **Ctrl+Shift+R**. Kaki halaman harus tertulis **v2.2.1**; klik chip status koneksi → "Aplikasi v2.2.1 · server v1.2.1".
6. Pasang **backend dan frontend sekaligus** sebelum memberi akses tambahan. Dengan frontend lama, menu tambahan sudah muncul tetapi akan menolak saat dibuka.

**Akun Petty Cash lama.** Bila dulu ada akun Keuangan yang dibuat dengan sub-peran "Admin Petty Cash", akun itu sebelumnya tanpa sengaja mendapat akses Keuangan penuh (jurnal, gaji, laporan keuangan). Setelah update, akun itu menjadi Staf Petty Cash sesuai pilihan saat dibuat. Bila staf tersebut memang perlu akses Keuangan penuh, ubah sub-perannya menjadi kosong.

## Memperbarui dari v2.2.1 ke v2.2.2

Data, sheet, dan Script Properties **tidak berubah**. Tidak perlu `migrasiSkema()`, dan tidak ada izin Google baru.

1. **Backend dulu.** Di editor Apps Script, timpa seluruh isi **5 berkas** dengan versi v2.2.2: `Kode.gs`, `Logika_Modul.gs`, `Logika_Bisnis.gs`, `Logika_Dokumen.gs`, `DokumenEngine.gs`. Klik **Save**.
2. **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy.** Jangan membuat *New deployment*, karena URL `/exec` akan berubah.
3. **Frontend.** Ekstrak `capten-care-frontend-v2.2.2.zip` lalu salin seluruh isinya ke folder repository (boleh menimpa semua; paket ini tidak berisi `js/config.js`).
4. `git add .` → `git commit -m "v2.2.2"` → `git push`. Tunggu GitHub Pages/Vercel selesai (±1 menit).
5. Buka aplikasi, tekan **Ctrl+Shift+R**. Kaki halaman harus tertulis **v2.2.2**; klik chip status koneksi → "Aplikasi v2.2.2 · server v1.2.2".
6. **Periksa akun perawat** yang tugasnya tidak muncul dan pilih ulang tautannya (bagian 16).
7. Bila memakai template Google Docs, buka editor template → **Pratinjau dari Google Docs** untuk memastikan hasilnya.

Masih di v2.2.0? Timpa juga `Logika_Inti.gs` (6 berkas).

## 17. Hasil uji sebelum serah terima

- **Logika bisnis (Node):** seluruh aksi API lulus, termasuk RBAC, modul aktif/nonaktif, penggajian, invoice, impor dry-run.
- **Simulator Apps Script:** 55 eksekusi (setup, data demo, login semua peran, baca/tulis, TTD dokumen, verifikasi publik, antrean WA, pemicu) — lulus; token tidak pernah bocor ke respons maupun ke Sheets; tidak ada kunci (lock) yang tertinggal.
- **Peramban (Chromium):** 158 halaman pada 10 peran di layar 1440 px dan 390 px — 0 galat JavaScript, 0 ikon hilang, rata-rata pindah menu 95 ms; 408 tombol diklik otomatis — tidak ada yang mati.
- **Alur end-to-end:** 17/17 lulus (laporan A–H, dokumen ber-QR + PIN + verifikasi, blast per batch, formulir publik pasien & karir, branding tersimpan).

**Uji ulang v2.0.0 (mode demo, Chromium):**

- Semua menu pada 10 peran dibuka di 1440 px, ditambah tampilan 390 px (HP) untuk menu utama: 0 galat JavaScript. Item pertama setiap daftar kartu dibuka dan laci detailnya tampil.
- Alur end-to-end 17/17 lulus:
  - Akses Cepat Mode Demo
  - Laporan A–H: kirim kosong ditolak dengan 25 isian bertanda dan langsung pindah ke bagian bergalat; setelah lengkap, laporan terkirim
  - Home Visit: consent, foto wajib, dan checklist tersimpan di hasil tindakan
  - Kalender: klik tanggal dan filter chip
  - Timeline penugasan membuka laci
  - Transisi `fadeInUp` dan pill menu aktif

**Uji ulang v2.1.0 (mode demo, Chromium, 25 November 2026):**

- 158 halaman pada 10 peran di layar 1440 px, ditambah Profil Saya, Direktori Perawat, Dashboard, Laporan, dan Pengaturan (Halaman masuk, Tampilan & branding, Akun & peran) di layar 390 px: 0 galat JavaScript.
- Alur end-to-end lama 17/17 tetap lulus.
- Fitur baru 36/36 lulus:
  - Halaman masuk: kotak angka publik tidak ada; slideshow berganti otomatis; indikator dan klik titik; ganti skenario lewat panah, titik, dan keyboard; klik tanda vital menampilkan dan menutup grafik tren; klik linimasa menampilkan detail dan menggerakkan progres; kartu miring mengikuti kursor.
  - Admin halaman masuk: unggah gambar slide, ubah lama tampil dan efek, ubah skenario, pratinjau ikut berubah sebelum simpan; setelah disimpan, halaman masuk memakai gambar, efek, dan skenario baru.
  - Logo & favicon: panduan tampil; favicon berganti saat pratinjau; pratinjau warna yang belum disimpan dibatalkan saat pindah halaman; logo sidebar dan halaman masuk berganti setelah simpan; favicon bertahan setelah dimuat ulang.
  - Foto profil: unggah dari Profil Saya, avatar profil dan sidebar berfoto, tombol berganti jadi Ganti foto + Hapus, foto tampil bagi Admin di Direktori Perawat dan Akun & peran, Admin menghapus foto dengan alasan.
- Berkas `.gs` hasil sinkron identik dengan `js/logika-*.js` dan lolos cek sintaks.

**Uji v2.1.1 (simulator Apps Script, 30 November 2026):**

- Pemasangan pemicu diuji dalam 5 skenario, semuanya lulus:
  - proyek kosong: 5 pemicu terpasang;
  - pemicu gagal 2 kali lalu berhasil: dicoba ulang dengan jeda 2,5 dan 5 detik, 5 pemicu terpasang;
  - pemicu gagal terus: 4 pemicu lain tetap terpasang, dan log meminta `pasangTrigger()` dijalankan lagi;
  - dijalankan ulang: hanya pemicu yang kurang yang dipasang;
  - pemicu ganda dari versi lama: dirapikan menjadi tepat 5.
- `setupAppEnvironment()` di simulator memasang tepat 5 pemicu. Menjalankan `pasangTrigger()` sekali lagi tidak menambah pemicu.
- Masuk, boot, `publik.login`, unggah foto profil, dan peta foto staf di boot tetap lulus. Versi server yang tampil 1.1.1.
- Semua berkas `.gs` lolos cek sintaks. `Logika_*.gs` tetap identik dengan `js/logika-*.js`.

**Uji v2.2.2 (23 Desember 2026, simulator Apps Script + Chromium mode demo & mode server):**

- Simulator Apps Script 48/48 lulus. Tautan salah divisi ditolak di dua arah, dan akun lama yang salah tetap bisa dinonaktifkan. Penugasan mendatang terurut dari yang terdekat. 9 bentuk link Google Docs dikenali atau ditolak dengan benar. Pemeriksaan dokumen: tidak bisa dibuka, Word, di Sampah, placeholder salah (dengan saran ejaan), kurung tidak lengkap, tanpa placeholder, tanpa nomor/QR. Pratinjau PDF tidak memakai nomor resmi, tidak menyimpan PDF, membuang salinan sementara, dan tidak mengubah dokumen asli.
- Peramban (Chromium): 17/17 lulus di mode demo dan 24/24 di mode server. 0 galat JavaScript.
- Uji regresi: 490 hasil baca dari 10 akun demo dibandingkan dengan v2.2.1. Hasilnya identik, kecuali nomor versi server dan dua kolom baru di dashboard perawat.
- Uji v2.2.1 (24/24, 13/13) dan v2.2.0 (12/12) diulang dan tetap lulus. Sapuan 47 halaman × 2 mode × 3 ukuran layar: 0 galat JavaScript.
- Belum diuji: Google Docs dan konversi PDF di akun Google sungguhan (simulator memakai dokumen tiruan), serta perangkat iPhone/Android fisik.

**Uji v2.2.1 (18 Desember 2026, simulator Apps Script + Chromium mode demo & mode server):**

- Simulator Apps Script 24/24 lulus. Admin menyimpan akses tambahan dan server menyaring ADM/PRW/HV/HVK. Staf HV+PC: menu Home Visit dan Petty Cash ada, Jurnal tidak. Petty Cash ditolak bila diminta sebagai HV dan boleh sebagai PC (isi kas & ajukan ya, setujui tidak). Isi kas tersimpan. Home Visit ditolak bila diminta sebagai PC. Peran palsu (KEU, ADM) diabaikan. Cache server dipisah per peran, dan `batch` membawa peran per panggilan. Notifikasi PC sampai ke staf HV+PC. PIN 6 digit ditolak dan reset memberi sandi 10 karakter. Sub-peran lama `PC` dibaca sebagai Petty Cash. Akun ADM tidak menerima tambahan. Mencabut akses langsung menolak permintaan.
- Uji regresi: 49 aksi baca × 10 akun demo berperan tunggal (490 hasil) dibandingkan dengan v2.2.0. Hasilnya identik, kecuali nomor versi server dan kolom baru `peran_tambahan` yang kosong di daftar akun.
- Peramban (Chromium): 13/13 lulus di mode demo dan 14/14 di mode server. Form akun memuat Akses tambahan, peran sejenis dimatikan, dan peran ADM mematikan semua pilihan. Daftar akun menampilkan `+PC`, sidebar menampilkan menu gabungan dan label peran. Petty Cash terbuka sebagai PC dengan tombol Isi kas & Ajukan pengeluaran, isi kas tersimpan, lalu Home Visit kembali sebagai HV. Profil menampilkan akses tambahan, dan ke-12 menu staf terbuka tanpa penolakan. Mode server: permintaan dari halaman Petty Cash membawa `peran=PC`. 0 galat JavaScript.
- Uji v2.2.0 diulang di frontend v2.2.1: 12/12 lulus. Sapuan 47 halaman × 2 mode × 3 ukuran layar: 0 galat JavaScript.

**Uji v2.2.0 (12 Desember 2026, mode demo Chromium + simulator Apps Script):**

- Sintaks semua `.js` dan `.gs` lolos. `Logika_*.gs` identik byte-per-byte dengan `js/logika-*.js`.
- Sapuan 47 halaman (semua menu Admin + 13 tab Pengaturan) × 2 mode × 3 ukuran (1440, 1024, 390 px): 0 galat JavaScript.
- Uji perilaku 12/12 lulus: panah tab muncul sesuai arah gulir; klik panah & roda mouse menggeser; tab aktif di ujung terlihat; indikator selebar tab; ganti tab tanpa kedip kerangka; menu tersorot seketika; ketik di editor Halaman masuk → pratinjau berubah; pratinjau utuh; pilih Glass + ketik tagline → UI nyata berubah; pindah menu tanpa simpan → kembali; mode Glass terpasang sebelum halaman dirender.
- Simulator Apps Script 11/11 lulus: versi server 1.2.0; `gaya_ui` bawaan `clinical`, tersimpan `glass`, terbawa di `publik.tema`; Padat & Dikurangi tidak lagi direset; nilai tak dikenal dinormalisasi; kop Surat Tugas & invoice memakai logo baru.
- Logo vektor dijiplak dari PNG resmi: kecocokan bentuk 99,4% (beda hanya di piksel tepi).
- Belum diuji: konversi PDF di akun Google sungguhan dan perangkat iPhone/Android fisik.
