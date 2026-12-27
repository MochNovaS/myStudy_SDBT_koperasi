# D1 - Perancangan Basis Data Terdistribusi

## Koperasi Simpan Pinjam Sejahtera Nusantara

Nama : Mochamad Nova Setyawan  
NIM : 20230801314  
Mata Kuliah : Sistem Basis Data Terdistribusi

Repository: https://github.com/MochNovaS/myStudy_SDBT_koperasi

## 1. Latar Belakang

Koperasi Simpan Pinjam Sejahtera Nusantara merupakan organisasi
fiktif yang memiliki kantor pusat di Tangerang serta dua kantor
cabang di Jakarta dan Bandung.

Setiap cabang melayani kegiatan pendaftaran nasabah, penyimpanan
uang, penarikan, transfer, dan pengelolaan pinjaman.

Apabila seluruh kegiatan bergantung pada satu database pusat,
gangguan jaringan dapat menghambat pelayanan di kantor cabang.
Oleh karena itu, setiap cabang diberikan database sendiri untuk
mengelola transaksi lokal.

Kantor pusat menerima salinan data yang diperlukan untuk
menyusun laporan dan memantau kegiatan operasional cabang.

## 2. Tujuan Perancangan

1. Membagi penyimpanan data berdasarkan wilayah operasional.
2. Mengurangi ketergantungan terhadap koneksi kantor pusat.
3. Melindungi informasi pribadi nasabah.
4. Menjaga konsistensi saldo pada transfer antarcabang.
5. Mempermudah penelusuran riwayat perubahan data.
6. Menyediakan mekanisme pemulihan ketika terjadi gangguan.

## 3. Arsitektur Sistem

Sistem dirancang menggunakan tiga simpul utama PostgreSQL
yang dijalankan melalui Docker Compose.

| Simpul | Database | Port Host | Fungsi |
|---|---|---|---|
| Pusat | koperasi_pusat | 5432 | Pelaporan dan pemantauan |
| Jakarta | koperasi_jakarta | 5433 | Transaksi cabang Jakarta |
| Bandung | koperasi_bandung | 5434 | Transaksi cabang Bandung |

### Diagram Arsitektur

```mermaid
flowchart TD
    A[Aplikasi Python dan Koordinator 2PC]
    B[(Database Pusat)]
    C[(Database Jakarta)]
    D[(Database Bandung)]

    A --> B
    A --> C
    A --> D
    C -->|Replikasi Asinkron| B
    D -->|Replikasi Asinkron| B
```

Setiap cabang bertanggung jawab terhadap data nasabah
di wilayahnya. Transaksi yang melibatkan dua cabang
dikoordinasikan menggunakan Two-Phase Commit.

## 4. Perancangan Tabel

| Nama Tabel | Keterangan |
|---|---|
| cabang | Informasi kantor cabang |
| nasabah | Informasi umum nasabah |
| nasabah_sensitif | Informasi pribadi nasabah |
| rekening | Informasi rekening dan saldo |
| transaksi | Riwayat transaksi keuangan |
| pinjaman | Informasi pinjaman nasabah |
| audit_log | Riwayat akses dan perubahan data |
| transaction_log | Status transaksi terdistribusi |

### Entity Relationship Diagram

```mermaid
erDiagram
    CABANG ||--o{ NASABAH : memiliki
    NASABAH ||--|| NASABAH_SENSITIF : mempunyai
    NASABAH ||--o{ REKENING : membuka
    NASABAH ||--o{ PINJAMAN : mengajukan
    REKENING ||--o{ TRANSAKSI : mencatat
    TRANSACTION_LOG ||--o{ TRANSAKSI : mengoordinasikan

    CABANG {
        varchar kode_cabang PK
        varchar nama_cabang
        varchar kota
    }

    NASABAH {
        varchar id_nasabah PK
        varchar nama
        varchar kode_cabang FK
        date tanggal_daftar
    }

    NASABAH_SENSITIF {
        varchar id_nasabah PK, FK
        bytea nik_terenkripsi
        bytea alamat_terenkripsi
        bytea telepon_terenkripsi
    }

    REKENING {
        varchar no_rekening PK
        varchar id_nasabah FK
        decimal saldo
        varchar status
    }

    TRANSAKSI {
        varchar id_transaksi PK
        varchar global_id FK
        varchar no_rekening FK
        varchar jenis_transaksi
        decimal nominal
        timestamp waktu_transaksi
    }

    PINJAMAN {
        varchar id_pinjaman PK
        varchar id_nasabah FK
        decimal jumlah_pinjaman
        decimal sisa_pinjaman
        varchar status
    }

    AUDIT_LOG {
        uuid id_log PK
        varchar global_id
        varchar username
        varchar nama_simpul
        varchar aktivitas
        varchar nama_tabel
        timestamp waktu
        varchar hasil
    }

    TRANSACTION_LOG {
        varchar global_id PK
        varchar status
        timestamp waktu
    }
```

Diagram tersebut merupakan rancangan logis sistem.
Hubungan transaksi antarsimpul menggunakan global_id
yang dikelola oleh koordinator.

Foreign key fisik hanya diterapkan pada tabel yang
berada dalam database yang sama.

## 5. Fragmentasi Data

### 5.1 Fragmentasi Horizontal

Fragmentasi horizontal dilakukan dengan membagi baris
data nasabah berdasarkan kode cabang.

Contoh data sebelum fragmentasi:

| ID Nasabah | Nama | Kode Cabang |
|---|---|---|
| JKT001 | Andi | JKT |
| JKT002 | Budi | JKT |
| BDG001 | Siti | BDG |
| BDG002 | Rina | BDG |

Seluruh data pada contoh merupakan data fiktif.

Fragmen Jakarta:

```sql
SELECT *
FROM nasabah
WHERE kode_cabang = 'JKT';
```

Fragmen Bandung:

```sql
SELECT *
FROM nasabah
WHERE kode_cabang = 'BDG';
```

Pembagian tersebut membuat setiap cabang dapat mengakses
data lokal tanpa mengambil seluruh data dari kantor pusat.

Tabel rekening, transaksi, dan pinjaman mengikuti lokasi
cabang pemilik rekening atau nasabah.

Data nasabah dari kedua cabang dapat direkonstruksi
menggunakan UNION ALL pada tampilan yang menghubungkan
kedua fragmen.

```sql
SELECT * FROM nasabah_jakarta
UNION ALL
SELECT * FROM nasabah_bandung;
```

Setiap nasabah hanya memiliki satu cabang asal.
Penggunaan kode cabang dan ID unik mencegah duplikasi
antarfragmen.

### 5.2 Fragmentasi Vertikal

Fragmentasi vertikal dilakukan dengan memisahkan kolom
informasi umum dan informasi sensitif nasabah.

Tabel nasabah:

- id_nasabah
- nama
- kode_cabang
- tanggal_daftar

Tabel nasabah_sensitif:

- id_nasabah
- nik_terenkripsi
- alamat_terenkripsi
- telepon_terenkripsi

Kedua tabel dihubungkan menggunakan id_nasabah.

Contoh rekonstruksi data:

```sql
SELECT
    n.id_nasabah,
    n.nama,
    n.kode_cabang,
    n.tanggal_daftar,
    s.nik_terenkripsi,
    s.alamat_terenkripsi,
    s.telepon_terenkripsi
FROM nasabah n
JOIN nasabah_sensitif s
ON n.id_nasabah = s.id_nasabah;
```

Pemisahan ini memudahkan pengaturan hak akses.
Sebagai contoh, petugas yang hanya memeriksa saldo tidak
perlu diberikan akses terhadap NIK nasabah.

### 5.3 Ketepatan Fragmentasi

Rancangan fragmentasi memperhatikan tiga ketentuan berikut.

1. Completeness

   Seluruh data nasabah memiliki lokasi penyimpanan
   berdasarkan cabang asalnya.

2. Reconstruction

   Data horizontal dapat digabungkan menggunakan UNION ALL,
   sedangkan data vertikal menggunakan JOIN.

3. Disjointness

   Satu nasabah hanya berada pada satu fragmen horizontal.
   Pada fragmentasi vertikal, id_nasabah dipertahankan
   sebagai kolom penghubung.

## 6. Alokasi Fragmen

| Data | Jakarta | Bandung | Pusat |
|---|---|---|---|
| Data cabang | Salinan | Salinan | Utama |
| Nasabah Jakarta | Utama | Tidak | Terbatas |
| Nasabah Bandung | Tidak | Utama | Terbatas |
| Identitas sensitif Jakarta | Utama | Tidak | Tidak |
| Identitas sensitif Bandung | Tidak | Utama | Tidak |
| Rekening Jakarta | Utama | Tidak | Replika laporan |
| Rekening Bandung | Tidak | Utama | Replika laporan |
| Transaksi Jakarta | Utama | Tidak | Replika |
| Transaksi Bandung | Tidak | Utama | Replika |
| Pinjaman Jakarta | Utama | Tidak | Replika laporan |
| Pinjaman Bandung | Tidak | Utama | Replika laporan |
| Audit log | Lokal | Lokal | Gabungan |
| Log keputusan 2PC | Partisipan | Partisipan | Koordinator |

Kantor pusat hanya menerima kolom yang dibutuhkan untuk
pelaporan. Informasi seperti NIK, alamat lengkap, dan nomor
telepon tidak disertakan dalam replika laporan.

## 7. Strategi Replikasi

Strategi yang digunakan untuk pelaporan adalah replikasi
asinkron menggunakan PostgreSQL Logical Replication.

Perubahan data pada cabang dikirimkan ke pusat setelah
transaksi lokal berhasil disimpan.

Pemilihan replikasi asinkron didasarkan pada beberapa
pertimbangan:

1. Transaksi lokal tidak harus menunggu respons pusat.
2. Gangguan jaringan tidak langsung menghentikan pelayanan lokal.
3. Beban komunikasi antarcabang dapat dikurangi.
4. Laporan pusat masih dapat menerima keterlambatan pembaruan.

Kelemahan strategi ini adalah adanya kemungkinan perbedaan
sementara antara data pusat dan cabang.

Sebagai contoh, transaksi yang baru dilakukan di Jakarta
mungkin belum langsung terlihat pada laporan pusat.

Untuk mengatasinya, sistem memantau keterlambatan replikasi
dan menampilkan waktu pembaruan terakhir pada laporan.

Pemeriksaan saldo untuk transaksi dilakukan pada database
cabang pemilik rekening.

Replika pelaporan dipisahkan dari replika cadangan yang
digunakan untuk pemulihan database.

## 8. Analisis Eksekusi Kueri dan Biaya Transmisi

Kantor pusat membutuhkan informasi total saldo nasabah
dari setiap cabang.

Terdapat dua alternatif pelaksanaan kueri yang dapat
dibandingkan.

### 8.1 Asumsi Pengujian

| Parameter | Nilai |
|---|---|
| Rekening Jakarta | 10.000 baris |
| Rekening Bandung | 10.000 baris |
| Ukuran satu baris | 200 byte |
| Ukuran hasil agregasi per cabang | 32 byte |
| Bandwidth efektif | 10 Mbps |
| RTT jaringan | 20 ms |

Angka tersebut merupakan asumsi perancangan dan akan
digunakan sebagai dasar perbandingan.

### 8.2 Alternatif Pertama

Seluruh data rekening dikirimkan ke pusat untuk dihitung.

```sql
SELECT * FROM rekening;
```

Perhitungan ukuran data:

20.000 x 200 byte = 4.000.000 byte

4.000.000 byte = 4 MB

Waktu transmisi ideal:

(4.000.000 x 8) / 10.000.000 = 3,2 detik

### 8.3 Alternatif Kedua

Perhitungan total saldo dilakukan pada masing-masing cabang.
Kantor pusat hanya menerima hasil perhitungan.

```sql
SELECT SUM(saldo) AS total_saldo
FROM rekening;
```

Perhitungan ukuran data:

2 x 32 byte = 64 byte

Waktu transmisi ideal:

(64 x 8) / 10.000.000 = 0,0000512 detik

### 8.4 Perbandingan Biaya

| Parameter | Alternatif 1 | Alternatif 2 |
|---|---|---|
| Data dikirim | 4.000.000 byte | 64 byte |
| Waktu transmisi | 3,2 detik | 0,0000512 detik |
| Lokasi agregasi | Pusat | Cabang |

Persentase penghematan data:

(1 - 64 / 4.000.000) x 100%

= 99,9984%

Perhitungan menggunakan asumsi kedua cabang berbagi
bandwidth efektif sebesar 10 Mbps.

Jika kedua permintaan dikirim bersamaan dengan tambahan
satu RTT sebesar 20 ms, estimasi waktu komunikasi menjadi
3,22 detik dan 0,0200512 detik.

Perhitungan belum memasukkan overhead protokol, waktu
pemrosesan database, dan pengiriman ulang paket.

### 8.5 Kesimpulan Analisis Kueri

Alternatif kedua dipilih untuk pengambilan ringkasan
langsung dari cabang karena jumlah data yang dikirim
jauh lebih kecil.

Untuk laporan rutin, kantor pusat dapat menggunakan
replika lokal agar tidak perlu mengirim permintaan
ke setiap cabang secara berulang.

## 9. Rancangan Transaksi Two-Phase Commit

Sebagai contoh, nasabah Jakarta melakukan transfer
Rp200.000 kepada nasabah Bandung.

| Kondisi | Jakarta | Bandung | Total |
|---|---:|---:|---:|
| Sebelum transfer | 1000000 | 500000 | 1500000 |
| Setelah berhasil | 800000 | 700000 | 1500000 |
| Setelah dibatalkan | 1000000 | 500000 | 1500000 |

### Fase Prepare

1. Koordinator membuat ID transaksi global.
2. Jakarta memeriksa saldo pengirim.
3. Bandung memeriksa rekening penerima.
4. Kedua cabang menyiapkan perubahan saldo.
5. Setiap cabang mengirimkan status kesiapan.

### Fase Commit

Jika kedua cabang siap, koordinator menyimpan keputusan
COMMIT secara permanen dan mengirimkannya ke kedua cabang.

Jika salah satu cabang menolak sebelum keputusan commit
dibuat, koordinator menetapkan ABORT.

Apabila jaringan terputus setelah peserta menyatakan siap,
peserta menunggu keputusan koordinator sebelum menyelesaikan
transaksi.

## 10. Rancangan Keamanan Data

| Peran | Hak Akses |
|---|---|
| Administrator | Pemeliharaan dan konfigurasi database |
| Teller | Pelayanan transaksi melalui prosedur |
| Supervisor | Persetujuan koreksi transaksi |
| Analis | Membaca laporan terbatas |
| Auditor | Membaca riwayat audit |

Setiap pengguna memperoleh hak akses sesuai kebutuhan
pekerjaannya.

Data sensitif direncanakan menggunakan enkripsi dengan
pengelolaan kunci terpisah dari database. Komunikasi
antarsimpul dilindungi menggunakan TLS.

Setiap aktivitas penting dicatat dengan informasi
pengguna, waktu, simpul, tindakan, objek, hasil akses,
dan ID transaksi global apabila tersedia.

## 11. Keterkaitan dengan SDGs

### SDG 16.10

Pembatasan akses berdasarkan peran membantu menjaga
kerahasiaan informasi nasabah. Pencatatan aktivitas
juga memudahkan pemeriksaan apabila terjadi penyalahgunaan
hak akses.

### SDG 9.c

Penggunaan database terdistribusi memungkinkan kantor
cabang tetap memberikan pelayanan lokal ketika koneksi
menuju kantor pusat mengalami gangguan.

Rancangan ini mendukung pemanfaatan teknologi informasi
yang lebih andal pada wilayah dengan kondisi jaringan
yang berbeda.

## 12. Kesimpulan

Pembagian data berdasarkan wilayah memungkinkan setiap
cabang mengelola transaksi lokal secara mandiri.

Fragmentasi vertikal membantu membatasi akses terhadap
informasi pribadi nasabah. Replikasi asinkron digunakan
untuk memenuhi kebutuhan pelaporan pusat, sedangkan
Two-Phase Commit digunakan untuk menjaga konsistensi
transaksi antarcabang.

Keberhasilan rancangan ini akan diverifikasi melalui
pengujian hak akses, audit, kegagalan simpul, dan
gangguan jaringan pada tahap implementasi.