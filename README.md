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

## Deploy ke VPS (116.212.72.79, nginx)
```
sudo mkdir -p /var/www/hydropilarmas.com
sudo git clone https://github.com/vansmzim-commits/LP-Hydro.git /var/www/hydropilarmas.com   # pertama kali
cd /var/www/hydropilarmas.com && sudo git pull          # update berikutnya
sudo cp deploy/nginx-hydropilarmas.conf /etc/nginx/sites-available/hydropilarmas.com
sudo ln -sf /etc/nginx/sites-available/hydropilarmas.com /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d hydropilarmas.com -d www.hydropilarmas.com --redirect
```
Konfigurasi ini hanya untuk domain hydropilarmas.com dan tidak menyentuh situs lain di VPS.
