No,Temuan,Perbaikan yang Diperlukan,Alasan
1. Cakupan Class dan Larangan Objek Keluaran,"Memastikan hanya terdapat tiga class domain (Peralatan, Peminjaman, dan Pengembalian) serta tidak menggambar aktor maupun dokumen keluaran (Bukti Pengajuan dan Laporan Peminjaman) sebagai kotak class",Karena aktor berada di luar sistem dan dokumen keluaran bukan merupakan class domain sesuai Tabel 7.3 Pertemuan 7 dan checklist C.4


2. Penambahan Atribut Desain (nomorPengajuan),Menambahkan atribut - nomorPengajuan: String pada class Peminjaman dengan visibility private (-),Karena pengenal pengajuan dibutuhkan pada tahap desain berdasarkan Tabel 5.1 langkah 6 dan bukan merupakan besaran hitung


3. Tipe Data Enumerasi dan Nilai Tetap,Menggunakan <<enumeration>> StatusPeminjaman (4 nilai tetap) untuk atribut status dan <<enumeration>> KondisiPeralatan (3 nilai tetap) untuk atribut kondisi serta kondisiSaatKembali,Karena himpunan nilai tertutup tidak boleh ditulis sebagai String bebas dan harus konsisten dengan state machine Pertemuan 10


4. Kesesuaian Method dan Visibility,"Menulis seluruh atribut dengan visibility private (-) dan seluruh method dengan visibility public (+) beserta tipe kembalinya (periksaKetersediaan(): boolean, periksaKondisi(): KondisiPeralatan, ajukan(): void, prosesKeputusan(): void, catatPengembalian(): void)",Agar setiap nama method sama persis dengan label pesan pada sequence diagram Pertemuan 7 dan memenuhi standar notasi OMG UML 2.5.1


5. "Jenis Relasi, Multiplisitas, dan Uji Daur Hidup",Menetapkan relasi association (Peminjaman 0..* ke Peralatan 1) serta relasi composition (wajik hitam di ujung Peminjaman 1 ke Pengembalian 0..1) dan tidak memaksakan aggregation maupun generalization,"Karena Peralatan hidup mandiri di luar peminjaman, sedangkan Pengembalian tidak bermakna tanpa Peminjaman induknya, serta tidak ada pewarisan class pada kasus LAB"
6,Pengelompokan Package dan Responsibility,Membungkus seluruh class dan enumerasi ke dalam package LabAlat serta menuliskan satu baris responsibility dan alasan tertulis multiplisitas,Agar pengelompokan modul jelas dan seluruh keputusan desain dapat ditelusuri sesuai indikator 8.1 dan 8.2


Berikut adalah laporan **Logbook Perbaikan dan Pemeriksaan Mandiri Class Diagram Desain (Pertemuan 8)** yang disusun mengikuti struktur tabel yang Anda berikan serta disesuaikan dengan isi Jobsheet Pertemuan 8 (Checklist Bagian C.4):

### 1. Logbook Perbaikan Studi Kasus LAB (`Class Diagram Desain LabAlat`)

| No | Temuan | Perbaikan yang Diperlukan | Alasan |
| --- | --- | --- | --- |
| 1 | Cakupan Class dan Larangan Objek Keluaran | Memastikan hanya terdapat tiga class domain (`Peralatan`, `Peminjaman`, dan `Pengembalian`) serta tidak menggambar aktor maupun dokumen keluaran (`Bukti Pengajuan` dan `Laporan Peminjaman`) sebagai kotak class | Karena aktor berada di luar sistem dan dokumen keluaran bukan merupakan class domain sesuai Tabel 7.3 Pertemuan 7 dan checklist C.4 |
| 2 | Penambahan Atribut Desain (`nomorPengajuan`) | Menambahkan atribut `- nomorPengajuan: String` pada class `Peminjaman` dengan visibility *private* (`-`) | Karena pengenal pengajuan dibutuhkan pada tahap desain berdasarkan Tabel 5.1 langkah 6 dan bukan merupakan besaran hitung |
| 3 | Tipe Data Enumerasi dan Nilai Tetap | Menggunakan `<<enumeration>> StatusPeminjaman` (4 nilai tetap) untuk atribut `status` dan `<<enumeration>> KondisiPeralatan` (3 nilai tetap) untuk atribut `kondisi` serta `kondisiSaatKembali` | Karena himpunan nilai tertutup tidak boleh ditulis sebagai `String` bebas dan harus konsisten dengan state machine Pertemuan 10 |
| 4 | Kesesuaian Method dan Visibility | Menulis seluruh atribut dengan visibility *private* (`-`) dan seluruh method dengan visibility *public* (`+`) beserta tipe kembalinya (`periksaKetersediaan(): boolean`, `periksaKondisi(): KondisiPeralatan`, `ajukan(): void`, `prosesKeputusan(): void`, `catatPengembalian(): void`) | Agar setiap nama method sama persis dengan label pesan pada sequence diagram Pertemuan 7 dan memenuhi standar notasi OMG UML 2.5.1 |
| 5 | Jenis Relasi, Multiplisitas, dan Uji Daur Hidup | Menetapkan relasi *association* (`Peminjaman` `0..*` ke `Peralatan` `1`) serta relasi *composition* (wajik hitam di ujung `Peminjaman` `1` ke `Pengembalian` `0..1`) dan tidak memaksakan *aggregation* maupun *generalization* | Karena `Peralatan` hidup mandiri di luar peminjaman, sedangkan `Pengembalian` tidak bermakna tanpa `Peminjaman` induknya, serta tidak ada pewarisan class pada kasus LAB |
| 6 | Pengelompokan Package dan Responsibility | Membungkus seluruh class dan enumerasi ke dalam package `LabAlat` serta menuliskan satu baris *responsibility* dan alasan tertulis multiplisitas | Agar pengelompokan modul jelas dan seluruh keputusan desain dapat ditelusuri sesuai indikator 8.1 dan 8.2 |

---

### 2. Logbook Pemeriksaan Tugas SIA (`Class Diagram Desain Akademik`)

| No | Temuan | Perbaikan yang Diperlukan | Alasan |
| --- | --- | --- | --- |
| 1 | Cakupan Class dan Larangan Class `KHS` | Memastikan diagram hanya memuat dua kotak class (`Mahasiswa` dan `Nilai Mata Kuliah`) dalam package `Akademik` tanpa menggambar `KHS` sebagai class | Karena KHS merupakan dokumen keluaran hasil baca (*read-only output*) atas data `Mahasiswa` dan `Nilai Mata Kuliah` sesuai Tabel 9.5 |
| 2 | Atribut, Enumerasi, dan Method Berparameter | Menuliskan atribut `- nilai: int` dan `- statusPublikasi: StatusPublikasi` (`Belum Terpublikasi`, `Terpublikasi`), serta method `+ inputNilai(nilai: int): void` dan `+ publikasikan(): void` pada `Nilai Mata Kuliah` | Agar selaras dengan skenario `SIA-UC08` langkah 5–6 yang menerima masukan nilai dari dosen serta label pesan pada sequence diagram Pertemuan 7 |
| 3 | Relasi Association dan Multiplisitas | Menambahkan garis *association* dengan label `nilai milik mahasiswa` serta multiplisitas `1` di ujung `Mahasiswa` dan `0..*` di ujung `Nilai Mata Kuliah` beserta alasan tertulisnya | Karena satu nilai mata kuliah dimiliki oleh tepat satu mahasiswa, sedangkan satu mahasiswa dapat memiliki banyak nilai dari mata kuliah yang diambilnya |
| 4 | Responsibility dan Catatan Keputusan Terbuka | Menuliskan masing-masing satu baris *responsibility* untuk `Mahasiswa` dan `Nilai Mata Kuliah`, serta mencantumkan catatan bahwa `Kalender Akademik` tetap menjadi keputusan terbuka | Agar tanggung jawab setiap class terdefinisi jelas dan batasan cakupan desain tetap konsisten dengan Pertemuan 7 |
| 5 | Penamaan Berkas dan Ekspor Artefak | Menyimpan berkas dengan pola penamaan `P08_<NIM>_SIA_class_v01.drawio` beserta ekspor `P08_<NIM>_SIA_class_v01.png` pada folder `04_model_analisis/P08/SIA` | Agar memenuhi ketentuan struktur workspace dan kelengkapan unggahan LMS sesuai checklist C.4

 |