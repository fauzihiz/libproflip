# 📖 LibroFlip: Mobile-First Horizontal Authoring Platform

**LibroFlip** adalah platform menulis minimalis yang dirancang khusus untuk pengalaman menulis layaknya di buku fisik. Berbeda dengan aplikasi catatan pada umumnya yang berbasis *vertical scrolling*, LibroFlip mengusung konsep **"Page-per-Screen"** dengan navigasi horizontal (swipe), memberikan kontrol penuh kepada penulis atas tata letak konten di setiap halaman.

> **Problem Statement:** Penulis sering merasa kehilangan konteks "halaman buku" saat menulis di aplikasi mobile yang berbasis scroll panjang. LibroFlip hadir untuk memberikan sensasi menulis di buku saku digital.

## ✨ Unique Features
- **Swipe-to-Write UI:** Pengalaman menulis dari kiri ke kanan menggunakan navigasi gesture (mobile-first).
- **Absolute Page Control:** Penulis menentukan sendiri konten apa yang muncul di halaman tertentu, memberikan kontrol penuh pada *pacing* cerita.
- **Auto-Save on Transition:** Progres tulisan tersimpan secara otomatis setiap kali penulis berpindah halaman.
- **Instant Flipbook Preview:** Mengubah draft tulisan menjadi format flipbook interaktif yang siap dibagikan.
- **Multi-Device Sync:** Menulis di HP, review di laptop, atau sebaliknya melalui sinkronisasi cloud.

## 🚀 Tech Stack
* **Frontend:** [Next.js 14 (App Router)](https://nextjs.org/) - Untuk performa dan SEO yang optimal.
* **Navigation/Slider:** [Swiper.js](https://swiperjs.com/) - Engine utama untuk transisi halaman horizontal yang smooth.
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) - Untuk interface yang responsif dan minimalis.
* **Backend & Auth:** [Supabase](https://supabase.com/) - Database PostgreSQL untuk menyimpan konten per halaman & sistem autentikasi.
* **Editor:** Custom Borderless Editor (React) - Fokus pada tipografi dan pengalaman menulis tanpa gangguan.

## 🛠 Database Schema (High Level)
Aplikasi ini menggunakan struktur data berbasis halaman untuk mendukung navigasi horizontal:
- `books`: Menyimpan metadata buku (judul, cover, status).
- `pages`: Menyimpan konten teks, nomor urut halaman, dan relasi ke `book_id`.

---

## 📅 Development Roadmap

### Phase 1: Core Horizontal Engine
- [ ] Setup Next.js & Tailwind CSS dengan konfigurasi Mobile Viewport.
- [ ] Implementasi **Swiper.js** sebagai core navigation (Horizontal Slider).
- [ ] Integrasi **Supabase Auth** (Login khusus penulis).

### Phase 2: The Authoring Experience
- [ ] Membuat `PageCanvas`: Editor teks satu halaman yang menyesuaikan tinggi layar HP.
- [ ] Logic **Sync-on-Swipe**: Menyimpan data halaman ke Supabase setiap kali terjadi event *slideChange*.
- [ ] Fitur tambah/hapus halaman secara dinamis di tengah-tengah buku.

### Phase 3: Reader & Aesthetic
- [ ] Implementasi "Read Mode": Tampilan flipbook interaktif untuk hasil akhir.
- [ ] Custom Typography: Pilihan font Serif (Lora/Merriweather) untuk kenyamanan membaca.
- [ ] Progress Indicator: Bar navigasi untuk melihat posisi halaman dalam buku.

### Phase 4: Export & Distribution
- [ ] Fitur **Public Share Link**: Link khusus untuk membagikan buku ke orang lain.
- [ ] Fitur **Export to PDF**: Mengonversi setiap slide menjadi satu halaman PDF yang presisi.
- [ ] PWA (Progressive Web App) support agar bisa di-install di HP istri.

---

## 👨‍💻 Author
**Fauzi Hizbullah**
* **Goal:** Building meaningful products for writers and improving full-stack development skills.
* LinkedIn: [link-kamu]
* Portfolio: [link-portfolio-kamu]