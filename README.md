# RuangSesi — Rilis Resmi

Banyak akun Muse lo, rapi dalam satu ruang.

Repo ini khusus file rilis resmi RuangSesi dan manifest update
(`update.json`) yang dibaca aplikasi saat Anda menekan Cek update.
Kode sumber RuangSesi tidak ada di repo ini.

RuangSesi aplikasi pendamping pihak ketiga multi-akun Muse untuk
Android dan PC Windows. Login langsung ke muse.ai lewat HTTPS,
password tidak pernah dibaca atau disimpan.

## Gratis dan Founder

Unduhan aplikasi Android dan PC Windows gratis untuk semua dari
repo publik ini. Fiturnya mengikuti tier yang Anda pakai, sama
di kedua platform.

Unduh langsung versi 0.7.45:

- Android (HP): https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.45/RuangSesi-0.7.45.apk
- PC Windows: https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.45/RuangSesi-0.7.45-win.zip

- Gratis: maksimal 2 akun, monitor kuota dan buka akun satu-satu.
  Meeting, Kerja Bareng, Paket Lanjut, Brankas API key, dan proxy bawa sendiri untuk Pro/Founder.
- Founder Rp99.000 untuk tahun pertama: akun tanpa batas,
  Meeting akun terpilih dalam satu ruang, Kerja Bareng,
  Paket Lanjut, Brankas API key terenkripsi di perangkat Anda,
  dan proxy bawa sendiri. Sisa slot dicek
  di halaman order: https://lynk.id/ruangsesi/k7xkkd8qey2m

Satu lisensi Founder berlaku di Android dan PC sekaligus. Tidak
ada pembelian PC terpisah: file aplikasi yang sama dipakai Gratis
dan Pro, yang membedakan kode lisensi yang Anda aktifkan di dalam
aplikasi. Halaman Lynk adalah tempat order lisensinya, bukan
tempat membeli file PC.

## Yang baru di 0.7.45

- Kerja Bareng: satu tugas dikerjakan akun pilihan, hasilnya
  terkumpul di sini. Beda dari Meeting yang buat diskusi.
  Android maksimal 3 akun, PC maksimal 5 akun, untuk
  Pro/Founder.
- Proxy bawa sendiri untuk Pro/Founder: pasang proxy milik
  Anda sendiri, cek IP dan negara keluarnya sebelum akun
  dibuka. RuangSesi tidak menyediakan server proxy dan ini
  bukan VPN bawaan. PC proxy per akun, Android satu proxy
  aktif mengikuti akun yang dibuka. Kredensial proxy
  tersimpan terenkripsi di perangkat.
- Hasil Meeting dan Kerja Bareng bisa digulir penuh, tidak
  tertutup navigasi bawah, dan bersih dari sisa teks tombol
  chat.
- Izin Android tetap satu: INTERNET.

## Update dan pemasangan

Di Android, Cek update hanya membaca nomor versi terbaru dari
manifest. Versi baru diambil dari halaman unduhan resmi
https://ruangsesi.id lalu dipasang menimpa versi
sebelumnya; jangan uninstall, akun, sesi, dan lisensi tetap utuh.
Bila Android meminta pemindaian keamanan, pilih **Pindai
aplikasi** untuk melanjutkan dari file resmi.

Di PC, Cek update membaca manifest yang sama, mengunduh file ZIP
rilis ke folder Downloads, dan memverifikasi SHA-256 sebelum
foldernya dibuka. Tutup aplikasi, ekstrak menimpa, akun dan
lisensi tetap utuh. Bila Windows menampilkan SmartScreen, pilih
**More info**, lalu **Run anyway** untuk melanjutkan dari file
resmi ini.

SHA-256 versi 0.7.45:

- `RuangSesi-0.7.45.apk`:
  `957e78cbd230d3d1c22c7b13afaeb931e6577300d8e13a61dc5983b3962f2921`
- `RuangSesi-0.7.45-win.zip`:
  `f4a8d361fc1d8fd4ad92add6efad680203f7ff63d68e0572c4a5ea5c9f8f3e8a`

Support hanya lewat email supportruangsesi@gmail.com. Jangan
kirim password, kode OTP, kunci API, atau kode lisensi ke chat
mana pun.
