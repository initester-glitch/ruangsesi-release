# RuangSesi — Rilis Resmi

Semua akun AI Anda, rapi dalam satu ruang.

Repo ini khusus file rilis resmi RuangSesi dan manifest update
(`update.json`) yang dibaca aplikasi saat Anda menekan Cek update.
Kode sumber RuangSesi tidak ada di repo ini.

RuangSesi adalah aplikasi pihak ketiga multi-akun Muse untuk
Android, PC Windows, dan extension browser pendamping. Bukan
aplikasi resmi Muse/Meta.

## Gratis dan Founder

- Gratis: maksimal 2 akun, monitor kuota dan buka akun satu-satu,
  tanpa Meeting, Paket Lanjut, dan Brankas API key.
- Founder Rp99.000 untuk tahun pertama, bukan selamanya: akun
  tanpa batas, Meeting akun terpilih dalam satu ruang, Paket
  Lanjut, dan Brankas API key terenkripsi di perangkat Anda.
  Sisa slot dicek di halaman order:
  https://lynk.id/ruangsesi/k7xkkd8qey2m

File aplikasi yang sama dipakai Gratis dan Pro; yang membedakan
kode lisensi yang Anda aktifkan di dalam aplikasi. Pembeli Founder
tetap menerima file lewat Lynk.

## Update

Aplikasi memeriksa `update.json` di repo ini, mengunduh file
rilisnya, dan memverifikasi SHA-256 sebelum dipasang. Di Android,
paket, versi yang lebih baru, dan tanda tangan yang sama juga
diperiksa sebelum pemasang sistem Android berjalan; konfirmasi
sistem Android tetap muncul. Di PC, file ZIP terverifikasi
diunduh ke folder Downloads untuk Anda ekstrak menimpa sesudah
aplikasi ditutup, akun dan lisensi tetap utuh. Windows bisa
menampilkan peringatan SmartScreen karena aplikasi PC belum
ditandatangani sertifikat berbayar.

## Terus terang

- Ringkasan Gemini dengan API key sudah teruji kunci asli di
  Android. OpenAI dan ElevenLabs belum teruji kunci asli.
  Simular dan InstaBox baru bisa disimpan di brankas, belum
  terintegrasi.
- Tidak ada VPN bawaan, SOCKS5, atau proxy per akun. IP hanya
  status terbaca dari cek manual yang Anda tekan sendiri.
- RuangSesi tidak meminta atau menyimpan password Anda; login
  langsung ke muse.ai lewat HTTPS.

Support hanya lewat email supportruangsesi@gmail.com. Jangan
kirim password, kode OTP, kunci API, atau kode lisensi ke chat
mana pun.
