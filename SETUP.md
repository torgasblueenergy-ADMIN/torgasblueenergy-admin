# Panduan Setup — VS Code, GitHub, dan Deploy

---

## 1. Membuka proyek di VS Code

```bash
cd ~/DESAIN_BARU_TORGAS\ 2
code .
```

Saat pertama dibuka, VS Code akan menawarkan **"Install recommended extensions"** — terima saja. Daftarnya sudah disiapkan di `.vscode/extensions.json`:

| Ekstensi                    | Gunanya                                            |
| --------------------------- | -------------------------------------------------- |
| Tailwind CSS IntelliSense   | Autocomplete + preview warna untuk class Tailwind  |
| Prettier                    | Format otomatis saat menyimpan file                |
| ES7 React Snippets          | Pintasan seperti `rafce` untuk membuat komponen    |
| Error Lens                  | Menampilkan error langsung di baris kodenya        |
| GitLens                     | Melihat siapa mengubah baris apa dan kapan         |

### Menjalankan situs

Setelah migrasi Vite, **jangan lagi pakai Live Server.** Gunakan terminal VS Code (`Ctrl+``):

```bash
npm install     # cukup sekali
npm run dev     # buka http://localhost:5173
```

Vite punya *hot reload*: simpan file, browser langsung memperbarui tampilan tanpa refresh.

| Perintah          | Fungsi                                   |
| ----------------- | ---------------------------------------- |
| `npm run dev`     | Server pengembangan + hot reload         |
| `npm run build`   | Build produksi ke `dist/`                |
| `npm run preview` | Menguji hasil build secara lokal         |

---

## 2. Alur kerja dengan GitHub

Kode situs ada di repo `torgasblueenergy-ADMIN/torgasblueenergy-admin` (publik). Sejak Desember 2026 **tidak ada lagi deploy otomatis dari komputer pribadi** (pemantau `launchd` di MacBook lama sudah dihapus). Semua perubahan lewat GitHub.

```bash
gh repo clone torgasblueenergy-ADMIN/torgasblueenergy-admin
cd torgasblueenergy-admin
git checkout -b nama-perubahan
# ...ubah berkas...
git add <berkas yang diubah>
git commit -m "deskripsi singkat perubahan"
git push -u origin nama-perubahan
```

Lalu buka Pull Request ke `main` dan merge. Hindari `git add -A` di folder yang disinkronkan Google Drive/OneDrive: berkas sementara sinkronisasi bisa ikut ter-commit ke repo publik.

**Jangan pernah commit** data pribadi atau rahasia: kode backend, CV asli dengan kontak, dokumen HR, atau hasil wawancara. Repo ini publik.

---

## 3. Menerbitkan situs

Setiap merge ke `main` menjalankan `.github/workflows/deploy.yml` (GitHub Actions): `npm ci`, `npm run build`, lalu terbit ke GitHub Pages di **torgasblueenergy.com** dalam sekitar 2 menit. Domain diatur lewat `public/CNAME`.

Untuk menerbitkan ulang tanpa perubahan: tab **Actions** → **Build & Deploy** → **Run workflow**.

`netlify.toml` dan `vercel.json` hanya sisa opsi lama dan tidak dipakai.

---

## 4. Backend (Apps Script)

Kode backend **tidak** ada di repo ini. Lihat [apps-script/README.md](apps-script/README.md): kodenya di repo privat `torgas-backend`, dan setiap perubahan di `main` repo itu di-deploy otomatis oleh GitHub Actions (`clasp push` + `clasp deploy` ke deployment yang sama, jadi `WEBAPI_URL` tidak berubah). Jangan menyunting lewat editor Apps Script.

---

## 5. Mengaktifkan statistik pengunjung

> **Yang bisa dan tidak bisa dilihat.** Statistik ini menunjukkan **berapa banyak** dan **dari mana** pengunjung datang — bukan **siapa** orangnya. Tidak ada nama atau identitas perorangan. Mengetahui identitas pengunjung satu per satu hanya mungkin bila mereka login, dan melacak orang tanpa persetujuan melanggar UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

Yang akan terlihat di dasbor: jumlah kunjungan harian, halaman terpopuler, negara/kota asal, jenis perangkat, dan sumber rujukan (Google, Instagram, WhatsApp).

### Langkah pemasangan — Umami (gratis)

1. Daftar di [cloud.umami.is](https://cloud.umami.is) — tanpa kartu kredit
2. **Add website** → isi domain Torgas
3. Buka **Settings** → salin **Website ID**
4. Di folder proyek:

```bash
cp .env.example .env
```

5. Buka `.env`, isi dua baris ini:

```
VITE_ANALYTICS_PROVIDER=umami
VITE_UMAMI_WEBSITE_ID=<tempel Website ID di sini>
```

6. Jalankan ulang dev server (Vite hanya membaca `.env` saat start)

### Saat deploy

`.env` sengaja tidak ikut ter-commit ke GitHub. Isi nilai yang sama lewat **Environment Variables** di dasbor hosting:

| Hosting | Lokasi |
| ------- | ------ |
| GitHub Pages | Repo → Settings → Secrets and variables → Actions → Variables |
| Netlify | Site configuration → Environment variables |
| Vercel | Project Settings → Environment Variables |

### Catatan

- Statistik **tidak dihitung saat `npm run dev`** — agar data tidak tercemar kunjungan Anda sendiri saat mengembangkan
- Pengunjung yang mengaktifkan **Do Not Track** di peramban tidak dihitung
- Tidak ada cookie, jadi **tidak perlu banner cookie**
- Ingin pindah ke Plausible (USD 9/bulan)? Cukup ubah `VITE_ANALYTICS_PROVIDER=plausible` dan isi `VITE_PLAUSIBLE_DOMAIN` — kode tidak perlu disentuh

---

## 6. Kalau terjadi masalah

| Gejala                                   | Penyebab & solusi                                                                 |
| ---------------------------------------- | --------------------------------------------------------------------------------- |
| `npm run dev` gagal                      | Jalankan `npm install` dulu                                                        |
| Gambar tidak muncul di dev server        | `public/images` adalah symlink — pastikan tidak terhapus                           |
| Situs blank setelah deploy               | Kemungkinan `base` di `vite.config.js` salah saat memakai subpath GitHub Pages     |
| Form selalu gagal                        | Periksa workflow **Deploy Apps Script** di repo `torgas-backend` (lihat bagian 4)  |
| Perubahan backend tidak berpengaruh      | Pastikan perubahannya sudah di-merge ke `main` repo `torgas-backend` dan workflow-nya hijau |
| Ingin kembali ke versi lama              | `legacy-cdn.html` adalah salinan utuh versi CDN sebelum migrasi                    |
