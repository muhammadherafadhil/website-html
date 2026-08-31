# Program Hello World Terbaik dalam C++

Ini adalah implementasi program Hello World yang ditingkatkan menggunakan C++. Program ini menampilkan pesan "Hello World" dengan beberapa fitur tambahan seperti animasi loading sederhana, warna teks, dan informasi tentang versi C++ yang digunakan.

## Fitur

- Tampilan judul program yang rapi
- Animasi loading sederhana
- Pesan "Hello World" berwarna hijau (pada terminal yang mendukung ANSI color codes)
- Informasi versi C++ yang digunakan
- Menunggu input pengguna sebelum keluar

## Persyaratan

- Compiler C++ yang mendukung C++11 atau lebih tinggi
- CMake (opsional, untuk membangun proyek)

## Cara Kompilasi

### Menggunakan CMake

```bash
mkdir build
cd build
cmake ..
make
```

### Kompilasi Langsung

```bash
g++ -std=c++11 hello_world.cpp -o hello_world
```

## Cara Menjalankan

```bash
./hello_world
```

Pada Windows:

```cmd
hello_world.exe
```

## Struktur Kode

Program ini menggunakan beberapa fitur C++ modern:

- Header `<iostream>` untuk input/output
- Header `<string>` untuk manipulasi string
- Header `<thread>` dan `<chrono>` untuk fungsi delay/sleep
- Kode ANSI untuk pewarnaan teks
- Dokumentasi kode menggunakan format Doxygen