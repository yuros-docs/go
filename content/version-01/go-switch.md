---
date: 2026-12-28T09:00:00+07:00
title: "Go Switch"
group: "Go"
sorts: 10
terms: "programing"
owner: nadisa
description: "Cara memakai switch di Go"
---

## General

`switch` dipakai untuk memilih satu dari beberapa blok kode. Sebenarnya bisa juga pakai `if else`, tapi kalau pilihannya sudah banyak, `switch` lebih enak dibaca.

Cara kerjanya, nilai di `switch` dibandingkan dengan nilai di setiap `case`. Kalau ada yang sama, kode di dalam `case` itu dijalankan. Kalau tidak ada yang cocok, yang jalan adalah `default`. Bagian `default` ini boleh tidak ditulis.

Buat yang pernah pakai Java atau C, di Go kita tidak perlu menulis `break` di setiap `case`. Program otomatis keluar setelah satu `case` selesai. Satu `case` juga boleh berisi beberapa nilai sekaligus, tinggal dipisah dengan koma.

## Attribute

- `switch` nilai yang mau dicek
- `case` pilihan yang dicocokkan
- `default` dijalankan kalau tidak ada yang cocok

## Example

### code snipet 1

Contoh dari W3Schools yang saya pendekkan.

```go
package main

import "fmt"

func main() {
	day := 4
	switch day {
	case 3:
		fmt.Println("Wednesday")
	case 4:
		fmt.Println("Thursday")
	}
}
```

### code snipet 2

Memakai `default`.

```go
package main

import "fmt"

func main() {
	menu := 5
	switch menu {
	case 1:
		fmt.Println("Nasi goreng")
	case 2:
		fmt.Println("Mie ayam")
	default:
		fmt.Println("Menu tidak ada")
	}
}
```

### code snipet 3

Beberapa nilai dalam satu `case`.

```go
package main

import "fmt"

func main() {
	hari := "Minggu"
	switch hari {
	case "Sabtu", "Minggu":
		fmt.Println("Libur")
	default:
		fmt.Println("Masuk kuliah")
	}
}
```

### code snipet 4

Mencocokkan teks.

```go
package main

import "fmt"

func main() {
	lampu := "kuning"
	switch lampu {
	case "merah":
		fmt.Println("Berhenti")
	case "kuning":
		fmt.Println("Hati-hati")
	case "hijau":
		fmt.Println("Jalan")
	}
}
```

### code snipet 5

`switch` tanpa nilai, syaratnya ditulis di `case`.

```go
package main

import "fmt"

func main() {
	nilai := 78
	switch {
	case nilai >= 85:
		fmt.Println("Nilai A")
	case nilai >= 70:
		fmt.Println("Nilai B")
	default:
		fmt.Println("Nilai C")
	}
}
```

## Security and Privacy

Tidak ada pembahasan khusus di W3Schools.

## Technical Summary

`case` dicek dari atas ke bawah dan berhenti di yang pertama cocok. Kalau memang mau lanjut ke `case` berikutnya, Go menyediakan `fallthrough`, tapi ini jarang dipakai.

## Spesifications

- Tipe nilai di `case` harus sama dengan tipe di `switch`
- `default` cuma boleh ada satu
- Tidak perlu menulis `break`

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Java dan C | Bentuk `switch` klasiknya perlu `break` di setiap `case` |
| JavaScript | Juga perlu `break` |
| Python | Tidak punya `switch`, tapi ada `match` mulai versi 3.10 |

## Reference

- The Go Authors. (2026). *The Go programming language specification*. https://go.dev/ref/spec
- W3Schools. (n.d.). *Go switch*. https://www.w3schools.com/go/go_switch.php
- W3Schools. (n.d.). *Go multi-case switch*. https://www.w3schools.com/go/go_switch_multi.php
