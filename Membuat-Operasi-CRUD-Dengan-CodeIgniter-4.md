Welcome to the Login-Crud-by-PanjiAtmojo wiki!

Setelah sebelumnya kita membuat form login dengan CI 4, sekarang kita akan lanjutkan untuk membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Kita akan menggunakan database yang sebelumnya sudah kita buat di tutorial form login. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.

Membuat halaman user CRUD
1. Membuat fungsi untuk menampilkan data

Kita akan membuat fungsi untuk menampilkan data yang ada di database. Kita buka model M_user kemudian tambahkan fungsi get_user berikut.

![image](https://user-images.githubusercontent.com/62321290/87801490-fed21400-c879-11ea-99f7-c108f9767ddb.png)

2. Membuat controller user

Selanjutnya kita buat controller untuk menampilkan viewnya, buat dengan nama User, kemudian tambahkan kode berikut ini.

![image](https://user-images.githubusercontent.com/62321290/87801644-380a8400-c87a-11ea-875f-1ccfb077b726.png)

3. Membuat halaman user view

Sekarang kita akan membuat halaman untuk menampilkan datanya, di folder Views buat file dengan nama user_view kemudian tambahkan kode berikut.

![image](https://user-images.githubusercontent.com/62321290/87801861-8fa8ef80-c87a-11ea-8a71-e39154f68acc.png)
![image](https://user-images.githubusercontent.com/62321290/87801929-a51e1980-c87a-11ea-8e08-cb4054467011.png)
![image](https://user-images.githubusercontent.com/62321290/87801997-bc5d0700-c87a-11ea-8b5e-f2ec79fd2bff.png)

