# Rencana Web Tata Sistem

Tanggal: 28 Nov 2026
Status: RENCANA (belum dibangun, scaffold kerangka sudah ada di `web/`)

## 1. Tujuan
One-pager company profile + penawaran jasa Tata Sistem (by PT Rubi Artha Nusantara).
Bahasa Indonesia, mobile-first.

## 2. Struktur halaman
- Hero: logo + tagline + CTA konsultasi WA
- Layanan: 3 paket (Setup VPS, Gateway Hermes WA/Telegram, Automasi AI + maintenance)
- Cara kerja: 4 langkah (diskusi → setup → uji → serah terima + maintenance)
- Harga: setup sekali + bulanan (IDR, QRIS/transfer)
- Portofolio: RBN Finance, Rekap KBS Otomatis, DapurTata (data klien dianonimkan)
- FAQ + footer legal PT Rubi Artha Nusantara

## 3. Tech stack (keputusan owner)
- Next.js (App Router, TypeScript) + `output: export` (statis, diserve Caddy tanpa Node runtime)
- Tailwind CSS
- Three.js — hanya di hero (motif kawung partikel, ringan, non-blocking di HP)
- Lucide icons (tanpa emoji)
- Form kontak = link WA (tanpa backend tahap 1)

## 4. Brand
- Logo: `logo/tata-logo-sogan.png`, `logo/tata-logo-navy.png`, `tata-logo.svg`
- Palet final: sogan `#2B1D16` + putih `#FFFFFF` + ruby `#C1123B` (nude navy)
- Font: geometric sans (menyesuaikan wordmark logo)

## 5. Hosting
- Draf/review: staging (pola `staging.revbuminusantara.biz.id/<subpath>`, port lokal + systemd service)
- Produksi: domain sendiri (misal `tatasistem.id`) + Caddy + HTTPS otomatis
- Catatan: perubahan Caddy runtime hilang saat restart service — permanenkan via sudo tulis Caddyfile

## 6. Tahap
1. [ ] Owner: kunci domain + siapkan copywriting harga/paket final
2. [ ] Bangun one-pager di staging (konten + hero Three.js + Lucide)
3. [ ] Review owner → revisi
4. [ ] Go-live domain + HTTPS

## 7. Batasan / catatan
- Tanpa kartu kredit: semua bayar pakai QRIS/transfer/bank (domain, dll.)
- Jangan commit secret (API key) ke repo web
- Build Next.js di VPS 4 core: alokasikan waktu ±5–10 menit
