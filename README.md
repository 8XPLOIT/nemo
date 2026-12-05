<div align="center">

<!-- Banner & Title -->
<img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjBH5K6KBgyyLf2OJaVLVKDnkNExWRiD1pY2uppDf-ZoFKk0mYTTTUtIubZT4XSgKkzKjV2xCg12dKsCg-g737jFKd5fneVgzYcB_bIe0Idd34zqheuIt26JkPP-psUZy2VXvdvTDp1GY7FAXYk1e6o9sVkT5eXB2DXF3RzcrDn4384HcWjJYpKlMw2YFw/s1600/Image_36pfn736pfn736pf.jpg" alt="Kapten Nemo Workspace" width="600" height="415" style="border-radius: 15px; border: 4px solid #dc2626; box-shadow: 0 0 20px rgba(220, 38, 38, 0.4); object-fit: cover; object-position: center;" />

# KAPTEN NEMO PERSONAL HUB

### Tech Bridger & Light Bringer: Digital Creator & IT Support

[![Website](https://img.shields.io/badge/nemospiritgeek.my.id-Live_Site-red?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nemospiritgeek.my.id/)
[![RSS Feed](https://img.shields.io/badge/RSS-Feed-orange?style=for-the-badge&logo=rss&logoColor=white)](https://nemospiritgeek.my.id/rss.xml)
[![QRIS](https://img.shields.io/badge/QRIS-Payment-dc2626?style=for-the-badge)](https://nemospiritgeek.my.id/qr.html)
[![Design](https://img.shields.io/badge/design-Dark_UI_%26_Glassmorphism-09090b?style=for-the-badge)]()
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)]()

**L. Moh. Banu Pebrianto** &middot; @nemospiritgeek &middot; Kapten Nemo &middot; Lombok, Indonesia

*Bridging technology and consciousness: crafting innovative, ethical, and impactful digital solutions from Lombok, Indonesia.*

</div>

---

## Daftar Isi

- [Tentang Proyek](#tentang-proyek)
- [Tentang Kreator](#tentang-kreator)
- [Fitur Utama](#fitur-utama)
- [Struktur Halaman](#struktur-halaman)
- [Halaman QRIS & RSS Feed](#halaman-qris--rss-feed)
- [Link Redirect Pages](#link-redirect-pages)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Proyek](#struktur-proyek)
- [Pengembangan Lokal](#pengembangan-lokal)
- [Build & Deploy](#build--deploy)
- [Portofolio Proyek](#portofolio-proyek)
- [Kontak & Kolaborasi](#kontak--kolaborasi)
- [Lisensi](#lisensi)

---

## Tentang Proyek

**Kapten Nemo Personal Hub** adalah situs portofolio dan pusat tautan personal berbasis *dark glassmorphism UI*, garis pembatas *hairline*, dan aksen merah (`#dc2626`). Situs ini berfungsi sebagai:

- Kartu nama digital dan profil profesional (*Tech Bridger & Light Bringer*)
- Pusat akses cepat ke CV, Bio Link, pembayaran QRIS, dan repositori GitHub
- Etalase keahlian teknis, layanan, serta portofolio proyek lintas disiplin
- *Short-link redirect hub* (`link/`) dengan tampilan *frosted glass* yang konsisten

Situs ini menggunakan **Dark Mode** (`#09090b`) sebagai tampilan bawaan dan mendukung **Light Mode** (`#f2f3f7`) melalui tombol pengalih tema dengan penyimpanan preferensi di `localStorage`.

**Live Site:** [nemospiritgeek.my.id](https://nemospiritgeek.my.id/)

---

## Tentang Kreator

<table>
<tr>
<td width="50%">

**L. Moh. Banu Pebrianto**  
*(Kapten Nemo | @nemospiritgeek)*

**Digital Creator & IT Support**

Lulusan **B.Sc. Computer Science** dari STMIK Lombok Praya dengan pengalaman lebih dari **10 tahun** di bidang IT Security, Graphic Design, Digital Research, Networking, Hardware-Software, dan Machine Learning. Juga aktif mendalami Spiritual Consultation, Divination, Ancient Reading, dan Metaphysics untuk membangun solusi digital yang etis dan berdampak.

</td>
<td width="50%" align="center">

| Info | Detail |
|------|--------|
| Lokasi | Lombok, Indonesia |
| Website | nemospiritgeek.my.id |
| Pendidikan | B.Sc. Computer Science |
| Pengalaman | 10+ Tahun |
| Fokus Area | 7+ Disiplin |
| Status | Available for Collaboration |

</td>
</tr>
</table>

### Area Keahlian

| # | Disiplin | Deskripsi |
|---|----------|-----------|
| 1 | IT Security & Networking | Pengamanan infrastruktur digital, manajemen jaringan, dan integritas sistem |
| 2 | AI & Machine Learning | Eksplorasi AI, *prompt engineering*, dan penerapan wawasan berbasis data |
| 3 | Graphic Design | Desain visual dengan Adobe Photoshop & AI untuk konten digital dan aset merek |
| 4 | Tech Researching | Riset mendalam seputar teknologi, sejarah, antarmuka web, AI, dan gaya hidup digital |
| 5 | Digital Marketing | Strategi konten lintas kanal sosial dan pengelolaan visibilitas digital |
| 6 | Multi Maintenance | Diagnostik, pembaruan, optimasi, dan pemeliharaan perangkat keras maupun lunak |

---

## Fitur Utama

### Desain & Sistem Tema

- **Centered Editorial Hero**: Komposisi hero terpusat menampilkan potret lingkaran berukuran besar (`200px-248px`) dengan framing wajah tajam dan efek *crimson pulse halo* (`.hero-avatar-pulse` & `.hero-avatar-pulse-ring`) di belakang bingkai foto, lencana status *Available for Collaboration*, tipografi nama dua warna (`L. MOH. BANU` + `PEBRIANTO`), identitas `@nemospiritgeek · Kapten Nemo`, peran profesional, deskripsi ringkas, dua tombol pil sejajar (`VIEW CV` dan `BIO LINK`), serta indikator gulir chevron ke bagian *About*.
- **Animated Ambient Glow & Frosted Glass Diffusion**: Tiga lapis *ambient red glow* (`ambient-orb-top`, `ambient-orb-center`, `ambient-orb-bottom`) bergerak halus menggunakan animasi GPU (`translate3d` & `scale`) di balik lapisan difusi kaca buram transparan (`.ambient-glass-veil`, `backdrop-filter: blur(36px)`), lengkap dengan dukungan `prefers-reduced-motion: reduce`.
- **Desktop Cyber Solid Cursor**: Kursor kustom khusus perangkat desktop (`@media (hover: hover) and (pointer: fine)`) bergaya *cyber solid minimal* beraksen merah (`#dc2626`) dan putih (`#ffffff`) dengan kontur gelap (`#09090b`), serta state reticle presisi saat mengarah ke tombol dan tautan.
- **Glass Surface & Hairline Architecture**: Kartu berlapis kaca buram (`.glass-card`, `.glass-tile`) dengan pembatas tipis (`1px solid`) dan efek sorot merah saat di-hover.
- **Dual Theme (Dark & Light)**: Berbasis CSS Custom Properties (`#09090b` untuk Dark Mode dan `#f2f3f7` untuk Light Mode) dengan persistensi `localStorage`.
- **System Font Stack**: Memanfaatkan font bawaan sistem (`-apple-system`, `SF Pro Display`, `Inter`, `Segoe UI`, `Roboto`) serta `tabular-nums` untuk angka statistik dan persentase.

### Interaktivitas & Transisi Gulir Premium

- **Premium Eased Anchor Scrolling & Section Arrival**: Klik pada tautan navigasi desktop, menu mobile, chevron hero, maupun tombol kembali ke atas menggunakan interpolasi kubik (`easeInOutCubic` via `requestAnimationFrame`) dengan kalkulasi offset navbar tetap serta efek transisi kedatangan section (`.is-nav-arrived`).
- **Staggered Section & Card Scroll-Reveal**: Elemen pada setiap section (`#hero`, `#about`, `#services`, `#skills`, `#portfolio`, `#contact`, `footer`) muncul bertahap secara halus menggunakan `IntersectionObserver` dan kurva `cubic-bezier(0.22, 1, 0.36, 1)`, lengkap dengan dukungan penuh `prefers-reduced-motion: reduce`.
- **Top Scroll Progress Bar**: Indikator progres gulir tipis `2px` (`#scrollProgress`) di tepi atas layar yang bergerak halus mengikuti posisi baca halaman.
- **Clean Mobile & Desktop Navigation with Pulsing Bolt Emblem**: Navigasi atas melayang (`.nav-pill-shell`) menampilkan ikon petir merah beranimasi *pulse* (`.brand-bolt-icon`) di samping nama **Kapten Nemo**, serta tautan bersih (`About`, `Expertise`, `Skills`, `Work`, `Contact`) tanpa awalan nomor urut pada menu desktop maupun drawer ponsel (`#mobileMenu`).
- **Animated Skill Bars**: Batang tingkat keahlian terisi otomatis menggunakan `IntersectionObserver` (`threshold: 0.15`) saat bagian *Skills* terlihat.
- **Active Nav Tracking**: Tautan navigasi aktif pada desktop dan mobile ditandai otomatis mengikuti posisi gulir halaman.

### SEO, Sindikasi & Verifikasi

- **Open Graph & Twitter Card**: Metadata lengkap (`og:title`, `og:description`, `og:image`, `summary_large_image`) untuk pratinjau media sosial.
- **RSS 2.0 Feed**: Terhubung langsung melalui `<link rel="alternate" type="application/rss+xml">` ke `rss.xml`.
- **Domain Verification**: Dukungan verifikasi domain Pinterest (`p:domain_verify` dan `pinterest-d587f.html`).

---

## Struktur Halaman

Halaman utama (`index.html`) tersusun atas bilah progres gulir, navigasi tetap, **6 section**, dan footer:

```
header (#navbar: sticky frosted glass + theme toggle + View CV + mobile menu tanpa nomor)
│
├── Hero (#hero)
│   ├── Potret lingkaran besar (200px-248px) dengan efek pulse halo merah di latar belakang
│   ├── Pil status "Available for Collaboration" dengan titik hijau aktif
│   ├── Judul utama "L. MOH. BANU PEBRIANTO" (putih & aksen merah)
│   ├── Handle "@nemospiritgeek · Kapten Nemo" & peran "Digital Creator & IT Support"
│   ├── Ringkasan "Bridging technology and consciousness: crafting innovative, ethical, and impactful digital solutions from Lombok, Indonesia."
│   ├── Dua tombol pil utama sejajar: VIEW CV & BIO LINK
│   └── Ikon chevron gulir halus menuju #about
│
├── About (#about)
│   ├── Kolom kiri: Judul "Bridging Tech & Consciousness", ringkasan filosofi kerja, dan 4 kartu statistik
│   │   (10+ Years Experience, 7+ Focus Areas, ∞ Autodidactic, ∞ Curiosity & Improve)
│   └── Kolom kanan: Profil lengkap L. Moh. Banu Pebrianto & grid metadata
│       (Location, Website, Education, Experience)
│
├── Expertise / Services (#services)
│   ├── 2 kartu fokus utama (01 / CORE INFRASTRUCTURE: IT Security & Networking,
│   │   02 / INTELLIGENT SYSTEMS: AI & Machine Learning)
│   └── 4 kartu layanan (03 Graphic Design, 04 Tech Researching,
│       05 Digital Marketing, 06 Multi Maintenance)
│
├── Skills (#skills)
│   ├── 8 animated skill bars (2 kolom):
│   │   Adobe Photoshop 92% · Digital Research 89% · IT Security & Networking 88%
│   │   Hardware & Software 87% · AI & Machine Learning 85% · Digital Marketing 82%
│   │   Photography & Grading 75% · Software Engineer 70%
│   └── 9 skill tags (HTML5, CSS3, Python, Linux, AI Prompting,
│       Content Strategy, Metaphysics, Divination, Spirituality & Consultation)
│
├── Portfolio (#portfolio)
│   ├── 1 Featured Project Card (lebar penuh):
│   │   01 • Landing Page: Personal Page (8xploit.github.io/kia)
│   └── 3 Project Cards (grid 3 kolom):
│       ├── 02 • Destiny Matrix: Tech & Consciousness
│       ├── 03 • MTgenX: Security & Infrastructure
│       └── 04 • CyberNET Template: High-tech Customization
│
├── Contact (#contact)
│   ├── Ajakan kolaborasi "Let's Work Together" + tombol View CV & Bio Link
│   └── 3 kartu kontak langsung (Email, LinkedIn, GitHub)
│
└── Footer
    ├── Daftar Clients & Partners (Kia Maheswari, Mataram IT Eternal, Averantz Avengers)
    └── Copyright & tautan cepat (RSS Feed, Support Us / QRIS Payment)
```

---

## Halaman QRIS & RSS Feed

### Halaman Pembayaran QRIS (`qr.html`)

Halaman mandiri untuk transaksi cepat melalui QRIS dengan desain *Dark Glassmorphism* (`#09090b` + dua *ambient red glow*):

- Menampilkan kartu kaca buram berisi gambar kode QRIS (`qris.jpg`) dengan sudut membulat
- Tombol unduh langsung **`Download QRIS (109 KB)`** (`download="QRIS.jpg"`)
- Dilengkapi favicon SVG QRIS kustom serta metadata Open Graph (`og:title`, `og:description`, `og:image`) agar pratinjau gambar muncul rapi saat tautan dibagikan

### RSS 2.0 Feed (`rss.xml`)

File sindikasi XML di `https://nemospiritgeek.my.id/rss.xml` yang memuat daftar portofolio proyek, ringkasan layanan, profil kreator, status kolaborasi, serta indeks halaman redirect produk dan repositori.

---

## Link Redirect Pages

Direktori `link/` berisi **8 halaman redirect** berdesain *Dark Glassmorphism* dengan *spinner* animasi, penghitung pengalihan otomatis (`meta http-equiv="refresh"`), dan tombol manual **"LANJUTKAN"**:

| File | Jeda | Tujuan Redirect | Keterangan |
|------|------|-----------------|------------|
| `link/cbwar.html` | 5 dtk | [github.com/8XPLOIT/CyberNET](https://github.com/8XPLOIT/CyberNET) | Repositori CyberNET Template |
| `link/gumtuts.html` | 2 dtk | [lynk.id/nemospiritgeek/n34p9ewq01pj](https://lynk.id/nemospiritgeek/n34p9ewq01pj) | *The $1,000 First-Sale Blueprint* (Panduan Gumroad) |
| `link/gumws1.html` | 2 dtk | [nemospiritgeek.gumroad.com/l/worksheetfortoddlers](https://nemospiritgeek.gumroad.com/l/worksheetfortoddlers) | *50+ Page Toddler First English Activity Worksheets* |
| `link/gumws2.html` | 2 dtk | [nemospiritgeek.gumroad.com/l/worksheetfortoddlersnew](https://nemospiritgeek.gumroad.com/l/worksheetfortoddlersnew) | *Advanced 100+ Page Toddler First English Activity Worksheets* |
| `link/join.html` | 5 dtk | [bolt.cello.so/2dExBq7nNdm](https://bolt.cello.so/2dExBq7nNdm) | Tautan undangan kolaborasi Bolt |
| `link/mdest.html` | 5 dtk | [8xploit.github.io/MatrixDestiny](https://8xploit.github.io/MatrixDestiny/) | Aplikasi web Matrix Destiny |
| `link/mtgen.html` | 5 dtk | [8xploit.github.io/MTgenX](https://8xploit.github.io/MTgenX/) | MikroTik Generator External (MTgenX) |
| `link/mtmonx.html` | 3 dtk | [lynk.id/nemospiritgeek/o2ey6n7nmd40](https://lynk.id/nemospiritgeek/o2ey6n7nmd40) | Produk digital MTmonX |

---

## Teknologi yang Digunakan

| Teknologi | Peran | Detail |
|-----------|-------|--------|
| **HTML5** | Struktur | Semantic markup, Open Graph, Twitter Card, dan tautan RSS |
| **CSS3** | Styling | CSS Custom Properties (theming), `backdrop-filter`, keyframes, dan custom SVG desktop cursor |
| **Tailwind CSS** | Framework CSS | Utility classes via CDN dengan strategi `darkMode: 'class'` |
| **Vanilla JavaScript** | Interaktivitas | Eased anchor scrolling, `IntersectionObserver` scroll-reveal, scroll progress, dan pengalih tema `localStorage` |
| **Vite (`^5.4.0`)** | Build Tool | Dev server dan bundler produksi + plugin kustom `copyStatic` |
| **Google Blogger CDN** | Hosting Gambar | Foto profil dan thumbnail portofolio |
| **Inline & Data-URI SVG** | Ikonografi & Kursor | Ikon antarmuka, kursor cyber desktop, dan favicon tanpa dependensi eksternal |

---

## Struktur Proyek

```
nemo-main/
│
├── index.html              # Halaman utama portofolio (versi pengembangan)
├── README.md               # Dokumentasi proyek tervalidasi
├── qr.html                 # Halaman pembayaran QRIS + tombol unduh
├── qris.jpg                # Gambar kode QRIS
├── rss.xml                 # Sindikasi RSS 2.0 Feed
├── pinterest-d587f.html    # File verifikasi domain Pinterest
├── CNAME                   # Konfigurasi custom domain (nemospiritgeek.my.id)
├── vite.config.js          # Konfigurasi Vite & plugin penyalin aset statis
├── package.json            # Konfigurasi NPM & skrip build
├── .gitignore              # Aturan pengecualian Git
│
├── link/                   # Direktori halaman redirect (glassmorphism)
│   ├── cbwar.html          # -> GitHub CyberNET
│   ├── gumtuts.html        # -> Lynk.id Gumroad Blueprint
│   ├── gumws1.html         # -> Gumroad Toddler Worksheets (50+ hal)
│   ├── gumws2.html         # -> Gumroad Toddler Worksheets (100+ hal)
│   ├── join.html           # -> Bolt collaboration link
│   ├── mdest.html          # -> Matrix Destiny web app
│   ├── mtgen.html          # -> MTgenX MikroTik generator
│   └── mtmonx.html         # -> Lynk.id MTmonX
│
└── dist/                   # Hasil build produksi siap deploy
    ├── index.html          # Bundle HTML produksi
    ├── CNAME               # Salinan otomatis CNAME
    ├── qr.html             # Salinan halaman pembayaran QRIS
    ├── rss.xml             # Salinan otomatis rss.xml
    └── link/               # Salinan otomatis halaman redirect
```

---

## Pengembangan Lokal

```bash
# Install dependencies
npm install

# Jalankan server pengembangan lokal
npm run dev

# Build versi produksi ke folder dist/
npm run build

# Pratinjau hasil build produksi
npm run preview
```

---

## Build & Deploy

- **Build command:** `npm run build`
- **Custom plugin (`copyStatic`):** Di dalam `vite.config.js`, hook `closeBundle()` otomatis menyalin `rss.xml`, `CNAME`, dan isi folder `link/` ke direktori `dist/`. *(Catatan: pastikan `qr.html`, `qris.jpg`, dan `pinterest-d587f.html` juga ikut disalin atau di-host di root direktori deployment apabila deploy menggunakan folder `dist/` saja).*
- **Custom domain:** `nemospiritgeek.my.id` (dikonfigurasi melalui `CNAME`)
- **Platform deploy:** GitHub Pages atau layanan static hosting lainnya

---

## Portofolio Proyek

| # | Proyek | Kategori | Link |
|---|--------|----------|------|
| 1 | **Personal Page** | Landing Page: Tech & Human Resource Digital Hub | [8xploit.github.io/kia](https://8xploit.github.io/kia/) |
| 2 | **Destiny Matrix** | Tech & Consciousness: Machine Learning & Metaphysics | [8xploit.github.io/MatrixDestiny](https://8xploit.github.io/MatrixDestiny/) |
| 3 | **MTgenX** | Security & Infrastructure: MikroTik Generator (RouterOS v6, 100% client-side) | [8xploit.github.io/MTgenX](https://8xploit.github.io/MTgenX/) |
| 4 | **CyberNET Template** | High-tech Customization: Networking & Professional Interface | [github.com/8XPLOIT/CyberNET](https://github.com/8XPLOIT/CyberNET) |

**Semua repositori:** [github.com/8XPLOIT?tab=repositories](https://github.com/8XPLOIT?tab=repositories)

### Klien & Mitra

- [Kia Maheswari](https://8xploit.github.io/kia/)
- [Mataram IT Eternal](http://www.toko-online-mataram.blogspot.com)
- [Averantz Avengers](https://averantz.blogspot.com/)

---

## Kontak & Kolaborasi

| Platform | Link |
|----------|------|
| Website | [nemospiritgeek.my.id](https://nemospiritgeek.my.id/) |
| Email | [nemospiritgeek@proton.me](mailto:nemospiritgeek@proton.me) |
| LinkedIn | [linkedin.com/in/nemospiritgeek](https://www.linkedin.com/in/nemospiritgeek) |
| GitHub | [github.com/8XPLOIT](https://github.com/8XPLOIT/) |
| Bio Link | [nemospiritgeek.taplink.id](https://nemospiritgeek.taplink.id/) |
| CV | [mataram.my.canva.site/procv-kapten-nemo](https://mataram.my.canva.site/procv-kapten-nemo) |
| QRIS | [nemospiritgeek.my.id/qr.html](https://nemospiritgeek.my.id/qr.html) |

---

## Lisensi

MIT License &middot; Copyright &copy; 2026 Kapten Nemo &middot; Powered by 8XPLOIT

---

<div align="center">

*Dibuat dengan komputer dan kopi oleh Kapten Nemo.*

**Bridging Technology & Consciousness**

</div>
