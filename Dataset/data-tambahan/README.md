# Dataset Tambahan (dibuat manual)

Dua file ini dirakit manual karena tidak tersedia sebagai CSV unduhan publik.
Gunakan untuk chart #2 (LFP vs NMC) dan chart #4 (model EV Indonesia).

---

## 1. lfp-vs-nmc-global.csv
Pangsa global penyebaran (deployment) baterai EV menurut kimia:
- `LFP_share_pct`  : pangsa baterai LFP (tanpa nikel)
- `Nickel_based_share_pct` : pangsa baterai berbasis nikel (NMC + NCA)

**SIFAT ANGKA: perkiraan/dibulatkan** untuk visualisasi, dikompilasi dari
pelaporan IEA. Bukan angka presisi resmi — aman dikutip sebagai "perkiraan".
Insight utama: LFP menyalip baterai berbasis nikel (>50%) pada 2025,
naik dari <10% pada 2020.

Sumber: IEA, Global EV Outlook 2025 – Electric vehicle batteries.
https://www.iea.org/reports/global-ev-outlook-2025/electric-vehicle-batteries

---

## 2. model-ev-indonesia-2024.csv
10 mobil listrik (BEV) terlaris di Indonesia tahun 2024 + jenis baterainya.
- `Units_2024`  : penjualan wholesales 2024 (data Gaikindo)
- `Battery_Type`: kimia katoda sesuai spesifikasi pabrikan
- `Uses_Nickel` : Yes hanya untuk NMC

**SIFAT ANGKA: unit penjualan = data Gaikindo (akurat).**
Jenis baterai = spesifikasi resmi model. (Catatan: MG 4 EV varian Indonesia = LFP.)

Insight utama: dari 10 terlaris, hanya 2 model Hyundai (NMC/nikel).
~92% unit terjual = LFP (tanpa nikel sama sekali).

Total BEV Indonesia 2024 = 43.188 unit (naik 153% dari 2023).

Sumber: Gaikindo, via Bisnis.com & Kompas Otomotif (Jan 2025).
https://otomotif.bisnis.com/read/20250115/46/1831818/10-mobil-listrik-terlaris-2024-byd-m6-juara-wuling-binguo-ev-mengekor
