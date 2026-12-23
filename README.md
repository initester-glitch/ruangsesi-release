# RuangSesi — Rilis Resmi

Semua akun Muse Anda, rapi dalam satu ruang.

Repo ini khusus file rilis resmi RuangSesi dan manifest update
(`update.json`) yang dibaca aplikasi saat Anda menekan Cek update.
Kode sumber RuangSesi tidak ada di repo ini.

RuangSesi adalah aplikasi pihak ketiga multi-akun Muse untuk
Android dan PC Windows. Bukan aplikasi resmi Muse/Meta.

## Gratis dan Founder

Unduhan aplikasi Android dan PC Windows gratis untuk semua dari
repo publik ini. Fiturnya mengikuti tier yang Anda pakai, sama
di kedua platform.

Unduh langsung versi 0.7.42:

- Android (HP): https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.42/RuangSesi-0.7.42.apk
- PC Windows: https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.42/RuangSesi-0.7.42-win.zip

- Gratis: maksimal 2 akun, monitor kuota dan buka akun satu-satu,
  tanpa Meeting, Paket Lanjut, dan Brankas API key.
- Founder Rp99.000 untuk tahun pertama, bukan selamanya: akun
  tanpa batas, Meeting akun terpilih dalam satu ruang, Paket
  Lanjut, dan Brankas API key terenkripsi di perangkat Anda.
  Sisa slot dicek di halaman order:
  https://lynk.id/ruangsesi/k7xkkd8qey2m

Satu lisensi Founder berlaku di Android dan PC sekaligus. Tidak
ada pembelian PC terpisah: file aplikasi yang sama dipakai Gratis
dan Pro, yang membedakan kode lisensi yang Anda aktifkan di dalam
aplikasi. Halaman Lynk adalah tempat order lisensinya, bukan
tempat membeli file PC.

Versi PC masih terus disempurnakan dari pemakaian nyata. Kalau
menemukan kendala di PC Anda, laporkan ke email support di bawah
supaya bisa diperbaiki.

## Update dan pemasangan

Aplikasi memeriksa `update.json` di repo ini, mengunduh file
rilisnya, dan memverifikasi SHA-256 sebelum dipasang. Di Android,
paket, versi yang lebih baru, dan tanda tangan yang sama juga
diperiksa sebelum pemasang sistem Android berjalan; konfirmasi
sistem Android tetap muncul. Karena dipasang dari luar Play
Store, Android dapat menampilkan peringatan Play Protect; pilih
**Tetap instal** untuk melanjutkan. Di PC, file ZIP terverifikasi
diunduh ke folder Downloads untuk Anda ekstrak menimpa sesudah
aplikasi ditutup, akun dan lisensi tetap utuh. Windows dapat
menampilkan peringatan SmartScreen karena aplikasi PC belum
ditandatangani sertifikat berbayar; pilih **More info**, lalu
**Run anyway** untuk melanjutkan.

## Brankas API key dan keamanan

- Brankas API key menyimpan kunci Anda sendiri terenkripsi di
  perangkat. Integrasi Gemini, OpenAI, dan ElevenLabs memakai
  kunci Anda untuk ringkasan Meeting dan Paket Lanjut, terjemahan,
  dan voice-over, langsung dari aplikasi ke layanan yang Anda
  pilih. Kunci Simular dan InstaBox juga bisa disimpan di
  brankas yang sama. Biaya pemakaian kunci ditanggung pemilik
  kunci sesuai tarif layanan masing-masing.
- RuangSesi fokus mengurus akun dan sesi Anda, jadi tidak
  membawa VPN, SOCKS5, atau proxy per akun. Koneksi mengikuti
  jaringan yang Anda pakai, dan status IP terbaca dari cek
  manual yang Anda tekan sendiri.
- RuangSesi tidak meminta atau menyimpan password Anda; login
  langsung ke muse.ai lewat HTTPS, dan sesi akun tersimpan di
  perangkat Anda sendiri.

Support hanya lewat email supportruangsesi@gmail.com. Jangan
kirim password, kode OTP, kunci API, atau kode lisensi ke chat
mana pun.
