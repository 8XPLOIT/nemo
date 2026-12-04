<div align="center">

<!-- Banner & Title -->
<img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjBH5K6KBgyyLf2OJaVLVKDnkNExWRiD1pY2uppDf-ZoFKk0mYTTTUtIubZT4XSgKkzKjV2xCg12dKsCg-g737jFKd5fneVgzYcB_bIe0Idd34zqheuIt26JkPP-psUZy2VXvdvTDp1GY7FAXYk1e6o9sVkT5eXB2DXF3RzcrDn4384HcWjJYpKlMw2YFw/s1600/Image_36pfn736pfn736pf.jpg" alt="Kapten Nemo Workspace" width="600" height="415" style="border-radius: 15px; border: 4px solid #dc2626; box-shadow: 0 0 20px rgba(220, 38, 38, 0.4); object-fit: cover; object-position: center;" />

# KAPTEN NEMO PERSONAL HUB

### Tech Bridger & Light Bringer — Digital Creator & IT Support

[![Website](https://img.shields.io/badge/nemospiritgeek.my.id-Live_Site-red?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nemospiritgeek.my.id/)
[![RSS Feed](https://img.shields.io/badge/RSS-Feed-orange?style=for-the-badge&logo=rss&logoColor=white)](https://nemospiritgeek.my.id/rss.xml)
[![QRIS](https://img.shields.io/badge/QRIS-Payment-dc2626?style=for-the-badge)](https://nemospiritgeek.my.id/qr.html)
[![Design](https://img.shields.io/badge/design-Dark_UI_%26_Glassmorphism-09090b?style=for-the-badge)]()
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)]()

**L. Moh. Banu Pebrianto** · @nemospiritgeek · Kapten Nemo · Lombok, Indonesia

*Bridging technology and consciousness — crafting innovative, ethical, and impactful digital solutions.*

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

**Kapten Nemo Personal Hub** adalah situs portofolio dan pusat tautan personal yang dibangun dengan pendekatan *clean dark UI*, garis pembatas *hairline*, dan aksen merah minimalis (`#dc2626`). Situs ini berfungsi sebagai:

- Kartu nama digital dan profil profesional (*Tech Bridger & Light Bringer*)
- Pusat akses cepat ke CV, Bio Link, pembayaran QRIS, dan repositori GitHub
- Etalase keahlian teknis, layanan, serta portofolio proyek lintas disiplin
- *Short-link redirect hub* (`link/`) dengan tampilan *frosted glass* yang konsisten

Situs ini menggunakan **Dark Mode** (`#09090b`) sebagai tampilan bawaan dan mendukung **Light Mode** (`#fafafa`) melalui tombol pengalih tema dengan penyimpanan preferensi di `localStorage`.

**Live Site:** [nemospiritgeek.my.id](https://nemospiritgeek.my.id/)

---

## Tentang Kreator

<table>
<tr>
<td width="50%">

**L. Moh. Banu Pebrianto**  
*(Kapten Nemo | @nemospiritgeek)*

**Digital Creator & IT Support**

Lulusan **B.Sc. Computer Science** dari STMIK Lombok Praya dengan pengalaman lebih dari **10 tahun** di bidang IT Security, Graphic Design, Digital Research, Networking, Hardware-Software, dan Machine Learning. Juga aktif mendalami Spiritual Consultation, Divination, Ancient Reading, dan Metaphysics — memadukan disiplin teknologi dan kesadaran untuk membangun solusi digital yang etis dan berdampak.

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

- **Surface & Hairline Architecture** — Kartu berpermukaan gelap (`#111114` / `#16161a`) dengan pembatas tipis (`1px solid`) dan efek sorot merah saat di-hover
- **Frosted Glass Header & Redirect Cards** — Navigasi atas melayang (`backdrop-filter: blur(14px)`) serta kartu *glassmorphism* pada halaman redirect dan QRIS
- **Dual Theme (Dark & Light)** — Berbasis CSS Custom Properties dengan transisi halus `0.25s` dan persistensi `localStorage`
- **System Font Stack** — Memanfaatkan font bawaan sistem (`-apple-system`, `SF Pro Display`, `Inter`, `Segoe UI`, `Roboto`) serta `tabular-nums` untuk angka statistik dan persentase

### Interaktivitas & Navigasi

- **Animated Skill Bars** — Batang tingkat keahlian terisi otomatis menggunakan `IntersectionObserver` (`threshold: 0.15`) saat bagian *Skills* terlihat
- **Active Nav Tracking** — Tautan navigasi aktif ditandai dengan garis bawah merah mengikuti posisi gulir halaman
- **Responsive Mobile Menu** — Menu drawer vertikal pada perangkat seluler yang otomatis menutup setelah tautan dipilih
- **Scroll-to-Top Button** — Tombol kembali ke atas muncul otomatis setelah menggulir melewati `360px`
- **Custom Scrollbar** — Bilah gulir ramping `6px` dengan aksen merah selaras tema

### SEO, Sindikasi & Verifikasi

- **Open Graph & Twitter Card** — Metadata lengkap (`og:title`, `og:description`, `og:image`, `summary_large_image`) untuk pratinjau media sosial
- **RSS 2.0 Feed** — Terhubung langsung melalui `<link rel="alternate" type="application/rss+xml">` ke `rss.xml`
- **Domain Verification** — Dukungan verifikasi domain Pinterest (`p:domain_verify` dan `pinterest-d587f.html`)

---

## Struktur Halaman

Halaman utama (`index.html`) tersusun atas navigasi tetap, **6 section**, dan footer:

```
header (#navbar — sticky frosted glass + theme toggle + View CV + mobile menu)
│
├── Hero (#hero)
│   ├── Identitas (@nemospiritgeek · Kapten Nemo · Lombok, Indonesia)
│   ├── Nama lengkap & tagline "Digital Creator & IT Support"
│   ├── Deskripsi singkat "Bridging technology and consciousness..."
│   ├── Tombol CTA: View CV, Bio Link, dan QRIS (qr.html)
│   └── Kartu foto profil + indikator status "Available for Collaboration"
│
├── About (#about)
│   ├── Foto workspace dalam surface card
│   ├── Narasi latar belakang & pendidikan
│   ├── Grid informasi (Location, Website, Education, Experience)
│   ├── 6 focus pills (Adobe Photoshop, Software Maintenance, AI Machine Learning,
│   │   Hardware Technician, Digital Marketing, Professional Researcher)
│   └── 4 kartu statistik (∞ Autodidactic, 10+ Years Experience, 7+ Focus Areas, ∞ Curiosity & Improve)
│
├── Expertise / Services (#services)
│   ├── 2 kartu fokus utama (01 Core Infrastructure: IT Security & Networking,
│   │   02 Intelligent Systems: AI & Machine Learning)
│   └── 4 kartu layanan (03 Graphic Design, 04 Tech Researching,
│       05 Digital Marketing, 06 Multi Maintenance)
│
├── Skills (#skills)
│   ├── 8 animated skill bars (2 kolom)
│   │   Adobe Photoshop 92% · Digital Research 89% · IT Security & Networking 88%
│   │   Hardware & Software 87% · AI & Machine Learning 85% · Digital Marketing 82%
│   │   Photography & Grading 75% · Software Engineer 70%
│   └── 9 skill tags (HTML5, CSS3, Python, Linux, AI Prompting,
│       Content Strategy, Metaphysics, Divination, Spirituality & Consultation)
│
├── Portfolio (#portfolio)
│   ├── 1 Featured Project Card (lebar penuh):
│   │   01 • Landing Page — Personal Page (8xploit.github.io/kia)
│   └── 3 Project Cards (grid 3 kolom):
│       ├── 02 • Destiny Matrix — Tech & Consciousness
│       ├── 03 • MTgenX — Security & Infrastructure
│       └── 04 • CyberNET Template — High-tech Customization
│
├── Contact (#contact)
│   ├── Ajakan kolaborasi + tombol View CV & Bio Link
│   └── 3 kartu kontak langsung (Email, LinkedIn, GitHub)
│
└── Footer
    ├── Daftar Clients & Partners (Kia Maheswari, Mataram IT Eternal, Averantz Avengers)
    └── Copyright & tautan cepat (RSS Feed, QRIS Payment)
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
| **CSS3** | Styling | CSS Custom Properties (theming), `backdrop-filter`, keyframes |
| **Tailwind CSS** | Framework CSS | Utility classes via CDN dengan strategi `darkMode: 'class'` |
| **Vanilla JavaScript** | Interaktivitas | Pengalih tema `localStorage`, `IntersectionObserver`, scroll spy |
| **Vite (`^5.4.0`)** | Build Tool | Dev server dan bundler produksi + plugin kustom `copyStatic` |
| **Google Blogger CDN** | Hosting Gambar | Foto profil, foto workspace, dan thumbnail portofolio |
| **Inline SVG** | Ikonografi | Ikon antarmuka dan favicon data-URI tanpa dependensi eksternal |

---

## Struktur Proyek

```
nemo-main/
│
├── index.html              # Halaman utama portofolio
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
│   ├── cbwar.html          # → GitHub CyberNET
│   ├── gumtuts.html        # → Lynk.id Gumroad Blueprint
│   ├── gumws1.html         # → Gumroad Toddler Worksheets (50+ hal)
│   ├── gumws2.html         # → Gumroad Toddler Worksheets (100+ hal)
│   ├── join.html           # → Bolt collaboration link
│   ├── mdest.html          # → Matrix Destiny web app
│   ├── mtgen.html          # → MTgenX MikroTik generator
│   └── mtmonx.html         # → Lynk.id MTmonX
│
└── dist/                   # Hasil build produksi (vite build)
    ├── index.html          # Bundle HTML produksi
    ├── CNAME               # Salinan otomatis CNAME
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
| 1 | **Personal Page** | Landing Page — Tech & Human Resource Digital Hub | [8xploit.github.io/kia](https://8xploit.github.io/kia/) |
| 2 | **Destiny Matrix** | Tech & Consciousness — Machine Learning & Metaphysics | [8xploit.github.io/MatrixDestiny](https://8xploit.github.io/MatrixDestiny/) |
| 3 | **MTgenX** | Security & Infrastructure — MikroTik Generator (RouterOS v6, 100% client-side) | [8xploit.github.io/MTgenX](https://8xploit.github.io/MTgenX/) |
| 4 | **CyberNET Template** | High-tech Customization — Networking & Professional Interface | [github.com/8XPLOIT/CyberNET](https://github.com/8XPLOIT/CyberNET) |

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

MIT License — Copyright &copy; 2026 Kapten Nemo · Powered by 8XPLOIT

---

<div align="center">

*Dibuat dengan komputer dan kopi oleh Kapten Nemo.*

**Bridging Technology & Consciousness**

</div>
