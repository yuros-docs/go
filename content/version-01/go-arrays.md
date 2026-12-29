---
date: 2026-12-28 09:00:00 +07:00
title: "Go Arrays"
group: "Go"
sorts: 6
terms: "programming"
owner: nadisa
description: "terjemahan arrays di go"
---

## General
### Pengertian Arrays
Array digunakan untuk menyimpan beberapa nilai dengan tipe data yang sama di dalam satu variabel, alih-alih mendeklarasikan variabel yang terpisah untuk setiap nilai.

Kalau ada banyak data yang jenisnya sama, repot juga kalau harus dibuatkan variabel satu per satu. Dengan array, semuanya bisa disimpan dalam satu variabel.

Panjang array di Go sudah pasti dan tidak bisa ditambah. Panjangnya bisa kita tulis sendiri, misalnya `[3]int`, atau pakai `[...]` supaya Go yang menghitung dari jumlah isinya.

Setiap isi array punya nomor urut yang disebut indeks, dan mulainya dari 0. Jadi data pertama ada di `[0]`, data kedua di `[1]`, dan seterusnya. Lewat indeks ini kita bisa mengambil atau mengganti isinya. Bagian yang belum diisi akan memakai nilai bawaan, misalnya 0 untuk `int`.

## Attribute

- `[3]int{}` array dengan panjang 3
- `[...]int{}` panjangnya dihitung otomatis
- `array[0]` mengambil data pertama
- `len()` melihat panjang array

## Example

### code snippet 1

Contoh dari W3Schools, cuma mengisi indeks 1 dan 2.

```go
package main

import "fmt"

func main() {
	arr1 := [5]int{1: 10, 2: 40}
	fmt.Println(arr1)
}
```

### code snippet 2

Array berisi teks.

```go
package main

import "fmt"

func main() {
	matkul := [3]string{"Algoritma", "Basis Data", "Statistika"}
	fmt.Println(matkul) // [Algoritma Basis Data Statistika]
}
```

### code snippet 3

Mengambil data dari array.

```go
package main

import "fmt"

func main() {
	nilai := [3]int{75, 80, 90}
	fmt.Println("Nilai pertama:", nilai[0]) // 75
	fmt.Println("Nilai ketiga:", nilai[2])  // 90
}
```

### code snippet 4

Mengganti isi array.

```go
package main

import "fmt"

func main() {
	nilai := [3]int{75, 80, 90}
	nilai[1] = 85
	fmt.Println(nilai) // [75 85 90]
}
```

### code snippet 5

Array yang baru diisi sebagian dan mengecek panjangnya.

```go
package main

import "fmt"

func main() {
	nilai := [5]int{80, 90}
	fmt.Println(nilai)      // [80 90 0 0 0]
	fmt.Println(len(nilai)) // 5
}
```

## Security and Privacy

W3Schools tidak membahas bagian ini.

## Technical Summary

Array cocok untuk data yang jumlahnya sudah pasti. Saat array dimasukkan ke variabel lain, isinya ikut disalin, jadi perubahan di salinan tidak memengaruhi array yang asli. Untuk data yang jumlahnya bisa berubah, lebih enak pakai slice.

## Specifications

- Semua isi harus bertipe sama
- Panjang array tidak bisa berubah
- Indeks mulai dari 0
- `[3]int` dan `[5]int` dianggap tipe yang berbeda

## Compatibility

| Teknologi | Keterangan |
| --- | --- |
| Java | Panjang array juga tetap |
| JavaScript | Array bisa bertambah dan isinya boleh campur |
| Python | Lebih sering memakai list yang panjangnya bisa berubah |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go arrays*. https://www.w3schools.com/go/go_arrays.php
