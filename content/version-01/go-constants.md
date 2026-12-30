---
date: 2026-12-28 09:00:00 +07:00
title: "Go Constants"
group: "Go"
sorts: 3
terms: "programming"
owner: nadisa
description: "Penjelasan konstanta pada bahasa Go, termasuk konstanta bertipe, tanpa tipe, dan iota"
---

## General

Jika sebuah variabel harus memiliki nilai tetap yang tidak dapat diubah, kita dapat menggunakan keyword const. Keyword const mendeklarasikan variabel sebagai "konstanta", yang berarti nilainya tidak dapat diubah dan hanya dapat dibaca (read-only).

const NAMA_KONSTANTA tipe = nilai

Catatan: nilai konstanta harus diberikan saat dideklarasikan.
#### Aturan Konstanta
 
* Nama konstanta mengikuti aturan penamaan yang sama dengan variabel  
* Nama konstanta biasanya ditulis dengan huruf kapital (agar mudah dibedakan dari variabel)  
* Konstanta dapat dideklarasikan baik di dalam maupun di luar fungsi

## Attribute

- **`const`**: Kata kunci deklarasi konstanta.
- **Typed constant**: Konstanta dengan tipe yang disebutkan, misalnya `const Maks int = 5`.
- **Untyped constant**: Konstanta tanpa tipe eksplisit, misalnya `const Pi = 3.14`.
- **`iota`**: Penghitung bawaan dalam blok `const`, dimulai dari 0.
- **Blok `const ( )`**: Pengelompokan beberapa konstanta.

## Example

### code snipet 1

Konstanta tanpa tipe.

```go
package main
import "fmt"

const A = 1

func main() {
  fmt.Println(A)
}
```

### code snipet 2

Konstanta bertipe.

```go
package main
import "fmt"

const A int = 1

func main() {
  fmt.Println(A)
}
```

### code snipet 3

Mengelompokkan konstanta.

```go
package main
import "fmt"

const (
  A int = 1
  B = 3.14
  C = "Hi!"
)

func main() {
  fmt.Println(A)
  fmt.Println(B)
  fmt.Println(C)
}
```

### code snipet 4

Nilai berurutanndengan `iota`.

```go
package main

import "fmt"

type Status int

const (
	Draf Status = iota
	Ditinjau
	Terbit
)

func main() {
	fmt.Println(Draf, Ditinjau, Terbit) // 0 1 2
}
```

### code snipet 5

Konstanta tanpa tipe dapat melampaui ukuran `int` selama hasil akhirnya muat.

```go
package main

import "fmt"

const Besar = 1 << 100

func main() {
	fmt.Println(Besar >> 98) // 4
}
```

## Security and Privacy

- Jangan menyimpan password atau API key sebagai konstanta. Nilai string yang dipakai program dapat diekstrak dari file binary.
- Konstanta aman dibaca banyak goroutine karena nilainya tidak bisa berubah.
- Menyimpan batas keamanan, misalnya jumlah maksimal percobaan login, sebagai konstanta mencegah perubahan tidak sengaja saat runtime.

## Technical Summary

Konstanta dievaluasi saat kompilasi. Karena bukan variabel, konstanta tidak memiliki alamat memori yang bisa diambil dengan `&`. Berbeda dari variabel lokal, konstanta yang tidak dipakai tidak menyebabkan error kompilasi.

Urutan `iota` bergantung pada posisi baris. Jika nilainya disimpan ke database, menyisipkan konstanta di tengah blok akan menggeser arti data lama.

## Spesifications

- Tipe yang diizinkan adalah boolean, rune, integer, floating-point, complex, dan string.
- Array, slice, map, dan struct tidak dapat menjadi konstanta.
- Konstanta wajib diberi nilai saat dideklarasikan, kecuali baris lanjutan dalam blok `const` yang mengulang ekspresi sebelumnya.
- Operator `:=` tidak dapat dipakai untuk konstanta.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
| --- | --- | --- |
| Package `math` | Didukung | Menyediakan konstanta seperti `math.Pi` dan `math.MaxInt64` |
| Package `time` | Didukung | Konstanta tanpa tipe dapat langsung dikalikan `time.Second` |
| Tool `stringer` | Didukung | Membuat method `String()` untuk konstanta bertipe integer |
| Java `enum` | Tidak setara | `iota` hanya menghasilkan angka dan tidak membatasi nilai yang sah |
| JavaScript `const` | Berbeda konsep | Di JavaScript, isi objek `const` masih dapat diubah |

## Reference

- W3Schools. (n.d.). *Go constants*. https://www.w3schools.com/go/go_constants.php
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
