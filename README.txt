TERANG CO. — paket publish
==========================

Dibuat ulang: 20 Agustus 2026 (rev. 2)

Isi folder ini sudah siap di-upload apa adanya ke web root Hostinger
(biasanya public_html/). Struktur akhirnya:

  public_html/
    curhat/index.html         -> /curhat/             (Curhat Katolik — dibangun dari _src/curhat/)
    index.html                -> /                    (Landing — DIBANGUN dari _src/landing/, lihat bawah)
    katalog/index.html        -> /katalog/
    produk/<id>/index.html    -> /produk/<id>/        (38 halaman produk)
    produk/index.html         -> /produk/?id=<id>     (link lama, tetap jalan)
    keranjang/index.html      -> /keranjang/
    ziarah/index.html         -> /ziarah/
    hampers/index.html        -> /hampers/
    jurnal/index.html         -> /jurnal/
    jurnal/artikel/<slug>/    -> /jurnal/artikel/<slug>/  (16 artikel)
    jurnal/artikel/index.html -> /jurnal/artikel/#<slug>   (link lama, tetap jalan)
    ziarah/rute/<slug>/       -> /ziarah/rute/<slug>/ (6 rute + custom)
    tentang/index.html        -> /tentang/
    kontak/index.html         -> /kontak/
    kebijakan-privasi/        -> /kebijakan-privasi/
    syarat-ketentuan/         -> /syarat-ketentuan/
    404.html                  -> halaman tidak ditemukan
    .htaccess                 -> routing 404, redirect HTTPS, MIME WebP,
                                 cache header, security header
    faq/index.html            -> /faq/
    salve-regina/             -> /salve-regina/  (Maria digambar dengan ayat; WebGL)
    admin/kuitansi/           -> kuitansi & invoice ulang pesanan toko (admin)
    admin/resi/               -> label pengiriman (admin)
    admin/ziarah/             -> invoice & kuitansi per termin perjalanan ziarah
                                 (admin; noindex, diblokir robots.txt)
    _src/                     <- sumber halaman yang di-build (tidak disajikan,
                                 diblokir .htaccess)
    support.js
    robots.txt                -> /robots.txt
    sitemap.xml               -> /sitemap.xml
    llms.txt                  -> /llms.txt   (ringkasan toko untuk AI/chatbot)
    data/                     <- konten katalog, jurnal, hampers, form
    assets/                   <- semua foto produk & artikel

CARA UPLOAD
1. Zip isi folder publish/ (bukan foldernya sendiri).
2. Hostinger > File Manager > public_html > Upload > Extract.
3. Selesai. Buka domainmu.

MENGUBAH KONTEN SETELAH LIVE
Tidak perlu menyentuh HTML. Semua isi ada di:
  data/products.js     produk + kategori (termasuk sub-kategori)
  data/journal.js      metadata artikel (judul, dek, penulis, foto)
  data/post-bodies.js  isi tulisan artikel
  data/hampers.js      paket hampers
  data/verses.js       ayat harian di header
  data/forms.js        endpoint Google Form (pesanan, ziarah, vendor)
  data/cart.js         logika keranjang (jangan diedit tanpa perlu)
Edit file itu di File Manager, save, refresh. Foto baru: upload ke
assets/ lalu tulis "/assets/nama-file.webp" di entri produknya.

FORMAT FOTO
Semua foto disimpan WebP, maksimal 2000 × 2500 px (4:5 portrait, margin
12–15%). Kalau kamu punya PNG/JPG baru, konversi dulu ke WebP sebelum
upload — ukuran filenya turun 80–90% tanpa beda terlihat di layar.

CATATAN: artikel yang sudah ditulis utuh muncul otomatis di bagian
"Baru terbit" di /jurnal/ — dasarnya keberadaan slug-nya di
data/post-bodies.js. Tidak perlu ditandai manual.
Di dalam p dan list, **tebal** dan *miring* otomatis jadi penekanan.
Catatan di bawah foto utama (kredit foto, atau "Gambar hanya ilustrasi.")
diisi lewat photoCredit di data/journal.js.

CATATAN TEKNIS
- Halaman ini HARUS diakses lewat http/https, bukan dibuka langsung
  dari file (data/*.js dimuat sebagai ES module).
- LINK DI TEMPLATE PAKAI dc-href / dc-src, BUKAN href / src.
  Di dalam blok <x-dc>, link dan gambar yang nilainya dari data ditulis
  dc-href="{{ p.href }}" dan dc-src="{{ p.image }}". support.js mengubahnya
  kembali jadi href/src saat halaman dirender. Kalau ditulis href="{{ ... }}",
  Google membaca teks mentahnya sebagai URL (mis. /produk/x/{{ p.href }})
  dan melaporkannya sebagai 404 di Search Console. Link biasa yang nilainya
  tetap (href="/katalog/") tidak perlu diubah.
- support.js dimuat dengan ?v=20261110. Kalau support.js diubah, naikkan
  angka ini di semua halaman (cache browser 7 hari).
- Semua path di dalam HTML bersifat absolut (/assets/, /data/,
  /support.js), jadi paket ini harus berada di web ROOT — bukan di
  subfolder seperti /toko/.
- React & Babel dimuat dari unpkg.com saat halaman dibuka. Kalau nanti
  mau lepas dari CDN, unduh tiga file di support.js (REACT_URL,
  REACT_DOM_URL, BABEL_URL), simpan di /vendor/, lalu ganti URL-nya.
- SEMUA 70 halaman sudah di-prerender: isinya tertulis langsung di HTML,
  jadi Google membacanya tanpa JavaScript. Rincian: 1 landing, 1 katalog,
  38 produk, 1 ziarah, 7 rute, 1 jurnal, 12 artikel, 1 hampers, 1 keranjang,
  1 tentang, 1 kontak, 1 FAQ, 2 legal, + 2 halaman kompatibilitas link lama
  (/produk/?id= dan /jurnal/artikel/#slug). Plus 404.html.
- Keranjang & checkout mengirim pesanan lewat Google Form ke Sheets;
  pembayaran masih manual (transfer + konfirmasi WhatsApp).

SEO & SOSIAL
Setiap halaman punya <title>, description, canonical, Open Graph, dan
Twitter Card di dalam <head>. Domain yang dipakai: https://peziarah.com
Kalau domainnya berubah, ganti string itu di:
  - <head> setiap file index.html (canonical + og:url + og:image)
  - robots.txt, sitemap.xml, llms.txt
  - fungsi seo() di produk/index.html
Gambar share: /assets/og-peziarah.jpg (1200x630, JPEG — di bawah 600 KB supaya preview WhatsApp muncul). Favicon: /assets/favicon.png
Setelah live: daftarkan sitemap.xml di Google Search Console, lalu tes
tampilan share lewat Facebook Sharing Debugger & WhatsApp.

SEMUA HALAMAN SUDAH DI-PRERENDER
Setiap produk punya foldernya sendiri dengan <title>, deskripsi, canonical,
Open Graph, gambar share sendiri (/assets/og/<id>.jpg), dan data terstruktur
Product + BreadcrumbList yang sudah tertulis di dalam HTML — tidak perlu
JavaScript. Isi ringkas produk juga ditulis di dalam <noscript> supaya
crawler yang tidak menjalankan JS tetap membaca nama, harga, deskripsi,
dan spesifikasi.

PENTING — HALAMAN INI HASIL BUILD:
Kalau kamu mengubah harga, nama, atau deskripsi di data/products.js lewat
File Manager, katalog langsung berubah TAPI 38 halaman produk masih memuat
teks lama di <head> dan <noscript>-nya. Minta build ulang lalu upload lagi
folder produk/ setiap kali ada perubahan harga atau copy produk.

CARA BELI PER PRODUK (sejak 9 November 2026)
Di data/products.js, setiap produk bisa diberi:
  order: "preorder"  -> badge PRE-ORDER; halaman produk menjelaskan barang
                        dibuat setelah dipesan (produksi `lead`, bawaan
                        10–14 hari kerja, lalu 1–4 hari kerja kirim).
                        Tetap bisa masuk keranjang.
  order: "wa"        -> pemesanan ditunda: harga, pilihan, dan tombol keranjang
                        di halaman produk diabu-abukan, ada kotak ungu
                        "Tanya via WhatsApp". Tidak bisa masuk keranjang dari
                        mana pun (termasuk Essentials) — kecuali mode admin.
  hidden: true       -> tidak tampil di mana pun; halaman produknya
                        dialihkan ke /katalog/.
  stock: 0           -> SOLD OUT (atau teks soldLabel, mis. "TERJUAL").
MODE ADMIN TOKO: buka halaman toko mana pun dengan ?admin=1 (atau klik
"MODE ADMIN TOKO" di /admin/kuitansi/ atau /admin/resi/). Di browser itu saja,
produk "wa" bisa dimasukkan ke keranjang lagi untuk membuat invoice/PDF dari
/keranjang/ seperti biasa. Pil "MODE ADMIN TOKO · MATIKAN" di kiri bawah
menandai mode ini aktif; klik untuk mematikan (atau ?admin=0). Pelanggan tidak
melihat perubahan apa pun. Catatan: mode ini bukan pengaman — siapa pun yang
tahu ?admin=1 bisa membukanya, tapi pesanan tetap dikonfirmasi manual.
Keranjang lama otomatis membuang barang "wa"/terjual/tersembunyi dan
menyesuaikan harga varian yang berubah. products.js dan cart.js dimuat
dengan ?v=YYYYMMDD — naikkan angkanya di semua HTML setiap kali file itu
berubah (cache JS 7 hari).

MASIH PLACEHOLDER — GANTI SEBELUM DIIKLANKAN
- Nomor WhatsApp (wa.me/6281542615445) di semua halaman, termasuk link WA
  di footer.
- Rekening bank di /keranjang/ dan /faq/.
- Nama badan usaha & alamat terdaftar di /kebijakan-privasi/ dan
  /syarat-ketentuan/ (sekarang masih generik).
- Sekitar sepertiga foto produk masih placeholder bergaris.

BARU 20 NOVEMBER 2026
- Bag Charm NFC “Berkah Dalem”: pilihan chip BCA Flazz sekarang +Rp 20K
  (Rp 270K); Mandiri e-Money tetap Rp 250K. Diatur lewat `add: [0, 20000]`
  di data/products.js. products.js sekarang ?v=20261120.

BARU 19 NOVEMBER 2026
- /christian-core/ jadi "Katolik Yang Mana Kamu?": lookbook tujuh persona
  umat paroki (lingkar 3D + mode Runway), kuis 5 pertanyaan, detail per
  persona dengan cerita, titik barang, dan satu tombol "Masukkan n ke
  keranjang" (data/cart.js yang sama dengan seluruh situs).
- Isi persona, cerita, kuis, dan titik foto ada di data/looks.js
  (?v=20261119). Harga, opsi, dan status pre-order/WA tetap dari
  data/products.js. Sumber halaman: _src/christian-core/ —
  jalankan `python3 _src/christian-core/build.py` setelah mengubah
  looks.js atau page.html (butuh node dan Pillow). Build juga membuat
  /christian-core/<persona>/ (tautan bagikan, kartu OG sendiri) dan
  assets/og/christian-core*.jpg.
- Foto persona: assets/lookbook/*.webp, 900×1118, latar putih (dibuat
  putih bersih supaya menyatu dengan kertas). Persona tanpa foto
  ditulis `photo: false` di looks.js.
- Halaman produk yang barangnya ada di foto persona menampilkan link
  "Dipakai di lookbook: … →" (dibaca dari looks.js).

BARU 13 NOVEMBER 2026
- Produk baru: Rosario 1 Dekade — Batu Giok (/produk/rosario-1-dekade/),
  Rp 250K, siap kirim, 4 model (pilihan MODEL mengganti foto). Perangkai:
  Minuet Petite Rosary. products.js sekarang ?v=20261113.
- Produk baru: Bag Charm NFC “Berkah Dalem” (/produk/bagcharm-berkah-dalem/),
  Rp 250K, pre-order, kategori Merch. Pilihan chip: Mandiri e-Money atau
  BCA Flazz (bisa untuk tol, KRL, MRT, TransJakarta, parkir).

BARU 20 AGUSTUS
- Produk baru: Jaket Bomber Bordir Custom (/produk/bomber-bordir-angkatan/),
  masuk kategori Merch. Foto asli: contoh Van Lith angkatan 32.
- Blok "Seragam Rombongan" di /ziarah/ sekarang memakai dua foto jaket itu
  (sebelumnya placeholder).

SUDAH BERES (tidak perlu diapa-apakan lagi)
- Kebijakan Privasi & Syarat Ketentuan sudah jadi halaman, link footer
  di seluruh 69 halaman sudah menunjuk ke sana.
- Instagram & Facebook di footer sudah menunjuk URL sungguhan.
- Semua path gambar/data absolut (/assets/, /data/).
- .htaccess sudah mengatur 404, HTTPS, MIME WebP, cache, security header.

GOOGLE ANALYTICS
----------------
Pelacakan berjalan lewat Google Tag Manager (GTM-NQS6GCB7), bukan tag GA4
langsung di tiap halaman. Detail event, Meta Pixel, dan Conversions API ada
di README-TRACKING.md. Halaman baru yang publik perlu potongan GTM yang sama;
halaman admin sengaja tanpa GTM.

HALAMAN /salve-regina/
Gambar Maria (karya Peziarah) yang garisnya diisi ayat Douay-Rheims, digerakkan
dengan WebGL. index.html sudah di-prerender (teks, semua ayat, SEO), jadi tetap
terbaca tanpa JavaScript; tanpa WebGL pengunjung melihat gambar diamnya.
salve-regina.js dan index.html adalah HASIL BUILD dari _src/salve-regina/ —
ubah ayat atau teks di sana, lalu build ulang (lihat _src/salve-regina/README.md).

ADMIN: TAGIHAN ZIARAH (/admin/ziarah/)
Invoice dan kuitansi perjalanan ziarah, per termin, untuk rombongan dan grup
kecil setelah proposal disetujui. Tidak ada checkout: harga datang dari
proposal per pos, jadi dokumen diterbitkan admin dan dikirim lewat WhatsApp.
- Termin standar (data/invoice.js, TRIP_STAGES): uang muka 30% saat
  konfirmasi (jatuh tempo 3 hari setelah invoice), 50% di H-14, pelunasan
  20% di H-7. "Lunas sekaligus" untuk pemesanan mepet.
- Pembatalan (TRIP_CANCEL): 30% sebelum H-14, 50% H-14 s.d. H-8, 75% H-7,
  100% kurang dari H-7 — dari biaya perjalanan, di luar titipan. Tabel
  tanggalnya tercetak di setiap PDF. Ubah angka di data/invoice.js DAN di
  /syarat-ketentuan/ bagian 6 bersamaan.
- Titipan (persembahan misa, stipendium romo, kolekte) tercetak terpisah,
  diteruskan utuh, bukan pendapatan Peziarah.
- Nomor dokumen = kode perjalanan + termin: ZR-XXXXX-DP / -T2 / -LN;
  per peserta ZR-XXXXX-P03-DP. Kode dari formulir permintaan (ZR-, BY-, CG-).
- PDF memakai kepala, kaki, dan kotak rekening yang sama dengan invoice toko.
- Pencatatan tanpa Sheet baru: setiap invoice/kuitansi menandai baris
  permintaan perjalanan itu (Sheet formulir Rombongan / Grup kecil / Susun
  sendiri) lewat Apps Script: Status Order -> Lunas, Total, Bayar, Riwayat,
  tautan PDF. Pengaturan: ZIARAH di meta-capi-apps-script.gs
  (README-TRACKING.md bagian D). Salinan PDF ke Drive "Invoice
  Peziarah/<bulan>/". Pembayaran pertama yang tercatat = satu purchase GA4
  + Meta senilai total perjalanan.
- Draf tersimpan di browser per kode perjalanan; pindah perangkat lewat
  "Salin / tempel draf".
- data/ziarah-tarif.js: daftar tujuan, pos biaya (basis jumlah + harga),
  titipan, dan slot formula() untuk rumus per peserta. Harga null = diisi
  di halaman. Naikkan TARIF_JS ?v= di admin/ziarah/index.html setelah edit.
- Kode perjalanan dan nomor peserta dibuat otomatis; jumlah pos dihitung
  dari peserta/hari/malam/kamar/kendaraan.
- Penawaran (ZR-XXXXX-Q) dan rencana perjalanan: itinerary ditempel dari
  Sheets/Excel, tercetak di halaman tersendiri pada penawaran/invoice/kuitansi.
- Pratinjau di Claude: _src/admin-ziarah-preview/build.py (lihat README di sana).

LANDING (index.html) — sejak 9 November 2026
index.html dibangun ulang dari _src/landing/ (folder ini diblokir .htaccess):
  head.html      <head>: title, meta, OG, JSON-LD, GTM. Ubah meta di sini.
  body.dc.html   isi halaman (template). Produk unggulan = FEATURED, rute =
                 ROUTE_IDS, tulisan yang tidak ditampilkan = POST_SKIP.
  build.py       python3 _src/landing/build.py (dari root repo).
Header dan footer TIDAK ditulis di body.dc.html: build.py menyalinnya dari
produk/index.html, jadi selalu sama dengan halaman lain (komponen Header dan
Footer di design system Peziarah). Blok statis #__pr (yang dibaca Google)
dibuat otomatis dari data/products.js, data/routes.js, data/journal.js.
Jangan edit index.html langsung — jalankan build.py lagi.
Shuttle di landing berstatus SEGERA HADIR (belum beroperasi): ubah teksnya di
body.dc.html dan build.py (blok #__pr) saat shuttle mulai jalan.

