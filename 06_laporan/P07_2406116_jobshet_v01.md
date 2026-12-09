### 1. Logbook Perbaikan Studi Kasus LAB (`LAB-UC06` Proses Keputusan Peminjaman)

| No | Temuan | Perbaikan yang Diperlukan | Alasan |
|----|--------|---------------------------|--------|
| 1 | Aktor dan Lifeline Objek | Menetapkan aktor `Petugas Laboratorium` serta lifeline objek `:Sistem Peminjaman` dan `:Peminjaman` | Karena hanya aktor dan kandidat class domain tersebut yang terlibat dalam proses keputusan peminjaman pada Tabel 5.10 |
| 2 | Fragmen `alt` Validasi Pengajuan | Menambahkan fragmen `alt` dengan guard `[pengajuan ditemukan & status == Menunggu Keputusan]` dan `[pengajuan tidak ditemukan \|\| status sudah berubah]` | Karena sistem harus memvalidasi keberadaan dan status awal pengajuan sebelum petugas memberikan keputusan |
| 3 | Fragmen `alt` Keputusan dan Method | Menambahkan fragmen `alt` dengan guard `[petugas menyetujui]` dan `[petugas menolak]` yang memanggil method `prosesKeputusan()` pada `:Peminjaman` | Karena perubahan status menjadi `Disetujui` atau `Ditolak` merupakan dua cabang yang saling meniadakan dan harus memanggil method yang ada pada kandidat class `Peminjaman` |
| 4 | Pesan Balasan dan Activation Bar | Mengganti garis pesan balasan menjadi garis putus-putus berpanah terbuka dan menutup activation bar tepat pada titik pengembalian hasil | Agar sesuai dengan standar notasi OMG UML 2.5.1 dan menunjukkan durasi aktif eksekusi objek dengan tepat |
| 5 | Label Status Eksplisit | Melengkapi label pesan dengan penyebutan status `Menunggu Keputusan`, `Disetujui`, dan `Ditolak` secara eksplisit | Agar alur perubahan status data peminjaman pada sequence diagram konsisten dengan tabel skenario dan activity diagram |

### 2. Logbook Pemeriksaan Tugas SIA (`SIA-UC08` Input Nilai sampai `SIA-UC09` Lihat KHS)

| No | Temuan | Perbaikan yang Diperlukan | Alasan |
|----|--------|---------------------------|--------|
| 1 | Peserta Aktor dan Objek | Memastikan lifeline hanya terdiri dari `Dosen`, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, `Admin Akademik`, dan `Mahasiswa` | Karena dokumen KHS merupakan keluaran hasil baca atas data nilai sehingga tidak boleh digambar sebagai lifeline objek domain |
| 2 | Pemanggilan Method Domain | Memastikan penyimpanan nilai menggunakan method `inputNilai()` dan publikasi nilai menggunakan method `publikasikan()` pada `:Nilai Mata Kuliah` | Agar seluruh pemanggilan method pada pesan sinkron konsisten dengan kompartemen method kandidat class SIA |
| 3 | Fragmen `alt` Validasi Nilai | Menambahkan fragmen `alt` dengan guard `[nilai dalam rentang sah (0 - 100)]` dan `[nilai di luar rentang yang sah]` | Karena sistem wajib menolak dan membatalkan penyimpanan apabila nilai yang diinput dosen berada di luar rentang yang sah |
| 4 | Alur Pengesahan dan Publikasi | Menyisipkan interaksi pengesahan oleh `Admin Akademik` sebelum `publikasikan()` dan pemberitahuan hasil studi ke `Mahasiswa` | Karena nilai yang diinput dosen tersimpan dengan status belum terpublikasi dan baru dapat diakses mahasiswa setelah disahkan dan dipublikasikan |
| 5 | Fragmen `alt` Status Publikasi KHS | Menambahkan fragmen `alt` dengan guard `[nilai semester sudah dipublikasikan]` dan `[nilai semester belum dipublikasikan]` pada alur Lihat KHS | Karena KHS hanya boleh menampilkan daftar mata kuliah, nilai, dan IPS untuk semester yang nilainya sudah resmi dipublikasikan |