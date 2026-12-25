=== Velocity Addons ===
Contributors: velocitydeveloper
Donate link: https://velocitydeveloper.com
Tags: settings, security, seo, optimization, setup
Requires at least: 5.2
Requires PHP: 7.0
Tested up to: 6.2
Stable tag: 2.4.9
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Toolkit pengaturan, keamanan, SEO, optimasi, maintenance, serta 1 Click Setup untuk mempercepat konfigurasi WordPress.
== Description ==

Plugin "Velocity Addons" adalah sebuah plugin yang menyediakan berbagai fitur tambahan untuk mengatur dan meningkatkan pengalaman admin WordPress Anda. Plugin ini memberikan kontrol yang lebih besar atas beberapa aspek penting dalam pengelolaan situs WordPress Anda. Fitur-fitur yang disediakan oleh plugin ini antara lain:

== Installation ==

This section describes how to install the plugin and get it working.
1. Upload `velocity-addons.php` to the `/wp-content/plugins/` directory
2. Activate the plugin through the 'Plugins' menu in WordPress
3. Place `<?php do_action('plugin_name_hook'); ?>` in your templates

== Changelog ==

=2.4.9=
- Captcha Gambar: pilihan Jenis Karakter (huruf & angka / hanya angka).

=2.4.8=
- Keamanan: captcha [velocity_captcha] di form Contact Form 7 kini diperiksa saat form dikirim (sebelumnya hanya tampil, bot spam tetap lolos). Captcha kosong/salah = kiriman ditolak dengan pesan alasannya. Tema FSE Velocity yang sudah memeriksa sendiri tidak diperiksa dua kali.

=2.4.7=
- wp-admin: sakelar "Floating Bantuan Support" di halaman General langsung menampilkan/menyembunyikan tombol tanpa muat ulang halaman.

=2.4.6=
- wp-admin: tombol melayang "Bantuan Support" bisa dimatikan lewat sakelar "Floating Bantuan Support" di Velocity Addons > General (bawaan aktif).

=2.4.5=
- wp-admin: tombol "Bantuan Support" tidak lagi memunculkan tooltip hitam saat disentuh mouse; garis fokus hanya tampil saat navigasi keyboard (tidak tertinggal sesudah diklik).

=2.4.4=
- wp-admin: tampilan tombol "Bantuan Support" diperbarui: gradasi hijau tua, ikon WA dalam lingkaran putih berdenyut halus, teks dua baris ("Ada kendala?" + "Bantuan Support"), animasi muncul. Di HP satu baris. Animasi mati bila pengguna memilih kurangi gerakan.

=2.4.3=
- wp-admin: tombol WA melayang "Bantuan Support" di kanan bawah, khusus administrator. Tidak tampil di tampilan depan dan editor blok.
- Admin bar: teks item disingkat jadi "Bantuan Support"; nomor WA 0877-4229-5809 di tooltip.

=2.4.2=
- Admin bar: item "Bantuan Support" (WhatsApp 0877-4229-5809) di kanan atas (kiri "Howdy") khusus administrator, di wp-admin dan tampilan depan. Klik membuka WhatsApp Tim Support dengan pesan berisi domain web. Di HP tampil ikon WA saja.

=2.4.1=
- Statistik: pembersihan sesi "pengunjung online" kini ikut cron harian (vd_daily_aggregation); jadwal 10 menit vd_cleanup_online_sessions dihapus otomatis. Sebelumnya jadwal itu memicu wp-cron 6x per jam di setiap situs. Hitungan pengunjung online tidak berubah.
- Statistik: cron harian dijadwalkan ulang otomatis bila hilang.

=2.4.0=
- Login wp-admin satu klik dari CRM Velocity (tombol Login WP): token bertanda tangan Ed25519 berumur 60 detik, sekali pakai, hanya untuk domain situs ini. Kunci rahasia hanya di CRM; plugin menyimpan kunci publik. 20 login terakhir dicatat di opsi velocity_crm_sso_log. Matikan dengan define('VELOCITY_CRM_SSO_DISABLED', true) di wp-config.php.
- Login CRM hanya lewat https; masuk sebagai administrator ber-email @velocitydeveloper bila ada; tidak tersedia di multisite; tidak memicu hook wp_login (agar 2FA tidak memotong), jejak di hook velocity_crm_sso_login.
- Syarat minimum: WordPress 5.2, PHP 7.0.

=2.3.3=
- Dashboard: Waktu Server di widget Info Web kini sesuai zona waktu situs (sebelumnya offset zona waktu terpasang dua kali, mis. +7 jam di situs WIB).
- Statistik: tanggal/jam kunjungan, statistik hari ini, bulan berjalan, rekap bulanan, dan hit unik harian kini memakai tanggal lokal yang benar (sebelumnya terkena offset ganda yang sama).

=2.3.2=
- Statistik: tambahkan tabel Rekap Per Bulan (pengunjung unik + pageview sejak statistik dicatat, beserta total).
- Statistik: tambahkan tabel Lokasi Pengunjung Indonesia (kota/kabupaten + provinsi, 90 hari) dari data IP DB-IP Lite di folder data/.
- Auto Resize: kolom Quality kini dipakai juga saat Output format diubah (sebelumnya kembali ke kualitas bawaan WordPress).
- Captcha: hapus filter http_request_timeout 60 detik yang berlaku untuk semua request HTTP situs (membuat halaman tertahan sampai 60 detik bila ada request keluar yang lambat).

=2.3.1=
- Tambahkan IP Whitelist pada Maintenance Mode: pengunjung dari IP (atau rentang CIDR) yang terdaftar tetap melihat situs, tanpa cache halaman.

=2.2.3=
- Tambahkan pilihan logo kustom pada halaman maintenance.
- Tambahkan opsi untuk menampilkan atau menyembunyikan logo maintenance.
- Tampilkan logo kustom di tengah dengan ukuran asli tanpa margin atau padding horizontal.

=2.2.2=
- Perbaiki User-Agent pada request get-auto-license agar tidak terkena HTTP 429.

=2.2.0=
- Tambahkan general : Remove Category from Archive Title
- Tambahkan halaman 1 Click Setup dengan checklist Remove Category from Archive Title

=2.1.9=
- Tambahkan halaman 1 Click Setup dengan checklist pengaturan permalink, zona waktu, format tanggal, dan Media Settings.
- Tambahkan setup profil admin saat ini, Basic Page berbahasa Indonesia, homepage statis, Menu Utama pada lokasi `primary`, serta Privacy Policy Page.
- Tambahkan generator metadata SEO homepage berbasis lisensi; task non-AI tetap dapat dijalankan tanpa License Key.
- Gunakan Site Logo sebagai sumber utama `share_image` SEO dengan favicon sebagai fallback.
- Hindari duplikasi halaman dan item menu yang sudah tersedia serta tampilkan hasil setiap task pada log setup.

=2.1.8=
- Perbaiki duplikasi menu WhatsApp yang muncul 2 kali di admin Velocity Addons.

=2.1.7=
- VD Gallery: perbaiki caption di bawah gambar yang terpotong dengan spacing, line-height, dan wrapping teks yang konsisten.
- VD Gallery: tambahkan cache-busting stylesheet agar perubahan tampilan langsung dimuat oleh browser.

=2.1.3=
- Perbaiki tombol salin shortcode (`copyToClipboard`) pada halaman Shortcode di navigasi admin terpadu.
- Pastikan script aksi dimuat dengan konteks halaman yang benar pada halaman Statistik, Shortcode, dan Optimize Database.

=2.1.2=
- Perbaiki upload Gambar Share pada pengaturan SEO yang gagal membuka WordPress Media Library karena error `wp.media.frames`.
- Pastikan Media Library dimuat pada halaman SEO di navigasi admin terpadu.
- Perbaiki tombol Delete Gambar Share agar tidak membuka kembali pemilih media.
- Tambahkan cache-busting pada JavaScript admin agar perbaikan langsung dimuat setelah plugin diperbarui.

=2.0.3=
- VD Gallery: tambah Global Option untuk Galeri Option dan Slideshow Option pada submenu CPT.
- VD Gallery: refactor field option gallery/slideshow agar dikelola dari definisi array bersama untuk metabox, global option, dan shortcode.
- VD Gallery: tambah pengaturan aspect ratio, caption slideshow fleksibel, perbaikan pagination, dan perapian tampilan admin.

=2.0.0=
- Migrasi halaman pengaturan admin ke arsitektur Alpine + REST API agar penyimpanan dan interaksi berjalan tanpa reload penuh.
- Pengaturan keamanan: opsi "Disable REST API / JSON" dihapus untuk menghindari konflik dengan endpoint REST internal plugin.
- Refactor endpoint admin: endpoint aksi dipisah agar lebih modular dan mudah maintenance (settings, statistik, optimize DB).
- Halaman Statistik Pengunjung dan Optimize Database kini mendukung aksi tanpa reload (reset/run via REST).
- Halaman Duitku: tab "Pengaturan / Riwayat Invoice / Riwayat Callback" kini client-side (Alpine) tanpa reload.
- Halaman Captcha: provider switch kini realtime (google/image) untuk menampilkan field terkait tanpa refresh.
- Auto Resize Image: tambah opsi kualitas gambar (quality) dan format output (original/jpeg/webp/avif) dengan fallback otomatis jika format tidak didukung server.
- Fix Floating WhatsApp: nomor kontak kini bisa dikosongkan; sinkronisasi `nomor_whatsapp_contacts` dan opsi legacy `nomor_whatsapp` diperbaiki agar nilai lama tidak muncul lagi setelah simpan/refresh.
- Breaking changes:
- Opsi legacy "Disable REST API / JSON" tidak lagi tersedia.
- Alur settings admin kini mengandalkan stack REST + JS modern untuk pengalaman tanpa reload.

=1.8.3=
- SEO: og:image untuk halaman home/front dan archive pakai share image; jika kosong fallback ke gambar dari konten/featured image.

=1.8.2=
- Default fitur Optimize Database kini nonaktif sampai diaktifkan manual.
- Perbaikan kecil lainnya.

=1.8.1=
- Perbaikan fatal error statistik saat tabel belum tersedia (guard table_exists).

=1.8.0=
- Floating WhatsApp: dukung multi-kontak dengan opsi baru `nomor_whatsapp_contacts`, sinkronisasi nomor legacy, dan toggle UI baru (ikon X).
- Perapian UI/UX tombol floating (tidak bertabrakan dengan scroll-to-top, dropdown lebih rapi).
- Perubahan kecil lain untuk menjaga kompatibilitas dan kestabilan.

=1.7.14=
- Link sitemap ke sitemap.xml
- Captcha gambar
- Clean UI dashboard

=1.6.8=
- Perbaiki hitungan total (all time) agar tidak double count bulan berjalan: data bulan aktif hanya diambil dari daily stats, bulan lampau dari monthly stats.

=1.6.7=
- Tambah fitur Optimize Database: hapus revisions, auto-draft, trash, orphan meta/term, komentar spam/trash/pending lama, transients kedaluwarsa, cache oEmbed. Tampilkan jumlah dan estimasi ukuran per item.
- Opsi eksekusi: Hapus Terpilih atau Hapus Semua, dengan notifikasi hasil.

=1.6.6=
- Jalankan ulang routine aktivasi/statistik otomatis setelah update plugin tanpa perlu re-aktivasi manual.
- Simpan versi skema `velocity_addons_db_version` agar setup dijalankan sekali per rilis dan konsisten antar site.

=1.6.4=
- Import statistik legacy otomatis (additive) dengan baseline total kunjungan/pengunjung agar konsisten antar versi.
- Tambah tombol Reset Statistik pada halaman admin untuk mengosongkan semua data statistik & meta hit secara aman.
- Perapian UI statistik + perbaikan minor dokumentasi dan logika statistik.

=1.6.3=
- Update dokumentasi statistik: tambah keterangan dan contoh penggunaan parameter pengunjung online (with_online, label_online) di halaman admin dan dashboard.
- Peningkatan UI dokumentasi shortcode statistik.
- Minor copy update pada pengaturan Statistik.

=1.6.2=
- Penambahan fitur snippet
- Penambahan statistik pengunjung 
- Penambahan background image pada maintenance mode
- Perbaikan bug

=1.3.1=
- Fix bug Setting SEO Single title

=1.3.1=
- Tambah Fitur Autoupdate Versi Beta

=1.3.0=
- Tambah Fitur SEO di post/page
- Tambah shortcode post/page
- Hide badge count update

=1.2.15=
- Hapus Statistik

=1.2.14=
- Perbaikan Bug Recaptcha

=1.2.13=
- Perbaikan Floating Whatsapp

=1.2.12=
- Perbaikan Floating Whatsapp & Scroll Top

= 1.2.11 =
- Perbaikan bug list sub menu jika fitur non-aktif
- Tambah fitur scroll top & perbaikan Floating Whatsapp


= 1.2.0 =
- Perbaikan bug di versi sebelumnya
- Tambah Fitur License
- Tambah Fitur Floating Whatsapp 
- Perapian dan Pengelompokan Menu
- Tambah Dashboard Rangkuman Statistik, QC Check, dan Jumlah Page, Post, Media yang sudah diupload.

= 1.1.51 =
- Tambah fitur import artikel dari API Velocity
- Tambah fitur lisence (tahap pembuatan)
- Tambah fitur QC Checker saat Maintenance Mode

= 1.1.5 =
- Perbaikan bug recaptcha 'lost_password' & tampilan shortcode

= 1.1.4 =
- Perbaikan bug dan perapian tampilan

= 1.0.5 =
- Perbaikan bug block wp-admin

= 1.0.4 =
- Perbaikan bug Permalink
- Exclude halaman myaccount dari maintenance mode

= 1.0.3 =
add Classic Widget : Kembalikan pengelolaan widget ke tampilan klasik
Add Standar Editor TinyMCE
Add Remove Slug Category

= 1.0.2 =
Auto Update Plugin

= 1.0.1 =
Add Fully Disable Comment: Menonaktifkan fitur komentar di situs WordPress.
Add Hide Admin Notice: Menyembunyikan notifikasi admin di dashboard WordPress.
Add Limit Login Attempts: Membatasi jumlah percobaan login yang diperbolehkan.
Add Maintenance Mode: Menampilkan mode perawatan saat melakukan perbaikan atau pembaruan.
Add Disable XML-RPC: Memblokir akses XML-RPC pada situs WordPress.
Add Disable Rest API: Mematikan akses Rest API pada situs WordPress.
Add Disable Gutenberg: Mematikan editor Gutenberg dan menggunakan Classic Editor.
Add Whitelist Country: Membatasi akses ke halaman admin WordPress berdasarkan negara yang terdaftar.
Add Block WP Login: Memblokir akses ke halaman wp-login.php berdasarkan negara yang terdaftar.

= 1.0.0 =
Framework Kosong

