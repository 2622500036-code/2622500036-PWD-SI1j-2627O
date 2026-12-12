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