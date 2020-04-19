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
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import {MatToolbarModule} from '@angular/material/toolbar';
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MatToolbarModule 
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
Kemudian memasukkan komponen desain pada app.component.html
Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>





