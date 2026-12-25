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

Unduh langsung versi 0.7.43:

- Android (HP): https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.43/RuangSesi-0.7.43.apk
- PC Windows: https://github.com/initester-glitch/ruangsesi-release/releases/download/v0.7.43/RuangSesi-0.7.43-win.zip

- Gratis: maksimal 2 akun, monitor kuota dan buka akun satu-satu.
  Meeting, Paket Lanjut, dan Brankas API key untuk Pro/Founder.
- Founder Rp99.000 untuk tahun pertama: akun tanpa batas,
  Meeting akun terpilih dalam satu ruang, Paket Lanjut, dan
  Brankas API key terenkripsi di perangkat Anda. Sisa slot dicek
  di halaman order: https://lynk.id/ruangsesi/k7xkkd8qey2m

Satu lisensi Founder berlaku di Android dan PC sekaligus. Tidak
ada pembelian PC terpisah: file aplikasi yang sama dipakai Gratis
dan Pro, yang membedakan kode lisensi yang Anda aktifkan di dalam
aplikasi. Halaman Lynk adalah tempat order lisensinya, bukan
tempat membeli file PC.

## Update dan pemasangan

Di Android, Cek update hanya membaca nomor versi terbaru dari
manifest. Versi baru diambil dari halaman unduhan resmi
https://ruangsesi.vercel.app lalu dipasang menimpa versi
sebelumnya; jangan uninstall, akun, sesi, dan lisensi tetap utuh.
Bila Android meminta pemindaian keamanan, pilih **Pindai
aplikasi** untuk melanjutkan dari file resmi.

Di PC, Cek update membaca manifest yang sama, mengunduh file ZIP
rilis ke folder Downloads, dan memverifikasi SHA-256 sebelum
foldernya dibuka. Tutup aplikasi, ekstrak menimpa, akun dan
lisensi tetap utuh. Bila Windows menampilkan SmartScreen, pilih
**More info**, lalu **Run anyway** untuk melanjutkan dari file
resmi ini.

SHA-256 versi 0.7.43:

- `RuangSesi-0.7.43.apk`:
  `662961a8631a8402009897567644765f43813093c89c4caad0a9bc3766ca8eff`
- `RuangSesi-0.7.43-win.zip`:
  `62215c1c590c060468e058978b0b95f38bcdf3b92d1af2f9ad49e8b8b6d7d8e7`

## Brankas API key dan keamanan

- Brankas API key menyimpan kunci Anda sendiri terenkripsi di
  perangkat, tampil hanya 4 karakter terakhir. Gemini meringkas
  Meeting dan Paket Lanjut, ElevenLabs membuat suara, OpenAI
  meringkas dan menerjemahkan, langsung dari aplikasi ke layanan
  yang Anda pilih saat tombolnya ditekan. Simular dan InstaBox
  tersedia di brankas untuk disimpan rapi. Biaya pemakaian kunci
  memotong akun layanan Anda sendiri.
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
