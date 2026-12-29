---
date: 2026-12-28 09:00:00 +0700
title: Go Comments
group:
sorts: 1
terms: programming
owner: nadisa
description: Terjemahan materi Go Comments.
---
 
## General

### Pengertian Comments
Komentar adalah teks yang diabaikan saat program dijalankan. Komentar dapat digunakan untuk menjelaskan code dan membuat code lebih mudah dibaca. Komentar juga dapat digunakan untuk mencegah code dijalankan ketika sedang menguji code alternatif. Go mendukung komentar satu baris dan komentar banyak baris.
 
#### Komentar Satu Baris
 
Komentar satu baris dimulai dengan dua garis miring (`//`). Teks apa pun di antara `//` dan akhir baris akan diabaikan oleh compiler (tidak akan dijalankan).
 
Lihat code snipet 1.
 
Komentar satu baris juga dapat diletakkan di akhir baris code:
 
Lihat code snipet 2.
 
#### Komentar Banyak Baris
 
Komentar banyak baris dimulai dengan `/*` dan diakhiri dengan `*/`. Teks apa pun di antara keduanya akan diabaikan oleh compiler.
 
Lihat code snipet 3.
 
#### Komentar untuk Mencegah Code Dijalankan
 
Komentar juga dapat digunakan untuk mencegah code dijalankan. Code yang dikomentari dapat disimpan untuk referensi dan pemecahan masalah (troubleshooting) di kemudian hari.
 
Lihat code snipet 4.
 
## Attribute
 
| Attribute | Keterangan |
| --- | --- |
| `//` | Komentar satu baris |
| `/* */` | Komentar banyak baris |
 
## Example
 
### code snipet 1
 
```go
package main
import "fmt"

func main() {
  fmt.Println("Hello World!") // Ini juga komentar satu baris
}
```
 
### code snipet 2
 
```go
package main
import "fmt"
 
func main() {
	fmt.Println("Hello World!") // Ini juga komentar satu baris
}
```
 
### code snipet 3
 
```go
package main
 
import "fmt"
 
func main() {
	/* Ini adalah komentar
	yang terdiri dari
	beberapa baris */
	fmt.Println("Hello World!")
}
```
 
### code snipet 4
 
```go
package main
 
import "fmt"
 
func main() {
	// fmt.Println("Hello World!")
	fmt.Println("Saya sedang belajar Go!")
}
```
 
### code snipet 5
 
*Contoh tambahan, bukan dari halaman sumber.*
 
```go
package main
 
import "fmt"
 
func main() {
	// Menampilkan dua baris
	fmt.Println("Baris 1") // baris pertama
	/* fmt.Println("Tidak dijalankan") */
	fmt.Println("Baris 2")
}
```
 
## Security and Privacy
 
Materi ini tidak memiliki pembahasan khusus mengenai keamanan dan privasi.
 
## Technical Summary
 
Materi Go Comments membahas `//`, `/* */` pada bahasa Go.
 
## Spesifications
 
Materi ini tidak memiliki pembahasan khusus mengenai spesifikasi teknis.
 
## Compability
 
| Teknologi | Keterangan |
| --- | --- |
| Windows | Didukung oleh Go |
| macOS | Didukung oleh Go |
| Linux | Didukung oleh Go |
 
## Reference
 
- W3Schools. (n.d.). *Go comments*. https://www.w3schools.com/go/go_comments.php
 
