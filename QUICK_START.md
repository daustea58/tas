# 🚀 QUICK START: Deploy ke Netlify via GitHub

## ⚠️ PENTING: Tambahkan File MP3 Dulu!

Sebelum push ke GitHub, **WAJIB** copy semua file MP3 ke folder yang sesuai!

### 📁 Struktur Folder Musik

```
music/
├── sedih/
│   ├── menerima-luka.mp3
│   ├── bersenja-gurau.mp3
│   └── dirimu-yang-dulu.mp3
├── mood/
│   ├── mistletoe.mp3
│   ├── 18.mp3
│   └── trouble.mp3
├── semangat/
│   ├── payphone.mp3
│   ├── perfect.mp3
│   └── where-we-are.mp3
└── favorit/
    ├── kota-ini.mp3
    ├── masa-ini.mp3
    └── 8-letters.mp3
```

---

## 📝 Command untuk Push ke GitHub

### 1. Buat Repository di GitHub

1. Buka https://github.com dan login
2. Klik tombol "+" → "New repository"
3. Repository name: `birthday-lixie` (atau nama lain)
4. Description: `🎂 Birthday website untuk Lixie 💕`
5. Pilih Public atau Private
6. **JANGAN** centang "Initialize with README"
7. Klik "Create repository"
8. **Copy URL repository** yang muncul

### 2. Jalankan Command Berikut

Buka terminal di folder website, lalu copy-paste command ini satu per satu:

```bash
# 1. Initialize Git (jika belum)
git init

# 2. Add semua file
git add .

# 3. Commit dengan pesan
git commit -m "🎂 Birthday website untuk Lixie dengan Countdown Timer ⏰"

# 4. Tambahkan remote (GANTI URL DENGAN PUNYA KAMU!)
git remote add origin https://github.com/username/birthday-lixie.git

# 5. Push ke GitHub
git branch -M main
git push -u origin main
```

**⚠️ PENTING:** 
- Ganti `https://github.com/username/birthday-lixie.git` dengan URL repository kamu!
- Kalau diminta login, masukkan username & password/token GitHub

### 3. Kalau Ada Error Authentication

Jika push gagal dengan error authentication:

#### Cara 1: Pakai Personal Access Token (Recommended!)

1. Buka: https://github.com/settings/tokens
2. Klik "Generate new token (classic)"
3. Pilih scope: `repo` (full control)
4. Generate token & **COPY TOKEN-NYA!**
5. Saat push, gunakan token sebagai password:
   ```bash
   Username: your-github-username
   Password: <paste-token-disini>
   ```

#### Cara 2: Pakai SSH

```bash
# 1. Generate SSH key
ssh-keygen -t ed25519 -C "your-email@example.com"

# 2. Copy public key
cat ~/.ssh/id_ed25519.pub

# 3. Tambahkan ke GitHub:
# https://github.com/settings/ssh/new

# 4. Change remote ke SSH
git remote set-url origin git@github.com:username/birthday-lixie.git

# 5. Push
git push -u origin main
```

---

## 🌐 Deploy ke Netlify

### Opsi 1: Connect GitHub (Otomatis Update!)

1. Login ke https://app.netlify.com
2. Klik "Add new site" → "Import an existing project"
3. Pilih "Deploy with GitHub"
4. Authorize Netlify
5. Pilih repository "birthday-lixie"
6. **Build settings:**
   - Branch: `main`
   - Base directory: (kosongkan)
   - Build command: (kosongkan)
   - Publish directory: `.` (titik)
7. Klik "Deploy site"
8. **Tunggu 1-2 menit** sampai status "Published"

**Keuntungan:** Setiap push ke GitHub, Netlify otomatis deploy ulang!

### Opsi 2: Drag & Drop Manual

1. Buka https://app.netlify.com/drop
2. Drag & drop folder website (yang sudah ada MP3!)
3. Website langsung online!

**Kekurangan:** Kalau ada update, harus upload manual lagi.

---

## ✨ Setelah Deploy

### Custom Subdomain (GRATIS!)

1. Di Netlify dashboard → "Site settings"
2. Klik "Change site name"
3. Ubah jadi: `birthday-lixie`
4. URL jadi: `https://birthday-lixie.netlify.app`

### Test Website

Sebelum share ke Lixie, test dulu:

- ✅ Password: `22122024`
- ✅ Countdown timer jalan (update tiap detik)
- ✅ Semua lagu bisa diputar
- ✅ Navigasi antar section smooth
- ✅ Responsive di mobile
- ✅ Semua animasi jalan

---

## 🎯 Files Yang Sudah Siap

Website ini sudah include:

- ✅ **index.html** - Production HTML
- ✅ **static/** - CSS & JS yang sudah di-build
- ✅ **music/** - Folder untuk MP3 (WAJIB ISI!)
- ✅ **.gitignore** - File yang diabaikan Git
- ✅ **README files** - Dokumentasi lengkap

---

## 🔥 Fitur Website (LENGKAP!)

### ✨ FITUR BARU: Countdown Timer! ⏰

- Real-time countdown ke 01 Februari 2025
- Display: Hari, Jam, Menit, Detik
- Auto-update setiap detik
- Design elegant dengan gradient background

### Fitur Lainnya:

- 🔐 Password gate (22122024)
- 🎵 4 kategori musik (12 lagu)
- 📖 Timeline cerita kalian
- 💕 Interactive question (button No kabur!)
- 💌 Love message dari Ryzen
- 🎨 Floating hearts & confetti animation
- 📱 100% Mobile responsive

---

## 📂 Dokumentasi Lengkap

Baca dokumentasi detail di:

1. **DEPLOYMENT_GITHUB_NETLIFY.md** - Panduan deploy step-by-step
2. **FITUR_COUNTDOWN_TIMER.md** - Detail fitur countdown & semua fitur
3. **BACA_DULU.txt** - Instruksi singkat
4. **README_DEPLOYMENT.md** - Info umum website

---

## 💡 Tips Deployment

### Kalau Website Ga Jalan:

1. **MP3 tidak playing?**
   - Pastikan file MP3 ada di folder yang benar
   - Nama file harus persis sama
   - Check console browser (F12) untuk error

2. **404 Error?**
   - Pastikan `Publish directory` di Netlify adalah `.` (titik)
   - Check file structure di repository

3. **Countdown tidak jalan?**
   - Clear cache browser (Ctrl+Shift+R)
   - Check tanggal device kamu benar

### Kalau Mau Update Website:

```bash
# 1. Edit file yang mau diubah

# 2. Commit changes
git add .
git commit -m "Update website"

# 3. Push ke GitHub
git push origin main

# Netlify otomatis deploy ulang!
```

---

## 🎁 Siap untuk Surprise Lixie!

Website sudah 100% ready! Tinggal:

1. ✅ Tambahkan semua file MP3
2. ✅ Push ke GitHub
3. ✅ Deploy ke Netlify
4. ✅ Test website
5. ✅ Share link ke Lixie pas tanggal 01 Feb!

---

## 📞 Troubleshooting Quick Reference

| Masalah | Solusi |
|---------|--------|
| Git error | Install Git: https://git-scm.com/ |
| Push denied | Pakai Personal Access Token |
| MP3 not found | Check file path & nama file |
| Build failed | Deploy via drag & drop dulu |
| Slow loading | Compress MP3 (optional) |

---

Made with 💖 by Ryzen for Lixie's 22nd Birthday! 🎂

Password: 22122024 (jangan kasih tau Lixie ya! 🤫)
