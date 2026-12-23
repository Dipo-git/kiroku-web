# Skill: Frontend UI Polish & Accessibility (Tailwind CSS)

- **Anti-Generic Visuals:** Bangun hirarki visual jelas (judul, metadata sekunder, aksi utama). Gunakan design tokens konsisten dari config Tailwind—hindari nilai pixel/warna hex acak yang di-hardcode. Jangan menumpuk efek glow/gradasi berlebihan atau border tebal berulang di setiap elemen.
- **Kontras & Tipografi:** Pastikan kontras teks terbaca jelas di mode gelap maupun terang. Gunakan ukuran & bobot font berjenjang agar halaman katalog padat tetap nyaman dipindai.
- **Edge Cases Katalog Media:** Semua kartu anime/manga wajib tahan judul super panjang (`line-clamp`), punya rasio aspek gambar konsisten (`aspect-[2/3]`), dan fallback UI rapi jika URL cover gagal dimuat.
- **Mobile-First:** Layout harus rapi mulai lebar 360px hingga desktop lebar tanpa scroll horizontal. Area sentuh tombol aksi (`+1`, Spoiler toggle, Upvote) minimal nyaman ditekan jari.
- **Mandatory States:** Setiap komponen/halaman data wajib menampilkan Skeleton Loading yang ukurannya mendekati konten asli, Empty State yang membantu, dan Error State dengan tombol coba lagi.
- **Aksesibilitas (a11y):** Gunakan elemen semantik (`button` untuk aksi, `a` untuk navigasi—bukan `div onClick`). Semua elemen interaktif wajib punya fokus keyboard jelas, label ARIA saat hanya berupa ikon, dan teks spoiler terblur bisa dibuka lewat keyboard maupun klik.