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

## Pembaruan 15 Des 2026 — Skala 75%, Pengaturan Raport, Catatan Wali Kelas, Soal Sumatif, CBT (p70a–p70e)
- **Skala tampilan desktop 75% (p70a)**: CSS `zoom` pada `<html>`, bawaan 0,75 untuk layar nyata ≥1100 px non-seluler; tersimpan per peramban di `localStorage 'cerdas_zm'`, dapat diubah di menu samping ("Ukuran tampilan 75/90/100%", `zmSet`). Aturan yang WAJIB diikuti kode baru:
  - **Jangan memakai satuan `vh`/`vw` langsung di CSS.** Tulis `calc(N*var(--vh))` / `calc(N*var(--vw))` (variabel diisi `1vh/zoom`). Seluruh `vh/vw` lama sudah dikonversi.
  - Ukuran kanvas/ekspor: `html2canvas` dibungkus agar `zoom` dinonaktifkan pada klon; `prnIso` melepas zoom saat menyusun dokumen cetak; `@media print{html{zoom:1!important}}`. Ada shim yang membagi `getBoundingClientRect`, `clientX/Y`, `innerWidth/Height` dengan faktor zoom — jangan mengalikan ulang hasilnya.
  - Lebar `.wrap`/`.pf` memakai `calc(1000px/var(--zf,1))`.
- **Nama pengguna menu samping** (`.sbh small`) selalu terang (putih) di atas latar gelap.
- **Tabel Nilai (Bulanan, UTS & UAS, Rekap Semester) — gulir 20 siswa (p70b)**: `nrScr()` memberi tiap `.nrsc` tinggi maksimum = baris header + 20 baris data (kecuali `.nrfoot`), header lengket. Tombol ekspor `.nrtool` (JPG, PDF, Word, Excel, Cetak) berada satu baris sejajar (`flex-wrap`, petunjuk `.nrhint` selebar penuh).
- **Warna Bahasa Indonesia/Inggris pada Rekap Kelas**: pewarnaan kolom UTS/UAS (`nth-child`) dikecualikan dari tabel `.nrkt` (`:not(.nrkt)`), jadi dua kolom mapel pertama berwarna sama dengan mapel lain. Warna mapel per kolom memang berasal dari `mpc(nama)`.
- **Pengaturan Raport Siswa (p70c)** — semua nama berawalan `rvs*` (JANGAN `rps*`: bentrok dengan kelas CSS `.rpsw/.rpsc/...` yang sudah ada; selalu `grep` nama kelas/fungsi sebelum membuat yang baru). Disimpan di `NRP.D.d.st` (selalu tertulis eksplisit `a,b,g,r`), disaring server oleh `rpClean_` (Code.gs: `out.st`, `out.cw`):
  - Palet siap pakai + tema aplikasi; 9 bagian (header, identitas, tabel intrakurikuler, ekstrakurikuler, kokurikuler, rekap, catatan, tanda tangan, latar) masing-masing 2 warna + sakelar gradien + arah (→ ↘ ↓); warna tinta otomatis kontras.
  - Sakelar animasi "Tampilkan peringkat" dan "Tampilkan Catatan Wali Kelas"; kertas A4/F4 (F4: jsPDF [215,330], `@page size:215mm 330mm`, Word 609,4×935,4 pt, `NRPH=1102`); pratinjau langsung sticky.
  - **Garis di belakang teks** pada header/tanda tangan berasal dari CSS global `th,td{border:1px solid …;padding:6px}`; blok raport memakai class `.nrpb` dengan reset `border:0;padding:0` dan `text-align` inline (atribut `align=` kalah oleh `td{text-align:left}`).
  - Baris rekap raport = satu baris 4 (atau 3 tanpa peringkat) chip putih bergaris bawah berwarna.
- **Catatan Wali Kelas (p70d)**: segmen ketiga di Nilai Intrakurikuler (`NR.sec='cw'`, `nrSec('cw')`). Daftar rombel dari `getRaportList` (butuh Buku Raport Rombel; Code.gs menambah `nc` = jumlah siswa terisi). Editor: kartu per siswa, dua kotak "Dipertahankan" (hijau) dan "Perlu diperbaiki" (kuning), batas **22 kata / 150 karakter** (`cwClip`), frasa cepat, pencarian, filter Belum/Sudah diisi, simpan otomatis lewat `nrpDirty/nrpSaveNow`. Data di `D.d.cw[xkKey(siswa)]={p,i}`; tampil di raport setelah baris rekap tanpa menambah halaman (`nrpXkUnits` +3,7 unit).
- **Soal Sumatif (p70e)**: mengikuti pola LKPD — tombol pilih tampilan `RL.sov`: **Butir Soal / Pratinjau / Dokumen Soal untuk Export** tepat di bawah kotak "Buat soal dengan AI"; pemilih dokumen `.rldc` (Kisi-kisi, Naskah Soal, Kunci & Pedoman Skor) dipakai di Pratinjau dan Dokumen Soal. Ekspor soal (`rplSoalSpec`) **tidak memuat tanda tangan** (Kepala Sekolah/Guru Mapel) — blok `sign` dibuang.
- **Daftar Asesmen CBT (p70e)**: tombol Download Soal / Print Soal / Lembar Siswa / Print Lembar dipindah ke panel `.cbx` "Dokumen Soal" di tiap kartu: dua baris (Soal + Kunci Jawaban, Lembar Siswa) masing-masing JPG, PDF, Word, Excel, Print berwarna, plus pilihan **Tampilan Klasik/Elegan** yang memakai pengaturan yang sama dengan Rencana Pembelajaran (`localStorage 'rp_tata'`, bawaan Elegan di CBT). Ekspor lewat mesin yang sama (`cbxSpec` → `xdOut`, `P.el=1`, `XDS.force` dari `RP.cfg.tampil`), tanpa tanda tangan. Halaman "Lihat Soal" tetap memakai tombol lama (`dlSoal/printSoal`).
- Uji baru: `ui70_rp` (raport & pengaturan), `ui70_rk` (gulir 20 baris & sejajar tombol), `ui70_nr`, `ui70_cw` (Catatan Wali Kelas, 18 PASS), `ui70_ss` (Soal Sumatif & panel CBT, 22 PASS). Uji bersifat headless/stub, belum diverifikasi pada Apps Script sungguhan.

## Pembaruan 15 Des 2026 (sesi 2) — p71a / p71b

**Bug "IMGC is not defined"**: `IMGC` (cache gambar soal) dipakai `loadImg`, `loadSoalImgs`, `buildDocx` tetapi tidak pernah dideklarasikan, sehingga ekspor/pratinjau soal bergambar gagal. Sekarang `var IMGC = ...` dideklarasikan di p71a. Aturan: setiap global yang dipakai lintas patch harus dideklarasikan di tempat pertama dipakai.

**Nilai Intrakurikuler**
- Urutan sub-tab tetap: 1. Buku Nilai Mapel, 2. Catatan Wali Kelas, 3. Buku Raport (`nrSw` wrapper menata ulang tombol).
- Daftar Catatan Wali Kelas (`cwList`) memakai pola Daftar Mapel: kartu statistik `.nrk`, pencarian, chip jenjang, grup `details.nrg`, baris `.nrr` dengan bar progres + status Lengkap/Berjalan/Kosong.
- Buku Raport: rekap (Jumlah Nilai, Rata-rata, Peringkat, Tuntas KKM) dalam SATU baris chip pill; tabel Intrakurikuler memakai seksi pengaturan `bk` (warna blok baris ganjil/genap) dan setiap seksi punya warna font `f` (kosong = otomatis). Server `rpClean_` menyimpan `bk` dan `f`.
- Cetak raport: margin halaman 15 mm putih di semua sisi, isi dibingkai border 2px dengan sudut 14px (zoom .94 agar muat di A4/F4).

**Header ponsel/tablet**: pada `(pointer:coarse) and (hover:none)` atau layar <=860px, header hanya logo (pemicu menu samping) + nama sekolah. Tombol pengguna ada di menu samping.

**Asesmen CBT**
- Panel "Dokumen Soal" di Daftar Asesmen: hanya Word, PDF, Print; dua ubin (Soal + Kunci, Lembar Siswa) + pilihan Klasik/Elegan. Prefiks CSS `cbx*`.
- Formulir Buat/Edit Asesmen: toggle **Soal Manual | Soal dengan AI** (`CBA.mode`, bawaan manual) disisipkan lewat pembungkus `drawE`. Prefiks CSS/fungsi `cba*`.
- Panel AI: topik, jenis asesmen, CP/TP/ATP, jumlah PG/Jawaban Singkat/Uraian, 4/5 opsi, desain soal (std, stim, akm, bertahap, visual), tingkatan LOTS (C1-C2)/MOTS (C3)/HOTS (C4-C6) yang menandai level otomatis, level C1-C6 dengan KKO Taksonomi Bloom revisi yang dapat dipilih, 11 variasi (multi-pilih), rekomendasi gambar, mode ganti/tambah.
- Server: `cbtSoalAi` (maks 10 soal per panggilan; klien memecah 8 per panggilan dan mengirim daftar `avoid`) dan `cbtImgAi` (SVG). **Jangan** masukkan keduanya ke `RDONLY` (fungsi AI/tulis). Butuh kunci API AI yang sudah dikonfigurasi.
- Rekomendasi gambar per soal (`gm`) -> tombol "Buat gambar dengan AI" -> SVG -> PNG (canvas) -> `upl(...,'media',...)` -> URL dilekatkan di `m` soal.
- Uji: `ui71_rp`, `ui71_cb`, `ui71_hd` (ada di `runall.sh`).

## Pembaruan 15 Des 2026 (sesi 3) — p72a / p72b

**Asesmen CBT › Soal dengan AI (p72a)**
- Urutan formulir mode AI: toggle → formulir asesmen (Jenjang, Kelas, Mapel, Tahun, Semester, Nama, Rombel, Tema Tampilan Ujian) → *Jumlah & Bentuk Soal* → kartu **Penyedia AI** → bagian 1–5 → tombol Buat.
- Kartu Penyedia AI memakai ulang komponen Modul Ajar (`rpOptSheet`/`x8Sheet`, `RPO`): ringkasan (`.x8hero`: penyedia, model, sisa kuota) dan daftar pilih penyedia/model di dalam `<details>`. `rpOptUpd` dan `rpOptPanel` dibungkus agar kartu inline ikut tersegarkan. Jangan menduplikasi logika pemilihan AI; selalu pakai `RPO`.
- Bagian 1 *Materi & Capaian*: data diambil dari Rencana Pembelajaran (`getRpCp` lalu `getRpCpMapel` per fase+mapel; fase dari `rpFaseOf`). Topik/CP/TP/ATP dipilih multi-pilih; isian tetap bisa diketik manual (penambahan/penghapusan baris per item, ketikan manual tidak ditimpa). ATP otomatis dipilih sesuai kelas & semester.
- Bagian 2–4 (Desain, Tingkatan/KKO, Variasi): multi-pilih dengan **persentase** (slider, total selalu 100, bar tersinkron, perkiraan jumlah soal). Tingkatan LOTS/MOTS/HOTS adalah jumlah dari level C1–C6 dan dapat diatur langsung. Helper: `cbaRound/cbaNormMap/cbaEq/cbaSetPct/cbaTkPct/cbaCounts`.
- `cbaPlan()` menurunkan rencana per butir (desain, level, KKO, variasi) dari persentase; uraian memperoleh level tertinggi, jawaban singkat level terendah. Rencana dikirim ke server `cbtSoalAi` (`o.plan`).
- Bagian 5 Gambar: 11 gaya gambar (satu gaya merata untuk semua soal), "Buat semua gambar dengan AI", opsi otomatis sesudah soal jadi, per soal: Buat dengan AI / Salin prompt (+ prompt terlihat) / Unggah gambar / Abaikan. Pakai `rpModGap()` sebagai jeda antar-panggilan AI.
- Teks kecil pada toggle Soal Manual/AI: warna eksplisit (putih pada tombol aktif, `#6f4b55` pada tidak aktif, tanpa opacity).
- Jangan masukkan `cbtSoalAi`/`cbtImgAi` ke `RDONLY`.

**Raport (p72b)**
- Foto siswa pada baris *Nama Peserta Didik* (`rvpTd`): bingkai berbayang (potret/bulat/kotak), inisial bila belum ada foto, dimuat bertahap lewat `fotoSiswa` (cache `FC`), ekspor JPG/PDF/Print menunggu foto (`rvpReady`). Tidak ikut pada Word. Tinggi baris identitas bertambah 16 px (`RVP.D`) dengan `nrpDims`/`nrpPerPage` dibungkus agar tetap muat. Pengaturan `st.ph` (bawaan aktif) dan `st.ps`.
- Tema baru **Putih Elegan** (`st.tm='clean'`, `nrpBlockClean`): dasar putih, garis tipis, header tabel kapital beraksen, bingkai ganda. Pengaturan desain `st.cl` = {ac aksen, ln garis, ti serif/sans, fm ganda/tipis/none}. `rvsEff` dibungkus agar bawaan warna tiap bagian mengikuti tema; reset warna tidak menghapus tema. Server `rpClean_` menyimpan `ph`, `ps`, `tm`, `cl`.
- Uji: `ui72_cb`, `ui72_rp` (ada di `runall.sh`).

## Pembaruan 15 Des 2026 (sesi 4) — p72a (lanjutan): CP/TP/ATP mandiri, buat ulang per soal, kelola gambar AI

**Sumber data CP (Rencana Pembelajaran)**
- Panel "Materi & Capaian" menampilkan *Sumber data CP* (pemilih Fase + Mata pelajaran, diisi dari `getRpCp`). Default otomatis dari Jenjang/Kelas/Mapel formulir (kecocokan persis `rpNorm`, lalu kecocokan "mengandung"); guru dapat menggantinya (`CBA.src`, `cbaSrcSet`) bila nama mapel di CP berbeda. Pilihan sumber direset bila jenjang/kelas/mapel formulir berubah.
- Tiga daftar mandiri (CP, TP, ATP) dari seluruh materi, masing-masing multi-pilih, ada pencarian (`CBA.q`, `cbaQ`) dan "Pilih semua / Kosongkan" per daftar. Kunci item: `cp:<id>`, `tp:<id>|<no>`, `atp:<id>|<no>`; status di `CBA.scp/stp/satp`, materi di `CBA.sk`.
- Memilih item otomatis menambahkan nama materi ke Topik. Chip materi = pintasan "pilih semua milik materi ini" (ATP disaring sesuai kelas & semester).
- Pembaruan DOM di tempat (`cbaMark`, atribut `data-k`, `data-cnt`) agar scroll/fokus tidak hilang; textarea `#cbat_cp/tp/atp/topik` tetap bebas diedit manual (baris pilihan tetap bisa dicabut tanpa merusak ketikan).

**Soal memperhatikan semua setelan**
- Payload `cbtSoalAi` kini memuat `fase`, `semester`, `namaAs`, dan tiap butir `plan[i].tp` (round-robin dari baris TP terpilih → seluruh TP tercakup). Server: `plan[].tp`, ctx fase/semester/nama.

**Buat ulang per soal (`cbaRv`)**
- Tombol "Buat ulang dengan AI" pada setiap soal (mode manual maupun AI). Modal: cara (perbaiki / pengganti baru), level C1–C6, KKO, desain, variasi, TP yang diukur, catatan, opsi gambar. Memanggil `cbtSoalAi` dengan `n=1`, `plan:[…]`, `rev:{q,o,k,cat}` (server menambahkan blok "REVISI BUTIR"). Hasil menggantikan q/o/k/lv/ind soal itu (jenis tetap), lalu tetap dapat disunting manual.
- Fungsi AI ini TIDAK masuk regex `RDONLY`.

**Gambar AI terpasang (`s.gx = {tp,jd,ds,url}`)**
- Setelah gambar dibuat/diunggah, `gm` (rekomendasi) diganti `gx` + kartu `.cbagx`: thumbnail, judul & deskripsi dapat disunting, instruksi perbaikan, Buat ulang (AI), Salin prompt, Unggah pengganti, Hapus gambar. URL lama diganti (bukan ditumpuk) di `s.m`; thumbnail disimpan di `CBA.th[url]` (tidak ikut tersimpan), dimuat lazy lewat `loadImg` saat soal dibuka kembali.

**Aturan CSS baru**: tanpa `vh/vw` mentah (pakai `calc(N*var(--vh|--vw))`); kelas baru `cbarv*`, `cbagx*`, `cbasrc`, `cbasch`, `cbafm3`, `cbacol`, `cbaall`, `cbaemp`.

## Pembaruan 15 Des 2026 (sesi 5) — Pembuatan soal AI 1-per-1, panel proses, failover AI, toggle

- **Penyebab "Timed Out"**: `callGas` memberi batas 90 dtk untuk fungsi yang tidak ada di daftar AI. `cbtSoalAi|cbtImgAi` kini masuk daftar batas 340 dtk (regex di `callGas`).
- **Generate 1 per 1** (`cbaGo`): jumlah soal = Jumlah & Bentuk Soal (PG+JS+Essai); tiap soal = 1 panggilan `cbtSoalAi` (`n=1`, `plan:[1 butir]`). Tiap panggilan membawa SEMUA instruksi (materi, CP/TP/ATP, fase, semester, nama, rencana) + `avoid` (judul soal yang ada) + `prev` (maks 3 soal terakhir lengkap: soal, pilihan, kunci, level, indikator) → AI mana pun yang melanjutkan meniru gaya/format AI sebelumnya (server: `prevTxt`).
- **Ketahanan**: tiap soal maks 3 percobaan (galat jaringan/timeout/hasil tidak valid → ulang; limit semua penyedia → tunggu 22/40 dtk lalu ulang; jatah harian/API key → berhenti segera). Soal gagal dicoba sekali lagi di akhir; 2 kegagalan beruntun → berhenti rapi; sisa dapat dilanjutkan (`CBA.rest`, tombol "Lanjutkan N soal tersisa"; `cbaGo(true)`). Soal yang sudah jadi selalu dipertahankan. `CBA.wt` = pengali waktu tunggu (untuk uji).
- **Failover AI (server)**: `cbtSoalAi` mengatur `CBA_FB_=1` sehingga `rpPickGet_` selalu `fb=1` (boleh beralih penyedia/model/kunci pribadi lain walau pilihan manual "tanpa cadangan"); rantai `rpAiChain_` + `rpRescue_` (model gratis lain) tetap dipakai. Respons memuat `by:{n,m,src,fb[],alt}` → panel menampilkan penyedia/model aktif dan notifikasi "Beralih ke …".
- **Panel animasi** `#cbagen` (`cbaGenSkel/cbaGenUp`): bola AI berputar, bar progres bergerak, 4 tahap (membaca materi → menyusun → memeriksa → memasukkan), chip soal berjalan (jenis, level, desain, TP), titik status per soal, penyedia AI aktif, penghitung waktu, tombol Berhenti (`cbaStop`). Overlay penuh tanpa `backdrop-filter`; ukuran pakai `calc(N*var(--vw))`.
- **Toggle Gambar & Penambahan**: teks dihapus dari dalam toggle (`.cbasw .rvstg span{display:none}`), status ditampilkan sebagai chip Aktif/Nonaktif di samping judul (`.cbasws`).

## Pembaruan 15 Des 2026 (sesi 6) — Soal tampil bertahap, rekomendasi gambar tiap soal, mesin gambar nyata, gaya gambar baru

- **Tampil bertahap**: tiap soal yang selesai langsung disisipkan ke `E.soal` sesuai urutan pekerjaan (`cbaIns`) dan digambar ulang (`cbaRedraw` = `sv()`+`drawE()` dibatasi frekuensinya, scroll dipertahankan, sorotan `.cbanew`). Soal pertama di-scroll ke layar. Hanya bila editor aktif (`cbaEdOn()`).
- **Panel proses tidak memblokir**: `#cbagen` kini kartu melayang di bawah layar (kontainer `pointer-events:none`, kartu `.cbagc#cbagn_c` `pointer-events:auto`, tinggi maks `calc(52*var(--vh))`), dapat diperkecil (`cbaGenMin`, kelas `.min`), tertutup otomatis 3,2 dtk setelah selesai tanpa gagal. Mulai dalam keadaan diperkecil.
- **Kecepatan**: "Berurutan (1 soal)" default; "Cepat (2 soal sekaligus)" = `CBA.par=2` (2 pekerja; urutan hasil tetap sesuai posisi).
- **Rekomendasi gambar pada setiap soal**: `CBA.gbm='all'` ⇒ payload `gbm:'all'` ⇒ server memakai `RP_IMGALL_` (tiap butir WAJIB punya properti `gambar`). Pilihan "Hanya yang membutuhkan" memakai `RP_IMGSOAL_`. Soal manual: tombol "Rekomendasi gambar AI" (`.cbarvr`, `cbaRec` → server `cbtImgRec`, TIDAK masuk `RDONLY`, masuk regex timeout 340 dtk).
- **Gambar dibuat otomatis di latar belakang** (`R.imgq`) setelah tiap soal bila "Buat gambar otomatis" aktif; chip `Gambar d / t`.
- **Mesin gambar nyata**: `cbtImgAi` menerima `eng` (`auto|img|svg`), `im` (`auto|cloudflare|gemini|huggingface|openai`), `gm` (id model Gemini). Server `rpImgRaster_` memakai penyedia gambar yang sudah ada (`rpImgAvail_`, `rpImgCf_`, `rpImgGem_`, `rpImgHf_`, `rpImgOai_`), menghitung jatah harian pengguna (`rpq|nik|tanggal`), dan menandai penyedia bermasalah 15 menit (`cbimx|…`). Urutan otomatis: Cloudflare (gratis) → Gemini → Hugging Face → OpenAI. Bila gagal pada `auto` ⇒ jatuh ke ilustrasi SVG dengan `note` penjelasan yang ditampilkan pada kartu. Respons: `{png,mime,by,eng:'img'}` atau `{svg,by,note,eng:'svg'}`. `cbtImgAvail` (baca-saja ringan, juga tidak di `RDONLY`) menampilkan status kunci tiap penyedia.
- **Gaya gambar baru** (total 15): 3D Kartun `tiga_d_kartun`, Clay `clay`, 2D Ilustrasi `dua_d`, Kartun ala Disney `disney` (server `RPI_.gy` + `rpImgGyId_`; UI `CBA_GY`). Gaya dapat diganti per gambar di kartu `.cbagx`.
- **Catatan wajib**: setiap gambar berhasil menampilkan `CBA_NOTE` "Hasil generate gambar tergantung kemampuan dari model AI yang digunakan…" + "Dibuat oleh: <penyedia · model>" (toast & kartu `.cbagxn`).
- **Panel info** `<details class=cbaimi>`: rekomendasi model gambar gratis & berbayar, catatan bahwa model gambar API Gemini tidak punya kuota gratis (perlu billing). Beri keterangan "Per Des 2026".
- **Aturan baru**: bila gambar dipasang lewat kode, sinkronkan juga input DOM `.sm[data-n]` (`cbaPutImgS`) agar `sv()` tidak menimpa `s.m` dengan nilai lama. Tes: `ui75_cb` (22 uji), `ui72`–`ui74` disesuaikan.

## Pembaruan 18 Des 2026 (sesi 7) — Rombel diperbaiki & dipercantik; Tab baru "Tata Usaha" > "Pengajuan Cuti"

**Rombongan Belajar (Database Siswa) — p73a**
- **Penyebab bug**: kelas `.rkg` (kelompok Kelas di Rombel) bentrok dengan `.rkg{display:grid;grid-template-columns:repeat(7,…)}` milik kalender Rencana Pembelajaran (CSS di string JS ±baris 11374) ⇒ isi kelompok Kelas terpecah jadi 7 kolom sempit (judul "Kelas" terpotong, bar vertikal). **Aturan**: sebelum memakai nama kelas baru, cari seluruh `index.html` termasuk string CSS di dalam JS (`grep -n "\.nama[{ ,.:>]"`).
- Kelas Rombel kini berawalan `rbx*` (`rbxj` jenjang, `rbxk` kelas, `rbxc` kartu rombel, `rbxhd` header kartu, `rbxav` avatar, `rbxs` kartu ringkasan). `rbGroupify`, `rbgT`, `rbgVis` ditimpa di p73a.
- Desain baru: 5 kartu ringkasan (rombel, siswa dalam rombel, rombel kosong, belum ada wali kelas, siswa belum masuk rombel), banner jenjang berwarna, kelompok kelas, kartu rombel berpetak 2 kolom (1 kolom di ponsel; kartu yang dibuka melebar penuh), avatar nama rombel, info wali kelas, avatar inisial siswa di tabel.
- Kartu rombel ditandai `data-tn=1` agar tidak diubah otomatis oleh normalizer tirai (`norm()` p63c yang mengganti `h3.lph` menjadi `.jlh`).
- Uji: `ui76_rb` (desktop & ponsel).

**Tata Usaha > Pengajuan Cuti — Code.gs, p73b (UI), p73c (dokumen)**
- Navigasi: grup `tu` "Tata Usaha" (setelah Humas) berisi sub-tab `tuc` "Pengajuan Cuti". Hak akses `tuc` (Lihat/Tambah/Edit/Hapus) ada di matriks Hak Akses; jabatan berisi "Tata Usaha / TU / Administrasi" otomatis penuh, Kepala Sekolah hanya Lihat. Tombol dijaga `HKP` (`tuNew/tuEdit/tuDel/tuSetOpen`). `tuCutiList` masuk `RDONLY`; fungsi tulis tidak.
- Server: sheet `TuCuti` (ID, TANGGAL, NIK, NAMA, JENIS, MULAI, SELESAI, HARI, OLEH, DIBUAT, JSON). Fungsi `tuCutiList` (daftar + pengaturan + daftar SDM), `tuCutiSave`, `tuCutiDel`, `tuCutiSet`. Pengaturan disimpan di `RpSet` kunci `tucuti`: kota, tujuan, Yth., unit, Kepala Bidang (nama, NIP, jabatan), Kepala Sekolah (otomatis dari SDM berjabatan "Kepala Sekolah" / pilih SDM / manual), daftar Pangkat-Golongan & Jabatan. Pangkat/Jabatan baru yang diketik otomatis menjadi pilihan berikutnya.
- Isi pengajuan disimpan lengkap (termasuk salinan pejabat & lokasi saat dibuat) di kolom JSON sehingga dokumen lama tidak berubah saat pengaturan diganti.
- UI: daftar kartu (ringkasan, cari, filter jenis, status Selesai/Sedang cuti/Akan datang) dan editor bernomor I–VIII + Dokumen ke-2 dengan **pratinjau langsung** 2 halaman (`tuPrev`, skala otomatis). Nama dipilih dari SDM ⇒ NIP/Jabatan otomatis; Jumlah hari otomatis dari tanggal (dapat diubah); catatan cuti hanya aktif untuk jenis terpilih; kolom pertimbangan/keputusan punya tombol centang.
- Dokumen: satu spesifikasi (`tuSpec`) dirender ke HTML (`tuDocHtml`: pratinjau, PDF per halaman `[data-pj]` via `xdShot`, Print via `prnIso`) dan ke **.docx asli** (`tuBuildDocx` memakai `zipDocx`/`XH` yang sudah ada). Format HTML-sebagai-.doc TIDAK dipakai karena tabelnya membengkak/ tidak konsisten di pengimpor lain.
- Aturan: halaman 1 harus muat ≤1047 px pada lebar 718 px (PDF) dan 1 lembar A4 pada .docx; diuji di `ui77_tu` (dan konversi .docx lewat LibreOffice = 2 halaman).
- Nama global baru berawalan `tu`/`TU`; CSS berawalan `tux`, tanpa `vh/vw` mentah.

## Pembaruan 18 Des 2026 (sesi 8) — Humas > Dokumentasi Kegiatan; Tata Usaha > Arsip Berkas; Penampil dokumen & galeri (dvw*)

**Kunci tab & hak akses** — `hmd` (Humas: Dokumentasi Kegiatan, sub-tab setelah Acara Mitra) dan `tub` (Tata Usaha: Arsip Berkas, setelah Pengajuan Cuti). Server: `HK_TABS_`, `HK_NEW_`, `hkAttach0_` (hmd: jabatan Humas penuh, Kepala Sekolah lihat; tub: jabatan TU penuh, **semua jabatan lain otomatis boleh Lihat** agar pengumuman terbaca semua orang). Frontend: `NGD` (push ke `hm`/`tu`), `HKAL`, `HKP` (`dkmNew/dkmEdit/dkmDel`, `arbNew/arbEdit/arbDel`), `PTT`, `SKM` (`dkw`, `arw`), wrapper `hkTabs`, rantai render tab di index.html (`t == 'hmd'` -> `dkmInit`, `t == 'tub'` -> `arbInit`). `RDONLY` memuat `dkmList|dkmFolderFiles|tubList|tubGet`; fungsi tulis/unggah (`dkmFolder`, `dkmUpload`, `tubUpload`, ...) TIDAK dimasukkan.

**Penampil dokumen & galeri (p74a, `dv*`, CSS `dvx*`)** — satu penampil layar penuh dipakai kedua fitur: `dvOpen(items, index, {title, sub, grid, loader, busy, empty})`, `dvItem(f, {priv, ent})`, `dvSet`, `dvClose`. Foto -> `drive.google.com/thumbnail?id=..&sz=w2000` (cadangan `uc?export=view`); PDF/Office/video/audio -> iframe `/preview`; folder -> `embeddedfolderview`; berkas privat -> `loader` mengambil base64 lewat server lalu `blob:` (PDF di iframe, gambar `<img>`, teks `<pre>`, tipe lain: tombol Unduh). Fitur: mode Galeri (kisi thumbnail untuk banyak foto), strip thumbnail, panah/keyboard (←/→, Spasi = putar otomatis, G, +/-, Esc), swipe di ponsel, zoom, unduh, buka di tab baru. Ubin thumbnail memakai `<div role=button>` (bukan `<button>`) agar tidak ditambahi ikon otomatis oleh aplikasi.

**Dokumentasi Kegiatan (Code.gs `dkm*`, sheet `HmDok`)** — kolom: nama kegiatan, deskripsi, tanggal, link, folder, oleh, JSON (daftar file). Unggah langsung banyak foto (foto otomatis dikecilkan maks. 1920 px, JPEG 0,86 di browser, 2 unggahan paralel, kegagalan bisa diulang), folder Drive otomatis: `DATA CBT WEB / Dokumentasi Humas / [Nama Kegiatan] / [MM Bulan YYYY] / [YYYY-MM-DD] / [Nama Kegiatan]` (ubah di `dkmChain_`). Folder dibagikan "siapa pun dengan link"; link folder otomatis terisi. Keamanan: `dkmUpload/dkmFileDel/dkmSave` memeriksa folder/berkas berada di bawah `Dokumentasi Humas` (`dkmUnder_`); `dkmFolderFiles` hanya untuk folder yang tercatat di daftar. Tampilan: kartu (kolase foto) atau tabel (Nama, Deskripsi, Tanggal, Link, Aksi), filter tahun/bulan, pencarian. Hapus: dari daftar saja atau beserta folder Drive (masuk Sampah).

**Arsip Berkas (Code.gs `tub*`, sheet `TuArsip`)** — kolom: nama, deskripsi, kategori, akses (`tu` | `umum`), tanggal, link, oleh, JSON (file). Berkas **Khusus TU tidak dibagikan** di Drive, tidak muncul pada `tubList` untuk non-TU (disaring di server, termasuk ID file), dan dibuka lewat `tubGet` (cek akses + file milik entri + maks. 10 MB). "TU" = pengguna dengan hak Tambah/Edit/Hapus pada `tub`, plus Super Admin & Ultra Admin (tanpa keterangan tertulis di UI bahwa admin dapat melihat). Berkas **Semua orang** dibagikan "siapa pun dengan link" agar dapat dipratinjau semua pengguna. Mengubah akses entri otomatis mengubah pembagian file di Drive (`tubShare_`). Folder: `DATA CBT WEB / Arsip Tata Usaha / {Khusus TU | Untuk Semua}`.

**Uji** — `ui78_dk.js` (85 pemeriksaan, desktop + ponsel, stub server) dan `test_srv_dk.js` (stub Drive/Sheets untuk Code.gs, 46 pemeriksaan: struktur folder, privasi Khusus TU, hak akses, validasi).

### Tambahan (sesi 8b) — Dokumentasi: folder baru, kompres opsional, salin link, unduh per berkas & ZIP
- **Folder baru di dalam folder utama**: setelah folder `.../[Nama Kegiatan]` dibuat ("Buat Folder Sekarang" atau otomatis saat unggah), editor menampilkan panel "Folder baru di dalam folder ini" — beberapa folder dapat dibuat (`dkmSubFolder`, sub-folder dari folder utama saja; `folder_` memakai folder yang sudah ada bila namanya sama) dan chip "Unggah ke:" memilih tujuan tiap file (`pend[].tgt`). Daftar sub-folder disimpan di JSON (`sf`), tiap berkas membawa `d` (id sub-folder). `dkmFolderFiles` ikut membaca berkas sub-folder (`d`, `dn`).
- **Toggle kompres foto**: `DKM.cmp` (bawaan aktif, tersimpan di `localStorage cerdas_dkc`). Aktif: `dkmShrink` (maks. 1920 px, JPEG 0,86). Nonaktif: foto dikirim ukuran asli. Batas unggah ±28 MB per file (server menolak > ±38 juta karakter base64; Apps Script membatasi ukuran permintaan).
- **Salin link kegiatan**: tombol di kartu/tabel, di penampil (`dvCopy`, header), dan di samping kolom link pada editor (`dkmCopyF`); bila link kosong memakai link folder Drive.
- **Unduh**: tiap ubin galeri punya tombol unduh langsung (`uc?export=download`); header penampil tetap mengunduh berkas yang sedang dibuka. **Unduh ZIP** (`dkmZip`, tombol di kartu/tabel dan header penampil): daftar berkas = berkas tersimpan + isi folder Drive (termasuk sub-folder), tiap berkas diambil lewat `dkmFileGet` (base64, maks. 24 MB, hanya berkas di bawah Dokumentasi Humas atau folder terdaftar), 2 permintaan paralel dengan progres dan tombol Batal, lalu ZIP disusun di browser memakai `zipDocx` (tanpa kompresi, nama UTF-8, sub-folder menjadi folder di ZIP). Berkas yang gagal/terlalu besar dilewati dan dilaporkan di dialog.
- Uji: `ui79_dk2.js` (33 pemeriksaan) dan tambahan 15 pemeriksaan pada `test_srv_dk.js`.

## Sesi 9 — JP per Kelas, Kalender Akademik (program, waktu, PIC, anggaran)

**Tabel & baris rekap**
- Baris rekap paling bawah (`tr.tot`) pada semua tabel `.rptb` memakai gaya header: latar #f8f1f3, huruf kapital kecil marun, garis atas 2px aksen. TANPA gradasi (`#app table.rptb tr.tot>td`).

**JP per Kelas (Data Intrakurikuler)**
- `rpWk()` selalu menghitung ulang minggu efektif dari `RK.data` (tidak memakai `RK.C` basi).
- Semua angka dihitung ulang oleh satu fungsi, `rpJpRecalc()` (baris, JUMLAH, kartu ringkasan, lencana kelas), dipanggil dari `oninput`, `onkeyup`, dan `onchange` setiap kolom JP. Nilai dibulatkan, dibatasi 0–40, dan ditulis balik ke kolom saat `change`.
- Koreksi manual minggu efektif harus ≥ 1; nilai 0 dianggap kosong dan memakai hitungan otomatis. Semester dengan minggu efektif 0 menampilkan peringatan jelas, bukan diam-diam 0.
- Ganti Tahun Ajaran saat JP belum disimpan meminta konfirmasi.

**Kalender Akademik**
- Hari Senin–Jumat tanpa kegiatan = hari efektif (KBM tetap) otomatis, putih biasa (`.rkd.ef`). Klik tanggalnya menampilkan "Hari Efektif • KBM tetap" dengan tombol Tambah Kegiatan.
- Field kegiatan baru (semua opsional, disimpan hanya bila terisi): `pg` (`asr` = Program Asrama; kosong = Akademik), `te`/`ws`/`we` (estimasi waktu HH:MM), `pic`, `pn` (NIK SDM), `wa`, `ag` (anggaran, rupiah bulat). Jenis Libur Nasional / Cuti Bersama menyembunyikan rincian.
- PIC memakai `datalist` dari Data SDM (`rpSdmList`, hanya Staf Kurikulum/Super Admin). Nomor WhatsApp terisi otomatis dari Data SDM; bila SDM belum punya nomor, nomor yang diketik bisa disimpan ke Data SDM (`rpSdmWaSave`, tidak menimpa nomor yang sudah ada). Kolom `wa` baru juga ada di form Data SDM (GuruDetail).
- Kalender disimpan terpecah di sel `JSON`, `JSON2`, `JSON3` (maks. 45.000 karakter per sel; batas Sheets 50.000).
- Tab baru **Rekap Anggaran** (`RK.sec='ang'`, `rpKalSecAng`): per semester (Ganjil/Genap) total, per program, per bulan, rincian per kegiatan, lalu total tahun ajaran. Kegiatan masuk semester menurut tanggal mulai; di antara dua semester → Genap (`rkSemOf`).
- Ekspor (Excel/Word/PDF/Print): Daftar Kegiatan memuat Program, Waktu, PIC (WA), Anggaran; blok `rkAngBlocks` menambah rekap + rincian anggaran per semester dengan baris JUMLAH bergaya header.
- Awalan: CSS `rkx*`, helper `rk*`, id style `p75a`; tes `ui80_rpjk.js`, `test_srv_rp.js`.

### Sesi 9b — Rekap anggaran di bawah kalender & ekspor
- Tab **Kalender** kini diakhiri kotak `#rkxrc` (`rkAgBox`): 3 kartu gradasi (Semester Ganjil, Genap, Total Tahun), grafik batang per bulan (Akademik biru / Asrama amber, `rkxch`), dan tabel Bulan → Jumlah Semester → Jumlah Tahun Ajaran (baris jumlah bergaya header). Mobile: kartu menumpuk, kolom Kegiatan/% disembunyikan, awalan "Rp" dibuang agar tabel muat.
- Ekspor (JPG/PDF/Word/Print = `xdDoc`; Excel = blok tabel): urutan blok **Daftar Kegiatan → Rekap Hari & Minggu Efektif (rekap lain, di atas) → Rekap Anggaran per Bulan/Semester/Tahun (tabel) → Rincian per Semester → Ringkasan Rekapitulasi Anggaran (kartu, batang komposisi, rata-rata, bulan tertinggi)**. Tanda tangan dipindah ke akhir dokumen (`rkAngPush`). Di Excel, blok anggaran ditaruh setelah semua grid bulan.
- Navigasi 6 tab pada lebar 701–1000px memakai huruf lebih kecil (`.rpnav.n6`) agar tidak meluber.

## Sesi 9c — Kalender Akademik: Jenjang, badge tanggal, toolbar filter (patch p75a + p76)

- **Jenjang kegiatan**: field `jj` (subset `SD`/`SMP`/`SMA`). Kosong atau ketiganya = seluruh jenjang (tidak disimpan). Libur nasional & cuti bersama tidak punya jenjang. Server (`rpKalSan_`) membersihkan: urutan tetap SD, SMP, SMA, nilai asing/duplikat dibuang.
- **Form**: pilihan jenjang (`.rkxjo`, 3 chip berwarna) tepat setelah Program, dengan teks bantu "Berlaku untuk …". Kegiatan baru otomatis terisi sesuai filter aktif agar tidak langsung "hilang".
- **Badge tanggal**: `rkBdg(x)` → `.rkxbd > .rkxbp` (SD hijau, SMP biru, SMA ungu, SEMUA abu-abu; font 6.5px, di dasar kotak tanggal, kelas `.hb` menggeser angka ke atas). Libur nasional/cuti tanpa badge. Dokumen ekspor memakai `rkBdgDoc` + legenda `rkJLegDoc`.
- **Toolbar filter** `rkFbar` (`.rkfb`): segmented-pill Program / Jenjang / Semester, status "Menampilkan: …", tombol Atur ulang, catatan bahwa ekspor mengikuti filter. Tampil di tab Kalender, Daftar Kegiatan, Rekap Efektif, Rekap Anggaran (tidak di Semua Tahun Ajaran/Pengaturan). Status di memori (`RK.TF`), tidak disimpan.
- **Penyaringan terpusat**: `rkFilt(D)` membuat salinan dangkal dengan `ev` terfilter dan penanda `__f`; `rpKalCalc` menandai semester yang tidak dipilih `off`. Halaman (`rpKalPage`), daftar (`rpKegRef`), dan ekspor (`rpKalOut`) menukar `RK.data` sementara, lalu mengembalikannya; `RK.C` penuh tetap dipakai JP/Prota/Prosem (tidak terpengaruh filter). Hari efektif dihitung ulang dari kegiatan yang lolos filter.
- **Ekspor**: subjudul memuat filter; semester tak terpilih tidak dicetak; baris "Jumlah Tahun Ajaran" dan kartu total tahun disembunyikan bila hanya satu semester; kolom Jenjang ditambahkan (daftar kegiatan & rincian anggaran, lebar total 100%).
- Aturan nama: awalan `rkf*` (toolbar), `rkxj*`/`rkxb*` (jenjang/badge). Uji: `ui81_jenjang.js` (78 cek), `test_srv_rp.js` (23 cek).

## Sesi 9d — Kalender Akademik: tanggal di luar semester berwarna + pengaturan warna (patch p77)

- **Bug**: kegiatan yang jatuh di luar rentang semester (mis. libur di antara Ganjil–Genap, MPLS sebelum awal semester) tidak diwarnai karena sel tanggalnya tidak punya data semester. `rpMonthCells` kini membuat data tampilan dari daftar kegiatan (`rkEvMap`/`rkOutDay`, penanda `x.out`). Hari efektif **tidak** berubah (hanya tampilan; tanggal di luar semester tidak dihitung).
- **Warna jenis kegiatan**: bawaan disimpan di `RKWD` (diambil dari `RPJ` saat dimuat). Warna kustom ada di data kalender per tahun ajaran sebagai `wr` ({jenis: '#rrggbb'}), hanya yang berbeda dari bawaan; server (`rpKalSan_`) hanya menerima hex 6 digit & jenis dikenal. `rkWrApply(D)` mengisi warna ke `RPJ` setiap menggambar halaman/ekspor, sehingga kalender, legenda, daftar, rekap, dan dokumen ekspor otomatis memakai warna yang sama.
- **UI**: tombol "Atur Warna" (legenda kalender + kartu "Warna Kalender" di tab Pengaturan) membuka modal akordeon: palet 24 warna lembut (`RKWP`) + pemilih warna sendiri, tag Bawaan/Diubah, reset per jenis dan "Atur ulang semua ke bawaan". Kalender baru mewarisi warna kalender sebelumnya. Awalan CSS `rkwr*`.
- Uji: `ui82_warna.js` (44 cek), `test_srv_rp.js` (25 cek).

## Sesi 9e — Kalender Akademik: tanpa badge "SEMUA" + urutan ekspor baru (patch p75a + p78)

- Kegiatan untuk seluruh jenjang **tidak** diberi badge/chip apa pun di tampilan (tanggal kalender, legenda, daftar, modal hari); hanya kegiatan khusus jenjang yang berbadge SD/SMP/SMA. Tooltip tanggal juga hanya menyebut jenjang bila khusus. Di kolom "Jenjang" pada tabel ekspor tetap tertulis "Semua" sebagai data.
- **Urutan ekspor** (PDF, Word, JPG, Cetak, Excel; disusun ulang oleh pembungkus `rpKalDoc` di p78): (1) kalender Ganjil & Genap → (2) Ringkasan Rekapitulasi Anggaran (kartu + batang) → (3) Daftar Kegiatan **dikelompokkan per bulan** (baris judul bulan bergaya header + jumlah kegiatan, nomor urut berlanjut; `rkKegGroup`) → (4) Rekap Hari & Minggu Efektif → (5) Rekap anggaran per bulan/semester/tahun → (6) Rincian anggaran per semester. Tanda tangan dipindah ke blok tabel paling akhir.
- Uji: `ui80_rpjk.js` (106 cek), `ui81_jenjang.js` (78 cek).

## Sesi 10 — Kalender Akademik: warna per kegiatan, titik penanda, ekspor mengalir; Tata Usaha: alur cuti + Rekap Cuti SDM (patch p75a, p69d, p78, p79)

### Kalender Akademik
- **Warna per kegiatan**: form kegiatan/libur punya bagian "Warna di kalender" (`rkClSec`): chip "Jenis" (= warna bawaan jenis), 24 warna lembut `RKWP` dan pemilih warna bebas. Disimpan di event sebagai `cl` ('#rrggbb' huruf kecil) hanya bila berbeda dari warna jenis; server `rpKalSan_` menerima hex 6 digit saja. `rkEvC(e)` = warna efektif (dipakai `rpDayStyle`, daftar kegiatan, chip hari, modal hari, titik, kolom Jenis ekspor).
- **Titik penanda**: sel tanggal menampilkan 1 titik per kegiatan (maks. 5 titik + "+N"), warna = warna kegiatan, cincin putih (`rkDots`, `.rkxdt`, kelas sel `hd`). Pada dokumen ekspor (`rkBdgDoc`) titik berupa ●.
- **Ekspor mengalir**: kalender memakai mesin `xfDoc` (`P.flow=1`; `P.foot=''` menghapus "RAHASIA") sehingga bagian tidak lagi memulai lembar baru; tabel menyambung di sisa halaman, kalender semester dipecah per baris bulan (`b.html` boleh berupa **array** → tiap elemen satu unit yang dapat mengisi sisa halaman), legenda hanya di akhir kalender terakhir. Blok yang tidak dapat dibelah (baris 3 bulan, kartu ringkasan anggaran) tetap pindah halaman bila tidak muat. Excel tetap satu lembar per tabel (struktur Excel).
- **Header bulan berwarna**: `rkKegGroup` kini membuat SATU baris `{cs:nc, hh:html, bg, fg}` bertanda `row.mh=1` — blok warna per bulan (palet `RKMC`, 12 warna) berisi nama bulan, semester, jumlah kegiatan, tanpa KBM, Akademik/Asrama, rincian jenis, dan estimasi anggaran bulan itu. `xfTbl` mendukung `cs` (colspan), `hh` (HTML mentah) dan `sty`; `xdExcel` menggabung sel untuk `cs`. Baris `mh` tidak pernah menjadi baris terakhir di halaman.

### Tata Usaha — Pengajuan Cuti: alur persetujuan
- Sheet `TuCuti` +2 kolom: `STATUS` ('' Diajukan / `proses` Dalam Proses / `setuju` Disetujui) dan `ALUR` (JSON `{nk, pr:{by,at}, st:{by,at}, f:{id,n,m,s,at,by}}`; `nk` = NIK pembuat, diisi server). Kolom ditambah otomatis (`tuCutiHdr_`).
- Server: `tuCutiProses` (hak `tuc` Edit; 'proses' atau '' = kembalikan), `tuCutiBerkas` (hak Edit; PDF/Word/gambar ≤10 MB → Drive `Arsip Tata Usaha/Berkas Cuti`, berkas lama dibuang, status jadi Disetujui), `tuCutiFile` (unduh: editor kapan saja; pemohon/Kepala Sekolah hanya bila Disetujui), `tuCutiDel` ikut membuang berkas. **Visibilitas**: yang melihat semua pengajuan = Super/Ultra Admin, pemegang hak Edit/Hapus pada `tuc`, dan Kepala Sekolah; selain itu hanya pengajuan miliknya (NIK pemohon atau pembuat). Pemohon tidak dapat mengubah pengajuan yang sudah Disetujui.
- UI (`p79`): lencana status alur, jalur 3 langkah (`tuzw`), tombol editor "Dalam Proses" → "Unggah Berkas Jadi" → Disetujui (+ Ganti Berkas / Batalkan Persetujuan / Kembalikan), kartu berkas resmi dengan tombol Unduh, filter status, 4 kartu ringkasan (Total, Diajukan, Dalam Proses, Disetujui). Awalan CSS `tuz*`.

### Tata Usaha — Sub tab "Rekap Cuti SDM" (`tur`)
- Terdaftar di `HK_TABS_`/`HK_NEW_`/`HK_SUBP_` (mewarisi hak `tuc` bila belum diatur), grup Tata Usaha, `PTT/SKM(trw)/HKP`. Server `tuRekap` (read-only, hak `tur` Lihat) & `tuMtSet` (hak `tur` Edit; Tanggal Mulai Tugas per orang di `RpSet` kunci `tucutimt`).
- **Aturan**: jatah cuti tahunan **12 hari** per orang per periode; periode = dari tanggal-bulan "Tanggal Mulai Tugas" terakhir (≤ hari ini) sampai sehari sebelum tahun berikutnya (tanpa tanggal = 1 Januari; 29 Feb → 28 Feb pada tahun biasa). Terpakai = jumlah hari cuti tahunan yang **mulai** di dalam periode; sisa tidak negatif. Cuti sakit & melahirkan hanya dihitung (kali & hari), tanpa batas/reset. Riwayat tiap orang (tanggal diajukan, rentang, hari, status, penanda "periode ini"). Non-editor hanya melihat dirinya. Ekspor Excel/PDF. Awalan CSS `trk*`.
- Uji: `ui83_cuti.js` (34), `ui84_kalwarna.js` (44), `test_srv_cuti.js` (42, memakai `tusrv.js`), `test_srv_rp.js` (26), `ui80_rpjk.js` diperbarui.

## Sesi 11 — Perbaikan "Fungsi tidak dikenal", Rekap Cuti tabel, ekspor 3 halaman, lebar sejajar, Hak Akses bergrup (patch p79, p69d, p78, p80, p81)

### Aturan wajib: registri `api_()`
- Setiap fungsi server yang dipanggil lewat `api('nama', …)` **harus** didaftarkan di objek `return { … }` pada `api_()` di Code.gs (± baris 283). Lupa mendaftar = pesan "Fungsi tidak dikenal" di aplikasi (penyebab bug tombol "Dalam Proses"). Uji server yang memanggil fungsi langsung TIDAK menangkapnya; gunakan `node test_api_reg.js` (memeriksa semua `api('x')` di index.html terdaftar dan ada di Code.gs).

### Tata Usaha — Rekap Cuti SDM
- `tuSdm_()` kini juga memuat `sk` (Status Kepegawaian) dan `tuRekap` mengembalikan `nip`, `sk` per orang. UI: tombol ganti tampilan **Tabel / Kartu** (`turVw`); desktop (≥900px, mode semua SDM) default **tabel** (`.trkt`: No, Nama SDM, NIP, NIK, Jabatan, Status Kepegawaian, Mulai Tugas, Tahunan, Sisa, Sakit, Melahirkan, tombol Riwayat/Atur); HP default kartu dengan chip `.trkid` (NIK / NIP / status). Ekspor memuat kolom NIP, NIK, Status Kepegawaian. Riwayat per orang: `turDet(nik)`.

### Kalender Akademik — ekspor/cetak 3 halaman tertata
- Urutan: **hal. 1 = Semester Ganjil, hal. 2 = Semester Genap** (`b.pb=1` memaksa halaman baru pada head blok; mesin `xfDoc` mendukung `B[u.b].pb`), **hal. 3 = Ringkasan Rekapitulasi Anggaran + diagram batang anggaran per bulan** (`rkSumChartDoc`, HTML murni bertumpuk Akademik biru / Asrama oranye, "Tertinggi"), lalu Daftar Kegiatan, Rekap, tabel, rincian menyusul mengalir tanpa ruang kosong.
- Tinggi sel kalender dokumen 19px; legenda warna + catatan badge jenjang digabung satu baris (`rpLegendDoc` di p78) agar Semester + legenda selalu muat satu halaman. Header bulan Daftar Kegiatan tidak pernah ditinggal sendirian di dasar halaman (`row.mh` dijaga di `xfDoc`).

### Lebar konten sejajar (p80)
- Aturan CSS tunggal: `.wrap>div[id$="w"],.wrap>.rpw,.nrw,.xkw,.bkw,.hmw,.dkw,.arw,.tuw,.trw{max-width:none!important;width:auto}` sehingga semua wadah tab selebar baris Tab Utama (`.gnav`). **Tab baru: beri wadah id berakhiran `w`** (mis. `xyzw`) atau masukkan kelasnya ke aturan ini; jangan memberi `max-width` sendiri.

### Hak Akses Jabatan bergrup (p81)
- `hakTbl` kini membuat matriks: baris **Tab Utama** (ikon + jumlah sub tab; kotak Lihat/Tambah/Edit/Hapus/Semua menerapkan ke SEMUA sub tab, kotak setengah terisi = sebagian) diikuti baris **Sub Tab** masing-masing dengan Lihat/Tambah/Edit/Hapus/Semua. Susunan dibangun dari `navGroups()` atas daftar tab dari server → otomatis mengikuti **Atur Tab** (urutan, nama kustom, sub tab yang dipindah ke Tab Utama lain ikut pindah bersama pengaturannya). Grup dengan satu tab tampil sebagai satu baris.
- **Hak turunan / pemecahan sub tab**: server `HK_SPLIT_ = {kunciBaru:'kunciInduk'}` (dikirim `hakGet` sebagai `split`). Baris kunci baru tampil tepat di bawah induknya (induk diberi akhiran "(keseluruhan)"). Cara memecah sub tab nanti: (1) tambah `[kunci,'Tab: Label']` ke `HK_TABS_`, (2) `HK_SUBP_[kunci]='tab induk utama'`, (3) `HK_SPLIT_[kunci]='sub tab induk'`, (4) `SUBP[kunci]` di klien, (5) terapkan pembatasan di fungsi server terkait. Bila pecahan itu menjadi tab nyata, cukup masukkan ke `NGD` → muncul otomatis sebagai sub tab biasa.
- **Rencana Pembelajaran → Kalender Akademik**: kunci `rpk` = "Kalender Akademik (keseluruhan)", kunci baru `rpka` = "Kalender Akademik khusus Asrama". `rpKalMode_(g)` (server) → `full` (Ultra/Super Admin, atau Staf dengan `rpk` Tambah/Edit) / `asr` (hanya `rpka`) / ''. Mode `asr`: `rpKalSave` memakai `rpKalAsr_` — semester, hari belajar, warna, dan SEMUA kegiatan non-Asrama (termasuk libur nasional/cuti bersama) harus sama persis dengan data tersimpan; hanya kegiatan `pg:'asr'` yang boleh ditambah (hak `a`), diubah (`e`), dihapus (`d`); `rpKalDel` (hapus seluruh kalender) hanya untuk `full`. Klien: `rkMode()`; form kegiatan dikunci ke Program Asrama (jenis libur disembunyikan), tombol pengaturan / AI / impor libur / kegiatan Akademik disembunyikan (`rkGate`), tab Kalender tetap tampil bila hanya `rpka` yang dicentang (`hkTabs`).
- Uji: `ui85_hak.js` (33), `ui86_layout.js` (10), `test_srv_asr.js` (28), `test_api_reg.js`, `ui83_cuti.js` (37), `test_srv_rp.js` (26).

---

## Sesi 12

### 1. Dokumen berpaginasi (`P.flow` / `xfDoc`) — konsistensi ukur vs cetak
- Penyebab bug "semester tumpah ke lembar berikutnya": tinggi diukur di DOM aplikasi (CSS global `td{padding}`, `table{width:100%;font-size:14px}`), sedangkan Print memakai iframe tanpa CSS aplikasi. Selisih tinggi menghasilkan lembar kosong di bawah / tumpah.
- Aturan: `xfDoc` membungkus konten dengan atribut `data-fx` dan menormalkan HTML lewat `xfNorm()` (atribut `width/cellpadding/align/valign` diubah jadi gaya inline + `data-cp`), serta menyisipkan `<style>` hasil `xfNormTxt()` ke hasil dokumen. Ukur, Print, JPG, dan PDF merender persis sama. Jangan mengandalkan CSS global di dalam dokumen; tulis gaya eksplisit.
- Kalender Akademik: lembar 1 = Semester 1, lembar 2 = Semester 2 (`b.pb`), lembar 3 dst. = Ringkasan + grafik + Daftar Kegiatan. Legenda digabung dengan catatan badge jenjang (`rpLegendDoc`). Tes: `ui86_layout` (12 uji).

### 2. Tab Sekolah — tirai (`skt`)
- Setiap `.box` anak langsung dengan `<h3>` pertama dibungkus `sktWrap` menjadi tirai, awalnya **tertutup** (`.cl`); status buka disimpan di `SKT.open[judul]`. Pendekatan hanya-kelas agar box yang menulis ulang innerHTML-nya sendiri tetap utuh. Mendukung Enter/Spasi.
- Tes: `ui87_sk` (15 uji, lebar 1280 & 390).

### 3. Hak Akses Jabatan — matriks baru (`hkx*`)
- Baris grup (`tr.hkxg`) dapat dilipat, baris sub tab (`tr.hkxs`), baris turunan (`tr.hkxsp`). Garis penghubung memakai elemen siku **in-flow** (`.hkxel`, `.hkxel2`) di dalam sel label flex, bukan pseudo-element absolut, sehingga tidak menimpa teks. Kotak centang berwarna per aksi (Lihat biru, Tambah hijau, Edit kuning, Hapus merah). Tombol "Buka/Lipat semua grup".

### 4. Jadwal Mata Pelajaran — Setelan Mata Pelajaran per Kelas
- Data: sheet `Jadwal Beban Mengajar` (`JadwalBeban`), satu baris per jenjang + tahun ajaran + semester, kolom JSON: `{ "<kelas>": [ {id, m, jp:[JP pertemuan 1, 2, …], gurus:[{nik, n, rb:[rombel]}]} ] }`. `rb` kosong = semua rombel kelas itu.
- Server: `mpBebanGet(u,p,ta,smt)` (baca, `RDONLY`, semua yang boleh melihat `jpl`), `mpBebanSave(u,p,ta,smt,jenjang,data)` (hak `jpl` tambah/ubah; disanitasi `mpBebanSan_`: JP 1..12, maks 6 pertemuan, 60 mapel/kelas, 12 guru/mapel; maks 48.000 karakter). Terdaftar di `api_()`.
- Klien (`p83.js`, CSS awalan `plb`): tombol "Setelan Mata Pelajaran" di daftar jadwal → `PL.mode=='beban'`; filter TA/semester/jenjang/kelas, kartu ringkasan `sxCard`, kartu per mapel (JP per pertemuan, guru + pilihan rombel, peringatan rombel tanpa guru/ganda), impor daftar mapel, salin dari kelas lain.
- Generator "⚡ Generate dari Setelan" (`plGenB` / `plGenBRun`): membaca setelan untuk TA+semester jadwal; tiap pertemuan = blok JP berurutan (tidak melewati istirahat, `plAdj`), pertemuan satu mapel diusahakan di hari berbeda; guru ditentukan per rombel (`plbPick`); bentrok guru dicek terhadap sel lain di jadwal ini **dan** jadwal lain pada TA+semester sama (opsional); beberapa percobaan acak, dipilih yang paling sedikit JP tak terpasang; blok dipecah bila tidak muat; sisa dilaporkan. Kegiatan rutin/ekskul/kokurikuler yang sudah ada dipertahankan.
- Tes: `test_srv_beban`, `ui88_beban`.

### 5. Setelan Mata Pelajaran — Hari & Jam, rombel, salin/tempel (Sesi 12b)
- Bentuk simpanan per jenjang + TA + semester kini amplop `{ K:{kelas:[mapel]}, rb:{kelas:[rombel]}, cfg:{hari,P} }` (`mpBebanEnv_`, `mpBebanCfg_` di server; bentuk lama berupa peta kelas tetap terbaca). `cfg` = **Hari & Jam Pelajaran** (format sama dengan `D.cfg` jadwal: `hari`, `P[{mulai,jp[],brk[],h?}]`), disanitasi server (hari valid, durasi 5–180 mnt, maks. 18 bagian/hari, maks. 5 profil jam).
- **Hari & Jam dipindah dari form jadwal ke Setelan.** Di Setelan tampil sebagai tirai (`.plbtm`) memakai ulang `plProfH` / `plDay` / `plAddAlt` dst. Caranya: saat `PL.mode=='beban'`, `PL.D` diganti objek jadwal semu (`PLB.D`, `cfg` = `PLB.C[jenjang]`); `plSync` dibungkus agar membaca `#jqmu*` ke cfg itu. Form jadwal hanya menampilkan ringkasan (`plTmInfoH`) + tombol "Atur di Setelan" dan "Terapkan ulang dari Setelan" (`plbPull`, `plbApply`; sel di luar hari/sesi baru dihapus dengan konfirmasi). Jadwal baru / ganti jenjang / ubah TA-semester pada jadwal kosong otomatis memakai cfg Setelan (`plbAuto`). Kembali dari Setelan ke form menawarkan penerapan bila berbeda (`plbReapply`).
- **Rombel per kelas** (`plbRbH`): otomatis dari Database Siswa, atau diatur manual (`rb[kelas]`): tambah, hapus (ikut dibersihkan dari pilihan rombel guru), gabungkan dari Database Siswa, kembali otomatis. Rombel Setelan ikut tersedia di daftar tambah-rombel jadwal dan ditawarkan oleh Generate.
- **Salin / Tempel**: "Salin Setelan Kelas" menyimpan klip `PLB.clip` (mapel, JP per pertemuan, guru, daftar rombel); "Tempel…" membuka modal: cara (tambahkan, mapel nama sama dilewati / ganti), isi yang ikut (guru, rombel guru yang cocok, daftar rombel), dan tujuan = kelas mana pun di jenjang mana pun. "Salin Hari & Jam ke Jenjang Lain" menyalin cfg. Simpan mengirim semua jenjang yang berubah (`plbDj`, `plbPayload`).
- Dirty dihitung dari tanda tangan data (`plbSig`) + cfg, bukan flag, sehingga tidak ada false-positive.

## Sesi 13 — Database Siswa (toolbar, export berfilter, konfirmasi import, ekspor Arsip), Database SDM (JK & Tanggal Mulai Tugas), Hak Akses (benang merah) (patch p84 + p85)

### 1. Bentuk kartu vs gaya tombol "pil"
- Pengaturan tampilan `html[data-bs=pill] button{border-radius:999px}` ikut membulatkan **kartu yang berupa `<button>`** (`button.sxc`, `.urg button.c`: kartu rekap yang dapat diklik), padahal kartu non-klik berupa `<div>`. Aturan: setiap komponen kartu/tab berbentuk `<button>` yang bukan tombol aksi harus menimpa radius dengan selektor lebih spesifik (`html[data-bs] button.sxc{border-radius:18px}`). Jangan mengandalkan `.sxc{border-radius}` saja.
- Tes: `ui89_sdmsiswa` mengatur `data-bs=pill` lalu memeriksa radius komputasi kartu.

### 2. Database SDM — kolom baru
- Header `HD.Guru` kini 11 kolom: `…, STATUS KEPEGAWAIAN, JENIS KELAMIN, TANGGAL MULAI TUGAS` (indeks 9, 10). `ensureHdr_` (kunci cache `hd8_`) menambah kolom pada sheet lama dan **memigrasi** Tanggal Mulai Tugas lama dari pengaturan Rekap Cuti (`rpGet_('tucutimt')`) ke kolom sheet bila sel masih kosong, lalu mengosongkan peta lama. `saveUser`/`importPlan_` menormalkan (`jkNorm_` → Laki-laki/Perempuan/'', `sdmTgl_` → `yyyy-MM-dd`; menerima ISO, dd/mm/yyyy, dd-mm-yyyy, serial Excel, Date) dan menolak nilai tak valid.
- Tanggal Mulai Tugas = sumber tunggal reset Cuti Tahunan (`tuPeriode_`: periode = hari jadi tanggal itu; kosong = 1 Januari). `tuMtSet` (tombol "Atur" di Rekap Cuti) menulis ke kolom Database SDM.
- UI: tombol pilihan Laki-laki / Perempuan (`jkSeg`, `jkPick`; **tombol tidak boleh membawa `data-c`**, nilai disimpan di `input[type=hidden]` bersama kolomnya, klik ulang = kosongkan); `addField`, `usView`, `usEdit` dibungkus (`usTdMap`). Template Excel menyertakan contoh kedua kolom.
- **Cuti Melahirkan khusus perempuan**: server menolak pengajuan jenis `melahirkan` bagi SDM laki-laki (`tuCutiClean_`). Klien: `tuJL(nik)` dipakai `tuSpec` (formulir II & V), `tuJkSync()` menyembunyikan tombol jenis & kolom catatan saat memilih SDM laki-laki dan mereset jenis; Rekap Cuti (tabel, kartu, ekspor) menampilkan "—"/tanpa chip. Jenis kelamin kosong = tidak dibatasi.

### 3. Data Siswa — toolbar gabungan & export berfilter
- Dua bar lama (`#ufl` TA/Status dan `#usfb` Jenjang/Kelas/Rombel) + bar export `.uxb` diganti satu toolbar `.sdb#usfb`: header marun (penghitung "Menampilkan N dari M siswa", Reset), chip jenjang berhitung, select Tahun Ajaran / Status / Kelas / Rombel, dan strip export berisi cakupan + tombol **Word, PDF, Excel (BNBA), Print, JPG** (`usxOut`). Nama fungsi lama (`usFj/usFk/usFv/usFr/usFRender`, `usFset`, `usRedraw`) dipertahankan; `usRedraw` untuk Siswa merender ulang toolbar, `usRows` memperbarui penghitung/tombol (`sdbUpd`).
- Cakupan export = filter tabel (Jenjang • Kelas • Rombel + TA + Status + pencarian). Bila jenjang/kelas/rombel dipilih, blok rekap keseluruhan dibuang dari dokumen dan sub-judul/nama berkas memuat cakupan (`usxFnS`, `sdbClsTxt`). Hasil 0 baris → tombol nonaktif + peringatan.
- Selektor tombol chip/export memakai `.sdb button.sdbp` (spesifisitas melebihi `html[data-bs=…] button`) agar tidak ditimpa gaya tombol global.

### 4. Import Excel — konfirmasi dulu, data lain tidak terhapus
- Server: `importPlan_(g,tipe,rows,dbid)` (tanpa menulis) → item `tambah | ubah | sama | lewati`; sel kosong pada file mempertahankan isian lama, PASSWORD disamarkan, DOKUMEN KK tidak diimpor, NIS/NIK ganda dalam file dilewati, Staf non-Super Admin tidak dapat menimpa SDM yang sudah ada. `importPreview` (baca saja → `RDONLY`, entri peta progres) mengembalikan ringkasan + daftar (dibatasi 300/300/100/200); `importUsers` menjalankan rencana yang sama.
- Klien `imp(t,inp)`: baca file → `importPreview` → popup `.mdl.sdi` (kartu `sxCard` Total/Baru/Ditimpa/Sama/Dilewati, peringatan kuning bila ada yang ditimpa, tabel "DITIMPA" dengan chip isian lama (dicoret) → baru, tabel Baru, tabel Dilewati + alasan) → tombol "Lanjutkan Import (Tambah x • Timpa y)" memanggil `importUsers`. Tidak ada yang berubah → hanya tombol Tutup. Lebar modal `width:100%` (bukan `96vw`, karena `.ov` memiliki padding).
- Tes: `test_srv_sdm` (server, 22 uji), `ui89_sdmsiswa` (alur popup, batal, konfirmasi).

### 5. Arsip — filter status + export
- `arsOpen` dibangun ulang: chip status berhitung (Semua/Lulus/Pindah/Mutasi/Dikeluarkan atau status SDM), pencarian digabung filter status (`ARS={L,st,q}`, `arsRows()` hanya menggambar ulang tbody sehingga fokus input tetap), strip export JPG/Word/PDF/Excel/Print (`arsOut` → `xdOut`) sesuai filter. `getArsipList` kini menyertakan `d` (Siswa: nisn, jenjang, kelas, rombel, TA, alamat; SDM: jabatan, NIP, status kepegawaian, JK, mulai tugas).

### 6. Hak Akses Jabatan — mind map benang merah (p85)
- Markup baris: `hkxm` (batang Sub Tab berlanjut), `hkxk` (punya turunan), `hkxq` (turunan berikutnya ada), titik awal `<i class=hkxsd>`. Garis = batang vertikal (`td:first-child:before/:after`) + cabang mendatar `.hkxel/.hkxel2` yang **berawal dan berakhir titik** (titik awal terisi di bawah tombol lipat/label, titik akhir cincin di ujung cabang). Tab Utama = baris header marun penuh (teks putih, strip emas di kiri), Sub Tab = kapsul putih bergaris marun (garis rose), Turunan = kapsul amber putus-putus (garis amber). Legenda struktur `.hkxtl`. Posisi memakai variabel `--t2/--t3`.
- Tes `ui87_sk` memakai `.hkxel2,.hkxel` untuk pemeriksaan tumpang tindih.

### 7. Tombol export seragam (p86)
- Semua tombol export (JPG / PDF / Word / Excel / Print) di seluruh tab memakai satu gaya: gradasi berwarna per jenis (Word biru, PDF merah, Excel hijau, JPG amber, Print abu-baja), teks putih, **lencana huruf** (`.xbi`: J, P, W, X; ikon printer untuk Print), sudut 12px (10px / tinggi 30 untuk tombol kecil `.sm` atau di dalam tabel = `.xbs`), bayangan lembut. Animasi sederhana: hover = naik 2px + lencana "pop"; klik = menekan (scale .95). **Dilarang memakai efek kilau/sheen berbasis `::after` + `overflow:hidden`** (pernah dicoba dan bermasalah: kilau tampak di luar tombol / menempel di pinggir saat kursor diam) — jangan ditambahkan kembali; seluruhnya di dalam `@media (prefers-reduced-motion:no-preference)`.
- Pemasangan **otomatis** oleh `xbDec` (MutationObserver sudah ada): tombol dikenali dari teks (`xbKind`: JPG/PDF/Word/Docx/Excel/Xlsx/Print/Cetak, termasuk "Unduh PDF", "Download Excel", "Cetak Semua (PDF)", "Print Absensi Kelas"; kata Impor/Template/Unggah/Pilih/Tampilkan/Kartu dikecualikan) atau dari kelas `.jxe .jx-*` buatan `jmBtns` dsb., diberi kelas `jxe jx-<jenis>` dan lencana. Kode fitur baru cukup menulis `<button>` berlabel biasa ("Word", "PDF", …) — tidak perlu kelas khusus. Tombol di dalam `.modal/.mdl/header/.toast` tidak disentuh.
- **Print selalu paling kanan**: `xbOrder` memindahkan tombol Print ke sesudah tombol export terakhir dalam wadah yang sama (idempoten, tidak memicu loop mutasi). Bila membuat deretan tombol export baru dengan kelas sendiri, urutkan Print terakhir (`sdbBtns` di Data Siswa/Arsip: Word, PDF, Excel, JPG, Print).
- Spesifisitas: selektor `html button.jxe.jx-pdf{…!important}` agar tidak kalah oleh gaya tombol global `html[data-bs=…] button`; wadah tanpa `gap` diberi kelas `.xbm` (margin kanan/bawah). Tes: `ui90_xbtn` (22 uji).

### 8. Pilihan Jenis Kelamin (Database SDM)
- `jkSeg()`: dua tombol `.sdjb` dalam `.sdjk` (grid `repeat(auto-fit,minmax(125px,1fr))` — otomatis bertumpuk bila wadah sempit), tiap tombol berisi lencana lingkaran `.sdjg` (♂ biru / ♀ pink) + teks; terpilih = gradasi biru / pink + centang. Di sel tabel edit (`#utb td`) bertumpuk vertikal, tinggi 32, tanpa centang, sel `min-width:134px`; di form Tambah (≥700px) field memakai `grid-column:span 2`. Selektor `html .sdjk button.sdjb` agar menang atas gaya tombol global (pil/flat). Teks tidak boleh dipaksa `nowrap` pada wadah yang lebih sempit dari isi tanpa `min-width` sel — itulah penyebab tumpang tindih sebelumnya. Tes: `ui89_sdmsiswa` (rect tidak beririsan, tidak terpotong).

---

## Sesi 14 — Tugas Tambahan, Hak Akses (Jabatan / Tugas Tambahan / Keduanya), export seragam diperluas

### 1. Kolom TUGAS TAMBAHAN (Database SDM)
- `HD.Guru` kini **12 kolom**; kolom baru `TUGAS TAMBAHAN` ada di indeks **11** (ujung sheet, supaya indeks lama 0–10 tidak bergeser). Di layar, kolomnya **dipindah tepat di sebelah JABATAN** oleh `ttMove()` (dipanggil setelah `usRows`); simpan/tambah membaca urutan dari `data-c` (`ttRec`), bukan urutan elemen — jangan kembali ke `map(e => e.value)` berurutan.
- Nilai disimpan sebagai teks dipisah koma (`Staf Humas, Staf Sarpras`). Pilihan bawaan `TT_OPT_` = Staf Kurikulum, Staf Kesiswaan, Staf Sarpras, Staf Humas (Setting `TUGAS TAMBAHAN LAIN` disiapkan untuk tambahan). Server: `ttList_`, `ttCanon_`, `ttFix_(g, jabatan, TT baru, TT lama, strict)` dipakai `saveUser` dan `importPlan_`.
- **Migrasi otomatis** di `ensureHdr_` (kunci cache `hd9_`, dijalankan sekali saat kolom belum ada; juga dipicu `loginGuru`): JABATAN bernama staf → `Guru`, nama staf pindah ke TUGAS TAMBAHAN; jabatan buatan sendiri yang bernama staf dibersihkan dari `JABATAN LAIN`. Jabatan staf yang diketik/diimpor sesudahnya dinormalkan oleh `ttFix_`.
- Aturan: **hanya Super Admin yang dapat memberi / mencabut Staf Kurikulum** (tombolnya terkunci `.lk` bagi yang lain, server juga menolak). Tugas tambahan lain boleh diatur Staf Kurikulum.
- `gAuth0_` mengembalikan `tt` (array); `sa` = jabatan DI `JAB_STAF_` **atau** TT berisi Staf Kurikulum. `srcOK_` / `srcOK()` benar bila punya TT. Dashboard & Profil menampilkan "Jabatan • Tugas tambahan" (`ttLabel`). `getIdentity` mengirim `tt` (→ `sc.tt`).
- UI: `ttSeg(v)` (tombol centang ganda `.ttxb`, **tanpa `data-c`**; nilai di `input[type=hidden]` bersama kolomnya), chip tampil `ttChips`, filter "Tugas Tambahan" di toolbar SDM (`UFL.tt`), dropdown JABATAN tidak lagi memuat 4 nama staf (`jabOpt` wrapper), Template Excel memuat contoh, kolom Arsip SDM ikut.

### 2. Hak Akses: kelola per Jabatan, Tugas Tambahan, atau Keduanya
- Matriks (Setting `HAK AKSES`) tetap satu JSON; kunci jabatan = nama jabatan, kunci tugas tambahan = **`tt:<nama>`** (regex `hakSet` kini mengizinkan `:`). Kunci lama bernama staf (mis. `Staf Kesiswaan`) tetap dipakai sebagai cadangan bila `tt:` belum diatur.
- `hkRole_(g, nama, isTT, cfg)` + `hkAttach0_`: **hak akhir = gabungan (union per aksi v/a/e/d)** hak jabatan + hak semua TT. Bawaan TT: Staf Kurikulum = hak penuh (seperti Staf Kurikulum lama), Staf Humas = tab Humas, lainnya kosong (jabatan Guru tetap memberi hak dasar). Bawaan jabatan dihitung dari jabatan itu saja (bukan dari TT).
- UI (`HKM` = `jab|tt|both`): segmented "Kelola berdasarkan" `.hkmd` di atas `.hkbar`; mode Keduanya memakai `<optgroup>` Jabatan / Tugas Tambahan dalam `#hkj`; `hakJabs/hkOptHtml/hkMode/hakRow` (kunci `tt:` jatuh ke kunci lama lalu bawaan). Mind map p85 tidak berubah.

### 3. Export Data SDM
- Bar `.sdb#sdmx` di atas tabel (header penghitung + cakupan filter + tombol `sdbBtns('sdmOut',1)`: Word, PDF, Excel, JPG, **Print paling kanan**). `sdmRows()` = `usFilter()` (kategori, jabatan, tugas tambahan, status, status kepegawaian, pencarian), dokumen `sdmDoc()` memakai `xdOut` (landscape, tanpa PASSWORD/FOTO), nama berkas memuat filter.

### 4. Tombol export seragam — cakupan baru (p86 diperluas)
- Penyebab bug Penanganan Kasus: `.bkex button{…!important}` (grid 5 kolom, ikon di atas teks) menimpa gaya baku; aturan dihapus, `bkExp` kini memakai `jxe jx-*` + `xbBadge` (urutan Word, PDF, Excel, JPG, Print).
- `xbKind` mengenali jenis baru: **zip** (ikon `dkZip`, ungu), **dl** = "Download/Unduh …" umum (ikon download, biru-baja), **view** = "Lihat laporan/rekap/hasil" (ikon chart, indigo), **sheet** = "Spreadsheet/Buka Spreadsheet" (ikon sheet, teal). Peta ikon `XBI`, daftar `XBL`; bila membuat jenis baru tambahkan ke `xbKind`, `XBI/XBL`, dan gradasi `html button.jxe.jx-<jenis>`.
- `xbDec` kini **juga memasang gaya di dalam jendela modal** (dulu `.mdl` dikecualikan, sehingga "Detail Laporan Siswa" tidak berubah); yang tetap dikecualikan: `.cdp,.toast,header,.cdl-chip,.mb,.sdif`.
- Selektor dasar digandakan dengan `html #app button.jxe…` agar tidak kalah oleh aturan kontekstual (mis. `.lpa .rr button[onclick^="lap("]{…!important}`).
- Humas: tombol ZIP pada daftar kegiatan (`jxe jx-zip xbs`, berlabel "ZIP"), penampil gelap `.dvx` (`#dvxzp` ZIP, `#dvxdl` Unduh) bergradasi lewat `html .dvx .dvxb.jxe`, ikon unduh per berkas (`.dvxtd`, `.dkxdl`) bergradasi biru-baja.

### 5. Tes
- `test_srv_tt` (server: normalisasi TT, aturan Staf Kurikulum, union hak akses, migrasi `ensureHdr_`), `ui91_tt` (kolom/chip/pilihan ganda/simpan urut kolom/filter/export SDM, 1280 & 390), `ui92_hak` (mode Jabatan/TT/Keduanya, simpan kunci `tt:`), `ui93_bk` (semua tombol export Penanganan Kasus), `ui94_cbt` (baris rombel CBT, modal detail siswa, ZIP & penampil Humas).

## Sesi 15 — Daftar Tugas Tambahan (tab Sekolah) & Jadwal Piket Guru (Rencana Pembelajaran)

### 1. Daftar Tugas Tambahan (p88)
- Kotak `#ttbox` (kelas `ttb`) tepat di bawah "Daftar Jabatan SDM" (`jabBox` dibungkus) dan di atas Hak Akses Jabatan. Kartu bawaan (Staf Kurikulum/Kesiswaan/Sarpras/Humas) terkunci berikon gembok; kartu buatan sekolah berikon bintang + tombol hapus; setiap kartu menampilkan jumlah SDM pemakai (dari `ttInfo`).
- Server: `ttSet(u,p,list)` (hanya Staf Kurikulum / Super Admin; regex nama `^[\w .\/&'-]+$`, maks. 40 huruf dan 30 daftar; nama bawaan & duplikat dilewati; **tidak boleh menghapus tugas yang masih dipakai SDM**, pesan menyebut jumlahnya) menyimpan JSON di Setting `TUGAS TAMBAHAN LAIN`; `ttInfo` (baca saja, di `RDONLY`) = `{base, extra, use}`.
- Setelah simpan, `sc.tt` diperbarui dan semua pilihan `.ttxs` yang terbuka (formulir Tambah / Edit SDM, filter) digambar ulang tanpa mengubah nilai terpilih. Tombol `+ Tambah` (kelas `ttxa`, bukan `ttxb`) juga ada di pilihan Tugas Tambahan Data SDM bagi yang berhak; tugas baru langsung terpilih.

### 2. Jadwal Piket Guru — sub tab `rpt` (p89)
- Sub tab keenam Rencana Pembelajaran (`RPSUB`, `RPVIEW.rpt='piket'`, `RPHEAD.piket`). **Hak aksesnya mandiri**: kunci `rpt` ada di `HK_TABS_`, `HK_NEW_`, `HK_PERS_` dan `HK_OPEN_` (terbuka bagi semua jabatan secara bawaan), TIDAK ada di `HK_SUBP_` (tidak mewarisi hak `rp`). `hkAttach_` menghapus `rpt` bila Rencana Pembelajaran belum diaktifkan (non-Ultra Admin). Di klien `hkTabs` menyisipkan `rpt` walau pengguna tidak punya hak `rp` (grup Rencana Pembelajaran hanya berisi Jadwal Piket Guru), dan `hakRow` menampilkan `rpt` = `vaed` bila matriks lama belum memuatnya.
- Data: sheet `Jadwal Piket` (`JadwalPiket`: ID, JENJANG, TAHUN AJARAN, SEMESTER, NAMA, JSON, DIUBAH, NIK PEMBUAT, NAMA PEMBUAT); JSON `{mulai, selesai, hari[], n{hari:jumlah}, libur[], adil, G:[[nik,nama]], D:{tanggal:[indeks G]}}`.
- Server (awalan `pkt`, tidak terkena `rpPolicy_`): `pktInfo` (pool guru aktif yang mengajar di jenjang itu, beban jam per hari dari `JadwalMapel`, guru lain, saran libur dari Kalender Akademik yang meniadakan KBM), `pktList`, `pktGen` (hanya menghitung, tidak menulis), `pktSave`, `pktDel`. Siapa boleh: Staf Kurikulum / Super Admin / Ultra Admin untuk semua jenjang; guru hanya untuk jenjang tempat ia tercatat mengajar (`pktOK_`).
- **Algoritma `pktSolve_`**: kuota tiap guru = `floor(S/P)` atau `+1` (sisa untuk guru yang paling longgar) → aliran biaya minimum (guru→tanggal kapasitas 1, biaya = jam mengajar guru pada hari itu × 100) sehingga bentrok minimum dan guru bebas dipilih lebih dulu; bila terpaksa, guru dengan jam mengajar paling sedikit. Lalu perapian deterministik (tukar penugasan tanpa menaikkan biaya bentrok) untuk menjauhkan tanggal berurutan dan menyeimbangkan hari. Opsi "Sesuaikan tanggal akhir" memilih tanggal akhir (maks. ±3 minggu) agar total penugasan habis dibagi jumlah guru → jumlah piket persis sama.
- UI (awalan CSS `pkx`): daftar jadwal berupa kartu + `sxCard` ringkasan; editor: pengaturan (jenjang, TA, semester, mulai, 1/2/3 bulan atau kustom, hari piket, jumlah guru per hari 1–6 + per hari, tanggal libur), chip guru peserta, tombol buat otomatis → kartu ringkasan (hari, penugasan, piket per guru, bentrok), lencana keadilan, grafik `dbdHBar`, daftar harian per bulan yang dapat diedit (cabut ✕, tambah +, tiadakan tanggal, tambah tanggal; bentrok dihitung ulang langsung, chip kuning "N jam"), rekap per guru, simpan (konfirmasi bila masih ada bentrok), bar export `sdbBtns('pkOut',1)` (Word, PDF, Excel, JPG, Print paling kanan). Dialog konfirmasi bentrok muncul otomatis setelah pembuatan bila ada.

### 3. Tes
- `test_srv_pkt` (23: jadwal/bentrok/adil/3 guru/libur/izin/kecepatan), `test_srv_tt2` (9: aturan `ttSet`/`ttInfo`), `ui95_ttbox` (26), `ui96_pkt` (48), `ui97_pktnav` (12: grup menu, matriks hak akses, urutan kotak). Semuanya di `runall.sh`.
