Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS. Kemudian Instalasi Angular ini tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io

### Memulai Angular
***


Membuat project baru Angular dilakukan menggunakan command line (cmd), lalu Tulislah perintah sebagai berikut : ng new buku-alamat

lalu perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS. Seperti gambar di bawah ini :


![1 1](https://user-images.githubusercontent.com/62325591/80097795-15781000-8596-11ea-86ea-ff524dafbc09.png)

Jika menggunakan Windows dapat di lakukan perintah cd buku-alamat , Lalu setelah itu masuk ke folder Aplikasi Angular dengan tuliskan perintah ng serve seperti gambar di bawah ini :

![1 2](https://user-images.githubusercontent.com/62325591/80097805-1b6df100-8596-11ea-875c-58b89e1610be.png)

Setelah itu Buka browser Anda dan arahkan ke alamat localhost:4200 , maka sudah dapat diakses melalui alamat domain localhost dengan port 4200

![1 3](https://user-images.githubusercontent.com/62325591/80097812-1e68e180-8596-11ea-823e-6e46b143a740.png)

### Memasang Template
***


Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini : ng add @angular/material

![2 1](https://user-images.githubusercontent.com/62325591/80097819-20cb3b80-8596-11ea-9bda-1fb7ec19676f.png)

Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini: app.module.ts untuk menuliskan perintah-perintah program termasuk algoritma, buka file app.module.ts dan import modul material desain. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![2 2](https://user-images.githubusercontent.com/62325591/80097828-24f75900-8596-11ea-8060-5c42c12b7b17.png)

Gambar di atas adalah hasil setelah melakukan dua langkah penerapan komponen desain.Dua langkah tersebut merupakan posedur umum untuk memasukkan komponen kedalam desain aplikasi yang akan dibuat. Selebihnya Anda dapat memasukkan komponen sesuai dengan kebutuhan dengan melihat referensi di situs resmi Material Desain untuk Angular (http://material.angular.io).

### Membuat Desain UI
***

Desain User Interface (UI) yang akan kita buat selanjutnya.
Alur aktivitas yang akan kita buat adalah sebagai berikut : Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
1. Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat.
2. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

### Membuat Toolbar
***


Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut : Tambahkan CSS pada file app.component.css dengan kode berikut ini

![4 1](https://user-images.githubusercontent.com/62325591/80097832-26288600-8596-11ea-8ee7-28683c414758.png)

Tambahkan modul komponen Button pada app.module.ts yaitu MatToolbarModule, MattButtonModule

Lalu Tambahkan button pada app.component.html didalam Toolbar, seperti gambar di bawah ini :

![4 2](https://user-images.githubusercontent.com/62325591/80097837-27f24980-8596-11ea-928b-6e563618079b.png)

### Membuat Card Daftar Alamat
***

Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![5 1](https://user-images.githubusercontent.com/62325591/80097858-2b85d080-8596-11ea-8bf2-7008912a8dff.png)

Membuat list menu, yaiut daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. seperti gambar di bawah ini :

![5 2](https://user-images.githubusercontent.com/62325591/80097864-2e80c100-8596-11ea-877a-57e3cc5d2f7c.png)

Tambahkan kode pada app.module.ts yaitu MatMenuModule

### Dialog Penambahan Alamat
***

Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut :

![6 1](https://user-images.githubusercontent.com/62325591/80097869-30e31b00-8596-11ea-99d6-2e0ba8188a0d.png)

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut :

ng generate component tambah-alamat

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.

![6 2](https://user-images.githubusercontent.com/62325591/80097875-33457500-8596-11ea-91ea-ece0651c958e.png)

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html Lalu Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts

![6 3](https://user-images.githubusercontent.com/62325591/80097889-38a2bf80-8596-11ea-9524-332e287a1d03.png)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![6 4](https://user-images.githubusercontent.com/62325591/80097900-3b051980-8596-11ea-8662-7fa808d90ad8.png)

### Dialog Detail Alamat
***

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
**ng generate component detail-alamat**
Setelah itu tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
Lalu kita akan membuat dialog konfirmasi hapus data. Konfirmasi ini dilakukan untuk menghapus data dan memastikan bahwa pengguna benar-benar akan menghapus data. ng generate component dialog-konfirmasi
Kemudian tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
Selanjutnya menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

### Membuat Dialog Edit Data
***

Dialog edit data ini sama saja dengan dialog membuat data baru. Oleh karna itu, menu EDIT pada list alamat akan kita buat pada tahap selanjutnya

### Komunikasi Angular dengan Server
***

Angular ini sebagai salah satu framework MVC dalam membangun aplikasi web berbasis Javascript merupakan teknologi yang sangat populer dan memiliki keunggulan dalam dokumentasi yang terstruktur dan lengkap. Dokumentasinya sendiri merupakan sumber belajar utama yang dapat diakses oleh pengguna Angular, belum lagi dukungan relawan dan komunitas yang banyak sekali merilis e-book gratis tentang belajar Angular. Banyak juga website dan channel Youtube yang memberikan pelajaran gratis tentang Angular.

### Membuat API menggunakan Codeigniter
***

Pada tahap ini kalian akan menggunakan aplikasi xampp yang dapat membantu kalian membuat web service dengan mudah. sebelum melanjutkan ke tahap selanjutnya kalian jangan lupa mengaktifkan xampp terlebih dulu. seperti gambar di bawah ini :

![10 1](https://user-images.githubusercontent.com/62325591/80097906-3ccedd00-8596-11ea-8535-6b69960da299.png)

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

Kemudian kalian Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api. Seperti gambar di bawah ini :

![10 2](https://user-images.githubusercontent.com/62325591/80097915-41939100-8596-11ea-9e9f-462ac9cdaae3.png)

Pastikan folder kalian rest-api, sebagai gambar di bawah ini :

![10 3](https://user-images.githubusercontent.com/62325591/80097922-43f5eb00-8596-11ea-8050-a3a4268b3720.png)

Kemudian kita membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal. ng g service api
Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
Selanjutnya membuat fungsi di api.service.ts. 

Service yang di panggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status. pada browser Lalu jalankan Angular dan periksa Console pada browser. Klik bagian Network dan perhatikan gambar di bawah ini :

![10 4](https://user-images.githubusercontent.com/62325591/80097928-46584500-8596-11ea-94e9-87597676dc94.png)

### Menampilkan Data Server
***

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

![11 1](https://user-images.githubusercontent.com/62325591/80097945-4bb58f80-8596-11ea-9d2f-55fe8b03257c.png)

Maka hasilnya seperti gambar di bawah ini :

![11 2](https://user-images.githubusercontent.com/62325591/80097954-4e17e980-8596-11ea-8135-baa5a6024b65.png)

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![11 3](https://user-images.githubusercontent.com/62325591/80097960-5112da00-8596-11ea-952d-46713d7adb4d.png)

Selanjutnya buka file application/controllers/Api.php kode di atas itu merupakan contoh API yang siap digunakan. Kemudian buka di browser http://localhost/rest-api/index.php/api/data

Menampilkan Data pada Aplikasi Angular Pertama perbarui pada file api.service.ts sehingga menjadi seperti gambar di bawah ini :

![11 4](https://user-images.githubusercontent.com/62325591/80097965-52440700-8596-11ea-8d03-70a8eeaa75a8.png)

Lalu jalankan aplikasi Angular dan coba periksa apakah data alamat nya ada yang salah atau data yang sudah tersedia dengan memeriksa Network pada browser

Kemudian perbarui file app.component.html sehingga seperti pada kode berikut :

![11 5](https://user-images.githubusercontent.com/62325591/80097971-553ef780-8596-11ea-9b41-d87f69a324ab.png)

Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

### Menambahkan Data Baru
***

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

buka file tambah-alamat.component.ts.

MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Kemudian buka file tambah-alamat.component.html dan sesuaikan kode menjadi seperti gambar di bawah ini :

![12 1](https://user-images.githubusercontent.com/62325591/80097982-57a15180-8596-11ea-8495-b067df995509.png)

Kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yaitu menggunakan FormBuilde Penyimpanan diletakkan pada tombol pada saat di klik yaitu dengan menjalankan fungsi simpan(data). Kemudian tambahkan modul Form pada app.module.ts. yaitu import { FormsModule, ReactiveFormsModule } from '@angular/forms';

Membuat List Daftar Alamat Otomatis Diperbarui Buka file app.compponent.ts maka tambahkan dialog dengan perintah this.dialogRef.close(true);

### Menampilkan data
***
Buka dialog detail data pada file app.component.html.
Kemudian buka file app.component.ts dan tambahkan Atribut data:item pada object dialogRef yang akan mengirimkan data item ke komponen dialog detail data.

Lalu bukalah file pada file detail-alamat.component.ts dan sesuaikan kode seperti gambar berikut :

![13 1](https://user-images.githubusercontent.com/62325591/80097991-596b1500-8596-11ea-9c69-a1614eec43ca.png)

Selanjutnya buka file detail-alamat.component.html, seperti gambar di bawah ini :

![13 2](https://user-images.githubusercontent.com/62325591/80097995-5b34d880-8596-11ea-9ecf-54f9d252101c.png)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data dan nama atribut pada objek data merupakan nama atribut yang ada pada database.

### Memperbarui Data
***

Sesuaikan file tambah-alamat.component.ts menjadi seperti gambar di bawah ini :

![14 1](https://user-images.githubusercontent.com/62325591/80098005-5d973280-8596-11ea-98a0-1ea6006bfc8e.png)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Lalu jangan lupa memodifikasi file app.component.ts untuk fungsi buatAlamat()agar fungsi simpan(data) memiliki dua fungsi.

### Menghapus Data
***

Untuk menambahkan fungsi menghapus data, maka buka file app.component.ts. dan sesuaikan pada gambar di bawah ini :

![15 1](https://user-images.githubusercontent.com/62325591/80098012-612ab980-8596-11ea-8269-28fe3f927637.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data pada file app.component.html

### Mendidtribusikan Aplikasi ke Website
***

Pertama buka cmd lalu tuliskan perintah sebagai berikut :

ng build --base-href ./


![16 1](https://user-images.githubusercontent.com/62325591/80098014-6425aa00-8596-11ea-9a0b-3e3f1815286d.png)

Maka Perintah tersebut akan menciptkan dist pada proyek Angula

![16 2](https://user-images.githubusercontent.com/62325591/80098021-66880400-8596-11ea-8b15-e99a7cdbf1c1.png)

Kemudian jangan lupa pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat

![16 3](https://user-images.githubusercontent.com/62325591/80105582-fd5abd80-85a2-11ea-8722-745f4c2eede4.png)