# 🚀 Cara Deploy Website Birthday Lixie ke Netlify via GitHub

## 📋 Persiapan

Website birthday untuk Lixie sudah siap deploy! Ikuti langkah-langkah berikut:

---

## 🎵 LANGKAH 1: Tambahkan File MP3 (WAJIB!)

Sebelum push ke GitHub, **WAJIB** tambahkan file MP3 ke folder yang sesuai:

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

**Copy semua file MP3 ke folder yang sesuai!**

---

## 🐙 LANGKAH 2: Push ke GitHub

### A. Buat Repository Baru di GitHub

1. Buka [GitHub](https://github.com)
2. Klik tombol **"New"** atau **"+"** → **"New repository"**
3. Isi detail repository:
   - **Repository name**: `birthday-lixie` (atau nama lain yang kamu mau)
   - **Description**: `Birthday website untuk Lixie 🎂💕`
   - **Public** atau **Private** (pilih sesuai keinginan)
   - **JANGAN** centang "Initialize with README" (karena sudah ada)
4. Klik **"Create repository"**
5. **Copy URL repository** yang muncul (contoh: `https://github.com/username/birthday-lixie.git`)

### B. Push Code ke GitHub

Buka **Terminal/Command Prompt** di folder website, lalu jalankan command berikut:

```bash
# 1. Inisialisasi Git (jika belum)
git init

# 2. Tambahkan semua file
git add .

# 3. Commit dengan pesan
git commit -m "🎂 Initial commit - Birthday website untuk Lixie"

# 4. Tambahkan remote repository (ganti dengan URL kamu!)
git remote add origin https://github.com/username/birthday-lixie.git

# 5. Push ke GitHub
git branch -M main
git push -u origin main
```

**⚠️ PENTING:** 
- Ganti `https://github.com/username/birthday-lixie.git` dengan URL repository kamu!
- Kalau diminta login, masukkan username dan password/token GitHub kamu

---

## 🌐 LANGKAH 3: Deploy ke Netlify dari GitHub

### A. Connect GitHub ke Netlify

1. Buka [Netlify](https://app.netlify.com)
2. Login atau Sign Up (bisa pakai akun GitHub langsung!)
3. Klik **"Add new site"** → **"Import an existing project"**
4. Pilih **"Deploy with GitHub"**
5. **Authorize Netlify** untuk akses GitHub kamu
6. Pilih repository **"birthday-lixie"** (atau nama yang kamu buat)

### B. Configure Build Settings

Pada halaman konfigurasi:

1. **Branch to deploy**: `main`
2. **Base directory**: (kosongkan)
3. **Build command**: (kosongkan - karena ini static site)
4. **Publish directory**: `.` (titik, artinya root folder)

Atau kalau mau spesifik:
- **Publish directory**: (kosongkan atau isi dengan `.`)

5. Klik **"Deploy site"**

### C. Tunggu Deploy Selesai

- Netlify akan otomatis deploy website kamu
- Proses biasanya 1-2 menit
- Status akan berubah dari **"Building"** → **"Published"**

---

## ✅ LANGKAH 4: Website Sudah Online!

Setelah deploy selesai:

1. Netlify akan kasih **URL random** seperti: `random-name-123456.netlify.app`
2. Klik URL tersebut untuk buka website
3. **Test password**: `22122024`
4. **Test semua fitur** sebelum share ke Lixie!

---

## 🎨 BONUS: Custom Domain (Opsional)

Kalau mau domain yang lebih cantik dan mudah diingat:

### A. Ubah Netlify Subdomain (GRATIS!)

1. Di Netlify dashboard, klik **"Site settings"**
2. Klik **"Change site name"**
3. Ubah jadi nama yang kamu mau, contoh: `birthday-lixie`
4. URL jadi: `birthday-lixie.netlify.app` (lebih bagus!)

### B. Pakai Custom Domain (Butuh Domain Sendiri)

1. Beli domain di [Niagahoster](https://www.niagahoster.co.id), [Domainesia](https://www.domainesia.com), atau [Namecheap](https://www.namecheap.com)
2. Di Netlify, klik **"Add custom domain"**
3. Masukkan domain kamu (contoh: `birthdaylixie.com`)
4. Ikuti instruksi untuk setting DNS

---

## 🔄 Update Website (Kalau Ada Perubahan)

Kalau mau update website di kemudian hari:

```bash
# 1. Buat perubahan di file (edit apa aja yang mau diubah)

# 2. Add dan commit perubahan
git add .
git commit -m "Update website"

# 3. Push ke GitHub
git push origin main
```

**Netlify akan otomatis deploy ulang!** ✨

---

## 📱 Testing Checklist

Sebelum share ke Lixie, test dulu:

- ✅ Password masuk (22122024)
- ✅ Semua kategori musik bisa dipilih
- ✅ Semua lagu bisa diputar
- ✅ Timeline muncul dengan benar
- ✅ Interactive question berfungsi (tombol No lucu!)
- ✅ Love message tampil
- ✅ Confetti & animations berjalan smooth
- ✅ Mobile responsive (test di HP!)

---

## 💡 Tips Deploy

1. **Jangan lupa MP3!** Website tidak akan jalan sempurna tanpa file musik
2. **Test di local dulu**: Double-click `index.html` sebelum deploy
3. **Private repository**: Kalau mau rahasia, buat repo private di GitHub
4. **Share link pas ultah**: Simpan dulu link-nya, share pas 01 Februari 2025!

---

## ❓ Troubleshooting

### MP3 tidak playing?

- Pastikan nama file MP3 **persis sama** dengan yang tercantum
- Pastikan file ada di folder yang benar
- Pastikan file MP3 tidak corrupt (coba play di local dulu)

### Git command error?

- Install Git dulu: [Download Git](https://git-scm.com/)
- Kalau error "not a git repository", jalankan `git init` dulu
- Kalau error authentication, pakai **Personal Access Token** (bukan password!)

### Netlify build failed?

- Check console log di Netlify dashboard
- Pastikan semua file sudah ter-push ke GitHub
- Coba deploy manual via drag & drop dulu

---

## 🎁 Made with 💖

Website ini dibuat dengan penuh cinta untuk Lixie's 22nd Birthday!

**Password hint**: "Tanggal kita mulai bersama~"

🎉 **Happy Birthday Lixie!** 🎂✨

---

## 📞 Butuh Bantuan?

Kalau ada masalah atau bingung, bisa:
1. Cek dokumentasi Netlify: https://docs.netlify.com
2. Cek GitHub Guides: https://guides.github.com
3. Atau tanya developer-nya! 😊
