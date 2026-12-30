---
date: 2026-12-28 09:00:00 +07:00
title: "Go Data Types"
group: "Go"
sorts: 5
terms: "programming"
owner: nadisa
description: "terjemahan tipe data dasar di Go"
---

## General

Tipe data adalah konsep penting dalam pemrograman. Tipe data menentukan ukuran dan jenis nilai yang dapat disimpan oleh sebuah variabel.

Go adalah bahasa dengan tipe statis (statically typed), artinya setelah tipe variabel ditentukan, variabel tersebut hanya dapat menyimpan data dengan tipe itu saja.

Go memiliki tiga tipe data dasar:

**bool**: merepresentasikan nilai boolean, yaitu true atau false  
**Numeric**: merepresentasikan bilangan bulat (integer), bilangan desimal (floating point), dan bilangan kompleks (complex)  
**string**: merepresentasikan nilai teks (string)
 
## Attribute

| Tipe | Isi | Contoh |
| --- | --- | --- |
| `bool` | Benar atau salah | `true` |
| `int` | Angka bulat | `25` |
| `uint` | Angka bulat yang tidak negatif | `10` |
| `float32`, `float64` | Angka desimal | `3.14` |
| `string` | Teks | `"Halo"` |

## Example

### code snippet 1

Contoh dari W3Schools untuk tipe `float64`.

```go
package main

import "fmt"

func main() {
	var x float64 = 1.7e+308
	fmt.Printf("Type: %T, value: %v", x, x)
}
```

### code snippet 2

Beberapa tipe data dalam satu program.

```go
package main

import "fmt"

func main() {
	var nama string = "Sinta"
	var umur int = 19
	var tinggi float32 = 158.5
	var aktif bool = true

	fmt.Println(nama, umur, tinggi, aktif) // Sinta 19 158.5 true
}
```

### code snippet 3

Boolean dari hasil perbandingan.

```go
package main

import "fmt"

func main() {
	nilai := 80
	lulus := nilai >= 75
	fmt.Println("Lulus:", lulus) // Lulus: true
}
```

### code snipet 4

Mengecek tipe data.

```go
package main

import "fmt"

func main() {
	fmt.Printf("%T\n", 10)     // int
	fmt.Printf("%T\n", 10.5)   // float64
	fmt.Printf("%T\n", "10")   // string
	fmt.Printf("%T\n", 10 > 5) // bool
}
```

### code snippet 5

Mengubah `int` ke `float64` supaya hasil baginya tidak dibulatkan ke bawah.

```go
package main

import "fmt"

func main() {
	total := 250
	jumlah := 3

	fmt.Println(total / jumlah) // 83
	rata := float64(total) / float64(jumlah)
	fmt.Printf("%.2f\n", rata) // 83.33
}
```

## Security and Privacy

Tidak ada pembahasan khusus di W3Schools. Yang perlu diperhatikan adalah batas ukuran angka. Kalau hasil hitungan melewati batas tipe `int`, nilainya bisa jadi salah tanpa muncul error. Ini berbahaya untuk data seperti stok atau saldo.

## Technical Summary

Go tidak mencampur tipe data secara otomatis. Variabel `int` dan `float64` harus disamakan dulu tipenya sebelum dihitung bersama. Ukuran `int` sendiri mengikuti sistem yang dipakai, bisa 32 atau 64 bit.

## Specifications

| Tipe | Ukuran |
| --- | --- |
| `int8` | 8 bit, dari -128 sampai 127 |
| `int32` | 32 bit |
| `int64` | 64 bit |
| `float32` | 32 bit |
| `float64` | 64 bit |

## Compatibility

| Teknologi | Keterangan |
| --- | --- |
| Java | `float64` di Go setara dengan `double` |
| Python | Tipe tidak perlu ditulis dan bisa berubah |
| JavaScript | Angka bulat dan desimal biasa sama-sama bertipe `number` |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go data types*. https://www.w3schools.com/go/go_data_types.php
- W3Schools. (n.d.). *Go float data types*. https://www.w3schools.com/go/go_float_data_type.php
