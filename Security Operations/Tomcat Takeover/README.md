# SOC ANALYST TIER 1 (LEVEL 2) - TOMCAT TAKEOVER LAB

## Skenario

Tim SOC telah mengidentifikasi aktivitas mencurigakan di server web dalam intranet perusahaan. Untuk lebih memahami situasinya, mereka telah menangkap lalu lintas jaringan untuk dianalisis. File PCAP mungkin berisi bukti aktivitas berbahaya yang menyebabkan kompromi server web Apache Tomcat. Tugas Anda adalah menganalisis file PCAP untuk memahami ruang lingkup serangan.

## Tools

- Wireshark

Fokus kita pada challenge ini adalah pada protokol smb (server message block)

### Q1. Mengingat aktivitas mencurigakan yang terdeteksi di server web, file PCAP mengungkapkan serangkaian permintaan di berbagai port, yang menunjukkan potensi perilaku pemindaian. Bisakah Anda mengidentifikasi alamat IP sumber yang bertanggung jawab untuk memulai permintaan ini di server kami?

Kita buka tab statistic -> conversation kemudian klik `tcp` dan kalau kita lakukan analisis kita bisa tahu ip yang paling banyak melakukan request adalah `14.0.0.120`.

![](images/ip.png)

Kita lihat pada gambar bahwa ip 10.0.0.130 melakukan negosiasi dengan ip 10.0.0.133. Dari proses negosiasi tersebut bahwa jelas ip 10.0.0.130 adalah penyerang karena yang mengirimkan Negotiate Protocol Request ke 10.0.0.133 dan kemudian berhasil masuk pada paket no 132.

### Q2. Berdasarkan alamat IP yang diidentifikasi terkait dengan penyerang, dapatkah Anda mengidentifikasi negara asal aktivitas penyerang?

Kita buka tab statistic -> Endpoint karena tadi kita sudah tahu ip penyerang maka kita tinggal lihat di kolom country pada ip penyerang `14.0.0.120`.

atau cara lainnya copy ip `14.0.0.120` kemudian buka web ipgeolocation dan tempel ip-nya.

![](images/country.png)

### Q3. Dari file PCAP, beberapa port terbuka terdeteksi sebagai hasil pemindaian aktif penyerang. Manakah dari port ini yang menyediakan akses ke panel admin server web?

Disini saya menggunakan filter `ip.addr == 14.0.0.120 && http.request.method=="POST"` kemudian klik kanan follow-->http disitu terdapat di bagian origin menampilkan url dan portnya.

![](images/port.png)

### Q4. Menyusul penemuan port terbuka di server kami, tampaknya penyerang berusaha menghitung dan mengungkap direktori dan file di server web kami. Alat apa yang dapat Anda identifikasi dari analisis yang membantu penyerang dalam proses pencacahan ini?

Kita bisa gunakan filter `ip.addr == 14.0.0.120 && http` kemudian bisa kita lihat setelah web selesai mengunduh tampilan webnya. Penyerang mencoba mengungkap direktori di web tersebut.

![](images/tools.png)

### Q5. Setelah menghitung direktori di server web kami, penyerang membuat banyak permintaan untuk mengidentifikasi antarmuka administratif. Direktori mana yang terkait dengan panel admin yang diungkap penyerang? (Berikan jalur termasuk garis miring terdepan, mis. /path)

Disini kita bisa gunakan lagi filter `ip.addr == 14.0.0.120 && http.request.method=="POST"` untuk menemukan path yang coba diungkap oleh penyerang bisa kita lihat pada POST disitu tertera direktori yang ingin diungkap penyerang.

![](images/manager.png)

### Q6. Setelah mengakses panel admin, penyerang memaksa login. Kredensial apa yang berhasil digunakan penyerang? (Berikan mereka dalam nama pengguna:format kata sandi)

Gunakan lagi filter `ip.addr == 14.0.0.120 && http.request.method=="POST"` namun kali ini cukup kita lihat pada paket detail dibawahnya di bagian http-->authorization disitu terdapat credential.

![](images/pass.png)


### Q7. Begitu berada di dalam panel admin, penyerang mencoba mengunggah file dengan tujuan membuat shell terbalik. Bisakah Anda mengidentifikasi nama file berbahaya ini dari data yang diambil?

Gunakan lagi filter `ip.addr == 14.0.0.120 && http.request.method=="POST"` kemudian klik kanan follow-->http lihat di baris Content-Disposition perhatikan bagian filename.

![](images/file.png)

### Q8. Setelah penyerang membuat shell terbalik di server kami, payload terhubung kembali ke mesin penyerang. Dari analisis, apa tujuan callback di IP:port format?

Disini Kita Gunakan filter `ip.src == 14.0.0.120 && tcp.flags==0x012"` untuk menampilkan syn-ack kemudian klik pada paket nya yang kedua dan lihat source port. Maka jawabannya adalah `14.0.0.120:443`.

![](images/reverse-shell.png)
