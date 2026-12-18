# Saham US

Ringkasan harian saham US populer: skor teknikal (voting 13 strategi + backtest) dan fundamental,
plus area beli, stop loss, target, dan jumlah saham maksimal berdasarkan modal dan batas rugi.

- `analisa.py` membuat `docs/index.html` (GitHub Pages, folder `/docs`).
- `saham_us.txt` daftar saham yang dianalisa, bebas diedit.
- Jalan otomatis hari kerja lewat GitHub Actions (`.github/workflows/harian.yml`).

Bukan saran investasi.

## Saham di bawah 15 dolar (Spekulatif)

`saham_us.txt` punya bagian saham murah (BYND, FCEL, PLUG, dan lain-lain). Saham yang harganya di bawah 15 dolar ditandai ⚠️ Spekulatif di halaman dan bisa disembunyiin lewat filter. Rumus skornya sama dengan saham lain. Rekam jejak punya tabel "Saham spekulatif vs bukan".

## Catatan valuasi (Murah / Wajar / Mahal)

Tiap saham dapat catatan valuasi. Ini **catatan aja, gak ngubah skor atau rekomendasi**.

- PER (atau P/S kalau labanya belum positif) dan PBV dibanding median saham satu sektor (sektor Yahoo) di daftar. Di bawah 0,75x = murah, di atas 1,33x = mahal.
- Target rata-rata analis dari Yahoo (minimal 3 analis) dibanding rata-rata semua saham di daftar. Target lebih dari +100% dianggap basi.
- Saham yang laporan keuangannya bukan dalam dolar (NIO, VALE, ITUB, ABEV, dan lain-lain): P/S dan PBV gak dipakai.
- Rekam jejak punya tabel "Hasil per catatan valuasi" buat ngecek catatan ini beneran berguna atau gak.
