[English](Home) · [简体中文](Home-zh-CN) · [繁體中文](Home-zh-TW) · [Español](Home-es) · [العربية](Home-ar) · [Français](Home-fr) · [Português (Brasil)](Home-pt-BR) · [Deutsch](Home-de) · [हिन्दी](Home-hi) · [日本語](Home-ja) · [한국어](Home-ko) · [Русский](Home-ru) · **Bahasa Indonesia** · [Türkçe](Home-tr) · [Italiano](Home-it) · [Tiếng Việt](Home-vi)

<!-- Translated from wiki/Home.md (git blob 4724ddd12e6c213e92a003c3fc882558d8e2edfc). See wiki/TRANSLATION_GUIDE.md. -->
# Wiki docxi: membuat dokumen Word (.docx) dengan Ruby

docxi adalah gem Ruby yang membuat file Microsoft Word `.docx` dari kode. Anda mendapatkan paragraf, teks berformat, tabel, gambar, header dan footer, nomor halaman, hyperlink, serta daftar isi sederhana. docxi tidak memerlukan Microsoft Word, LibreOffice, atau templat, dan berjalan di Ruby biasa maupun di aplikasi Ruby on Rails.

[README](https://github.com/hammad417/docxi#readme) adalah pengantar singkatnya. Wiki ini membahas setiap opsi, menyediakan resep yang siap disalin, menjelaskan cara kerja docxi di dalamnya, dan membantu ketika ada yang tidak beres.

Rilis saat ini: **0.1.1**, untuk Ruby 2.5 atau yang lebih baru. Lihat [Catatan perubahan](Changelog-id).

## <a id="start-here"></a>Mulai di sini

**Baru mengenal docxi**

- [Memulai](Getting-Started-id): pasang gem dan buat dokumen pertama Anda
- [Instalasi](Installation-id): persyaratan, Bundler, dan peningkatan dari 0.0.x
- [Contoh penggunaan](Usage-Examples-id): laporan, faktur, surat, dan tabel dari data, siap disalin

**Membuat dokumen**

- [Fitur](Features-id): setiap elemen beserta opsi yang diterimanya
- [Konfigurasi](Configuration-id): margin, pengaturan halaman, dan satuan
- [Referensi API](API-Reference-id): ringkasan kelas dan metode
- [Praktik terbaik](Best-Practices-id): kebiasaan yang menghindarkan kejutan umum

**Saat ada masalah**

- [Pemecahan masalah](Troubleshooting-id): pesan galat dan dokumen yang tampil tidak semestinya
- [Tanya jawab](FAQ-id): jawaban singkat untuk pertanyaan umum
- [Keamanan](Security-id): melaporkan masalah dan menangani input yang tidak tepercaya

**Lebih dalam**

- [Arsitektur](Architecture-id): bagaimana panggilan Ruby menjadi paket `.docx`
- [Integrasi](Integrations-id): controller Rails, aplikasi Rack, dan job latar belakang
- [Deployment](Deployment-id): menjalankan docxi di produksi, dan cara rilis diterbitkan
- [Berkontribusi](Contributing-id) dan [Penyiapan pengembangan](Development-Setup-id)
- [Peta jalan](Roadmap-id), [Catatan perubahan](Changelog-id), dan [Kredit](Credits-id)

## <a id="what-docxi-does-and-what-it-doesnt"></a>Apa yang dilakukan docxi, dan apa yang tidak

docxi membuat dokumen baru. docxi tidak bisa membuka atau mengedit `.docx` yang sudah ada, mengisi templat Word, atau menjalankan mail merge. Tidak ada daftar bernomor, gaya judul, atau daftar isi otomatis, dan halaman selalu berukuran US Letter dengan orientasi potret. Masalah yang diketahui dan direncanakan untuk 0.2.0 tercantum di [Peta jalan](Roadmap-id).

## <a id="credits"></a>Kredit

docxi dikelola oleh [Hammad Maqbool](https://github.com/hammad417) di [Phaedra Solutions](https://www.phaedrasolutions.com/). Proyek ini dimulai pada 2016 dari [docxer](https://github.com/gtimti/docxer) karya Timur Gabdrakipov. Lihat [Kredit](Credits-id) untuk detailnya.

## <a id="languages"></a>Bahasa

Versi bahasa Inggris adalah versi acuan wiki ini. Tautan ke terjemahan ada di bilah samping dan di bagian atas setiap halaman.

---

[README](https://github.com/hammad417/docxi#readme) · [RubyGems](https://rubygems.org/gems/docxi) · [Laporkan masalah](https://github.com/hammad417/docxi/issues)
