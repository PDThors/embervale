# Embervale — Open World Adventure

Game open-world 2D orisinal dalam satu file HTML. Tanpa aset eksternal, tanpa internet — cukup buka `index.html` di browser desktop (atau HP) dan main.

## Cerita & Tujuan
Lembah Ember kehilangan **8 Kristal Fajar**. Jelajahi dunia terbuka seluas 5200×5200 (desa, hutan, danau, padang, pegunungan, jaringan jalan), temui 6 warga untuk petunjuk, kumpulkan semua kristal, lalu nyalakan kembali **Kuil Fajar** di timur laut untuk menamatkan game. Layar kemenangan menampilkan waktu tempuh dan jumlah warga yang ditemui.

## Cara Main
| Tombol | Aksi |
|---|---|
| `W A S D` / tombol panah | Bergerak / menyetir |
| `Shift` | Lari / turbo mobil |
| `E` | Bicara dengan warga, ambil kristal, sentuh altar |
| `F` | Naik / turun mobil |
| `M` | Suara on/off |

Layar sentuh didukung (tombol arah + E + mobil + turbo muncul otomatis).

## Fitur
- **Dunia terbuka** satu peta besar yang bisa dijelajahi bebas — bukan arena/level-select
- **Jalan kaki & kendaraan**: mobil merah di desa, lebih kencang di jalan daripada rumput, turbo dengan Shift
- **6 NPC** dengan dialog dan petunjuk lokasi kristal (Nenek Sari, Bima, Rara, Pak Darma, Tania, Kakek Wira)
- **Hewan liar** (rusa, kelinci, rubah) yang kabur saat didekati
- **Siklus siang–malam** (1 hari = 6 menit) dengan cahaya lentera pemain di malam hari
- **Minimap** + panah penunjuk objektif dengan jarak
- **Tabrakan** dengan pohon, rumah, batu; berenang pelan di danau
- Efek suara synth bawaan (WebAudio), semua grafis digambar kode (Canvas) — 100% orisinal

## File
- `index.html` — game lengkap (HTML/CSS/JS satu file, ~35 KB)
- `screenshot-title.png`, `screenshot-gameplay.png` — tangkapan layar

## Tes
- `node --check` pada JavaScript: lolos tanpa error sintaks
- Headless Chromium: halaman judul & gameplay ter-render normal
- Mode self-test `index.html?autotest` mensimulasikan jalan, menyetir, bicara NPC, mengumpulkan 8 kristal, dan menang → `AUTOTEST won=true crystals=8/8`

## make.fun bounty

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/PDThors/embervale/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/PDThors/embervale/reward.svg)

Bounty page: https://make.fun/bounty/best-open-world-game-20261224-0000
