# Peta Pengerjaan & Template GitHub Issues — Kiroku (V1)

Gunakan dokumen ini sebagai panduan **copy-paste** untuk membuat 7 GitHub Issues di repo `kiroku-web`.
**Aturan utama:** Kerjakan berurutan (0 → 6), satu branch per slice, wajib lulus verifikasi (`typecheck`, `lint`, `test`, `build`) sebelum di-merge ke `main`.

---

## [Slice 0] Foundation — Setup Project, DB, Migrasi & Seed

* **Branch:** `feat/slice-0-foundation`
* **Labels:** `slice`, `foundation`, `backend`
* **Skill Wajib:** `skills/nextjs-ts-zod/SKILL.md`, `skills/drizzle-postgres-safety/SKILL.md`

### Goal
Project Next.js (App Router) + TypeScript strict + PostgreSQL + Drizzle ORM berjalan lokal dengan skema awal sesuai `docs/SCHEMA.md` dan data seed asli yang idempotent.

### Scope
- [ ] Inisialisasi Next.js (App Router), TypeScript strict (`noImplicitAny`, `strict: true`), Tailwind CSS, dan Zod.
- [ ] Konfigurasi koneksi PostgreSQL dan Drizzle ORM (baca `DATABASE_URL` dari `.env`).
- [ ] Implementasi seluruh tabel & enum V1 di `src/db/schema/` sesuai `docs/SCHEMA.md` (pastikan **tidak ada** kolom `progress_percent`).
- [ ] Buat file migrasi SQL berversi di `src/db/migrations/` dan jalankan migrasi ke DB lokal.
- [ ] Buat skrip `src/db/seed.ts` yang **idempotent** (`onConflictDoUpdate` / `onConflictDoNothing`) untuk mengisi minimal 50–100 judul Anime & Manga beserta alias, tags (`GENRE`/`THEME`), creator, external links, dan relasi antar judul.
- [ ] Sediakan script di `package.json`: `typecheck` (`tsc --noEmit`), `lint`, `test` (Vitest), dan `build`.
- [ ] Tambahkan endpoint `/api/health` untuk mengecek status server & koneksi database.

### Edge Cases
- `.env` tidak ikut ter-commit ke Git (`.env.example` selalu ter-update).
- Menjalankan `seed.ts` dua kali berturut-turut tidak membuat duplikat data atau error.
- Field `total_units` bisa bernilai `null` untuk judul ongoing/TBA tanpa error validasi.

### Definition of Done (DoD)
- [ ] Migrasi berjalan bersih dari database kosong.
- [ ] `seed.ts` dijalankan 2x berturut-turut, jumlah baris tetap konsisten.
- [ ] `npm run typecheck`, `npm run lint`, dan `npm run build` lulus tanpa error.
- [ ] `GET /api/health` mengembalikan status `200 OK` dengan koneksi DB sehat.

---

## [Slice 1] Catalog, Alias Search & Server-Side SFW Filter

* **Branch:** `feat/slice-1-catalog-search`
* **Labels:** `slice`, `frontend`, `backend`
* **Skill Wajib:** `skills/frontend-ui-polish/SKILL.md`, `skills/nextjs-ts-zod/SKILL.md`, `skills/drizzle-postgres-safety/SKILL.md`

### Goal
Guest dapat menjelajahi katalog Anime & Manga, mencari judul berdasarkan alias/multi-bahasa, memfilter hasil dengan aman (SFW default di sisi server), dan membuka halaman detail read-only.

### Scope
- [ ] Halaman `/explore`: daftar katalog dengan pagination/limit, search input, dan multi-filter (tipe `ANIME`/`MANGA`, genre/tema, status, tahun, toggle NSFW).
- [ ] Pencarian mendukung `title_canonical`, `title_english`, `title_romaji`, dan tabel `media_aliases` (mis. `AoT` → `Attack on Titan`).
- [ ] Enforcement filter **`is_nsfw = false` di query database server** untuk Guest dan user yang belum mengaktifkan toggle NSFW.
- [ ] Halaman `/media/[slug]`: detail lengkap (sinopsis, cover + fallback UI jika gambar gagal, trailer resmi jika ada, tautan legal eksternal dengan `rel="noopener noreferrer"`, tag, creator, dan daftar relasi sekuel/prekuel).
- [ ] Komponen `MediaCard` responsif (mobile-first mulai 360px) dengan `aspect-[2/3]` dan `line-clamp` untuk judul panjang.
- [ ] `loading.tsx` (skeleton), Empty State + tombol "Reset Filter", dan `error.tsx` dengan tombol retry.

### Edge Cases
- Judul >80 karakter tidak merusak tinggi atau lebar kartu di mobile maupun desktop.
- URL cover rusak/mati menampilkan fallback visual rapi (bukan ikon broken image).
- Query pencarian kosong atau hanya spasi tetap aman (mengembalikan hasil default terurut).
- `slug` tidak ditemukan menampilkan halaman `not-found.tsx` yang rapi.

### Definition of Done (DoD)
- [ ] Mencari alias (mis. `AoT`) langsung menemukan judul utamanya.
- [ ] Konten NSFW tidak pernah bocor ke response HTML/JSON server saat filter OFF.
- [ ] Layout rapi di viewport 360px tanpa scroll horizontal.
- [ ] `typecheck`, `lint`, `test`, dan `build` lulus.

---

## [Slice 2] Auth & Cold-Start Onboarding

* **Branch:** `feat/slice-2-auth-onboarding`
* **Labels:** `slice`, `auth`, `security`
* **Skill Wajib:** `skills/nextjs-ts-zod/SKILL.md`, `skills/drizzle-postgres-safety/SKILL.md`, `skills/frontend-ui-polish/SKILL.md`

### Goal
User dapat mendaftar/login dengan aman menggunakan library Auth standar, halaman terproteksi tertutup bagi Guest, dan user baru melewati layar onboarding minat awal sekali saja.

### Scope
- [ ] Integrasi library autentikasi standar (sesuai `docs/ARCHITECTURE.md`: Better Auth / Auth.js / Supabase Auth) — **dilarang membuat password hashing manual**.
- [ ] Halaman `/login` dan `/register` dengan validasi Zod di client & server serta pesan error ramah user.
- [ ] Route guard server-side untuk halaman terproteksi (`/library`, `/admin/reports`, dan `/onboarding`).
- [ ] Halaman `/onboarding`: memilih minimal 3 tag (`GENRE`/`THEME`) untuk mengisi `user_preferred_tags` dan mengubah `users.onboarding_done = true`.
- [ ] Redirect otomatis: user login yang `onboarding_done === false` diarahkan ke `/onboarding` sekali saja; setelah selesai, tidak dipaksa lagi.
- [ ] Tidak ada field sensitif (email, role internal, token) yang bocor ke Client Component publik.

### Edge Cases
- Guest mencoba mengakses `/library` atau `/admin/reports` langsung via URL diarahkan ke `/login` (atau 403 untuk user biasa di `/admin/reports`).
- User mencoba submit `/onboarding` dengan <3 tag ditolak oleh validasi Zod.
- Logout menghapus sesi secara bersih dan langsung mengembalikan tampilan ke mode Guest.

### Definition of Done (DoD)
- [ ] Alur Register → Onboarding (min. 3 tag) → Beranda → Logout → Login berjalan mulus.
- [ ] Guest tidak bisa mengakses halaman atau mutasi terproteksi.
- [ ] `typecheck`, `lint`, `test`, dan `build` lulus.

---

## [Slice 3] Actionable Library Tracker & Activity Log

* **Branch:** `feat/slice-3-library-tracker`
* **Labels:** `slice`, `core-feature`, `fullstack`
* **Skill Wajib:** `skills/nextjs-ts-zod/SKILL.md`, `skills/drizzle-postgres-safety/SKILL.md`, `skills/frontend-ui-polish/SKILL.md`

### Goal
User dapat menambahkan Anime/Manga ke rak pribadi dengan state machine 5 status, menambah progres lewat tombol cepat `+1 Ep` / `+1 Ch` (derived `%` aman), dan setiap perubahan tercatat di `activity_logs`.

### Scope
- [ ] Pure helper di `src/lib/rating/progress.ts` untuk menghitung persentase & format label progres (`8 / 12` → `67%`, atau `Ch. 42 / ?` jika `total_units === null`).
- [ ] Unit test Vitest untuk helper progres (uji `total_units = null`, `current_unit = 0`, `current_unit === total_units`, dan input negatif).
- [ ] Server Actions mutasi `library_entries` dengan validasi Zod & pengecekan ownership (`session.user.id`).
- [ ] State machine 5 status: `PLANNING`, `CURRENT`, `COMPLETED`, `PAUSED`, `DROPPED`.
- [ ] Tombol cepat `+1 Ep` / `+1 Ch` di `/media/[slug]` dan `/library` dengan **optimistic UI** + rollback + toast error jika gagal.
- [ ] Transaksi DB: update `library_entries` + tulis baris baru di `activity_logs`. Jika `total_units` diketahui dan `current_unit === total_units`, otomatis ubah status ke `COMPLETED` dan isi `completed_at`.
- [ ] Halaman `/library`: tab filter 5 status + bagian riwayat aktivitas terbaru + profil publik dasar `/u/[username]`.

### Edge Cases
- Spam klik `+1` saat mendekati `total_units` tidak boleh membuat `current_unit > total_units` (di-cap/ditolak di server).
- Judul ongoing (`total_units = null`) tidak pernah menampilkan `NaN%` atau `Infinity%`.
- Kegagalan network saat klik `+1` mengembalikan angka UI ke kondisi sebelumnya (rollback).

### Definition of Done (DoD)
- [ ] Tidak ada kolom `progress_percent` di skema database.
- [ ] Unit test helper progres hijau (`npm run test`).
- [ ] Semua perubahan status/progres tercatat akurat di `activity_logs`.
- [ ] `typecheck`, `lint`, `test`, dan `build` lulus.

---

## [Slice 4] Bayesian Rating & Progress-Tagged Reviews

* **Branch:** `feat/slice-4-rating-reviews`
* **Labels:** `slice`, `core-feature`, `database`
* **Skill Wajib:** `skills/drizzle-postgres-safety/SKILL.md`, `skills/nextjs-ts-zod/SKILL.md`, `skills/frontend-ui-polish/SKILL.md`

### Goal
User dapat memberi rating keseluruhan (1–10) + skor aspek opsional, menulis ulasan bertag progres otomatis & toggle spoiler, serta peringkat katalog dihitung menggunakan **Bayesian Weighted Score** di dalam transaksi database.

### Scope
- [ ] Pure helper di `src/lib/rating/bayesian.ts` untuk rumus:
  $$WR = \frac{v}{v + m} \cdot R + \frac{m}{v + m} \cdot C$$
- [ ] Unit test Vitest untuk rumus Bayesian (uji 0 vote, 1 vote skor 10 vs 100 vote skor 8.5, dll.).
- [ ] Server Action `upsertRatingReview`: validasi Zod (`1–10`), 1 user maksimal 1 rating/ulasan per judul (edit menimpa data lama).
- [ ] Wajib dibungkus satu `db.transaction`: upsert `ratings_reviews` (otomatis simpan `progress_snapshot` dari `library_entries`) → hitung ulang `avg_rating`, `rating_count`, `weighted_score` di `media_items` → tulis `activity_logs`.
- [ ] Komponen UI rating & ulasan di `/media/[slug]` lengkap dengan badge *"Diulas di Ep X/Y"* dan `SpoilerBox` (terblur sampai diklik atau dibuka lewat keyboard).
- [ ] Render teks ulasan sebagai plain text aman (anti-XSS, **tanpa** `dangerouslySetInnerHTML`).

### Edge Cases
- Judul baru dengan 1 vote nilai 10 tidak mengalahkan judul populer dengan puluhan vote nilai tinggi di urutan ranking Bayesian.
- User yang belum pernah mencatat progres tetap bisa mengulas dengan `progress_snapshot = 0`.
- Mengubah rating memperbarui skor rata-rata tanpa menambah `rating_count`.

### Definition of Done (DoD)
- [ ] Unit test Bayesian hijau.
- [ ] Tambah & edit rating memperbarui `media_items.weighted_score` dan `activity_logs` secara atomik.
- [ ] Spoiler terblur secara default dan bisa dibuka dengan klik maupun tombol keyboard (`Enter`/`Space`).
- [ ] `typecheck`, `lint`, `test`, dan `build` lulus.

---

## [Slice 5] Ep/Ch-Locked Discussions, Spoiler Shield & Moderation

* **Branch:** `feat/slice-5-discussions-mod`
* **Labels:** `slice`, `community`, `security`
* **Skill Wajib:** `skills/drizzle-postgres-safety/SKILL.md`, `skills/nextjs-ts-zod/SKILL.md`, `skills/frontend-ui-polish/SKILL.md`

### Goal
User dapat berdiskusi di thread terkunci per episode/chapter (`unit_number = 0` untuk Umum) dengan proteksi spoiler, balasan 2 level, upvote toggle, soft-delete, dan panel moderasi sederhana untuk `MOD`/`ADMIN`.

### Scope
- [ ] Tab diskusi per Ep/Ch di `/media/[slug]` yang mengarah ke `/media/[slug]/threads/[unit]` (auto-create thread saat unit pertama kali diakses/dikirim komentar).
- [ ] Peringatan lembut jika user membuka thread dengan `unit_number > current_unit` miliknya.
- [ ] Komentar maksimal 2 level nesting (induk + balasan flat) dengan pagination/limit.
- [ ] Toggle `is_spoiler` pada komentar + `SpoilerBox` terblur default.
- [ ] Upvote toggle (`comment_votes`, 1 suara per user) dengan counter sinkron.
- [ ] Hapus komentar oleh pemilik melakukan **soft-delete** (`is_deleted = true`, teks tampil `"[komentar dihapus]"`).
- [ ] Fitur `Report` pada komentar & ulasan + halaman `/admin/reports` (khusus `MOD`/`ADMIN`) untuk meninjau, dismiss, atau menyembunyikan konten melanggar.
- [ ] Rate limit dasar pada pembuatan komentar dan report.

### Edge Cases
- Percobaan edit/hapus komentar milik user lain **ditolak di server** (`403` / error unauthorized).
- Soft-delete komentar induk tidak menghapus balasan di bawahnya.
- Teks komentar berisi tag `<script>` tampil sebagai teks biasa (tidak dieksekusi browser).
- User biasa yang mengakses `/admin/reports` ditolak oleh guard server.

### Definition of Done (DoD)
- [ ] Otorisasi ownership & RBAC terbukti berjalan di server.
- [ ] Soft-delete menjaga struktur pohon komentar tetap utuh.
- [ ] `typecheck`, `lint`, `test`, dan `build` lulus.

---

## [Slice 6] Explainable Recommendations & Custom Lists

* **Branch:** `feat/slice-6-recs-lists`
* **Labels:** `slice`, `recommendation`, `fullstack`
* **Skill Wajib:** `skills/nextjs-ts-zod/SKILL.md`, `skills/drizzle-postgres-safety/SKILL.md`, `skills/frontend-ui-polish/SKILL.md`

### Goal
Beranda `/` menampilkan rekomendasi personal yang **jujur dan bisa dijelaskan alasannya** (termasuk sinyal negatif), serta user dapat membuat koleksi tematik (`custom_lists`) yang bisa dibagikan lewat tautan publik.

### Scope
- [ ] Pure engine di `src/lib/recommendation/score.ts` menghitung:
  $$\text{Score}(u, i) = \sum_{t \in T(i)} w_{u,t} + \beta \cdot \mathbf{1}_{\text{creator match}} + \gamma \cdot \frac{WR(i)}{10}$$
  - Bobot positif: `user_preferred_tags` (`+1.5`), rating `>= 8` (`+2.0`), `COMPLETED` (`+1.0`).
  - Bobot negatif: rating `<= 5` atau `DROPPED` (`-2.0`).
  - Kecualikan item yang sudah ada di library user.
  - Kembalikan 1–2 tag pemicu + judul referensi untuk teks alasan otomatis.
- [ ] Unit test Vitest untuk engine rekomendasi (pastikan sinyal negatif benar-benar menurunkan skor tag terkait).
- [ ] Tampilkan seksi **"Untuk Kamu"** di `/` (Guest melihat Trending SFW berdasarkan Bayesian score; user login melihat rekomendasi lengkap dengan alasan singkat).
- [ ] CRUD `custom_lists` & `custom_list_items` di `/library` (judul, deskripsi, publik/privat, catatan opsional per item, urut posisi).
- [ ] Halaman shareable `/lists/[slug]` lengkap dengan tombol salin tautan jika publik, serta tolak akses (404/403) untuk list privat milik user lain.

### Edge Cases
- User baru yang baru selesai `/onboarding` (belum ada rating) tetap mendapat rekomendasi relevan dari `user_preferred_tags`.
- List privat milik user A tidak dapat dibuka oleh Guest atau user B.
- Seluruh query rekomendasi tetap mematuhi filter server-side `is_nsfw`.

### Definition of Done (DoD)
- [ ] Unit test engine rekomendasi hijau (termasuk verifikasi bobot negatif).
- [ ] Memberi rating `2` pada judul ber-genre tertentu secara nyata menurunkan peringkat rekomendasi genre tersebut.
- [ ] Setiap kartu rekomendasi menampilkan label alasan yang masuk akal.
- [ ] `typecheck`, `lint`, `test`, dan `build` lulus.