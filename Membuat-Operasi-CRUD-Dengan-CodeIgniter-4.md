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

pada button tambah data terdapat href="/user/tambahdata" yang artinya apabila tombol tersebut di klik, maka akan mengarah pada controller user kemudian memanggil fungsi tambahdata. Fungsi tambahdata akan kita buat juga nantinya.
Lalu dibagian button edit ada atribut href="/user/edit/<?= $row['user_id']; ?>" yang artinya ketikan button edit di klik akan mengarah ke controller user dan memanggil fungsi edit dengan mambawa parameter id sesuai dengan data yang dipilih.
Terdapat fungsi hapusData dengan parameter id yang akan dikirm ke dalam button delete. Jika button delete di klik maka akan muncul dialog konfirmasi, jika OK di klik maka akan mengarah ke controller user method delete dan membawa parameter id sesuai data yang di pilih. Kemudian di atribut buttonnya di tambahkan onclick="hapusData(<?= $row['user_id']; ?>)" untuk memanggil fungsi yang ada pada javascript tersebut.

4. Membuat halaman tambah data

Sama seperti sebelumnya kita akan membuat view untuk menampilkan form tambah data, kita juga menggunakan bootstrap disini. Oke tambahkan kode berikut ini.

![image](https://user-images.githubusercontent.com/62321290/87802297-27a6d900-c87b-11ea-9d55-4107a48248c5.png)

Pada atribut formnya yaitu action="/user/save" method="POST" artinya ketika tombol save di klik maka akan diarahkan dengan controller user dan memanggil fungsi save yang akan kita buat nanti dan juga menggunakan method POST untuk mengirim data.

5. Membuat halaman edit data

Sama seperti sebelumnya kita buat file di dalam folder Views untuk menampilkan view edit data, tambahkan kode berikut ini.

![image](https://user-images.githubusercontent.com/62321290/87802508-8bc99d00-c87b-11ea-9e37-322d5b17fcd2.png)
![image](https://user-images.githubusercontent.com/62321290/87802600-a56ae480-c87b-11ea-98f4-6b095580d475.png)

Pada atribut action="/user/updateData" method="POST" pada formnya yang mengarah ke controller user dan fungsi updateData yang akan kita buat, lalu untuk mengirim data kembali kita menggunakan method POST.

6. Membuat fungsi untuk menambah data pada model, menghapus data pada model, update data pada model, 

Kemudian kita buka M_user, kemudian disini kita akan membuat fungsi saveUser untuk menyimpan data user. 
Tambahkan fungsi untuk menghapus data yaitu deleteUser,
dan Kemudian tambahkan fungsi untuk melakukan update data yaitu updateUser
seperti kode berikut ini.

![image](https://user-images.githubusercontent.com/62321290/87803369-90db1c00-c87c-11ea-806f-6605f6f94d8a.png)

7. Membuat fungsi tambah data di controller user



