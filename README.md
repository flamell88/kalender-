# Harian PWA

Versi **PWA** (Progressive Web App) dari `harian.html` - ringan (~76 KB total) dan stabil untuk Android.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Aplikasi (salinan `harian.html` + manifest & service worker) |
| `manifest.webmanifest` | Identitas aplikasi untuk instalasi ke layar utama |
| `sw.js` | Service worker - cache offline |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ikon aplikasi (maskable untuk Android) |
| `tools/gen-icons.mjs` | Generator ulang ikon (`node tools/gen-icons.mjs`) |

## Coba lokal

```powershell
python -m http.server 8137 --directory .
```

Lalu buka `http://localhost:8137`.

## Deploy (pilih salah satu)

- **Netlify Drop**: seret folder ini ke https://app.netlify.com/drop - langsung dapat URL https.
- **GitHub Pages**: unggah folder ini ke repo, aktifkan Pages.
- **Server apa pun** dengan HTTPS (PWA wajib https atau localhost).

## Instal di Android

1. Buka URL aplikasi di **Chrome**.
2. Menu ⋮ → **"Instal aplikasi"** / "Tambahkan ke layar utama".
3. Aplikasi muncul di launcher dan berjalan offline setelah dibuka sekali.

## Catatan

- Data tersimpan di `localStorage` per origin - gunakan **Ekspor/Impor** untuk pindah perangkat atau cadangan.
- Alarm hanya berbunyi selama aplikasi terbuka (batasan web, sama seperti versi HTML biasa).
- `index.html` adalah salinan aplikasi utama di folder induk. Jika `harian.html` diperbarui, salin ulang dan naikkan versi `CACHE` di `sw.js` agar pengguna mendapat versi baru.
