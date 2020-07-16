Pada praktikum sebelumnya, kita sudah membuat form-login dengan CodeIgniter 4. Maka pada praltikum kali ini, kita akan menggunakan folder project pada praktikum sebelumnya.
***
Langkah-langkah yang perlu dilakukan:

1.	Membuat file baru dengan nama User_crud.php pada App\Controllers.

![1](https://user-images.githubusercontent.com/62318725/87643502-2ab7a180-c775-11ea-9993-9060a41ac58e.png)
 
2.	Membuat file baru dengan nama User_model.php pada App\Models.

![2](https://user-images.githubusercontent.com/62318725/87643511-2be8ce80-c775-11ea-8308-08d6248b692e.png)
 
3.	Membuat file baru dengan nama User_view.php pada App\Views. 

![3](https://user-images.githubusercontent.com/62318725/87643513-2c816500-c775-11ea-8b26-89e707000de4.png)
 
4.	Pada file User_model.php, ketikkan code seperti pada gambar dibawah ini.

![4](https://user-images.githubusercontent.com/62318725/87643516-2d19fb80-c775-11ea-8823-3822142b8582.png)
 
5.	Pada file User_crud.php, ketikkan code seperti pada gambar dibawah ini. (‘/user_view’) pada public function index  merupakan file yang terdapat dalam folder views yang akan ditampilkan.

![5 1](https://user-images.githubusercontent.com/62318725/87643520-2e4b2880-c775-11ea-829f-d132ab405eb2.png)
![5 2](https://user-images.githubusercontent.com/62318725/87643526-2f7c5580-c775-11ea-82ab-f80f93668385.png)
 
6.	Lalu, pada file User_view.php , ketikkan code seperti pada gambar dibawah ini.

![6 1](https://user-images.githubusercontent.com/62318725/87643530-30ad8280-c775-11ea-98e9-ddd1be6fca07.png)
![6 2](https://user-images.githubusercontent.com/62318725/87643533-31deaf80-c775-11ea-97db-675f281876fe.png)
![6 3](https://user-images.githubusercontent.com/62318725/87643540-330fdc80-c775-11ea-8a93-e613c10cfdd0.png)
![6 4](https://user-images.githubusercontent.com/62318725/87643543-34410980-c775-11ea-9a9d-788513a7db64.png)
![6 5](https://user-images.githubusercontent.com/62318725/87643546-34d9a000-c775-11ea-8b31-b685b50e7c15.png)
![6 6](https://user-images.githubusercontent.com/62318725/87643552-360acd00-c775-11ea-80bf-bedfa5474448.png)
 
7.	Selanjutnya, pada tampilan menu form login, agar setelah diklik pada bagian login lalu bisa masuk ke dalam tampilan menu CRUD, maka cek bagian login.php dan cari code dibawah ini.

![7](https://user-images.githubusercontent.com/62318725/87643560-36a36380-c775-11ea-91fa-313cfe67a6f8.png)
 
8.	Lalu, ketikkan http://localhost/form-login/public/. Link tersebut akan masuk kedalam menu form login.

![8](https://user-images.githubusercontent.com/62318725/87643564-373bfa00-c775-11ea-91cb-347c4c5abdb7.png)
 
9.	Selanjutnya, masukkan email dan password lalu klik login. Maka otomatis akan masuk pada tampian halaman CRUD.

![9](https://user-images.githubusercontent.com/62318725/87643573-386d2700-c775-11ea-9d8f-a164ef7ffc5c.png)
 
10.	Langkah terakhir adalah mengecek apakah fungsi Add New, Edit dan Delete bisa digunakan.

* Mencoba menu Add New(Tambah User Baru)

![10a 1](https://user-images.githubusercontent.com/62318725/87643585-399e5400-c775-11ea-9425-8ed2bff7469c.png)
 
* Pada gambar diatas, jika diklik save, maka user akan terdaftar pada menu. Bisa dilihat pada gambar dibawah ini.

![10a 2](https://user-images.githubusercontent.com/62318725/87643588-3a36ea80-c775-11ea-8d95-7870cc24e804.png)
 
* Mencoba menu Edit.

![10b 1](https://user-images.githubusercontent.com/62318725/87643593-3b681780-c775-11ea-924c-814f3937455d.png)
 
* Bisa dilihat pada gambar diatas, disini yang akan diedit adalah passwordnya. Password diatas kita ubah menjadi 12345678. Jika diklik Update, maka password user tersebut akan berubah. bisa dilihat pada gambar dibawah ini.

![10b 2](https://user-images.githubusercontent.com/62318725/87643597-3c994480-c775-11ea-913e-fadeccd3baa7.png)
 
* Menu Delete

![10c 1](https://user-images.githubusercontent.com/62318725/87643602-3dca7180-c775-11ea-9563-37e86a878a24.png)
 
* Pada gambar diatas, jika klik yes berarti user akan terhapus. Bisa dilihat pada gambar dibawah ini, userID adam sudah tidak ada lagi pada menu CRUD.

![10c 2](https://user-images.githubusercontent.com/62318725/87643608-3e630800-c775-11ea-93c5-bc8ac6553d26.png)
 

