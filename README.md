# WebPOS Modern

Aplikasi Kasir Modern dengan UI/UX Glassmorphism Design, Fully Responsive untuk HP, dan Minimal Bug.

## 🌐 Live Demo
https://5fjkosbk4b26g.ok.kimi.link

## ✨ Fitur

- **Glassmorphism Design** - Efek blur transparan yang elegan
- **Responsive & Mobile-Friendly** - Bisa digunakan di HP maupun desktop
- **Dark Mode Support** - Bisa switch light/dark theme
- **Firebase Integration** - Authentication, Realtime Database, Storage

### Halaman yang Tersedia
1. **Login/Register** - Autentikasi pengguna
2. **Dashboard** - Statistik real-time dengan grafik
3. **Kasir** - Product grid + cart dengan payment modal
4. **Produk** - Manajemen produk dengan image upload
5. **Kategori** - Pengelolaan kategori dengan color picker
6. **Riwayat** - Daftar transaksi dengan filter tanggal
7. **Kas Management** - Top up, tarik tunai, set modal
8. **Settings** - Pengaturan toko dan akun

### Fitur Top Up dengan Admin Fee
Saat melakukan top up, Anda bisa menambahkan **Admin Fee** yang akan:
- Ditampilkan terpisah di summary
- Masuk ke perhitungan **Laba**
- Tercatat di riwayat transaksi

## 🚀 Deploy ke GitHub Pages

### 1. Persiapan Repository

```bash
# Clone atau download project ini
# Buat repository baru di GitHub
# Push project ke repository
```

### 2. Konfigurasi Firebase

**PENTING:** Firebase perlu di-whitelist untuk domain GitHub Pages Anda.

1. Buka [Firebase Console](https://console.firebase.google.com/)
2. Pilih project Anda
3. Klik **Authentication** → **Settings** → **Authorized domains**
4. Tambahkan domain GitHub Pages Anda:
   - `username.github.io`
   - `username.github.io/webpos-modern`

### 3. Fix Path untuk GitHub Pages

GitHub Pages menggunakan path berbeda. Anda perlu mengubah path relative:

#### File di root (`index.html`, `login.html`, `register.html`):
Ubah path dari:
```html
<script src="../js/firebase-config.js"></script>
```
Menjadi:
```html
<script src="./js/firebase-config.js"></script>
```

#### File di folder `pages/`:
Ubah path dari:
```html
<script src="../js/firebase-config.js"></script>
<link rel="stylesheet" href="../css/style.css">
<a href="../index.html">
```
Menjadi (untuk GitHub Pages dengan subfolder):
```html
<script src="/webpos-modern/js/firebase-config.js"></script>
<link rel="stylesheet" href="/webpos-modern/css/style.css">
<a href="/webpos-modern/index.html">
```

**Atau** gunakan path relative dengan `./` dan `../` yang sudah benar.

### 4. Enable GitHub Pages

1. Buka repository di GitHub
2. Klik **Settings** → **Pages**
3. Pilih branch **main** atau **master**
4. Klik **Save**

### 5. Troubleshooting GitHub Pages

#### Masalah: Halaman blank atau error 404
**Solusi:**
- Pastikan file `index.html` ada di root repository
- Cek path CSS dan JS sudah benar
- Tunggu 5-10 menit setelah push

#### Masalah: Firebase tidak berfungsi
**Solusi:**
- Tambahkan domain GitHub Pages ke Firebase Authorized Domains
- Cek console browser untuk error CORS
- Pastikan Firebase config benar

#### Masalah: Path CSS/JS tidak ditemukan
**Solusi:**
- Gunakan path absolute dengan nama repository:
  ```html
  <link rel="stylesheet" href="/nama-repo/css/style.css">
  ```
- Atau gunakan path relative yang benar

## 🛠️ Tech Stack

- **HTML5 + CSS3** (Vanilla, no framework)
- **JavaScript ES6+** (Modular, clean code)
- **Firebase v9** (CDN)
- **Font Awesome 6** (Icons)
- **Google Fonts** (Inter font family)

## 📂 Struktur File

```
webpos-modern/
├── index.html              # Dashboard
├── login.html              # Login page
├── register.html           # Register page
├── css/
│   └── style.css           # Main stylesheet
├── js/
│   ├── firebase-config.js  # Firebase config
│   ├── utils.js            # Utility functions
│   └── auth.js             # Authentication module
└── pages/
    ├── kasir.html          # Cashier page
    ├── produk.html         # Product management
    ├── kategori.html       # Category management
    ├── riwayat.html        # Transaction history
    ├── kas.html            # Cash management
    ├── kas-topup.html      # Top up cash
    ├── kas-tarik.html      # Withdraw cash
    ├── modal.html          # Set initial capital
    └── setting.html        # Settings
```

## 🔒 Firebase Configuration

Edit file `js/firebase-config.js` dengan konfigurasi Firebase Anda:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  databaseURL: "https://your-project-default-rtdb.firebaseio.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

## 📝 Cara Menggunakan

1. **Login** dengan akun yang sudah ada, atau **Register** akun baru
2. **Set Modal** terlebih dahulu sebelum membuka shift
3. **Buka Kasir** untuk mulai transaksi
4. **Tambah Produk** di halaman Produk
5. **Top Up** kas dengan admin fee yang masuk ke laba

## 🤝 Kontribusi

Silakan fork dan buat pull request untuk kontribusi.

## 📄 Lisensi

MIT License
