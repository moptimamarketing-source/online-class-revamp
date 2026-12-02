# Rancangan: Game Latihan "Misi Tunggu"

> Ini **latihan**, bukan produk yang diluluskan. Semua data adalah **rekaan**. Hanya **orang dewasa** yang mencuba. Tiada sambungan ke sistem sebenar dan tiada API berbayar. Tiada papan pendahulu atau perbandingan antara pemain. Perkataan yang digunakan adalah perkataan umum, bukan kandungan modul.
>
> Tanda **[Cadangan]** bermaksud idea yang belum diputuskan. Tanda **[Soalan Boss]** bermaksud Raihan belum tahu jawapannya.

## 1. Masalah yang nak diselesaikan

Murid menunggu giliran tanpa buat apa-apa. Bila murid tak buat apa-apa, ibu bapa boleh membuat aduan.

**Matlamat (jawapan Raihan):** murid mengisi masa menunggu dengan game yang berfaedah.

Game "Misi Tunggu" ialah aktiviti ringkas untuk murid yang sedang menunggu. Jenis game: **sambung kata** (sesuai untuk kelas membaca).

## 2. Siapa guna

- **Pengguna sebenar pada masa depan (jika dipakai kelak):** murid umur 4 hingga 12 tahun, di telefon, komputer atau tablet.
- **Untuk latihan ini:** hanya orang dewasa (Raihan dan Boss) yang mencuba.
- Skrin perlu senang dibaca di ketiga-tiga peranti.

## 3. Aliran

**Bila murid main:** selepas giliran 1-ke-1 sendiri dengan cikgu habis, murid diberi Misi Tunggu sehingga giliran seterusnya tiba (menurut jadual dalam dokumen projek: paling lama 15 minit sekali tunggu). Ini cadangan dalam dokumen projek, bukan keputusan Boss.

1. Pemain buka game.
2. Pemain masukkan nama panggilan. Jika salah, game tolak dan beritahu sebabnya.
3. Pemain nampak 3 tahap. Hanya Tahap 1 terbuka pada mulanya.
4. Pemain pilih Tahap 1. Game tunjuk satu perkataan dan beberapa pilihan jawapan.
5. Pemain pilih satu jawapan. Game terus tunjuk betul atau salah, dan jawapan yang betul (pembetulan).
6. Selepas semua soalan tahap itu, game tunjuk skor.
7. Jika skor cukup, tahap seterusnya terbuka. Jika tak cukup, tahap seterusnya kekal tertutup.
8. Pemain boleh main semula tahap yang sama.
9. Jika pemain tutup atau refresh halaman, nama, skor dan tahap yang terbuka masih ada.

## 4. 3 fungsi

1. **Mula dan simpan nama:** terima nama panggilan, tolak yang tak sah, simpan di komputer sendiri (penyimpanan dalam pelayar).
2. **Main satu tahap:** tunjuk soalan, pemain pilih jawapan, tunjuk pembetulan, kira skor.
3. **Buka tahap dan main semula:** buka tahap seterusnya bila skor cukup, dan benarkan ulang tahap.

Perbezaan tahap: semakin tinggi tahap, **perkataan semakin panjang** dan **pilihan jawapan semakin banyak**. Semua tahap guna **pilih jawapan daripada beberapa pilihan** (tiada menaip).

## 5. Peraturan automatik

**Tahap seterusnya terbuka bila skor cukup.**

Contoh latihan (angka ini boleh diubah Boss):

- **3 tahap, setiap tahap 5 soalan** (jawapan Raihan; jumlah 15 soalan)
- 1 mata untuk setiap jawapan betul; jawapan salah tak ditolak mata **[Cadangan]**
- Lulus bila dapat **4 daripada 5**. Raihan rasa angka ini munasabah, tetapi Boss boleh ubah angka ini.
- Contoh masa menunggu untuk latihan: **5 minit** (angka latihan sahaja, bukan fakta kelas)

Jika skor 3 daripada 5: tahap seterusnya kekal tertutup, murid boleh diberi pembetulan dan boleh cuba semula.

## 6. Bila input ditolak

| Input | Ditolak? | Mesej ringkas |
|---|---|---|
| Nama panggilan kosong | Ya | "Sila isi nama panggilan." |
| Nama terlalu panjang | Ya | "Nama terlalu panjang." (had: 12 huruf, jawapan Raihan) |
| Nama ada simbol pelik | Ya | "Guna huruf dan nombor sahaja." |
| Cuba buka tahap yang masih tertutup | Ya | "Capai skor cukup dahulu." |
| Jawapan yang bukan salah satu pilihan | Ya | Tiada kesan pada skor |

## 7. Lakaran skrin

Lakaran kasar sahaja (bukan reka bentuk akhir).

**Skrin 1: Nama**
```
+------------------------------+
|        MISI TUNGGU           |
|  Nama panggilan: [________]  |
|           [ Mula ]           |
+------------------------------+
```

**Skrin 2: Pilih tahap**
```
+------------------------------+
|  Hai, <nama>!                |
|  [ Tahap 1 ]   (terbuka)     |
|  [ Tahap 2 ]   (tertutup)    |
|  [ Tahap 3 ]   (tertutup)    |
+------------------------------+
```

**Skrin 3: Soalan**
```
+------------------------------+
|  Tahap 1     Soalan 3 / 5    |
|  Perkataan:  BOLA            |
|  [ Pilihan A ] [ Pilihan B ] |
|  [ Pilihan C ]               |
|  Skor: 2                     |
+------------------------------+
```

**Skrin 4: Keputusan**
```
+------------------------------+
|  Skor: 4 / 5                 |
|  Tahap 2 sudah terbuka!      |
|  [ Main semula ] [ Tahap ]   |
+------------------------------+
```

## 8. Data rekaan

Semua rekaan, tiada kaitan dengan modul sebenar.

- Nama panggilan contoh: "Ali", "Mimi", "Pemain1"
- Contoh soalan Tahap 1 (perkataan pendek): bola, kuda, bulan
- Contoh soalan Tahap 2 (perkataan lebih panjang): sekolah, gembira
- Contoh soalan Tahap 3 (perkataan paling panjang): pelajaran, berjalan-jalan
- Jumlah soalan: 5 setiap tahap (15 semuanya). Senarai penuh akan direka semasa pembinaan, selepas rancangan diluluskan.
- Murid umur 4 tahun: sediakan bunyi atau gambar (jenis ikut keputusan Boss).

## 9. Cara uji

Semua ujian oleh orang dewasa:

1. Masukkan nama kosong. Jangkaan: ditolak.
2. Masukkan nama dengan simbol pelik. Jangkaan: ditolak.
3. Masukkan nama yang terlalu panjang. Jangkaan: ditolak.
4. Main Tahap 1 dengan skor 3/5. Jangkaan: Tahap 2 kekal tertutup.
5. Main Tahap 1 dengan skor 4/5. Jangkaan: Tahap 2 terbuka.
6. Selepas jawapan salah. Jangkaan: pembetulan ditunjuk terus.
7. Refresh halaman. Jangkaan: nama, skor dan tahap terbuka masih ada.
8. Tekan "Main semula". Jangkaan: tahap bermula semula.
9. Buka di telefon, komputer dan tablet. Jangkaan: skrin masih mudah dibaca.

## 10. Benda yang belum faham (soalan untuk Boss)

Dijawab Raihan (Boss perlu sahkan): matlamat game (mengisi masa dengan game berfaedah), had nama 12 huruf, perlu bunyi atau gambar untuk murid umur 4 tahun, dan murid main pada "waktu bersama".

Masih belum jelas:

1. **Berapa lama murid menunggu?** Raihan kata 36 minit, tetapi jadual dalam dokumen projek memberi kira-kira 30 minit jumlah, dan sekali tunggu paling lama 15 minit. Raihan juga bayangkan versi lain: 2 murid dengan cikgu selama 10 minit, kemudian mereka main Misi Tunggu sementara cikgu bersedia untuk 2 murid seterusnya. Raihan **tak pasti** dari mana gambaran ini datang. Ada dua versi (jadual 4 murid bergilir, dan 2 murid sekali gus); Boss perlu sahkan yang mana betul dan berapa lama murid menunggu.
2. **Skor rasmi** macam mana dikira? Cadangan di atas hanya cadangan.
3. **Angka lulus.** Raihan setuju 4 daripada 5 munasabah; Boss sahkan.
4. **"Waktu bersama"**: Raihan jawab begini, tetapi dokumen projek kata murid main selepas giliran sendiri habis. Boss sahkan yang mana.
5. Bunyi atau gambar untuk umur 4 tahun: jenis apa dan berapa banyak.

Catatan: cadangan dalam dokumen projek bukan keputusan.

## 11. Status

- [ ] Menunggu Boss
- [ ] Diluluskan

**Penting:** Boss mesti lulus rancangan ini sebelum apa-apa dibina.
