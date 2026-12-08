# Tracker Temuan Bug Bounty

Web ini gue bikin buat nyatet temuan bug bounty gue sendiri, sekalian nyimpen
daftar program yang layak digarap. Satu file `index.html` doang, buka langsung
di browser juga jalan.

## Daftar Program

64 program bug bounty **self-hosted** (bukan HackerOne / Bugcrowd / Intigriti),
dipisah **Web2** (51 program) dan **Web3** (13 program):

- **Lolos (15)** — domain aktif, reward jelas, cara bayar terkonfirmasi di
  halaman live programnya.
- **Meragukan (40)** — domain aktif, tapi cara bayar belum jelas (misalnya
  cuma "confirm via email") atau reward belum dicek live.
- **Dibuang (9)** — halaman program 404, program nggak aktif, halaman isinya
  bukan bounty, atau reward nggak ketemu di halaman live.

Tiap program ada:
- **Tier** — Tier A (badge emas) / Tier B (badge abu). Tier A itu payout
  rail-nya terkonfirmasi, Tier B belum.
- **Reward** — per severity, sesuai halaman live program, dicek 9 Desember 2026.
- **Rail** — cara bayar: PayPal, Wise, bank transfer, crypto (BTC / ETH /
  USDT / XMR, dll). Kalau di halaman live nggak disebut, gue tulis apa adanya.
- **Scope, kontak lapor, signup, sama link program.**

Ada urutan garap top 5 gue: UXCam, ConfigCat, Kraken, NFTScan, Range. Terus
ada filter Web2/Web3, filter tier, filter status, sama pencarian.

Jujur aja, klaim "Verified Live 1 Des 2026" dari daftar sumber jangan
dipercaya mentah-mentah — 2 dari 50 halaman programnya udah 404, 1 program
nggak aktif, 1 halaman isinya bukan bounty. Semua status di web ini dari
cek live tanggal 9 Desember 2026.

## Temuan Saya

Buat nyatet temuan gue:
- Tambah / ubah temuan: program, ref, judul, severity, status (Menunggu /
  Dibayar / Duplikat / Ditolak / OOS / Bounce / Draft), payout (USD yang
  beneran dibayar), tanggal kirim, kanal, catatan.
- KPI di atas: Dikirim, Menunggu, Dibayar (total payout), Ditolak / Dupe / OOS.
- Filter status, pencarian, sortir.
- Tiap program ada tombol **+ Temuan draft** — klik itu langsung bikin draft
  temuan yang udah keisi nama program, link, reward, sama rail-nya.
- Bisa **ekspor JSON / CSV** dan **impor JSON / CSV**.

## Data gue disimpen di mana?

Di **localStorage browser**. Nggak ada data yang dikirim ke server.

- Beda browser / perangkat = datanya beda.
- Kalau data situs dihapus, datanya ikut hilang — jadi backup rutin lewat
  menu Data → **Ekspor JSON**.
- File ekspor isinya semua temuan gue, jangan dibagi sembarangan biar temuan
  yang belum di-fix nggak bocor atau di-dupe orang.

## Tentang web ini

- Satu file HTML + CSS + JavaScript, tanpa framework, tanpa build step.
- Ada mode gelap sama mode terang, pilihannya kesimpen.
- Data program tertanam di dalam `index.html`. Kalau mau ubah daftar
  program, edit di sana.

Sumber data program: `bugbounty.fyi` sama daftar 50 program Web2 self-hosted.
Semua angka reward sama rail gue baca dari halaman live program tanggal
9 Desember 2026, bukan dari klaim daftar sumber doang.
