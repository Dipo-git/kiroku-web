# PRD — Kiroku (V1: Anime & Manga Actionable Tracker)

## 1. Tujuan Produk
Membangun web app full-stack untuk melacak progres tontonan anime & bacaan manga,
mencari judul melalui alias/filter aman, menilai dengan sistem anti-bias,
berdiskusi aman bebas spoiler per episode/chapter, dan mendapat rekomendasi yang
bisa dijelaskan alasannya (explainable).

## 2. Persona & Hak Akses (RBAC)
- **Guest (Belum Login):** Bisa browse katalog SFW, cari judul, lihat rating,
  baca ulasan (spoiler terblur), dan baca diskusi per episode/chapter.
- **User (Sudah Login):** Semua akses Guest + simpan progres (`+1`), kelola
  library, tulis rating/review, komentar & upvote, buat custom list, report
  konten, dan terima rekomendasi personal.
- **Moderator/Admin:** Tinjau & tutup laporan (`reports`), sembunyikan/hapus
  komentar atau ulasan yang melanggar.

## 3. Daftar Halaman Utama (Screen Inventory)
1. `/` — Beranda (Rekomendasi "Untuk Kamu" / Trending SFW saat Guest, lanjutkan progres).
2. `/explore` — Katalog, pencarian alias, multi-filter (tipe, genre/tema, status, tahun, toggle NSFW).
3. `/media/[slug]` — Detail Anime/Manga: trailer resmi, tautan legal, tombol `+1` progres, relasi sekuel/prekuel, rating breakdown, ulasan, dan tab diskusi per Ep/Ch.
4. `/media/[slug]/threads/[unit]` — Thread diskusi terkunci untuk Episode/Chapter tertentu (unit `0` = Umum/Pra-nonton).
5. `/library` — Rak pribadi user (filter 5 status) + Custom Lists + riwayat aktivitas.
6. `/onboarding` — Pilih minimal 3 genre/tema favorit (hanya muncul sekali pasca-registrasi).
7. `/u/[username]` — Profil publik: statistik progres, aktivitas terbaru, custom list publik.
8. `/lists/[slug]` — Halaman shareable untuk Custom List publik.
9. `/admin/reports` — Panel moderasi sederhana khusus role `MOD`/`ADMIN`.

## 4. Fitur V1 & Acceptance Criteria (Termasuk Edge Cases)

### F1 — Katalog, Pencarian Alias & Filter Usia
- Search harus menemukan judul dari judul Inggris, Romaji, maupun alias (mis. `AoT` -> `Attack on Titan`).
- Judul panjang (>80 karakter) tidak merusak layout kartu (line-clamp konsisten).
- Filter `NSFW`: default **OFF** untuk Guest dan user baru. Enforcement WAJIB di server query (bukan disembunyikan via CSS).
- *States:* Skeleton saat loading, Empty State dengan tombol "Reset Filter" jika hasil 0, Error State dengan tombol retry jika request gagal.

### F2 — Actionable Library Tracker & Activity Log
- 5 status state machine: `PLANNING`, `CURRENT`, `COMPLETED`, `PAUSED`, `DROPPED`.
- Tombol cepat `+1 Ep` / `+1 Ch` langsung dari `/media/[slug]` dan `/library` (optimistic UI dengan rollback jika server gagal).
- Jika `total_units` diketahui dan `current_unit === total_units`, sistem otomatis menawarkan/mengubah status ke `COMPLETED` dan mencatat `completed_at`.
- Jika `total_units` NULL (ongoing/TBA), tampilkan format `Ch. 42 / ?` (dilarang muncul `NaN%` atau `Infinity%`).
- Setiap perubahan progres/status/rating otomatis menulis baris baru di `activity_logs`.
- Tombol **Official Trailer** (embed/tautan jika tersedia) & **Legal Link Hub** (buka tab baru dengan `rel="noopener noreferrer"`).

### F3 — Rating Anti-Bias & Ulasan Bertag Progres
- Skor keseluruhan wajib (1–10), skor aspek opsional (Story, Visual, Pacing).
- Peringkat global menggunakan **Bayesian Weighted Score** (bukan rata-rata polos).
- Setiap ulasan wajib menyimpan `progress_snapshot` saat ditulis (mis. *"Diulas di Ep 4/12"*).
- User hanya boleh punya 1 rating/ulasan per judul (edit menimpa data lama).

### F4 — Diskusi Terkunci per Ep/Ch & Spoiler Shield
- Thread otomatis terikat ke `(media_id, unit_number)` — tidak ada forum umum liar di V1.
- Peringatan lembut jika user membuka thread unit > `current_unit` miliknya.
- Setiap komentar & ulasan punya toggle `is_spoiler`; konten spoiler wajib terblur sampai diklik manual oleh pembaca.
- Maksimal 2 level nesting (komentar induk + balasan flat) agar rapi di layar mobile.
- Hapus komentar oleh pemilik melakukan *soft-delete* (`"[komentar dihapus]"`) supaya pohon balasan tidak rusak.
- User bisa upvote (toggle, 1 suara per user) dan melaporkan komentar/ulasan (`Report`).

### F5 — Explainable Recommendation & Cold Start
- User baru wajib melewati `/onboarding` agar beranda tidak kosong.
- Skor rekomendasi menggabungkan bobot positif (rating >= 8 / COMPLETED), bobot negatif (rating <= 5 / DROPPED), dan bonus studio/kreator.
- Item yang sudah ada di library user (selain yang dihapus) dikecualikan dari daftar rekomendasi.
- Setiap kartu rekomendasi wajib menampilkan label alasan singkat (mis. *"Karena kamu suka tag Psychological & rating tinggi pada X"*).

### F6 — Custom Lists
- User dapat membuat koleksi tematik (judul, deskripsi, publik/privat), menambah/menghapus item, dan menyalin tautan shareable jika publik.

## 5. Non-Goals V1 (Dilarang Dibuat Sekarang!)
- Streaming video palsu atau manga reader simulasi.
- Kategori media selain `ANIME` dan `MANGA` (tidak ada Light Novel/Game/dll).
- Forum lintas topik ala Reddit, fitur Follow/DM/Chat real-time.
- Import/Export MAL/AniList otomatis dan Vector Semantic Search (masuk V2).