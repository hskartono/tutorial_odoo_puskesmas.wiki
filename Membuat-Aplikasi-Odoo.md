Dalam tutorial ini, kita akan mempelajari cara membuat aplikasi yang nantinya akan di install ke dalam Odoo. Aplikasi yang akan dibuat adalah aplikasi Puskesmas. Fitur dari aplikasi ini adalah:
1. Informasi data pasien dan dokter
3. Informasi poliklinik
4. Informasi jadwal dokter dan poliklinik.
5. Proses registrasi

Dalam aplikasi ini, staff puskesmas dapat melakukan pendataan pasien. Data pasien ini akan disimpan dalam sebuah tabel dengan nama `pasien`. Staff kemudian dapat juga membuat data dokter yang nantinya akan disimpan dalam tabel dengan nama `dokter`.
Berikutnya, staff dapat mengatur poliklinik apa saja yang ada di dalam puskesmas dan jadwal dari masing-masing dokter yang akan bertugas pada poliklinik tersebut.

Data poliknlinik akan disimpan dalam tabel `poliklinik` sedangkan informasi jadwal dokter akan disimpan dalam tabel `jadwal`.

Setelah seluruh data disiapkan, Staff kemudian dapat membuka pendaftaran. Pendaftaran di input manual oleh staff dengan membuat data `registrasi` baru, yaitu mengisikan nama pasien yang akan diperiksa, poliklinik tujuan dan sesi/jadwal dari poli yang akan dikunjungi. Status pendaftaran setelah berhasil di registrasi adalah `Terdaftar`.

Ketika pasien dipanggil untuk diperiksa, maka staff dapat merubah statusnya menjadi `Diperiksa`. Begitu juga ketika pasien telah selesai diperiksa, staff dapat merubah statusnya menjadi `Selesai`.

## Membuat Aplikasi Baru

Aplikasi puskesmas yang akan dibuat ini, akan kita letakkan di folder addon yang sudah di konfigurasi sebelumnya, yaitu di folder `C:\odoo\addons`.

Buat folder dengan nama `puskesmas` di dalam folder `C:\odoo\addons`. Kita akan meletakkan file aplikasi yang akan kita buat ini di dalam folder `C:\odoo\addons\puskesmas`.

Sebuah aplikasi odoo wajib menambahkan file dengan nama `__manifest__.py` yang akan berisi informasi untuk aplikasi/modul tersebut dan file dengan nama `__init__.py` yang akan berisi import file python dari folder-folder lain di dalam folder `puskesmas`.

Biasanya, pembagian folder-nya adalah sebagai berikut:
| Folder | Keterangan |
| --- | --- |
| models | Digunakan untuk menyimpan file source code python untuk model/business model. |
| views | Digunakan untuk menyimpan file data yang digunakan untuk membuat tampilan dan menu. File data ini dibuat dalam format xml. |
| security | Digunakan untuk menyimpan file data untuk konfigurasi security / hak akses. File data ini dibuat dalam format csv. |
| controllers | Digunakan untuk menyimpan file source code python untk handle http request. |
| demo | Digunakan untuk menyimpan file data yang akan di populate jika user memilih untuk menginstall data demo. |

Buat file `__init__.py` pada `C:\odoo\addons\puskesmas`, untuk saat ini kita biarkan kosong file ini.

Berikutnya, buat file `__manifest__.py` pada `C:\odoo\addons\puskesmas`. File ini akan berisi dictionary python dan digunakan oleh odoo untuk mendapatkan informasi mengenai aplikasi puskesmas ini. Contoh isi dari file `__manifest__.py` ini adalah sebagai berikut:

```py
{
  'name': 'Aplikasi Manajemen Puskesmas',
  'version': '13.0.1.0.0',
  'category': 'Hospitality',
  'summary': 'Aplikasi manajemen puskesmas dan klinik kecil',
  'description': """
  Aplikasi Manajemen Puskesmas merupakan aplikasi yang dapat digunakan untuk melakukan manajemen data pasien,
  dokter dan klinik di suatu puskesmas atau klinik kecil.
  """,
  'website': 'https://amn.co.id',
  'author': 'Harry S. Kartono',
  'depends': ['web','base'],
  'data': [],
  'installable': True,
  'application': True,
}
```

Notes: Pada odoo versi sebelumnya, file `__manifest__.py` ini dikenal dengan nama `__openerp__.py`.

Berikut adalah penjelasan dari field-field keterangan yang ada pada file datas.

| Nama Field | Keterangan |
| --- | --- |
| name | |
| version | |
| category | |
| summary | |
| description | |
| website | |
| author | |
| dependes | |
| data | |
| installable | |
| application | |