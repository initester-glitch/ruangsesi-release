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

Unduh langsung versi 0.7.46:

- Android (HP): https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.46/RuangSesi-0.7.46.apk
- PC Windows: https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.46/RuangSesi-0.7.46-win.zip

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

## Yang baru di 0.7.46

- Semua fitur status final, teks penjelasan versi final
  bukan beta.
- Monitor diperbaiki: status Mengecek kuota tidak dobel
  dan tidak nyangkut, antrean tertulis Antre cek kuota,
  nama akun utuh tidak terpotong, probe kuota berhenti
  jelas maksimal 35 detik per akun.
- Alur lebih praktis: Broadcast satu ketuk dari Beranda,
  fitur sering dipakai dekat, yang jarang di Semua Fitur,
  satu pintu per fitur tanpa menu dobel.
- Email Sekali Pakai lewat attachments.email dengan API
  key milik sendiri, MCP Hub tes handshake asli, Pairing
  dan Grup, Auto Approve hanya prompt aman (mati bawaan,
  hapus, bayar, kirim, publish, password, dan OTP tetap
  manual).
- Platform AI lain sesi terpisah per akun.
- Kerja Bareng dan proxy bawa sendiri Pro/Founder tetap
  ada. RuangSesi tidak menyediakan server proxy dan ini
  bukan VPN bawaan.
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

SHA-256 versi 0.7.46:

- `RuangSesi-0.7.46.apk`:
  `58ca3436fc40edfe0db14367f01b4c2c1f84a43aa8ca048a570f9ca37809111d`
- `RuangSesi-0.7.46-win.zip`:
  `810ab15a5fb5c4f8007206cbbf82d5fff4ec8aeee77edbdd66c1242ffccd7331`

Support hanya lewat email supportruangsesi@gmail.com. Jangan
kirim password, kode OTP, kunci API, atau kode lisensi ke chat
mana pun.
