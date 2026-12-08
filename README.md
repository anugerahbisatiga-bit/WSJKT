# Landing Page — Private Workshop AI untuk Bisnis dan Marketing

Landing page satu halaman (Next.js App Router + TypeScript + Tailwind CSS) untuk penjualan tiket workshop bersama Mas_Gum_Ai. Tanpa backend, pendaftaran diteruskan ke WhatsApp Admin.

## Mengubah pengaturan (`src/config.ts`)

| Yang ingin diubah | Variabel |
| --- | --- |
| Nomor WhatsApp Admin (format internasional, tanpa `+`) | `WA_NUMBER` |
| Nomor WA yang ditampilkan di halaman | `WA_DISPLAY` |
| Harga normal / harga promo (angka, tanpa titik) | `HARGA_NORMAL`, `HARGA_PROMO` |
| Tanggal sesi | `TANGGAL` (ubah juga kunci di `SISA_KURSI`) |
| Sisa kursi per tanggal (isi `0` untuk menandai **Penuh**) | `SISA_KURSI` |
| Jam & lokasi | `JAM`, `LOKASI`, `LOKASI_SINGKAT`, `MAPS_URL` |

Contoh setelah 3 peserta tanggal 19 sudah bayar:

```ts
export const SISA_KURSI = {
  "19 Desember 2026": 7,
  "20 Desember 2026": 10,
}
```

Simpan, commit, dan push. Vercel akan otomatis deploy ulang.

Teks halaman (judul, FAQ, dsb.) ada di `src/content.ts`.

## Foto

Taruh file berikut di folder `public/`:

- `public/mas-gum.png` — foto Mas Gum (juga dipakai sebagai gambar preview saat link dibagikan)
- `public/suasana-workshop.png` — kolase suasana workshop

Selama file belum ada, halaman menampilkan placeholder dan tidak error.

## Tracking (opsional)

Isi environment variable di Vercel (Project → Settings → Environment Variables), lalu redeploy:

- `NEXT_PUBLIC_META_PIXEL_ID` — ID Meta Pixel (angka)
- `NEXT_PUBLIC_GA_ID` — ID Google Analytics 4 (`G-XXXXXXX`)
- `NEXT_PUBLIC_SITE_URL` — (opsional) domain final, misalnya `https://workshop.masgum.ai`

Jika kosong, script tidak dimuat. Saat form dikirim, event `Lead` (Pixel) dan `generate_lead` (GA) tercatat.

## Menjalankan lokal

```bash
pnpm install   # atau npm install
pnpm dev       # http://localhost:3000
pnpm build     # cek build produksi
```

## Deploy ke Vercel

1. Push project ini ke repository GitHub.
2. Buka [vercel.com/new](https://vercel.com/new) dan import repository tersebut.
3. Klik **Deploy**. Tidak ada environment variable yang wajib.
