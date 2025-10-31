# 📝 Panduan Upload SIAP ke GitHub

## Langkah 1: Persiapan File

### A. Download File dari Claude

1. **Code.gs**
   - Klik artifact "Code.gs" di atas
   - Copy semua kode
   - Buka Notepad/Text Editor
   - Paste kode tersebut
   - Save As → `Code.gs` (pastikan ekstensi .gs)

2. **index.html**
   - Klik artifact "SIAP - SMK Negeri 1 Maluku Tengah (Updated)"
   - Copy semua kode HTML
   - Buka Notepad/Text Editor
   - Paste kode tersebut
   - Save As → `index.html` (pastikan ekstensi .html)

3. **README.md**
   - Klik artifact "README.md - SIAP Project"
   - Copy semua isi
   - Buka Notepad/Text Editor
   - Paste konten tersebut
   - Save As → `README.md` (pastikan ekstensi .md)

### B. Struktur Folder

Buat folder baru di komputer Anda dengan struktur:
```
SIAP/
├── Code.gs
├── index.html
└── README.md
```

---

## Langkah 2: Upload ke GitHub

### Cara 1: Menggunakan GitHub Web (Termudah)

#### 1. Buat Akun GitHub (jika belum punya)
- Kunjungi: https://github.com
- Klik "Sign up"
- Ikuti proses registrasi

#### 2. Buat Repository Baru
- Login ke GitHub
- Klik tombol **"+"** di pojok kanan atas
- Pilih **"New repository"**
- Isi form:
  - Repository name: `siap-smk`
  - Description: `Sistem Informasi Administrasi Perangkat Ajar - SMK Negeri 1 Maluku Tengah`
  - Public/Private: Pilih **Public** (agar bisa diakses semua orang)
  - ✅ Centang "Add a README file"
- Klik **"Create repository"**

#### 3. Upload File
- Di halaman repository, klik **"Add file"**
- Pilih **"Upload files"**
- Drag & drop 3 file (Code.gs, index.html, README.md)
  ATAU klik "choose your files" dan pilih file
- Tulis commit message: `Initial commit - SIAP v1.0`
- Klik **"Commit changes"**

#### 4. Edit README (opsional)
- Klik file `README.md`
- Klik icon pensil (Edit)
- Update informasi jika perlu
- Klik **"Commit changes"**

---

### Cara 2: Menggunakan GitHub Desktop (Lebih Mudah)

#### 1. Install GitHub Desktop
- Download: https://desktop.github.com
- Install aplikasi

#### 2. Login
- Buka GitHub Desktop
- File → Options → Accounts
- Sign in dengan akun GitHub

#### 3. Create Repository
- File → New Repository
- Name: `siap-smk`
- Local Path: Pilih folder tempat Anda menyimpan file SIAP
- Klik **"Create Repository"**

#### 4. Add Files
- Copy 3 file (Code.gs, index.html, README.md) ke folder repository
- GitHub Desktop akan otomatis mendeteksi file baru

#### 5. Commit & Push
- Di GitHub Desktop, tulis commit message: `Initial commit`
- Klik **"Commit to main"**
- Klik **"Publish repository"**
- Pilih Public
- Klik **"Publish repository"**

---

### Cara 3: Menggunakan Git Command Line (Advanced)

```bash
# 1. Install Git terlebih dahulu
# Download: https://git-scm.com

# 2. Buka Terminal/Command Prompt
# Navigate ke folder SIAP
cd path/to/SIAP

# 3. Initialize Git
git init

# 4. Add files
git add .

# 5. Commit
git commit -m "Initial commit - SIAP v1.0"

# 6. Create repository di GitHub terlebih dahulu, lalu:
git remote add origin https://github.com/username/siap-smk.git

# 7. Push
git branch -M main
git push -u origin main
```

---

## Langkah 3: Verifikasi

Setelah upload berhasil, repository Anda akan terlihat seperti:

```
https://github.com/username/siap-smk
├── Code.gs
├── index.html
└── README.md
```

---

## Langkah 4: Deploy ke Google Apps Script

File di GitHub **TIDAK langsung bisa diakses** sebagai web app. Anda tetap harus deploy melalui Google Apps Script:

### 1. Buka Google Apps Script
- Kunjungi: https://script.google.com
- Klik **"New Project"**

### 2. Copy Code.gs
- Delete kode default
- Buka file `Code.gs` dari GitHub
- Copy paste ke Apps Script
- **PENTING:** Ganti Spreadsheet ID:
  ```javascript
  const ss = SpreadsheetApp.openById('YOUR_SPREADSHEET_ID_HERE');
  ```

### 3. Buat File index.html
- Klik **"+"** → **HTML file**
- Nama: `index`
- Delete konten default
- Buka file `index.html` dari GitHub
- Copy paste ke Apps Script

### 4. Deploy
- Klik **Deploy** → **New deployment**
- Type: **Web app**
- Execute as: **Me**
- Who has access: **Anyone**
- Klik **Deploy**
- Copy URL

---

## Tips Tambahan

### 1. Update README di GitHub
Tambahkan link demo di README:
```markdown
## 🌐 Demo
[Lihat Demo Live](URL_APPS_SCRIPT_ANDA)
```

### 2. Tambahkan .gitignore
Buat file `.gitignore` jika ada file yang tidak ingin di-upload:
```
.DS_Store
node_modules/
*.log
```

### 3. Tambahkan Screenshot
- Ambil screenshot aplikasi
- Upload ke repository (folder `screenshots/`)
- Tambahkan di README:
```markdown
## 📸 Screenshots
![Dashboard](screenshots/dashboard.png)
```

### 4. Badge GitHub
Tambahkan badge di README untuk terlihat profesional:
```markdown
![GitHub last commit](https://img.shields.io/github/last-commit/username/siap-smk)
![GitHub stars](https://img.shields.io/github/stars/username/siap-smk)
```

---

## Troubleshooting

### File tidak muncul di GitHub
- Pastikan file sudah di-commit
- Refresh halaman browser

### Tidak bisa push
- Cek koneksi internet
- Pastikan sudah login ke GitHub
- Cek apakah repository URL benar

### File corrupt/tidak terbaca
- Pastikan encoding file UTF-8
- Re-save file dengan encoding yang benar

---

## 🎉 Selesai!

Repository GitHub Anda sekarang sudah siap! Orang lain bisa:
- Melihat source code
- Clone/fork repository
- Memberikan star ⭐
- Contribute (jika Anda izinkan)

**URL Repository Anda:**
```
https://github.com/username/siap-smk
```

Ganti `username` dengan username GitHub Anda!