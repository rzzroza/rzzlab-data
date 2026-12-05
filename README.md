# rzzlab-data

Repositori data publik untuk **rzzlab.xyz**. File `data/signals.json` adalah
sumber kebenaran (single source of truth) untuk daftar sinyal, status TP/SL,
dan histori sinyal. Aplikasi tidak lagi memakai Supabase.

## Kenapa repo terpisah?

- Kode aplikasi dan data punya siklus rilis berbeda. Data bisa berubah tiap
  15 menit tanpa memicu build/deploy Vercel.
- Setiap perubahan data tercatat sebagai commit Git, sehingga mudah diaudit,
  di-rollback, dan dibandingkan.
- Situs hanya perlu membaca file publik; tidak ada service key atau kredensial
  database yang ditanam di Vercel.
- `GITHUB_TOKEN` bawaan Actions hanya dipakai untuk menulis ke repo data ini.
  Checkout kode dari repo website privat memakai secret terpisah dengan akses
  baca saja.

## Struktur

```text
data/signals.json          # snapshot seluruh sinyal
.github/workflows/update-signals.yml
```

Bentuk file:

```json
{
  "version": 1,
  "updatedAt": "2026-12-03T15:02:24.420Z",
  "signals": [
    {
      "id": "btc-long-001",
      "symbol": "BTC",
      "direction": "LONG",
      "entry": 65000,
      "stopLoss": 63375,
      "takeProfit": [69062.5, 71093.75, 73125],
      "riskReward": 2.5,
      "confidence": 82,
      "timeframe": "4H",
      "status": "active",
      "createdAt": "2026-11-28T08:00:00.000Z",
      "factors": [],
      "summary": "..."
    }
  ]
}
```

`status` hanya boleh `active`, `hit_tp`, `hit_sl`, atau `expired`. Sinyal
`active` wajib punya minimal satu level take-profit. ID sinyal harus unik.
Validasi lengkap ada di `src/lib/signals-schema.ts` pada repo
`rzzroza/rzzlab-website` dan dijalankan sebelum setiap penulisan.

Field `winRate` pada snapshot lama dipertahankan demi kompatibilitas baca/tulis;
bukan probabilitas terkalibrasi dan tidak lagi diisi oleh pipeline untuk sinyal baru.

## Siapa yang menulis?

Hanya workflow `.github/workflows/update-signals.yml`:

| Jadwal | Pekerjaan | Efek |
| --- | --- | --- |
| Setiap 15 menit | `job:update-status` | Menutup sinyal aktif berdasarkan pemeriksaan harga spot TP1/SL; bukan rekonstruksi candle. |
| Setiap 6 jam | `job:pipeline` | Menghitung kandidat baru dalam mode dry-run; tidak menulis data. |
| Manual | `job:update-status` atau `job:pipeline` | `job:pipeline` tetap dry-run. Publikasi dinonaktifkan sampai gate entry berbasis bukti dan freshness divalidasi; skor konfluensi lama bukan syarat publish. |

Workflow akan checkout kode privat `rzzroza/rzzlab-website` ke `app/`, checkout
repo ini ke `data/`, lalu menjalankan job dengan `SIGNALS_DATA_FILE` menunjuk ke
`data/data/signals.json`. Commit dan push hanya dilakukan bila isi file benar-
benar berubah.

### Secret yang dibutuhkan

Tambahkan secret `WEBSITE_REPO_READ_TOKEN` di **Settings → Secrets and variables
→ Actions** pada repo ini. Gunakan fine-grained personal access token dengan
resource owner `rzzroza`, akses hanya ke repo privat `rzzroza/rzzlab-website`,
dan permission **Contents: Read-only**. Workflow memeriksa keberadaan secret
sebelum checkout dan memakai token hanya untuk langkah checkout. Jangan tempel
token di chat, commit, file workflow, atau konfigurasi publik. Atur tanggal
kedaluwarsa yang sesuai dan rotasi token melalui GitHub bila perlu.

## Siapa yang membaca?

Situs membaca:

```text
https://raw.githubusercontent.com/rzzroza/rzzlab-data/main/data/signals.json
```

Pembacaan publik tidak memakai token. Jika file tidak tersedia atau tidak
valid, situs menampilkan status "data tidak tersedia" dan tidak diam-diam
mengganti data dengan mock.

## Menjalankan job secara lokal

Dari repo aplikasi:

```bash
npm ci
SIGNALS_DATA_FILE=/path/ke/rzzlab-data/data/signals.json npm run job:update-status
SIGNALS_DATA_FILE=/path/ke/rzzlab-data/data/signals.json npm run job:pipeline
```

Untuk menulis langsung lewat GitHub Contents API (opsional, hanya untuk
operator), set `GITHUB_DATA_TOKEN` dengan akses `contents:write` ke repo ini.
Jangan menaruh token di repo ini atau di environment publik Vercel.

## Batasan yang perlu diketahui

- **Cache CDN GitHub:** `raw.githubusercontent.com` bisa menyajikan versi
  lama beberapa menit setelah commit. `revalidate: 30` di Next.js tidak
  memaksa CDN GitHub membersihkan cache. Perubahan biasanya terlihat dalam
  1–5 menit.
- **Penjadwalan Actions tidak real-time:** jadwal bisa terlambat beberapa
  menit saat antrean ramai; tidak cocok untuk eksekusi trading otomatis.
- **Workflow otomatis nonaktif setelah 60 hari tanpa aktivitas repo.** Buka
  tab Actions lalu jalankan `workflow_dispatch` untuk mengaktifkan kembali.
- **Kuota Actions:** repo publik memakai runner gratis tanpa batas menit,
  tetapi tetap ada batas concurrency dan antrean.
- **Repo publik:** semua isi file terlihat publik. Jangan pernah menambahkan
  API key, token, alamat wallet, atau data pribadi ke file ini.
- **Satu penulis:** jangan edit `data/signals.json` langsung dari dua tempat
  bersamaan. Workflow memakai concurrency group agar job tidak tumpang
  tindih, tetapi edit manual bisa memicu konflik push.
- **Ukuran repo:** setiap commit menyimpan snapshot penuh. Dengan 8–100
  sinyal, ukuran masih kecil. Jika histori menjadi besar, arsipkan sinyal
  lama ke `data/archive/` dan pertahankan hanya sinyal aktif/terbaru.
- **Rollback:** karena data berversi, commit terakhir bisa di-revert lewat
  GitHub. Pastikan format tetap valid agar situs tidak menampilkan status
  "data tidak tersedia".
