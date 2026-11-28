# Roadmap Awal

Roadmap ini adalah urutan kerja yang disarankan. Item dapat disesuaikan saat informasi bisnis tersedia; setiap perubahan besar dicatat di [`../CHANGELOG.md`](../CHANGELOG.md).

## 1. Lengkapi materi bisnis

- [ ] Konfirmasi layanan yang ditawarkan.
- [ ] Tentukan model harga/paket atau proses penawaran.
- [ ] Siapkan profil singkat AJIEEB dan proses kerja.
- [ ] Kumpulkan portofolio yang boleh dipublikasikan atau rencanakan demo berlabel.
- [ ] Tentukan nomor WhatsApp dan jam respons.

## 2. Rancang konten dan tampilan

- [x] Susun draf teks per bagian dengan bahasa yang mudah dipahami pemilik UMKM.
- [x] Tentukan navigasi dan ajakan konsultasi utama.
- [x] Buat rancangan warna, tipografi, aset, dan tata letak responsif awal.
- [x] Pasang embed Tawk.to AJIEEB di seluruh halaman dengan pemuatan tertunda setelah render awal.
- [x] Sematkan lokasi Google Maps AJIEEB pada halaman Kontak setelah lokasi publik diberikan.

## 3. Bangun situs

- [x] Buat struktur HTML semantik awal.
- [x] Pisahkan file publik ke `public/` dan atur workflow agar hanya isi folder publik yang diunggah ke `htdocs`.
- [x] Buat stylesheet responsif dan interaksi JavaScript seperlunya.
- [x] Tambahkan judul dan deskripsi unik, canonical, metadata Open Graph, `sitemap.xml`, dan `robots.txt` untuk SEO AJIEEB.
- [x] Perjelas isi dan cuplikan setiap halaman untuk layanan website UMKM, cakupan nasional, harga, demo, dan kontak.
- [x] Tambahkan data terstruktur Organization dan WebSite di beranda tanpa mengarang alamat kantor, ulasan, atau profil sosial.
- [x] Tambahkan `llms.txt` Markdown di root dengan ringkasan usaha dan tautan tujuh halaman.
- [x] Tambahkan file verifikasi HTML Google Search Console di root situs: `google38392546284992d2.html`.
- [x] Perbaiki kontras teks sekunder, kurangi CSS ikon yang tidak dipakai, dan hilangkan unduhan Google Fonts pada jalur awal.
- [x] Sajikan foto Unsplash dalam ukuran responsif dan kompresi yang sesuai; pertahankan prioritas tinggi untuk foto hero.
- [x] Pindahkan font ikon ke pemuatan setelah halaman selesai dimuat, tampilkan konten hero sejak awal, dan muat stylesheet lengkap secara nonblocking dengan gaya kritis inline.
- [ ] Tambahkan favicon bila aset tersedia.
- [ ] Pastikan tombol WhatsApp memakai tautan dan nomor yang benar.
- [ ] Jangan aktifkan formulir tanpa mekanisme penerimaan pesan.

## 4. Publikasikan

- [x] Pastikan nama domain ajieeb.gt.tc aktif dan HTTPS berfungsi.
- [x] Unggah/deploy kode melalui alur GitHub dan InfinityFree yang dipilih.
- [ ] Atur Cloudflare sesuai dukungan domain, DNS, dan SSL.
- [ ] Periksa situs di perangkat dan browser umum.
- [x] Gunakan domain aktif ajieeb.gt.tc pada metadata SEO, sitemap, dan robots.
- [ ] Daftarkan dan verifikasi situs AJIEEB di Google Search Console.
- [ ] Pastikan file verifikasi dapat dibuka pada `https://ajieeb.gt.tc/google38392546284992d2.html`, lalu selesaikan verifikasi di Search Console.
- [ ] Kirim `https://ajieeb.gt.tc/sitemap.xml` di Search Console setelah domain tayang.
- [ ] Pantau pengindeksan dan perbaiki masalah yang dilaporkan Search Console.

## Catatan

Roadmap tidak menjanjikan fitur atau tanggal rilis. Tandai item selesai hanya setelah benar-benar tersedia dan dicatat dalam changelog.
