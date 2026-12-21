# Portal MyAplikasi: deploy ke Cloudflare Pages, domain di Exabytes

## Isi folder
- `index.html`: halaman portal (grid aplikasi, carian, penapis kategori).
- `apps.js`: senarai aplikasi. Ubah fail ini sahaja untuk tambah atau buang aplikasi. Medan `warna` (kod hex, contoh `#db2777`) menentukan warna kad setiap aplikasi.

## Langkah 1: Tambah myaplikasi.my ke Cloudflare
1. Log masuk https://dash.cloudflare.com, klik **Add a domain**, taip `myaplikasi.my`, pilih pelan **Free**.
2. Cloudflare akan imbas rekod DNS sedia ada. Semak dan teruskan.
3. Cloudflare akan beri **dua nameserver** (contoh `xxx.ns.cloudflare.com`). Salin kedua-duanya.

## Langkah 2: Tukar nameserver di Exabytes
1. Log masuk Exabytes Client Area: **Domains → My Domains** → klik `myaplikasi.my` → **Manage Domain**.
2. Pergi ke **Nameservers** → pilih **Use custom nameservers**.
3. Padam nameserver lama, masukkan dua nameserver Cloudflare tadi, kemudian **Change Nameservers**.
4. Tunggu emel "domain is active" daripada Cloudflare (biasanya 1 hingga 24 jam untuk domain .my).

Nota: Jika domain ada emel di Exabytes (rekod MX), pastikan rekod MX itu wujud di DNS Cloudflare sebelum tukar nameserver supaya emel tidak terputus.

## Langkah 3: Deploy portal ke Cloudflare Pages
1. Di dashboard Cloudflare: **Workers & Pages → Create → Pages → Upload assets** (Direct Upload).
2. Namakan projek `myaplikasi`, seret folder ini (`index.html` dan `apps.js`), klik **Deploy**.
3. Portal kini hidup di `myaplikasi.pages.dev`.

Alternatif: letak folder ini dalam repo GitHub dan pilih **Connect to Git**, supaya setiap perubahan `apps.js` deploy secara automatik.

## Langkah 4: Sambung domain
1. Dalam projek Pages: **Custom domains → Set up a custom domain** → `myaplikasi.my` → **Activate**.
2. Ulang untuk `www.myaplikasi.my`.
3. Kerana DNS sudah di Cloudflare, rekod dan SSL dibuat automatik.

## Kemas kini aplikasi kemudian
Ubah `apps.js`, kemudian di projek Pages pilih **Create deployment** dan muat naik semula folder (atau push ke GitHub jika guna Connect to Git).
