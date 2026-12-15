# Wi-Fi Router Network Plan, Config, Deploy
## Bahasa / Language
1. [Bahasa Indonesia](./documentation-id.md)
2. [English](./documentation-en.md)


## Daftar isi
1. [TL;DR](#tldr-too-long-didnt-read)
2. [Case](#case)
3. [Log Dokumentasi](#log-dokumentasi)
4. [Daftar Masalah dan Solusi](#daftar-masalah-dan-solusi)
5. [Hasil](#hasil)
6. [Pelajaran](#pelajaran)


### TL;DR (Too Long Didn't Read)
[Kembali ke daftar isi](#daftar-isi)\
Saya memiliki tugas / kewajiban untuk memutuskan router yang akan digunakan untuk suatu kost, dengan tujuan untuk memperpanjang konektivitas wifi dari router ISP ke router perpanjangan jaringan. 

Dengan gambaran kasar seperti ini: 
![Lantai Pertama](./img/wifiInstall1.png)
Gambar: Lantai pertama

![Lantai Kedua](./img/wifiInstall2.png)
Gambar: Lantai kedua

Saya riset hardware yang worth, lalu memperhitungkan kemungkinan panjang kabel tanpa kelebihan, dan juga merencanakan rute kabel yang optimal dan minim gangguan agar kabel tidak mendapatkan gangguan dari luar yang mengakibatkan kabel cepat rusak. 

Saya konfigurasi router serta merencanakan tempat router yang maksimal secara kabel untuk menjangkau kamar kost dan memastikan router memberikan jaringan optimal agar tidak menggangu pengguna dengan jaringan lambat pada saat dipakai.

### Log Dokumentasi
[Kembali ke daftar isi](#daftar-isi)\
Ada yang membangun kost 2 lantai dan dia memiliki wifi router ISP yang dipasang pada rumahnya. Awalnya pemilik berpikir router ISP ditaruh di kost saja dan itu sudah akan menjadi solusi kost memiliki jaringan Wi-Fi yang dapat digunakan. Namun saya memberitahu bahwa "bisa namun nanti kalau ada jaringan yang tidak optimal dan mengakibatkan aktivitas yang sangat bergantung dengan jaringan Wi-Fi terganggu akan memperburuk citra kost itu sendiri". Lalu karena saya memberikan informasi tersebut saya menawarkan diri untuk merancang solusi untuk permasalahannya tersebut. Lalu pemilik kost setuju. 

Untuk desain kost kurang lebih seperti ini:

![Lantai Pertama](./img/wifiInstall1.png)
Gambar: Lantai pertama

![Lantai Kedua](./img/wifiInstall2.png)
Gambar: Lantai kedua


Saya pada saat itu tidak tahu secara dalam mengenai router, makanya saya riset tentang router dahulu, apa yang harus diperhatikan saat membeli router, dan apakah router dapat menjadi solusi yang tepat untuk masalah ini. Setelah riset saya mendapati bahwa
1. Router dapat menyelesaikan masalah ini
2. Router bagus itu penting untuk jaringan yang optimal
3. Jenis RJ45 juga berpengaruh terhadap kecepatan yang dipancarkan router

setelah saya riset lebih dalam lagi saya mendapati bahwa 
1. 2 Router AX12 dari TP-Link sudah lebih dari cukup untuk menyelesaikan masalah ini, saya memilih router ini agar future proof dalam segi tidak mudah rusak dan ketika pemilik kost ingin menambah kecepatan router ini dapat mengikuti kecepatan router ISP dengan baik. 
2. Saya memutuskan juga untuk membeli kabel RJ45 tipe Cat6, saya membeli ini karena alasan Future Proof agar jika kedepannya ingin upgrade kecepatan jaringan Router ISP router tidak terbottleneck karena masalah RJ45, dan saya juga berpikir agar "Sekali beli tidak berpikir lagi"

Sebelum membeli RJ45 saya memperhitungkan jarak dan kira kira letak router yang maksimal untuk mengetahui jarak RJ45 yang maksimal agar mengetahui jarak yang pas agar tidak membeli kabel dengan panjang yang berlebihan dan menghemat budget. 

Saya juga konfigurasi router dan langsung dipasang dengan rute yang sudah saya rencanakan, saat pemasangan router, router tidak langsung dipasang permanen, namun diletakkan sementara disuatu tempat lalu saya test. Per lantai apakah router dapat memberikan jaringan maksimal terhadap kamar atau tidak, ini penting dilakukan agar per kamar tidak memiliki masalah jaringan yang akan mengganggu aktivitas penhuni kost. Setelah trial error test tempat dan jaringan optimal router ditemukan tempat router yang maksimal.

### Daftar masalah dan solusi
[Kembali ke daftar isi](#daftar-isi)
1. Kost 2 lantai memerlukan wifi extender agar tidak berlangganan lebih dari 1 ISP, menggunakan router untuk extend router wifi ISP 

```
Menggunakan 2 router dan 2 kabel RJ45 dengan panjang sesuai Router ISP ke target tempat router. Untuk memancarkan jaringan Wifi dengan optimal.
```

2. Perencanaan rute dari router ISP dipastikan lewat tempat yang tidak merusak kabel RJ45
```
Melihat kondisi lapangan dan memperhitungkan resiko apakah lewat jalur tertentu akan memiliki kemungkinan merusak kabel.
```

3. Trial error untuk tempat router agar mendapatkan jaringan yang maksimal
```
Saat router dipasang tidak langsung dipasang permanen, namun pasang sementara dan di test dahulu di tempat yang krusial akan digunakan.
```

### Hasil
[Kembali ke daftar isi](#daftar-isi)

Pemilik kost hanya berlangganan 1 ISP dan bisa memberikan kost jaringan yang maksimal dengan budget yang tidak terlalu tinggi.

Router berjalan dengan baik tanpa gangguan apapun, memberikan jaringan maksimal juga kepada penghuni kost.


### Pelajaran
[Kembali ke daftar isi](#daftar-isi)
1. Riset mengenai hardware yang saya butuhkan untuk menyelesaikan masalah
2. Belajar bagaimana konfigurasi router
3. Belajar bagaimana merencanakan rute hubungan antar router di lapangan
4. Belajar bahwa router tidak hanya dipasang, namun dipastikan bisa menyelesaikan tugasnya dengan baik atau tidak, yaitu memberikan jaringan yang optimal