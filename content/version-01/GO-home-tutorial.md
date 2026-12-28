---
date: 2026-12-28T20:33:00+07:00
title: "Go Tutorial"
group: "Go"
sorts: 1
terms: "programing"
owner: Rifky Zainul Muttaqin
description: "Pengantar dasar bahasa pemrograman Go mulai dari struktur program sampai menampilkan teks ke layar."
---

## General
Go adalah bahasa pemrograman yang populer dan enak dipelajari untuk membuat berbagai program komputer. Di tahap awal ini, kita cukup fokus mengenal struktur dasar sebuah file Go dan cara menampilkan tulisan ke layar pakai editor bawaan seperti "Try it Yourself" di browser.

## Attribute
- `package main`: Menandakan file ini adalah program utama yang bisa dijalankan.
- `import "fmt"`: Memanggil paket bawaan Go supaya kita bisa menampilkan teks.
- `func main()`: Tempat utama program mulai berjalan.
- `fmt.Println()`: Perintah untuk mencetak teks atau angka ke layar lalu pindah baris.

## Example

### Menampilkan sapaan sederhana
```go
package main

import "fmt"

func main() {
  fmt.Println("Halo, semuanya!")
}
```

### Menampilkan lebih dari satu baris
```go
package main

import "fmt"

func main() {
  fmt.Println("Halo, Go!")
  fmt.Println("Lagi belajar dasar Go nih.")
}
```

### Menampilkan teks dari variabel
```go
package main

import "fmt"

func main() {
  pesan := "Selamat belajar bahasa Go!"
  fmt.Println(pesan)
}
```

### Menampilkan angka dan hitung-hitungan
```go
package main

import "fmt"

func main() {
  fmt.Println(2026)
  fmt.Println(10 + 5)
}
```

### Contoh error kalau lupa import `fmt`
```go
package main

func main() {
  fmt.Println("Halo, Go!")
}
```

## Security and Privacy

Karena contoh di tahap awal ini cuma dijalankan di browser lewat editor bawaan dan hanya mencetak teks biasa, program tidak menyentuh file di komputer atau meminta data pribadi. Kalau nanti sudah mulai mencoba di komputer sendiri, pastikan saja kode yang dijalankan berasal dari sumber yang jelas.

## Technical Summary

Setiap program Go yang ingin dijalankan harus punya `package main` dan fungsi `func main()`. Untuk urusan menampilkan hasil ke layar, kita tinggal impor paket `fmt` lalu panggil `fmt.Println()`. Kalau paket `fmt` lupa diimpor, program bakal langsung error saat dijalankan.

## Spesifications

Bahasa pemrograman Go dengan pustaka standar bawaan `fmt`.

## Compability

Windows, Linux, macOS, dan bisa langsung dicoba lewat editor berbasis browser (Try it Yourself) maupun VS Code.

## Reference

- W3Schools. (n.d.). *Go Tutorial*. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/go/index.php