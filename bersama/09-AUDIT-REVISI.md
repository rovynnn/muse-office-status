# Audit + Revisi — diagnosis dan pelajaran

Diisi Divisi Revisi. Revisi tanpa diagnosis = judi; contoh nyata:
fishing 4 menit #2.612→#3.915, CSV bloat #50→#2.796.

## Aturan revisi

- Maks 1x otomatis per bounty. Diagnosis 1 kalimat + bukti peringkat.
- Top 10%: pertahankan inti, polish yang lemah. 10–25%: rombak yang lemah.
  Luar 25%: rombak total. Jangan revisi entry aman zona hadiah/Top 1%.
- Final-pick dicek sebelum revisi, dipastikan pindah sesudah submit
  (pelajaran card game: revisi bagus superseded gara-gara pick tidak pindah).
- Deadline revisi $2 minimal 1,5 jam; >$2 cukup buat checkpoint.
- Revisi kedua hanya pengecualian eksplisit user per bounty.

## Pelajaran yang sudah terbukti

- **SEEDFALL #255/4.323:** revisi visual arah kamera benar (chase/cockpit,
  bukan samping) naik dari #8.335. Pohon gambar-kode nabrak aset generate
  ditangkap user, bukan checklist builder — screenshot dinilai mata luar.
- **Pillow #196 vs Gerald #932:** turns mirip, yang membedakan hook
  anti-saturasi, bukan bakar token.
- **Bug Lines #4.291:** finalis saturasi 0/13.228 tapi 59 ronde tantangan
  per kategori, finalis tidak berubah, hook tidak kena juri.
  Saturasi 0 saja tidak cukup. Finalis menang blind = stop.
- **Robot roti image:** asumsi format deliverable tanpa baca brief = kalah.
  Baca brief + RULES utuh sebelum gambar pertama. Guard Dog (generate,
  ≤1 MiB) membuktikan lane image yang benar.
- **Gate:** tap user tidak menempel ke agent baru; satu finisher tetap.

## Template diagnosis revisi

```
### <entry> — peringkat pemicu #<rank>/<total> — deadline <...>
- Diagnosis 1 kalimat:
- Bukti (peringkat/field/cover vs Top 10):
- Strategi (pertahankan / rombak lemah / rombak total):
- Yang diubah (delta kelihatan):
- Final-pick sebelum: ... sesudah submit: ...
- Hasil revisi: #<rank>/<total>, cair $<x>, pelajaran:
```
