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


















