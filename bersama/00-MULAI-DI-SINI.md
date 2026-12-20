# Folder Bersama Muse Office — Mulai di Sini

Satu folder, empat divisi. Divisi tidak ngobrol langsung antar akun;
mereka ketemu lewat folder ini + papan tugas. Koordinator: chat make.fun utama.

## Peta file

| File | Isi | Siapa baca | Siapa nulis |
|---|---|---|---|
| `00-MULAI-DI-SINI.md` | peta + cara pakai | semua | koordinator |
| `01-ATURAN-MAIN.md` | pagar mutlak + pembagian divisi | semua, sebelum kerja | koordinator saja |
| `02-PLAYBOOK.md` | metode menang (field-first, hook gate, blacklist) | semua, sebelum build | koordinator + Revisi (pelajaran hasil) |
| `03-TUGAS-DIVISI-GAME.md` | peran + tugas aktif Divisi Game | Game | koordinator |
| `04-TUGAS-DIVISI-RISET.md` | peran + tugas aktif Divisi Riset | Riset | koordinator |
| `05-TUGAS-DIVISI-BOUNTY.md` | peran + tugas aktif Divisi Bounty $2 | Bounty | koordinator |
| `06-TUGAS-DIVISI-REVISI.md` | peran + tugas aktif Divisi Revisi | Revisi | koordinator |
| `07-PAKET-IDE.md` | template + paket ide dari Riset | Game, Bounty | Riset |
| `08-PAPAN-HASIL.md` | hasil, peringkat, cair vs target $10 | semua | Revisi + koordinator |
| `09-AUDIT-REVISI.md` | diagnosis revisi + pelajaran kalah/menang | semua | Revisi |
| `10-GATE-DAN-BLOCKER.md` | antrean gate parkir + aturan tap | semua | koordinator |
| `papan-tugas.json` / `gate.json` | data mesin buat aplikasi (cadangan lokal) | aplikasi | otomatis |
| `status.json` (repo) | papan tugas hidup, update otomatis ±15 menit | semua + aplikasi | otomatis |

## Cara divisi pakai (tiap mulai kerja)

1. Baca `01-ATURAN-MAIN.md` + file tugas divisimu (`03`–`06`).
2. Baca papan tugas hidup (`status.json` di repo status / Papan Tugas aplikasi):
   bounty siapa, deadline kapan. **Satu bounty satu pemilik** — sudah ada pemiliknya, jangan dobel garap.
3. Baca `02-PLAYBOOK.md` sebelum build/revisi apa pun. Baca `07-PAKET-IDE.md`
   kalau Riset sudah menyiapkan paket buat bounty-mu — jangan riset ulang dari nol.
4. Kerja di **side chat khusus divisimu**, jangan dicampur ke main chat akun itu.
5. Selesai / submit / blocker: lapor ke koordinator (chat make.fun utama),
   bahasa Indonesia santai, cuma submit atau blocker persisnya.
6. Hasil keluar: Revisi catat di `08-PAPAN-HASIL.md` + pelajaran di `09-AUDIT-REVISI.md`.

## Sumber kebenaran

- Papan tugas hidup: `status.json` repo status (otomatis dari data make.fun nyata).
  Folder ini tidak mengarang status; kalau data kosong, tampil "belum ada tugas".
- Aturan: `01` + `02`. Kalau ada konflik dengan ingatan lama, dua file ini menang.
- Tidak ada email, kunci, wallet, atau secret di folder ini. Jangan pernah menulisnya ke sini.
