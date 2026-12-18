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
- Sumber referensi: https://doc.rust-lang.org/style-guide/
- Ketentuan yang digunakan (kutipan asli dari bagian "Formatting conventions"):
  | ID | Ketentuan (kutipan) | Bagian di Style Guide |
|---|---|---|
| IND-001 | "Each level of indentation must be 4 spaces (that is, all indentation outside of string literals and comments must be a multiple of 4)." | Indentation and line width |
| WS-001 | "Use spaces, not tabs." | Indentation and line width |
| LEN-001 | "The maximum width for a line is 100 characters." | Indentation and line width |
| WS-002 | "Do not include trailing whitespace on the end of any line. This includes blank lines, comment lines, code lines, and string literals." | Trailing whitespace |
| WS-003 | "Separate items and statements by either zero or one blank lines (i.e., one or two newlines)." | Blank lines |
- Alasan pemilihan acuan: Rust Style Guide adalah panduan gaya resmi proyek Rust,
  memuat ketentuan yang terukur untuk ketiga aspek yang menjadi ruang lingkup DSL,
  dan dapat diverifikasi di sumber publik.

## 4. Rancangan DSL
- Karakteristik: DSL validasi bersifat deklaratif. Masukannya teks kode Rust,
  keluarannya laporan pelanggaran.
- Pengguna: pengembang atau mahasiswa yang ingin memeriksa format berkas `.rs`.
- Ruang lingkup: hanya tiga aspek pada ruang lingkup proyek (indentasi,
  panjang baris, whitespace). DSL ini bukan parser Rust lengkap.
- Alur kerja:
  1. `main.py` membaca berkas `.rs`.
  2. Lark mem-parsing berkas dengan `grammar.lark` menjadi pohon baris.
  3. Semantic analyzer menelusuri pohon dan mengecek aturan per baris.
  4. Pelanggaran dilaporkan beserta nomor baris dan ID aturan.

## 5. Grammar DSL
Rancangan grammar (notasi EBNF informal). Penerjemahan ke format Lark ada di
`grammar.lark` pada tahap implementasi.

```
file         ::= line*
line         ::= blank_line | content_line
blank_line   ::= whitespace? EOL
content_line ::= indent code trailing_ws? EOL
indent       ::= (SPACE | TAB)*
code         ::= karakter selain EOL, diawali dan diakhiri non-whitespace
trailing_ws  ::= (SPACE | TAB)+
whitespace   ::= (SPACE | TAB)+
```

Grammar hanya memisahkan struktur baris. Pengecekan aturan dilakukan pada
semantic analysis (bagian 6).


## 6. Rules dan Semantic Analysis
| ID | Aturan | Kondisi pelanggaran | Acuan |
|---|---|---|---|
| IND-001 | Indentasi kelipatan 4 spasi | `indent` hanya berisi spasi dan panjangnya bukan kelipatan 4 | Style Guide: Indentation |
| WS-001 | Tidak memakai tab | `indent` mengandung karakter tab | Style Guide: Indentation |
| LEN-001 | Panjang baris maksimum 100 karakter | jumlah karakter satu baris > 100 | Style Guide: Line width |
| WS-002 | Tidak ada trailing whitespace | baris diakhiri spasi atau tab (termasuk baris kosong berspasi) | Style Guide: Trailing whitespace |
| WS-003 | Maksimum satu baris kosong berurutan | dua baris kosong atau lebih berurutan | Style Guide: Blank lines |

Keputusan desain kelompok (bukan kutipan Style Guide):
- Jika indentasi mengandung tab, hanya WS-001 yang dilaporkan, supaya tidak ganda dengan IND-001.
- Panjang baris dihitung dalam jumlah karakter, bukan byte.
- Semua pelanggaran bersifat error. Exit code 0 berarti valid dan 1 berarti ada pelanggaran.

Semantic analysis: penelusuran pohon parse untuk menghitung properti tiap baris
(jumlah spasi indentasi, ada tidaknya tab, panjang baris, ada tidaknya
trailing whitespace, jumlah baris kosong berurutan), lalu mencocokkannya
dengan tabel aturan di atas.

## 7. Implementasi
Status: belum diimplementasikan.

Cara menjalankan:

## 8. Pengujian
Sertakan test cases yang valid dan tidak valid beserta hasil pengujiannya.

## 9. Kesimpulan
Jelaskan hasil dan keterbatasan DSL yang dikembangkan.

## 10. Referensi
1. The Rust Project Developers. *Rust Style Guide*. https://doc.rust-lang.org/style-guide/ (diakses 18 Desember 2026).
2. Lark Parser. *Grammar Reference*. https://lark-parser.readthedocs.io/en/stable/grammar.html (diakses 18 Desember 2026).
3. Lark Parser. *API Reference*. https://lark-parser.readthedocs.io/en/latest/classes.html (diakses 18 Desember 2026).
4. Rahil Jumiyani. *programming-language-pragmatics* (repositori perkuliahan). https://github.com/rahiljumiyani/programming-language-pragmatics


## Panduan Proyek DSL
1. [Buka Template Proyek DSL](templates/README.md)
2. [Buka Dokumentasi Perkuliahan](docs/README.md)
3. [Buka Folder Pengumpulan Proyek](dsl-projects/)

