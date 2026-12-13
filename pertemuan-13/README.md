D.3 Pengujian Tautan Edit dan Pengiriman Primary Key
ID Record	Tautan Edit	Parameter ID pada URL	Hasil
[isi ID]	Dipilih	id=[isi]	[Sesuai/Tidak sesuai]
[isi ID]	Dipilih	id=[isi]	[Sesuai/Tidak sesuai]

Contoh URL yang dihasilkan:

Record ID [isi]: index.php?id=[isi]#contact
Record ID [isi]: index.php?id=[isi]#contact

Catatan hasil pengujian: Setiap record memiliki tautan Edit. Tautan pada tiap record menghasilkan URL index.php?id=<id>#contact dengan nilai id yang sama dengan ID record yang dipilih. Memilih record yang berbeda menghasilkan nilai id yang berbeda, dan tampilan diarahkan ke bagian Kontak.

Status pengujian: Berhasil

Catatan kendala: Tidak ada.
E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET
Catatan hasil pengujian: ID berupa bilangan bulat positif diterima tanpa pesan kesalahan validasi. Nilai abc ditolak karena bukan bilangan bulat, dan nilai 0 ditolak karena di bawah batas minimal 1. Keduanya menampilkan pesan "ID data tidak valid."

Status pengujian: Berhasil

Catatan kendala: Tidak ada.
F.7 Pengambilan Satu Record Menggunakan MySQLi Prepared Statement
1. Kueri SELECT
sql
SELECT * FROM tbl_kontak_2622500036 WHERE id = ?
2. Penggunaan MySQLi Prepared Statement
mysqli_prepare(): menyiapkan statement SELECT.
mysqli_stmt_bind_param(): mengikat parameter ID dengan tipe i (integer).
mysqli_stmt_execute(): menjalankan statement.
mysqli_stmt_get_result(): mengambil hasil kueri.
mysqli_fetch_assoc(): mengambil satu record dalam bentuk larik asosiatif.
mysqli_free_result(): melepaskan hasil kueri.
mysqli_stmt_close(): menutup statement.
3. Penanganan Kondisi
Kondisi	Pesan aplikasi
Persiapan statement gagal	Kueri pengambilan data gagal disiapkan.
Eksekusi kueri gagal	Kueri pengambilan data gagal dijalankan.
Hasil kueri gagal dibaca	Hasil pengambilan data gagal dibaca.
Record tidak ditemukan	Data dengan ID tersebut tidak ditemukan.
Record ditemukan	Data berhasil ditemukan.
4. Hasil Pengujian
ID yang Diuji	Kondisi Record	Pesan Aktual	Hasil
[isi ID ada]	Record tersedia	[Tuliskan pesan yang tampil]	[Sesuai/Tidak sesuai]
[isi ID tidak ada]	Record tidak tersedia	[Tuliskan pesan yang tampil]	[Sesuai/Tidak sesuai]
5. Catatan Hasil Pengujian

Pada ID yang memiliki record, aplikasi menampilkan pesan "Data berhasil ditemukan." Pada ID positif yang tidak memiliki record, aplikasi menampilkan "Data dengan ID tersebut tidak ditemukan." Pengambilan data memakai prepared statement dengan parameter bertipe i, dan nilai ID tidak digabungkan langsung ke teks kueri.

Status pengujian: Berhasil

Catatan kendala: Tidak ada.
G.1 Penentuan Sumber Nilai Formulir

Kode (setelah unset($_SESSION["old_input"]);):

php
$modeEdit = isset($_GET["id"]);
$recordDitemukan = ($dataEdit !== null);
$nilaiForm = $recordDitemukan ? $dataEdit : $oldInput;
Variabel	Fungsi
$modeEdit	Menentukan apakah URL memuat parameter id
$recordDitemukan	Menentukan apakah record berhasil diperoleh melalui SELECT
$nilaiForm	Menentukan sumber nilai awal formulir
$oldInput	Mempertahankan masukan sebelumnya pada formulir tambah

Hasil pemeriksaan kode:

Kode pengambilan $oldInput dari session: [Tetap tersedia/Tidak tersedia]
Deklarasi $modeEdit: [Sesuai/Tidak sesuai]
Deklarasi $recordDitemukan: [Sesuai/Tidak sesuai]
Penentuan $nilaiForm: [Sesuai/Tidak sesuai]

Catatan hasil pemeriksaan: Variabel $modeEdit, $recordDitemukan, dan $nilaiForm dideklarasikan setelah unset($_SESSION["old_input"]);. Kode $oldInput = $_SESSION["old_input"] ?? []; tetap tersedia, sehingga sumber nilai mode edit ($dataEdit) dan mode tambah ($oldInput) terpisah.

Status pemeriksaan: Sesuai

Catatan kendala: Tidak ada.
G.2 Pengolahan Data Minat untuk Checkbox

Kode pengolahan:

php
$minatForm = $recordDitemukan
    ? array_map("trim", explode(",", (string) ($dataEdit["minat"] ?? "")))
    : ($oldInput["minat"] ?? []);

Hasil pemeriksaan kode:

Sumber data mode edit: $dataEdit["minat"]
Pemisah data: koma (,)
Fungsi pemisah teks: explode()
Fungsi penghapus spasi: array_map("trim", ...)
Sumber data mode tambah: $oldInput["minat"]

Contoh perubahan data:

Data teks: HTML, CSS

Hasil larik: ["HTML", "CSS"]

Catatan hasil pemeriksaan: Data minat berbentuk teks dipisahkan dengan explode() lalu dibersihkan dengan array_map("trim", ...). Contoh HTML, CSS menjadi larik ["HTML", "CSS"]. Jika record tidak ditemukan, $minatForm memakai $oldInput["minat"] atau larik kosong.

Status pemeriksaan: Sesuai

Catatan kendala: Tidak ada.
G.3 Penerapan Nilai Awal pada Input dan Textarea
Elemen	Sumber nilai	Pengamanan keluaran
Nama	$nilaiForm["nama"]	bersihkan()
Email	$nilaiForm["email"]	bersihkan()
Semester	$nilaiForm["semester"]	bersihkan()
Tanggal	$nilaiForm["tanggal"]	bersihkan()
Pesan	$nilaiForm["pesan"]	bersihkan()

Hasil pemeriksaan kode:

Input nama: [Sesuai/Belum sesuai]
Input email: [Sesuai/Belum sesuai]
Input semester: [Sesuai/Belum sesuai]
Input tanggal: [Sesuai/Belum sesuai]
Textarea pesan: [Sesuai/Belum sesuai]

Catatan hasil pemeriksaan: Input nama, email, semester, tanggal, dan textarea pesan sudah memakai $nilaiForm dan tetap diamankan dengan bersihkan(). Nilai textarea ditempatkan di antara tag pembuka dan penutup, bukan memakai atribut value.

Status pemeriksaan: Sesuai

Catatan kendala: Tidak ada.
G.4 Pengujian Prefill Radio, Checkbox, dan Select

Data pilihan pada record yang diuji:

ID record: [Isi ID record]
Jenis pesan: [Pertanyaan/Saran]
Minat: [Isi pilihan minat]
Program studi: [Sistem Informasi/Teknik Informatika]

Hasil pemeriksaan formulir edit:

Elemen	Data pada record	Hasil tampilan
Radio jenis pesan	[Nilai record]	[Sesuai/Tidak sesuai]
Checkbox HTML	[Dipilih/Tidak dipilih]	[Sesuai/Tidak sesuai]
Checkbox CSS	[Dipilih/Tidak dipilih]	[Sesuai/Tidak sesuai]
Select program studi	[Nilai record]	[Sesuai/Tidak sesuai]

Pemeriksaan formulir tambah:

Radio jenis pesan: [Sesuai/Belum sesuai]
Checkbox minat: [Sesuai/Belum sesuai]
Select program studi: [Sesuai/Belum sesuai]

Catatan hasil pengujian: Pada formulir edit, radio jenis pesan, checkbox HTML dan CSS, serta select program studi menampilkan pilihan sesuai data record. Pada formulir tambah, pilihan dari old input tetap muncul kembali setelah validasi gagal, sehingga fungsi CREATE tidak terganggu.

Status pengujian: Berhasil

Catatan kendala: Tidak ada.
G.5 Pengujian Mode Formulir Tambah dan Edit

Pada mode edit, <form> mendapat onsubmit="return false;" dan atribut data-validation="contact" tidak dipasang. Tombol Kirim dan Batal diganti keterangan bahwa penyimpanan perubahan diterapkan pada P14.

1. Mode Tambah
Tombol Kirim: [Ditampilkan/Tidak ditampilkan]
Tombol Batal: [Ditampilkan/Tidak ditampilkan]
Validasi JavaScript: [Berfungsi/Tidak berfungsi]
2. Mode Edit
Data awal formulir: [Sesuai/Tidak sesuai]
Tombol Kirim: [Ditampilkan/Tidak ditampilkan]
Tombol Batal: [Ditampilkan/Tidak ditampilkan]
Keterangan penyimpanan perubahan P14: [Ditampilkan/Tidak ditampilkan]
Pengiriman formulir edit: [Dicegah/Tidak dicegah]

Catatan hasil pengujian: Mode tambah menampilkan tombol Kirim dan Batal, dan validasi JavaScript berjalan seperti pada P12. Mode edit menampilkan data awal sesuai record, tidak menampilkan tombol Kirim dan Batal, serta menampilkan keterangan bahwa penyimpanan perubahan diterapkan pada P14. Pengiriman formulir edit dicegah oleh onsubmit="return false;".

Batas implementasi P13: Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan pada P14.

Status pengujian: Berhasil

Catatan kendala: Tidak ada.