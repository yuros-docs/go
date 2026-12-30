---
date: 2026-12-28T09:00:00+07:00
title: "Go Conditions"
group: "Go"
sorts: 9
terms: "programming"
owner: nadisa
description: "terjemahan go conditions"
---

## General

Kondisi dipakai supaya program bisa memilih apa yang harus dilakukan. Misalnya kalau nilai mahasiswa di atas 75 tampilkan "Lulus", kalau tidak tampilkan "Mengulang".

Hasil sebuah kondisi cuma dua, `true` atau `false`. Untuk membuatnya kita pakai operator perbandingan seperti `>` dan `==`. Kalau syaratnya lebih dari satu, bisa digabung dengan `&&` (dan) atau `||` (atau).

Di Go ada `if` untuk syarat pertama, `else if` kalau mau mengecek syarat lain, dan `else` kalau semua syarat tidak terpenuhi. Selain itu ada `switch`, yang biasanya dipakai kalau pilihannya banyak. Penulisan `if` harus huruf kecil, karena `If` atau `IF` akan dianggap error.

## Attribute

- `if` dijalankan kalau syaratnya benar
- `else if` mengecek syarat berikutnya
- `else` dijalankan kalau tidak ada syarat yang cocok
- `&&`, `||`, dan `!` untuk menggabungkan atau membalik syarat

## Example

### code snippet 1

Contoh dari W3Schools.

```go
package main

import "fmt"

func main() {
	if 20 > 18 {
		fmt.Println("20 is greater than 18")
	}
}
```

### code snippet 2

Memakai variabel di dalam `if`.

```go
package main

import "fmt"

func main() {
	stok := 3
	if stok < 5 {
		fmt.Println("Stok hampir habis")
	}
}
```

### code snippet 3

Memakai `else`.

```go
package main

import "fmt"

func main() {
	umur := 16
	if umur >= 17 {
		fmt.Println("Sudah boleh membuat KTP")
	} else {
		fmt.Println("Belum cukup umur")
	}
}
```

### code snippet 4

Memakai `else if`.

```go
package main

import "fmt"

func main() {
	nilai := 82
	if nilai >= 85 {
		fmt.Println("Nilai A")
	} else if nilai >= 70 {
		fmt.Println("Nilai B")
	} else {
		fmt.Println("Nilai C")
	}
}
```

### code snippet 5

`if` di dalam `if`.

```go
package main

import "fmt"

func main() {
	punyaAkun := true
	passwordBenar := false

	if punyaAkun {
		if passwordBenar {
			fmt.Println("Berhasil masuk")
		} else {
			fmt.Println("Password salah")
		}
	}
}
```

## Security and Privacy

W3Schools tidak membahas keamanan di bagian ini. Kalau kondisi dipakai untuk mengatur hak akses, lebih aman menolak dulu semua orang dan hanya membuka akses untuk yang memenuhi syarat.

## Technical Summary

Syarat dicek dari atas ke bawah. Begitu ada yang cocok, sisanya dilewati. Makanya urutan berpengaruh. Kalau di snippet 4 syarat `nilai >= 70` ditaruh paling atas, nilai 90 pun akan dapat B.

## Specifications

- Syarat harus menghasilkan `true` atau `false`
- Kurung kurawal wajib ada walaupun isinya satu baris
- `else` harus sebaris dengan kurung kurawal penutup sebelumnya
- Tanda kurung `( )` di sekitar syarat tidak wajib

## Compatibility

| Teknologi | Keterangan |
| --- | --- |
| Java dan C | Mirip, tapi syaratnya wajib memakai tanda kurung |
| Python | Memakai `elif`, bukan `else if` |
| JavaScript | Angka atau teks bisa langsung jadi syarat, di Go tidak bisa |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go conditions*. https://www.w3schools.com/go/go_conditions.php
- W3Schools. (n.d.). *Go if statement*. https://www.w3schools.com/go/go_if_statement.php
