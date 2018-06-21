Halaman ini menjelaskan workflow yang digunakan di repo akademik untuk menambahkan atau memperbaiki fitur dan berkas. Baca baik-baik sebelum mulai meng-edit ria ya!

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Daftar Isi**

- [Intro](#intro)
- [Bekerja Dengan GitKraken](#bekerja-dengan-gitkraken)
- [Bekerja Dengan GitHub Pages](#bekerja-dengan-github-pages)
- [Bekerja Dengan CLI](#bekerja-dengan-cli)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Intro

Repo akademik menggunakan workflow Git sederhana, dimana semua modifikasi fitur dan berkas dilakukan di branch masing-masing kemudian disatukan di branch develop sebelum dilakukan deployment (integrasi di situs yang live) oleh admin. Proses tersebut dapat dirangkum sebagai **Workflow I3C**:

1. _**Initiate**_, membuat branch fitur baru dari branch develop.
2. _**Iterate**_, bekerja dan melakukan commit di branch fitur tersebut.
3. _**Integrate**_, melakukan proses merging ke develop melalui Pull Request dan merampungkan fitur serta segala konflik yang mungkin muncul.
4. _**Cleanup**_, menghapus branch fitur di remote (dilakukan oleh admin) dan local (dilakukan oleh developer) setelah fitur diintegrasikan ke develop.

Setelah itu, silahkan buat branch baru bila ingin mengerjakan fitur/berkas baru.

Workflow ini memungkinkan semua orang mengerjakan fitur/berkasnya masing-masing tanpa saling menimpa pekerjaan orang lain (atau kode lama yang sudah jadi!) Jadi, silahkan bereksperimen dan membuat kesalahan, nggak akan merusak website-nya kok!

Di bawah ini akan dijelaskan langkah-langkah detail untuk bekerja dengan GitKraken, GitHub Desktop, dan CLI.

## Bekerja Dengan GitKraken

## Bekerja Dengan GitHub Desktop

## Bekerja Dengan CLI

## Standar Penamaan Branch

Untuk mempermudah penelusuran, gunakan standar penamaan berikut ketika membuat branch baru.

### Web Development

Gunakan nama berikut untuk semua branch yang digunakan untuk keperluan web development:

```
dev/nama-fitur
```

Contoh: `dev/search-bar`, `dev/homepage-redesign`.

### Pengarsipan

Gunakan nama berikut untuk semua branch yang digunakan untuk keperluan pengarsipan (pengetikan) berkas baru dan/atau solusinya:

```
arc/kode-matkul atau arc/konten
```

Contoh: `arc/tf-2101`, `arc/entri-beasiswa`.

> Silahkan gunakan lagi nama branch yang sama setelah branch yang lama dihapus (setelah Pull Request disetujui) apabila ingin menambahkan konten baru di mata kuliah yang sama.

### Revisi

Gunakan nama berikut untuk revisi singkat berkas-berkas yang ada:

```
fix/kode-matkul atau fix/konten
```

Contoh: `fix/tf-2101`, `fix/entri-beasiswa`.

> Silahkan gunakan lagi nama branch yang sama setelah branch yang lama dihapus (setelah Pull Request disetujui) apabila ingin melakukan revisi lagi.

## Referensi

Panduan ini diadaptasi dari [:octocat: Michael F. Lamb](https://gist.github.com/datagrok/d1650d85496cd509d42b8656d30410cf) dan [:globe_with_meridians: Vincent Driessen](https://nvie.com/posts/a-successful-git-branching-model/)