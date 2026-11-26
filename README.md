# Panjat Tebing CRO

Ranking pencapaian harian CRO. Data dibaca dari Google Sheet, dimuat ulang otomatis tiap 60 detik.

## 1. Siapkan Google Sheet
Baris pertama (header): `Tanggal | Nama | Target | Realisasi | Foto`

- `Tanggal` opsional. Jika ada, muncul dropdown tanggal. Format `dd/mm/yyyy` (set bahasa/locale sheet ke Indonesia).
- `Foto` opsional: path file di repo (`foto/andi.jpg`), link gambar, atau link berbagi Google Drive (file harus bisa dilihat siapa saja). Kosong = avatar kartun.
- Jika nama sama muncul dua kali di tanggal yang sama, baris paling bawah yang dipakai.
- Contoh: `contoh-data.csv`.

## 2. Publikasikan sheet
File > Bagikan > Publikasikan ke web > pilih sheet > format **CSV** > Publikasikan. Salin link.
Alternatif (sheet diset "Siapa saja yang memiliki link"):
`https://docs.google.com/spreadsheets/d/ID_SHEET/gviz/tq?tqx=out:csv&sheet=NAMA_SHEET`

## 3. Pasang link
Di `index.html`, isi bagian paling atas:
```js
window.CRO_CONFIG={sheetUrl:"LINK_CSV_ANDA",refreshSeconds:60};
```

## 4. GitHub dan Vercel
```bash
git init && git add . && git commit -m "CRO ranking"
git branch -M main
git remote add origin https://github.com/USERNAME/cro-ranking.git
git push -u origin main
```
Di vercel.com: Add New > Project > import repo. Framework Preset: **Other**, tanpa build command. Deploy. Setiap push ke `main` otomatis deploy ulang; perubahan data di sheet tidak perlu deploy.

## Catatan
- Data sheet yang dipublikasikan bisa dibaca siapa pun yang punya linknya. Jangan taruh data sensitif.
- Jika muncul "Gagal memuat sheet", cek link CSV dan pastikan sudah dipublikasikan.
