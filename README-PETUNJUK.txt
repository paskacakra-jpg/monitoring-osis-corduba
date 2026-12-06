MONITORING OSIS CORDUBA - PWA GRATIS
===================================

ISI PAKET
- index.html              Tampilan pembuka aplikasi
- config.js               Tempat memasukkan URL Apps Script
- manifest.webmanifest    Identitas aplikasi yang bisa dipasang
- sw.js                   Service worker untuk PWA
- icons/                  Ikon OC 192 dan 512 piksel

PENTING
Paket ini adalah "aplikasi pembungkus PWA". Dashboard dan seluruh fungsi tetap
dijalankan oleh Web App Google Apps Script yang sudah Mas Faris buat. Perangkat
harus online untuk membaca database, memperbarui progres, dan mengunggah bukti.
File PWA sendiri tidak mengubah database.

LANGKAH 1 - ATUR URL APPS SCRIPT
1. Buka file config.js.
2. Ganti teks TEMPEL_URL_WEB_APP_APPS_SCRIPT_DI_SINI dengan URL deployment
   Web App Apps Script milik Monitoring OSIS Corduba.
3. Pastikan URL berakhiran /exec.
4. Simpan.

LANGKAH 2 - IZINKAN APLIKASI DITAMPILKAN DI DALAM PWA
Di Code.gs, cari fungsi doGet() yang sekarang melayani file "MONITORING OSIS".
Ubah menjadi seperti ini (pertahankan nama file HTML yang sudah ada):

function doGet() {
  return HtmlService.createHtmlOutputFromFile("MONITORING OSIS")
    .setTitle("Monitoring OSIS Corduba 2026/2027")
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}

Simpan Code.gs, lalu Deploy > Manage deployments > Edit > New version > Deploy.
Gunakan URL /exec dari deployment yang sudah diperbarui.

CATATAN KEAMANAN:
ALLOWALL mengizinkan halaman Apps Script ditampilkan di dalam bingkai situs lain.
Jangan gunakan untuk aplikasi yang memuat data rahasia. Sistem saat ini juga
memiliki fungsi pembaruan progres dan upload bukti yang dapat dipanggil oleh
pengguna yang memiliki akses ke aplikasi; jangan bagikan tautan ke publik umum
sebelum aturan akses tersebut ditinjau.

LANGKAH 3 - HOSTING GRATIS DI GITHUB PAGES
1. Buat akun GitHub jika belum punya.
2. Buat repository baru, misalnya: monitoring-osis-corduba.
3. Upload seluruh isi folder paket ini ke bagian utama/root repository.
   Pastikan index.html, config.js, manifest.webmanifest, dan sw.js berada
   sejajar di root, bukan berada di dalam folder tambahan.
4. Buka Settings repository > Pages.
5. Pada Build and deployment pilih "Deploy from a branch".
6. Pilih branch "main" dan folder "/ (root)", lalu Save.
7. Tunggu sampai GitHub Pages memberi alamat HTTPS.

LANGKAH 4 - PASANG DI HP
Android:
1. Buka alamat GitHub Pages di Chrome.
2. Tunggu aplikasi tampil.
3. Pilih "Pasang Aplikasi" jika muncul, atau menu Chrome > Install app/
   Tambahkan ke layar utama.

iPhone:
1. Buka alamat GitHub Pages melalui Safari.
2. Tekan tombol Share.
3. Pilih "Add to Home Screen" / "Tambahkan ke Layar Utama".
4. Tekan Add.

BAGIKAN alamat GitHub Pages kepada pengurus OSIS. Mereka dapat memasangnya
sendiri dari HP masing-masing.

BATASAN
- PWA ini membutuhkan internet untuk memakai dashboard Apps Script.
- Ini bukan APK Android dan bukan aplikasi App Store.
- GitHub Pages gratis untuk repository publik.
- Penyimpanan Google Drive, kuota Apps Script, dan kapasitas akun Google tetap
  mengikuti batas layanan Google.
