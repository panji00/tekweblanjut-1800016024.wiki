Welcome to the tekweblanjut-1800016024 wiki!
1. Instalasi Angular
Angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform). Aplikasi yang dibuat menggunakan Angular dapat di distribusikan melalui website , Aplikasi Ekstensi Chrome, mobile (Android, iOS), dan juga desktop (Linux, Mac, Windows).
2. Project baru (buku-alamat)
Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs menggunakan Windows, 
Tulislah perintah berikut:

ng new buku-alamat

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.
![1](https://user-images.githubusercontent.com/62321290/79609638-47feb480-8121-11ea-9424-bed397c0d565.PNG)

Lalu masuk kefolder project yang sudah kita buat dengan perintah 
cd buku-alamat 
kemudian menjalankan project tersebut dengan perintah 
ng serve
![2](https://user-images.githubusercontent.com/62321290/79609971-d5420900-8121-11ea-8fd4-475f8749689f.PNG)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![3](https://user-images.githubusercontent.com/62321290/79610135-2c47de00-8122-11ea-8434-b2ef83c70269.PNG)
3. Memasang Template
Untuk poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
sebelum menuliskan perintah tersebut tekan perintah ctrl c pada cmd kemudian 
ng add @angular/material
![4](https://user-images.githubusercontent.com/62321290/79610566-f8b98380-8122-11ea-85a0-d3b23b3f2f1a.PNG)
Menerapkan Template dalam Aplikasi
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![7](https://user-images.githubusercontent.com/62321290/79881327-3d8f3400-841b-11ea-889d-ca3f0c60bf13.PNG)
kemudian memasukkan komponen desain pada app.component.html
Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![8](https://user-images.githubusercontent.com/62321290/79882127-53e9bf80-841c-11ea-9c69-528e46b1aa67.PNG)

4. Membuat Desain UI

Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:
![5](https://user-images.githubusercontent.com/62321290/79883340-fa829000-841d-11ea-8aa2-fc4bc8637e97.png)

lalu membuat Toolbar 
Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

Tambahkan CSS pada file app.component.css dengan kode berikut ini:

.spacer {
	 
flex-grow: 1;

}

lalu Tambahkan modul komponen Button pada app.module.ts
![9](https://user-images.githubusercontent.com/62321290/79882269-85628b00-841c-11ea-801d-2d04159ba57a.PNG)
Tambahkan button pada app.component.html didalam Toolbar
![10](https://user-images.githubusercontent.com/62321290/79882398-bd69ce00-841c-11ea-8232-35829f0cdfde.PNG)

5. Membuat Card Daftar Alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![11](https://user-images.githubusercontent.com/62321290/79882610-15a0d000-841d-11ea-8d95-a1e5a43d8885.PNG)
mendesain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![12](https://user-images.githubusercontent.com/62321290/79882834-61537980-841d-11ea-9ad6-93b2c132decc.PNG)
Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

.container{

padding: 50px 100px 50px 100px;

}

lanjut Membuat List Menu
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.
![13](https://user-images.githubusercontent.com/62321290/79883666-6bc24300-841e-11ea-8b2f-5605217fe2ea.PNG)
Tambahkan kode pada bagian berikut ini:
Pada app.module.ts
![14](https://user-images.githubusercontent.com/62321290/79883862-9ca27800-841e-11ea-9752-128bceed0f29.PNG)

Pada app.component.html
![15](https://user-images.githubusercontent.com/62321290/79883985-c491db80-841e-11ea-9ac3-7ed39389a757.PNG)

6. Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:
![16](https://user-images.githubusercontent.com/62321290/80105629-0d729d00-85a3-11ea-93dd-0630f799d0e2.png)
Untuk menambahkan dialog ikuti langkah berikut:
Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![17](https://user-images.githubusercontent.com/62321290/80105752-31ce7980-85a3-11ea-99c6-165dea57d54d.PNG)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

 ng generate component tambah-alamat

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis lalu kemudian Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
![18](https://user-images.githubusercontent.com/62321290/80105928-66423580-85a3-11ea-8321-d2528061f5b1.PNG)
Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.

 @NgModule({

 entryComponents:[
    TambahAlamatComponent
  ]

  })
Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
![image](https://user-images.githubusercontent.com/62321290/80106179-b8835680-85a3-11ea-8cc8-d39b80bab421.png)
Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![image](https://user-images.githubusercontent.com/62321290/80106382-fc765b80-85a3-11ea-8032-92cf3a0ca7c6.png)
Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![image](https://user-images.githubusercontent.com/62321290/80106613-48c19b80-85a4-11ea-8246-c7ef94f2fed1.png)

Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.
7. Dialog Detail Alamat
![image](https://user-images.githubusercontent.com/62321290/80106866-9a6a2600-85a4-11ea-9663-2db8a4671235.png)
Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
ng generate component detail-alamat
Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
![image](https://user-images.githubusercontent.com/62321290/80107036-d3a29600-85a4-11ea-8554-f80712533b8e.png)
Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![image](https://user-images.githubusercontent.com/62321290/80107179-f6cd4580-85a4-11ea-9cba-c4e6c2831626.png)
Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
![image](https://user-images.githubusercontent.com/62321290/80107324-1f553f80-85a5-11ea-82f5-7a1e021431b4.png)
Membuat Dialog Konfirmasi Hapus Data
![image](https://user-images.githubusercontent.com/62321290/80108238-47916e00-85a6-11ea-8cfd-2df7f29bac17.png)
Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
ng g c dialog-konfirmasi
Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![image](https://user-images.githubusercontent.com/62321290/80108434-7e678400-85a6-11ea-9174-30d3f48d151d.png)
Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![image](https://user-images.githubusercontent.com/62321290/80108553-9fc87000-85a6-11ea-8c3f-9a6ac9fc97cd.png)
Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![image](https://user-images.githubusercontent.com/62321290/80108672-bc64a800-85a6-11ea-8b41-b203b4349173.png)
Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.
8. Membuat Dialog Edit Data
Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.
9. Komunikasi Angular dengan Server
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.
10. Membuat API menggunakan Codeigniter
Instalasi Codeigniter
 Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![image](https://user-images.githubusercontent.com/62321290/80109226-72c88d00-85a7-11ea-9d4b-ae33e90bd42a.png)
Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![image](https://user-images.githubusercontent.com/62321290/80109337-91c71f00-85a7-11ea-8510-34fbaad1d45e.png)
Pastikan isi folder rest-api adalah seperti berikut ini:
![image](https://user-images.githubusercontent.com/62321290/80109600-dd79c880-85a7-11ea-8b4b-fc904291161d.png)
Mengatur Koneksi HTTP Angular
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
![image](https://user-images.githubusercontent.com/62321290/80109736-0bf7a380-85a8-11ea-9736-3423421327ac.png)
Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
![28](https://user-images.githubusercontent.com/62321290/80109863-3e090580-85a8-11ea-8ecf-57c302463753.PNG)
Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
![image](https://user-images.githubusercontent.com/62321290/80109992-63960f00-85a8-11ea-87ec-92a2a693bfd0.png)
Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:
![image](https://user-images.githubusercontent.com/62321290/80110183-993af800-85a8-11ea-85ad-1f6c97410da1.png)
Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
![image](https://user-images.githubusercontent.com/62321290/80110626-136b7c80-85a9-11ea-8eb4-21565a2e9332.png)
Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
11. Menampilkan Data Server
Menyediakan Data pada API
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:
Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat
![image](https://user-images.githubusercontent.com/62321290/80111142-b58b6480-85a9-11ea-8868-85552396f066.png)
Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![image](https://user-images.githubusercontent.com/62321290/80111303-eb304d80-85a9-11ea-9fb9-c6893059f984.png)
Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![image](https://user-images.githubusercontent.com/62321290/80111400-0d29d000-85aa-11ea-83d4-f264ee95ffa0.png)
Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.
Menampilkan Data pada Aplikasi Angular

Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:
![image](https://user-images.githubusercontent.com/62321290/80111547-35b1ca00-85aa-11ea-8110-f0b43a486fcd.png)
kedua, Update file app.component.ts.
![image](https://user-images.githubusercontent.com/62321290/80113127-187dfb00-85ac-11ea-91c5-be0377f6fe78.png)
Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![image](https://user-images.githubusercontent.com/62321290/80113285-4f541100-85ac-11ea-8b12-ca5c73aaf3f8.png)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Ketiga, update file app.component.html sehingga seperti pada kode berikut:
![image](https://user-images.githubusercontent.com/62321290/80113392-74488400-85ac-11ea-86f2-21dc036ef3d5.png)
Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.
![image](https://user-images.githubusercontent.com/62321290/80113508-9b9f5100-85ac-11ea-8d52-e37900136f15.png)
pada pengerjaan saya saat membuat data tersebut sudah memberikan tampilan ikon orang login pada server tetapi setelah saya ulang" dan saya cari erornya tetap belum menemukan hasil 
![image](https://user-images.githubusercontent.com/62321290/80113872-0cdf0400-85ad-11ea-8137-d3bd6cc16808.png)
dan pada app.component.html
![image](https://user-images.githubusercontent.com/62321290/80114184-72cb8b80-85ad-11ea-9ea3-b04e50ef28c4.png)
dan setelah dilihat pada console teryata eror pada bagian avatar.png 
![image](https://user-images.githubusercontent.com/62321290/80114270-94c50e00-85ad-11ea-9670-efd8ee9bbaf6.png)
setelah saya ulangi berkali-kali belum juga menemukan hasil tanya pada teman masih belum yaa mungkin ini pr saya kedepanya supaya lebih teliti lagi.
kemudian lanjut
12. Menambahkan Data Baru
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:

Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62321290/80114644-ff764980-85ad-11ea-99c3-1fe7fe618e37.png)
Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
![image](https://user-images.githubusercontent.com/62321290/80114763-246abc80-85ae-11ea-81be-1c48c7ad01e5.png)
ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62321290/80114880-47956c00-85ae-11ea-8aa1-2643b8f60a5f.png)
Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).

Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![image](https://user-images.githubusercontent.com/62321290/80114965-6267e080-85ae-11ea-9f8a-fad125abaf75.png)
Membuat List Daftar Alamat Otomatis Diperbarui

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62321290/80115147-96430600-85ae-11ea-97b7-a978dfbf6a77.png)
13. Menampilkan Data
Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
![image](https://user-images.githubusercontent.com/62321290/80115331-d1ddd000-85ae-11ea-987a-a7b4dcdf76b7.png)
Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:
![image](https://user-images.githubusercontent.com/62321290/80115470-f89c0680-85ae-11ea-8a0f-bf13a2fccac8.png)
Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.

Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62321290/80115470-f89c0680-85ae-11ea-8a0f-bf13a2fccac8.png)
Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62321290/80115616-2a14d200-85af-11ea-8b3f-698ac9843f41.png)
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.
14. Memperbarui Data
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![image](https://user-images.githubusercontent.com/62321290/80115773-5d576100-85af-11ea-9f6b-5a1e8a11a416.png)
Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62321290/80115893-7e1fb680-85af-11ea-91ca-3b3b7dd92c87.png)
Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
![image](https://user-images.githubusercontent.com/62321290/80115998-a0b1cf80-85af-11ea-9ba5-910e47a57fd6.png)
Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:![image](https://user-images.githubusercontent.com/62321290/80116082-b9ba8080-85af-11ea-8da8-575c56d974d3.png)
Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.
15. Menghapus Data
Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62321290/80116364-11f18280-85b0-11ea-85a3-0046405bdf90.png)
Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![image](https://user-images.githubusercontent.com/62321290/80116422-27ff4300-85b0-11ea-84bd-7ff8b5e4de89.png)
16. Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

ng build --base-href ./

Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![image](https://user-images.githubusercontent.com/62321290/80116631-6563d080-85b0-11ea-80cf-5cfbb47cf11f.png)
File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![image](https://user-images.githubusercontent.com/62321290/80116705-7e6c8180-85b0-11ea-9eaf-210a43bf8e79.png)
File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.




























































