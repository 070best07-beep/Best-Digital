# 🛒 Best-Digital — Website Produk Digital

Website statis untuk menjual produk digital (ebook, template, UI kit, dll).
Dibuat dengan HTML, CSS, dan JavaScript murni — tanpa framework.

## 🚀 Cara Deploy ke GitHub Pages

1. Buat repository baru di GitHub (misal: `best-digital`).
2. Upload file `index.html` dan `README.md` ke repository.
3. Buka **Settings → Pages**.
4. Pada **Source**, pilih branch `main` dan folder `/ (root)`.
5. Klik **Save**.
6. Website aktif di: `https://username.github.io/best-digital/`

## ✨ Fitur

- ✅ Desain modern & responsif (mobile-friendly)
- ✅ Dark mode aesthetic
- ✅ Navigasi smooth scroll
- ✅ Menu mobile (hamburger)
- ✅ Grid produk dengan harga & diskon
- ✅ Section keunggulan & CTA WhatsApp
- ✅ Tanpa dependensi eksternal (load cepat)

## 🔧 Kustomisasi

### Best-Digital
Cari `<span>Best-Digital</span>` di `index.html` dan ubah teksnya.

### Produk
Edit bagian `<div class="grid">` pada section `#produk`.
Setiap produk = satu `<div class="card">`.

### Hubungkan Checkout
Di bagian `<script>`, ganti `alert(...)` pada tombol `.buy` dengan:

```js
window.location.href = 'https://link-checkout-anda.com';
