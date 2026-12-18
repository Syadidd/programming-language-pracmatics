PROYEK DOMAIN-SPECIFIC LANGUAGE (DSL)

## 1. Identitas Proyek
- Nama DSL: Rust Code Formatting Validator DSL
- Nama Kelompok: 13
- Anggota Kelompok:
  1. Fidella Rafida Ariani_251524100
  2. Syadida Tsaqifa Nada_251524123
- Kelas: 2D
- Topik DSL: Validasi format kode Rust (indentasi, panjang baris, penggunaan whitespace)


## 2. Latar Belakang dan Tujuan
Konsistensi format kode memudahkan pembacaan dan peninjauan kode (code review).
Pemeriksaan format secara manual melelahkan dan rawan terlewat.

Tujuan proyek ini adalah membangun DSL berbasis Python dan Lark yang memvalidasi apakah sebuah berkas kode Rust memenuhi tiga aturan format:
1. Konsistensi indentasi,
2. Panjang baris maksimum,
3. Penggunaan whitespace (spasi dan tab).

Ruang lingkup: proyek ini hanya melaporkan pelanggaran. Proyek ini tidak
memformat ulang atau memperbaiki kode secara otomatis.


## 3. Praktik atau Standar Acuan
- Nama standar/praktik: Rust Style Guide (default Rust style)
- Sumber referensi: https://doc.rust-lang.org/style-guide/ (diakses 18 Desember 2026)
- Ketentuan yang digunakan (kutipan asli dari bagian "Formatting conventions"):

| ID | Ketentuan (kutipan) | Bagian di Style Guide |
|---|---|---|
| IND-001 | "Each level of indentation must be 4 spaces (that is, all indentation outside of string literals and comments must be a multiple of 4)." | Indentation and line width |
| WS-001 | "Use spaces, not tabs." | Indentation and line width |
| LEN-001 | "The maximum width for a line is 100 characters." | Indentation and line width |
| WS-002 | "Do not include trailing whitespace on the end of any line. This includes blank lines, comment lines, code lines, and string literals." | Trailing whitespace |
| WS-003 | "Separate items and statements by either zero or one blank lines (i.e., one or two newlines)." | Blank lines |

- Alasan pemilihan acuan: Rust Style Guide adalah panduan gaya resmi proyek Rust,
  memuat ketentuan yang terukur untuk ketiga aspek ruang lingkup DSL
  (indentasi, panjang baris, whitespace), dan dapat diverifikasi di sumber publik.

### 3.1 Praktik di Dunia Industri

| Praktik | Penjelasan | Sumber |
|---|---|---|
| rustfmt | Alat pemformat kode Rust sesuai panduan gaya. Dikonfigurasi lewat `rustfmt.toml` atau `.rustfmt.toml`. | [1] |
| Mode `--check` di CI | `cargo fmt --all -- --check` keluar dengan kode 0 jika tidak ada perubahan format, dan 1 jika ada. Perbedaan dicetak tanpa mengubah file. | [1] |
| GitHub Action rustfmt | Menjalankan `cargo fmt --all` dan melaporkan perbedaan format sebagai anotasi. | [3] |
| `tidy` (rust-lang/rust) | Memeriksa per baris: panjang baris (100 karakter, pada file non-Rust), tab, trailing whitespace, karakter CR. File Rust dikecualikan dari cek panjang baris karena rustfmt sudah diterapkan. Pesan berformat `file:baris: pesan`. Dapat dimatikan per aturan dengan `// ignore-tidy-CHECK-NAME`. | [4] |
| Default rustfmt | `max_width` = 100, `hard_tabs` = false, `tab_spaces` = 4 (menurut dokumentasi rustfmt-nightly 1.3.1; perlu dicek ulang terhadap versi terbaru). | [2] |

Keterkaitan dengan proyek ini:
- Validator ini meniru prinsip mode `--check`: hanya memeriksa dan melaporkan,
  tidak mengubah berkas, dan mengembalikan exit code.
- Jenis pemeriksaannya (tab, trailing whitespace, panjang baris) sejenis dengan `tidy`,
  dan format laporan `file:baris` mengikuti praktik tersebut.
- Perbedaan: rustfmt mem-parsing seluruh bahasa Rust, sedangkan DSL ini hanya
  menganalisis struktur baris teks.

### 3.2 Ruang Lingkup, Prinsip, dan Alasan Pemilihan Acuan

**Ruang lingkup acuan.** Rust Style Guide mendefinisikan *default Rust style* dan
merekomendasikan agar developer dan tool mengikutinya. Panduan ini tidak melarang
gaya non-default. Karena itu, validator ini memeriksa kepatuhan terhadap
**gaya default**, bukan kebenaran mutlak sebuah format.

**Prinsip (bagian "Motivation" pada Style Guide).**
1. Pemformatan kode adalah pekerjaan mekanis yang memakan waktu dan tenaga mental.
2. Dengan mengikuti panduan gaya yang mapan, programmer tidak perlu menyusun aturan
   gaya ad hoc maupun berdebat soal gaya dengan programmer lain.
3. Manusia memahami informasi lewat pencocokan pola, sehingga format yang seragam
   mengurangi usaha untuk memahami proyek baru.

Prinsip ini sejalan dengan tujuan proyek: pemeriksaan format yang dapat diulang
dan objektif, bukan berdasarkan selera.

**Ketentuan yang diambil dan alasan pembatasan.** Dari ketentuan pada Style Guide,
proyek ini mengambil lima ketentuan (IND-001, WS-001, LEN-001, WS-002, WS-003)
karena ketentuan tersebut:
(a) langsung termasuk tiga aspek ruang lingkup proyek (indentasi, panjang baris,
whitespace), dan (b) dapat diperiksa secara deterministik per baris tanpa parser
Rust lengkap. Ketentuan lain (mis. urutan item, format ekspresi dan tipe) di luar
ruang lingkup.

**Alasan memilih Style Guide, bukan hanya rustfmt.** rustfmt menggunakan Style Guide
sebagai acuan gaya default. Merujuk ke Style Guide berarti merujuk ke sumber
ketentuan, sedangkan rustfmt adalah alat yang menerapkannya. Praktik industri
(`cargo fmt --check`, `tidy`) dibahas pada 3.1 sebagai pembanding cara pemeriksaan.

**Ketertelusuran acuan → grammar → aturan → pengujian.**

| Ketentuan Style Guide | Elemen grammar | Aturan | Test case |
|---|---|---|---|
| 4 spasi per level indentasi | `INDENT` | IND-001 | `invalid_indent_3_spaces.rs`, `valid_basic.rs` |
| Gunakan spasi, bukan tab | `INDENT` | WS-001 | `invalid_indent_tab.rs` |
| Lebar baris maksimal 100 karakter | `INDENT` + `CODE` + `PAD` | LEN-001 | `valid_line_100.rs`, `invalid_line_101.rs` |
| Tanpa trailing whitespace | `PAD` | WS-002 | `invalid_trailing_space.rs`, `invalid_blank_with_spaces.rs` |
| Nol atau satu baris kosong | urutan `blank_line` | WS-003 | `valid_single_blank.rs`, `invalid_two_blank_lines.rs` |


## 4. Rancangan DSL
- Karakteristik: DSL validasi bersifat deklaratif. Masukannya teks kode Rust,
  keluarannya laporan pelanggaran.
- Pengguna: pengembang atau mahasiswa yang ingin memeriksa format berkas `.rs`.
- Ruang lingkup: hanya tiga aspek pada ruang lingkup proyek (indentasi,
  panjang baris, whitespace). DSL ini bukan parser Rust lengkap.
- Alur kerja:
  1. `main.py` membaca berkas `.rs` (UTF-8). Jika teks tidak diakhiri newline,
     `\n` ditambahkan di memori agar sesuai grammar. Nomor baris tidak berubah.
  2. Lark (LALR) mem-parsing teks dengan `grammar.lark` menjadi pohon baris.
  3. Transformer mengubah pohon menjadi daftar catatan per baris.
  4. Semantic analyzer memeriksa lima aturan pada daftar tersebut.
  5. Pelanggaran dicetak terurut, lalu program keluar dengan exit code.


## 5. Grammar DSL
Berkas: `grammar.lark` (folder proyek). Dibaca oleh `main.py`.

```lark
start: line*
line: blank_line | content_line
blank_line: PAD? EOL
content_line: INDENT? CODE PAD? EOL

INDENT: /[ \t]+(?=[^ \t\r\n])/
CODE: /[^ \t\r\n](?:[^\r\n]*[^ \t\r\n])?/
PAD: /[ \t]+(?=\r?\n)/
EOL: /\r?\n/
```

Penjelasan token:

| Token | Arti | Aturan yang memakainya |
|---|---|---|
| `INDENT` | Spasi/tab di awal baris yang **diikuti isi kode** | IND-001, WS-001 |
| `CODE` | Isi baris dari karakter non-whitespace pertama sampai terakhir (spasi di tengah ikut) | LEN-001 |
| `PAD` | Spasi/tab yang **diikuti akhir baris**: spasi sisa pada baris kode, atau isi baris kosong berspasi | WS-002 |
| `EOL` | Akhir baris, `\n` atau `\r\n` | penomoran baris |
| `blank_line` | Baris tanpa isi (kosong atau hanya whitespace) | WS-003 |

Catatan rancangan:
- `INDENT` dan `PAD` memakai karakter yang sama (spasi/tab). Keduanya dibedakan
  oleh lookahead, yaitu apa yang mengikuti whitespace tersebut, sehingga tidak ambigu.
- Terminal tidak boleh bernilai kosong (zero-width) pada Lark, karena itu indentasi
  dibuat opsional lewat `INDENT?`, bukan dengan pola `*`.
- Isolated `\r` (tanpa `\n`) tidak dikenali grammar dan menghasilkan error parsing.
- Grammar hanya memisahkan struktur baris. Benar/salah ditentukan pada bagian 6.


## 6. Rules dan Semantic Analysis

### 6.1 Definisi atribut per baris
Setelah parsing, setiap baris diubah menjadi catatan dengan atribut berikut.

| Atribut | Definisi |
|---|---|
| `no` | Nomor baris (mulai 1), diambil dari posisi token |
| `jenis` | `blank` jika baris hanya EOL atau whitespace + EOL, selain itu `content` |
| `indent` | Teks token `INDENT` (kosong jika tidak ada) |
| `kode` | Teks token `CODE` |
| `pad` | Teks token `PAD` (kosong jika tidak ada) |
| `panjang` | `len(indent) + len(kode) + len(pad)` untuk baris content, atau `len(pad)` untuk baris blank. Satuan: karakter (code point), tidak termasuk EOL, dan tab dihitung 1 karakter |

### 6.2 Aturan validasi

| ID | Aturan | Kondisi pelanggaran (tepat) | Berlaku pada | Contoh melanggar | Contoh sah |
|---|---|---|---|---|---|
| IND-001 | Indentasi kelipatan 4 spasi | `indent` tidak kosong, **tidak** mengandung tab, dan `len(indent) % 4 != 0` | Baris content | 3 atau 5 spasi di awal | 0, 4, atau 8 spasi |
| WS-001 | Tidak memakai tab untuk indentasi | `indent` mengandung `\t` | Baris content | satu tab di awal baris | indentasi spasi |
| LEN-001 | Maksimum 100 karakter | `panjang > 100` | Semua baris | baris 101 karakter | baris tepat 100 |
| WS-002 | Tanpa trailing whitespace | `pad` tidak kosong | Baris content dan blank | `let x = 1;␠␠` atau baris kosong berisi spasi | baris tanpa spasi sisa |
| WS-003 | Maks. satu baris kosong berurutan | pada deretan baris `blank` berurutan, baris ke-2 dalam deretan itu | Deretan baris blank | dua atau lebih baris kosong berurutan | satu baris kosong |

Keputusan desain kelompok (bukan kutipan Style Guide):
1. Jika `indent` mengandung tab, hanya WS-001 yang dilaporkan, bukan IND-001 juga.
2. WS-001 hanya memeriksa tab pada indentasi, sesuai letaknya di Style Guide
   (bagian Indentation). Tab di tengah baris tidak dilaporkan. Catatan industri:
   `tidy` melarang tab di mana saja [4].
3. WS-003: satu laporan per deretan baris kosong, pada baris kosong kedua,
   meskipun deretannya lebih dari dua. Baris kosong berisi spasi tetap dihitung
   sebagai baris kosong, dan sekaligus kena WS-002.
4. Baris kosong di awal atau akhir file tidak diperiksa WS-003 secara khusus.
5. Baris blank tidak diperiksa IND-001 karena tidak memiliki isi kode.
6. Baris komentar `//` diperiksa indentasinya seperti baris kode biasa.
7. File berakhiran CRLF dianggap valid. Karakter CR tidak dilarang (berbeda dengan `tidy`).
8. Panjang dihitung dalam code point Unicode. Belum diverifikasi apakah rustfmt
   menghitung lebar dengan cara yang sama.
9. Semua pelanggaran berstatus error.

### 6.3 Tahapan Semantic Analysis
1. **Pra-pemrosesan.** Baca berkas. Jika tidak diakhiri `\n`, tambahkan `\n`.
2. **Parsing.** Lark LALR dengan `grammar.lark`. Jika ada karakter yang tidak
   dikenal grammar (misalnya `\r` terpisah), laporkan error parsing dan keluar dengan kode 2.
3. **Transformasi.** Transformer mengubah tiap `blank_line` / `content_line`
   menjadi catatan sesuai 6.1.
4. **Pemeriksaan.** Telusuri catatan berurutan dengan penghitung `deret_blank = 0`:

```
untuk setiap baris b:
    jika b.jenis == content:
        jika "\t" ada di b.indent:                    laporkan WS-001
        sebaliknya jika b.indent tidak kosong
             dan len(b.indent) % 4 != 0:              laporkan IND-001
    jika b.panjang > 100:                             laporkan LEN-001
    jika b.pad tidak kosong:                          laporkan WS-002
    jika b.jenis == blank: deret_blank += 1
    sebaliknya:            deret_blank = 0
    jika deret_blank == 2:                            laporkan WS-003
```

5. **Pelaporan.** Urutkan pelanggaran berdasarkan (nomor baris, ID aturan).
   Format: `<berkas>:<baris> [<ID>] <pesan>`. Exit code 0 = valid,
   1 = ada pelanggaran, 2 = berkas tidak dapat diproses.

### 6.4 Hubungan grammar, aturan, dan acuan

| Elemen grammar | Aturan | Ketentuan Style Guide |
|---|---|---|
| `INDENT` | IND-001, WS-001 | Indentation (kelipatan 4, bukan tab) |
| `CODE` + `INDENT` + `PAD` | LEN-001 | Line width (100 karakter) |
| `PAD` | WS-002 | Trailing whitespace |
| urutan `blank_line` | WS-003 | Blank lines |

### 6.5 Nilai batas yang menjadi dasar test case

| Kasus | Hasil yang diharapkan |
|---|---|
| Indentasi 0, 4, 8 spasi | sah |
| Indentasi 3 atau 5 spasi | IND-001 |
| Indentasi tab | WS-001 saja |
| Panjang 100 / 101 karakter | sah / LEN-001 |
| 1 / 2 / 3 baris kosong berurutan | sah / WS-003 / WS-003 (satu laporan) |
| Baris kosong berisi spasi | WS-002 |


## 7. Implementasi
Status: belum diimplementasikan.
Cara menjalankan:


## 8. Pengujian
Sertakan test cases yang valid dan tidak valid beserta hasil pengujiannya.


## 9. Kesimpulan
Jelaskan hasil dan keterbatasan DSL yang dikembangkan.


## 10. Referensi

| No | Referensi | Dipakai untuk |
|---|---|---|
| 1 | rustfmt. *README*. https://rust.googlesource.com/rustfmt/+show/refs/heads/main/README.md (diakses 18 Desember 2026) | Praktik industri: rustfmt, `--check`, exit code, berkas konfigurasi |
| 2 | rustfmt. *Configurations.md* (rustfmt-nightly 1.3.1). https://docs.rs/crate/rustfmt-nightly/1.3.1/source/Configurations.md (diakses 18 Desember 2026) | Nilai default `max_width`, `hard_tabs`, `tab_spaces` |
| 3 | actions-rust-lang. *rustfmt* (GitHub Action). https://github.com/actions-rust-lang/rustfmt (diakses 18 Desember 2026) | Praktik industri: pengecekan format di CI |
| 4 | The Rust Project Developers. *tidy: style.rs*. https://doc.rust-lang.org/stable/nightly-rustc/src/tidy/style.rs.html (diakses 18 Desember 2026) | Praktik industri: pemeriksaan tab, trailing whitespace, panjang baris |
| 5 | The Rust Project Developers. *Rust Style Guide*. https://doc.rust-lang.org/style-guide/ (diakses 18 Desember 2026) | **Sumber utama** ketentuan aturan |
| 6 | Lark Parser. *Grammar Reference*. https://lark-parser.readthedocs.io/en/stable/grammar.html (diakses 18 Desember 2026) | Penulisan grammar: terminal, regex, prioritas |
| 7 | Lark Parser. *API Reference*. https://lark-parser.readthedocs.io/en/latest/classes.html (diakses 18 Desember 2026) | API Lark: parser, Transformer |
| 8 | Rahil Jumiyani. *programming-language-pragmatics*. https://github.com/rahiljumiyani/programming-language-pragmatics | Ketentuan proyek dan pengumpulan |


## Panduan Proyek DSL
1. [Buka Template Proyek DSL](templates/README.md)
2. [Buka Dokumentasi Perkuliahan](docs/README.md)
3. [Buka Folder Pengumpulan Proyek](dsl-projects/)

