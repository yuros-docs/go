---
date: 2026-12-28 09:00:00 +07:00
title: "Go Output"
group: "Go"
sorts: 4
terms: "programing"
owner: nadisa
description: "Cara menampilkan teks dan nilai di Go"
---

## General

Untuk menampilkan sesuatu ke layar, Go punya tiga fungsi, yaitu `Print()`, `Println()`, dan `Printf()`. Ketiganya ada di package `fmt`, makanya hampir semua contoh kode Go selalu diawali dengan `import "fmt"`.

`Print()` menampilkan nilai apa adanya. Kalau mau pindah baris, kita harus menambahkan `\n` sendiri. `Println()` lebih praktis karena otomatis memberi spasi antar nilai dan pindah baris di akhir.

`Printf()` dipakai kalau tampilannya mau diatur. Caranya dengan menaruh kode seperti `%v` untuk nilai atau `%T` untuk tipe datanya, lalu nilainya ditulis di belakang.

## Attribute

- `Print()` menampilkan nilai tanpa pindah baris
- `Println()` menampilkan nilai lalu pindah baris
- `Printf()` menampilkan nilai sesuai format
- `%v` nilai, `%T` tipe data, `%d` angka bulat, `%s` teks, `%.2f` desimal dua angka

## Example

### code snipet 1

Contoh dari W3Schools dengan `i dan j`.

```go
package main
import "fmt"

func main() {
  var i,j string = "Hello","World"

  fmt.Print(i)
  fmt.Print(j)
}
```

### code snipet 2

Memakai `\n`.

```go
package main
import "fmt"

func main() {
  var i,j string = "Hello","World"

  fmt.Print(i, "\n")
  fmt.Print(j, "\n")
}
```

### code snipet 3

`Print()`Dimungkinkan juga untuk hanya menggunakan satu Print() untuk mencetak beberapa variabel sekaligus
```go
package main
import "fmt"

func main() {
  var i,j string = "Hello","World"

  fmt.Print(i, "\n",j)
}
```

### code snipet 4

Melihat nilai dan tipe data dengan `Printf()`.

```go
package main

import "fmt"

func main() {
	umur := 20
	fmt.Printf("Nilai: %v, tipe: %T\n", umur, umur) // Nilai: 20, tipe: int
}
```

### code snipet 5

Membuat kalimat dengan `Printf()`.

```go
package main

import "fmt"

func main() {
	nama := "Dimas"
	semester := 3
	ipk := 3.756
	fmt.Printf("%s semester %d, IPK %.2f\n", nama, semester, ipk)
	// Dimas semester 3, IPK 3.76
}
```

## Security and Privacy

Halaman W3Schools tidak membahas bagian ini. 

## Technical Summary

`Println()` cocok untuk tampilan sederhana, sedangkan `Printf()` cocok kalau formatnya perlu rapi. Kalau kode format dan nilainya tidak cocok, hasilnya akan aneh, misalnya `%d` diisi teks.

## Spesifications

- Ketiga fungsi berasal dari package `fmt`
- `\n` dipakai untuk pindah baris
- `Printf()` tidak pindah baris otomatis

## Compability

| Teknologi | Keterangan |
| --- | --- |
| C | `printf` di C mirip dengan `Printf()` |
| Java | `System.out.println` mirip dengan `Println()` |
| Python | `print()` otomatis pindah baris seperti `Println()` |

## Reference

- W3Schools. (n.d.). *Go output functions*. https://www.w3schools.com/go/go_output.php
- W3Schools. (n.d.). *Go formatting verbs*. https://www.w3schools.com/go/go_formatting_verbs.php
