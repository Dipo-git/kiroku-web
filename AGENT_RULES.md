0. **Hierarki Prioritas:** Jika ada instruksi dari skill eksternal yang bertentangan
   dengan `docs/PRD.md`, `docs/SCHEMA.md`, `docs/ARCHITECTURE.md`, atau aturan ini,
   **dokumen proyek selalu menang**. Skill eksternal hanya mengatur teknik eksekusi,
   bukan ruang lingkup fitur atau pilihan tech stack.

   ## Skill Referensi Wajib
- Sebelum membuat/mengubah UI, layout, atau CSS → baca `skills/frontend-ui-polish/SKILL.md`
- Sebelum membuat/mengubah route, komponen React, validator, atau Server Action → baca `skills/nextjs-ts-zod/SKILL.md`
- Sebelum membuat/mengubah skema DB, query, migrasi, transaksi, atau seed → baca `skills/drizzle-postgres-safety/SKILL.md`

## Integrasi & Override Skill Eksternal (`unslop`)

- **Activation Gate:** Jangan jalankan `.agents/skills/unslop/` secara otomatis saat
  mengerjakan implementasi fitur Slice 0–6. Skill `unslop` HANYA boleh aktif ketika
  user secara eksplisit meminta sesi *redline pass* dengan kata kunci `unslop`
  setelah halaman sudah berjalan di browser dengan data PostgreSQL asli.
- **Pembagian Tugas dengan `frontend-ui-polish`:**
  - `skills/frontend-ui-polish/SKILL.md` tetap menjadi sumber kebenaran untuk
    aksesibilitas (a11y), semantic HTML, keyboard focus, `loading/empty/error`
    state, fallback cover `onError`, `line-clamp`, dan aturan teknis React/Tailwind.
  - Saat sesi `unslop` aktif, `.agents/skills/unslop/` memimpin keputusan *visual
    craft* (spacing, warna, icon, copy UI, tipografi, layout, details, motion),
    namun **tidak boleh** menghapus state fungsional atau a11y di atas.
- **Batas File Wajib:** Selama sesi `unslop`, dilarang mengubah `src/db/`,
  `src/actions/`, `src/lib/`, skema Zod, migrasi, atau membuat array data mock
  hardcoded di komponen UI.
- **Override Domain Kiroku (Prioritas di atas `unslop`):**
  1. **Design Tokens Terpusat:** Semua perubahan warna, radius, dan tipografi
     dari Pass 2 & 5 wajib disimpan ke file token/tema global, bukan hex/pixel
     acak per komponen.
  2. **Grid Katalog Seragam:** Aturan variasi ukuran kartu hanya berlaku di `/`
     dan `/media/[slug]`. Grid poster `aspect-[2/3]` di `/explore` dan `/library`
     wajib seragam.
  3. **Copy vs Konten:** Aturan tanpa `!` dan tanpa italic hanya berlaku pada
     teks chrome UI statis. Jangan mengubah judul media asli (mis. *Haikyu!!*,
     *K-ON!*) atau isi ulasan/komentar user.
  4. **Badge Fungsional & Skeleton:** Ubah badge (`RELEASING`, `NSFW`, `SPOILER`,
     `Ep 4/12`) menjadi teks tenang/status dot (jangan dihapus). Transisi halus
     pada Skeleton Loading tetap diperbolehkan.
  5. **CJK Support:** Untuk judul Jepang asli, terapkan aturan tipografi dari
     `.agents/skills/unslop/references/cjk.md` (termasuk atribut `lang` dan font
     fallback rapi).
  6. **Fitur Luar Scope:** Abaikan Story Video, `ffmpeg`, dan setup MCP image
     generator berbayar kecuali user memintanya secara eksplisit.