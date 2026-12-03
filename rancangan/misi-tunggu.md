# Rancangan: Game Latihan "Misi Tunggu"

> Ini **latihan**, bukan produk yang diluluskan. Semua data adalah **rekaan**. Hanya **orang dewasa** yang mencuba. Tiada sambungan ke sistem sebenar dan tiada API berbayar. Tiada papan pendahulu atau perbandingan antara pemain. Perkataan yang digunakan adalah perkataan umum, bukan kandungan modul.
>
> Tanda **[Cadangan]** bermaksud idea yang belum diputuskan. Tanda **[Soalan Boss]** bermaksud Raihan belum tahu jawapannya.

## 1. Masalah yang nak diselesaikan

Murid menunggu giliran tanpa buat apa-apa. Bila murid tak buat apa-apa, ibu bapa boleh membuat aduan.

**Matlamat (jawapan Raihan):** murid mengisi masa menunggu dengan game yang berfaedah.

Game "Misi Tunggu" ialah aktiviti ringkas untuk murid yang sedang menunggu. Jenis game: **sambung kata** (sesuai untuk kelas membaca). Murid melihat gambar dan perkataan dengan satu suku kata hilang (contoh "BO__"), lalu memilih suku kata yang hilang.

## 2. Siapa guna

- **Pengguna sebenar pada masa depan (jika dipakai kelak):** murid umur 4 hingga 12 tahun, di telefon, komputer atau tablet.
- **Untuk latihan ini:** hanya orang dewasa (Raihan dan Boss) yang mencuba.
- Skrin perlu senang dibaca di ketiga-tiga peranti.
- Satu peranti boleh dikongsi **2 pemain** (contohnya adik-beradik), kemajuan setiap pemain asing.

## 3. Aliran

**Bila murid main:** selepas giliran 1-ke-1 sendiri dengan cikgu habis, murid diberi Misi Tunggu sehingga giliran seterusnya tiba (menurut jadual dalam dokumen projek: paling lama 15 minit sekali tunggu). Ini cadangan dalam dokumen projek, bukan keputusan Boss.

1. Pemain buka game. Skrin pertama ada 2 slot pemain.
2. Slot kosong: pemain tekan "Tambah nama" dan masukkan nama panggilan. Jika salah, game tolak dan beritahu sebabnya. Slot berisi: pemain tekan "Main".
3. Pemain nampak 3 tahap. Hanya Tahap 1 terbuka pada mulanya (untuk pemain baharu).
4. Pemain pilih Tahap 1. Game tunjuk gambar, perkataan dengan satu suku kata hilang, dan beberapa pilihan suku kata.
5. Pemain pilih satu jawapan. Game terus tunjuk betul atau salah, dan jawapan yang betul (pembetulan).
6. Selepas semua soalan tahap itu, game tunjuk skor.
7. Jika skor cukup, tahap seterusnya terbuka. Jika tak cukup, tahap seterusnya kekal tertutup.
8. Pemain boleh main semula tahap yang sama. Soalan dan pilihan dikocok setiap kali main.
9. "Tukar pemain" di skrin pilih tahap kembali ke 2 slot tanpa padam apa-apa. "Padam pemain" memadam satu pemain selepas pengesahan.
10. Jika pemain tutup atau refresh halaman, nama, skor terbaik dan tahap yang terbuka (setiap pemain) masih ada.

## 4. 3 fungsi

1. **Pilih pemain dan simpan nama:** sehingga 2 pemain, terima nama panggilan, tolak yang tak sah atau nama sama, simpan di komputer sendiri (penyimpanan dalam pelayar), padam pemain dengan pengesahan.
2. **Main satu tahap:** tunjuk gambar dan soalan suku kata hilang, pemain pilih jawapan, tunjuk pembetulan, kira skor.
3. **Buka tahap dan main semula:** buka tahap seterusnya bila skor cukup, dan benarkan ulang tahap.

Perbezaan tahap: semakin tinggi tahap, **perkataan semakin panjang** dan **pilihan jawapan semakin banyak** (Tahap 1: 3 pilihan, Tahap 2: 4 pilihan, Tahap 3: 5 pilihan). Sentiasa **satu suku kata hilang**. Semua tahap guna **pilih jawapan daripada beberapa pilihan** (tiada menaip). Pilihan salah ialah suku kata yang nampak hampir sama, dengan tepat satu jawapan betul. Tiada pemasa dan tiada bunyi dalam versi latihan ini.

Binaan (selepas diluluskan): satu fail HTML, tiada framework, tiada pelayan, tiada API berbayar. Jika penyimpanan pelayar tak boleh dipakai (contohnya mod peribadi), game tetap boleh dimain dengan amaran "Kemajuan tidak akan disimpan".

## 5. Peraturan automatik

**Tahap seterusnya terbuka bila skor cukup.**

Contoh latihan (angka ini boleh diubah Boss):

- **3 tahap, setiap tahap 5 soalan** (jawapan Raihan; jumlah 15 soalan)
- 1 mata untuk setiap jawapan betul; jawapan salah tak ditolak mata **[Cadangan]**
- Lulus bila dapat **4 daripada 5**. Raihan rasa angka ini munasabah, tetapi Boss boleh ubah angka ini.
- Skor terbaik disimpan. Tahap yang sudah terbuka kekal terbuka walaupun main semula dan skor lebih rendah.
- Contoh masa menunggu untuk latihan: **5 minit** (angka latihan sahaja, bukan fakta kelas)

Jika skor 3 daripada 5: tahap seterusnya kekal tertutup, murid boleh diberi pembetulan dan boleh cuba semula.

## 6. Bila input ditolak

| Input | Ditolak? | Mesej ringkas |
|---|---|---|
| Nama panggilan kosong | Ya | "Sila isi nama panggilan." |
| Nama terlalu panjang | Ya | "Nama terlalu panjang." (had: 12 aksara termasuk ruang, jawapan Raihan) |
| Nama ada simbol pelik | Ya | "Guna huruf dan nombor sahaja." (satu ruang antara perkataan dibenarkan) |
| Nama sama dengan pemain lain (huruf besar dan kecil dianggap sama) | Ya | "Nama ini sudah dipakai." |
| Tambah pemain ketiga | Ya | Padam satu pemain dahulu |
| Cuba buka tahap yang masih tertutup | Ya | "Capai skor cukup dahulu." |
| Jawapan yang bukan salah satu pilihan | Ya | Tiada kesan pada skor |

## 7. Lakaran skrin

Lakaran kasar sahaja (bukan reka bentuk akhir).

**Skrin 1: Pilih pemain (2 slot)**
```
+------------------------------+
|        MISI TUNGGU           |
|  Pemain 1: Ali    [ Main ]   |
|  Pemain 2: (kosong)          |
|            [ Tambah nama ]   |
+------------------------------+
```

**Skrin 2: Pilih tahap**
```
+------------------------------+
|  Hai, <nama>!                |
|  [ Tahap 1 ]   (terbuka)     |
|  [ Tahap 2 ]   (tertutup)    |
|  [ Tahap 3 ]   (tertutup)    |
|  [ Tukar pemain ]            |
+------------------------------+
```

**Skrin 3: Soalan**
```
+------------------------------+
|  Tahap 1     Soalan 3 / 5    |
|        (gambar bola)         |
|  Perkataan:  BO__            |
|  [ LA ] [ LU ] [ NA ]        |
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

- Nama panggilan contoh: "Ali", "Mimi", "Nur Aisyah"
- Jumlah soalan: 5 setiap tahap (15 semuanya). Gambar guna emoji (tiada fail gambar); boleh ditukar kepada lukisan SVG kemudian jika Boss mahu.
- Perkataan (semua boleh digambarkan, tiada sengkang; setiap satu ada satu suku kata hilang):
  - Tahap 1 (pendek): bola, kuda, bulan, buku, ikan
  - Tahap 2: sekolah, kereta, basikal, kerusi, pelangi
  - Tahap 3 (paling panjang): helikopter, televisyen, kalkulator, perpustakaan, motosikal
- Pilihan salah dibuat semasa pembinaan, ikut suku kata yang nampak hampir sama (contoh "BO__": betul "LA", salah "LU", "NA").
- Bunyi untuk murid umur 4 tahun: ditangguh, kerja kemudian (jenis ikut keputusan Boss).

## 9. Cara uji

Semua ujian oleh orang dewasa:

1. Masukkan nama kosong. Jangkaan: ditolak.
2. Masukkan nama dengan simbol pelik. Jangkaan: ditolak.
3. Masukkan nama yang terlalu panjang. Jangkaan: ditolak.
4. Masukkan nama yang sama dengan pemain lain (huruf besar dan kecil berbeza). Jangkaan: ditolak.
5. Cuba tambah pemain ketiga. Jangkaan: ditolak sehingga satu pemain dipadam.
6. Main Tahap 1 dengan skor 3/5. Jangkaan: Tahap 2 kekal tertutup.
7. Main Tahap 1 dengan skor 4/5. Jangkaan: Tahap 2 terbuka.
8. Selepas jawapan salah. Jangkaan: pembetulan ditunjuk terus.
9. Lulus Tahap 1, kemudian main semula dan dapat 2/5. Jangkaan: Tahap 2 kekal terbuka dan skor terbaik tidak turun.
10. Dua pemain berbeza main bergilir. Jangkaan: skor dan tahap terbuka tidak bercampur.
11. Refresh halaman. Jangkaan: nama, skor terbaik dan tahap terbuka masih ada untuk kedua-dua pemain.
12. Tekan "Main semula". Jangkaan: tahap bermula semula dengan susunan soalan dan pilihan berbeza.
13. Buka dalam mod peribadi. Jangkaan: game boleh dimain, amaran "Kemajuan tidak akan disimpan" tertunjuk.
14. Buka di telefon, komputer dan tablet. Jangkaan: skrin dan gambar masih mudah dibaca.

## 10. Benda yang belum faham (soalan untuk Boss)

Dijawab Raihan (Boss perlu sahkan): matlamat game (mengisi masa dengan game berfaedah), had nama 12 aksara, jenis sambung kata (suku kata hilang), gambar emoji untuk setiap perkataan, 2 pemain satu peranti dengan kemajuan asing, pilihan jawapan 3/4/5 ikut tahap, senarai 15 perkataan, bunyi ditangguh, dan murid main pada "waktu bersama".

Masih belum jelas:

1. **Berapa lama murid menunggu?** Raihan kata 36 minit, tetapi jadual dalam dokumen projek memberi kira-kira 30 minit jumlah, dan sekali tunggu paling lama 15 minit. Raihan juga bayangkan versi lain: 2 murid dengan cikgu selama 10 minit, kemudian mereka main Misi Tunggu sementara cikgu bersedia untuk 2 murid seterusnya. Raihan **tak pasti** dari mana gambaran ini datang. Ada dua versi (jadual 4 murid bergilir, dan 2 murid sekali gus); Boss perlu sahkan yang mana betul dan berapa lama murid menunggu.
2. **Skor rasmi** macam mana dikira? Cadangan di atas hanya cadangan.
3. **Angka lulus.** Raihan setuju 4 daripada 5 munasabah; Boss sahkan.
4. **"Waktu bersama"**: Raihan jawab begini, tetapi dokumen projek kata murid main selepas giliran sendiri habis. Boss sahkan yang mana.
5. Bunyi untuk umur 4 tahun: jenis apa dan berapa banyak (gambar sudah ada dalam versi latihan).

Catatan: cadangan dalam dokumen projek bukan keputusan.

## 11. Status

- [ ] Menunggu Boss
- [ ] Diluluskan

**Penting:** Boss mesti lulus rancangan ini sebelum apa-apa dibina.
