---
date: 2026-12-28T22:41:00+07:00
title: "Go Syntax"
group: 3D
sorts: 4
terms: "programing"
owner: Rifky Zainul Muttaqin
description: "Penjelasan struktur dasar sintaks Go mulai dari deklarasi package, import, fungsi main, aturan pernyataan, sampai penempatan kurung kurawal."
---

## General

Sebuah file Go biasanya terdiri dari beberapa bagian utama: deklarasi *package*, mengimpor *package*, fungsi, serta pernyataan dan ekspresi. Di Go, setiap kode yang bisa dijalankan (*executable*) selalu berada di dalam `package main`, dan semua perintah di dalam kurung kurawal `{}` milik fungsi `main()` akan dieksekusi saat program berjalan.

## Attribute

* `package main`: Mendefinisikan bahwa file ini termasuk ke dalam *package* utama yang bisa dijalankan.
* `import "fmt"`: Mengimpor paket standar `fmt` supaya kita bisa memakai fungsi-fungsi di dalamnya.
* **Spasi Kosong (*White Space*)**: Go mengabaikan baris kosong atau spasi tambahan, jadi bisa dipakai biar kode lebih enak dibaca.
* `func main() {}`: Fungsi utama tempat eksekusi program dimulai.
* `fmt.Println()`: Fungsi dari paket `fmt` untuk menampilkan teks ke layar.
* **Pernyataan (*Statements*)**: Dipisahkan oleh akhir baris (menekan tombol **Enter**) yang otomatis menambahkan titik koma (`;`) di belakang layar, atau bisa juga ditulis langsung pakai tanda `;`.
* **Kurung Kurawal `{`**: Kurung kurawal buka tidak boleh diletakkan di awal baris baru.

## Example

### Struktur dasar sintaks Go

```go
package main

import "fmt"

func main() {
  fmt.Println("Belajar Sintaks Go!")
}
```

### Contoh error karena kurung kurawal `{` di baris baru

```go
package main

import "fmt"

func main()
{
  fmt.Println("Ini akan error!")
}
```

### Penulisan kode ringkas dalam satu baris (*compact code*)

Cara ini valid tapi tidak disarankan karena bikin kode susah dibaca:

```go
package main; import "fmt"; func main() { fmt.Println("Halo dari satu baris!"); }
```

### Latihan melengkapi fungsi output

Masukkan bagian yang hilang supaya bisa menampilkan `"Belajar Sintaks Go!"`:

```go
package main
import "fmt"

func main() {
  ________("Belajar Sintaks Go!")
}
```

## Security and Privacy

Pada materi sintaks dasar ini tidak ada fitur keamanan khusus yang dibahas. Membiasakan diri menulis kode yang rapi (menghindari *compact code* satu baris) dan mengikuti aturan sintaks standar sangat membantu mengurangi kesalahan saat program nanti berkembang lebih besar.

## Technical Summary

Di Go, menekan tombol **Enter** di akhir baris secara implisit dianggap sebagai akhir pernyataan (`;`) oleh *compiler*. Karena aturan itulah, tanda kurung kurawal buka `{` wajib berada di baris yang sama dengan deklarasi fungsi agar tidak dianggap sebagai akhir baris yang salah dan memicu *error*.

## Spesifications

Bahasa pemrograman Go dengan aturan sintaks *implicit semicolon*, titik masuk `func main()`, serta *package* utama `main`.

## Compability

| Gaya Penulisan | Status di Compiler Go | Keterangan |
| --- | --- | --- |
| Multi-baris dengan spasi kosong | Valid | Direkomendasikan karena rapi dan mudah dibaca |
| Satu baris (*compact code*) dengan `;` | Valid | Tidak disarankan karena sulit dibaca |
| Kurung kurawal `{` di awal baris baru | Tidak valid (*Error*) | Melanggar aturan penyisipan titik koma otomatis |

## Reference

* W3Schools. GO, Syntax. https://www.w3schools.com/go/go_syntax.php