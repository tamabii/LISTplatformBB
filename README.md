# Bug Bounty Platforms

Daftar platform bug bounty **web2 dan web3 yang benar-benar membayar dan masih live** — hasil riset 5 Desember 2026. Tiap platform di halaman bisa diklik dan langsung membuka situs bounty aslinya, dan tiap angka klaim disertai link sumbernya.

## Isi halaman

- **Filter:** Semua / Web2 / Web3 / Pilihan utama — plus pencarian dan urutan berdasarkan plafon hadiah.
- **Pilihan utama:** Immunefi, HackenProof, HackerOne.
- **Aturan daftar ini:**
  - Platform yang sudah mati/tutup di-skip (Code4rena, Hats Finance, Federacy).
  - Platform yang minta deposit/stake di depan di-skip (Cantina, Sherlock).
  - Immunefi tetap tampil sebagai pilihan #1, tapi biaya kredit submit $1 per laporan ditandai jelas di kartunya (dikembalikan kalau laporan valid).

## Data

Snapshot dari riset tanggal **5 Desember 2026**. Sumber utama:

- Sensus platform live: https://bugbounty.fyi/platforms?sort=active
- Immunefi: https://immunefi.com/bug-bounty/
- HackerOne: https://hackerone.com/directory/programs
- HackenProof: https://hackenproof.com/programs

Data ini **bukan real-time**. Kalau ada platform yang tutup atau buka program baru setelah 5 Des 2026, halaman ini tidak update sendiri — cek ulang ke situs aslinya sebelum hunting, atau update angka di file HTML-nya.

## Deploy

File utamanya cuma satu: `bug-bounty-platforms.html` (halaman statis, tanpa build step, tanpa dependensi).

**Vercel:**
1. Rename file jadi `index.html`.
2. Upload folder ini ke repo GitHub, lalu di Vercel pilih **Add New → Project → Import** repo tersebut, klik **Deploy**. Atau dari folder ini langsung: `npx vercel`.
3. Selesai — tidak ada environment variable yang perlu diisi.

**GitHub Pages:**
1. Rename file jadi `index.html`, push ke repo.
2. Settings → Pages → Source: Deploy from a branch → pilih branch → Save.

## File

- `bug-bounty-platforms.html` — halamannya (rename jadi `index.html` saat deploy).
- `README.md` — file ini.
