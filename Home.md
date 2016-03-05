**## Makalah TCP/IP**

BAB I
PENDAHULUAN
1.1  Latar Belakang
 Dalam era globalisasi dan teknologi saat ini, penggunaan komputer sebagai salah satu alat teknologi informasi sangat dibutuhkan hampir disetiap perusahaan. Penggunaan perangkat komputer sebagai perangkat pendukung manajemen dan pengolahan data adalah sangat tepat dengan mempertimbangkan kuantitas dan kualitas data, dengan demikian penggunaan perangkat komputer dalam setiap informasi sangat mendukung system pengambilan keputusan. Dalam perkembangannya hingga pada jaringan, dimana setiap perangkat komputer dapat berinteraksi dengan dengan komputer lainnya, dari jaringan lokal hingga jaringan global yang disebut internet. Dalam makalah ini penulis akan mencoba menjelaskan tahapan awal mengenai bagaimana sebuah komputer atau lebih dapat saling terkoneksi satu sama lain. Adapun yang dimaksud oleh penulis mengenai tahapan awal tersebut adalah pengaturan serta penjelasan mengenai TCP/IP.
1.2  Tujuan
Adapun tujuan yang hendak dicapai dalam penulisan makalah ini adalah sebagai berikut :
a.     Menambah pengetahuan penulis mengenai TCP/IP
b.     Sebagai nilai untuk Kuis Besar I Mata Kuliah Desain Manajemen Jaringan
c.     Menjelaskan apa yang dimaksud dengan TCP/IP dan IP Address.
d.     Menjelaskan fungsi dari TCP/IP

BAB II
PEMBAHASAN
2.1 Pengertian TCP/IP
       TCP/IP (Transmission Control Protocol/Internet Protocol) jika diterjemahkan adalah Protokol Kendali Transmisi/Protokol Internet, adalah gabungan dari protokol TCP (Transmission Control Protocol) dan IP (Internet Protocol) sebagai sekelompok protokol yang mengatur komunikasi data dalam proses tukar-menukar data dari satu komputer ke komputer lain di dalam jaringan internet yang akan memastikan pengiriman data sampai ke alamat yang dituju. Protokol ini tidaklah dapat berdiri sendiri, karena memang protokol ini berupa kumpulan protokol (protocol suite). Protokol ini juga merupakan protokol yang paling banyak digunakan saat ini, karena protokol ini mampu bekerja dan diimplementasikan pada lintas perangkat lunak (software) di berbagai sistem operasi Istilah yang diberikan kepada perangkat lunak ini adalah TCP/IP stack. Protokol TCP/IP dikembangkan pada akhir dekade 1970-an hingga awal 1980-an sebagai sebuah protokol standar untuk menghubungkan komputer-komputer dan jaringan untuk membentuk sebuah jaringan yang luas (WAN). TCP/IP merupakan sebuah standar jaringan terbuka yang bersifat independen terhadap mekanisme transport jaringan fisik yang digunakan, sehingga dapat digunakan di mana saja. Protokol ini menggunakan skema addressing yang sederhana yang disebut sebagai alamat IP (IP Address) yang mengizinkan hingga beberapa ratus juta komputer untuk dapat saling berhubungan satu sama lainnya di Internet. Protokol ini juga bersifat routable yang berarti protokol ini cocok untuk menghubungkan sistem-sistem berbeda (seperti Microsoft Windows dan keluarga UNIX) untuk membentuk jaringan yang heterogen. Protokol TCP/IP selalu berevolusi seiring dengan waktu, mengingat semakin banyaknya kebutuhan terhadap jaringan komputer dan Internet. Pengembangan ini dilakukan oleh beberapa badan, seperti halnya Internet Society (ISOC), Internet Architecture Board (IAB), dan Internet Engineering Task Force (IETF). Macam-macam protokol yang berjalan di atas TCP/IP, skema addressing, dan konsep TCP/IP didefinisikan dalam dokumen yang disebut sebagai Request for Comments (RFC) yang dikeluarkan oleh IETF.
2.2 Arsitektur
Arsitektur TCP/IP tidaklah berbasis model referensi tujuh lapis OSI, tetapi menggunakan model referensi DARPA.  TCP/IP merngimplemenasikan arsitektur berlapis yang terdiri atas empat lapis. Empat lapis ini, dapat dipetakan (meski tidak secara langsung) terhadap model referensi OSI. Empat lapis ini, kadang-kadang disebut sebagai DARPA Model, Internet Model, atau DoD Model, mengingat TCP/IP merupakan protokol yang awalnya dikembangkan dari proyek ARPANET yang dimulai oleh Departemen Pertahanan Amerika Serikat.
Setiap lapisan yang dimiliki oleh kumpulan protokol (protocol suite) TCP/IP diasosiasikan dengan protokolnya masing-masing. Protokol utama dalam protokol TCP/IP adalah sebagai berikut:

Protokol lapisan aplikasi: bertanggung jawab untuk menyediakan akses kepada aplikasi terhadap layanan jaringan TCP/IP. Protokol ini mencakup protokol Dynamic Host Configuration Protocol (DHCP), Domain Name System (DNS), Hypertext Transfer Protocol (HTTP), File Transfer Protocol (FTP), Telnet, Simple Mail Transfer Protocol (SMTP), Simple Network Management Protocol (SNMP), dan masih banyak protokol lainnya. Dalam beberapa implementasi stack protokol, seperti halnya Microsoft TCP/IP, protokol-protokol lapisan aplikasi berinteraksi dengan menggunakan antarmuka Windows Sockets (Winsock) atau NetBIOS over TCP/IP (NetBT)
Protokol lapisan antar-host: berguna untuk membuat komunikasi menggunakan sesi koneksi yang bersifat connection-oriented atau broadcast yang bersifat connectionless. Protokol dalam lapisan ini adalah Transmission Control Protocol (TCP) dan User Datagram Protocol (UDP).                                                                                                   
Protokol lapisan internetwork: bertanggung jawab untuk melakukan pemetaan (routing) dan enkapsulasi paket-paket data jaringan menjadi paket-paket IP. Protokol yang bekerja dalam lapisan ini adalah Internet Protocol (IP), Address Resolution Protocol (ARP), Internet Control Message Protocol (ICMP), dan Internet Group Management Protocol (IGMP).
Prtokol lapisan antarmuka jaringan: bertanggung jawab untuk meletakkan frame-frame jaringan di atas media jaringan yang digunakan. TCP/IP dapat bekerja dengan banyak teknologi transport, mulai dari teknologi transport dalam LAN (seperti halnya Ethernet dan Token Ring), MAN dan WAN (seperti halnya dial-up modem yang berjalan di atas Public Switched Telephone Network (PSTN), Integrated Services Digital Network (ISDN), serta Asynchronous Transfer Mode (ATM)).
2.3 Addressing
    Protokol TCP/IP menggunakan dua buah skema addressing yang dapat digunakan untuk mengidentifikasikan sebuah komputer dalam sebuah jaringan atau jaringan dalam sebuah internetwork, yakni sebagai berikut:
IP Addressing yang berupa alamat logis yang terdiri atas 32-bit (empat oktet berukuran 8-bit) yang umumnya ditulis dalam format http://www.xxx.yyy.zzz. Dengan menggunakan subnet mask yang diasosiasikan dengannya, sebuah alamat IP pun dapat dibagi menjadi dua bagian, yakni Network Identifier (NetID) yang dapat mengidentifikasikan jaringan lokal dalam sebuah internetwork dan Host identifier (HostID) yang dapat mengidentifikasikan host dalam jaringan tersebut. Sebagai contoh, alamat 205.116.008.044 dapat dibagi dengan menggunakan subnet mask 255.255.255.000 ke dalam Network ID 205.116.008.000 dan Host ID 44. Alamat IP merupakan kewajiban yang harus ditetapkan untuk sebuah host, yang dapat dilakukan secara manual (statis) atau menggunakan Dynamic Host Configuration Protocol (DHCP) (dinamis).

![](http://image.slidesharecdn.com/pengenalanip-140416211103-phpapp01/95/pengenalan-ip-37-638.jpg?cb=1397682833)

2.4 Pengertian IP Address
Pengertian IP Address (Internet Protocol Address) adalah suatu identitas numerik yang dilabelkan kepada suatu alat seperti komputer, router atau printer yang terdapat dalam suatu jaringan komputer yang menggunakan internet protocol sebagai sarana komunikasi. IP address memiliki dua fungsi, yakni:

- Sebagai alat identifikasi host atau antarmuka pada jaringan. Fungsi ini diilustrasikan seperti nama orang sebagai suatu metode untuk mengenali siapa orang tersebut. dalam jaringan komputer berlaku hal yang sama.
-Sebagai alamat lokasi jaringan. Fungsi ini diilustrasikan seperti alamat rumah kita yang menunjukkan lokasi kita berada. Untuk memudahkan pengiriman paket data, maka IP address memuat informasi keberadaannya. Ada rute yang harus dilalui agar data dapat sampai ke komputer yang dituju.

IP address menggunakan bilangan 32 bit. Sistem ini dikenal dengan nama Internet Protocol version 4 atau IPv4. Saat ini IPv4 masih digunakan meskipun sudah ada IPv6 yang diperkenalkan pada tahun 1995. Hal ini dikarenakan tingginya pertumbuhan jumlah komputer yang terkoneksi ke internet. Maka dibutuhkan alamat yang lebih banyak yang mampu mengidentifikasi banyak anggota jaringan.

2.5 Format IP Address
Sebenarnya addressing pada IP address menggunakan bilangan biner. Namun supaya lebih mudah ditulis dan dibaca oleh manusia, maka IP address ditulis dengan bilangan 4 desimal yang masing-masing dipisahkan oleh titik. Format penulisan ini disebut sebagai dotted-decimal notation. Setiap bilangan desimal merupakan nilai dari satu oktet atau delapan bit alamat IP. Sebagai contoh adalah sebagai berikut:
192.168.1.1
Jika dikonversi menjadi bilangan biner adalah sebagai berikut:
11000000.10101000.1.1
            Struktur IP address terdiri atas dua bagian yaitu bagian networkID dan hostID. NetworkID menunjukkan ID alamat jaringan tempat host-host berada, sedangkan hostID adalah bagian yang menunjukkan host itu berada. Sederhananya, networkID seperti nama jalan sedangkan hostID adalah nomor rumah dijalan tersebut.

![](http://www.patartambunan.com/wp-content/uploads/2013/12/pembagaian-kelas-ip-address.png)

2.6 Service
Berikut ini merupakan layanan tradisional yang dapat berjalan pada protokol TCP/IP:
File Transfer
File Transfer Protocol (FTP) memungkinkan pengguna komputer yang satu untuk dapat mengirim ataupun menerima berkas ke sebuah host di dalam jaringan. Metode otentikasi yang digunakannya adalah penggunaan nama pengguna (user name) dan password, meskipun banyak juga FTP yang dapat diakses secara anonim (anonymous), alias tidak berpassword.
Remote login
Network terminal Protocol (telnet) memungkinkan pengguna komputer dapat melakukan log in ke dalam suatu komputer di dalam suatu jaringan secara jarak jauh. Jadi hal ini berarti bahwa pengguna menggunakan komputernya sebagai perpanjangan tangan dari komputer jaringan tersebut
Computer mail.
Computer Mail Digunakan untuk menerapkan sistem surat elektronik.
Network File System (NFS).
Network File System digunakan sebagai Pelayanan akses berkas-berkas yang dapat diakses dari jarak jauh yang memungkinkan klien-klien untuk mengakses berkas pada komputer jaringan, seolah-olah berkas tersebut disimpan secara lokal.
Remote Execution
Remote Execution digunakan pengguna komputer untuk menjalankan suatu program tertentu di dalam komputer yang berbeda. Biasanya berguna jika pengguna menggunakan komputer yang terbatas, sedangkan ia memerlukan sumber yg banyak dalam suatu sistem komputer.  Ada beberapa jenis remote execution, ada yang berupa perintah-perintah dasar saja, yaitu yang dapat dijalankan dalam system komputer yang sama dan ada pula yg menggunakan sistem Remote Procedure Call (RPC), yang memungkinkan program untuk memanggil subrutin yang akan dijalankan di sistem komputer yg berbeda.
Name server
Name Server digunakan sebagai penyimpanan basis data nama host yang digunakan pada Internet
2.7 Fungsi IP Address
IP address memiliki dua fungsi, yakni:
Sebagai alat identifikasi host atau interface pada jaringan. Fungsi ini diilustrasikan seperti nama orang sebagai suatu metode untuk mengenali siapa orang tersebut. dalam jaringan komputer berlaku hal yang sama.
Sebagai alamat lokasi jaringan. Fungsi ini diilustrasikan seperti alamat rumah kita yang menunjukkan lokasi kita berada. Untuk memudahkan pengiriman paket data, maka IP address memuat informasi keberadaannya. Ada rute yang harus dilalui agar data dapat sampai ke komputer yang dituju.
IP address menggunakan bilangan 32 bit. Sistem ini dikenal dengan nama Internet Protocol version4 atau IPv4. Saat ini IPv4 masih digunakan meskipun sudah ada IPv6 yang diperkenalkan pada tahun 1995. Hal ini dikarenakan tingginya pertumbuhan jumlah komputer yang terkoneksi ke internet. Maka dibutuhkan alamat yang lebih banyak yang mampu mengidentifikasi banyak anggota jaringan.
2.8 Pembagian Kelas IP Address
IP Address Kelas A, merupakan IP address dengan jumlah yang sangat besar, sehingga biasanya digunakan untuk jaringan yang sangat besar dengan jumlah host yang sangat banyak. Contoh penggunaan IP address : 113.46.5.6 , 113 berfungsi sebagai network ID sedangkan 46.5.6 berfungsi sebagai host ID
IP Address Kelas B, merupakan IP address dengan jumlah host yang sedang, jumlah maksimal host berkisar 65.534 host, sehingga IP ini cocok untuk jaringan dengan jumlah host yang tidak terlalu besar dan tidak terlalu kecil. Contoh penggunaan IP address Kelas B adalah : 132.92.121.1 , 132.92 berfungsi sebagai network ID sedangkan 121.1 berfungsi sebagai host ID.
IP Address Kelas C, merupakan IP address dengan jumlah host yang sangat kecil sehingga IP address ini digunakan untuk jaringan kecil seperti disekolah-sekolah, dikantor-kantor maupun instansi perumahan, jumlah maksimal host pada IP address ini hanya 254 host. Contoh penggunaan IP Address Kelas C adalah : 192.168.1.2 , 192.168.1 merupakan network ID dan 2 merupakan host ID-nya.

![](https://basobasri.files.wordpress.com/2010/02/class-ip.jpg)

2.9 Subnet Mask
Nilai subnet mask berfungsi untuk memanajemen jumlah host. Dengan subnet mask, router dapat menentukan bagian mana yang menunjukkan alamat jaringan (Network ID) dan bagian mana yang menunjukkan alamat host (Host ID). Format subnet mask terdiri dari 32 bit yang setiap 8 bitnya di pisahkan dengan tanda titik (dot). Pada subnet mask default, bit yang menunjukkan alamat jaringan di isi dengan biner 1 semua sedang bit yang menunjukkan alamat host di isi dengan biner 0 semua. Berikut merupakan tabel dari subnet mask default.
2.10 Pengertian Subnetting
Subnetting adalah teknik memecah suatu jaringan besar menjadi jaringan yang lebih kecil dengan cara mengorbankan bit Host ID pada subnet mask untuk dijadikan Network ID baru. Subnetting dilakukan untuk tujuan memadukan teknologi dari topologi jaringan yang berbeda, membatasi jumlah node dalam satu segmen jaringan dan mereduksi lintasan transmisi yang ditimbulkan oleh broadcast maupun collision pada saat transmisi data. Subnetting dilakukan dengan mengambil beberapa bit HOST untuk dijadikan bit NETWORK, sehingga terjadi pemindahan “garis pemisah” antara bit-bit network dengan bit-bit host, dengan memperhatikan kebutuhan jumlah Nomor Host untuk setiap Subnet.
Dua alasan utama melakukan subnetting:
1.      Mengalokasikan IP address yang terbatas supaya lebih efisien. Jika internet terbatas oleh alamat-alamat di kelas A, B, dan C, tiap network akan memliki 254, 65.000, atau 16 juta IP address untuk host devicenya. Walaupun terdapat banyak network dengan jumlah host lebih dari 254, namun hanya sedikit network (kalau tidak mau dibilang ada) yang memiliki host sebanyak 65.000 atau 16 juta. Dan network yang memiliki lebih dari 254 device akan membutuhkan alokasi kelas B dan mungkin akan menghamburkan percuma sekitar 10 ribuan IP address.
2.      Alasan kedua adalah, walaupun sebuah organisasi memiliki ribuan host device, mengo-perasikan semua device tersebut di dalam network ID yang sama akan memperlambat network. Cara TCP/IP bekerja mengatur agar semua komputer dengan network ID yang sama harus berada di physical network yang sama juga. Physical network memiliki domain broadcast yang sama, yang berarti sebuah medium network harus membawa semua traffic untuk network. Karena alasan kinerja, network biasanya disegmentasikan ke dalam domain broadcast yang lebih kecil – bahkan lebih kecil – dari Class C address.
2.11 Perhitungan Subnetting
Penghitungan subnetting bisa dilakukan dengan dua cara, cara binary yang relatif lambat dan cara khusus yang lebih cepat. Pada hakekatnya semua pertanyaan tentang subnetting akan berkisar di empat masalah: Jumlah Subnet, Jumlah Host per Subnet, Blok Subnet, dan Alamat Host – Broadcast.
Jumlah subnet adalah banyaknya binary 1 pada octec terakhir subnetmask untuk kelas C, 2 oktet terakhir untuk kelas B, dan 3 oktet terakhir untuk kelas A.Jumlah Host per Subnet adalah banyaknya binary 0 pada oktet terakhir subnet.Sedangkan Blok Subnet adalah nilai oktet terakhir subnetmask.
2.12 Jenis Subnetting
Subnetting terbagi menjadi 2 metode yaitu:
CIDR (Classless Inter-Domain Routing)
Metode ini digunakan ketika sebuah jaringan komputer akan dibagi menjadi beberapa subnet dengan jumlah host yang sama rata. Misalnya sebuah perusahaan yang memiliki komputer sebanyak 100 unit yang akan dihubungkan atau dikoneksikan dan dibagi sama rata menjadi 5 ruangan yang masing-masing 20 komputer. Contoh tersebut menjelaskan bahwa setiap subnet memiliki jumlah host yang sama rata.
VLSM (Variable Length Subnet Mask)
Metode ini digunakan ketika sebuah jaringan komputer akan dibagi menjadi beberapa subnet dengan jumlah host yang sesuai dengan kebutuhan masing-masing subnet. Misalnya sebuah perusahaan akan membangun jaringan komputer yang akan dibagi menjadi 3 divisi dengan masing-masing divisi memiliki 110 host, 12 host, dan 61 host. Berdasarkan ilustrasi tersebut digambarkan bahwa setiap subnet memiliki jumlah host yang tidak sama, sesuai kebutuhan masing-masing subnet.

![](http://3.bp.blogspot.com/-Xp5RpMH51Lw/TicFohmZsYI/AAAAAAAAAE0/vs5xu39EPUQ/s1600/Graphic4.jpg)

2..13 Pengertian Supernetting
Supernetting merupakan kebalikan dari Subnetting, dimana dalam hal ini penambahan jumlah Host dalam jaringan dilakukan dengan meminjam beberapa bit network untuk dijadikan bit Host dalam membentuk IP-Address pada Supernet, dengan memperhatikan jumlah Nomor Host yang akan digabung.
Manfaat dari supernetting adalah mempersingkat routing table sebuah router sehingga menghemat memori pada router tersebut.
2.14 Perhitungan Supernetting
Adapun pengaturan IP address tidak sembarangan. Berikut akan dijelaskan pengaturan IP address dengan prosedur Supernetting. Adapun prosedurnya sebagai berikut : Pada Supernet bit Host yang bernilai nol semua berfungsi sebagai Supernet Address,  bit Host yang bernilai satu semua berfungsi sebagai Broadcast Address.
Pada proses netmasking, IP-Address untuk Supernet-mask ditentukan dengan mengganti semua bit Network dengan bit 1, dan mengganti semua bit Host (termasuk bit Host yang dipinjam dari bit Network) dengan bit 0.


Daftar Pustaka :
http://yadicucuklauk.blogspot.com/2011/11/subnetting-dan-supernetting.html
https://emilianovianti.wordpress.com/2010/11/28/subnetting-dan-supernetting/
http://makalahjaringandasar.blogspot.com/
http://rintosetiawan14.blogspot.com/2012/04/contoh-makalah-jaringan-komputer-tcpip.html
http://mulyadyadi.blogspot.com/2010/08/apa-yang-di-maksud-dengan-tcpip.html