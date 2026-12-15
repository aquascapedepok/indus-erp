# Cover Gumroad IndusERP — Instruksi Unggah

Disiapkan Dadang, 16 Desember 2026, dari demo versi `main` terbaru
(setelah PR #1 perbaikan realisme demo tergabung).

## File di folder ini

- `cover-induserp.png` — cover utama baru, 1280×720.
- `shots/` — tangkapan layar pendukung dari demo terbaru:
  OEE Overview, Plant Machine Floorplan (14 mesin), dan kanban SPK.

## Langkah unggah ke Gumroad

1. Masuk ke Gumroad toko **aquascape4**, buka produk
   **IndusERP — Industrial & Manufacturing ERP Dashboard Template**
   (https://aquascape4.gumroad.com/l/induserp-manufacturing-erp-dashboard).
2. Ganti cover utama (thumbnail pertama) dengan `cover-induserp.png`.
   Cover baru menampilkan OEE Overview utuh (gauge 80,3%, breakdown
   Availability/Performance/Quality, grafik tren) dengan pita judul di atas.
3. Bila carousel produk diperbarui, gunakan tangkapan layar di `shots/`
   sebagai gambar pendukung (urutan saran: OEE Overview → Floorplan →
   kanban SPK).
4. Perbarui ZIP produk dari branch `main` terbaru repo ini bila ZIP lama
   masih versi sebelum perbaikan demo (badge OEE jujur, label shift
   mengikuti jam, floorplan 14 mesin, kanban SPK 12 kartu).
5. Pastikan tautan live demo https://aquascapedepok.github.io/indus-erp/
   tampil menonjol di deskripsi produk.

Catatan: cover ini dibuat dari tangkapan layar demo asli (bukan gambar AI).
Branch `assets/gumroad-covers` hanya untuk aset; jangan digabung ke `main`.
