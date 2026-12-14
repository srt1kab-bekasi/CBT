# Standar Tampilan CERDAS (WAJIB untuk setiap fitur / tab baru)

Setiap fitur, tab, atau sub tab BARU harus memakai pengaturan tampilan yang berlaku saat ini. Jangan membuat gaya baru bila sudah ada komponennya.

## 1. Animasi loading awal = skeleton
- Wadah tab diberi id unik dan teks awal `Memuat...`, lalu daftarkan di `SKM` (contoh `SKM.xyz=['table']`; varian: `list, rekap, asesmen, table, report, form, cards, dash, text, inline`).
- Skeleton dibuat dengan `skHtml(varian, opsi, label)` / elemen `<sk-i>`; JANGAN memakai spinner atau teks "Memuat" polos.
- Tambah varian baru lewat `SKV.nama=function(){...}` memakai `skBox/skL/skPanel/skStats/skTbl`.

## 2. Satu animasi saja
- Saat ada penanda proses (skeleton, progress, loader) animasi hiasan lain tidak boleh berjalan bersamaan. Daftarkan penanda baru pada `cdOwn()` (contoh `.xld,.xldt,.rkpw,.rmrun,.lpldb,.rpuc.ld`).
- Animasi masuk (fade/slide) hanya sekali setelah data tampil; hormati `prefers-reduced-motion`.

## 3. Tabel
- Header pastel `#f8f1f3`, huruf kapital kecil warna marun, garis bawah 2px aksen, sudut membulat, zebra + hover lewat `background-image`. Tidak ada warna gradasi per kolom.
- Kelas yang sudah tercakup: `.sc>table, .rat, .nrt, .xktb, .jqt, .hkt, .dtb, .bktb, .rptb, .rpspt, .arst, .lpt2, .gxt, #utb`, tabel dalam modal `.brdt/.sgdt`, dan pratinjau dokumen `table.tnt / td.tnh`. Tabel baru: pakai salah satu kelas itu atau tambahkan kelasnya ke daftar skin (patch p62/p63c). Tabel di dalam halaman dokumen berpaginasi (`[data-pb],[data-pj],[data-fx]`) TIDAK diberi skin.

## 4. Daftar, tirai, tombol
- Daftar/tirai: struktur jurnal `trai()` -> `.lpc.tr.trN.jl.jlt.jltN > .jlh/.jlb`. Kartu lama `.lpc` + `h3.lph` otomatis dinormalkan (p63c).
- Tombol ekspor: `.jxe`; aksi baris: Ubah = `.jxa-e` (pil biru langit), Hapus = `.jxa-d` (pil mawar) dengan bayangan saat hover. Dekorator `xbDec` (p62a) dan p63e memasangnya otomatis pada tombol Edit/Hapus.
- Menu samping memakai animasi bertahap yang sama (p63a `#sbcss`).

## 5. Ringkasan data = kartu lembut
- Pakai `sxCard({ac,ic,n,l,sub,w,click})` (kartu rekap lembut seperti Database Siswa & SDM): variabel `--ac`/`--sc`, gradasi tint 11%, border 22%, radius 18px, ikon pastel, angka besar berwarna. Angka dihitung naik (`dbdCount`).

## 6. Grafik & dashboard
- Hanya SVG murni (tanpa internet): `dbdBar, dbdHBar, dbdDonut, dbdRadar, dbdLine, dbdRing`, pembungkus `dbdPanel(judul, ikon, isi, {sub, w2, i})`, kosong = `dbdEm()`. Palet `DBD.pal`. Pada layar <900px jangan memakai viewBox lebar (`dbdWide()`).
- Data dashboard dihitung di server (`dashData`, `dashSaya`, `siswaDash`), dibatasi hak akses; jangan kirim data pribadi guru lain.

## 7. Desain header
- Daftar `HDS` (21 desain). Desain baru: tambah ke `HDS` + CSS `html[data-hd=nama] header{...}` + pratinjau `.hdv-nama`. Warna mengikuti tema (`--m, --m2, --md, --mr`). Jangan memakai `backdrop-filter` (dimatikan demi kecepatan); gunakan warna kaca ringan.

## 8. Lainnya
- Awalan CSS unik per fitur; jangan memakai kelas `lg`. Fungsi server baru yang hanya membaca masuk `RDONLY`. Nama tab/sub tab dapat diganti Super Admin (Atur Tab) -> gunakan `navGroups()`/`ptitle()` agar nama ikut berubah.
- Kunci API pribadi: disimpan di server, tidak pernah dikirim ke browser (hanya 4 karakter terakhir).

## Tambahan 2026-12-14
- **Liquid Pill (p65c)**: setiap bar tab / sub-tab baru (kelas `.gtabs`, `.gsub`, `.nrtabs`, `.nrseg`, `.sbs`, `.akn`, `.nrsw2`) otomatis memakai indikator pill yang meluncur dengan efek cairan. Untuk bar tab baru cukup beri kelas `on` pada item aktif dan daftarkan pasangan wadah/item di array `CF` pada patch p65c. Jangan menambah animasi lain pada tab aktif (aturan "satu animasi saja"). Menghormati `prefers-reduced-motion`.
- **Identitas Diri / Profil Siswa (p65b)**: kartu hero berlatar tema, avatar bercincin, indikator kelengkapan, kartu seksi putih dengan header ikon, bar simpan sticky. Id field lama (`pn,pk,pnp,pj,pst,pe,pp,pf,pfi`) wajib dipertahankan.
- **Buku Nilai Mapel (p65a)**: tombol "Buat Buku Nilai" membuat buku untuk SELURUH mapel satu kelas sekaligus (`nrSaveBatch`), mapel yang sudah ada dilewati, dan editor memiliki pil pengalih antar mapel dengan progres pengisian.
- **Dashboard**: selalu 10 kartu ringkas (5x2 pada layar lebar, 2x5 pada layar sempit).

## Desain Header v2 (2026-12-14, p66a/p66b)
- Tersedia 10 desain: Aurora, Neumorphism, Glassmorphism, Minimalis + 6 baru (Dermaga `dock`, Rel Samping `rail`, Lambang Tengah `crest`, Pulau Melayang `isle`, Studio Miring `split`, Panel HUD `hud`). Desain lama lain dihapus; tema tersimpan yang memakainya otomatis kembali ke "Bawaan".
- Semua desain berbasis variabel CSS `--hx-*` (warna `c1/c2/c3/fg/ft/...`, ukuran `fs/lg/r/bw/...`) dan atribut `data-hgm/htx/hbe/hax/hbs/hlg`. Penyesuaian pengguna disimpan di `TS.hx` dan dipasang sebagai style inline di `<html>` sehingga mengalahkan nilai bawaan template.
- Desain header BARU wajib: (1) ditulis dengan variabel `--hx-*`, (2) didaftarkan di `HDS` dan `HXD` (nilai bawaan atribut), (3) punya mini-pratinjau `.hxm-<kunci>`, (4) tidak mengubah header halaman ujian (`data-sc=exam|sintro|fin`), (5) tanpa `backdrop-filter`, (6) menghormati `prefers-reduced-motion`.
- Lapisan `header:before` = tekstur, `header:after` = animasi latar (kilau/denyut/pindai); dekorasi template memakai lapisan `background` (`--hx-deco`), bukan pseudo-element.

## Pembaruan 14 Des 2026 — Header & Buku Nilai
- **Header**: kompak (tombol 12,5px, logo 40px) agar muat satu baris di layar 100%; `overflow:visible` (efek hover tidak terpotong), lapisan tekstur/animasi dipotong mengikuti lengkung; Aurora menggantung dengan margin samping agar ujung bawah melengkung terlihat; Neumorphism memakai permukaan senada halaman, tombol/logo/avatar timbul, judul cekung; di HP logo+nama di baris 1, tombol ikon di baris 2.
- **Tabel Buku Nilai**: warna solid lembut (tanpa gradien); tiap kolom jenis nilai diberi nuansa pastel sesuai jenisnya (`--cc`), kolom rata-rata/rekap bernuansa netral/pastel. Jangan memakai warna jenuh untuk badge kolom.
- **Daftar Buku Nilai Mapel**: dikelompokkan per rombel (`details.nrg`), baris mapel rapi (`.nrr`) dengan ikon berwarna `mpc()`, kelengkapan, status, aksi; ada pencarian, filter jenjang, Buka/Tutup semua.

## Pembaruan 14 Des 2026 (sore) — Raport, Header, API Key
- **Export Rekap Semester (p67a)**: tombol JPG, PDF, Word, Excel, Cetak. JPG/PDF/Word/Cetak = A4 *landscape* + Kop Surat + judul + info + tabel pastel + tanda tangan (paginasi `nrChunksX`). Excel = ExcelJS bergaya, TANPA kop dan TANPA judul tambahan (fallback .xls HTML bila CDN tak terjangkau). Tabel/dokumen baru yang diekspor harus mengikuti pola yang sama.
- **Katalog Mapel SMA (p67b)**: mapel dipilih dari `<select class=nrxsel>` (bukan ketik bebas) menurut kelas/peminatan: Kelas X (IPA-Biologi/Fisika/Kimia, IPS-Sosiologi/Geografi/Ekonomi, Prakarya, Mulok Bhs Sunda), XI/XII-IPS (Sosiologi, Ekonomi, Geografi, Antropologi), XI/XII-IPA (Biologi, Fisika, Kimia, Prakarya) + kelompok "Mata pelajaran SMA lainnya". Hindari input teks bebas untuk nama mapel (rawan typo).
- **Raport Siswa (p67c)**: tanpa kolom KKM (keterangan KKM 1 baris di bawah tabel Intrakurikuler), kolom Deskripsi predikat (A Sangat Baik, B Baik, C Cukup, D Kurang + kalimat pelengkap), seksi Kokurikuler & Ekstrakurikuler selalu tampil ("-" bila kosong). Kepala Sekolah dari Data Guru berjabatan "Kepala Sekolah", Wali Kelas dari Data SDM (`GuruDetail.wali`); "-" bila belum diatur (`nrPejabat_`).
- **Daftar Buku Raport Rombel (p67d)**: memakai pola daftar Buku Nilai (kartu ringkas, pencarian, filter jenjang, `details.nrg` per jenjang, baris `.nrr`).
- **Header — kontras & font (p66a/p66b)**: penjaga kontras otomatis `hxGuard` (WCAG ≥4,5 teks, ≥3,4 judul besar) menyesuaikan warna teks/tombol terhadap latar bila pengguna belum menentukan sendiri; Bawaan di tema terang memakai teks gelap (`data-hona`). Pengaturan font (jenis, ukuran, ketebalan, gaya huruf, warna judul/nama/tombol) SELALU tampil di Desain Header, termasuk untuk Bawaan (`data-hf`).
- **API Key AI pribadi (p64a, Code.gs)**: hingga 30 key per SDM (`MYK_MAX_`), disimpan terpecah 10 key per properti (`RPKL|nik`, `RPKL2|…`, `RPKL3|…`) agar tidak melewati batas properti Apps Script. Urutan pakai = urutan daftar; otomatis pindah saat limit/habis (rantai hingga 36 jalur). Tampilan dikelompokkan per penyedia (atau "Urutan pakai"), tiap key menampilkan token terpakai hari ini (masuk/keluar), perkiraan sisa (jatah bawaan penyedia `RP_KQ_` atau diisi sendiri: per hari / total saldo) — selalu berlabel "perkiraan". Popup "Pilih Model" memisahkan Gratis / Berbayar, memuat rekomendasi tetap `RP_REC_` + daftar langsung dari akun (`myAiKeyModels`). Pemakaian dicatat di `RPKU|nik` oleh `rpMyUseAdd_`.

## Pembaruan 14 Des 2026 (malam) — Tab Sekolah, Header v3, Humas
- **Jangan menamai fungsi pembantu `skBox`/`skBx`-sejenis sembarangan.** Pembantu skeleton `skBox(h,w)` (p62b/p64d) pernah menimpa `skBox()` milik Tab Sekolah (deklarasi fungsi terakhir menang) sehingga Identitas Sekolah, Kop, dan Identitas Sistem (TURN/GitHub) hilang. Pembantu skeleton sekarang bernama `skBx`. Sebelum menambah fungsi global baru: `grep -n "function nama("` agar tidak menimpa fungsi lama. Tes: `ui68_sk.js`.
- **Header**: desain Aurora & Neumorphism dihapus (pengaturan lama otomatis dipindah: aurora→Prisma, neu→Porselen). Prisma = gradien mengalir (`@property --hx-x1..y3` + `@keyframes hxflw`, dimatikan oleh `data-hfl="0"` dan `prefers-reduced-motion`); Porselen = permukaan gading dengan aksen tema. Pelindung kontras `hxGuard` menjaga teks tetap terbaca.
- **Panel font header** tampil untuk SEMUA desain termasuk Bawaan, tiga kelompok: Font Judul, Font Nama Pengguna & Teks Kecil, Font Tombol (jenis, ukuran, tebal, miring, warna) + tombol "Warna otomatis (kontras)", "Semua teks putih/gelap", "Kembalikan font".
- **Humas** (grup tab `hm`): sub tab `hm` Buku Tamu (tanggal & jam dapat diubah, nama, instansi, jabatan, WA, keperluan, TTD digital di kanvas — disimpan sebagai PNG ≤40 KB di sheet terpisah `Buku Tamu TTD` agar daftar ringan, hanya diambil saat "Lihat TTD") dan `hma` Rencana Acara (to-do: nama acara, instansi, PIC, WA, tanggal, jam mulai/selesai, lokasi, 2 berkas Drive maks. 10 MB, tautan, catatan, tandai selesai).
- **Titik notifikasi**: `hmApplyDots()` memasang `u.hmdot` pada tab grup, sub tab, dan menu samping bila ada acara yang belum selesai dalam H-N (bawaan N=7, pilihan H-1…H-30 tersimpan di `localStorage cerdas_hmd`); merah bila ≤1 hari, kuning selain itu, angka = jumlah acara. Baris acara memakai `i.hmrd`. Data dari `hmBadge` (server, dimuat saat login & tiap 5 menit) dan dihitung ulang lokal setelah simpan/selesai/hapus. `MutationObserver` pada `#app` menjaga titik tetap ada setelah navigasi dirender ulang.
- Hak akses: `hm`, `hma` (lihat/tambah/ubah/hapus). Jabatan mengandung "Humas" otomatis penuh; Kepala Sekolah otomatis hanya lihat; jabatan lain diatur di Hak Akses Jabatan.

## Pembaruan 14 Des 2026 (larut malam) — Header v4, Buku Tamu, Kasus
- **Header v4 (p66a/p66b)**: desain **Bawaan, Aurora, Neumorphism TETAP** (jangan dihapus lagi). Desain lain diganti 7 desain baru: Senja `senja`, Origami `origami`, Batik Nusantara `batik`, Neon `neon`, Ombak `ombak`, Lencana `lencana`, Pita `pita` (total 10). Pengaturan tersimpan dari desain lama dipindah otomatis lewat `MIG` (prisma/glass→aurora, porselen/mini→neu, dock/split→pita, rail/isle→lencana, crest→batik, hud→neon). Setiap desain baru wajib lolos `ct_hd.js` (kontras 6 warna tema × 10 desain, desktop & 390px).
- **Warna font tiap tombol header**: bagian pertama panel pengaturan header ("Warna Font Tiap Tombol Header") untuk Sekolah, Segarkan, Atur Tab, Identitas Diri, Keluar. Tombol header diberi `data-hb=sk|sg|at|id|kl` oleh MutationObserver; kunci pengaturan `bsk,bsg,bat,bid,bkl` → variabel `--hx-bk-<k>` + atribut `data-hbk` (daftar `HBK`). Berlaku untuk SEMUA desain termasuk Bawaan; ada "Samakan semua" & "Kembalikan".
- **Daftar Buku Tamu (p69b)**: memakai pola Buku Nilai Mapel — kartu ringkas `.nrk`, pencarian + chip periode, `details.nrg` per tanggal (4 grup pertama terbuka), baris lembut `.nrr.hmr`. Tombol Ubah/Hapus otomatis diberi kelas `.jxa-e/.jxa-d` — uji harus memilih lewat posisi.
- **Titik notifikasi Penanganan Kasus (p69c, Code.gs `bkBadge`)**: kasus yang belum "Selesai" dan jalur penanganannya (`d.anl.putusan`, Tahap 3) belum terisi diberi `u.hmdot` pada tab grup/sub tab `bk`/`bkk`, titik `i.hmrd.bkdt` + lencana "Jalur penanganan belum ditetapkan" pada baris kasus, dan banner `.bkneed` di beranda & daftar kasus. Merah bila ada kasus Berat/Darurat/tanda bahaya, selain itu kuning. `bkBadge` masuk `RDONLY`, dimuat saat login (tanpa menunggu tab dibuka) dan tiap 5 menit.
- **Ekspor Penanganan Kasus bersambung (p69d)**: spesifikasi ekspor dengan `P.flow=1` (berkas kasus, laporan BK, rujukan per kasus, daftar rujukan) tidak lagi "satu bagian = satu lembar". `xfDoc` mengukur tinggi tiap bagian lalu menyusun berurutan: kop hanya di halaman 1, halaman berikutnya memakai header ringkas, bagian baru mengisi sisa ruang halaman dan pindah halaman hanya bila judul + judul kolom + baris pertama tidak muat; tabel yang terpotong dilanjutkan dengan label "(lanjutan)" dan judul kolom diulang; tanda tangan tidak sendirian (baris terakhir ikut pindah); footer "Halaman n dari N". Word = satu aliran tanpa paksa halaman baru. Excel (`xdExcel` bila `P.flow`) = SATU lembar dengan bagian ditumpuk pada grid 48/60 kolom (merge sesuai lebar kolom), bukan satu lembar per bagian. Blok `hero:1` tidak diberi judul bagian. Pola desain bagian: lingkaran nomor + judul berwarna aksen, kolom kunci bernuansa aksen, zebra lembut, tanpa gradien.
- **Rujukan Pihak Ketiga (p69d)**: kartu hero instansi (status & izin sebagai pil), 3 kartu ringkas, lalu bagian 1–5 berwarna berbeda (Identitas Siswa, Instansi, Alasan/Layanan/Persetujuan, Catatan Perkembangan dengan sel status berwarna, Hasil/Rekomendasi + tanda tangan). Rekap daftar menambah bar "Distribusi Status Rujukan".
- Uji baru: `ui69_bk` (warna tombol header), `ui69_kd` (titik notifikasi kasus), `ui69_ex` (ekspor bersambung PDF/JPG/Word/Excel/Cetak; Excel diuji dengan ExcelJS tiruan karena pustaka tidak dapat diunduh offline).
