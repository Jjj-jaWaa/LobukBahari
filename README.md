# 🌊 LobukBahari — Sistem Informasi Promosi Wisata Bahari Desa Lobuk

[![Live Demo](https://img.shields.io/badge/Live%20Demo-lobukbahari.appwrite.network-0E5A8A?style=for-the-badge&logo=appwrite&logoColor=white)](https://lobukbahari.appwrite.network/)
[![Tech Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#️-arsitektur--teknologi)
[![Methodology](https://img.shields.io/badge/Methodology-Waterfall%20(SDD%20v1.0)-2E7D32?style=for-the-badge)](#️-arsitektur--teknologi)

**LobukBahari** adalah sistem informasi berbasis web untuk mempromosikan potensi wisata bahari **Pantai Matahari** di **Desa Lobuk, Kecamatan Bluto, Kabupaten Sumenep, Provinsi Jawa Timur**. Platform ini dirancang untuk memudahkan calon wisatawan mengenal daya tarik pesisir ujung timur Madura, meninjau citra peta satelit lokasi, menyusun jadwal kunjungan, hingga berinteraksi langsung dengan asisten tanya jawab wisata.

🌐 **Akses Website:** [https://lobukbahari.appwrite.network/](https://lobukbahari.appwrite.network/)

---

## ✨ Fitur Utama

- **🏝️ Profil & Identitas Wilayah Terpadu:** Menampilkan informasi administratif dan potensi pesisir Desa Lobuk (Bluto, Sumenep) beserta 4 daya tarik utama Pantai Matahari dan 8 pilihan aktivitas wisata.
- **🛡️ Transparansi Informasi Berbasis Status:** Setiap butir informasi diklasifikasikan secara eksplisit tanpa data dugaan menggunakan tiga indikator lencana:
  - `Terverifikasi` — Data valid dari sumber resmi.
  - `Gambaran umum` — Informasi deskriptif awal wilayah/destinasi.
  - `Menunggu mitra` — Data operasional yang menunggu konfirmasi resmi dari Pemerintah Desa Lobuk maupun pengelola Pantai Matahari.
- **🧭 Perencana Jadwal Kunjungan (*Itinerary Planner*):** Membantu pengunjung menyusun rencana perjalanan sesuai jendela waktu terbaik dan mengekspor tabel jadwal menjadi gambar siap bagikan (`fasilitas.html#perencana`).
- **🛰️ Peta Satelit & Panduan Akses:** Visualisasi citra satelit wilayah pesisir Desa Lobuk untuk mempermudah navigasi rute menuju lokasi (`lokasi.html`).
- **💬 Asisten Wisata Interaktif (Chatbot 24/7):** Layanan tanya jawab interaktif terintegrasi (`js/chatbot.js`) untuk membantu wisatawan mencari informasi destinasi, fasilitas, dan produk lokal secara instan.
- **🧺 Katalog Produk Lokal Masyarakat:** Etalase digital untuk mempromosikan produk olahan dan potensi ekonomi masyarakat pesisir Desa Lobuk (`produk.html`).

---

## 🛠️ Arsitektur & Teknologi

Proyek ini dikembangkan mengikuti **System Design Document (SDD) v1.0** dengan model pengembangan **Waterfall**, menggunakan pendekatan *zero-dependency* agar ringan, cepat dimuat, dan mudah dipelihara:

- **Frontend Markup:** HTML5 Semantik dengan dukungan aksesibilitas (`skip-to-content`, atribut `aria-label`, `aria-expanded`, dan struktur landmark).
- **Styling & Desain UI:** CSS3 Kustom (`css/style.css`) dengan palet warna bahari (`#0E5A8A` & `#FAF6EE`), ilustrasi vektor SVG, animasi *scroll-reveal*, indikator progres baca, dan tipografi **Plus Jakarta Sans**.
- **Data-Driven Rendering:** Pemisahan lapisan data dan tampilan menggunakan `js/data.js` yang diinjeksikan secara dinamis ke elemen HTML melalui atribut `data-teks` dan kontainer DOM.
- **Logika Interaktif & Chatbot:** Vanilla JavaScript modular (`js/main.js` & `js/chatbot.js`).
- **Deployment & Hosting:** [Appwrite Sites](https://lobukbahari.appwrite.network/).

---

## 📁 Struktur Direktori

```text
LobukBahari/
├── index.html          # Halaman Beranda (Hero, Profil Desa, Ringkasan Daya Tarik, Transparansi Data)
├── tentang.html        # Detail sejarah, profil, dan 4 daya tarik utama Pantai Matahari
├── galeri.html         # Dokumentasi visual pesisir dan suasana wisata Desa Lobuk
├── fasilitas.html      # Daftar fasilitas, 8 aktivitas wisata, & fitur Perencana Jadwal Kunjungan
├── lokasi.html         # Peta satelit wilayah Desa Lobuk dan panduan akses rute
├── produk.html         # Informasi produk lokal dan potensi UMKM masyarakat pesisir
├── kontak.html         # Informasi kontak pengelola wisata dan Pemerintah Desa Lobuk
├── css/
│   └── style.css       # Stylesheet utama, sistem grid, komponen lencana, dan desain responsif
├── js/
│   ├── data.js         # Sumber data terstruktur (profil desa, daya tarik, status kesiapan informasi)
│   ├── main.js         # Manipulasi DOM dinamis, navigasi responsif, progres scroll, & animasi
│   └── chatbot.js      # Logika antarmuka dan mesin tanya jawab Asisten Wisata
└── img/
    └── favicon.svg     # Ikon identitas vektor LobukBahari
