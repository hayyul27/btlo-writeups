# SOC ANALYST TIER 1 (LEVEL 2) - RAMNIT LAB

## Skenario

Sistem deteksi intrusi kami telah mengingatkan kami akan perilaku mencurigakan di stasiun kerja, yang menunjukkan kemungkinan intrusi malware. Sebuah dump memori dari sistem ini telah diambil untuk analisis. Tugas Anda adalah menganalisis dump ini, melacak tindakan malware, dan melaporkan temuan utama.

## Tools

- Volatility3
- VirusTotal
- ipgeolocation

### Q1. Apa nama proses yang bertanggung jawab atas aktivitas mencurigakan tersebut?

Kita gunakan tools volatility untuk analisis file memory.dmp nya. Kita bisa gunakan perintah berikut untuk menemukan nama file yang mencurigakan:

'''
python3 vol.py -f ~/Download/temp_extract_dir/memory.dmp windows.pstree
python3 vol.py -f ~/Download/temp_extract_dir/memory.dmp windows.cmdline
'''

Gunakan salah satunya atau keduanya, scrolling untuk menemukan file yang mencurigakan.

![](images/file-suspicious.png)

### Q2. Apa jalur yang tepat dari executable untuk proses berbahaya?

Coba kita perhatikan pada gambar di Q1 bahwa disitu sudah bisa kita lihat path dari filenya atau kalau mau supaya lebih jelas gunakan perintah berikut:

'''
python3 vol.py -f ~/Download/temp_extract_dir/memory.dmp filescan | grep "filename"
'''

Isi filename dengan file mencurigakan yang ditemukan.

### Q3. Mengidentifikasi koneksi jaringan sangat penting untuk memahami strategi komunikasi malware. Alamat IP apa yang coba dihubungkan oleh malware?

Untuk menemukan IP yang coba di hubungkan oleh malware kita bisa gunakan windows.netscan pada memory.dmp kemudian lakukan analisis pada hasilnya.

![](images/ip.png)

### Q4. Untuk menentukan asal geografis spesifik serangan, Kota mana yang dikaitkan dengan alamat IP malware yang dikomunikasikan?

Untuk menemukan asal geografis serangan, kita bisa pergi ke website ipgeolocation kemudian tempel ip yang ditemukan tadi.

![](images/ipgeolocation.png)

### Q5. Hash berfungsi sebagai pengidentifikasi unik untuk file, membantu mendeteksi ancaman serupa di berbagai mesin. Apa hash SHA1 dari malware yang dapat dieksekusi?

Disini saya akan menggunakan VirusTotal untuk mengidentifikasi SHA1 dari malware tersebut. Sebelum itu kita akan buat folder baru `dump` untuk menyimpan file malware yang kita temukan tadi. Setelah membuat folder baru kita berikan perintah:

```
python3 vol.py -f ~/Download/temp_extract_dir/memory.dmp -o "dump" windows.dumpfile --pid 4628
```

Pid bisa kita temukan dengan file mencurigakan coba perhatikan lagi gambar di Q1.

![](images/dumpfile.png)

Setelah berhasil, masuk ke folder dump kemudian "CTRL+F" lalu masukan nama file malwarenya untuk mengeceknya apakah sudah tersimpan atau belum. 

![](images/folder-dump.png)

Setelah itu masukan ke VirusTotal untuk kita analisis. Untuk menemukan SHA1 nya kita bisa ke panel Detail.

![](images/sha1.png)


### Q6. Memeriksa timeline pengembangan malware dapat memberikan wawasan tentang penyebarannya. Apa cap waktu kompilasi untuk malware?

Masih berada di panel Detail scroll ke bawah di bagian `histroy`.

![](images/time.png)


### Q7. Mengidentifikasi domain yang terkait dengan malware ini sangat penting untuk memblokir komunikasi berbahaya di masa depan dan mendeteksi interaksi berkelanjutan dengan domain tersebut dalam jaringan kami. Bisakah Anda memberikan domain yang terhubung ke malware?

Kita geser ke panel Relation kemudian perhatikan bagian `Contacted URLs` dan anda bisa lihat nama domainnya.

![](images/domain.png)
