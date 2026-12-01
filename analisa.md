# ANALISA PROYEK — Harmoni Budaya Kaili 2026

> **Dokumen acuan untuk semua AI agent & developer.** Baca file ini SEBELUM mengubah/menambah fitur, dan **update bagian "Changelog" + bagian terkait setelah setiap perubahan**.
> Live: https://budayakaili.indevs.in/ · Deploy: GitHub → Vercel (auto-deploy tiap push ke branch utama).

---

## 1. Ringkasan
Landing page satu halaman (single page, bilingual ID/EN) untuk event budaya **Harmoni Budaya Kaili 2026** (21–22 Nov 2026, Matantimali, Sulawesi Tengah, tiket gratis, 06:00–23:00 WITA, Hari Pohon Sedunia). Penyelenggara: **Yayasan Bulava Nusantara Permai**. Dibuat oleh DevUp Studio.

- **Status event:** Acara telah selesai dilaksanakan dan **bukan agenda tahunan** (belum pasti ada lagi tahun depan). Copywriting tidak boleh menjanjikan edisi tahun berikutnya; fokus pasca-event diarahkan ke arsip/dokumentasi kegiatan dan pengenalan Yayasan.

Fungsi utama: informasi event, pendaftaran pengunjung & penampil, ajuan kemitraan/sponsor, kontak & sosial media.

## 2. Tech Stack & Arsitektur
| Aspek | Detail |
|---|---|
| Tipe | **Static site** murni (HTML + CSS + JS vanilla). Tanpa build step, tanpa package.json, tanpa framework |
| CSS | **Tailwind via CDN** (`cdn.tailwindcss.com`, config inline di `<head>`) + `assets/css/style.css` |
| Icon | **Lucide** via unpkg CDN (`<i data-lucide="nama">` + `lucide.createIcons()`). **Catatan:** ikon brand (YouTube, Instagram, Facebook) sudah dihapus di `lucide@latest` → gunakan `<svg>` inline |
| Font | Google Fonts: *Playfair Display* (heading), *Plus Jakarta Sans* (body) |
| Hosting | Vercel (static), domain `budayakaili.indevs.in` |
| Backend | **Tidak ada server sendiri.** Layanan pihak ketiga: **Web3Forms** (form → email) & **WhatsApp wa.me** (kemitraan) |
| Database | Tidak ada |

### Struktur file
```
budayakaili/
├─ index.html              (~2052 baris, semua section + modal)
├─ analisa.md              (dokumen ini)
└─ assets/
   ├─ css/style.css        (~395 baris, style custom)
   ├─ js/main.js           (~1520 baris, semua logika + kamus terjemahan)
   └─ images/              banner1-5, PIT_5945, DSC08156, logo-harmoni, logo-yayasan, kebudayaan, yayasan-banner
      └─ galeri/           khusus foto dokumentasi (album1-1.jpg s/d album6-5.jpg, 6 album × 5 foto)
```

## 3. Struktur Halaman (urutan di index.html)
1. **Leaf particles** `#leaf-particles` (dekorasi fixed, z-0)
2. **Navbar** `#navbar` (fixed, transparan → putih blur saat scroll >80px). Menu: Beranda, Tentang, Dokumentasi, Yayasan, Pendaftaran, Kemitraan; tombol search `#search-btn`, tombol tata tertib `openRulesModal()`, toggle bahasa ID/EN (desktop `.lang-btn`, mobile `.lang-btn-mobile`), menu mobile `#mobile-menu`
3. **`#beranda`** Hero slider 5 slide (`.hero-slide[data-slide]`, dots `.slider-dot[data-dot]`, auto 5 detik, swipe touch). Hanya slide 1 punya CTA (`#dokumentasi` & `#tentang`)
4. **`#tentang`** Tentang event: zigzag teks+gambar, badge sub-etnik, 4 kartu info (tanggal, lokasi, waktu, tiket), 3 highlight (Pertunjukan Seni, Aksi Lingkungan, Pameran & Kuliner)
5. **`#dokumentasi`** Dokumentasi & Recap: 1 featured facade YouTube Highlight (`w_fZfWyJN4k`) + 2 facade YouTube Live Streaming (Hari 1: `QItoAK2d3fs`, Hari 2: `acCMOSTiqSM?start=3760`) + 6 kartu album foto dengan slide lightbox `#gallery-modal` (data album dikelola di `GALLERY_ALBUMS` pada `main.js`)
6. **`#yayasan`** Profil yayasan, statistik counter (`.counter[data-target]`), 3 nilai
7. **`#pendaftaran`** Tab form `.form-tab[data-tab]` → panel `#form-pengunjung` / `#form-penampil` (saat ini digantikan `#registration-closed-card` karena `EVENT_CONFIG.registrationOpen = false`)
8. **`#kemitraan`** (section gelap) 3 tier (Platinum, Gold, Donatur) + form `#formKemitraan`
9. **`#sosmed`** Instagram `@bulavanusantarapermai`, Facebook `harmonibudayakaili`, hashtag
10. **`<footer>`** navigasi, kontak, copyright, kredit DevUp Studio
11. Overlay/modal: `#back-to-top`, `#success-modal` (`#modal-content`, `#modal-message`), `#search-overlay` (`#search-input`, `#search-results`), `#rules-modal` (auto-popup dikontrol `EVENT_CONFIG.autoShowRulesModal = false`), `#gallery-modal` (lightbox foto)

## 4. Desain UI/UX (WAJIB KONSISTEN)

### 4.1 Palet warna (Tailwind config di `index.html`)
| Token | Hex | Pemakaian |
|---|---|---|
| `leaf` | `#52B788` | aksen utama, gradient awal, hover |
| `moss` | `#2D6A4F` | teks aksen, gradient akhir |
| `forest-50…950` | skala hijau Tailwind | background lembut (50/100), section gelap (900/950) |
| `earth-*`, `bark` | cokelat/emas | tersedia, jarang dipakai |
| Aktif bahasa | `#E31E24` (merah) | HANYA tombol bahasa aktif |
- Gradient khas: `bg-gradient-to-r from-leaf to-moss` (tombol/ikon), `from-forest-950 to-forest-900` (section gelap)
- Teks body `text-gray-600`, heading `text-gray-900`; warna slide hero berbeda per tema (hijau, amber, ungu) hanya untuk badge/judul hero
- Tema: **hijau alam + budaya**, terang & bersih; satu-satunya section gelap = Kemitraan + Footer

### 4.2 Tipografi
- Heading: `font-heading` (Playfair Display), bold. Judul section `text-3xl md:text-5xl`; hero `text-4xl md:text-6xl lg:text-7xl`
- Body: `font-body` (Plus Jakarta Sans); label/tombol `font-semibold`/`font-bold`

### 4.3 Pola komponen (tiru persis saat menambah section)
- **Section wrapper**: `class="relative py-24 lg:py-32 bg-white overflow-hidden"` + `id` unik; dekorasi blur circle (`bg-forest-50 rounded-full blur-3xl opacity-60`)
- **Container**: `relative max-w-7xl mx-auto px-6 lg:px-8`
- **Header section** (center, `scroll-animate`): pill badge (`inline-flex … bg-forest-50 border border-forest-100 rounded-full text-moss text-sm font-semibold` + ikon Lucide) → `<h2>` heading dengan kata aksen `<span class="text-leaf">` → garis `w-24 h-1.5 bg-gradient-to-r from-leaf to-moss rounded-full mx-auto`
- **Kartu**: `rounded-2xl/3xl`, `border border-forest-100`, background gradient lembut forest-50, hover `hover:-translate-y-1/2 hover:shadow-xl transition-all duration-300/500`
- **Ikon kotak**: `w-11–20 h-… bg-gradient-to-br from-leaf to-moss rounded-xl shadow-md` berisi ikon putih
- **Tombol CTA**: `rounded-full`/`rounded-xl`, `bg-gradient-to-r from-leaf to-moss text-white font-bold shadow-lg hover:scale-105`
- **Input form** (class `form-input`): focus `translateY(-2px)` + shadow hijau; wajib diberi tanda `<span class="text-red-500">*</span>`
- **Animasi scroll**: tambahkan class `scroll-animate` + `data-animation="fade-up|slide-left|slide-right"` (IntersectionObserver di main.js). Delay lewat `style="animation-delay:.2s"`
- **Responsif**: mobile-first Tailwind (`sm/md/lg`); grid umumnya `grid md:grid-cols-3` / `lg:grid-cols-2`; navbar menu desktop muncul di `lg`
- Hormati `prefers-reduced-motion` (leaf particles dimatikan)

### 4.4 UX behaviour
- Smooth scroll anchor dengan offset 80px (navbar)
- Active nav link ditandai saat scroll (`!text-moss !bg-leaf/10`)
- Back-to-top muncul >500px
- Modal rules otomatis tampil saat load; `Esc` menutup search & semua modal
- Performa: `content-visibility:auto` pada `#yayasan,#pendaftaran,#kemitraan,#sosmed,footer`; gambar hero 1 `fetchpriority=high`, lainnya `loading=lazy`; scroll handler tunggal berbasis rAF

## 5. Sistem Bilingual (ID/EN) — ATURAN KRITIS
Dua mekanisme di `main.js`:
1. **`data-lang-id` / `data-lang-en`** (teks polos, dipakai di nav/menu): `el.textContent` diganti.
2. **`data-t="kunci"`** → `translations[lang][kunci]` dipasang via `innerHTML` (boleh berisi HTML/span). Atribut `data-t-attr="placeholder"` untuk placeholder input.

Objek `translations = { id: {...}, en: {...} }` (baris ~608–990). Bahasa tersimpan di `localStorage['hbk_lang']`, default `id`. Fungsi `setLanguage(lang)`.

**Aturan:** setiap teks baru yang tampil ke user HARUS:
- diberi `data-t="kunci_baru"`, teks default bahasa Indonesia ditulis di HTML,
- kuncinya ditambahkan di **kedua** `translations.id` dan `translations.en`,
- penamaan kunci: `section_elemen` (mis. `mitra_title`, `ph_nama`, `opt_jenis_musik`, `btn_kirim_x`).
- Pesan dinamis JS (alert/modal) memakai ternary `currentLang === 'en' ? … : …`.
- Jika menambah section, tambahkan juga entri ke `searchIndex` (baris ~500: `href, icon, title_id, title_en, keywords`).
- Catatan: teks di slide hero juga lewat `data-t`; nilai statis seperti "Matantimali, Sulawesi Tengah" & "06:00 - 23:00 WITA" belum diterjemahkan (tidak perlu).

## 6. Logika Frontend (main.js, `DOMContentLoaded`)
1. Hero slider (auto, dots, prev/next, swipe) 2. Navbar scrolled (digabung di handler rAF) 3. Menu mobile (ganti ikon menu/x) 4. Scroll animation 5. Counter animasi (`data-target`, format `id-ID` + `+`) 6. Tab form 7. Submit form 8. Back-to-top 9. Leaf particles (maks 6) 10. Smooth scroll anchor 11. Handler scroll gabungan.
Fungsi global: `openWhatsApp(type)`, `showModal(msg)`, `closeModal()`, `openRulesModal()`, `closeRulesModal()`, `openSearch()`, `closeSearch()`, `renderSearchResults(q)`, `setLanguage(lang)`.

## 7. "Backend" & Integrasi
### 7.1 Form Pengunjung & Penampil → Web3Forms
- **Sakelar status pendaftaran:** dikontrol oleh `EVENT_CONFIG.registrationOpen` (`true` / `false`) di bagian paling atas `assets/js/main.js`. Saat `false`, `#registration-closed-card` ditampilkan, `#registration-tabs` dan `#registration-forms` disembunyikan, seluruh field form di-disable, dan handler submit `.web3form` memblokir pengiriman.
- Form berkelas `web3form` (`#formPengunjung`, `#formPenampil`); `form_type` hidden = `pengunjung` | `penampil`.
- JS `fetch POST https://api.web3forms.com/submit` dengan `FormData` + `access_key` + `accept: application/json`. Sukses (status 200) → `showModal()` + `form.reset()`; gagal → `alert`.
- Tombol submit diganti spinner + `disabled`, dipulihkan di `.finally` lalu `setLanguage(currentLang)`.
- **Field pengunjung:** `nama, email, whatsapp, kota, jumlah_peserta (select), pesan`.
- **Field penampil:** `nama, email, whatsapp, jenis_pertunjukan (select), jumlah_anggota, durasi, deskripsi, kebutuhan_teknis` (+ kemungkinan kota; cek HTML).
- Menambah field baru → cukup tambahkan `<input name="...">` di form (Web3Forms otomatis meneruskan semua field), plus label/placeholder `data-t` bilingual.
- **Catatan keamanan:** access key Web3Forms (`675df8a6-…`) tertanam di JS client — memang normal untuk Web3Forms (public key, dibatasi domain dari dashboard). Tidak ada honeypot/captcha/rate-limit → pertimbangkan `botcheck` hidden field Web3Forms bila ada spam.

### 7.2 Kemitraan → WhatsApp
- `#formKemitraan` tidak dikirim ke server; JS menyusun pesan dan `window.open('https://wa.me/6282156929275?text=…')`. Field: `nama_mitra, wa_mitra, jenis_mitra, pesan_mitra`. Tombol kartu tier memanggil `openWhatsApp('sponsor_platinum'|'sponsor_gold'|'donatur')`.
- Nomor WA panitia: **`6282156929275`** (didefinisikan di 2 tempat di main.js — ubah keduanya).
- Pesan validasi kemitraan masih hardcode bahasa Indonesia (belum bilingual).

## 8. SEO / Meta
- `<html lang="id">`, title, description, keywords, author, `robots` (`index, follow`), `canonical` (`https://budayakaili.indevs.in/`), favicon (`logo-yayasan.png`), Open Graph, Twitter Card, serta JSON-LD (`Organization`, `Event`, 3 `VideoObject`).
- Tersedia `robots.txt` & `sitemap.xml` di root menuju `https://budayakaili.indevs.in/`.
- ℹ️ **SENGAJA (keputusan owner):** `og:url`, `og:image`, `twitter:image` memakai `https://budayakaili.vercel.app/` meskipun domain live `https://budayakaili.indevs.in/`. **JANGAN diubah** kecuali owner meminta.

## 9. Deployment
- Push ke GitHub → Vercel auto-deploy. Tidak ada build; Vercel melayani file statis dari root. Konfigurasi security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) ada di `vercel.json`.
- **Aturan Replace File Existing:** Setiap perubahan/penambahan fitur HARUS langsung memodifikasi (replace) file yang sudah ada di repo/GitHub (`index.html`, `assets/css/style.css`, `assets/js/main.js`, dll.) tanpa membuat proyek baru, folder duplikat, atau struktur build terpisah, agar siap langsung push & replace di GitHub.
- Setelah perubahan: pastikan path aset relatif (`assets/...`), tanpa dependensi build. Cache bust manual (mis. `style.css?v=2`) bila perlu.
- Workflow agent: edit lokal → uji (buka `index.html` / server statis) → commit & push **hanya jika user meminta**.

## 10. Temuan & Potensi Perbaikan (belum dikerjakan)
1. (Dihapus) Domain meta OG `vercel.app` adalah disengaja, bukan bug.
2. Tanggal event (21–22 Nov 2026) — pastikan konten sesuai status terkini (event bisa sudah lewat; pertimbangkan mode "terima kasih/recap").
3. Tailwind CDN & `lucide@latest` tidak dipin → risiko perubahan/performa; pertimbangkan versi tetap atau build Tailwind.
4. (Selesai) Seluruh foto besar (3–7,6 MB) di `assets/images/` dan `assets/images/galeri/` telah dikompresi ke Full HD `1920px` (~270–460 KB); konversi WebP opsional bila diperlukan nanti.
5. Ada duplikat `tentang-1.jpg` & `tentang-1.png`; sub-etnik "Rai" duplikat di teks; judul menu mobile "Tentang Event" vs desktop "Tentang".
6. Statistik/klaim (counter, "500+ peserta tahun lalu", batas 500 peserta) hardcode — verifikasi sebelum diubah.
7. Validasi kemitraan & beberapa alert belum bilingual; `alert()` bisa diganti toast/modal yang konsisten.
8. Aksesibilitas: tombol ikon (search, rules, menu mobile) belum punya `aria-label`; `title` hanya Indonesia.
9. Tidak ada honeypot/anti-spam pada Web3Forms.

## 11. Aturan Kerja untuk AI Agent
1. **Baca analisa.md dulu**, lalu lihat bagian kode terkait sebelum mengedit.
2. Pertahankan stack: HTML + Tailwind CDN + JS vanilla. **Jangan** menambah framework/build tool kecuali diminta.
3. Ikuti pola UI di §4 (warna `leaf`/`moss`/`forest`, font, kartu, animasi `scroll-animate`).
4. Semua teks baru **bilingual** (§5) dan tambahkan ke `searchIndex` jika berupa section baru; tambah link di navbar desktop, mobile menu, dan footer bila perlu.
5. Section baru: `id` unik, tambahkan ke daftar `content-visibility` di style.css bila di bawah fold, serta cek highlight nav aktif (memakai `section[id]` otomatis).
6. Edit minimal & terarah pada file existing (replace langsung file yang ada di GitHub); jangan merombak atau membuat duplikat file/proyek terpisah. Uji tampilan mobile & desktop.
7. Jangan hardcode rahasia baru di client. Integrasi backend baru → gunakan Vercel Serverless Functions (`/api/*`) + environment variables Vercel.
8. Setelah perubahan, **update Changelog** di bawah (dan bagian dokumen yang berubah).

## 12. Changelog
| Tanggal | Perubahan | Oleh |
|---|---|---|
| 2026-11-26 | Pembuatan analisa.md (analisa awal seluruh proyek) | AI agent |
| 2026-11-27 | Tambah aturan kerja: modifikasi langsung me-replace file existing di GitHub | AI agent |
| 2026-11-27 | Tambah mekanisme nonaktifkan Formulir Pendaftaran (`EVENT_CONFIG.registrationOpen = false`) + card status penutupan bilingual | AI agent |
| 2026-11-27 | Ganti tanda em-dash (`—` / `\u2014`) menjadi `-` pada tampilan teks di `index.html` dan `main.js` | AI agent |
| 2026-11-27 | Catat status event: sudah selesai & bukan agenda tahunan | AI agent |
| 2026-11-27 | Matikan auto-popup Rules (`EVENT_CONFIG.autoShowRulesModal = false`), ubah CTA Hero/Mobile ke `#dokumentasi`, tambah section `#dokumentasi` (2 YouTube Live + 6 galeri foto + lightbox `#gallery-modal`) | AI agent |
| 2026-11-27 | Ganti ikon `data-lucide="youtube"` dengan inline SVG YouTube di `#dokumentasi` (karena ikon brand tidak tersedia di `lucide@latest`) | AI agent |
| 2026-11-27 | Ubah embed YouTube menjadi pola click-to-play facade (`playYouTubeEmbed`) dengan `referrerpolicy="strict-origin-when-cross-origin"` & fallback `file://` untuk mencegah YouTube Error 153 | AI agent |
| 2026-11-27 | Upgrade galeri `#dokumentasi` menjadi album slide foto per kegiatan (`GALLERY_ALBUMS` di `main.js`, tombol Prev/Next, thumbnail strip, keyboard arrow & touch swipe) | AI agent |
| 2026-11-27 | Audit & perbaikan menyeluruh: fix DOM XSS di `renderSearchResults`, `h1` hero + CSS, hapus duplikat `"Rai"`, `rel="noopener noreferrer"`, honeypot `botcheck`, `aria-label`, tambah `vercel.json` (security headers), `robots.txt`, `sitemap.xml`, `canonical`, dan JSON-LD (`Event`, `Organization`, `VideoObject`) | AI agent |
| 2026-12-02 | Pisahkan seluruh foto galeri `#dokumentasi` ke `assets/images/galeri/` (`album1-1.jpg` s/d `album6-5.jpg`, 6 album × 5 foto) + caption bilingual ID/EN di `GALLERY_ALBUMS`, serta perbaiki case path `banner5.jpg` pada Hero Slide 5 | AI agent |
| 2026-12-02 | Optimasi & kompresi otomatis seluruh 15 foto resolusi besar di `assets/images/` dan `assets/images/galeri/` dari total 82,66 MB menjadi 5,94 MB (Full HD `1920px`, ~270–461 KB per foto, hemat ~93%) tanpa mengubah nama file | AI agent |
| 2026-12-02 | Tambah Featured Video Highlight YouTube (`w_fZfWyJN4k` - *Official Highlight Harmoni Budaya Kaili 2026*) di bagian atas `#dokumentasi` (click-to-play facade, terjemahan ID/EN, `searchIndex`, dan JSON-LD `VideoObject`) | AI agent |
