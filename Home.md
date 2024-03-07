### PERKENALAN
Algoritma merupakan sekumpulan instruksi untuk mengerjakan suatu perintah. Buku ini akan menjelaskan beberapa algoritma yang dipilih karena mereka cepat dan dapat menyelesaikan permasalahan yang menarik. Algoritma yang disertakan dalam buku ini dapat diimplementasikan dalam bahasa pemrograman yang kalian suka, tetapi akan lebih banyak penjelasan implementasi pada bahasa pemrograman python. Perlu diingat, implementasi dari suatu algoritma dapat dikatakan tidak berguna jika tidak memahami kemampuan antar algoritma.

### PENCARIAN BINER
Binary Search merupakan sebuah algoritma, dimana input dari biner search merupakan sejumlah elemen yang terurut secara alfabetik. Jika elemen yang ingin kita cari terdapat pada list yang terurut tersebut, maka pencarian biner akan mengembalikan ke lokasi dari elemen tersebut. Jika elemen yang dicari tidak ditemukan, maka pencarian biner akan mengembalikan nilai null. Contoh studi kasus permasalahan pencarian, tebakan pilihan angka saya antara 1-100 dengan percobaan seminimal mungkin, pada setiap tebakan saya akan memberitahu apakah tebakan tersebut lebih tinggi, lebih rendah, atau tepat. Semisal kalian menebak dari angka 1,2,3,4...,dst. Maka kira-kira akan menjadi seperti ini :



Ketika kalian menebak angka 1, karena itu bukan pilihan angka saya dan lebih rendah dari pilihan saya maka saya bilang terlalu rendah, begitupun seterusnya hingga angka yang dicari ditemukan, ini dikenal dengan Simple Search dimana setiap tebakan kalian hanya mengeliminasi satu angka. Jika angka yang saya pilih adalah 99, maka kalian memerlukan 99 kali percobaan untuk dipasang. Maka dari itu, digunakanlah teknik Binary Search. Dimulai dari angka 50 yaitu merupakan nilai tengah. Jika angka 50 merupakan tebakan yang tetap salah dan masih lebih rendah, namun kalian sudah mengeliminasi setengah angka-angkanya. Setelah diketahui 1-50 adalah lebih rendah, maka tebakan selanjutnya adalah 75 dimana angka tersebut merupakan nilai tengah dari 51-100. Ketika saya bilang terlalu tinggi, namun lagi-lagi kalian sudah mengeliminasi setengah dari angka-angkanya. Teknik Binary Search adalah kalian menebak angka tengahnya sehingga kalian selalu mengeliminasi setangah dari angka yang diberikan. Berikutnya adalah angka 63 yang merupakan diantara 50 dan 75 dan masih terbilang tinggi, maka tebakan selanjutnya merupakan 57 dan diperoleh bahwa itu merupakan angkanya.

Simple Search dapat membutuhkan hingga 240,000 langkah jika kata yang kalian cari berada di halaman terakhir pada suatu buku, namun pada setiap langkah pada Binary Search, kalian memangkas kata yang kalian cari menjadi setengahnya hingga kalian sampai pada satu kata yang dicari sehingga jika dibandingkan dengan Simple Search , Pencarian Biner hanya membutuhkan 18 langkah. Secara umum, untuk elemen sejumlah n, maka pada Binary Search akan membutuhkan tahapan log2n pada kondisi terburuknya dimana pada Simple Search akan membutuhkan n tahapan.

### Logaritma
Logaritma merupakan kebalikan eksponensial.



Jika terdapat 1024 elemen, menggunakan Binary Search hanya memerlukan 10 pemeriksaan, sedangkan Simple Search memerlukan 1024 pemeriksaan.
Konsep logaritma tersebut penting untuk memahami topik lebih jauh.
Manfaat menggunakan pencarian biner untuk daftar yang diurutkan dijelaskan, seperti pencarian lebih cepat.
Implementasi pencarian biner dengan Python dimulai.



Cara menemukan indeks tengah adalah dengan menambahkan indeks terendah dengan indeks tertinggi dan dibagi dengan 2. Nilai dari indeks tengah secara otomatis akan dibulatkan ke bawah.

### Pencarian Biner dengan Python

