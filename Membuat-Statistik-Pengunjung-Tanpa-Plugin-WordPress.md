Bagi pengguna WordPress, membuat statistik sederhana tanpa plugin menjadi lebih mudah dengan berbagai plugin yang tersedia. Anda dapat menggunakan plugin analitik untuk melacak jumlah kunjungan, sumber trafik, dan perilaku pengunjung di situs Anda. Beberapa plugin yang populer antara lain Google Analytics, Jetpack, dan MonsterInsights.

Beberapa hari lalu saya mencoba eksperimen membuat kode statistik sederhana untuk backend halaman (page) dan postingan. kode ini memanfaatkan [Jarvis AI](https://jarvisai.id/) untuk menghasilkan kode PHP function yang sederhana. cara kerjanya sangat simpel, yaitu menghitung jumlah klik halaman/postingan berdasarkan IP. jadi saya membuatnya **limit 1×24 jam**. berapapun single post atau single page yang di klik maka akan dihitung 1 klik perhari.

![Post count view](https://i.ibb.co.com/kx4DPJw/post-counter.jpg)

Untuk membuat kodenya, silahkan kopi paste PHP function ini:

Ambil [dari sana](https://github.com/sinarkreasi/simple-count/blob/main/simple-count-wp)
Bisa dikopas ke file function.php pada theme atau bisa pakai [WPCode](https://kompetensi.net/ulasan/wp-code-solusi-potongan-kode/)

Dengan menggunakan statistik sederhana di WordPress, Anda dapat:

Melihat Jumlah Kunjungan: Anda dapat memantau jumlah total kunjungan halaman/postingan.
Limitasi per IP: Kode ini membatasi berdasarkan IP pengguna 1×24 Jam.
Kekurangan: ya karena simpel, cuma itu saja yang bisa dicover. ini sebagai pelengkap menu saja atau kalau lagi males buka [Google Analytics](https://kompetensi.net/pelatihan/google-analytics-4/). sebaiknya pakai plugin kalau mau lebih lengkap atau kompleks.