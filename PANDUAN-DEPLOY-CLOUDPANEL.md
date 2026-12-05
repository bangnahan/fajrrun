# Panduan deploy landing page Fajr Run ke CloudPanel

Landing page ini berupa situs statis (index.html dan folder assets), jadi tidak perlu PHP, Node.js, atau database.

## Yang perlu disiapkan
- Server dengan CloudPanel v2 yang sudah terpasang, beserta akses admin ke `https://IP-SERVER:8443`
- Domain atau subdomain, misalnya `fajrrun.giatgerak.id`
- Folder `11 Landing Page` di Desktop (isinya `index.html` dan `assets/`)

## 1. Arahkan domain ke server
Di pengelola DNS domain Anda, buat **A record**:

| Type | Name | Value |
|---|---|---|
| A | `fajrrun` (atau `@` untuk domain utama) | IP server CloudPanel |

Tunggu sampai DNS aktif, biasanya beberapa menit sampai 1 jam. Cara mengeceknya: jalankan `ping fajrrun.giatgerak.id` di Terminal dan pastikan muncul IP server Anda.

## 2. Buat site statis di CloudPanel
1. Login ke CloudPanel, lalu klik **+ Add Site**.
2. Pilih **Create a Static HTML Site**.
3. Isi **Domain Name**, misalnya `fajrrun.giatgerak.id`.
4. Isi **Site User** (misalnya `fajrrun`) dan **Site User Password**. Simpan password ini karena akan dipakai untuk upload.
5. Klik **Create**.

Folder web site-nya akan berada di:
```
/home/fajrrun/htdocs/fajrrun.giatgerak.id/
```

## 3. Upload file
Pilih salah satu cara berikut.

**A. Lewat File Manager CloudPanel (paling mudah)**
1. Buka **Sites**, lalu pilih site `fajrrun.giatgerak.id`, lalu buka tab **File Manager**.
2. Masuk ke folder `htdocs/fajrrun.giatgerak.id`.
3. Hapus `index.html` bawaan CloudPanel kalau ada.
4. Upload `index.html`, lalu buat folder `assets` dan upload seluruh isinya.
   Cara alternatif: kompres isi folder menjadi ZIP, upload, lalu klik kanan dan pilih **Extract**.

**B. Lewat SFTP (FileZilla atau Cyberduck)**
- Host: `sftp://IP-SERVER`, Port: `22`
- Username dan password: Site User dari langkah 2
- Upload `index.html` dan folder `assets` ke `htdocs/fajrrun.giatgerak.id/`

**C. Lewat Terminal di Mac**
```bash
cd ~/Desktop/"Fajr Run"/"11 Landing Page"
scp -r index.html assets fajrrun@IP-SERVER:htdocs/fajrrun.giatgerak.id/
```

Struktur akhirnya harus seperti ini:
```
htdocs/fajrrun.giatgerak.id/
├── index.html
└── assets/
    ├── hero.jpg, logo.svg, wordmark.svg, thumb.jpg
    └── p1.jpg … p5.jpg
```

## 4. Pasang SSL (HTTPS) gratis
1. Buka site tersebut, lalu tab **SSL/TLS**.
2. Klik **Actions** dan pilih **New Let's Encrypt Certificate**, lalu **Create and Install**.
3. Langkah ini hanya berhasil kalau DNS dari langkah 1 sudah mengarah ke server.

## 5. Cek hasilnya
- Buka `https://fajrrun.giatgerak.id` di HP dan laptop.
- Pastikan foto, logo, dan wordmark tampil. Kalau gambar tidak muncul, berarti folder `assets` salah letak atau namanya berbeda (huruf besar dan kecil berpengaruh).
- Klik tombol **Daftar**. Tombol ini harus membuka `https://jelatix.com/event/pku-fajr-run`.
- Kalau hasil perubahan tidak langsung terlihat, buka di jendela incognito atau hapus cache browser.

## Kalau ingin mengubah isi
Edit `index.html` dengan teks editor (misalnya VS Code), lalu upload ulang file tersebut. Teks fasilitas, rundown, dan FAQ ada di bagian `<script>` paling bawah, dalam bentuk daftar yang mudah diedit.

## Masalah yang sering muncul
| Masalah | Penyebab dan solusi |
|---|---|
| Halaman masih menampilkan bawaan CloudPanel | `index.html` bawaan belum dihapus atau tertimpa. Upload ulang ke folder yang benar. |
| Muncul 403 Forbidden | File salah tempat, misalnya masuk subfolder. Pastikan `index.html` langsung di dalam folder domain. |
| SSL gagal dibuat | DNS belum aktif atau A record salah. Cek ulang langkah 1, tunggu, lalu coba lagi. |
| Gambar tidak muncul | Nama file atau folder tidak sama persis dengan yang ada di kode. |
