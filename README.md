# hydropilarmas.com

Landing page Hydro Pilarmas (air minum isi ulang galon 19 L, Baros, Kota Sukabumi).

## Isi
- `index.html`: seluruh halaman (HTML + CSS + JS dalam satu file)
- `galon.webp`: foto galon asli, latar sudah dihapus
- `tutup.webp`: foto close-up tutup bersegel
- `deploy/nginx-hydropilarmas.conf`: konfigurasi nginx untuk VPS

## Mengubah isi
Teks ada langsung di `index.html`. Daftar yang berulang (tahap proses, zona, layanan, FAQ)
ada di bagian `<script>` paling bawah, dalam array `steps`, `zones`, `others`, `faqs`.
Nomor WhatsApp diatur di konstanta `WA` (format 628...).

## Deploy ke VPS (116.212.72.79, Caddy)
VPS memakai Caddy sebagai web server (HTTPS otomatis). Blok situs ada di
`deploy/Caddyfile-hydropilarmas` dan ditambahkan ke `/etc/caddy/Caddyfile`.

Update website setelah ada perubahan di repo:
```
cd /var/www/hydropilarmas.com && sudo git pull
```
Tidak perlu reload Caddy untuk perubahan isi halaman.

`deploy/nginx-hydropilarmas.conf` hanya cadangan bila suatu saat pindah ke nginx.
