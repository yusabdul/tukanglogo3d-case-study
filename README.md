# TukangLogo3D.com: studi kasus

Situs katalog dan pemesanan label serta patch badge untuk TukangLogo3D, percetakan di Sunter, Jakarta Utara. Saya membangun ulang situs ini dari aplikasi Lovable (TanStack Start) menjadi Astro + EmDash CMS yang berjalan di Cloudflare Workers.

> **English summary.** Case study of a catalog and ordering site for a label and patch printing business in Jakarta. Rebuilt from a Lovable (TanStack Start) app to Astro 7 + EmDash CMS on Cloudflare Workers, D1 and R2. The cart lives in the browser and checkout hands a pre-written order to WhatsApp. Source code is private. This repository holds the write-up, screenshots and an automatic changelog of merged pull requests.

Kode sumber ada di repositori privat. Repositori ini berisi penjelasan proyek, tangkapan layar, dan [log perubahan](CHANGELOG.md) yang diperbarui otomatis setiap ada pull request yang di-merge.

![Beranda TukangLogo3D di desktop](screenshots/beranda-desktop.webp)

## Ringkasan

| | |
|---|---|
| Peran | Perencanaan sitemap, wireframe, design system, pengembangan, struktur konten, dan deploy |
| Stack | Astro 7, EmDash CMS 1.7, Cloudflare Workers, D1, R2, TypeScript |
| Status | [Dalam pengembangan / live di tukanglogo3d.com] |

## Masalah awal

Situs lama dibuat dengan Lovable. Kontennya tertanam di kode, jadi mengubah harga atau menambah artikel harus lewat pengembang. Pemilik usaha butuh situs yang:

- kontennya bisa diubah sendiri: produk, harga, artikel, dan laman
- memesan lewat WhatsApp, karena begitulah pelanggannya terbiasa bertransaksi
- cepat dibuka di ponsel dan murah dijalankan

## Keputusan teknis

| Keputusan | Alasan |
|---|---|
| **Astro** | Laman publik dirender di server tanpa framework JavaScript di browser. Interaksi seperti keranjang, menu, dan tombol salin cukup memakai skrip kecil. |
| **EmDash CMS** | CMS untuk Astro yang memang dibuat untuk Workers. Konten disimpan di D1, media di R2, dan admin ada di situs yang sama. |
| **Cloudflare Workers** | Situs dan CMS berjalan di satu tempat, tanpa server terpisah yang perlu dirawat. |
| **Keranjang di browser** | Tidak ada akun dan tidak ada pembayaran online. Keranjang tersimpan di localStorage, lalu tombol "Pesan via WhatsApp" membuka chat yang sudah berisi daftar pesanan. |

```mermaid
flowchart LR
  P[Pengunjung] -->|HTTPS| W[Cloudflare Worker<br/>Astro SSR]
  W --> D1[(D1<br/>produk, artikel, laman)]
  W --> R2[(R2<br/>foto dan media)]
  A[Admin EmDash<br/>/_emdash/admin] --> W
  P -->|Pesan via WhatsApp| WA[WhatsApp CS]
```

## Yang dibangun

- **14 jenis laman:** beranda, katalog dan detail produk, keranjang, layanan, proyek, Berita dan Kiat, artikel, profil penulis, cara pemesanan, kontak, tentang kami, dua laman legal, dan 404.
- **Koleksi CMS:**
  - produk dengan varian dan harga per pcs
  - artikel dengan kategori Kiat, Berita, dan Proyek
  - laman statis
  - profil penulis untuk E-E-A-T
- **Aturan pesanan di antarmuka:** minimal 12 pcs per produk dan ukuran 5–8 cm. Ukuran berkoma seperti 6,5 diterima, sedangkan ukuran di luar rentang langsung ditolak dengan pesan cara memperbaikinya.
- **Data terstruktur:** LocalBusiness, Product, BlogPosting, ProfilePage, BreadcrumbList, FAQPage, dan HowTo. Sitemap dibuat otomatis.

| Detail produk | Keranjang | Menu |
|---|---|---|
| ![Detail produk di mobile](screenshots/detail-produk-mobile.webp) | ![Keranjang di mobile](screenshots/keranjang-mobile.webp) | ![Menu laci di mobile](screenshots/menu-mobile.webp) |

## Proses

1. Analisis kode Lovable, lalu pemetaan migrasi ke struktur Astro.
2. Sitemap di whiteboard dan wireframe semua laman, desktop dan mobile.
3. Design system: warna yang lolos kontras WCAG, tipografi Barlow, dan komponen.
4. Pengembangan Astro + EmDash.
5. Audit berurutan: standar web modern, aksesibilitas, teks antarmuka, tata letak, tipografi, warna, polesan UI, lalu review menyeluruh.

## Hasil yang terukur

Diukur di server lokal sebelum rilis:

- **Aksesibilitas:** axe-core menemukan 0 pelanggaran WCAG 2.2 A/AA di 14 alamat, pada lebar 1440 px dan 390 px.
- **Tata letak:** tidak ada konten yang terpotong atau perlu digulir ke samping di lebar 320 px.
- **Keyboard:** setiap elemen yang bisa dijangkau Tab punya penanda fokus yang terlihat.
- **Kontras:** setiap pasangan warna teks dan kontrol diukur. Batas kolom isian dinaikkan dari 1,47:1 ke 3,18:1.
- **Gerak:** hanya lima bagian yang bergerak, dan semuanya mengikuti pengaturan kurangi gerak.
- **Kode:** `astro check` 0 error, 0 peringatan.

<!-- Isi setelah live: skor Lighthouse mobile dari PageSpeed Insights. -->

## Log perubahan

Setiap pull request yang di-merge di repositori privat tercatat di [CHANGELOG.md](CHANGELOG.md): tanggal, judul, dan ringkasan singkat, tanpa kode.

## Hak cipta

Tangkapan layar, teks, dan merek milik TukangLogo3D. Lihat [LICENSE](LICENSE).
