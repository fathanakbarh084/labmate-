LabMate - Sistem Pengelolaan Peminjaman dan Pengembalian Alat Praktikum

CARA MENJALANKAN DI VS CODE
1. Ekstrak ZIP dengan Extract All, lalu di VS Code pilih File > Open Folder dan buka folder hasil ekstrak.
2. Buka terminal VS Code (Ctrl + `) dan jalankan:  npm start
   (tidak perlu npm install, proyek ini tanpa library tambahan; syaratnya Node.js terpasang)
3. Buka  http://localhost:3000  (Ctrl + klik linknya di terminal).
4. Hentikan server dengan Ctrl + C.

Alternatif tanpa Node.js: install extension "Live Server", klik kanan public/index.html > Open with Live Server.

STRUKTUR
- server.js          : server lokal sederhana
- package.json       : perintah npm start
- public/index.html  : struktur halaman
- public/style.css   : tampilan
- public/script.js   : logika program

PETA KODE UNTUK BAB III (public/script.js)
- OOP, Parent Class : KalkulatorPeminjaman (perhitungan murni)
- OOP, Child Class  : LayananPeminjaman extends KalkulatorPeminjaman (aturan keputusan, ajukan, kembalikan, antrean)
- Asynchronous      : Repository (IndexedDB) dan semua method async/await pada LayananPeminjaman
- Tampilan/kontrol  : AplikasiLabMate
Catatan: tidak memakai ORM Sequelize (itu library Node.js). Repository adalah pola penyimpanan buatan sendiri.
Data tersimpan di IndexedDB browser.
