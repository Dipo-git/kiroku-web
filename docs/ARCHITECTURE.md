# ARCHITECTURE — Kiroku

## 1. Pilihan Tech Stack (Monolith TypeScript)
Kenapa monolith dan bukan pisah repo Frontend + Backend?
- **Satu bahasa end-to-end (TypeScript strict):** skema validasi (`Zod`) dan tipe DB dipakai langsung oleh Server & Client tanpa duplikasi.
- **Lebih aman buat agent coding:** konteks seluruh alur fitur ada dalam satu workspace, jadi risiko API mismatch turun drastis.

Stack inti *(gunakan versi stabil terbaru saat inisialisasi)*:
- **Framework Full-Stack:** Next.js (App Router) + TypeScript strict
- **Styling & UI:** Tailwind CSS + komponen aksesibel (mis. shadcn/ui / Radix) berbasis design tokens
- **Database:** PostgreSQL (lokal via Docker atau managed Postgres)
- **ORM & Migration:** Drizzle ORM *(atau Prisma)* — wajib pakai migrasi berversi, dilarang edit tabel manual di production
- **Validation:** Zod (semua mutasi server WAJIB lolos `safeParse`)
- **Auth:** Managed auth / library standar (Auth.js / Better Auth / Supabase Auth)
- **Testing:** Vitest (unit test logic rumus & state machine) + Playwright (smoke test alur kritis)

## 2. Struktur Folder
src/
├── app/                   # Routes, layouts, loading.tsx, error.tsx
│   ├── (public)/          # /, /explore, /media/[slug], /u/[username], /lists/[slug]
│   ├── (auth)/            # /login, /register, /onboarding
│   ├── (protected)/       # /library, /admin/reports
│   └── api/               # Endpoint REST/route handlers bila perlu (mis. health, search, webhook)
├── components/
│   ├── ui/                # Primitif design system (button, card, dialog, badge)
│   └── features/          # Komponen spesifik domain (media-card, tracker-btn, spoiler-box)
├── db/
│   ├── schema/            # Definisi tabel ORM per domain
│   ├── migrations/        # File migrasi SQL berversi
│   └── seed.ts            # Skrip idempotent untuk seed data awal
├── lib/
│   ├── auth/              # Helper session & guard RBAC
│   ├── recommendation/    # Engine Explainable Recommendation (pure function + query)
│   ├── rating/            # Fungsi Bayesian Weighted Score & derived % helper
│   ├── validators/        # Skema Zod bersama (client & server)
│   └── utils.ts
└── actions/               # Server Actions / service mutations per domain

## 3. Strategi Metadata Eksternal (Anti Rate-Limit)
- **Dilarang** memanggil API publik (AniList GraphQL / Jikan) langsung di setiap pencarian user.
- Jalankan skrip **sync/seed** yang menarik 100–300 judul Anime & Manga lalu menyimpannya ke `media_items` (pakai `ON CONFLICT (external_source, external_id) DO UPDATE`).
- Cek kembali dokumentasi rate-limit & ketentuan penggunaan terbaru API pilihan saat menulis `seed.ts`.
- Gambar cover dari URL luar wajib punya fallback UI jika link mati (`onError`).

## 4. Keamanan & Integritas Wajib
- **Server-Side Auth & IDOR Protection:** Setiap mutasi (`updateLibrary`, `deleteComment`, `editReview`, `updateList`) wajib mengecek `session.user.id === resource.user_id` di server (kecuali `MOD`/`ADMIN` untuk moderasi).
- **Server-Side SFW Filter:** Query publik selalu memaksa `is_nsfw = false`, kecuali user login dan `show_nsfw = true`.
- **Anti-XSS:** Render komentar dan ulasan sebagai teks murni (escape default React). Jangan gunakan `dangerouslySetInnerHTML` untuk input user.
- **Anti-Spam Dasar:** Terapkan rate limit sederhana pada pembuatan komentar, review, dan report.
- **Invariant Progres:** Jika `total_units` tidak null, tolak/cap `current_unit <= total_units` di server. Dilarang menyimpan nilai persen di DB.
- **Rahasia & Config:** Semua credential hanya di `.env` (wajib ada di `.gitignore`), sediakan `.env.example` tanpa nilai rahasia.
- **Transaksi DB:** Update `ratings_reviews` + hitung ulang `media_items.weighted_score` + insert `activity_logs` wajib berjalan dalam satu transaksi database.