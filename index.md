# Review dan Analisis Implementasi Fitur Kelas dan Peserta Kelas pada Aplikasi Web Absensi
## Daftar Isi
  - [Pendahuluan](#pendahuluan)
  - [Gambaran Umum Fitur](#gambaran-umum-fitur)
  - [Alur Pengolahan Data](#alur-pengolahan-data)
    - [Data Retrieval (Pengambilan Data)](#data-retrieval-pengambilan-data)
    - [Data Processing (Pengolahan Data)](#data-processing-pengolahan-data)
    - [Data Presentation (Penyajian Data)](#data-presentation-penyajian-data)
  - [Analisis Arsitektur MVC](#analisis-arsitektur-mvc)
    - [Model](#model)
    - [Controller](#controller)
    - [View](#view)
    - [Interaksi Model, View, dan Controller](#interaksi-model-view-dan-controller)
  - [Analisis Kode Program](#analisis-kode-program)
    - [Validasi Data Kelas](#validasi-data-kelas)
    - [Menampilkan Data Kelas](#menampilkan-data-kelas)
    - [Menambahkan Data Kelas](#menambahkan-data-kelas)
    - [Mengubah Data Kelas](#mengubah-data-kelas)
    - [Menghapus Data Kelas](#menghapus-data-kelas)
    - [Validasi Data Peserta Kelas](#validasi-data-peserta-kelas)
    - [Menampilkan Data Peserta Kelas](#menampilkan-data-peserta-kelas)
    - [Menambahkan Data Peserta Kelas](#menambahkan-data-peserta-kelas)
    - [Mengubah Data Peserta Kelas](#mengubah-data-peserta-kelas)
    - [Menghapus Data Peserta Kelas](#menghapus-data-peserta-kelas)
    - [Bagian Kode yang Paling Berperan](#bagian-kode-yang-paling-berperan)
  - [Evaluasi Implementasi](#evaluasi-implementasi)
  - [Kesimpulan](#kesimpulan)


---

## Pendahuluan

Dalam pengembangan aplikasi Web Absensi, pengelolaan data akademik menjadi salah satu bagian yang penting agar proses administrasi dapat berjalan dengan baik. Pada aplikasi yang dikembangkan terdapat fitur Kelas dan Peserta Kelas yang digunakan untuk mengelola data kelas serta data mahasiswa yang mengikuti kelas tersebut.

Fitur Kelas berfungsi untuk menyimpan informasi kelas yang tersedia pada sistem, sedangkan fitur Peserta Kelas digunakan untuk menghubungkan mahasiswa dengan kelas yang diikuti. Kedua fitur tersebut saling berkaitan dan menjadi bagian penting dalam proses pengelolaan data pada aplikasi.

Melalui artikel ini, saya akan membahas implementasi fitur Kelas dan Peserta Kelas yang telah dibuat. Pembahasan mencakup gambaran umum fitur, alur pengolahan data, penerapan arsitektur MVC, analisis kode program, serta evaluasi terhadap implementasi yang digunakan.

---

## Gambaran Umum Fitur

Pada aplikasi Web Absensi terdapat fitur Kelas dan Peserta Kelas yang digunakan untuk membantu pengelolaan data akademik. Kedua fitur ini saling berhubungan karena data peserta kelas tidak dapat dipisahkan dari data kelas yang tersedia pada sistem.

Fitur Kelas digunakan untuk mengelola informasi kelas yang tersedia. Data yang dikelola meliputi mata kuliah, dosen pengampu, nama kelas, semester, dan tahun akademik. Melalui fitur ini, pengguna dapat menambahkan data kelas baru, melihat daftar kelas, memperbarui data kelas, maupun menghapus data yang sudah tidak digunakan.

![image](./Images/FiturKelas.png)

Sedangkan fitur Peserta Kelas digunakan untuk menghubungkan mahasiswa dengan kelas yang diikuti. Dengan adanya fitur ini, pengguna dapat menentukan mahasiswa mana saja yang terdaftar pada suatu kelas. Selain itu, data peserta kelas juga dapat ditambah, diubah, maupun dihapus sesuai kebutuhan.

![image](./Images/FiturPesertaKelas.png)

Secara umum, alur kerja kedua fitur hampir sama. Ketika pengguna membuka halaman melalui browser, permintaan akan diterima oleh Controller. Selanjutnya Controller akan meminta data yang diperlukan kepada Model. Model kemudian mengambil data dari database dan mengirimkannya kembali ke Controller. Setelah itu data diteruskan ke View agar dapat ditampilkan kepada pengguna dalam bentuk halaman web.

---

## Alur Pengolahan Data

Pada fitur Kelas dan Peserta Kelas, proses pengolahan data dimulai dari pengambilan data, pengolahan data, hingga penyajian data kepada pengguna.

### Data Retrieval (Pengambilan Data)

Tahap pertama adalah pengambilan data dari database. Pada tahap ini Model bertugas menjalankan query yang diperlukan untuk mengambil data yang diminta oleh pengguna.

Sebagai contoh, ketika pengguna membuka halaman daftar kelas, Model akan mengambil data kelas beserta informasi mata kuliah dan dosen yang berhubungan dengan kelas tersebut.

### Data Processing (Pengolahan Data)

Setelah data diperoleh dari database, Controller akan memproses data tersebut. Selain menerima data dari Model, Controller juga melakukan validasi terhadap data yang dimasukkan pengguna sebelum data disimpan ke database.

Melalui proses ini, sistem dapat memastikan bahwa data yang dimasukkan sudah sesuai dengan kebutuhan aplikasi.

### Data Presentation (Penyajian Data)

Tahap terakhir adalah menampilkan data kepada pengguna. Data yang telah diproses akan dikirimkan ke View untuk ditampilkan dalam bentuk halaman web.

Dengan proses tersebut, pengguna dapat melihat daftar kelas, daftar peserta kelas, maupun hasil perubahan data yang telah dilakukan.

![image](./Images/StrukturModelMVC.png)

Secara sederhana, alur data pada aplikasi dapat digambarkan sebagai berikut:

> `User > Controller > Model > Database > Model > Controller > View > User`

---

## Analisis Arsitektur MVC

Aplikasi ini dibangun menggunakan pola MVC (Model View Controller). Pola ini digunakan agar kode lebih terstruktur dan setiap bagian memiliki tanggung jawab yang jelas.

### Model

Model bertugas mengelola seluruh proses yang berhubungan dengan database. Semua proses pengambilan data, penyimpanan data, perubahan data, dan penghapusan data dilakukan melalui bagian ini.

File yang digunakan antara lain:

```
models/Kelas.js
models/PesertaKelas.js
```

![image](./Images/folderModel.png)

Pada fitur Kelas dan Peserta Kelas, Model menjadi bagian yang sangat penting karena seluruh data disimpan dan diambil melalui bagian ini.

### Controller

Controller berfungsi sebagai penghubung antara View dan Model. Ketika pengguna melakukan suatu tindakan, Controller akan menerima permintaan tersebut dan menentukan proses yang harus dijalankan.

File yang digunakan antara lain:

```
controllers/PesertaKelas.js
controllers/KelasController.js
```

![image](./Images/folderController.png)

Selain menghubungkan View dan Model, Controller juga melakukan validasi data sebelum data disimpan ke database.

### View

View bertugas menampilkan data kepada pengguna dalam bentuk halaman web.

Beberapa halaman yang digunakan antara lain:

```
pages/kelas/list
pages/kelas/create
pages/kelas/edit

pages/peserta_kelas/list
pages/peserta_kelas/create
pages/peserta_kelas/edit
```

![image](./Images/folderView.png)

Melalui View, pengguna dapat melihat data yang telah diolah oleh sistem dan melakukan interaksi dengan aplikasi.

### Interaksi Model, View, dan Controller

Ketiga komponen tersebut saling bekerja sama dalam menjalankan fitur Kelas dan Peserta Kelas.

Saat pengguna membuka halaman daftar kelas, Controller menerima permintaan dari pengguna. Controller kemudian memanggil Model untuk mengambil data dari database. Setelah data diperoleh, Controller mengirimkan data tersebut ke View untuk ditampilkan kepada pengguna.

Proses yang sama juga terjadi pada fitur Peserta Kelas ketika pengguna menambah, mengubah, maupun menghapus data.

---

## Analisis Kode Program

### Validasi Data Kelas

Sebelum data kelas disimpan ke database, sistem akan melakukan validasi terlebih dahulu.

```javascript
function validateKelas(mata_kuliah_id, dosen_id, nama_kelas, semester, tahun_akademik) {
  const pesanError = [];

  if (!mata_kuliah_id) {
    pesanError.push("Mata kuliah wajib dipilih");
  }

  if (!dosen_id) {
    pesanError.push("Dosen wajib dipilih");
  }

  if (!nama_kelas || nama_kelas.trim() === '') {
    pesanError.push("Nama kelas tidak boleh kosong");
  }

  return pesanError;
}
```

Fungsi ini digunakan untuk memastikan bahwa data yang dimasukkan pengguna sudah lengkap sebelum disimpan ke database. Dengan adanya validasi, kemungkinan terjadinya data kosong dapat dikurangi.

![image](./Images/ValidasiKelas.png)

Selain memeriksa data yang kosong, sistem juga melakukan validasi terhadap format tahun akademik. Validasi ini dilakukan menggunakan Regular Expression (Regex) untuk memastikan bahwa pengguna memasukkan format tahun yang sesuai dengan ketentuan sistem.

```javascript
if (!/\d{4}/.test(tahun_akademik.trim())) {
    pesanError.push("Format tahun akademik tidak valid");
}
```

Melalui validasi tersebut, sistem dapat mencegah penyimpanan data tahun akademik yang tidak sesuai format sehingga kualitas data pada database dapat lebih terjaga.

### Menampilkan Data Kelas

Untuk menampilkan daftar kelas, sistem menggunakan fungsi berikut:

```javascript
function ambilSemuaKelas() {
    return db.prepare(`
        SELECT kelas.id, kelas.nama_kelas, kelas.semester, kelas.tahun_akademik,
               mata_kuliah.nama AS mata_kuliah,
               pengguna.nama AS dosen
        FROM kelas
        JOIN mata_kuliah ON kelas.mata_kuliah_id = mata_kuliah.id
        JOIN dosen ON kelas.dosen_id = dosen.id
        JOIN pengguna ON dosen.pengguna_id = pengguna.id
    `).all();
}
```

Fungsi ini mengambil data dari beberapa tabel yang saling berhubungan sehingga informasi yang ditampilkan menjadi lebih lengkap. Pengguna dapat langsung melihat nama kelas, mata kuliah, dan dosen pengampu dalam satu halaman.

### Menambahkan Data Kelas

```javascript
function buatKelas(mata_kuliah_id, dosen_id, nama_kelas, semester, tahun_akademik) {
    const stmt = db.prepare(`
        INSERT INTO kelas (mata_kuliah_id, dosen_id, nama_kelas, semester, tahun_akademik)
        VALUES (?, ?, ?, ?, ?)
    `);

    stmt.run(mata_kuliah_id, dosen_id, nama_kelas, semester, tahun_akademik);
}
```

Fungsi ini digunakan untuk menyimpan data kelas baru ke database setelah proses validasi berhasil dilakukan.

![image](./Images/FormTambahKelas.png)

### Mengubah Data Kelas

Selain menambahkan data baru, sistem juga menyediakan fungsi untuk memperbarui data kelas yang sudah tersimpan.

```javascript
function updateKelas(id, mata_kuliah_id, dosen_id, nama_kelas, semester, tahun_akademik) {
    const stmt = db.prepare(`
        UPDATE kelas
        SET mata_kuliah_id = ?, dosen_id = ?, nama_kelas = ?, semester = ?, tahun_akademik = ?
        WHERE id = ?
    `);

    stmt.run(mata_kuliah_id, dosen_id, nama_kelas, semester, tahun_akademik, id);
}
```

Fungsi ini digunakan ketika pengguna melakukan perubahan data kelas melalui halaman edit. Query UPDATE digunakan untuk memperbarui data yang sudah ada berdasarkan ID kelas yang dipilih sehingga informasi kelas dapat selalu disesuaikan dengan kondisi terbaru.

---

### Menghapus Data Kelas

Sistem juga menyediakan fungsi untuk menghapus data kelas yang sudah tidak digunakan.

```javascript
function hapusKelas(id) {
    const stmt = db.prepare(`
        DELETE FROM kelas
        WHERE id = ?
    `);

    stmt.run(id);
}
```
Fungsi ini digunakan untuk menghapus data kelas berdasarkan ID yang dipilih. Dengan adanya fungsi ini, pengguna dapat mengelola data kelas yang sudah tidak digunakan agar database tetap terorganisir.

### Validasi Data Peserta Kelas

Sama seperti fitur Kelas, fitur Peserta Kelas juga melakukan validasi sebelum data disimpan.

```javascript
function validatePesertaKelas(mahasiswa_id, kelas_id) {
  const pesanError = [];

  if (!mahasiswa_id) {
    pesanError.push("Mahasiswa wajib dipilih");
  }

  if (!kelas_id) {
    pesanError.push("Kelas wajib dipilih");
  }

  return pesanError;
}
```

Validasi ini bertujuan untuk memastikan bahwa pengguna telah memilih mahasiswa dan kelas yang sesuai sebelum data disimpan ke database.

### Menampilkan Data Peserta Kelas

```javascript
function ambilSemuaPesertaKelas() {
    return db.prepare(`
        SELECT peserta_kelas.id,
               pengguna.nama AS mahasiswa,
               kelas.nama_kelas
        FROM peserta_kelas
        JOIN mahasiswa ON peserta_kelas.mahasiswa_id = mahasiswa.id
        JOIN pengguna ON mahasiswa.pengguna_id = pengguna.id
        JOIN kelas ON peserta_kelas.kelas_id = kelas.id
    `).all();
}
```

Fungsi ini digunakan untuk menampilkan daftar peserta kelas. Data yang ditampilkan merupakan hasil penggabungan beberapa tabel sehingga pengguna dapat langsung melihat mahasiswa dan kelas yang diikutinya.

### Menambahkan Data Peserta Kelas

```javascript
function buatPesertaKelas(mahasiswa_id, kelas_id) {
    const stmt = db.prepare(`
        INSERT INTO peserta_kelas (mahasiswa_id, kelas_id)
        VALUES (?, ?)
    `);

    stmt.run(mahasiswa_id, kelas_id);
}
```

Fungsi ini digunakan untuk menyimpan hubungan antara mahasiswa dan kelas ke dalam database.

![image](./Images/FormTambahPesertaKelas.png)

### Mengubah Data Peserta Kelas

Perubahan data peserta kelas dilakukan melalui fungsi update yang tersedia pada Model.

```javascript
function updatePesertaKelas(id, mahasiswa_id, kelas_id) {
    const stmt = db.prepare(`
        UPDATE peserta_kelas
        SET mahasiswa_id = ?, kelas_id = ?
        WHERE id = ?
    `);

    stmt.run(mahasiswa_id, kelas_id, id);
}
```
Fungsi ini digunakan untuk memperbarui data peserta kelas yang sudah tersimpan. Dengan menggunakan query UPDATE, hubungan antara mahasiswa dan kelas dapat diubah tanpa perlu menghapus data terlebih dahulu.

---

### Menghapus Data Peserta Kelas

Untuk menghapus data peserta kelas, sistem menggunakan fungsi berikut:

```javascript
function hapusPesertaKelas(id) {
    const stmt = db.prepare(`
        DELETE FROM peserta_kelas
        WHERE id = ?
    `);

    stmt.run(id);
}
```
Fungsi ini digunakan untuk menghapus data peserta kelas berdasarkan ID yang dipilih. Dengan adanya fungsi ini, pengguna dapat mengelola data peserta kelas yang sudah tidak diperlukan agar data tetap rapi dan relevan.

---

### Bagian Kode yang Paling Berperan

Menurut saya, bagian kode yang paling berperan dalam implementasi fitur Kelas dan Peserta Kelas adalah fungsi-fungsi yang terdapat pada Model, khususnya fungsi yang menangani operasi CRUD (Create, Read, Update, Delete) dan query JOIN antar tabel.

Contoh yang paling penting terdapat pada fungsi `ambilSemuaKelas()` dan `ambilSemuaPesertaKelas()`. Kedua fungsi tersebut menggunakan query JOIN untuk menggabungkan data dari beberapa tabel sehingga informasi yang ditampilkan menjadi lebih lengkap. Pada fitur Kelas, sistem dapat menampilkan data kelas beserta mata kuliah dan dosen pengampu dalam satu halaman. Sedangkan pada fitur Peserta Kelas, sistem dapat menampilkan nama mahasiswa dan kelas yang diikuti tanpa perlu melakukan query secara terpisah.

Selain itu, fungsi validasi juga memiliki peran yang penting karena membantu memastikan bahwa data yang dimasukkan pengguna telah sesuai sebelum disimpan ke database. Dengan kombinasi query JOIN dan validasi data, sistem dapat menyajikan informasi yang lengkap sekaligus menjaga konsistensi data yang tersimpan.


---

## Evaluasi Implementasi

Berdasarkan hasil implementasi yang telah dilakukan, penggunaan pola MVC memberikan beberapa keuntungan.

Pertama, struktur kode menjadi lebih rapi karena setiap bagian memiliki tugas masing-masing. Model bertugas mengelola data, Controller mengatur alur proses, dan View menampilkan informasi kepada pengguna.

Kedua, kode menjadi lebih mudah dipahami dan dipelihara. Ketika terjadi perubahan pada tampilan, pengembang cukup melakukan perubahan pada bagian View tanpa harus mengubah bagian lain yang berhubungan dengan database.

Ketiga, adanya validasi membantu menjaga kualitas data yang tersimpan sehingga kesalahan akibat data kosong dapat diminimalkan.

Selain memiliki beberapa kelebihan, fitur ini masih dapat dikembangkan lebih lanjut, misalnya dengan menambahkan fitur pencarian data, filter berdasarkan semester, atau validasi yang lebih lengkap agar penggunaan aplikasi menjadi lebih nyaman.

Selain itu, penggunaan query JOIN pada fitur Kelas dan Peserta Kelas menjadi salah satu pendekatan yang efektif karena mampu menggabungkan data dari beberapa tabel dalam satu proses pengambilan data. Hal ini membuat informasi yang ditampilkan lebih lengkap dan mengurangi kebutuhan query tambahan.

Secara keseluruhan, implementasi fitur Kelas dan Peserta Kelas sudah berjalan dengan baik dan telah mendukung operasi Create, Read, Update, dan Delete (CRUD) yang dibutuhkan dalam pengelolaan data akademik.


---

## Kesimpulan

Fitur Kelas dan Peserta Kelas berhasil diimplementasikan dengan menggunakan pola MVC sehingga proses pengelolaan data menjadi lebih terstruktur dan mudah dipahami.

Fitur Kelas digunakan untuk mengelola informasi kelas, sedangkan fitur Peserta Kelas digunakan untuk menghubungkan mahasiswa dengan kelas yang diikuti. Kedua fitur tersebut mendukung operasi CRUD sehingga pengguna dapat menambah, melihat, mengubah, dan menghapus data sesuai kebutuhan.

Berdasarkan hasil analisis yang dilakukan, penggunaan MVC membantu memisahkan tanggung jawab setiap komponen sehingga kode menjadi lebih rapi, mudah dipelihara, dan lebih mudah dikembangkan pada masa mendatang. Selain itu, penerapan validasi data juga membantu menjaga kualitas data yang tersimpan pada database.
