# Installasi Odoo 13 Pada Windows 10

Pada bab ini, akan dibahas langkah demi langkah untuk menginstall odoo 13 pada sistem operasi windows 10. Kita akan menggunakan odoo installer agar prosesnya lebih mudah dan cepat. Di bab ini juga akan dibahas cara mengaktifkan developer mode agar aplikasi odoo kita bisa digunakan untuk mengembangkan aplikasi baru yang bisa di install di odoo.

## Download Installer

Installer odoo dapat di download pada url berikut https://www.odoo.com/id_ID/page/download isikan data anda, kemudian klik pada Odoo 13 Community edition untuk mulai men-download file setup odoo. Pada installer odoo ini juga terdapat installer server postgresql dan python.

Jalankan file installer, pertama anda akan disambut dengan screen selamat datang.

![image](https://user-images.githubusercontent.com/17846575/207535048-0de00c3f-604f-4280-9c93-545a32f8a499.png)

Klik next untuk melanjutkan ke screen berikutnya, lanjutkan terus hingga muncul screen pemilihan fitur apa yang akan di install. Pilih Odoo dan Postgresql database jika anda ingin menginstall juga database server postgresql nya.

![image](https://user-images.githubusercontent.com/17846575/207535208-a0722990-0699-4298-b0c4-780ff1793f30.png)

Klik next, maka akan muncul informasi server postgresql yang akan digunakan oleh odoo. Jika postgresql menggunakan yang sudah ada, silahkan isikan informasi credential-nya agar odoo dapat terkoneksi dan membuat database di server postgresql.

![image](https://user-images.githubusercontent.com/17846575/207535594-2fe9a5ac-ef72-4dc7-8a59-7c40835c0490.png)

Klik next, kembali. Tentukan lokasi installasi odoo. Klik next kembali dan tunggu hingga proses installasi selesai.

![image](https://user-images.githubusercontent.com/17846575/207535761-c03c525b-634b-430d-9158-0111d18fa2be.png)

Jika sudah selesai, maka akan muncul screen seperti dibawah ini.

![image](https://user-images.githubusercontent.com/17846575/207535846-93ef30a0-3822-42be-9b6b-101b2e81c885.png)

Ceklis pada Start Odoo dan klik tombol `Finish`. Anda akan dibawa ke halaman setup login odoo. Secara default, service odoo juga akan dijalankan.

![image](https://user-images.githubusercontent.com/17846575/207536093-642274f9-a4df-4c9d-87ae-73a57785bbfc.png)

Isikan informasi login, kemudian klik tombol Create Database, otomatis database akan di populate, informasi login dibuatkan dan secara otomatis anda akan login sebagai administrator dan dibawa ke halaman application installer odoo.

![image](https://user-images.githubusercontent.com/17846575/207536295-b5ccc143-e2e8-446f-b6ab-c18f8697e2d1.png)

Sampai disini proses installasi odoo suda selesai dilakukan. Langkah berikutnya adalah merubah konfigurasi agar odoo mencari addon pada lokasi yang akan kita tentukan.

## Setup File Konfigurasi Odoo
Buat folder `addons` pada folder `c:\odoo`

![image](https://user-images.githubusercontent.com/17846575/207537311-35768239-dba1-4abe-afd0-04753464bd92.png)

Buka file `odoo.conf` pada folder `C:\Program Files (x86)\Odoo 13.0\server`

![image](https://user-images.githubusercontent.com/17846575/207540206-7edd9f09-a58f-4e4d-a9d7-0c1cd8467090.png)

Tambahkan pada konfigurasi `addons_path` path ke lokasi addon yang tadi kita buat, yaitu di `C:\odoo\addons`
Folder ini akan kita gunakan untuk menyimpan file-file addon custom yang akan kita develop. Agar konfigurasi baru ini bisa di gunakan, maka service odoo ini perlu di restart.

Untuk me-restart service ini, buka cmd dengan run as administrator. Kemudian gunakan perintah berikut:
```cmd
net stop odoo-server-13.0 && net start odoo-server-13.0
```

![image](https://user-images.githubusercontent.com/17846575/207558569-981eb92a-74da-4075-a95c-e8eb12eddca0.png)

## Mengaktifkan Debug Mode
Agar kita dapat menginstall aplikasi yang kita buat ke dalam odoo, maka perlu mengaktifkan debug mode pada aplikasi odoo.
Menu untuk mengaktifkan debug mode ini ada di dalam setting, tetapi menu setting ini tidak akan muncul sebelum kita menginstall salah satu aplikasi. Untuk saat ini, kita install terlebih dahulu module Product & Pricelists.

Pada search bar ketikan `product` kemudian hilangkan filter App, maka di daftar aplikasi akan muncul modul `Product & Pricelists`.

![image](https://user-images.githubusercontent.com/17846575/207560184-4de1b157-2a1c-41b6-974e-f25dc26021ad.png)

Klik Install untuk menginstall module product & price lists.

Setelah proses installasi selesai, klik pada menu kemudian pilih `Settings`. Akan muncul `General Settings`, scroll ke bawah hingga ke bagian `Developer Tools`. Klik pada link `Activate the developer mode` untuk mengaktifkan debug mode.

![image](https://user-images.githubusercontent.com/17846575/207560594-457d8e00-5e14-4314-a22f-724a126f67d3.png)

Klik kembali `Menu` kemudian pilih `App` maka pada bagian atas akan muncul menu-menu baru seperti gambar dibawah ini.

![image](https://user-images.githubusercontent.com/17846575/207561151-7dac54ae-c906-4615-97a9-74c7f7e361f2.png)

Sampai disini odoo sudah siap digunakan untuk membuat dan test aplikasi atau modul baru.