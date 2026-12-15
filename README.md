# Dr IT — AI App Builder
React + Vite + Tailwind (frontend) dan Cloudflare Worker `src/worker.ts` (proxy AI aman + riwayat GitHub).

## Deploy (Cloudflare Workers + GitHub)
1. Push ke GitHub, hubungkan repo di Cloudflare → Workers & Pages → Create → Import repository.
2. Build command: `npm run build` — Deploy command: `npx wrangler deploy`.
3. Settings → Variables and Secrets (tipe **Secret**): isi minimal satu API key AI.
4. Buka situs → ikon perisai di header → pastikan provider berstatus "Aktif".

## Secret
| Nama | Wajib | Fungsi |
|---|---|---|
| GEMINI_API_KEY / GROQ_API_KEY / OPENROUTER_API_KEY / MISTRAL_API_KEY | min. satu | Akses model AI |
| APP_PASSCODE | disarankan | Mengunci /api/generate & /api/history agar kuota tidak dipakai orang lain |
| GITHUB_TOKEN, GITHUB_REPO | opsional | Simpan riwayat ke `data/projects/` |
| GITHUB_BRANCH | opsional | Disarankan `data` agar auto-save tidak memicu deploy ulang |

## Cara kerja AI
Browser → `/api/generate` (Worker, key tidak pernah ke browser) → provider. Jika model gagal
(404/429/5xx/timeout), Worker otomatis mencoba model default provider lain yang key-nya terpasang.

## Penyimpanan: hanya GitHub
Aplikasi tidak memakai penyimpanan Cloudflare (R2/KV/D1). Semua riwayat dan file proyek disimpan sebagai
`data/projects/<id>.json` di repo GitHub Anda lewat `GITHUB_TOKEN`.

## Lampirkan file / ZIP
Ikon klip di kolom chat: file teks/kode dan ZIP dibaca di browser, masuk ke daftar file proyek, lalu dibaca AI pada
pesan berikutnya. Folder `node_modules`, lockfile, media/biner, dan file > 300 KB dilewati otomatis.

## Enkripsi (ikon gembok)
AES-256-GCM + PBKDF2-SHA256 (600.000 iterasi), dijalankan di browser. Jika aktif, riwayat dienkripsi sebelum dikirim
ke GitHub, jadi repo hanya berisi data acak. Passphrase hanya di memori tab dan tidak pernah dikirim ke server.
Passphrase hilang = data tidak bisa dipulihkan. Panel yang sama juga bisa mengenkripsi/mendekripsi file apa saja (.enc).

## Skill pengkodean
Chip di atas kolom chat: Umum, Belajar, Debug, Review, Refactor, Tes, Konversi, Keamanan, Dokumentasi, Arsitektur
(+ GitHub bila agen aktif). Panduan bahasa (JS/TS, Python, Go, Rust, Java, Kotlin, Swift, C/C++, C#, PHP, Ruby, Dart,
SQL, Bash, PowerShell, HTML/CSS, YAML/CI) dipilih otomatis dari pesan dan file proyek, maksimal 3 per permintaan.
Preview hanya menjalankan HTML/JS/React; bahasa lain dihasilkan sebagai file proyek + cara build/jalankan.

## Agen GitHub
AI mengusulkan aksi sebagai kartu di chat; **tidak ada yang berjalan sebelum Anda menekan "Jalankan"**.
Aksi: buat repo (default privat), commit/hapus file (atomik), workflow dari template (build APK/AAB, tugas terjadwal),
jalankan workflow, cek status run, aktif/nonaktifkan workflow, buat release. Tidak ada aksi hapus repo.

Syarat: `GITHUB_AGENT_TOKEN` (token klasik, scope `repo` + `workflow`) **dan** `APP_PASSCODE`. Tanpa passcode agen mati.
Hanya repo milik akun pemilik token yang bisa disentuh. Hapus file dan repo publik butuh konfirmasi tambahan.

Build APK bertanda tangan butuh 4 secret di repo (Settings → Secrets and variables → Actions):
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Agen tidak dapat dan tidak boleh mengisinya.
Jadwal cron memakai UTC (WIB = UTC+7), interval minimal 5 menit