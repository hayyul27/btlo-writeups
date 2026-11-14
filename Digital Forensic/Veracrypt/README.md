# Veriarty - Blue Team Labs Online (Write Up)

Blue Team Labs Online (BTLO) adalah platform latihan keamanan defensif dari Security Blue Team. Challenge **Meta** berfokus pada analisis metadata OSINT: dari dua gambar seorang penjahat, kita diminta menggali informasi yang tidak terlihat langsung digambar.

## Skenario

DI Lestrade telah mencegat transmisi dari penjahat yang dikenal sebagai Moriarty. Dia meminta teman baiknya Sherlock Holmes dan John Watson (itulah Anda) untuk menggunakan keterampilan mereka sebagai penyelidik untuk mencari tahu apa yang dia lakukan.

## Tools

Kita akan menggunakan tool :

1. hashcat
2. gpg
3. cyberchef
4. Thunderbird
5. veracrypt
6. xdg-open

**Apa jenis hash (-m flag) yang digunakan oleh hashcat untuk memecahkan password? (Format: Nomor Jenis Hash)?**

Disini saya akan menggunakan tool hashcat untuk menemukan angka atau number hash yang akan kita gunakan untuk ngecrack. Perlu diperhatikan untuk membuka file .txt disana kita mendapatkan bocoran hash yang digunakan yaitu sha256 dan AES, maka yang perlu kita cari disini number hash yang mengandung sha256.

Perintah : hashcat --example-hashes | grep -i -B2 -A2 VeraCrypt

![](image/number_hash.png)

**Apa kata sandi untuk membuka kunci wadah? (Format: Sandi)?**

Setelah mendapatkan number hash selanjutnya kita akan melakukan cracking untuk mendapatkan passwordnya. Disini kita akan crack file container.vc dengan nilai hashing yang ada pada file wordlist.

Perintah: hashcat -m 13751 -a 0 container.vc wordlist

![](image/password.png)

**Siapa nama jenderal Moriaty yang mengirim email? (Format: Nama Depan)?**

Setelah password container ditemukan di soal sebelumnya yaitu jamie, container di mount menggunakan password tersebut. Volume yang terbuka berisi 'email.eml.gpg' file ini didekripsi dengan GPG memakai private key yang juga ditemukan di dalam volume ('secret.key'):

Perintah:

gpg --import secret.key
gpg --output email.eml --decrypt email.eml.gpg

![](image/Moriarty.png)

Nah isi email yang terbaca pada email.eml adalah surat dari "Moriarty" kepada "Axel Vivvian" membahas rencana pertemuan. Namun jawaban "Axel" ditolak sistem - email ini ternyata **umpan (decoy)**.

Veracrypt mendukung fitur **hidden volume**: satu file container bisa menyimpan dua volume terpisah sejak awal dibuat, tanpa tanda fisik yang membedakan keduanya. Password biasa membuka "luar" (berisi data umpan), sementara kombinasi kunci yang berbeda membuka tersembunyi berisi data sebenarnya.

container di unmount, lalu di mount ulang menggunakan 'secret.key' sebagai **keyfile** (bukan password) dengan field password dikosongkan:

Perintah:

sudo veracrypt container.vc mount_point

Kali ini volume yang terbuka jauh lebih kecil, berisi 'POA.txt' dan 'Decode Me.jpg' - file yang berbeda yang volume sebelumnya. Kemudian buka Isi 'POA.txt' itulah surat yang sebenarnya yang ditujukan kepada **Vera** dan ditandatangani Moriarty. Nama inilah jawaban yang benar untuk soal ini.

![](image/Jendral.png)

**Di manakah pertemuan itu seharusnya berlangsung? (Format: Nama Tempat, Nama Lokasi)?**

Untuk bagian ini kita akan menggunakan tool Google Reverse Image, perlu diketahui disini kita gunakan file gambar uploaded_2.png karena gambar tersebut berisi sebuah tempat. Tinggal upload gambarnya pada tool tersebut maka hasilnya akan memberikan info detail terkait gambar tersebut berada.

![](image/reverse-image.png)

**Kapan pertemuan itu seharusnya berlangsung? (Format: 1st Februari, 12:34)?**

Untuk mencari waktu pertemuan kita bisa gunakan perintah find mount_point type -f yang akan menampilkan beberapa file, dan kita akan buka file yang belum  dibuka sebelumnya untuk menemukan waktu pertemuan yaitu file Decode Me.jpg yang belum kita buka sebelumnya. Kemudian buka filenya dengan xdg-open, setelah aku perhatikan penjahat menggunakan Sistem jam biner dalam menentukan waktunya. Untuk format jawaban tgl-bulan, jam, maka baris bulatan sebelah kiri dihitung tgl,bulan, jam, menit. Baca menggunakan sistem Jam Biner [Baca](https://www.wikihow.com/Read-a-Binary-Clock)

Perintah: find mount_point type -f
Perintah: xdg-open mount_point/Decode Me.jpg

![](image/meeting_time.png)

**disclaimer** : gambar ini sudah saya edit dengan menambahkan angka supaya memudahkan.


## Kesimpulan

Hal yang bisa kita pelajari adalah dari dua gambar saja metadata dan pencarian gambar sudah cukup untuk mengungkap perangkat yang dipakai, waktu pengambilan, catatan tersembunyi, dan lokasi. Satu foro yang diunggah tanpa membersihkan metadata bisa membocorkan informasi yang tidak disadari pemiliknya.

## Referensi
[Challenge Link](https://blueteamlabs.online/home/challenge/meta-b976cec9e2)

