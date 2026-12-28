---
date: 2026-12-28T22:37:00+07:00
title: "Go Getting Started"
group: 3D
sorts: 3
terms: "programing"
owner: Rifky Zainul Muttaqin
description: "Panduan singkat mulai belajar Go dari instalasi, pengaturan VS Code, inisialisasi modul, sampai menjalankan program Go pertama."
---

## General

Untuk mulai ngoding pakai Go di komputer sendiri, kita cuma butuh dua hal: *text editor* (seperti VS Code) buat nulis kode, dan *compiler* buat menerjemahkan kode Go ke bahasa yang dimengerti komputer. Biar lebih praktis, biasanya kita langsung pakai IDE karena di situ kita sudah bisa mengedit sekaligus menjalankan dan mengecek error dalam satu tempat.

## Attribute

* `go version`: Perintah di terminal buat mengecek apakah Go sudah terinstal dan melihat versinya.
* **Ekstensi Go di VS Code**: Ekstensi resmi dari tim Go di Google supaya VS Code nyaman dipakai ngoding Go.
* `Go: Install/Update Tools`: Perintah di *command palette* VS Code (`Ctrl + Shift + p`) buat memasang alat bantu Go.
* `go mod init <nama-modul>`: Perintah untuk menyiapkan modul proyek Go baru.
* `go run <nama-file.go>`: Perintah untuk langsung menjalankan file Go.
* `go build <nama-file.go>`: Perintah untuk mengubah file Go menjadi file program (*executable*).

## Example

### Mengecek versi Go di terminal

```bash
go version
```

### Membuat modul proyek baru

```bash
go mod init proyekku.local/salam
```

### Menulis program Go pertama (`salam.go`)

```go
package main

import "fmt"

func main() {
  fmt.Println("Selamat datang di Go!")
}
```

### Menjalankan program lewat terminal

```bash
go run .\salam.go
```

Hasilnya di terminal:

```text
Selamat datang di Go!
```

### Mengubah program menjadi file *executable*

```bash
go build .\salam.go
```

## Security and Privacy

Pastikan kamu mengunduh *installer* Go dan VS Code langsung dari situs resminya (`golang.org/dl/` dan `code.visualstudio.com/`). Untuk ekstensi VS Code, pilih juga yang resmi dibuat oleh tim Go di Google supaya lingkungan kodingmu tetap aman.

## Technical Summary

Alur kerja dasar untuk mulai pakai Go di komputer cukup singkat: instal Go, pasang VS Code beserta ekstensi Go dan *tools*-nya, buat modul dengan `go mod init`, lalu tulis kode di file berekstensi `.go`. Setelah itu, kode bisa langsung dijalankan pakai `go run` atau dikompilasi jadi file *executable* pakai `go build`.

## Spesifications

Bahasa pemrograman Go dengan ekstensi file `.go`, menggunakan Visual Studio Code sebagai IDE dan terminal untuk menjalankan perintah `go`.

## Compability

Windows, macOS, Linux, serta mendukung berbagai editor seperti Visual Studio Code (direkomendasikan karena lebih simple), Vim, Eclipse, Notepad, maupun IDE berbasis web (walau fiturnya lebih terbatas).

## Reference

* W3Schools. GO, Getting Started. https://www.w3schools.com/go/go_getting_started.php