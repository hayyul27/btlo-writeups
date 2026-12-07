# SOC ANALYST TIER 1 (LEVEL 2) - PSEXEC

## Skenario

Peringatan dari Intrusion Detection System (IDS) menandai aktivitas pergerakan lateral yang mencurigakan yang melibatkan PsExec. Ini menunjukkan potensi akses dan pergerakan tidak sah di seluruh jaringan. Sebagai Analis SOC, tugas Anda adalah menyelidiki file PCAP yang disediakan untuk melacak aktivitas penyerang. Identifikasi titik masuknya, mesin yang ditargetkan, tingkat pelanggaran, dan indikator penting apa pun yang mengungkapkan taktik dan tujuan mereka dalam lingkungan yang terganggu.

## Tools

- Wireshark

Fokus kita pada challenge ini adalah pada protokol smb (server message block)

### Q1. Untuk melacak aktivitas penyerang secara efektif dalam jaringan kami, dapatkah Anda mengidentifikasi alamat IP mesin yang awalnya dapat diakses oleh penyerang?

Karena kita sudah tahu yang kita analisis adalah `SMB` maka filter yang kita gunakan disini adalah `SMB2`.

![](images/ip.png)

Kita lihat pada gambar bahwa ip 10.0.0.130 melakukan negosiasi dengan ip 10.0.0.133. Dari proses negosiasi tersebut bahwa jelas ip 10.0.0.130 adalah penyerang karena yang mengirimkan Negotiate Protocol Request ke 10.0.0.133 dan kemudian berhasil masuk pada paket no 132.

### Q2. AUntuk memahami sepenuhnya sejauh mana pelanggaran, dapatkah Anda menentukan nama host mesin yang pertama kali diputar oleh penyerang?

Masih di paket no 132 untuk menemukan host yang pertama kali dimasuki, kita bisa lihat detail paket dibawah kemudian buka smb2-->session setup request-->Security Blob.

lihat dibagian NTLM Response:

![](images/host.png)

### Q3. MMengetahui nama pengguna akun yang digunakan penyerang untuk otentikasi akan memberi kita wawasan tentang sejauh mana pelanggaran tersebut. Apa nama pengguna yang digunakan oleh penyerang untuk otentikasi?

Masih di detail paket yang sama tinggal scroll ke bawah di bagian username.

![](images/user.png)

### Q4. Setelah mencari tahu bagaimana penyerang bergerak dalam jaringan kami, kami perlu tahu apa yang mereka lakukan pada mesin target. Apa nama layanan yang dapat dieksekusi yang disiapkan penyerang pada target?

Untuk menemukan layanan yang digunakan kita bisa perhatikan pada paket no 144,  Nah kemudian cek paket detail smb2-->smb2 header perhatikan sessionid nya jelas bahwa itu adalah mesin korban. Penyerang membuat file (create request) bernama `PSEXESVC.exe` pada mesin target.

![](images/exec.png)

### Q5. Kita perlu tahu bagaimana penyerang memasang layanan pada mesin yang disusupi untuk memahami taktik gerakan lateral penyerang. Ini dapat membantu mengidentifikasi sistem lain yang terkena dampak. Share jaringan manakah yang digunakan oleh PsExec untuk menginstal layanan pada mesin target?

Karena kita sudah tahu apa yang dibuat si penyerang pada mesin korban, ternyata bisa kita perhatikan pada detail paket no 144 tadi bahwa penyerang menggunakan share jaringan `ADMIN$` untuk menginstall layanan pada mesin korban.

![](images/admin.png)

### Q6. Kita harus mengidentifikasi berbagi jaringan yang digunakan untuk berkomunikasi antara dua mesin. Share jaringan mana yang digunakan PsExec untuk komunikasi?

Coba kita scroll ke paket 134-135 kita bisa lihat disana penyerang melakukan Tree Connect Request. Tree Connect Request yang diambil menunjukkan koneksi ke `\\10.0.0.133\IPC$`, menegaskan bahwa IPC$ share dimanfaatkan untuk berkomunikasa antara dua mesin selama serangan itu.

![](images/ipc.png)


### Q7. Sekarang kita memiliki gambaran yang lebih jelas tentang aktivitas penyerang pada mesin yang disusupi, penting untuk mengidentifikasi gerakan lateral lebih lanjut. Apa nama host mesin kedua yang ditargetkan penyerang untuk diputar dalam jaringan kami?

pada soal 1-6 kita berada pada interaksi antara ip penyerang (10.0.0.130) dan korban (10.0.0.133), pada soal terakhir ini kita akan mencari korban atau host yang kedua yang disusupi penyerang. Masih Pada filter `smb2` kita bisa scroll ke bawah sampai menemukan interaksi ip penyerang dengan korban barunya yaitu 10.0.0.131. Setelah itu lihat setelah penyerang melakukan negosiasi dengan korban, korban berhasil menyusup `NTLMSP_AUTH`. Kemudian buka detail paketnya smb2-->session setup request-->Security Blob.

lihat dibagian NTLM Response:

![](images/host2.png)
