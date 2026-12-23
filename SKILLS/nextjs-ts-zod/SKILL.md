# Skill: Next.js App Router, TypeScript Strict & Zod

- **Server-First:** Default semua komponen adalah Server Component. Tambahkan `'use client'` hanya pada daun terkecil yang butuh interaktivitas (`+1`, filter interaktif, spoiler toggle, form, modal).
- **No Data/Secret Leak:** Jangan pernah mengirim field sensitif (email, role internal, token) atau env non-`NEXT_PUBLIC_` ke Client Component.
- **Validasi Boundary:** Semua input dari form, query URL, maupun Server Action wajib melewati skema Zod dengan `safeParse` dan mengembalikan pesan error terstruktur yang ramah user. Gunakan `z.infer` untuk tipe data—dilarang menduplikasi tipe manual atau memakai `any`/`@ts-ignore`.
- **Error & Loading Boundary:** Pisahkan file `loading.tsx` dan `error.tsx` pada route utama sesuai kebutuhan, dan pastikan optimistic UI (`+1`) selalu melakukan rollback + feedback error jika request server gagal.
- **Revalidation Rapi:** Setelah mutasi sukses (update progres, rating, komentar), invalidate/revalidate jalur terkait dengan tepat agar data UI selalu sinkron dengan database.