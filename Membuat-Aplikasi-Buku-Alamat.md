# LANGKAH-LANGKAH MEMBUAT APLIKASI BUKU ALAMAT

**1. Memulai Angular**

Membuat project baru Angular

Perintah : ng new buku-alamat
 
 
![image](https://user-images.githubusercontent.com/62321227/79364406-85bdda80-7f73-11ea-8b58-f3d0c0fc18f2.png)


![image](https://user-images.githubusercontent.com/62321227/79364442-8f474280-7f73-11ea-9118-244c6c02bb88.png)


![image](https://user-images.githubusercontent.com/62321227/79364476-98d0aa80-7f73-11ea-853f-d6ee28361cae.png)


![image](https://user-images.githubusercontent.com/62321227/79364491-9cfcc800-7f73-11ea-8c22-e3283079d190.png)



**2. Memasang Template**

Pastikan terminal Anda sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.

Perintah : ng add @angular/material 

![image](https://user-images.githubusercontent.com/62321227/79364513-a4bc6c80-7f73-11ea-8fbe-3f9bb0297516.png)

**3. Menerapkan Template dalam aplikasi**

Memasukkan modul komponen Material Desain kedalam modul app.module.ts

Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
 
![image](https://user-images.githubusercontent.com/62321227/79364668-dfbea000-7f73-11ea-82e0-fc294f976e65.png)


Memasukkan komponen desain pada app.component.html

Perintahnya:

![image](https://user-images.githubusercontent.com/62321227/79366299-21504a80-7f76-11ea-9104-bba9639df7b9.png)

**4. Membuat Toolbar**

Tambahkan CSS pada file app.component.css dengan kode berikut ini:
 
![image](https://user-images.githubusercontent.com/62321227/79364806-0aa8f400-7f74-11ea-9c63-a676a97458be.png)



Tambahkan modul komponen Button pada app.module.ts

Isi Seperti dibawah:
 
![image](https://user-images.githubusercontent.com/62321227/79364822-109ed500-7f74-11ea-9e63-8b5e5d234022.png)


Tambahkan button pada app.component.html didalam Toolbar

Isi seperti dibawah:
 
![image](https://user-images.githubusercontent.com/62321227/79364836-14325c00-7f74-11ea-96ce-8e8059e73d84.png)



**5. Membuat Card Daftar Alamat**

Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

Isi seperti dibawah:
 
![image](https://user-images.githubusercontent.com/62321227/79364849-17c5e300-7f74-11ea-82e2-6c9db16c6fd6.png)


Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png

Isi seperti dibawah:
 
![image](https://user-images.githubusercontent.com/62321227/79364868-1c8a9700-7f74-11ea-9912-dba89deb7e0b.png)

Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
 
![image](https://user-images.githubusercontent.com/62321227/79364881-20b6b480-7f74-11ea-8fbd-900995314124.png)

Tambahkan kode pada bagian berikut ini:

Pada app.modul.ts
 
![image](https://user-images.githubusercontent.com/62321227/79364895-24e2d200-7f74-11ea-87a8-72572f6d2889.png)



Tambahkan kode pada bagian berikut ini:
 
![image](https://user-images.githubusercontent.com/62321227/79364906-29a78600-7f74-11ea-93f4-be26f5a95613.png)


**6. Dialog Penambahan Alamat**

Untuk menambahkan dialog ikuti langkah berikut:

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
 
![image](https://user-images.githubusercontent.com/62321227/79364918-2dd3a380-7f74-11ea-92f1-57c3bb6387e6.png)


Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
 
![image](https://user-images.githubusercontent.com/62321227/79364936-31ffc100-7f74-11ea-956a-3f9abc96a441.png)


Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. 
Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
 
![image](https://user-images.githubusercontent.com/62321227/79364963-388e3880-7f74-11ea-9fec-486716325383.png)


Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
 
![image](https://user-images.githubusercontent.com/62321227/79364982-3fb54680-7f74-11ea-9693-3f32b7ec7925.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
 
![image](https://user-images.githubusercontent.com/62321227/79365000-4348cd80-7f74-11ea-80d4-9bacf004a664.png)



Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
 
![image](https://user-images.githubusercontent.com/62321227/79365017-4a6fdb80-7f74-11ea-8257-37a25daaedfc.png)


**7. Dialog Detail Alamat**

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
 
![image](https://user-images.githubusercontent.com/62321227/79365032-4e036280-7f74-11ea-9582-9858eb1ee653.png)


Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
 
![image](https://user-images.githubusercontent.com/62321227/79365041-522f8000-7f74-11ea-8996-fee009756ac1.png)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts
 
![image](https://user-images.githubusercontent.com/62321227/79365058-55c30700-7f74-11ea-939b-6d5e53c4196e.png)




Tambahkan juga komponen DetailAlamatComponent pada app.component.ts
 
![image](https://user-images.githubusercontent.com/62321227/79365076-59ef2480-7f74-11ea-93f0-77cf703d4d1f.png)


Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
 
![image](https://user-images.githubusercontent.com/62321227/79365089-5d82ab80-7f74-11ea-914c-15497ee58c1e.png)



**8. Membuat Dialog Konfirmasi Hapus Data**

membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

Perintah : ng g c dialog-konfirmasi
 
![image](https://user-images.githubusercontent.com/62321227/79365103-62475f80-7f74-11ea-967e-b4630b687f53.png)


Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog. 

![image](https://user-images.githubusercontent.com/62321227/79365123-66737d00-7f74-11ea-8cc8-02eb37c8ad03.png)


tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
 
![image](https://user-images.githubusercontent.com/62321227/79365135-6bd0c780-7f74-11ea-95a0-485db66dc986.png)


menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
 
![image](https://user-images.githubusercontent.com/62321227/79365151-6f644e80-7f74-11ea-9904-d2be7413b6c0.png)



**9. Membuat API menggunakan Codeigniter**

Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api. 

![image](https://user-images.githubusercontent.com/62321227/79365173-73906c00-7f74-11ea-97c0-88440bfc4518.png)

**10. Mengatur Koneksi HTTP Angular**

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
 
 
![image](https://user-images.githubusercontent.com/62321227/79365194-7d19d400-7f74-11ea-9c87-a031054048c3.png)

![image](https://user-images.githubusercontent.com/62321227/79365202-80ad5b00-7f74-11ea-96c2-33cce476569b.png)



Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
 
![image](https://user-images.githubusercontent.com/62321227/79365226-899e2c80-7f74-11ea-9dd1-329cfab14679.png)


Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
 
![image](https://user-images.githubusercontent.com/62321227/79365229-8c991d00-7f74-11ea-94f0-ab19ad0c0e7f.png)



membuat fungsi pada api.service.ts. Perhatikan kode berikut:
 
![image](https://user-images.githubusercontent.com/62321227/79365243-902ca400-7f74-11ea-9770-3dd139968a0f.png)


**11. Menampilkan Data Server**

Kemudian membuat database
 
![image](https://user-images.githubusercontent.com/62321227/79365254-93c02b00-7f74-11ea-9429-9169c30b0645.png)


![image](https://user-images.githubusercontent.com/62321227/79365260-9753b200-7f74-11ea-9b69-a1e7e11bb374.png)



Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
 
![image](https://user-images.githubusercontent.com/62321227/79365274-9cb0fc80-7f74-11ea-9003-03d45d2eb45e.png)



Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
 
![image](https://user-images.githubusercontent.com/62321227/79365281-a0dd1a00-7f74-11ea-8210-d111488e2cb9.png)


**12. Menampilkan Data Pada Aplikasi Angular**

update file api.service.ts sehingga menjadi seperti kode berikut:
 
![image](https://user-images.githubusercontent.com/62321227/79365284-a3d80a80-7f74-11ea-9eb1-973053029f6e.png)




Update file app.component.ts.
 
![image](https://user-images.githubusercontent.com/62321227/79365291-a89cbe80-7f74-11ea-80ec-35be7e97f02f.png)

update file app.component.html sehingga seperti pada kode berikut:
 
![image](https://user-images.githubusercontent.com/62321227/79365301-acc8dc00-7f74-11ea-852b-7480cafbf00e.png)



**13. Menambahkan Data Baru**

buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
 
![image](https://user-images.githubusercontent.com/62321227/79365318-b2262680-7f74-11ea-9dbf-baae22fb35e8.png)


buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
 
![image](https://user-images.githubusercontent.com/62321227/79365327-b6524400-7f74-11ea-8fd1-b5ab984ce150.png)



buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62321227/79365345-bbaf8e80-7f74-11ea-9248-faea91b7c398.png)


tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:


...

import { FormsModule, ReactiveFormsModule } from '@angular/forms';

...

.

.

.

@NgModule({

  ...

  imports: [

    ...

    FormsModule,

    ...

  ],

  ...

})

export class AppModule { }



![image](https://user-images.githubusercontent.com/62321227/79365374-c538f680-7f74-11ea-8a00-887ccc48de59.png)

 

**14. Membuat List Daftar Alamat Otomatis Diperbarui**

buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

perintah :

...

 buatAlamat()

  {

    const dialogRef = this.dialog.open(TambahAlamatComponent, {

      width: '450px',      

    });

    dialogRef.afterClosed().subscribe(result => {

      this.getData(); // data diambil lagi dari server saat dialog tertutup

    });

  }

 ...


![image](https://user-images.githubusercontent.com/62321227/79365401-cec25e80-7f74-11ea-8c31-bebdddeee9ff.png)

 

**15. Menampilkan Data**

sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

...

 <mat-menu #menu="matMenu">

            <button mat-menu-item (click)="detailAlamat(item)">Detail</button>

            <button mat-menu-item (click)="editAlamat(item)">Edit</button>

            <button mat-menu-item (click)="konfirmasiHapus(item)">Delete</button>

 </mat-menu>

 ...

 
![image](https://user-images.githubusercontent.com/62321227/79365428-d550d600-7f74-11ea-8524-068a76027c4d.png)


buka file app.component.ts dan sesuaikan kode dengan kode berikut:

detailAlamat(item)

  {

    const dialogRef = this.dialog.open(DetailAlamatComponent, {

      width: '450px',

      data:item // tambahan kode

    });

    dialogRef.afterClosed().subscribe(result => {

      console.log('The dialog was closed');  
   
    });

  }


 
![image](https://user-images.githubusercontent.com/62321227/79365445-dc77e400-7f74-11ea-9f91-449e3f4887de.png)


buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:


import { Component, OnInit, Inject } from '@angular/core';

import {MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
@Component({

  selector: 'app-detail-alamat',

  templateUrl: './detail-alamat.component.html',

  styleUrls: ['./detail-alamat.component.css'],  

})

export class DetailAlamatComponent implements OnInit {

  constructor(

    public dialogRef:MatDialogRef<DetailAlamatComponent>,

    @Inject(MAT_DIALOG_DATA) public data :any

  ) {}

  ngOnInit() {

  }

}


 
![image](https://user-images.githubusercontent.com/62321227/79365472-e26dc500-7f74-11ea-939e-b7efd3eb4b71.png)


buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:


![image](https://user-images.githubusercontent.com/62321227/79368156-25319c00-7f79-11ea-94af-258c3f576326.png)

<div mat-dialog-content>

<mat-list>

    <h3 matSubheader>Detail Alamat</h3>

    <mat-list-item>

        <mat-icon matListIcon>call</mat-icon>

        <h3 mat-line>{{data.hp}}</h3>

        <mat-divider></mat-divider>

    </mat-list-item>

    <mat-list-item>

        <mat-icon matListIcon>email</mat-icon>

        <h3 mat-line>{{data.email}}</h3>

        <mat-divider></mat-divider>

    </mat-list-item>

    <mat-list-item>

        <mat-icon matListIcon>place</mat-icon>

        <h3 mat-line>{{data.alamat}}</h3>

        <p mat-line>{{data.kota}}</p>

        <p mat-line>{{data.propinsi}}</p>

        <mat-divider></mat-divider>

    </mat-list-item>

</mat-list>

</div>

<mat-dialog-actions>

    <span class="spacer"></span>

    <button mat-button mat-dialog-close>Tutup</button>

  </mat-dialog-actions>


 
![image](https://user-images.githubusercontent.com/62321227/79365487-e7cb0f80-7f74-11ea-8c47-1262b7bc94e4.png)


**16. Memperbarui Data**

buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
 
![image](https://user-images.githubusercontent.com/62321227/79365507-eb5e9680-7f74-11ea-8099-1057eac05d3a.png)



sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:


editAlamat(data)

  {

    const dialogRef = this.dialog.open(TambahAlamatComponent, {

      width: '450px',

      data:data

    });

    dialogRef.afterClosed().subscribe(result => {

      this.getData();    

    });

  }

 
![image](https://user-images.githubusercontent.com/62321227/79365527-f0bbe100-7f74-11ea-9402-e105f01ec6d7.png)


sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:


import { Component, OnInit, Inject } from '@angular/core';

import { MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';

import {ApiService} from '../api.service';

@Component({

  selector: 'app-tambah-alamat',

  templateUrl: './tambah-alamat.component.html',

  styleUrls: ['./tambah-alamat.component.css']

})

export class TambahAlamatComponent implements OnInit {

  data:any={};

  constructor(

    public api:ApiService, 

    public dialogRef:MatDialogRef<TambahAlamatComponent>,

    @Inject(MAT_DIALOG_DATA) public itemData:any

    )

    {

      if(itemData != null)

      {

        this.data=itemData;

      }

    }  

  ngOnInit() {}  

  simpan(data)

  {

    if(data.id == undefined)

    {

      this.api.simpan(data).subscribe(res=>{

        this.dialogRef.close(true);

      });

    }else{

      this.api.ubah(data,data.id).subscribe(res=>{

        this.dialogRef.close(true);

      })

    }

  }

}



![image](https://user-images.githubusercontent.com/62321227/79365544-f6b1c200-7f74-11ea-9c8d-b8783c254605.png)



untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:


  buatAlamat()

  {

    const dialogRef = this.dialog.open(TambahAlamatComponent, {

      width: '450px',

      data:null

    });

    dialogRef.afterClosed().subscribe(result => {

      this.getData();

    });

  }


 

![image](https://user-images.githubusercontent.com/62321227/79365575-ff09fd00-7f74-11ea-8245-5b6aa5c0e504.png)



**17. Menghapus Data**

Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts.
 
![image](https://user-images.githubusercontent.com/62321227/79365599-04674780-7f75-11ea-8c7a-2bc1dc0e28ae.png)


Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
 
![image](https://user-images.githubusercontent.com/62321227/79365610-07face80-7f75-11ea-803d-4a4100a6b20c.png)


**18. Kemudian cek di localhost:4200**

Jika seperti dibawah ini dan dalamnya jalan semua maka semuanya telah berhasil
 
![image](https://user-images.githubusercontent.com/62321227/79365624-0e894600-7f75-11ea-9473-549d9a4ed303.png)


**19. Mendistribusikan Aplikasi ke Website**

Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

ng build --base-href ./
 
![image](https://user-images.githubusercontent.com/62321227/79365635-121ccd00-7f75-11ea-9038-0d737039d79a.png)

File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat.
 
![image](https://user-images.githubusercontent.com/62321227/79365643-15b05400-7f75-11ea-89fc-557eabf06d39.png)


Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
 
![image](https://user-images.githubusercontent.com/62321227/79365654-1a750800-7f75-11ea-9960-28f92e59a7fd.png)


### SELESAI.
