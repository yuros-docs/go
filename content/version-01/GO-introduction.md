---
date: 2026-12-28T22:32:00+07:00
title: "Go Introduction"
group: 3D
sorts: 2
terms: "programing"
owner: Rifky Zainul Muttaqin
description: "Pengenalan singkat bahasa pemrograman Go, kegunaan, alasan menggunakannya, serta perbandingannya dengan Python dan C++."
---

## General

Go adalah bahasa pemrograman *open source* dan lintas platform (*cross-platform*) yang dibuat di Google pada tahun 2007 oleh Robert Griesemer, Rob Pike, dan Ken Thompson. Go termasuk bahasa terkompilasi (*compiled*) yang cepat, bertipe statis (*statically typed*), dan dikenal simpel serta efisien dengan sintaks yang mirip C++.

Go biasanya digunakan untuk:
- Pengembangan web (*server-side*)
- Mengembangkan program berbasis jaringan
- Mengembangkan aplikasi *enterprise* lintas platform
- Pengembangan berbasis *cloud-native*

Alasan banyak orang memilih Go:
- Menyenangkan dan mudah dipelajari
- Waktu jalan (*run time*) dan waktu kompilasi yang cepat
- Mendukung konkurensi (*concurrency*)
- Memiliki manajemen memori
- Bisa berjalan di berbagai platform (Windows, Mac, Linux, Raspberry Pi, dll.)

## Attribute

- **Cross-platform**: Bisa dijalankan di berbagai sistem operasi tanpa banyak penyesuaian.
- **Statically typed**: Tipe data setiap variabel sudah diketahui sejak waktu kompilasi.
- **Compiled**: Kode diterjemahkan dulu menjadi file *executable* sehingga jalannya cepat.
- **Concurrency**: Bisa menjalankan beberapa tugas secara bersamaan tanpa memengaruhi hasil akhir melalui *goroutines* dan *channel*.
- **Garbage collection**: Manajemen memori sudah diatur secara otomatis oleh Go.

## Example

Tidak ada contoh kode pada halaman **Go Introduction** di W3Schools karena materi pada bagian ini berfokus pada pengenalan konsep dan perbandingan bahasa.

## Security and Privacy

Karena Go bertipe statis (*statically typed*) dan punya *automatic garbage collection*, banyak bug umum terkait tipe data dan kebocoran memori bisa dicegah sejak awal saat kode dikompilasi. Untuk tahap pengenalan ini, tidak ada data sensitif yang diproses.

## Technical Summary

Go adalah bahasa terkompilasi (*compiled*) dengan waktu kompilasi dan waktu jalan (*run time*) yang cepat. Berbeda dengan Python atau C++, Go tidak menggunakan konsep *class*, *object*, maupun pewarisan (*inheritance*), melainkan mengandalkan fungsi sederhana dan dukungan konkurensi bawaan lewat *goroutines* dan *channel*.

## Spesifications

Bahasa pemrograman Go, *open source*, *statically typed*, *compiled*, dan dilengkapi *automatic garbage collection*.

## Compability

| Aspek | Go | Python | C++ |
| :--- | :--- | :--- | :--- |
| **Tipe data** | Statis (*statically typed*) | Dinamis (*dynamically typed*) | Statis (*statically typed*) |
| **Eksekusi** | *Compiled* (cepat) | *Interpreted* (lebih lambat) | *Compiled* (cepat) |
| **Waktu kompilasi** | Cepat | *Interpreted* | Lambat |
| **Konkurensi** | *Goroutines* dan *channel* | Tidak ada bawaan | *Threads* |
| **Garbage Collection** | Otomatis | Otomatis | Manual |
| **Class & Inheritance** | Tidak mendukung | Mendukung | Mendukung |

Mendukung sistem operasi: Windows, macOS, Linux, dan Raspberry Pi.

## Reference

- W3Schools. GO, Introduction. https://www.w3schools.com/go/go_introduction.php