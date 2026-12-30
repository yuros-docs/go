---
date: 2026-12-28 09:00:00 +07:00
title: "Go Operators"
group: "Go"
sorts: 8
terms: "programming"
owner: nadisa
description: "Mengenal operator di Go"
---

## General

Operator adalah tanda yang dipakai untuk mengolah nilai. Contoh paling gampang adalah `+` untuk menjumlahkan. Yang dijumlahkan bisa dua angka langsung, variabel dengan angka, atau dua variabel.

Go membagi operator jadi lima kelompok. Aritmatika dipakai untuk hitungan, penugasan untuk mengisi variabel, dan perbandingan untuk membandingkan dua nilai. Lalu ada operator logika untuk menggabungkan kondisi, dan bitwise untuk mengolah angka dalam bentuk biner.

Untuk program sederhana, bitwise agak jarang dipakai. Empat kelompok lainnya hampir selalu ketemu.

## Attribute

| Kelompok | Operator |
| --- | --- |
| Aritmatika | `+`, `-`, `*`, `/`, `%`, `++`, `--` |
| Penugasan | `=`, `+=`, `-=`, `*=`, `/=` |
| Perbandingan | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Logika | `&&`, `\|\|`, `!` |
| Bitwise | `&`, `\|`, `^`, `<<`, `>>` |

## Example

### code snippet 1

Contoh dari W3Schools dengan operator `+`.

```go
package main

import "fmt"

func main() {
	var (
		sum1 = 100 + 50
		sum2 = sum1 + 250
		sum3 = sum2 + sum2
	)
	fmt.Println(sum3)
}
```

### code snippet 2

Operator hitungan.

```go
package main

import "fmt"

func main() {
	a, b := 17, 5
	fmt.Println(a - b) // 12
	fmt.Println(a * b) // 85
	fmt.Println(a / b) // 3
	fmt.Println(a % b) // 2
}
```

### code snippet 3

Mengubah isi variabel dengan operator penugasan.

```go
package main

import "fmt"

func main() {
	saldo := 100000
	saldo += 50000
	saldo -= 30000
	fmt.Println("Sisa saldo:", saldo) // Sisa saldo: 120000
}
```

### code snippet 4

Membandingkan dua nilai.

```go
package main

import "fmt"

func main() {
	nilai := 78
	batas := 75
	fmt.Println(nilai > batas)  // true
	fmt.Println(nilai == batas) // false
}
```

### code snippet 5

Menggabungkan kondisi.

```go
package main

import "fmt"

func main() {
	hadir := 80
	nilai := 70
	fmt.Println(hadir >= 75 && nilai >= 75) // false
	fmt.Println(hadir >= 75 || nilai >= 75) // true
}
```

## Security and Privacy

Tidak dibahas di halaman W3Schools. 

## Technical Summary

Pembagian dua `int` menghasilkan `int`, jadi `17 / 5` hasilnya 3 dan angka di belakang koma dibuang. Seperti matematika biasa, perkalian dan pembagian dikerjakan lebih dulu daripada penjumlahan. Pakai tanda kurung kalau urutannya mau diubah.

## Specifications

- Dua variabel yang dihitung harus bertipe sama
- `++` dan `--` hanya bisa ditulis setelah nama variabel
- Hasil operator perbandingan dan logika adalah `true` atau `false`

## Compatibility

| Teknologi | Keterangan |
| --- | --- |
| Java dan C | Sebagian besar operatornya sama |
| JavaScript | Punya `===`, sedangkan Go tidak |
| Python | Memakai `and`, `or`, `not` untuk logika |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go operators*. https://www.w3schools.com/go/go_operators.php
- W3Schools. (n.d.). *Go arithmetic operators*. https://www.w3schools.com/go/go_arithmetic_operators.php
