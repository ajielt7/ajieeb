# Catatan Perubahan

Semua perubahan proyek yang bermakna dicatat di sini secara kronologis. Perubahan yang belum dirilis masuk ke **Unreleased**; jangan menimpa entri terdahulu.

## Unreleased

### 2026-12-06 - Menyamakan footer halaman Teknologi dan Redaksi
- **Diubah:** footer artikel memakai mark putih transparan tanpa subteks “Ajiz Web”; tautan artikel tetap tersedia.

### 2026-12-06 - Merapikan brand di footer
- **Diubah:** subteks “Ajiz Web” dan lingkaran berlatar di footer dihapus; mark AJIEEB kini memakai SVG putih dengan latar transparan di delapan halaman utama.

### 2026-12-06 - Menghapus latar mark logo navbar Kontak
- **Diubah:** latar, border, dan bayangan pada wadah mark AJIEEB di navbar Kontak dihilangkan agar logo tampil tanpa kotak.

### 2026-12-06 - Menyamakan halaman Kontak dengan navigasi utama
- **Diubah:** navbar dan footer Kontak memakai pola, tautan, identitas aktif, dan versi responsif yang sama dengan halaman utama.
- **Diperjelas:** ikon Kontak memakai SVG inline berukuran konsisten, sehingga tampil tanpa bergantung pada pemuatan font ikon CDN.
- **Dipastikan:** menu Kontak tersedia di navigasi utama dan footer seluruh halaman pemasaran; halaman artikel teknologi/redaksi juga menautkan Kontak.

### 2026-12-06 - Menambahkan menu Kontak ke navigasi
- **Ditambahkan:** tautan `Kontak` pada navbar dan navigasi footer di seluruh halaman utama agar pengunjung bisa menemukan halaman kontak tanpa harus membuka WhatsApp langsung.
- **Dipertahankan:** tautan WhatsApp tetap tersedia sebagai tombol ajakan utama.

### 2026-12-06 - Mengelompokkan aset frontend
- **Dipindahkan:** stylesheet, JavaScript, dan gambar dari folder terpisah ke `public/assets/css/`, `public/assets/js/`, dan `public/assets/images/`.
- **Disesuaikan:** referensi aset di halaman, stylesheet, JavaScript, dokumentasi, dan metadata gambar memakai jalur baru `/assets/`.
- **Dipertahankan:** URL halaman, canonical, sitemap, favicon PNG root, serta file verifikasi Search Console.

### 2026-12-06 - Merapikan struktur halaman untuk URL kanonis
- **Diubah:** halaman layanan, contoh, harga, tentang, FAQ, kontak, kebijakan pengembalian, teknologi, teknologi AJIEEB, dan redaksi dipindahkan ke folder masing-masing sebagai `index.html`.
- **Disesuaikan:** tautan internal dan jalur aset tetap menuju URL publik yang sama; `.htaccess` mengalihkan URL lama `.html` serta alamat `/slug/index.html` ke URL kanonis berslash.
- **Dipertahankan:** sitemap, robots.txt, favicon, dan file verifikasi Search Console tetap berada di root situs.
- **Alasan:** struktur sumber lebih mudah dirawat dan URL publik konsisten. Struktur folder membantu pengelolaan; tidak dengan sendirinya menjamin pengindeksan atau peringkat.

### 2026-12-06 - Menambahkan favicon PNG untuk Google
- **Ditambahkan:** `public/favicon.png` berukuran persegi 512 × 512 dan tautan PNG pada beranda sebagai format favicon yang tercantum dalam panduan Google; favicon SVG browser tetap dipertahankan.

### 2026-12-06 - Memaksa pemuatan CSS beranda versi terbaru
- **Disesuaikan:** URL stylesheet beranda diberi versi baru agar cache ponsel mengambil aturan grid teknologi dua kolom yang terbaru.

### 2026-12-06 - Menyamakan warna bilah browser di semua halaman
- **Disesuaikan:** seluruh halaman memakai `theme-color` hijau pucat agar bilah browser selaras dengan latar AJIEEB.

### 2026-12-06 - Merapikan grid teknologi di layar tablet dan ponsel
- **Disesuaikan:** logo teknologi berubah menjadi dua kolom pada lebar layar hingga 760 px agar tidak terlalu rapat atau melebar keluar.

### 2026-12-06 - Menambah jarak CTA dan gelombang di ponsel
- **Disesuaikan:** ruang bawah section konsultasi ditambah pada layar sempit agar tombol WhatsApp tidak terasa menempel pada pemisah gelombang footer.

### 2026-12-06 - Menyamakan brand tanpa sublabel di semua halaman
- **Diubah:** seluruh navbar utama dan header artikel memakai mark AJIEEB SVG tanpa kotak latar serta tanpa sublabel “AJIZ WEB”.
- **Disesuaikan:** ukuran mark dan nama brand disejajarkan secara vertikal pada halaman utama, halaman layanan, kontak, dan artikel teknologi/redaksi.

### 2026-12-06 - Menyederhanakan brand navbar
- **Dihapus:** sublabel “AJIZ WEB” dari navbar.
- **Dirapikan:** mark AJIEEB dan nama brand disejajarkan secara vertikal.

### 2026-12-06 - Menampilkan mark navbar tanpa kotak latar
- **Diubah:** latar dan bayangan kotak mark di navbar dihilangkan; logo SVG tampil langsung dengan ruang ukuran yang cukup.

### 2026-12-06 - Menyamakan mark AJIEEB pada navbar
- **Diubah:** huruf “A.” di navbar beranda dan halaman kontak diganti dengan mark AJIEEB SVG yang sama dengan favicon.
- **Disesuaikan:** ukuran mark mengikuti kotak brand yang sudah ada agar tetap terbaca di layar kecil.

### 2026-12-06 - Memasang favicon AJIEEB
- **Ditambahkan:** ikon tab browser SVG dari `public/images/ajieeb.svg` pada seluruh halaman situs; beranda memakai path relatif agar tampil saat dibuka langsung dari file lokal.

### 2026-12-05 - Mengelompokkan logo merek dan produk teknologi
- **Diubah:** logo beranda menampilkan satu logo per merek tanpa label nama duplikat di bawahnya.
- **Ditambahkan:** klik Google, GitHub, dan Cloudflare membuka daftar produk masing-masing sebelum artikel; merek dengan satu produk langsung membuka artikel terkait.
- **Diperbaiki:** katalog produk memiliki tautan yang tetap bekerja saat preview lokal dan saat dipublikasikan.
- **Diterapkan:** logo lokal HTML5, JavaScript, CSS, dan InfinityFree pada grid teknologi beranda; ukuran ikon diseragamkan dan alt text disediakan.
- **Disesuaikan:** logo Google diperbesar dan grid desktop menjadi empat kolom agar sepuluh merek tersusun dalam tiga baris.
- **Dirapikan:** area grid diperlebar dan dua logo pada baris terakhir diposisikan di tengah.

### 2026-12-05 - Mendukung preview beranda dari file lokal
- **Diperbaiki:** path stylesheet, JavaScript ikon, gambar teknologi, dan tautan artikel pada beranda memakai path relatif agar dapat dibuka dari `public/index.html` tanpa server lokal sekaligus tetap berfungsi pada root domain.

### 2026-12-05 - Menyusun logo teknologi di beranda
- **Diubah:** daftar teknologi di beranda menjadi grid logo tanpa kartu, mengikuti referensi visual dan tetap responsif.
- **Ditambahkan:** logo lokal Cloudflare, GitHub, Firebase, Netlify, tawk.to, WhatsApp, Google Cloud, dan ikon Google; label nama tetap terlihat agar tiap layanan jelas.
- **Dijaga:** HTML, JavaScript, CSS, dan InfinityFree memakai wordmark teks saat file logo khusus tidak tersedia.

### 2026-12-05 - Menyelaraskan daftar teknologi AJIEEB
- **Diperbarui:** beranda, katalog, dan artikel kini memuat 16 teknologi yang diberikan pengguna: HTML, JS, CSS, InfinityFree, GitHub, Cloudflare, Google Firebase, Netlify, Tawk.to, WhatsApp, Google Cloud Console, Google Rich Results, Google Analytics, Google Search Console, Cloudflare Analytics, dan GitHub Actions.
- **Dihapus dari daftar teknologi:** Unsplash dan Font Awesome karena hanya dipakai sebagai aset sementara.
- **Diselaraskan:** artikel menampilkan tanggal pembaruan dan metadata `dateModified` yang sesuai.

### 2026-12-05 - Menyiapkan rubrik teknologi dan transparansi redaksi
- **Ditambahkan:** bagian teknologi di beranda, katalog teknologi, panduan stack AJIEEB, serta profil penulis dan kebijakan editorial.
- **Diselaraskan:** halaman artikel memakai URL kanonis, tanggal/bio penulis yang terlihat, `BlogPosting` JSON-LD untuk panduan, gambar sosial, dan tautan sitemap.
- **Dicatat:** pedoman untuk membedakan materi evergreen dari laporan aktual; NewsArticle dan News Sitemap hanya dipakai saat benar-benar ada berita yang memenuhi ketentuannya.

### 2026-12-05 - Menghaluskan sambungan gelombang footer
- **Diperbaiki:** bentuk gelombang dikembalikan ke lapisan CSS berulang setelah versi SVG selebar layar tampak terpotong pada tampilan aktual.

### 2026-12-05 - Memperbaiki pemuatan ikon pada URL bersih
- **Diperbaiki:** stylesheet Font Awesome dimuat dari path root absolut agar tetap ditemukan pada halaman beralamat `/layanan/`, `/harga/`, dan URL bersih lainnya.

### 2026-12-05 - Merapikan URL publik
- **Diubah:** halaman memakai URL pendek ber-slug dan garis miring akhir, seperti `/layanan/` dan `/harga/`; beranda menggunakan `/`.
- **Dijaga:** URL `.html` lama dialihkan permanen ke URL baru; berkas verifikasi Google Search Console tetap memakai nama aslinya.
- **Diselaraskan:** canonical, Open Graph, tautan internal, JSON-LD, `sitemap.xml`, dan `llms.txt` mengikuti URL publik baru.
- **Diperbaiki:** redirect lama hanya berjalan untuk permintaan `.html` dari browser, bukan untuk pemetaan internal ke file sumber.

### 2026-12-05 - Membuat halaman kebijakan pengembalian DP
- **Ditambahkan:** halaman publik `/kebijakan-pengembalian.html` dengan ketentuan refund DP sebelum pekerjaan dimulai, pembayaran lunas, pembatalan setelah pekerjaan dimulai, dan penyerahan digital.
- **Diperbarui:** FAQ, harga, sitemap, dan JSON-LD Organization/Offer mengarah ke URL kebijakan khusus yang sama.

### 2026-12-05 - Mencatat kebijakan pengembalian DP
- **Ditambahkan:** ketentuan bahwa pembayaran DP Rp150.000 atau pembayaran lunas dapat diminta kembali sepenuhnya bila pembatalan dilakukan sebelum pengerjaan dimulai.
- **Dihubungkan:** `hasMerchantReturnPolicy` dari Organization dan Offer ke halaman kebijakan khusus; tidak menetapkan jumlah hari retur yang tidak sesuai dengan syarat berbasis status pengerjaan.

### 2026-12-05 - Menambahkan gambar pada data produk
- **Ditambahkan:** ilustrasi pratinjau hasil website UMKM yang tampil di halaman Harga dan dipakai sebagai properti `image` JSON-LD Product.
- **Tujuan:** melengkapi data gambar produk sesuai peringatan Rich Results Test tanpa memakai ulasan atau rating yang belum tersedia.

### 2026-12-05 - Menambahkan data produk terstruktur untuk paket website
- **Ditambahkan:** JSON-LD `Product` dan `Offer` pada halaman Harga, dengan hasil website yang diserahkan, cakupan 7 halaman, harga Rp300.000, ketersediaan online, wilayah Indonesia, revisi, estimasi, dan pilihan tambahan SEO dasar + Google Search Console Rp100.000.
- **Diperbarui:** bagian paket pada halaman Harga memiliki ID khusus untuk tautan detail paket.
- **Catatan:** structured data membantu Google memahami penawaran; untuk Shopping, penawaran juga perlu dikirim melalui Merchant Center atau integrasi marketplace dan mengikuti peninjauan Google.

### 2026-12-05 - Memetakan bidang alamat sesuai wilayah
- **Diperbaiki:** `streetAddress` berisi Cimekar dan `addressLocality` berisi Cileunyi, sesuai rincian alamat yang diberikan.

### 2026-12-05 - Menambahkan alamat AJIEEB
- **Diperbarui:** alamat Cimekar, Kecamatan Cileunyi, Kabupaten Bandung, Jawa Barat 40623 dicantumkan pada data Organization dan halaman Kontak.

### 2026-12-05 - Melengkapi data organisasi untuk Search Console
- **Ditambahkan:** logo AJIEEB sebagai `image` dan `logo`, serta cakupan layanan Indonesia pada structured data.
- **Catatan:** alamat tidak diisi karena belum ada alamat publik yang dikonfirmasi; properti Organization tetap valid tanpa alamat.

### 2026-12-04 - Memperbaiki lebar kolom halaman Harga
- **Diperbaiki:** jarak internal kartu paket dasar diperkecil; kolom isi bertumpuk saat ruang kartu tidak cukup agar judul tidak terpecah sempit.
- **Dirapikan:** panel paket tambahan mengikuti tinggi kontennya.

### 2026-12-04 - Menyatukan tampilan paket harga
- **Diatur ulang:** paket dasar dan paket tambahan SEO + Google Search Console tampil berdampingan di layar lebar, lalu bertumpuk di layar kecil.
- **Diperjelas:** biaya tambahan Rp100.000 mencakup kedua layanan; total paket lengkap Rp400.000.

### 2026-12-04 - Klarifikasi paket SEO dan Google Search Console
- **Ditetapkan:** tambahan Rp100.000 mencakup SEO dasar per halaman sekaligus bantuan Google Search Console; bukan dua biaya terpisah.
- **Diselaraskan:** halaman Harga, FAQ, ringkasan LLM, README, dan dokumen brief/draf menyebut total Rp400.000 untuk paket dasar plus kedua layanan tambahan.

### 2026-12-04 - Penyesuaian SEO beranda berdasarkan Search Console
- **Kata kunci utama:** “jasa pembuatan website UMKM”; judul dan H1 kini menyebut layanan dengan lugas.
- **Harga dan isi hasil pencarian:** judul menyertakan harga mulai Rp300.000; deskripsi merangkum paket tujuh halaman, kanal kontak, dan jangkauan layanan.

### 2026-12-04 - Meningkatkan kontras nomor langkah
- **Diperjelas:** nomor pada kartu proses halaman Tentang kini memakai teks hijau tua di atas latar lime agar mudah terlihat.

### 2026-12-04 - Melengkapi ikon Font Awesome
- **Diperbaiki:** ikon tahap pengerjaan, bahan usaha, dan panah yang sebelumnya kosong kini memiliki pemetaan glyph Font Awesome yang sesuai.

### 2026-12-04 - Perbaikan teks dan gambar halaman
- **Diperbaiki:** karakter rentang waktu, tanda kutip, hak cipta, dan pemisah yang sebelumnya tampil sebagai teks mojibake.
- **Diperjelas:** gambar halaman Tentang selalu mengisi bingkai secara responsif tanpa menyisakan bidang kosong.

### 2026-12-04 - Perombakan halaman Harga, Tentang, dan FAQ
- **Diselaraskan:** ketiga halaman memakai navbar mengambang dan footer double wave yang sama dengan beranda; tautan halaman aktif diperbaiki.
- **Dirombak:** hero tiap halaman diperjelas, paket harga mendapat hierarki harga dan kartu pilihan tambahan yang lebih kuat, Tentang mendapat tata letak cerita/proses yang lebih visual, dan FAQ memakai daftar akordeon yang lebih mudah dipindai.
- **Responsif:** tata letak menyesuaikan ponsel dan animasi/transisi menghormati reduced motion.

### 2026-12-04 - Semua 20 demo menjadi live preview
- **Diubah:** seluruh karya dalam direktori Contoh kini ditampilkan sebagai iframe live preview, bukan tautan teks saja.
- **Dijaga:** iframe memakai lazy loading, kartu dapat diklik untuk membuka demo, dan hitungan galeri menyebut 20 live preview.

### 2026-12-04 - Perombakan halaman Contoh
- **Diselaraskan:** navbar dan footer memakai komponen serta gaya yang sama dengan beranda; Contoh ditandai sebagai halaman aktif.
- **Diubah:** hero galeri dibuat ringkas, tiga proyek utama ditampilkan sebagai live preview, dan direktori 20 demo tetap tersedia.
- **Diperjelas:** preview dimuat secara lazy, kartu membuka demo saat diklik, dan foto direktori tetap diberi keterangan sebagai ilustrasi.
- **Ditambahkan:** animasi masuk, hover, serta aksen gerak halus dengan dukungan reduced motion.

### 2026-12-04 - Rombak section 4 Alur Kerja
- **Diubah:** empat tahap dibuat menjadi timeline dengan jalur progres horizontal di desktop dan vertikal di ponsel.
- **Ditambahkan:** reveal bertahap, ikon mengambang, node bernomor, titik progres bergerak, serta kartu interaktif.
- **Dipertahankan:** estimasi 3–7 hari setelah materi dan persetujuan lengkap; reduced motion didukung.

### 2026-12-04 - Rombak total section 3 halaman Layanan
- **Diganti:** bagian Materi Website menjadi komposisi dua panel: bahan yang disiapkan klien dan pekerjaan yang dibantu AJIEEB.
- **Diperjelas:** teks dibantu dengan sumber gratis bila tersedia, fakta disetujui klien sebelum tayang, foto disiapkan klien, dan bantuan aset dibicarakan terpisah.
- **Ditambahkan:** ikon besar, penanda alur, animasi panel, serta susunan vertikal responsif di ponsel.

### 2026-12-04 - Rombak total section 2 halaman Layanan
- **Diganti:** galeri enam kartu menjadi komposisi editorial dengan satu foto Unsplash besar dan daftar enam fitur vertikal.
- **Ditambahkan:** ikon berwarna, indeks fitur, animasi masuk bertahap, serta interaksi foto dan baris fitur.
- **Dipertahankan:** grid background halus pada section dan tata letak responsif.

### 2026-12-04 - Rombak ulang kartu fitur Layanan
- **Diubah:** kartu menjadi panel fitur beraksen warna dengan ikon besar berbidang solid, tint latar per kategori, dan komposisi tengah yang lebih kuat.
- **Interaksi:** kartu terangkat saat hover/fokus dan ikon berubah bentuk dengan gerak halus; tata letak tetap responsif.

### 2026-12-04 - Pemolesan kartu Top Accent Layanan
- **Disempurnakan:** aksen atas dibuat penuh, ikon mendapat wadah bundar dengan halo warna, nomor urut ditambahkan, dan hierarki judul/keterangan diperkuat.
- **Interaksi:** bayangan, elevasi, dan skala hover/fokus diselaraskan; ukuran tetap responsif.

### 2026-12-04 - Kartu Top Accent pada fitur Layanan
- **Diubah:** enam kartu memakai aksen warna di sisi atas, ikon di tengah, serta judul dan keterangan rata tengah.
- **Ditambahkan:** aksen warna per fitur dan lingkar halus pada ikon saat hover/fokus.

### 2026-12-04 - Penyegaran kartu fitur Layanan
- **Diubah:** ikon diperbesar menjadi 62 piksel pada desktop dan kartu mendapat aksen garis, bayangan, serta efek hover/fokus yang lebih jelas.
- **Responsif:** ikon dan kartu menyesuaikan ukuran tablet serta ponsel; transisi menghormati reduced motion.

### 2026-12-04 - Grid background section fitur Layanan
- **Ditambahkan:** grid garis hijau halus dengan fade lembut pada section 2 halaman Layanan; ukuran grid mengecil di layar ponsel.

### 2026-12-04 - Penyelarasan navigasi dan footer halaman Layanan
- **Diperbaiki:** aturan navbar Layanan kini menyalin tampilan akhir navbar beranda: header transparan mengambang, logo hijau, tautan kapsul, CTA gelap, dan menu ponsel putih.
- **Disamakan:** footer memakai susunan identitas, navigasi, kontak WhatsApp, gelombang, dan hak cipta yang sama seperti beranda.

### 2026-12-03 - Perbaikan responsif section struktur
- **Diubah:** tata letak tujuh langkah pada layar ponsel menjadi timeline satu kolom; langkah terakhir tidak lagi mengambang sendiri.
- **Ditambahkan:** garis vertikal penghubung serta kartu ringkas dengan nomor, ikon, judul, dan keterangan sejajar.

### 2026-12-03 - Penghilangan seam tipis pada wave footer
- **Diperbaiki:** lapisan pengisi dengan warna footer menutup celah subpiksel di sambungan bawah gelombang, terutama pada layar kecil.

### 2026-12-03 - Penyatuan CTA dan wave footer di ponsel
- **Disesuaikan:** latar foto CTA mengisi area responsif, ruang sebelum footer dikurangi, dan ukuran wave ditingkatkan pada layar sempit.

### 2026-12-03 - Memperjelas foto parallax CTA
- **Disesuaikan:** opasitas lapisan warna latar CTA diturunkan agar foto Unsplash terlihat lebih jelas di desktop dan ponsel.

### 2026-12-03 - Latar parallax Unsplash pada CTA beranda
- **Ditambahkan:** foto usaha Unsplash sebagai latar parallax di section Konsultasi, dengan lapisan warna lembut agar CTA tetap terbaca.
- **Responsif:** perangkat kecil memakai attachment scroll; preferensi reduced motion juga menonaktifkan attachment tetap.

### 2026-12-03 - Perombakan halaman Layanan
- **Diubah:** hero layanan menjadi dua kolom dengan foto usaha, manfaat ringkas, dan CTA yang jelas.
- **Diselaraskan:** enam kartu fitur, bagian materi, dan interaksi responsif mengikuti palet hijau AJIEEB.
- **Ditambahkan:** animasi gambar, ikon, pola titik, dan reveal bertahap dengan dukungan reduced motion.

### 2026-12-03 - Pratinjau langsung untuk kartu contoh
- **Diganti:** foto ilustrasi di kartu Macha, Ayam Geprek, dan Warmindo menjadi iframe live preview ke masing-masing demo.
- **Dijaga:** iframe dimuat secara lazy dan tidak menangkap klik, sehingga kartu tetap membuka situs demo saat dipilih.

### 2026-12-03 - Perombakan tata letak footer
- **Diubah:** footer kini memisahkan identitas AJIEEB, navigasi halaman, kontak WhatsApp, dan informasi hak cipta.
- **Ditambahkan:** tautan kembali ke atas serta efek hover ringan pada navigasi dan tombol kontak; double wave tetap dipakai.
- **Responsif:** susunan berubah menjadi dua kolom di ponsel dan satu kolom di layar kecil.

### 2026-12-03 - Memperlihatkan wave di atas footer
- **Diperbaiki:** footer tidak lagi memotong area wave yang melengkung ke atas; pembatasan overflow tetap berada pada wadah wave.

### 2026-12-03 - Penyatuan bentuk wave dengan footer
- **Diperbaiki:** garis wave diganti bentuk SVG terisi; gelombang depan memakai warna dasar footer agar batasnya menyatu tanpa garis lurus terpisah.
- **Disesuaikan:** dua lapisan gelombang tetap bergerak dengan kecepatan berbeda.

### 2026-12-03 - Pemisah double wave animasi di footer
- **Ditambahkan:** dua garis gelombang SVG di atas footer dengan warna dan kecepatan gerak berbeda.
- **Disesuaikan:** ruang atas footer memberi tempat untuk gelombang; animasi berhenti untuk preferensi reduced motion.

### 2026-12-03 - Perombakan section Konsultasi WhatsApp
- **Diubah:** CTA penutup menjadi banner hijau kontras dengan judul singkat dan tombol WhatsApp yang lebih menonjol.
- **Ditambahkan:** animasi reveal, lingkaran dekoratif, sapuan cahaya, dan respons hover tombol; reduced motion didukung.

### 2026-12-03 - Perbaikan visibilitas foto section Tentang
- **Diperbaiki:** overlay yang menutup foto dihapus; gambar dipastikan memenuhi bingkai dan tampil sebagai lapisan utama.
- **Diperbaiki:** label “Untuk UMKM” serta penanda durasi dipastikan berada di atas foto.

### 2026-12-03 - Perombakan section Tentang AJIEEB
- **Diubah:** section Tentang memakai latar hijau gelap, foto bisnis besar, teks yang lebih ringkas, dan penanda durasi pengerjaan.
- **Ditambahkan:** animasi reveal berlawanan arah, foto zoom, label mengambang, aksen orbit, dan interaksi pada poin layanan.
- **Aksesibilitas:** animasi mengikuti preferensi reduced motion.

### 2026-12-03 - Perombakan section Paket UMKM
- **Diubah:** section harga menjadi komposisi editorial dengan latar lembut, angka harga lebih menonjol, daftar manfaat lebih mudah dipindai, dan tautan rincian lebih jelas.
- **Ditambahkan:** animasi reveal, aksen latar bergerak, garis gradien animasi, serta interaksi halus pada kartu dan daftar.
- **Aksesibilitas:** animasi mengikuti preferensi reduced motion.

### 2026-12-03 - Garis bawah section 2 dikembalikan
- **Dikembalikan:** satu garis gradasi 2 piksel di batas bawah section struktur, seimbang dengan garis atas.
- **Tetap:** checker grid pada section 2 dan Dot Lembut pada section 3.

### 2026-12-03 - Checker grid menyambungkan section 2 dan 3
- **Dihilangkan:** garis pemisah bawah pada section struktur website.
- **Disatukan:** pola checker grid lembut pada latar section struktur dan Contoh Desain, dengan ukuran pola sama di desktop serta ponsel.

### 2026-12-03 - Latar soft noise section Contoh Desain
- **Diganti:** color blocks dihapus dan diganti gradasi hijau-krem lembut dengan tekstur noise SVG tipis.
- **Disesuaikan:** aksen dekoratif menjadi orb bercahaya yang bergerak pelan; reduced motion tetap didukung.

### 2026-12-03 - Latar color blocks pada section Contoh Desain
- **Diubah:** latar section memakai blok warna mint, kuning lembut, peach, dan lavender dengan susunan responsif.
- **Ditambahkan:** dua blok dekoratif bergerak pelan di belakang galeri; animasi berhenti untuk preferensi reduced motion.

### 2026-12-03 - Rombak ulang section Contoh Desain
- **Diubah:** galeri tiga kartu sejajar menjadi susunan editorial: satu demo utama dan dua demo pendamping; judul, keterangan, dan tautan dipisahkan pada kolom kiri.
- **Ditambahkan:** animasi masuk dari sisi berbeda, zoom foto, gerak dekorasi, kartu miring tipis saat diarahkan, dan animasi tautan.
- **Dijaga:** gambar memakai ukuran responsif Unsplash dan gerakan dimatikan untuk preferensi reduced motion.

### 2026-12-03 - Perombakan section Contoh Desain
- **Diubah:** galeri contoh memakai latar hijau lembut, kartu lebih tegas, gambar lebih dominan, label demo, dan tombol lihat demo yang lebih jelas.
- **Ditambahkan:** animasi reveal bertahap, gerak orb dan titik dekoratif, zoom gambar, serta efek hover/fokus pada kartu dan tautan.
- **Disederhanakan:** keterangan menjadi “Demo kuliner, bukan proyek klien” agar contoh tetap jelas statusnya.
- **Aksesibilitas:** seluruh gerak dekoratif dinonaktifkan saat preferensi reduced motion aktif.

### 2026-12-03 - Garis pemisah menjadi satu garis
- **Diubah:** Double Rule pada section struktur diganti menjadi satu garis gradasi 2 piksel di batas atas dan bawah.
- **Alasan:** tampilan dua garis terasa kurang cocok.

### 2026-12-03 - Penebalan Double Rule
- **Disesuaikan:** garis utama Double Rule pada section struktur menjadi 2 piksel, garis pendamping 1 piksel, dengan kontras gradasi yang lebih tegas.
- **Alasan:** garis sebelumnya terlihat terlalu tipis pada tampilan website.

### 2026-12-03 - Divider Double Rule pada section struktur
- **Diubah:** garis pemisah atas dan bawah section struktur website menjadi pasangan garis horizontal bergradasi dengan jarak tipis.
- **Alasan:** memberi batas visual yang lebih rapi tanpa menambah ornamen atau teks, tetap selaras dengan latar grid hijau lembut.
- **Batas penerapan:** Double Rule dipakai pada section struktur utama; section lain tetap memakai jarak dan warna latarnya agar halaman tidak terasa penuh garis.

### 2026-12-03 - Variasi animasi wave pada galeri divider
- **Ditambahkan:** contoh Liquid Wave, Layered Wave, Water Ripple, Traveling Wave, dan Waveform di galeri lokal.
- **Dijaga:** animasi menggunakan CSS/SVG, responsif, dan dimatikan untuk preferensi reduced motion.
- **Dokumen terkait:** [Galeri garis pemisah](lab-divider-lokal.html).

### 2026-12-03 - Galeri lokal gaya garis pemisah
- **Ditambahkan:** file mandiri `lab-divider-lokal.html` untuk membandingkan pemisah hairline, fade, double, dotted, dashed, label, ikon, wave, zigzag, checker, dan beberapa animasi.
- **Ditambahkan:** filter kategori dan dukungan preferensi reduced motion.
- **Dokumen terkait:** [Galeri garis pemisah](lab-divider-lokal.html).

### 2026-12-03 - Garis pemisah section peta
- **Ditambahkan:** garis tipis bergradasi hijau pada tepi atas dan bawah section peta, dipadukan dengan pola checker latar.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Grid halus pada section peta halaman
- **Diperbaiki:** garis grid diganti pola kotak checker/papan catur berkontras rendah pada latar section peta tujuh halaman, tetap menyatu dengan gradasi hijau.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Perombakan visual section peta halaman
- **Diubah:** panel ringkasan dan grid kartu diganti menjadi jalur visual tujuh halaman dengan node ikon yang terhubung.
- **Diperjelas:** susunan dari Beranda hingga Kontak ditampilkan sebagai satu alur; label tiap halaman tetap singkat.
- **Ditambahkan:** garis jalur teranimasi, node muncul bertahap, dan respons ikon saat hover; reduced motion tetap didukung.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Rombak section peta tujuh halaman
- **Diubah:** section isi website menjadi panel ringkasan dan grid peta halaman dengan label singkat.
- **Dilengkapi:** kartu Tentang ditambahkan agar jumlah tujuh halaman sesuai dengan judul.
- **Ditambahkan:** animasi reveal bertahap, efek hover pada ikon/kartu, dan orb dekoratif yang mengikuti palet hijau hero; reduced motion didukung.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Perbaikan lebar konten hero
- **Diperbaiki:** lebar grid hero kini dibatasi maksimum 1160 piksel dan dipusatkan; aturan tablet dan ponsel memakai lebar kontainer tersendiri.
- **Alasan:** aturan `width: 100%` pada grid menimpa batas kontainer sehingga isi hero melebar sampai tepi layar.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Tinggi hero, animasi badge, dan tilt pratinjau
- **Disesuaikan:** hero kini minimal setinggi viewport; headline dan kolom kiri diperbesar.
- **Ditambahkan:** badge harga dan kartu informasi mengambang naik-turun; pratinjau Macha mengikuti arah kursor dengan efek tilt 3D ringan.
- **Dijaga:** tilt aktif untuk pointer halus, pratinjau tetap bisa dibuka lewat tautan, dan gerakan mengikuti preferensi reduced motion.
- **Dokumen terkait:** halaman [Beranda](public/index.html), [JavaScript utama](public/js/main.js).

### 2026-12-03 - Animasi navbar dan menu aktif
- **Disesuaikan:** navbar mengikuti referensi dengan latar mesh tetap terlihat, brand di kiri, menu Beranda aktif berbentuk pill, dan tombol WhatsApp gelap.
- **Ditambahkan:** animasi masuk bertahap untuk tautan, gerak indikator menu, kilau CTA saat hover, respons logo, dan transisi dropdown ponsel.
- **Dijaga:** semua animasi mengikuti preferensi reduced motion.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Pembaruan pratinjau website hero
- **Diganti:** sumber iframe, label alamat, dan tautan langsung di hero menggunakan `https://ajiz7onsite.github.io/Macha/`.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Mesh gradient hijau dan pratinjau Fannaniaoc
- **Diubah:** latar hero menjadi mesh gradasi hijau lembut dengan tiga orb CSS yang bergerak pelan dan berhenti untuk preferensi reduced motion.
- **Diganti:** foto hero kanan menjadi pratinjau iframe `fannaniaoc.xo.je`, dimuat secara lazy, dengan tautan langsung sebagai fallback.
- **Diselaraskan:** warna navbar, teks hero, tombol, dan elemen harga ke palet hijau.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Penyempurnaan tipografi hero dan navbar
- **Diperjelas:** ukuran tautan navigasi, label, tombol, ringkasan paket, dan teks pendukung agar lebih nyaman dibaca.
- **Disesuaikan:** ukuran serta jarak huruf headline supaya tegas tanpa terlalu rapat; tetap memakai font sistem agar tidak menambah permintaan font eksternal.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Rombak lanjutan hero dan navbar beranda
- **Dirombak:** hero menjadi bidang cobalt penuh dengan aksen coral, lime, dan garis diagonal; navbar kini menyatu langsung di atas bidang hero tanpa kapsul putih.
- **Diselaraskan:** tautan navigasi, tombol menu ponsel, CTA, bingkai foto, badge harga, dan kartu info memakai palet serta bentuk yang sama.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Rancangan baru hero dan navbar beranda
- **Dibuat ulang:** navbar dan hero beranda dengan komposisi editorial berwarna krem, biru kobalt, coral, dan lime, tanpa memakai markup rancangan sebelumnya.
- **Dipertahankan:** tautan navigasi, menu responsif, CTA WhatsApp, kata kunci jasa website UMKM, harga mulai, cakupan halaman, dan estimasi waktu.
- **Ditambahkan:** foto Unsplash, animasi masuk ringan, interaksi tombol, serta dukungan reduced motion.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Pengosongan hero dan navbar beranda
- **Dihapus sementara:** markup navbar dan hero dari beranda agar rancangan berikutnya dimulai tanpa terikat desain sebelumnya.
- **Dihapus:** override navbar yang dibuat pada iterasi sebelumnya; section layanan kini menjadi konten pertama setelah pembuka aksesibilitas.
- **Dokumen terkait:** halaman [Beranda](public/index.html).

### 2026-12-03 - Navbar mengambang di atas hero
- **Diubah:** header menjadi panel gradien mengambang di atas hero, sehingga tidak lagi menyisakan baris ruang di bawah navbar.
- **Disesuaikan:** jarak atas dan tinggi hero beranda serta hero halaman lain agar konten tetap terbaca dan tidak tertutup panel, termasuk di layar ponsel.
- **Dokumen terkait:** halaman [Beranda](public/index.html), [stylesheet](public/css/styles.css).

### 2026-12-03 - Perbaikan strip bawah navbar
- **Diperbaiki:** garis pemisah di bawah navbar kini berupa strip gradien berwarna penuh setinggi 8 piksel agar tersambung ke hero tanpa celah putih.
- **Diterapkan:** konsisten pada stylesheet bersama dan CSS awal tujuh halaman.
- **Dokumen terkait:** [Beranda](public/index.html), [stylesheet](public/css/styles.css).

### 2026-12-03 - Navbar gradien AJIEEB
- **Diubah:** navigasi tujuh halaman mengikuti referensi dengan identitas AJIEEB, tautan Beranda, Layanan, Contoh, Harga, Tentang, FAQ, dan Kontak, serta tombol WhatsApp `Pesan Website 300rb`.
- **Diperbarui:** latar gradien pastel, aksen garis navy-koral, status halaman aktif, dan menu dropdown responsif untuk layar tablet dan ponsel.
- **Dipertahankan:** nomor WhatsApp AJIEEB, tautan halaman, akses keyboard, dan perilaku menu yang dikendalikan JavaScript.
- **Dokumen terkait:** halaman [Beranda](public/index.html), [stylesheet](public/css/styles.css).

### 2026-12-03 ? Hero future simple AJIEEB
- **Diubah:** hero memakai palet navy, cyan, dan lime; headline dipersingkat menjadi ?Usahamu. Naik kelas.? dengan keterangan layanan singkat.
- **Diringkas:** informasi harga ditampilkan pada satu badge; detail halaman dan waktu dibuat chip pendek, CTA disederhanakan.
- **Dipertahankan:** metadata SEO tetap menjelaskan jasa pembuatan website UMKM dan landing page secara alami.
- **Dokumen terkait:** [Beranda](public/index.html), [stylesheet](public/css/styles.css).

### 2026-12-03 ? Perombakan hero Beranda
- **Diubah:** headline kini langsung menjelaskan jasa pembuatan website untuk UMKM; deskripsi menyebut landing page secara alami bersama manfaat, harga, cakupan paket, dan estimasi.
- **Diperbarui:** tata letak hero, hierarki CTA, ringkasan paket, bingkai foto, dan penyesuaian ponsel; URL halaman serta jalur gambar tetap sama.
- **Alasan:** membuat layanan utama cepat dipahami pengunjung dan memperjelas relevansi halaman untuk pencarian website UMKM tanpa menjejalkan kata kunci.
- **Dokumen terkait:** [Beranda](public/index.html), [stylesheet](public/css/styles.css).

### 2026-11-29 - Pemisahan berkas publik dari dokumentasi proyek
- **Diubah:** halaman HTML, CSS, JavaScript, sitemap, robots, llms.txt, dan file verifikasi dipindahkan ke `public/`.
- **Diubah:** GitHub Actions hanya mengunggah isi `public/` ke root `htdocs/`, sehingga URL publik dan lokasi file SEO tetap di root situs.
- **Alasan:** memisahkan source website dari dokumentasi dan konfigurasi repositori agar folder proyek rapi dan dokumen internal tidak ikut diterbitkan.
- **Dokumen terkait:** [struktur frontend](docs/DESIGN_AND_FRONTEND.md), [README](README.md), [workflow deploy](.github/workflows/deploy.yml).

### 2026-11-29 — Ringkasan situs untuk agen AI
- **Ditambahkan:** `llms.txt` berformat Markdown dengan H1, ringkasan AJIEEB, rincian paket, batas klaim, dan tautan halaman utama.
- **Diperjelas:** file ini merupakan proposal komunitas, bukan pengganti SEO/sitemap dan bukan jaminan akses bot; proteksi browser InfinityFree gratis tetap dapat memblokir crawler otomatis.
- **Dokumen terkait:** [llms.txt](public/llms.txt), [README](README.md), [roadmap](docs/ROADMAP.md).

### 2026-11-25 — Peta lokasi AJIEEB
- **Ditambahkan:** sematan Google Maps pada halaman Kontak dengan judul iframe yang aksesibel dan tata letak responsif.
- **Dioptimalkan:** iframe memakai `loading="lazy"` dan ruangnya dicadangkan agar peta di bawah konten awal tidak membebani render awal atau menggeser tata letak.
- **Diperbarui:** metadata Kontak dan dokumentasi menyebut peta lokasi AJIEEB.
- **Dokumen terkait:** [halaman Kontak](public/kontak.html), [stylesheet](public/css/styles.css), [README](README.md), [roadmap](docs/ROADMAP.md).

### 2026-11-25 — Live chat Tawk.to
- **Ditambahkan:** widget Tawk.to AJIEEB pada semua halaman melalui satu pemuat bersama di JavaScript.
- **Dioptimalkan:** skrip pihak ketiga baru diminta setelah halaman selesai dimuat dan browser idle (atau jeda 2,5 detik pada browser tanpa `requestIdleCallback`).
- **Alasan:** menyediakan kanal live chat tanpa menambah skrip pada jalur render awal.
- **Dokumen terkait:** [JavaScript](public/js/main.js), [README](README.md), [roadmap](docs/ROADMAP.md).

### 2026-11-25 — Penguatan SEO situs AJIEEB
- **Diperjelas:** judul, deskripsi, cuplikan Open Graph, dan pengantar tiap halaman menyebut layanan website UMKM, cakupan, paket/harga, demo, serta kontak dengan lebih spesifik.
- **Ditambahkan:** data terstruktur Organization dan WebSite pada beranda, hanya memakai fakta usaha yang tersedia.
- **Diperbarui:** README dan roadmap mencatat domain aktif dan status SEO/GSC yang sebenarnya; verifikasi Search Console dan pengiriman sitemap tetap langkah manual.
- **Alasan:** membantu mesin pencari dan calon pelanggan memahami isi situs tanpa klaim peringkat atau hasil yang dijamin.
- **Dokumen terkait:** [halaman situs](public/index.html), [README](README.md), [roadmap](docs/ROADMAP.md).

### 2026-11-25 — Rantai render awal dan font ikon
- **Diubah:** gaya kritis header/hero kini inline, stylesheet lengkap dipreload nonblocking, dan animasi reveal tidak lagi menunda hero atau judul halaman.
- **Diubah:** font ikon Font Awesome dimuat setelah halaman tampil, memakai `font-display: swap`, sambil mempertahankan ikon CDN dan subset glyph yang dipakai.
- **Alasan:** menanggapi laporan rantai CSS-ke-font dan penundaan render LCP yang masih muncul setelah optimasi awal.
- **Dokumen terkait:** [stylesheet](public/css/styles.css), [font ikon](public/css/icon-fonts.css), [JavaScript](public/js/main.js), [rancangan frontend](docs/DESIGN_AND_FRONTEND.md), [roadmap](docs/ROADMAP.md).

### 2026-11-25 — Perbaikan temuan Lighthouse/PageSpeed
- **Diubah:** teks sekunder berkontras rendah digelapkan; Google Fonts diganti font sistem; stylesheet Font Awesome penuh diganti subset ikon yang digunakan, dengan file font CDN memakai `font-display: swap`.
- **Dioptimalkan:** gambar Unsplash memakai `srcset`/`sizes` dan kualitas 72; gambar hero tetap diprioritaskan untuk LCP.
- **Alasan:** menanggapi laporan kontras, CSS tak terpakai, pemblokiran render/font, keterlambatan LCP, dan ukuran gambar yang melebihi ukuran tampil.
- **Dokumen terkait:** [stylesheet](public/css/styles.css), [halaman HTML](public/index.html), [rancangan frontend](docs/DESIGN_AND_FRONTEND.md), [roadmap](docs/ROADMAP.md).

### 2026-11-25 — File verifikasi Google Search Console
- **Ditambahkan:** `google38392546284992d2.html` di root repositori agar workflow menempatkannya pada root situs AJIEEB.
- **Status:** file disertakan dalam deployment berikutnya; verifikasi kepemilikan di Search Console masih perlu diselesaikan.
- **Dokumen terkait:** [roadmap](docs/ROADMAP.md), [workflow deployment](.github/workflows/deploy.yml).

### 2026-11-25 — Fondasi SEO untuk situs AJIEEB
- **Ditambahkan:** canonical dan Open Graph unik pada tujuh halaman, serta `sitemap.xml` dan `robots.txt`.
- **Diperjelas:** SEO ini untuk website AJIEEB sendiri; implementasi Search Console dan pengiriman sitemap menunggu situs tayang dan domain terverifikasi. URL `ajieeb.gt.tc` masih rencana dan harus disesuaikan bila alamat akhir berubah.
- **Alasan:** menyiapkan penemuan serta pemahaman halaman AJIEEB oleh mesin pencari, terpisah dari layanan SEO yang ditawarkan kepada klien.
- **Dokumen terkait:** [README](README.md), [roadmap](docs/ROADMAP.md), [sitemap](public/sitemap.xml), [robots](public/robots.txt).

### 2026-11-25 — Penyempurnaan ruang, tipografi, dan visual
- **Diubah:** jarak kosong vertikal dirapatkan, teks kecil dinaikkan agar terbaca, dan judul pemasaran diringkas.
- **Ditambahkan:** foto ilustrasi lebih menonjol pada halaman Layanan, FAQ, dan Kontak; ikon layanan dan poin manfaat diperkuat.
- **Alasan:** menyesuaikan rancangan dengan arahan pemilik agar lebih visual, jelas, dan nyaman dibaca.
- **Dokumen terkait:** [stylesheet](public/css/styles.css), [rancangan frontend](docs/DESIGN_AND_FRONTEND.md).

### 2026-11-25 — Website dipecah menjadi tujuh halaman
- **Diubah:** struktur satu halaman dengan tujuh bagian diganti menjadi tujuh dokumen HTML terpisah: Beranda, Layanan, Contoh, Harga, Tentang, FAQ, dan Kontak.
- **Diubah:** navigasi bersama, konten, harga paket, struktur file, dan dokumentasi diselaraskan ke rancangan tujuh halaman standar.
- **Alasan:** pemilik menginginkan tiap bagian menjadi halaman tersendiri.
- **Dokumen terkait:** [halaman Beranda](public/index.html), [rancangan frontend](docs/DESIGN_AND_FRONTEND.md), [ringkasan proyek](docs/PROJECT_BRIEF.md), [draf konten](docs/WEBSITE_DRAFT.md), [README](README.md).

### 2026-11-25 — Animasi antarmuka ringan
- **Ditambahkan:** animasi reveal saat scroll dengan jeda ringan pada kelompok kartu serta gerak halus pada aksen hero.
- **Diperhatikan:** animasi menghormati preferensi `prefers-reduced-motion`; konten tetap terlihat jika JavaScript tidak berjalan.
- **Dokumen terkait:** [stylesheet](public/css/styles.css), [JavaScript](public/js/main.js), [rancangan frontend](docs/DESIGN_AND_FRONTEND.md).

### 2026-11-25 — Fondasi tampilan dan frontend
- **Ditambahkan:** halaman awal `index.html`, stylesheet responsif, dan JavaScript ringan untuk menu mobile/tahun footer.
- **Ditambahkan:** rancangan visual dengan warna hijau-krem, tipografi sans-serif, ikon Font Awesome, foto Unsplash, tujuh bagian halaman, dan CTA WhatsApp.
- **Diperjelas:** Tawk.to belum diaktifkan; Maps dan Search Console menunggu informasi/akses yang dibutuhkan.
- **Dokumen terkait:** [rancangan frontend](docs/DESIGN_AND_FRONTEND.md), [README](README.md).

### 2026-11-25 — Draf struktur dan teks website
- **Ditambahkan:** draf satu halaman tujuh bagian dalam bahasa Indonesia, termasuk layanan, harga, demo portofolio, FAQ, dan kontak WhatsApp.
- **Diperjelas:** demo ditandai sebagai konsep; keterbatasan layanan gratis, SEO, Search Console, revisi, waktu pengerjaan, dan perawatan dijelaskan dalam bahasa pengunjung.
- **Dokumen terkait:** [draf website](docs/WEBSITE_DRAFT.md), [README](README.md).

### 2026-11-25 — Inventaris portofolio awal
- **Ditinjau:** halaman portofolio Ajiz7onSite mencantumkan 20 demo konsep website makanan/minuman dan tautan langsung ke masing-masing demo.
- **Ditinjau:** sumber halaman untuk seluruh 20 demo; pola umumnya landing page dengan produk unggulan dan ajakan bertindak. Ditemukan judul halaman Boba yang menyebut “MOCHA”, perlu dikonfirmasi.
- **Diperjelas:** demo harus dilabeli sebagai contoh/konsep, bukan proyek klien kecuali statusnya dikonfirmasi.
- **Dokumen terkait:** [ringkasan proyek](docs/PROJECT_BRIEF.md), [README](README.md).

### 2026-11-25 — Pilihan layanan tambahan SEO atau Search Console
- **Diperjelas:** biaya tambahan Rp100.000 berlaku untuk satu pilihan: SEO dasar per halaman atau bantuan penyiapan Google Search Console. Paket dasar Rp300.000 ditambah salah satu pilihan menjadi Rp400.000.
- **Catatan:** jika klien meminta kedua opsi, harga gabungannya harus disepakati terpisah.
- **Dokumen terkait:** [ringkasan proyek](docs/PROJECT_BRIEF.md), [README](README.md).

### 2026-11-25 — Profil usaha dan ketentuan konten
- **Dicatat:** AJIEEB menawarkan jasa pembuatan website UMKM untuk seluruh Indonesia, dengan fokus harga terjangkau dan layanan gratis jika tersedia.
- **Dicatat:** teks akan disusun menggunakan riset/sumber gratis bila memungkinkan; portofolio sudah tersedia; WhatsApp 083172527880.
- **Dicatat:** estimasi pengerjaan 3–7 hari setelah materi/akses lengkap; perawatan ringan berfokus pada error sederhana dan pekerjaan berat memerlukan tambahan kode serta kesepakatan terpisah.
- **Diperjelas:** dokumentasi tidak menjanjikan website dapat diakses selamanya pada hosting/subdomain gratis; ketersediaannya mengikuti penyedia.
- **Belum final:** apakah tambahan Rp100.000 untuk SEO/Search Console berlaku per pilihan atau sebagai satu paket yang klien boleh pilih salah satunya.
- **Dokumen terkait:** [ringkasan proyek](docs/PROJECT_BRIEF.md), [README](README.md).

### 2026-11-25 — Pemisahan biaya SEO dan Search Console
- **Diubah:** paket dasar Rp300.000 tidak lagi mencakup SEO/Search Console. Keduanya menjadi tambahan Rp100.000, dengan total Rp400.000 bila dipilih.
- **Alasan:** memisahkan biaya optimasi dasar dan penyiapan Search Console dari paket pembuatan website.
- **Dokumen terkait:** [ringkasan proyek](docs/PROJECT_BRIEF.md), [README](README.md).

### 2026-11-25 — Harga rancangan paket dasar
- **Diputuskan:** harga awal paket standar dirancang Rp300.000 dengan subdomain/hosting gratis bila tersedia, alur GitHub dan Cloudflare, Tawk.to, Google Maps, SEO dasar per halaman, dan bantuan penyiapan Search Console.
- **Diperjelas:** batas paket satu halaman tujuh bagian, dua putaran revisi, materi gambar dari klien, serta biaya pihak ketiga/upgrade dan pekerjaan tambahan berada di luar paket kecuali disepakati lain.
- **Catatan:** harga masih rancangan; ketersediaan subdomain dan kompatibilitas layanan perlu diperiksa sebelum ditawarkan.
- **Dokumen terkait:** [ringkasan proyek](docs/PROJECT_BRIEF.md), [README](README.md).

### 2026-11-25 — Ketentuan perawatan
- **Diputuskan:** perawatan ringan direncanakan Rp150.000 per hari kerja; pekerjaan berat dinilai dan ditawarkan terpisah untuk disepakati sebelum dikerjakan.
- **Diperjelas:** contoh pekerjaan ringan dan berat serta proses persetujuan saat cakupan berubah ditambahkan ke ringkasan proyek.
- **Dokumen terkait:** [ringkasan proyek](docs/PROJECT_BRIEF.md), [README](README.md).

### 2026-11-25 — Rancangan cakupan layanan dan proses kerja
- **Dicatat:** rancangan standar tujuh bagian dalam satu halaman, batas dua putaran revisi, pembagian tanggung jawab teks/aset, hosting hemat, fitur dasar, proses kerja, dan biaya perawatan sementara Rp150.000.
- **Diperjelas:** InfinityFree adalah hosting, GitHub mengelola kode, dan Cloudflare berperan pada DNS/proxy/CDN sesuai dukungan—bukan backend aplikasi.
- **Belum final:** biaya perawatan Rp150.000 belum jelas satuannya; domain gratis, cakupan biaya tambahan, serta ketersediaan integrasi perlu diverifikasi sebelum dijanjikan.
- **Dokumen terkait:** [ringkasan proyek](docs/PROJECT_BRIEF.md), [README](README.md).

### 2026-11-25 — Sumber gambar dan ikon sementara
- **Diputuskan:** Unsplash menjadi sumber foto sementara dan Font Awesome CDN menjadi sumber ikon.
- **Diubah:** dokumentasi meminta pelacakan sumber foto, optimasi ukuran, konsistensi ikon, serta label aksesibel pada kontrol.
- **Alasan:** memakai sumber visual yang mudah digunakan pada tahap awal desain.
- **Dokumen terkait:** [README](README.md), [ringkasan proyek](docs/PROJECT_BRIEF.md).

### 2026-11-25 — Acuan desain dan gaya konten
- **Diubah:** dokumentasi menetapkan WCAG 2.2, MDN, Google Search Central, dan Material Design sebagai acuan untuk aksesibilitas, implementasi web, SEO, dan inspirasi visual.
- **Diubah:** arah konten menekankan tampilan sederhana serta penggunaan gambar/ikon untuk pemasaran dan pemahaman, dengan label atau frasa pendek (umumnya 1–3 kata) saat konteksnya jelas.
- **Alasan:** menjaga pengalaman AJIEEB tetap mudah dipahami dan konsisten bagi calon pelanggan UMKM.
- **Dokumen terkait:** [README](README.md), [ringkasan proyek](docs/PROJECT_BRIEF.md).

### Ditambahkan
- Dokumentasi awal AJIEEB untuk website jasa pembuatan website UMKM.
- Ringkasan proyek, roadmap awal, dan aturan pemeliharaan catatan perubahan.

### Diputuskan
- Nama proyek: **AJIEEB (Ajiz Web)**.
- Sasaran: menawarkan jasa pembuatan website untuk UMKM.
- Arah desain: profesional, sederhana, mudah dipahami, dan responsif; terinspirasi prinsip desain yang jelas dan konsisten.
- Teknologi frontend: HTML, CSS, dan JavaScript.
- Rencana platform: GitHub, InfinityFree, Cloudflare, dan Google Search Console.
- Domain yang diusulkan: `ajieeb.gt.tc`, menunggu verifikasi ketersediaan dan dukungan teknis.
- Halaman awal: Beranda, Layanan, Portofolio, Paket & Harga, Tentang, FAQ, dan Kontak/Konsultasi.
- Integrasi yang direncanakan: WhatsApp, Google Maps bila lokasi relevan, dan live chat setelah layanan dipilih.

### Belum diputuskan
- Daftar layanan final, harga/paket, portofolio nyata, profil bisnis, dan kontak WhatsApp.
- Penyedia live chat dan metode penerimaan formulir.
- Ketersediaan domain serta konfigurasi DNS/SSL yang kompatibel dengan hosting.

## Format entri berikutnya

Tambahkan entri baru di bagian **Unreleased**. Contoh:

```md
### YYYY-MM-DD — Ringkasan perubahan
- **Diubah:** apa yang berubah.
- **Alasan:** mengapa perubahan dilakukan.
- **Dokumen terkait:** tautan ke dokumen yang diperbarui.
```
