# LAPORAN PRAKTIKUM JOBSHEET 11
## Array Dua Dimensi

*Politeknik Negeri Malang*

| | |
|---|---|
| **Nama** | Galang Fairuz Putra B. |
| **NIM** | 264107020240 |
| **Kelas** | TI - 1I |
| **No. Absen** | 14 |
| **Mata Kuliah** | Dasar Pemrograman |
| **Topik** | Jobsheet 11 - Array Dua Dimensi |

# Tujuan Praktikum

- Bisa membuat dan mengisi array dua dimensi di Java.
- Bisa mengakses elemen array dua dimensi pakai indeks baris dan kolom.
- Bisa memakai nested loop, baik `for` maupun `foreach`.
- Bisa membuat array dua dimensi yang panjang barisnya beda-beda (jagged array).
- Bisa menghitung rata-rata per baris dan rata-rata per kolom.

# Percobaan 1: Deklarasi, Inisialisasi, dan Menampilkan Array Dua Dimensi

Di percobaan ini saya membuat program untuk menyimpan nama penonton bioskop mini. Kursinya ada 4 baris dan 2 kolom. Langkah 1 sampai 4 saya gabung jadi satu file `Bioskop14.java`.

*Kode 1 - Bioskop14.java (Langkah 1 sampai 4)*

```java
public class Bioskop14 {
    public static void main(String[] args) {
        String[][] penonton = new String[4][2];

        penonton[0][0] = "Amin";
        penonton[0][1] = "Bena";
        penonton[1][0] = "Candra";
        penonton[1][1] = "Dela";
        penonton[2][0] = "Eka";
        penonton[2][1] = "Farhan";
        penonton[3][0] = "Gisel";
        penonton[3][1] = "Hana";

        System.out.printf("%s \t %s\n", penonton[0][0], penonton[0][1]);
        System.out.printf("%s \t %s\n", penonton[1][0], penonton[1][1]);
        System.out.printf("%s \t %s\n", penonton[2][0], penonton[2][1]);
        System.out.printf("%s \t %s\n", penonton[3][0], penonton[3][1]);
    }
}
```

*Contoh output yang diharapkan*

```text
Amin     Bena
Candra   Dela
Eka      Farhan
Gisel    Hana
```

> **[ Tempel screenshot di sini: hasil run Bioskop14.java (Langkah 5) ]**

## Pertanyaan Percobaan 1

**Pertanyaan 1.** Apakah pengisian elemen array harus berurutan mulai dari indeks ke-0? Jelaskan!

**Jawaban:**

Tidak harus. Elemen array bisa diisi urutan berapa saja, karena kita langsung menunjuk elemennya lewat indeks. Misalnya `penonton[3][1]` boleh diisi duluan sebelum `penonton[0][0]`. Yang penting indeksnya tidak keluar dari batas array (baris 0 sampai 3, kolom 0 sampai 1). Kalau keluar batas akan muncul error `ArrayIndexOutOfBoundsException`. Elemen yang tidak diisi nilainya tetap nilai default.

**Pertanyaan 2.** Beri komentar pada baris `penonton[3][1] = "Hana";`, lalu compile dan jalankan lagi. Apa yang tercetak pada baris ke-4? Jelaskan dengan nilai default array!

*Kode 2 - baris Hana dijadikan komentar (baris lain tidak diubah)*

```java
// penonton[3][1] = "Hana";
```

*Contoh output yang diharapkan*

```text
Amin     Bena
Candra   Dela
Eka      Farhan
Gisel    null
```

> **[ Tempel screenshot di sini: hasil run setelah baris Hana dikomentari ]**

**Jawaban:**

Di baris ke-4 kolom kedua yang tercetak adalah `null`. Ini terjadi karena saat array dibuat dengan `new String[4][2]`, semua elemennya otomatis diberi nilai default. Untuk `String`, nilai defaultnya `null`. Karena `penonton[3][1]` tidak saya isi, nilainya tetap `null`. Kalau tipe datanya `int` nilai defaultnya 0, `double` 0.0, dan `boolean` false.

**Pertanyaan 3.** Kembalikan baris yang dikomentari pada Pertanyaan 2. Mengapa penting mengisi semua elemen sebelum array ditampilkan?

**Jawaban:**

Karena kalau ada elemen yang belum diisi, yang tampil adalah `null`, jadi datanya terlihat tidak lengkap. Selain itu, kalau elemen `null` dipakai untuk hal lain (misalnya `penonton[3][1].length()`), program bisa error `NullPointerException`. Jadi lebih baik semua elemen diisi dulu sebelum ditampilkan.

**Pertanyaan 4.** Tambahkan kode berikut setelah Langkah 4. Jelaskan fungsi `penonton.length` dan `penonton[0].length`!

*Kode 3 - panjang array dan panjang tiap baris (tambahkan setelah Langkah 4)*

```java
System.out.println(penonton.length);
System.out.println(penonton[0].length);
System.out.println(penonton[1].length);
System.out.println(penonton[2].length);
System.out.println(penonton[3].length);
```

*Contoh output yang diharapkan*

```text
4
2
2
2
2
```

> **[ Tempel screenshot di sini: hasil run Kode 3 ]**

**Jawaban:**

- `penonton.length` dipakai untuk mengetahui jumlah baris, hasilnya 4.
- `penonton[0].length` dipakai untuk mengetahui jumlah kolom pada baris pertama (indeks 0), hasilnya 2.

**Pertanyaan 5.** Apakah `penonton[0].length`, `penonton[1].length`, `penonton[2].length`, dan `penonton[3].length` nilainya sama? Mengapa?

**Jawaban:**

Ya, nilainya sama semua yaitu 2. Alasannya karena arraynya dibuat dengan `new String[4][2]`, jadi setiap baris punya 2 kolom. Sebenarnya di Java panjang tiap baris bisa dibuat beda, nanti dipelajari di Percobaan 3.

**Pertanyaan 6.** Ubah kode Pertanyaan 4 untuk menampilkan panjang setiap baris memakai `for` loop. Compile, run, lalu amati hasilnya.

*Kode 4 - panjang setiap baris dengan for loop*

```java
System.out.println(penonton.length);

for (int i = 0; i < penonton.length; i++) {
    System.out.println("Panjang baris ke-" + (i + 1) + ": " + penonton[i].length);
}
```

*Contoh output yang diharapkan*

```text
4
Panjang baris ke-1: 2
Panjang baris ke-2: 2
Panjang baris ke-3: 2
Panjang baris ke-4: 2
```

> **[ Tempel screenshot di sini: hasil run Kode 4 ]**

**Jawaban:**

Hasilnya ada 4 baris dan tiap baris panjangnya 2. Variabel `i` dipakai sebagai nomor baris, dan batas loop-nya memakai `penonton.length`, jadi tidak perlu menulis angka 4 secara langsung.

**Pertanyaan 7.** Ubah kode Pertanyaan 5 untuk menampilkan panjang setiap baris memakai `foreach` loop. Compile, run, lalu amati hasilnya.

*Kode 5 - panjang setiap baris dengan foreach loop*

```java
System.out.println(penonton.length);

for (String[] barisPenonton : penonton) {
    System.out.println("Panjang baris: " + barisPenonton.length);
}
```

*Contoh output yang diharapkan*

```text
4
Panjang baris: 2
Panjang baris: 2
Panjang baris: 2
Panjang baris: 2
```

> **[ Tempel screenshot di sini: hasil run Kode 5 ]**

**Jawaban:**

Hasilnya sama dengan `for` loop. Bedanya variabel `barisPenonton` bertipe `String[]`, karena satu elemen dari `penonton` adalah satu baris (array 1 dimensi). Di sini tidak ada indeks, jadi nomor baris tidak ikut ditampilkan.

**Pertanyaan 8.** Tambahkan kode untuk menampilkan nama penonton pada baris ke-3 (indeks 2) memakai `for` loop. Compile, run, lalu amati hasilnya.

*Kode 6 - penonton pada baris ke-3 dengan for loop*

```java
System.out.println("Penonton pada baris ke-3: ");

for (int i = 0; i < penonton[2].length; i++) {
    System.out.println(penonton[2][i]);
}
```

*Contoh output yang diharapkan*

```text
Penonton pada baris ke-3:
Eka
Farhan
```

> **[ Tempel screenshot di sini: hasil run Kode 6 ]**

**Jawaban:**

Loop-nya jalan dari kolom pertama sampai kolom terakhir di baris indeks 2, jadi yang tercetak Eka dan Farhan.

**Pertanyaan 9.** Ubah kode Pertanyaan 8 menjadi `foreach` loop. Compile, run, lalu amati hasilnya.

*Kode 7 - penonton pada baris ke-3 dengan foreach loop*

```java
System.out.println("Penonton pada baris ke-3: ");

for (String nama : penonton[2]) {
    System.out.println(nama);
}
```

*Contoh output yang diharapkan*

```text
Penonton pada baris ke-3:
Eka
Farhan
```

> **[ Tempel screenshot di sini: hasil run Kode 7 ]**

**Jawaban:**

Hasilnya sama dengan Kode 6. Bedanya variabel `nama` langsung berisi nama penonton, bukan indeks, jadi penulisannya lebih singkat.

**Pertanyaan 10.** Ubah kode Pertanyaan 9 untuk menampilkan nama penonton setiap baris. Gunakan `String.join()`, compile, run, lalu amati hasilnya.

*Kode 8 - penonton setiap baris dengan String.join()*

```java
for (int i = 0; i < penonton.length; i++) {
    System.out.println("Penonton pada baris ke-" + (i + 1) + ": " + String.join(", ", penonton[i]));
}
```

*Contoh output yang diharapkan*

```text
Penonton pada baris ke-1: Amin, Bena
Penonton pada baris ke-2: Candra, Dela
Penonton pada baris ke-3: Eka, Farhan
Penonton pada baris ke-4: Gisel, Hana
```

> **[ Tempel screenshot di sini: hasil run Kode 8 ]**

**Jawaban:**

`String.join(", ", penonton[i])` menggabungkan semua nama di satu baris jadi satu tulisan yang dipisah koma, jadi tidak perlu loop kolom lagi.

**Pertanyaan 11.** Menurut Anda, apa kelebihan dan kekurangan `foreach` dibandingkan `for` loop?

**Jawaban:**

Kelebihan `foreach`:

- Penulisannya lebih pendek dan mudah dibaca.
- Tidak perlu mengatur indeks, jadi lebih kecil kemungkinan salah batas seperti `i <= length`.

Kekurangan `foreach`:

- Tidak ada indeks, jadi susah kalau butuh nomor urut.
- Tidak bisa mengubah isi array primitif secara langsung, karena variabelnya cuma salinan nilai.
- Selalu jalan dari awal sampai akhir, tidak bisa mulai dari tengah atau mundur.

**Pertanyaan 12.** Berapa indeks baris maksimal untuk array `penonton`? Dari mana nilai itu diperoleh?

**Jawaban:**

Indeks baris maksimalnya 3. Nilainya dari `penonton.length - 1`, yaitu 4 - 1 = 3, karena indeks mulai dari 0.

**Pertanyaan 13.** Berapa indeks kolom maksimal untuk array `penonton`? Apakah nilainya sama untuk setiap baris?

**Jawaban:**

Indeks kolom maksimalnya 1, dari `penonton[i].length - 1` yaitu 2 - 1 = 1. Di array ini nilainya sama untuk semua baris karena semua baris punya 2 kolom. Tapi kalau array-nya jagged, panjang tiap baris bisa beda, jadi lebih aman memakai `penonton[i].length`.

**Pertanyaan 14.** Apa fungsi `String.join()`? Jelaskan parameter yang diterimanya.

**Jawaban:**

`String.join()` dipakai untuk menggabungkan beberapa string jadi satu string, dengan pemisah di antaranya.

- Parameter pertama adalah pemisah (delimiter), contohnya `", "`.
- Parameter berikutnya adalah string yang mau digabung, bisa berupa array `String[]`, beberapa string, atau `List<String>`.

Contoh: `String.join(", ", penonton[0])` hasilnya `Amin, Bena`.

## Pertanyaan Diskusi Percobaan 1

**Pertanyaan D1.** Jika ditulis `penonton[1] = null;` lalu dipanggil `penonton[1].length`, apa yang terjadi? Bandingkan dengan `penonton[1][0] = null;`. Jelaskan beda baris yang `null` dengan elemen yang `null`.

*Kode 9 - baris bernilai null (tambahkan setelah Langkah 4)*

```java
penonton[1] = null;
System.out.println(penonton[1].length);
```

*Contoh output (error)*

```text
Exception in thread "main" java.lang.NullPointerException:
Cannot read the array length because "<local1>[1]" is null
```

> **[ Tempel screenshot di sini: hasil run Kode 9 ]**

*Kode 10 - elemen bernilai null*

```java
penonton[1][0] = null;
System.out.println(penonton[1].length);
System.out.println(penonton[1][0]);
```

*Contoh output yang diharapkan*

```text
2
null
```

> **[ Tempel screenshot di sini: hasil run Kode 10 ]**

**Jawaban:**

Kalau `penonton[1] = null;`, berarti baris ke-1 tidak menunjuk ke array apa pun. Jadi saat dipanggil `penonton[1].length`, program error `NullPointerException` karena tidak ada array yang bisa dihitung panjangnya.

Kalau `penonton[1][0] = null;`, baris ke-1 masih ada dan panjangnya tetap 2, hanya isi kolom pertamanya yang kosong. Jadi `penonton[1].length` tetap 2 dan `penonton[1][0]` bernilai `null`.

Kesimpulannya, baris yang null artinya barisnya sendiri tidak ada, sedangkan elemen yang null artinya barisnya ada tapi salah satu isinya kosong.

**Pertanyaan D2.** Apakah `penonton.length` bisa berubah setelah array dibuat? Bagaimana kalau ingin menambah baris? Diskusikan keterbatasan array di Java.

**Jawaban:**

Tidak bisa. Ukuran array sudah tetap saat dibuat. Kalau mau menambah baris, harus membuat array baru yang lebih besar lalu menyalin isi array lama ke array baru.

Keterbatasan array di Java:

- Ukurannya tetap, jadi kurang cocok kalau jumlah datanya bisa berubah.
- Hanya bisa menyimpan satu jenis tipe data.
- Menambah atau menghapus data harus dilakukan manual.
- Kalau butuh ukuran yang bisa berubah, bisa memakai `ArrayList`.

# Percobaan 2: Scanner dan Perulangan untuk Input dan Output Array Dua Dimensi

Percobaan ini lanjutan dari Percobaan 1. Bedanya, data penonton sekarang diketik lewat keyboard memakai `Scanner`.

### Langkah 1 sampai 3: mengisi array dengan Scanner

*Kode 11 - BioskopScanner14.java (versi dasar, Langkah 1 sampai 2)*

```java
import java.util.Scanner;

public class BioskopScanner14 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int baris, kolom;
        String nama, pilihan;
        String[][] penonton = new String[4][2];

        while (true) {
            System.out.print("Masukkan nama: ");
            nama = sc.nextLine();
            System.out.print("Masukkan baris: ");
            baris = sc.nextInt();
            System.out.print("Masukkan kolom: ");
            kolom = sc.nextInt();
            sc.nextLine();

            penonton[baris - 1][kolom - 1] = nama;

            System.out.print("Tambah penonton lagi? (y/n): ");
            pilihan = sc.nextLine();

            if (pilihan.equalsIgnoreCase("n")) {
                break;
            }
        }
    }
}
```

Contoh input yang saya coba (kursi (1,2), (2,1), (3,1), dan (3,2)):

*Contoh sesi input*

```text
Masukkan nama: Agus
Masukkan baris: 1
Masukkan kolom: 2
Tambah penonton lagi? (y/n): y
Masukkan nama: Indah
Masukkan baris: 2
Masukkan kolom: 1
Tambah penonton lagi? (y/n): y
Masukkan nama: Sonya
Masukkan baris: 3
Masukkan kolom: 1
Tambah penonton lagi? (y/n): y
Masukkan nama: Fuady
Masukkan baris: 3
Masukkan kolom: 2
Tambah penonton lagi? (y/n): n
```

> **[ Tempel screenshot di sini: hasil run Kode 11 dengan sesi input di atas (Langkah 3) ]**

Baris `sc.nextLine();` setelah `nextInt()` tidak menyimpan data. Fungsinya untuk membuang enter yang masih tersisa, supaya `nextLine()` berikutnya tidak membaca baris kosong.

## Pertanyaan Percobaan 2

**Pertanyaan 1.** Apakah pengisian elemen array dari Scanner harus berurutan mulai dari indeks ke-0? Jelaskan!

**Jawaban:**

Tidak harus. Pengguna boleh memilih kursi yang mana saja dan urutannya bebas, misalnya kursi (3,2) dulu baru (1,1). Kursi yang tidak diisi tetap bernilai `null`.

**Pertanyaan 2.** Ubah program agar menampilkan menu 1 (Masukkan data penonton), 2 (Tampilkan daftar penonton), dan 3 (Keluar).

**Pertanyaan 3.** Ubah program agar bisa menangani nomor baris atau kolom yang tidak ada (misalnya baris 7 atau kolom 0).

**Pertanyaan 4.** Pada menu 1, tampilkan peringatan jika kursi sudah ditempati penonton lain, lalu minta baris dan kolom lagi.

**Pertanyaan 5.** Pada menu 2, jika kursi kosong (`null`), tampilkan `***` sebagai pengganti `null`.

Pertanyaan 2 sampai 5 saya kerjakan dalam satu program di bawah. Untuk cek batas, baris dibandingkan dengan `penonton.length` dan kolom dengan `penonton[baris - 1].length`. Kursi yang sudah terisi diketahui dari `penonton[baris - 1][kolom - 1] != null`.

*Kode 12 - BioskopScanner14.java (jawaban Pertanyaan 2 sampai 5)*

```java
import java.util.Scanner;

public class BioskopScanner14 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String[][] penonton = new String[4][2];
        int menu;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Masukkan data penonton");
            System.out.println("2. Tampilkan daftar penonton");
            System.out.println("3. Keluar");
            System.out.print("Pilih menu: ");
            menu = sc.nextInt();
            sc.nextLine();

            switch (menu) {
                case 1: {
                    String lagi;
                    do {
                        System.out.print("Masukkan nama: ");
                        String nama = sc.nextLine();

                        int baris, kolom;
                        while (true) {
                            System.out.print("Masukkan baris: ");
                            baris = sc.nextInt();
                            System.out.print("Masukkan kolom: ");
                            kolom = sc.nextInt();
                            sc.nextLine();

                            if (baris < 1 || baris > penonton.length) {
                                System.out.println("Baris tidak valid! Baris harus 1 - " + penonton.length);
                            } else if (kolom < 1 || kolom > penonton[baris - 1].length) {
                                System.out.println("Kolom tidak valid! Kolom harus 1 - " + penonton[baris - 1].length);
                            } else if (penonton[baris - 1][kolom - 1] != null) {
                                System.out.println("Kursi sudah terisi oleh " + penonton[baris - 1][kolom - 1] + ". Pilih kursi lain!");
                            } else {
                                break;
                            }
                        }

                        penonton[baris - 1][kolom - 1] = nama;

                        System.out.print("Tambah penonton lagi? (y/n): ");
                        lagi = sc.nextLine();
                    } while (!lagi.equalsIgnoreCase("n"));
                    break;
                }
                case 2: {
                    System.out.println("\nDaftar Penonton:");
                    for (int i = 0; i < penonton.length; i++) {
                        for (int j = 0; j < penonton[i].length; j++) {
                            if (penonton[i][j] == null) {
                                System.out.print("***\t");
                            } else {
                                System.out.print(penonton[i][j] + "\t");
                            }
                        }
                        System.out.println();
                    }
                    break;
                }
                case 3:
                    System.out.println("Terima kasih!");
                    break;
                default:
                    System.out.println("Menu tidak tersedia!");
            }
        } while (menu != 3);
    }
}
```

Contoh sesi untuk screenshot (menu 1: Agus di (1,2); coba baris 7, kolom 0, dan kursi yang sudah terisi; Budi di (2,1); lalu menu 2 dan menu 3):

*Contoh sesi input dan output*

```text
===== MENU =====
1. Masukkan data penonton
2. Tampilkan daftar penonton
3. Keluar
Pilih menu: 1
Masukkan nama: Agus
Masukkan baris: 1
Masukkan kolom: 2
Tambah penonton lagi? (y/n): y
Masukkan nama: Budi
Masukkan baris: 7
Masukkan kolom: 1
Baris tidak valid! Baris harus 1 - 4
Masukkan baris: 1
Masukkan kolom: 0
Kolom tidak valid! Kolom harus 1 - 2
Masukkan baris: 1
Masukkan kolom: 2
Kursi sudah terisi oleh Agus. Pilih kursi lain!
Masukkan baris: 2
Masukkan kolom: 1
Tambah penonton lagi? (y/n): n

===== MENU =====
1. Masukkan data penonton
2. Tampilkan daftar penonton
3. Keluar
Pilih menu: 2

Daftar Penonton:
***     Agus
Budi    ***
***     ***
***     ***

===== MENU =====
1. Masukkan data penonton
2. Tampilkan daftar penonton
3. Keluar
Pilih menu: 3
Terima kasih!
```

> **[ Tempel screenshot di sini: tampilan menu (Pertanyaan 2) ]**

> **[ Tempel screenshot di sini: peringatan baris/kolom tidak valid dan kursi terisi (Pertanyaan 3 dan 4) ]**

> **[ Tempel screenshot di sini: daftar penonton dengan *** pada kursi kosong (Pertanyaan 5) ]**

## Pertanyaan Diskusi Percobaan 2

**Pertanyaan D1.** Jika pengguna mengetik huruf pada prompt baris, `nextInt()` melempar `InputMismatchException`. Coba, lalu diskusikan cara menangani kesalahan input ini.

**Jawaban:**

Kalau yang diketik huruf, `nextInt()` tidak bisa mengubahnya jadi angka, jadi program error dan berhenti. Cara mengatasinya adalah dicek dulu dengan `hasNextInt()`. Kalau bukan angka, input yang salah dibuang lalu pengguna diminta mengisi lagi:

*Contoh penanganan input bukan angka*

```java
int baris;
while (true) {
    System.out.print("Masukkan baris: ");
    if (sc.hasNextInt()) {
        baris = sc.nextInt();
        sc.nextLine();
        break;
    } else {
        System.out.println("Input harus berupa angka!");
        sc.nextLine(); // buang input yang salah
    }
}
```

Cara lain adalah membaca input sebagai `String` dulu, lalu diubah dengan `Integer.parseInt()` di dalam `try-catch`.

**Pertanyaan D2.** Jika jumlah baris dan kolom ditentukan pengguna saat program berjalan, bagian kode mana yang harus diubah? Mengapa array dua dimensi tidak bisa berubah ukuran setelah dibuat?

**Jawaban:**

Yang diubah cuma bagian membuat array. Jumlah baris dan kolom dibaca dulu pakai `Scanner`, lalu array dibuat dengan `new String[jumlahBaris][jumlahKolom]`. Semua loop dan pengecekan batas harus memakai `length`, bukan angka tetap.

Array tidak bisa berubah ukuran karena saat dibuat, Java sudah menyiapkan tempat di memori sesuai jumlah elemennya, dan jumlah itu tidak bisa diubah lagi. Kalau butuh ukuran baru, harus membuat array baru dan menyalin datanya.

# Percobaan 3: Array Dua Dimensi dengan Panjang Baris Berbeda

Di sini array `angkaku` punya 3 baris. Baris pertama 5 kolom, baris kedua 3 kolom, dan baris ketiga 1 kolom (jagged array).

*Kode 13 - Angka14.java (Langkah 1 sampai 3)*

```java
import java.util.Arrays;

public class Angka14 {
    public static void main(String[] args) {
        int[][] angkaku = new int[3][];
        angkaku[0] = new int[5];
        angkaku[1] = new int[3];
        angkaku[2] = new int[1];

        for (int i = 0; i < angkaku.length; i++) {
            System.out.println(Arrays.toString(angkaku[i]));
        }
    }
}
```

*Contoh output yang diharapkan*

```text
[0, 0, 0, 0, 0]
[0, 0, 0]
[0]
```

> **[ Tempel screenshot di sini: hasil run Angka14.java ]**

## Pertanyaan Percobaan 3

**Pertanyaan 1.** Apa fungsi `Arrays.toString()`?

**Jawaban:**

`Arrays.toString()` dipakai untuk mengubah isi array 1 dimensi menjadi tulisan seperti `[1, 2, 3]`, jadi mudah ditampilkan tanpa loop. Method ini ada di `java.util.Arrays`, jadi harus di-import dulu.

**Pertanyaan 2.** Ubah pemanggilan menjadi `Arrays.toString(angkaku)`, lalu compile dan run. Apa yang ditampilkan? Jelaskan.

*Kode 14 - Arrays.toString pada array 2 dimensi (ganti isi loop pada Kode 13)*

```java
System.out.println(Arrays.toString(angkaku));
```

*Contoh output (kode setelah @ bisa beda di komputer saya)*

```text
[[I@6295d394, [I@475e586c, [I@657c8ad9]
```

> **[ Tempel screenshot di sini: hasil run Kode 14 ]**

**Jawaban:**

Yang tampil bukan angka, tapi kode aneh seperti `[I@6295d394`. Itu karena `Arrays.toString()` hanya mencetak isi array yang paling luar, sedangkan isinya adalah array lagi. Jadi yang tercetak adalah identitas objek array-nya. Tulisan `[I` artinya array bertipe `int`.

**Pertanyaan 3.** Jalankan juga `System.out.println(Arrays.deepToString(angkaku));`. Bandingkan dengan Kode 13. Mengapa `deepToString()` diperlukan untuk array dua dimensi?

*Kode 15 - Arrays.deepToString*

```java
System.out.println(Arrays.deepToString(angkaku));
```

*Contoh output yang diharapkan*

```text
[[0, 0, 0, 0, 0], [0, 0, 0], [0]]
```

> **[ Tempel screenshot di sini: hasil run Kode 15 ]**

**Jawaban:**

Hasilnya menampilkan seluruh isi array dalam satu baris, sedangkan Kode 13 tampil per baris karena memakai loop. `deepToString()` dibutuhkan karena array 2 dimensi itu array di dalam array. Method ini bisa membuka sampai ke dalam, sedangkan `toString()` biasa hanya satu tingkat.

**Pertanyaan 4.** Berapa nilai default elemen array bertipe `int`?

**Jawaban:**

Nilai defaultnya 0. Makanya semua isi array di output Kode 13 adalah 0.

**Pertanyaan 5.** Tambahkan kode berikut untuk menampilkan panjang setiap baris. Compile dan run, lalu amati hasilnya.

*Kode 16 - panjang setiap baris*

```java
for (int i = 0; i < angkaku.length; i++) {
    System.out.println("Panjang baris ke-" + (i + 1) + ": " + angkaku[i].length);
}
```

*Contoh output yang diharapkan*

```text
Panjang baris ke-1: 5
Panjang baris ke-2: 3
Panjang baris ke-3: 1
```

> **[ Tempel screenshot di sini: hasil run Kode 16 ]**

**Jawaban:**

Panjang tiap baris beda, yaitu 5, 3, dan 1, karena tiap baris dibuat sendiri-sendiri dengan `new int[...]`.

**Pertanyaan 6.** Array `angkaku` punya panjang berbeda pada tiap baris. Apakah panjang array bisa diubah setelah dibuat? Jelaskan.

**Jawaban:**

Tidak bisa. Panjang array sudah tetap sejak dibuat. Yang beda-beda hanya panjang antar baris, dan itu ditentukan waktu tiap baris dibuat. Kalau mau lebih panjang atau lebih pendek, harus membuat array baru lalu menyalin isinya.

**Pertanyaan 7.** Setelah dibuat, jalankan `angkaku[0] = new int[7];`, lalu cetak `angkaku.length` dan `angkaku[0].length`. Nilai mana yang berubah? Mengapa?

*Kode 17 - mengganti baris ke-0 dengan array baru*

```java
angkaku[0] = new int[7];
System.out.println(angkaku.length);
System.out.println(angkaku[0].length);
```

*Contoh output yang diharapkan*

```text
3
7
```

> **[ Tempel screenshot di sini: hasil run Kode 17 ]**

**Jawaban:**

`angkaku.length` tetap 3, sedangkan `angkaku[0].length` berubah dari 5 jadi 7. Array luarnya tidak berubah ukuran. Yang terjadi, baris ke-0 sekarang menunjuk ke array baru yang isinya 7 elemen, dan array lama yang 5 elemen tidak dipakai lagi. Isi barisnya juga kembali 0 semua.

## Pertanyaan Diskusi Percobaan 3

**Pertanyaan D1.** Jalankan `int[][] copy = angkaku; copy[0][0] = 99; System.out.println(angkaku[0][0]);`. Mengapa nilai pada `angkaku` ikut berubah? Apa bedanya dengan menyalin nilai satu per satu pakai loop?

**Pertanyaan D2.** Jika ingin menyalin array dua dimensi dengan benar, bagaimana kodenya? Apakah `clone()` cukup? Uji dengan array yang berisi array.

*Kode 18 - SalinArray14.java (menguji salin biasa, deep copy, dan clone)*

```java
import java.util.Arrays;

public class SalinArray14 {
    public static void main(String[] args) {
        int[][] angkaku = new int[3][];
        angkaku[0] = new int[5];
        angkaku[1] = new int[3];
        angkaku[2] = new int[1];

        // 1. Menyalin referensi (alias)
        int[][] copy = angkaku;
        copy[0][0] = 99;
        System.out.println("Setelah copy[0][0] = 99        : " + angkaku[0][0]);

        // 2. Deep copy: setiap baris disalin sendiri
        int[][] salinanDalam = new int[angkaku.length][];
        for (int i = 0; i < angkaku.length; i++) {
            salinanDalam[i] = Arrays.copyOf(angkaku[i], angkaku[i].length);
        }
        salinanDalam[0][0] = 55;
        System.out.println("Setelah deep copy diubah ke 55 : " + angkaku[0][0]);

        // 3. clone() biasa (shallow copy)
        int[][] klon = angkaku.clone();
        klon[0][0] = 77;
        System.out.println("Setelah clone diubah ke 77     : " + angkaku[0][0]);

        System.out.println(Arrays.deepToString(angkaku));
    }
}
```

*Contoh output yang diharapkan*

```text
Setelah copy[0][0] = 99        : 99
Setelah deep copy diubah ke 55 : 99
Setelah clone diubah ke 77     : 77
[[77, 0, 0, 0, 0], [0, 0, 0], [0]]
```

> **[ Tempel screenshot di sini: hasil run SalinArray14.java ]**

**Jawaban:**

Jawaban D1: `int[][] copy = angkaku;` tidak menyalin isi array, hanya menyalin alamatnya. Jadi `copy` dan `angkaku` menunjuk ke array yang sama. Makanya kalau `copy` diubah, `angkaku` ikut berubah. Kalau disalin satu per satu dengan loop ke array baru, keduanya jadi array yang terpisah, jadi perubahan di satu array tidak memengaruhi yang lain.

Jawaban D2: cara menyalin yang benar adalah membuat array luar yang baru, lalu menyalin tiap barisnya dengan `Arrays.copyOf(angkaku[i], angkaku[i].length)` (ini disebut deep copy). `clone()` saja belum cukup karena hanya menyalin array luarnya, sedangkan barisnya masih dipakai bersama. Di percobaan, `klon[0][0]` diubah jadi 77 dan `angkaku[0][0]` ikut jadi 77. Kalau deep copy, nilai aslinya tidak ikut berubah.

# Percobaan 4: Studi Kasus SIAKAD

Studi kasusnya dosen memasukkan nilai tiga mata kuliah (Dasar Pemrograman, Matematika, dan CTPS) untuk 4 mahasiswa. Langkah 1 sampai 5 saya gabung dalam file `SIAKAD14.java`. Array `nilai` ukurannya 4 baris (mahasiswa) x 3 kolom (mata kuliah). Programnya menghitung rata-rata tiap mahasiswa (per baris) dan rata-rata tiap mata kuliah (per kolom).

*Kode 19 - SIAKAD14.java (Langkah 1 sampai 5)*

```java
import java.util.Scanner;

public class SIAKAD14 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int[][] nilai = new int[4][3];

        for (int i = 0; i < nilai.length; i++) {
            System.out.println("Masukkan nilai mahasiswa ke-" + (i + 1));
            double totalPerMahasiswa = 0;

            for (int j = 0; j < nilai[i].length; j++) {
                System.out.print("Nilai mata kuliah ke-" + (j + 1) + ": ");
                nilai[i][j] = sc.nextInt();
                totalPerMahasiswa += nilai[i][j];
            }

            System.out.println("Rata-rata nilai: " + totalPerMahasiswa / nilai[i].length);
        }

        System.out.println("\n========================================");
        System.out.println("Rata-rata nilai setiap mata kuliah:");

        for (int j = 0; j < nilai[0].length; j++) {
            double totalPerMatkul = 0;

            for (int i = 0; i < nilai.length; i++) {
                totalPerMatkul += nilai[i][j];
            }

            System.out.println("Mata kuliah ke-" + (j + 1) + ": " + totalPerMatkul / nilai.length);
        }
    }
}
```

Contoh nilai yang saya masukkan (12 angka, satu mahasiswa per baris):

*Contoh data nilai*

```text
80 90 70
75 85 95
60 70 80
90 100 80
```

*Contoh output yang diharapkan*

```text
Masukkan nilai mahasiswa ke-1
Nilai mata kuliah ke-1: 80
Nilai mata kuliah ke-2: 90
Nilai mata kuliah ke-3: 70
Rata-rata nilai: 80.0
Masukkan nilai mahasiswa ke-2
Nilai mata kuliah ke-1: 75
Nilai mata kuliah ke-2: 85
Nilai mata kuliah ke-3: 95
Rata-rata nilai: 85.0
Masukkan nilai mahasiswa ke-3
Nilai mata kuliah ke-1: 60
Nilai mata kuliah ke-2: 70
Nilai mata kuliah ke-3: 80
Rata-rata nilai: 70.0
Masukkan nilai mahasiswa ke-4
Nilai mata kuliah ke-1: 90
Nilai mata kuliah ke-2: 100
Nilai mata kuliah ke-3: 80
Rata-rata nilai: 90.0

========================================
Rata-rata nilai setiap mata kuliah:
Mata kuliah ke-1: 76.25
Mata kuliah ke-2: 86.25
Mata kuliah ke-3: 81.25
```

> **[ Tempel screenshot di sini: hasil run SIAKAD14.java (input nilai, rata-rata mahasiswa, dan rata-rata mata kuliah) ]**

Saya cek hitungan manual: rata-rata mata kuliah ke-1 = (80 + 75 + 60 + 90) / 4 = 305 / 4 = 76,25. Hasilnya sama dengan output program. Pembagi rata-rata mahasiswa memakai `nilai[i].length` dan pembagi rata-rata mata kuliah memakai `nilai.length`, bukan angka tetap.

## Pertanyaan Percobaan 4

**Pertanyaan 1.** Bagaimana jika jumlah mahasiswa dan jumlah mata kuliah berubah? Ubah program SIAKAD agar keduanya bisa ditentukan saat program berjalan.

Jumlah mahasiswa dan mata kuliah dibaca dulu pakai `Scanner`, lalu array dibuat dengan `new int[jumlahMahasiswa][jumlahMatkul]`. Semua loop memakai `length`, jadi tidak ada angka tetap yang perlu diganti.

*Kode 20 - SIAKAD14.java (versi jumlah mahasiswa dan mata kuliah bisa diubah)*

```java
import java.util.Scanner;

public class SIAKAD14 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Masukkan jumlah mahasiswa: ");
        int jumlahMahasiswa = sc.nextInt();
        System.out.print("Masukkan jumlah mata kuliah: ");
        int jumlahMatkul = sc.nextInt();

        int[][] nilai = new int[jumlahMahasiswa][jumlahMatkul];

        for (int i = 0; i < nilai.length; i++) {
            System.out.println("Masukkan nilai mahasiswa ke-" + (i + 1));
            double totalPerMahasiswa = 0;

            for (int j = 0; j < nilai[i].length; j++) {
                System.out.print("Nilai mata kuliah ke-" + (j + 1) + ": ");
                nilai[i][j] = sc.nextInt();
                totalPerMahasiswa += nilai[i][j];
            }

            System.out.println("Rata-rata nilai: " + totalPerMahasiswa / nilai[i].length);
        }

        System.out.println("\n========================================");
        System.out.println("Rata-rata nilai setiap mata kuliah:");

        for (int j = 0; j < nilai[0].length; j++) {
            double totalPerMatkul = 0;

            for (int i = 0; i < nilai.length; i++) {
                totalPerMatkul += nilai[i][j];
            }

            System.out.println("Mata kuliah ke-" + (j + 1) + ": " + totalPerMatkul / nilai.length);
        }
    }
}
```

*Contoh data masukan (3 mahasiswa, 2 mata kuliah)*

```text
3 2
80 90
70 60
100 90
```

*Contoh output yang diharapkan*

```text
Masukkan jumlah mahasiswa: 3
Masukkan jumlah mata kuliah: 2
Masukkan nilai mahasiswa ke-1
Nilai mata kuliah ke-1: 80
Nilai mata kuliah ke-2: 90
Rata-rata nilai: 85.0
Masukkan nilai mahasiswa ke-2
Nilai mata kuliah ke-1: 70
Nilai mata kuliah ke-2: 60
Rata-rata nilai: 65.0
Masukkan nilai mahasiswa ke-3
Nilai mata kuliah ke-1: 100
Nilai mata kuliah ke-2: 90
Rata-rata nilai: 95.0

========================================
Rata-rata nilai setiap mata kuliah:
Mata kuliah ke-1: 83.33333333333333
Mata kuliah ke-2: 80.0
```

> **[ Tempel screenshot di sini: hasil run SIAKAD14.java versi dinamis ]**

## Pertanyaan Diskusi Percobaan 4

**Pertanyaan D1.** Pada Kode 19, variabel `totalPerMahasiswa` dibuat di dalam loop luar. Apa yang terjadi jika deklarasinya dipindah ke luar loop? Jelaskan dengan contoh nilai.

**Jawaban:**

Kalau dipindah ke luar loop, totalnya tidak kembali ke 0 untuk tiap mahasiswa, jadi nilai mahasiswa sebelumnya ikut terjumlah. Contohnya mahasiswa ke-1 nilainya 80, 90, 70, totalnya 240 dan rata-ratanya 80,0 (benar). Mahasiswa ke-2 nilainya 75, 85, 95 (jumlah 255). Karena total tidak di-reset, totalnya jadi 240 + 255 = 495, rata-ratanya 495 / 3 = 165,0. Padahal seharusnya 85,0. Jadi variabel total harus dibuat dan diisi 0 di dalam loop luar supaya mulai dari awal untuk tiap mahasiswa.

**Pertanyaan D2.** Jika ada nilai yang belum dimasukkan (masih bernilai default 0), bagaimana pengaruhnya terhadap rata-rata? Diskusikan apakah program perlu membedakan "belum diisi" dengan "nilai 0".

**Jawaban:**

Nilai 0 yang sebenarnya belum diisi tetap ikut dihitung, jadi rata-ratanya jadi lebih kecil dari seharusnya. Contohnya nilai 90, 80, dan satu nilai belum diisi (0): rata-ratanya 170 / 3 = 56,67. Padahal rata-rata dari nilai yang ada adalah 85.

Menurut saya program sebaiknya membedakan "belum diisi" dengan "nilai 0", karena mahasiswa memang bisa saja dapat nilai 0. Caranya bisa pakai `Integer[][]` (belum diisi = `null`), atau pakai angka penanda seperti -1, atau membuat array `boolean[][]` untuk menandai yang sudah diisi. Lalu waktu menghitung rata-rata, hanya nilai yang sudah diisi yang dijumlahkan dan dihitung sebagai pembagi.

# Tugas Mandiri: Program Survei

Programnya menyimpan hasil survei 10 responden dengan 6 pertanyaan (jawaban 1 sampai 5) di array dua dimensi. Lalu program menampilkan rata-rata tiap responden (baris), rata-rata tiap pertanyaan (kolom), dan rata-rata keseluruhan. Jumlah responden dan pertanyaan saya simpan di konstanta `JUMLAH_RESPONDEN` dan `JUMLAH_PERTANYAAN` supaya mudah diganti. Saya juga menambahkan pengecekan agar jawaban hanya boleh 1 sampai 5.

*Kode 21 - Survei14.java*

```java
import java.util.Scanner;

public class Survei14 {
    public static void main(String[] args) {
        final int JUMLAH_RESPONDEN = 10;
        final int JUMLAH_PERTANYAAN = 6;

        Scanner sc = new Scanner(System.in);
        int[][] hasil = new int[JUMLAH_RESPONDEN][JUMLAH_PERTANYAAN];

        // Input data survei
        for (int i = 0; i < hasil.length; i++) {
            System.out.println("Responden ke-" + (i + 1));

            for (int j = 0; j < hasil[i].length; j++) {
                int jawaban;
                do {
                    System.out.print("  Jawaban pertanyaan ke-" + (j + 1) + " (1-5): ");
                    jawaban = sc.nextInt();

                    if (jawaban < 1 || jawaban > 5) {
                        System.out.println("  Jawaban harus 1 sampai 5!");
                    }
                } while (jawaban < 1 || jawaban > 5);

                hasil[i][j] = jawaban;
            }
        }

        double totalSemua = 0;

        // Rata-rata setiap responden (per baris)
        System.out.println("\n===== Rata-rata setiap responden =====");
        for (int i = 0; i < hasil.length; i++) {
            double totalResponden = 0;

            for (int j = 0; j < hasil[i].length; j++) {
                totalResponden += hasil[i][j];
            }

            totalSemua += totalResponden;
            System.out.printf("Responden ke-%d : %.2f\n", (i + 1), totalResponden / hasil[i].length);
        }

        // Rata-rata setiap pertanyaan (per kolom)
        System.out.println("\n===== Rata-rata setiap pertanyaan =====");
        for (int j = 0; j < hasil[0].length; j++) {
            double totalPertanyaan = 0;

            for (int i = 0; i < hasil.length; i++) {
                totalPertanyaan += hasil[i][j];
            }

            System.out.printf("Pertanyaan ke-%d : %.2f\n", (j + 1), totalPertanyaan / hasil.length);
        }

        // Rata-rata keseluruhan
        System.out.println("\n===== Rata-rata keseluruhan =====");
        System.out.printf("%.2f\n", totalSemua / (JUMLAH_RESPONDEN * JUMLAH_PERTANYAAN));
    }
}
```

Data contoh untuk dicoba (60 angka, satu responden per baris, bisa langsung di-paste ke konsol):

*Data masukan contoh*

```text
1 5 5 2 3 3
3 1 4 3 4 4
4 1 3 2 3 3
3 3 5 2 2 5
3 2 1 1 1 5
3 1 1 3 2 4
4 5 4 5 1 1
5 5 3 2 1 4
5 2 3 4 5 2
4 3 5 3 1 1
```

*Contoh output yang diharapkan*

```text
===== Rata-rata setiap responden =====
Responden ke-1 : 3.17
Responden ke-2 : 3.17
Responden ke-3 : 2.67
Responden ke-4 : 3.33
Responden ke-5 : 2.17
Responden ke-6 : 2.33
Responden ke-7 : 3.33
Responden ke-8 : 3.33
Responden ke-9 : 3.50
Responden ke-10 : 2.83

===== Rata-rata setiap pertanyaan =====
Pertanyaan ke-1 : 3.50
Pertanyaan ke-2 : 2.80
Pertanyaan ke-3 : 3.40
Pertanyaan ke-4 : 2.70
Pertanyaan ke-5 : 2.30
Pertanyaan ke-6 : 3.20

===== Rata-rata keseluruhan =====
2.98
```

*Catatan: kalau laptop memakai bahasa Indonesia, `printf("%.2f")` bisa menampilkan koma (misalnya 3,17). Itu normal.*

> **[ Tempel screenshot di sini: hasil run Survei14.java (input 10 x 6 jawaban) ]**

> **[ Tempel screenshot di sini: hasil run Survei14.java (rata-rata responden, pertanyaan, dan keseluruhan) ]**

# Refleksi

**Pertanyaan 1.** Sebutkan dua situasi nyata yang bisa dibuat dengan array dua dimensi, dan jelaskan apa yang diwakili baris dan kolom.

**Jawaban:**

- Daftar nilai mahasiswa: baris adalah mahasiswa dan kolom adalah mata kuliah (seperti di SIAKAD).
- Denah kursi bioskop: baris adalah barisan kursi dan kolom adalah nomor kursi di barisan itu.

**Pertanyaan 2.** Apa perbedaan utama array dua dimensi persegi dengan jagged array? Berikan satu contoh kasus untuk masing-masing.

**Jawaban:**

Pada array persegi, semua baris punya jumlah kolom yang sama (dibuat dengan `new tipe[b][k]`). Pada jagged array, jumlah kolom tiap baris boleh beda (dibuat dengan `new tipe[b][]`, lalu tiap baris dibuat sendiri).

- Contoh array persegi: denah kursi bioskop 4 x 2.
- Contoh jagged array: jumlah mata kuliah yang diambil tiap mahasiswa berbeda-beda.

**Pertanyaan 3.** Pada bagian mana dari jobsheet ini Anda paling sering salah indeks? Bagaimana cara mencegahnya?

**Jawaban:**

Menurut saya yang paling membingungkan di Percobaan 2. Nomor baris dan kolom yang diketik pengguna mulai dari 1, sedangkan indeks array mulai dari 0, jadi harus ditulis `[baris - 1][kolom - 1]`. Saya juga hampir salah di batas loop, yaitu tertukar antara `<` dan `<=`. Supaya tidak salah, saya memakai `array.length` dan `array[i].length` sebagai batas loop, mengecek input sebelum dipakai sebagai indeks, dan mencoba nilai batas seperti kolom 0 atau baris 7.

# Kesimpulan

- Array dua dimensi adalah array yang isinya array lagi. `array[i]` adalah satu baris dan `array[i][j]` adalah elemen di baris ke-i kolom ke-j. Indeks mulai dari 0.
- `array.length` untuk jumlah baris dan `array[i].length` untuk jumlah kolom di baris ke-i, jadi sebaiknya loop tidak memakai angka tetap.
- Elemen yang belum diisi punya nilai default (`null` untuk `String`, 0 untuk `int`), dan ukuran array tidak bisa diubah setelah dibuat.
- Nested loop dipakai untuk menelusuri baris dan kolom, misalnya untuk menghitung rata-rata per baris dan per kolom.
- Menyalin array dua dimensi dengan `=` atau `clone()` belum cukup. Supaya benar-benar terpisah harus deep copy per baris.
