Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.
### Tahapan Visualisasi
### 1. Menentukan Data Row
Data row dapat bersumber dari berbagai macam sumber daya terstruktur misalnya sql, json, excel, csv, atau xml. Data row tersebut harus disesuaikan dengan framework pengembangan yang kita gunakan. Misalnya jika kita menggunakan Codeigniter sebagai framework pengembangan maka data row harus tersedia dalam format array PHP. Sumber data dapat berupa sql database atau JSON file. Disini akan menggunakan file json yang telah disiapkan sebelumnya, yaitu data sales.json. File ini disimpan 

### 2. Menyusun Problem Statement
Kita perlu untuk menyusun problem statemen yang dapat menggambarkan informasi apa saja yang akan disampaikan kepada pengguna. Seperti dibawah ini :
* Bagaimana data penjualan berdasarkan region.
* Bagaimana data penjualan berdasdarkan sales.
* Bagaimana data penjualan berdasarkan produk.
* Bagaimana data penjualan berdasarkan bulan di tahun tertentu.
Tambahan Problem Statement : 
* Pendapatan Bulanan dari Hasil Penjualan
* Harga rata-rata per item tertinggi

### 3. Membuat data tabel dalam format cross tabulation
Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

### 4. Menentukan teknik visualisasi
Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.

### 5. Menentukan layout
Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi

## Membuat Grafik
### 1. Data Pendapatan Bulanan dari Hasil Penjualan
### 2. Data Harga rata-rata per item tertinggi 
* Menyusun layout dalam Codeigniter. Update file visin.php dengan menambahkan kode berikut:


* Memvisualkan data menggunakan Google Charts. Tambahkan beberapa function untuk membuat grafik, yang ditambahkan pada file controllers/Visin.php adalah seperti berikut:


