---
date: 2026-12-28T09:00:00+07:00
title: Go Variables
group:
sorts: 2
terms: programing
owner: nadisa
description: Terjemahan materi Go Variables.=.
---
 
## General
Variabeladalah wadah buat menyimpan data. Isinya bisa macam-macam, misalnya angka bulat (`int`), angka desimal (`float32`), teks (`string`), atau nilai benar dan salah (`bool`).

Ada dua cara membuat variabel di Go. Yang pertama pakai kata `var`, lalu diikuti nama dan tipenya. Yang kedua pakai tanda `:=`, dan ini lebih singkat karena tipenya ditentukan sendiri oleh Go dari nilai yang kita isi.

Bedanya, `var` bisa dipakai di dalam atau di luar fungsi, dan nilainya boleh diisi belakangan. Kalau `:=` cuma bisa dipakai di dalam fungsi dan harus langsung ada nilainya.

Variabel yang belum diisi juga tidak benar-benar kosong. Go memberi nilai bawaan sesuai tipenya, contohnya `0` untuk `int` dan `false` untuk `bool`.

 
#### Tipe Variabel di Go
 
Di Go terdapat beberapa **tipe** variabel, contohnya:
 
* `int` adalah  menyimpan bilangan bulat (whole numbers), seperti 123 atau \-123  
* `float32` adalah menyimpan bilangan desimal, seperti 19.99 atau \-19.99  
* `string` adalah menyimpan teks, seperti "Hello World". Nilai string ditulis di antara tanda kutip ganda  
* `bool` adalah menyimpan nilai dengan dua keadaan: true atau false
 
 
#### Mendeklarasikan (Membuat) Variabel
 
Di Go, ada dua cara untuk mendeklarasikan variabel:
 
**1\. Dengan keyword `var`:**
 
```go
var namaVariabel tipe = nilai
```
 
Catatan: kamu harus menyebutkan tipe **atau** nilai (atau keduanya).
 
**2\. Dengan tanda `:=`:** 
 
```go
namaVariabel := nilai
```
 
Catatan: dalam kasus ini, tipe variabel **ditentukan otomatis (inferred)** dari nilainya, artinya compiler yang memutuskan tipe variabel berdasarkan nilai tersebut. Tidak mungkin mendeklarasikan variabel menggunakan `:=` tanpa memberi nilai kepadanya.
 
#### Deklarasi dengan Nilai Awal
 
Jika nilai variabel sudah diketahui sejak awal, kita dapat mendeklarasikan variabel dan memberi nilai dalam satu baris:
 
Lihat code snipet 1.
 
Catatan: tipe variabel `student2` dan `x` **ditentukan otomatis** dari nilainya.
 
#### Deklarasi Tanpa Nilai Awal
 
Di Go, semua variabel selalu diinisialisasi. Jadi, jika kita mendeklarasikan variabel tanpa nilai awal, nilainya akan diatur ke nilai default dari tipe-nya:
 
Lihat code snipet 2.
 
#### Memberi Nilai Setelah Deklarasi
 
Kita juga dapat memberi nilai ke variabel setelah dideklarasikan. Ini berguna untuk kasus di mana nilainya belum diketahui saat awal.
 
Lihat code snipet 3.
 
#### Perbedaan antara `var` dan `:=`
 
| `var` | `:=` |
| :---: | :---: |
| Dapat digunakan di dalam dan di luar fungsi | Hanya dapat digunakan di dalam fungsi |
| Deklarasi variabel dan pemberian nilai dapat dilakukan terpisah | Deklarasi variabel dan pemberian nilai tidak dapat dipisah (harus dalam baris yang sama) |
 
Contoh deklarasi variabel di luar fungsi dengan keyword `var`:
 
Lihat code snipet 4.
 
**Jika `:=` digunakan di luar fungsi seperti contoh berikut, program akan menghasilkan error:**
 
```go
package main
 
import "fmt"
 
a := 1
 
func main() {
	fmt.Println(a)
}
```
 
`./prog.go:5:1: syntax error: non-declaration statement outside function body`
 
## Attribute
 
| Attribute | Keterangan |
| --- | --- |
| `var` | Deklarasi variabel |
| `:=` | Deklarasi singkat di dalam fungsi |
| `int` | Bilangan bulat |
| `float32` | Bilangan desimal |
| `string` | Teks |
| `bool` | true atau false |
 
## Example
 
### code snipet 1
 
```go
package main
 
import "fmt"
 
func main() {
	var student1 string = "John" // tipe string ditentukan secara eksplisit
	var student2 = "Jane"        // tipe string ditentukan otomatis
	x := 2                       // tipe int ditentukan otomatis
 
	fmt.Println(student1)
	fmt.Println(student2)
	fmt.Println(x)
}
```
 
### code snipet 2
 
```go
package main
 
import "fmt"
 
func main() {
	var a string
	var b int
	var c bool
 
	fmt.Println(a) // output: ""  (string kosong)
	fmt.Println(b) // output: 0
	fmt.Println(c) // output: false
}
```
 
### code snipet 3
 
```go
package main
 
import "fmt"
 
func main() {
	var student1 string
	student1 = "John"
 
	fmt.Println(student1)
}
```
 
### code snipet 4
 
```go
package main
 
import "fmt"
 
var a int
var b int = 2
var c = 3
 
func main() {
	a = 1
 
	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
}
```
 
### code snipet 5
 
*Contoh tambahan, bukan dari halaman sumber.*
 
```go
package main
 
import "fmt"
 
func main() {
	nama, umur := "Budi", 20
	fmt.Println(nama, umur)
}
```
 
## Security and Privacy
 
Materi ini tidak memiliki pembahasan khusus mengenai keamanan dan privasi.
 
## Technical Summary
 
Materi Go Variables membahas `var`, `:=`, `int`, `float32`, `string`, `bool` pada bahasa Go.
 
## Spesifications
 
Materi ini tidak memiliki pembahasan khusus mengenai spesifikasi teknis.
 
## Compability
 
| Teknologi | Keterangan |
| --- | --- |
| Windows | Didukung oleh Go |
| macOS | Didukung oleh Go |
| Linux | Didukung oleh Go |
 
## Reference
 
- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go variables*. https://www.w3schools.com/go/go_variables.php
- W3Schools. (n.d.). *Go variable naming rules*. https://www.w3schools.com/go/go_variable_naming_rules.php
 
