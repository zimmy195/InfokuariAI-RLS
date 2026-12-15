# InfokuariAI — Android App

Aplikasi mobile **InfokuariAI** ([ai.infokuari.com](https://ai.infokuari.com)) untuk membangun aplikasi web dan membantu pengkodean langsung dari perangkat Android.

> **Catatan Repositori:** Repositori ini digunakan khusus untuk distribusi resmi file instalasi (`.apk`) dan pelaporan *bug*. Kode sumber aplikasi dikelola secara privat.

## Unduh & Instalasi
1. Buka tab **[Releases](../../releases)** di repositori ini, lalu unduh file `.apk` versi terbaru.
2. Buka file yang telah diunduh pada perangkat Android Anda.
3. Jika diminta oleh sistem, aktifkan izin **Instal dari sumber tidak dikenal** (*Install from unknown sources*) untuk browser atau pengelola file Anda.

## Fitur Utama
* **Multi-Provider AI & Auto-Fallback:** Mendukung berbagai penyedia model AI dan otomatis beralih ke model cadangan apabila server utama sedang sibuk atau mengalami gangguan.
* **Lampirkan File & Arsip ZIP:** Membaca file kode, dokumen teks, maupun proyek dalam format `.zip` langsung dari perangkat untuk dianalisis oleh AI.
* **Enkripsi Sisi Klien (AES-256-GCM):** Riwayat proyek dan file lokal dapat dienkripsi langsung di perangkat sebelum disinkronkan ke GitHub. *Passphrase* tidak pernah dikirim ke server.
* **Mode Skill Pengkodean:** Pilihan mode khusus (`Umum`, `Belajar`, `Debug`, `Review`, `Refactor`, `Tes`, `Konversi`, `Keamanan`, `Dokumentasi`, dan `Arsitektur`) dengan deteksi bahasa pemrograman otomatis.
* **Agen GitHub:** Mengusulkan pembuatan repositori, *commit* file, hingga menjalankan workflow GitHub Actions secara interaktif dengan konfirmasi penuh di tangan pengguna.

## Privasi & Keamanan
* Seluruh proses enkripsi (`AES-256-GCM` + `PBKDF2-SHA256`) berjalan secara lokal di perangkat pengguna. Jika *passphrase* lupa atau hilang, data terenkripsi tidak dapat dipulihkan.
* Pastikan hanya mengunduh file `.apk` resmi dari halaman **Releases** repositori ini atau melalui situs [ai.infokuari.com](https://ai.infokuari.com).

## Laporan Bug & Masukan
Menemukan kendala saat memasang atau menggunakan aplikasi? Silakan buat laporan baru melalui tab **[Issues](../../issues)** di repositori ini atau hubungi **infokuariai@fanclub.pm**.
