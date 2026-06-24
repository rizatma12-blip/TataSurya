# AR Tata Surya — Panduan Deployment

## File yang Disertakan

| File | Keterangan |
|------|-----------|
| `index.html` | Aplikasi AR utama (semua screen) |
| `marker.html` | Halaman cetak marker AR |

---

## Cara Menjalankan

### 🌐 Opsi 1: GitHub Pages (Gratis, Paling Mudah)
1. Buat repositori GitHub baru
2. Upload kedua file (`index.html`, `marker.html`)
3. Aktifkan GitHub Pages di **Settings → Pages → Source: main**
4. Akses di `https://username.github.io/repo-name/`

### ⚡ Opsi 2: Netlify Drop
1. Buka [netlify.com/drop](https://netlify.com/drop)
2. Drag & drop folder `ar-tata-surya/`
3. Situs langsung live dengan HTTPS ✅

### 🖥 Opsi 3: Lokal dengan HTTPS (Wajib untuk AR kamera)
```bash
# Install mkcert untuk HTTPS lokal
brew install mkcert   # macOS
# atau: choco install mkcert  # Windows

mkcert -install
mkcert localhost

# Jalankan server HTTPS
npx http-server . -p 8080 --ssl --cert localhost.pem --key localhost-key.pem
```
Akses: `https://localhost:8080`

---

## ⚠️ Persyaratan Penting

- **HTTPS wajib** — kamera browser hanya bekerja di HTTPS atau localhost
- Browser: Chrome 60+, Firefox 65+, Safari 11+ (iOS/Android)
- Izin kamera harus diberikan saat diminta

---

## 🔧 Cara Menggunakan AR Real (dengan Marker Fisik)

Aplikasi ini menggunakan **AR.js dengan A-Frame**. Secara default menggunakan:
- Marker **HIRO** preset (karakter Hiro) untuk demo
- Marker **KANJI** preset sebagai alternatif

### Menggunakan Marker Kustom (Opsional)
Untuk marker 8 planet berbeda, tambahkan kode berikut di `<a-scene>`:

```html
<a-marker type="barcode" value="0">
  <!-- Merkurius - planet abu-abu -->
  <a-sphere color="#808080" radius="0.5"
    animation="property: rotation; to: 0 360 0; loop: true; dur: 4000; easing: linear">
  </a-sphere>
</a-marker>

<a-marker type="barcode" value="1">
  <!-- Venus -->
  <a-sphere color="#e8c060" radius="0.5"
    animation="property: rotation; to: 0 360 0; loop: true; dur: 6000; easing: linear">
  </a-sphere>
</a-marker>
<!-- dst. untuk planet 2-7 -->
```

Untuk mode barcode marker, ubah atribut arjs menjadi:
```
matrixCodeType: 3x3
detectionMode: mono_and_matrix
```

---

## 🎨 Kustomisasi

### Tambah Tekstur Planet 3D
Ganti `<a-sphere color="...">` dengan:
```html
<a-sphere src="#planet-texture" ...>
```
Dan tambahkan aset di `<a-assets>`:
```html
<a-assets>
  <img id="planet-texture" src="textures/earth.jpg" crossorigin="anonymous">
</a-assets>
```
Sumber tekstur gratis: [NASA Solar System Exploration](https://solarsystem.nasa.gov/)

### Tambah Audio Narasi
```javascript
// Di fungsi selectPlanet(), setelah planet dimuat:
const audio = new Audio(`audio/${planetId}.mp3`);
audio.play();
```

---

## 📱 Struktur Layar (Sesuai Storyboard)

| Screen | Fungsi |
|--------|--------|
| Menu Utama | Navigasi awal, tombol Mulai Scan |
| Panduan | Instruksi penggunaan + daftar planet |
| AR Scanner | Kamera + frame finder + deteksi marker |
| Planet View | Tampilan planet 3D + kontrol interaksi |
| Info Planet | Data lengkap: diameter, jarak, suhu, fakta |
| Selesai | Ringkasan planet yang dipelajari |

---

## 🔗 Library yang Digunakan

- [A-Frame](https://aframe.io) v1.4.0 — WebVR/AR framework
- [AR.js](https://ar-js-org.github.io/AR.js-Docs/) — Marker-based AR di browser
- Google Fonts: Orbitron + Inter
