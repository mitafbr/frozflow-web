<p align="center">
  <img src="gambar/laptop-00-login.jpg" alt="Halaman masuk FrozFlow" width="100%">
</p>

<h1 align="center">FrozFlow</h1>

<p align="center">
  Sistem pemesanan barang frozen food ke supplier untuk empat toko, lengkap dengan peta kota 3D.<br>
  <a href="https://frozflow.vercel.app"><b>Buka web: frozflow.vercel.app</b></a>
</p>

---

## Tentang

FrozFlow membantu pemilik jaringan toko frozen food memesan barang ke banyak supplier dan
mengirimkannya langsung ke empat cabang: **Pedurungan, Ngaliyan, Genuk, dan Simpang 5**.
Setiap pesanan mencatat lima hal penting:

1. Barang dan jumlahnya
2. Toko tujuan pengiriman
3. Tanggal dan jam barang datang
4. Jumlah tagihan
5. Jatuh tempo pembayaran (14 hari setelah tagihan)

Dibuat sebagai proyek mata kuliah **Rekayasa Perangkat Lunak**.

> Repositori ini hanya etalase proyek. Kode sumber disimpan di repositori privat.

## Fitur

- **Peta Cabang 3D**: kota mini dengan gudang supplier, keempat toko, dan kendaraan yang bergerak. Ringkasan kiriman dan tagihan jatuh tempo tampil di sampingnya.
- **Pesanan bertahap**: satu pesanan bisa berisi banyak barang, dan setiap barang dibagi ke beberapa toko dengan jadwal datang masing-masing.
- **Persetujuan pemilik**: pesanan baru diajukan dulu dan baru dikirim setelah disetujui.
- **Kedatangan barang**: kepala toko mencatat barang yang datang, termasuk kiriman yang datang sebagian.
- **Tagihan dan pembayaran**: satu pesanan bisa punya beberapa tagihan, dibayar bertahap, dengan pengingat jatuh tempo.
- **Laporan**: rekap pesanan dan hutang, bisa dicetak atau diunduh sebagai CSV.
- **Hak akses per peran**: Pemilik, Admin Pembelian, Keuangan, dan Kepala Toko hanya melihat menu yang menjadi tugasnya.
- **Masuk dengan Google** untuk email yang sudah didaftarkan pemilik.
- Tampilan rapi di laptop maupun HP.

## Tampilan

| Peta Cabang | Detail pesanan |
|---|---|
| ![Peta Cabang](gambar/laptop-01-peta-cabang.jpg) | ![Detail pesanan](gambar/laptop-03-detail-pesanan-papan-tulis.jpg) |

| Membuat pesanan | Kedatangan barang di toko |
|---|---|
| ![Membuat pesanan](gambar/laptop-05b-buat-pesanan-terisi.jpg) | ![Kedatangan barang](gambar/laptop-06-kedatangan-kepala-toko.jpg) |

| Tagihan dan pembayaran | Di HP |
|---|---|
| ![Tagihan](gambar/laptop-07b-detail-tagihan.jpg) | <img src="gambar/hp-01-peta-cabang.jpg" width="48%"> <img src="gambar/hp-06-kedatangan-kepala-toko.jpg" width="48%"> |

## Alur kerja

```
Admin Pembelian membuat pesanan
        ↓
Pemilik menyetujui
        ↓
Kepala Toko mencatat barang datang (boleh bertahap)
        ↓
Keuangan membuat tagihan → jatuh tempo 14 hari → mencatat pembayaran
```

## Teknologi

| Bagian | Yang dipakai |
|---|---|
| Aplikasi | Laravel 13, PHP 8.3 |
| Database | PostgreSQL (Supabase) |
| Peta 3D | Three.js, model 3D dari Blender |
| Hosting | Vercel (container) |
| Pengujian | PHPUnit, 31 tes otomatis |
