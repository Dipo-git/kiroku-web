# Skill: Drizzle ORM & PostgreSQL Safety

- **Migrasi Berversi:** Setiap perubahan tabel di `src/db/schema/` wajib diikuti file migrasi SQL berversi. Jangan mengubah struktur database secara manual di luar migrasi.
- **Zero Stored Percentage:** Dilarang menambah atau menyimpan kolom `progress_percent`. Hitung persentase di helper murni yang mengembalikan status aman untuk `total_units = null` (mis. `Ch. 42 / ?`, anti `NaN`/`Infinity`).
- **Wajib Transaksi:** Operasi multi-tabel (simpan/edit rating → hitung ulang `weighted_score` Bayesian → tulis `activity_logs`) wajib dibungkus satu `db.transaction`.
- **Otorisasi & Filter Server-Side:** Setiap mutasi wajib mengecek `session.user.id === resource.user_id` di server (atau role `MOD`/`ADMIN` untuk moderasi). Filter `is_nsfw = false` wajib diterapkan langsung di query database untuk Guest maupun user yang belum mengaktifkan toggle NSFW.
- **Anti-N+1 & Batas Query:** Gunakan JOIN/batching saat memuat daftar katalog beserta tag/relasinya, selalu terapkan pagination/limit pada query list dan diskusi, serta pastikan `seed.ts` idempotent (`onConflictDoUpdate`/`onConflictDoNothing`).