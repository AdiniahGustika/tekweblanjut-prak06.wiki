
### Dibawah ini merupakan langkah-langkah dalam membuat form login dengan CI ### 
***
***


1.	Download CodeIgniter

![1](https://user-images.githubusercontent.com/62318725/87154014-ac757e00-c2e2-11ea-8ff0-2daee67496da.png)


2.	Download template stisla-master

![2](https://user-images.githubusercontent.com/62318725/87154019-ae3f4180-c2e2-11ea-9207-02de334105f9.png)


3.	Mengekstrak codeIgniter dan juga template stisla

4.	CI dipindahkan ke folder htdoc dan ubah nama folder CI tersebut menjadi form-login.

![3](https://user-images.githubusercontent.com/62318725/87154024-aed7d800-c2e2-11ea-9379-a104f391ccdd.png)


5.	Membuka code editor, lalu open folder form-login.

![4](https://user-images.githubusercontent.com/62318725/87154027-b0090500-c2e2-11ea-9a12-921313bf6d08.png)


6.	Selanjutnya mencoba run aplikasi. Sebelumnya XAMPP harus dinyalakan terlebih dahulu.

![5](https://user-images.githubusercontent.com/62318725/87154030-b0a19b80-c2e2-11ea-89e7-2e6d291fb8a3.png)


7.	Selanjutnya membuka projek tersebut. Klik bagian public.

![6](https://user-images.githubusercontent.com/62318725/87154195-00806280-c2e3-11ea-9b42-a0c2a9c3add3.png)


8.	Selanjutnya adalah membuat database.

![7](https://user-images.githubusercontent.com/62318725/87154196-01b18f80-c2e3-11ea-81ae-8020ded10612.jpg)


9.	Selanjutnya, kembali ke code editor lalu melakukan konfigurasi. Klik App\Config\App.php, lalu pada public $baseURL isinya diubah menjadi 'http://localhost/form-login/public/', dan pada bagian public $indexPage dibiarkan kosong.

![8](https://user-images.githubusercontent.com/62318725/87154202-037b5300-c2e3-11ea-9684-b707cd6b4ac3.png)


10.	Kemudian, konfigurasi database. Username diisi dengan ‘root’ dan database diisi dengan ‘sistem_login’.

![9](https://user-images.githubusercontent.com/62318725/87154207-04ac8000-c2e3-11ea-9371-8dc3709a4f0d.png)


11.	Selanjutnya rename file env menjadi .env dan pada bagian CI_ENVIRONMENT diubah menjadi development.

![10](https://user-images.githubusercontent.com/62318725/87154210-05451680-c2e3-11ea-9448-d5733a6e7199.png)


12.	Selanjutnya adalah mendesign tampilan login.  Buka folder stisla-master lalu copy .github, assets, dev, pages, dan source dan paste didalam folder project(form-login\public\template).

![11](https://user-images.githubusercontent.com/62318725/87154359-4b9a7580-c2e3-11ea-9350-2c659322871d.png)


13.	Lalu, coba buka design halaman login pada stisla-master(stisla-master\pager\auth-login.html).

![12](https://user-images.githubusercontent.com/62318725/87154362-4d643900-c2e3-11ea-8ccb-9843975b98d8.png)


14.	Kemudian, coba buka halaman register pada stisla-master(stisla-master\pages\auth-register.html).

![13](https://user-images.githubusercontent.com/62318725/87154364-4dfccf80-c2e3-11ea-824d-aa15fe05490b.png)


15.	Membuat folder baru pada bagian Views yaitu templates. Didalam folder templates tersebut, dibuat file baru yaitu content.php, header.php, footer.php, wrapper.php.. dan kemudian pada folder Views dibuat file baru yaitu login.php dan register.php.

![14](https://user-images.githubusercontent.com/62318725/87154366-4f2dfc80-c2e3-11ea-90f0-c70858dacd48.png)


16.	Kemudian, copy file auth-login.html ke dalam file login.php. Pada bagian login.php dipecah menjadi 3 bagian dan dimasukkan kedalam file header, footer, dan login.

![15](https://user-images.githubusercontent.com/62318725/87154369-4fc69300-c2e3-11ea-908d-1666f6a5eb36.png)


17.	Code pada bagian login.php yang dipindahkan kedalam file header.php.

![16](https://user-images.githubusercontent.com/62318725/87154759-fa3eb600-c2e3-11ea-86c1-4c16dc017b7b.png)


18.	Code pada bagian login.php yang dipindahkan kedalam file footer.php.

![17](https://user-images.githubusercontent.com/62318725/87154764-fc087980-c2e3-11ea-890a-34cdcfff8755.png)


19.	Kemudian masuk ke Controllers dan buat file baru bernama User.php.

![18](https://user-images.githubusercontent.com/62318725/87154765-fd39a680-c2e3-11ea-8d96-779712daa3ce.png)


20.	Membuat code pada file content untuk membuat tampilan yang nantinya akan dipanggil pada bagian Contollers\User.php.

![19](https://user-images.githubusercontent.com/62318725/87154768-fdd23d00-c2e3-11ea-8859-2d7bab08c313.png)


21.	Kemudian pada file wrapper.php ketikkan code seperti pada gambar dibawah ini.

![20](https://user-images.githubusercontent.com/62318725/87154771-fe6ad380-c2e3-11ea-949c-e036c88c2bdc.png)


22.	Kemudian masuk kedalam file User.php dan ketikkan code seperti pada gambar dibawah ini. 

![21](https://user-images.githubusercontent.com/62318725/87154947-4a1d7d00-c2e4-11ea-855c-dee866f15fd5.png)


23. Kemudian melakukan kofigurasi pada bagian Routes.php. Pada bagian $routes->setDefaultController(‘Home’); diubah menjadi $routes->setDefaultController(‘User’);. Dan $routes->get(‘/’, ‘Home::index’); diubah menjadi $routes->get(‘/’, ‘User::index’);

![22 0](https://user-images.githubusercontent.com/62318725/87154951-4be74080-c2e4-11ea-8630-ced230b1d61d.png)
![22 1](https://user-images.githubusercontent.com/62318725/87154954-4d186d80-c2e4-11ea-898b-981f9acce67e.png)


24.	Selanjutnya klik file header.php. Pada title yang awalnya <title>Login &mdash; Stisla</title> diubah menjadi <title><?= $title; ?></title>. Dan ubah code pada line 15-16 menjadi seperti pada gambar dibawah ini.

![23](https://user-images.githubusercontent.com/62318725/87154956-4e499a80-c2e4-11ea-858d-30daa7466210.png)


25.	Kemudian pada footer.php ubahlah code pada line 12-13 menjadi seperti pada gambar dibawah ini.

![24](https://user-images.githubusercontent.com/62318725/87154961-4f7ac780-c2e4-11ea-9623-4588f8509355.png)


26.	Untuk membuat logo pada menu login, tuliskan code seperti pada gambar dibawah ini.

![25](https://user-images.githubusercontent.com/62318725/87154963-50abf480-c2e4-11ea-98da-3aba44c802db.png)


27.	Selanjutnya untuk design halaman register. Copy file auth-register.html ke dalam file register.php. Pada bagian register.php, hapus code footer dan header karena sudah ada code sebelumnya.

![26](https://user-images.githubusercontent.com/62318725/87155185-b4362200-c2e4-11ea-9669-e011b79a7ac6.png)


28.	Membuat method register.

![27](https://user-images.githubusercontent.com/62318725/87155188-b5ffe580-c2e4-11ea-9de3-429f820fb175.png)


29.	Untuk membuat logo pada menu register, tuliskan code seperti pada gambar dibawah ini.

![28](https://user-images.githubusercontent.com/62318725/87155191-b6987c00-c2e4-11ea-8e83-4a511bb7a615.png)


30.	Selanjutnya membuat action pada file register.  Pada line 16-17 masukkan code <form action="<?= base_url('user/regis') ?>"  method="POST">.

![29](https://user-images.githubusercontent.com/62318725/87155193-b7c9a900-c2e4-11ea-8198-b20b40d87e6e.png)


31.	Selanjutnya membuat model.  Klik folder Models, buat file baru bernama M_User.php.

![30](https://user-images.githubusercontent.com/62318725/87155196-b8fad600-c2e4-11ea-8d14-7a97cd10de7d.png)


32.	Pada file M_User ketikkan code seperti pada gambar dibawah ini. 

![31](https://user-images.githubusercontent.com/62318725/87155384-0f681480-c2e5-11ea-90ae-3c47ee50ac74.png)


33.	Membuat method regis.

![32](https://user-images.githubusercontent.com/62318725/87155388-1131d800-c2e5-11ea-9aae-e9f6cc8edb19.png)


34.	Selanjutnya, user melakukan registrasi.

![33](https://user-images.githubusercontent.com/62318725/87155391-11ca6e80-c2e5-11ea-8426-137138420b33.png)


35.	Untuk mengetahui apakah user berhasil melakukan registrasi, maka buka phpMyAdmin.

![34](https://user-images.githubusercontent.com/62318725/87155395-12630500-c2e5-11ea-8ecc-4b12626b1c1a.png)


36.	Setelah melakukan register dan berhasil, maka otomatis akan masuk ke menu login.

![35](https://user-images.githubusercontent.com/62318725/87155398-13943200-c2e5-11ea-9972-a15759e6ea7f.png)


37.	User bisa melakukan login dengan email yang sudah terdaftar.

38.	Pada tampilan dibawah ini merupakan tampilan jika user memasukkan email atau password yang salah. Jika email atau password yang dimasukkan user adalah salah, maka akan muncul alert yang menyatakan bahwa kata sandi/password  atau email tersebut salah.

![36](https://user-images.githubusercontent.com/62318725/87155524-48a08480-c2e5-11ea-9b04-1628125d94df.png)


39.	Dan jika email dan password yang dimasukkan user benar, maka tampilan nya akan seperti pada gambar dibawah ini.

![37](https://user-images.githubusercontent.com/62318725/87155531-4a6a4800-c2e5-11ea-955a-c694b710ae15.png)

