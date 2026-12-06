# Rancangan Tampilan dan Frontend AJIEEB

## Arah visual

- **Karakter:** sederhana, ramah, profesional, dan terjangkau.
- **Warna utama:** hijau gelap untuk kepercayaan dan tombol utama; hijau muda sebagai aksen; krem sebagai latar; jingga lembut untuk aksen kecil.
- **Tipografi:** system UI font untuk teks dan judul agar tidak menunggu unduhan font pihak ketiga.
- **Ikon:** subset CSS hanya untuk ikon yang dipakai; file font Font Awesome CDN dimuat saat halaman selesai tampil dan memakai `font-display: swap` agar tidak berada di jalur LCP.
- **CSS awal:** gaya kritis header dan hero ditulis inline; stylesheet lengkap dipreload dan diterapkan secara nonblocking untuk menghindari rantai CSS pada render awal.
- **Foto:** Unsplash dengan `srcset`/`sizes`, kualitas terkompresi, dan prioritas tinggi hanya untuk foto hero LCP. Foto kartu demo adalah ilustrasi, bukan screenshot karya.
- **Keterbacaan:** warna teks sekunder digelapkan agar teks kecil terbaca di atas latar terang.
- **Tata letak:** tujuh halaman HTML terpisah dengan navigasi bersama, grid kartu, CTA WhatsApp, dan layout responsif.
- **Animasi:** reveal halus saat bagian masuk viewport, stagger tipis pada kartu, dan gerak kecil pada aksen hero. Hormati `prefers-reduced-motion`; hindari animasi besar, kedipan, dan gerakan yang mengganggu membaca.
- **Ruang dan tipografi:** rapatkan jarak vertikal antarbagian; gunakan judul besar, teks isi yang mudah dibaca, dan jangan memakai teks penting di bawah 12 px. Label/judul promosi dijaga sekitar 1–3 kata; penjelasan harga dan syarat tetap cukup lengkap.
- **Visual:** gunakan foto yang lebih menonjol pada Beranda, Layanan, Contoh, Tentang, FAQ, dan Kontak. Ikon memperjelas fitur, proses, dan paket; jangan hanya mengandalkan ruang kosong untuk memberi kesan premium.

## Struktur halaman saat ini

| Halaman | File | Tujuan |
|---|---|---|
| Beranda | `public/index.html` | Pesan utama dan ringkasan layanan |
| Layanan | `public/layanan/index.html` | Manfaat, materi, dan alur kerja |
| Contoh | `public/contoh/index.html` | Demo konsep dengan tautan |
| Harga | `public/harga/index.html` | Paket dasar dan pilihan tambahan |
| Tentang | `public/tentang/index.html` | Profil dan cara kerja |
| FAQ | `public/faq/index.html` | Menjawab pertanyaan umum |
| Kontak | `public/kontak/index.html` | CTA WhatsApp |
| Teknologi | `public/teknologi/index.html` | Logo/nama stack tertaut ke penjelasan terperinci |
| Panduan teknologi | `public/teknologi-ajieeb/index.html` | Artikel evergreen dengan `BlogPosting` JSON-LD |
| Redaksi | `public/redaksi/index.html` | Identitas penulis, penerbit, koreksi, dan standar konten |

URL publik memakai slug tanpa ekstensi, dengan garis miring akhir: `/layanan/`, `/contoh/`, `/harga/`, `/tentang/`, `/faq/`, `/kontak/`, dan `/kebijakan-pengembalian/`. Beranda memakai `/`. Setiap URL halaman dilayani dari `slug/index.html`; `.htaccess` mengalihkan URL `.html` lama dengan HTTP 301. File verifikasi Google Search Console dikecualikan.

Konten teknologi yang menjelaskan penggunaan sehari-hari diperlakukan sebagai panduan (`BlogPosting`), bukan berita. Lihat [pedoman editorial](EDITORIAL_GUIDELINES.md) untuk aturan berita aktual dan news sitemap.

## Struktur file

`public/` adalah sumber berkas yang diterbitkan; workflow menyalin isinya ke `htdocs/` agar URL publik tetap sama. Dokumentasi proyek tidak ikut diunggah.

```text
AJIEEB/
|-- .github/workflows/deploy.yml
|-- docs/
|   |-- DESIGN_AND_FRONTEND.md
|   |-- PROJECT_BRIEF.md
|   |-- ROADMAP.md
|   `-- WEBSITE_DRAFT.md
|-- public/
|   |-- index.html
|   |-- assets/
|   |   |-- css/
|   |   |-- js/
|   |   `-- images/
|   |-- layanan/index.html
|   |-- contoh/index.html
|   |-- harga/index.html
|   |-- tentang/index.html
|   |-- faq/index.html
|   |-- kontak/index.html
|   |-- kebijakan-pengembalian/index.html
|   |-- teknologi/index.html
|   |-- teknologi-ajieeb/index.html
|   |-- redaksi/index.html
|   |-- .htaccess
|   |-- favicon.png
|   |-- robots.txt
|   |-- sitemap.xml
|   |-- llms.txt
|   `-- google38392546284992d2.html
|-- README.md
`-- CHANGELOG.md
```

## Pembagian kode

- Setiap file HTML halaman memakai elemen semantik (`header`, `nav`, `main`, `section`, `article`, `footer`), metadata dasar, teks alternatif gambar, dan tautan yang dapat dipahami.
- `public/assets/css/styles.css` mengelompokkan variabel warna/ukuran, header dan tombol, hero, layanan, portofolio, harga, tentang/FAQ/kontak, lalu breakpoint.
- `public/assets/js/main.js` menangani navigasi menu pada layar kecil, reveal saat scroll, tahun footer, dan pemuatan tertunda Tawk.to. Tidak ada backend atau framework.
- Tautan konsultasi menggunakan WhatsApp. Formulir tidak ditampilkan karena belum ada backend penerima pesan.

## Integrasi yang menunggu konfigurasi

- **Tawk.to:** terpasang di semua halaman dan dimuat tertunda setelah render awal.
- **Google Maps:** lokasi publik AJIEEB ditampilkan di halaman Kontak melalui iframe responsif `loading="lazy"`; pada situs klien peta hanya ditambahkan bila alamat/lokasi publik diberikan.
- **Google Search Console:** penyiapan memerlukan domain/properti yang sudah aktif dan akses dari pemilik situs.
- **Hosting dan Cloudflare:** domain dan hosting aktif; konfigurasi Cloudflare mengikuti dukungan DNS/SSL penyedia.

## Batas klaim dan materi

- Tampilkan demo sebagai konsep; foto Unsplash pada kartu portofolio bukan tangkapan layar demo.
- Jelaskan bahwa layanan hosting/subdomain gratis mengikuti ketersediaan serta ketentuan penyedia.
- SEO dasar tidak menjanjikan peringkat atau trafik.
- Harga, nomor kontak, dan fitur perlu dikonfirmasi sebelum publikasi.
