---
date: 2026-12-28 09:00:00 +07:00
title: "Go Slices"
group: "Go"
sorts: 7
terms: "programming"
owner: nadisa
description: "terjemahan slice di Go"
---

## General

Slice mirip dengan array, sama-sama dipakai untuk menyimpan banyak data yang tipenya sama. Bedanya, panjang slice bisa bertambah atau berkurang. Karena itu slice lebih sering dipakai daripada array.

Ada tiga cara membuatnya. Bisa langsung ditulis isinya seperti `[]int{1, 2, 3}`, bisa diambil dari sebagian array, atau pakai fungsi `make()`.

Di slice ada istilah panjang dan kapasitas. Panjang adalah jumlah data yang ada sekarang dan dicek dengan `len()`. Kapasitas adalah batas slice bisa bertambah sebelum butuh tempat baru, dicek dengan `cap()`.

## Attribute

- `[]int{}` membuat slice
- `array[awal:akhir]` membuat slice dari array
- `make()` membuat slice dengan panjang dan kapasitas tertentu
- `len()` melihat panjang
- `cap()` melihat kapasitas
- `append()` menambah data

## Example

### code snippet 1

Contoh dari W3Schools yang saya pendekkan, slice dibuat dari array.

```go
package main

import "fmt"

func main() {
	arr1 := [6]int{10, 11, 12, 13, 14, 15}
	myslice := arr1[2:4]
	fmt.Printf("myslice = %v\n", myslice)
}
```

### code snippet 2

Membuat slice langsung dengan isinya.

```go
package main

import "fmt"

func main() {
	buah := []string{"Apel", "Mangga", "Jeruk"}
	fmt.Println(buah)      // [Apel Mangga Jeruk]
	fmt.Println(len(buah)) // 3
	fmt.Println(cap(buah)) // 3
}
```

### code snippet 3

Membuat slice dengan `make()`.

```go
package main

import "fmt"

func main() {
	nilai := make([]int, 3, 5)
	nilai[0] = 90
	fmt.Println(nilai)                  // [90 0 0]
	fmt.Println(len(nilai), cap(nilai)) // 3 5
}
```

### code snippet 4

Menambah data dengan `append()`.

```go
package main

import "fmt"

func main() {
	antrean := []string{"Ani", "Budi"}
	antrean = append(antrean, "Citra")
	fmt.Println(antrean) // [Ani Budi Citra]
}
```

### code snippet 5

Mengubah slice yang berasal dari array.

```go
package main

import "fmt"

func main() {
	nilai := [4]int{70, 75, 80, 85}
	sebagian := nilai[1:3]
	sebagian[0] = 100

	fmt.Println(sebagian) // [100 80]
	fmt.Println(nilai)    // [70 100 80 85]
}
```

## Security and Privacy

Bagian ini tidak ada di W3Schools. Dari snippet 5 kelihatan kalau mengubah slice bisa ikut mengubah array asalnya. Kalau datanya penting, lebih aman disalin dulu dengan `copy()` supaya data asli tidak ikut berubah.

## Technical Summary

Slice sebenarnya menunjuk ke sebuah array. Saat datanya ditambah dan kapasitasnya sudah penuh, Go membuat tempat baru yang lebih besar. Hasil `append()` harus disimpan lagi ke variabel, contohnya `data = append(data, 5)`.

## Specifications

- Slice kosong punya panjang 0 dan kapasitas 0
- Pada `[2:4]`, data di indeks 4 tidak ikut diambil
- Kalau kapasitas di `make()` tidak ditulis, nilainya sama dengan panjang
- Semua isi harus bertipe sama

## Compatibility

| Teknologi | Keterangan |
| --- | --- |
| Array Go | Slice bisa dibuat dari array |
| Python | Mirip list, tapi potongan list di Python adalah salinan |
| Java | Fungsinya mirip `ArrayList` |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go slices*. https://www.w3schools.com/go/go_slices.php
- W3Schools. (n.d.). *Go modify slices*. https://www.w3schools.com/go/go_slices_modify.php
