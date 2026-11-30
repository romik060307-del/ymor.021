# YMOR V3.7.4.1 — Build Fix

Perbaikan dibuat di atas source V3.7.4 tanpa mengganti fitur atau mengubah file lain.

## Dua perubahan kode

1. `OverlaySettings` diimpor dari `androidx.media3.common`, sesuai API `VideoCompositorSettings` pada Media3.
2. `YmorVideoEditor` ditandai `internal` karena parameter `PosterSong` juga merupakan tipe `internal`. Semua pemanggil berada di modul `androidApp`, sehingga akses internal tetap tersedia.

## Yang sengaja tidak diubah

- Poster Editor dan renderer poster.
- UI dan alur Video Editor selain dua deklarasi compile fix.
- sumber musik, pencarian, resolver, antrean, dan playback.
- Beranda, tab, pengaturan, Glass, serta fitur V3.7.4 lainnya.
- versi Gradle, Android Gradle Plugin, dan dependensi Media3.

Diff source hanya menunjukkan dua baris yang diganti pada `YmorVideoEditor.kt`.

## Status verifikasi

- Arsip source ZIP dibuat ulang dari proyek V3.7.4.
- ZIP dites dapat dibaca (integrity test).
- Workflow GitHub disalin dari source V3.7.4 tanpa perubahan.
- Build Gradle belum dapat dijalankan di lingkungan pembuat karena wrapper harus mengunduh Gradle 9.8.2 dari `services.gradle.org`, sedangkan DNS tidak tersedia. Jalankan workflow GitHub untuk verifikasi kompilasi penuh.
