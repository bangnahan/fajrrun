# Panduan deploy dari GitHub ke CloudPanel

Repo `bangnahan/fajrrun` berstatus **publik**, jadi server bisa mengambil kode lewat HTTPS tanpa perlu kunci khusus.

Ada dua cara:
- **Cara A (manual):** setiap ada perubahan, login SSH ke server lalu jalankan `git pull`.
- **Cara B (otomatis):** setiap `git push` ke `main`, GitHub Actions langsung meng-update server.

Contoh di bawah memakai domain `fajrrun.giatgerak.id` dan site user `fajrrun`. Ganti keduanya dengan milik Anda.

---

## Persiapan (sekali saja)

1. **DNS:** buat A record dari `fajrrun.giatgerak.id` ke IP server.
2. **CloudPanel:** buka **+ Add Site**, pilih **Create a Static HTML Site**, lalu isi domain, Site User `fajrrun`, dan password.
3. **SSL:** setelah DNS aktif, buka site tersebut, masuk ke tab **SSL/TLS**, pilih **Actions**, lalu **New Let's Encrypt Certificate**.

## Cara A: deploy manual dengan git

### 1. Login SSH sebagai site user
```bash
ssh fajrrun@IP-SERVER
```

### 2. Ambil kode dari GitHub ke folder web
Folder web site berada di `~/htdocs/fajrrun.giatgerak.id`, dan CloudPanel biasanya sudah mengisinya dengan `index.html` bawaan. Jalankan:
```bash
cd ~/htdocs/fajrrun.giatgerak.id
git init -b main
git remote add origin https://github.com/bangnahan/fajrrun.git
git fetch --depth 1 origin main
git reset --hard origin/main
```
`git reset --hard` akan menimpa `index.html` bawaan CloudPanel dengan landing page dari GitHub.

### 3. Cek
Buka `https://fajrrun.giatgerak.id` dan pastikan landing page Fajr Run sudah tampil.

### 4. Update berikutnya
Setelah Anda push perubahan ke GitHub, jalankan:
```bash
ssh fajrrun@IP-SERVER
cd ~/htdocs/fajrrun.giatgerak.id
git fetch --depth 1 origin main && git reset --hard origin/main
```

## Penting: sembunyikan folder `.git` dari publik
Folder web sekarang berisi `.git`, jadi orang lain bisa mencoba membuka `https://domain/.git/config`. Untuk mencegahnya:

1. Buka site di CloudPanel, lalu tab **Vhost**.
2. Di dalam blok `server { ... }` untuk port 443, tambahkan baris berikut di atas blok `location` lainnya:
```nginx
location ~ /\.(git|github) { deny all; return 404; }
location ~* \.md$ { deny all; return 404; }
```
3. Klik **Save**. CloudPanel akan me-reload Nginx.
4. Uji dengan membuka `https://fajrrun.giatgerak.id/.git/config`. Hasilnya harus 404.

Baris kedua menyembunyikan file panduan `.md` supaya tidak bisa dibuka dari browser.

## Cara B: deploy otomatis dengan GitHub Actions

GitHub perlu bisa login SSH ke server sebagai site user. Langkahnya:

### 1. Buat kunci SSH khusus deploy (di Mac Anda)
```bash
ssh-keygen -t ed25519 -f ~/.ssh/fajrrun_deploy -C "github-actions-fajrrun" -N ""
```
Perintah ini menghasilkan dua file:
- `~/.ssh/fajrrun_deploy`: kunci **privat**, yang nanti dimasukkan ke GitHub
- `~/.ssh/fajrrun_deploy.pub`: kunci **publik**, yang dimasukkan ke server

### 2. Pasang kunci publik di server
Cara termudah: buka CloudPanel, pilih site, buka tab **SSH/FTP**, edit SSH user `fajrrun`, lalu tempel isi `fajrrun_deploy.pub` di kolom SSH Keys dan simpan.

Atau lewat Terminal:
```bash
ssh-copy-id -i ~/.ssh/fajrrun_deploy.pub fajrrun@IP-SERVER
```

### 3. Simpan rahasia di GitHub
Buka repo **bangnahan/fajrrun**, lalu **Settings**, **Secrets and variables**, **Actions**, dan **New repository secret**. Buat tiga secret:

| Nama | Isi |
|---|---|
| `SSH_HOST` | IP server CloudPanel |
| `SSH_USER` | `fajrrun` |
| `SSH_KEY` | seluruh isi file `~/.ssh/fajrrun_deploy` (kunci privat, termasuk baris BEGIN dan END) |

Untuk menyalin kunci privat di Mac: `pbcopy < ~/.ssh/fajrrun_deploy`

### 4. Tambahkan workflow
Buat file `.github/workflows/deploy.yml` di repo dengan isi berikut:
```yaml
name: Deploy ke CloudPanel
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Update server lewat SSH
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd ~/htdocs/fajrrun.giatgerak.id
            git fetch --depth 1 origin main
            git reset --hard origin/main
            echo "Deploy selesai: $(git log -1 --format='%h %s')"
```
Ganti `fajrrun.giatgerak.id` dengan domain Anda, lalu commit dan push.

### 5. Uji
- Ubah sesuatu kecil di `index.html`, lalu commit dan push ke `main`.
- Buka tab **Actions** di GitHub dan pastikan workflow "Deploy ke CloudPanel" berwarna hijau.
- Refresh situsnya dan pastikan perubahan sudah tampil.

Workflow juga bisa dijalankan manual dari tab **Actions** dengan tombol **Run workflow**.

---

## Masalah yang sering muncul
| Masalah | Penyebab dan solusi |
|---|---|
| `Permission denied (publickey)` di Actions | Kunci publik belum terpasang untuk user `fajrrun`, atau `SSH_KEY` tidak lengkap. Salin ulang termasuk baris BEGIN dan END. |
| `ssh: connect to host ... port 22: timed out` | Port 22 diblokir firewall. Di CloudPanel, buka **Admin Area**, lalu **Security**, dan izinkan port 22. Bisa juga dari firewall penyedia VPS. |
| `fatal: not a git repository` | Langkah 2 di Cara A belum dijalankan di folder domain. |
| Situs masih tampil versi lama | Kemungkinan cache browser. Coba buka di jendela incognito. |
| `/.git/config` bisa dibuka | Aturan Vhost belum disimpan atau diletakkan di blok yang salah (harus di blok port 443). |
