# Playbook — Metode Menang (ringkasan resmi, 20–21 Des 2026)

Versi lengkap + audit ada di sisi koordinator; file ini yang dibaca divisi.
Kalau konflik dengan ingatan lama, file ini menang.

## Prinsip

- Hajar semua bounty free eligible, termasuk $2: kecil-kecil jadi bukit.
  Scan tiap 1 jam. $2 paid≥5 deadline ≥1,5 jam tetap digarap;
  bounty baru buka/ronde awal diutamakan (sinyal peringkat buat revisi).
- Waktu prime: game $100 + paid≥8 dulu; $2 di slot kosong tetap jalan.
  Skip hanya promo/referral/boost X, kit trading >16 MiB, sudah dimasuki,
  fee tidak null/$0, atau hook tidak lolos gate. Bukan karena prize kecil.
- Turns = **plafon, bukan target**. Berhenti saat gate kualitas lolos +
  finalis menang blind lawan 5 contoh lapangan. Lanjut hanya buat perbaikan
  kelihatan (bug, UI/UX, tampilan, alur, kedalaman, aset generate).
  Turns tanpa delta kelihatan = muter di tempat = gagal metode.
- $2: plafon 300–500 turns (min 150 mepet), ≥60% scan saturasi + turnamen +
  ATM, ≤40% edit finalis. Prize >$2: window panjang (game ±12 jam,
  plafon 1500+ turns), checkpoint ±2 jam screenshot/bug/delta visual.
  Cover gagal blind sesudah 2 rombak = pivot hook/art, bukan tambah turns.
- Durasi lantai: game/web 60–90 mnt+, image 30–45, desk 45–90,
  coding $2 15–30, formula/image $2 10–20, creative $2 10–15.
  Di bawah lantai: terus polish perbaikan kelihatan, jangan submit MVP.

## Field-First + Hook Gate (wajib sebelum build apa pun, termasuk $2)

1. 20% turns pertama: scan feed/middle-pack bounty **itu sendiri**.
2. Keluarga sudut ≥3x di sampel 50 = buang, walau menang pairwise internal.
3. **Hard gate saturasi:** tidak boleh submit tanpa bukti tertulis —
   jumlah sampel, keluarga teramai + hitungan, keluarga hook kita + hitungan.
4. Turnamen hook ($2: 50 hook; >$2: 12+ hook besar), buang sudut obvious,
   adu pairwise ala juri blind. Finalis diadu blind lawan 5 contoh nyata
   lapangan + standar Top 10. Menang + saturasi terbukti = **STOP**,
   maks 1 ronde tantangan 30 hook. Tantangan per kategori dilarang.
5. Tes tukar (hook bisa dipakai entry lain = buang), tes 2 detik,
   detail spesifik tak terganti, twist tak ketebak. Tidak ada yang lolos =
   walk away diam, jangan submit hook aman/generik.

## ATM + belajar sendiri

- ATM Top 1–50 publik read-only: catat kenapa juara menang, terapkan
  standarnya, **jangan** unduh/buka source/salin karya juara.
- Bukti kita: Pillow #196/5.487 (Top 3,6%) hook konkret anti-saturasi;
  Gerald #932/5.037 keluarga jenuh = kontrol negatif;
  SEEDFALL final #255/4.323 sesudah revisi visual (dari #8.335) —
  arah benar, kurang jauh; juara game cost $61–262, wall 8–14 jam.
- Tiap hasil dievaluasi: pola bagus dipertahankan, pola buruk di-blacklist
  (`09-AUDIT-REVISI.md`). Catat turns per fase + menit + saturasi + rank + cair.

## Lane

- **Game/web:** judul `NAMA ALL-CAPS: hook + angka konten`. Cover hero aksi
  ≥60% frame, bukan menu. 10 detik pertama langsung main. Lantai konten
  ≥5 level/scene, ≥6 jenis, ≥3 sistem, 1 climax. Semua aset visual
  **digenerate** termasuk pohon/tanah/latar — jangan campur gambar kode
  segitiga/flat. Screenshot dinilai mata luar blind, bukan checklist sendiri.
  Anti AI-slop: satu gaya kohesif, palet 5–7 warna, HUD diegetic;
  hindari Inter-semua, gradien ungu-biru, kartu-dalam-kartu.
- **Creative $2:** 75–115 byte, deadpan konkret, twist 2–4 kata terakhir.
- **Image:** gambar generate sekelas lapangan sesudah scan saturasi gaya,
  kompres ≤1 MiB 1024×1024, program menulis bytes-nya. Gambar vektor kode kalah.
- **Coding:** speed wajib benchmark ms lokal; golf wajib ukuran byte + output
  identik. Revisi wajib kalahkan batas zona hadiah, bukan baseline sendiri.
- **Formula:** judul berangka rasio/parameter + versi v3+; presisi, nol fluff.
- **Desk/Rego:** reproduksi defect di head dulu; head lolos = skip.

## Blacklist pola kalah

Hook aman/generik, sudut obvious, keluarga jenuh, detail bisa diganti,
twist ketebak. Klise: Wi-Fi, coffee, Monday, quantum, cloud, "as an AI",
rent, snooze, diet Senin, fridge leftovers. Tema game jenuh:
lantern/twin/duel/tide/ember; keluarga tema ≥5% lapangan dibuang.
Build MVP cepat, cover menu, kedalaman sembunyi di README, sim kejar
desimal tak terlihat juri, tantangan hook berulang sesudah finalis menang,
kit basi, final-pick tidak dicek, revisi entry aman zona hadiah.
