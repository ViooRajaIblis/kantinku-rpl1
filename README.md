# kantinku-rpl1

Aplikasi mini kasir dan pemesanan kantin kampus sebagai Tugas Akhir mata kuliah **Rekayasa Perangkat Lunak** di Bisa AI.

## Ringkasan Proyek
- **Tujuan:** Memvalidasi stok menu, menghitung total bayar dengan strategi diskon yang dapat diganti, dan menampilkan riwayat pesanan 30 hari terakhir.
- **Bahasa & Pengujian:** Python (`pytest`) dengan CI otomatis melalui GitHub Actions.

## Kebutuhan & User Story (INVEST)
| ID | Peran | Kebutuhan / Skenario | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| US-01 | Mahasiswa | Membuat pesanan menu dengan validasi stok | Jika stok cukup, stok berkurang dan pesanan tersimpan; jika kurang, muncul `ValueError`. |
| US-02 | Penjual | Menerapkan aturan diskon dinamis | `DiscountPolicy` dapat diganti (`NoDiscount`, `PercentageDiscount`) tanpa mengubah `CheckoutService`. |
| US-03 | Mahasiswa | Melihat riwayat pesanan 30 hari terakhir | Daftar pesanan tersaring sesuai batas waktu 30 hari. |

## Desain & Prinsip SOLID
- **SRP (`CheckoutService`):** Fokus pada orkestrasi alur *checkout* dan penyaringan riwayat.
- **OCP (`DiscountPolicy`):** Menambah jenis diskon baru cukup dengan membuat kelas baru tanpa memodifikasi `CheckoutService`.
- **ISP (`MenuProvider`, `OrderWriter`, `OrderReader`):** Kontrak penyimpanan dipisah sesuai kebutuhan baca/tulis.
- **DIP:** `CheckoutService` bergantung pada abstraksi *interface*, bukan implementasi langsung `InMemoryStore`.

## Alur Git & CI
- Branch fitur (`feat/docs-and-pr`) → Pull Request ke `main` → GitHub Actions (`pytest -v`) → Merge.
- Tautan repositori: `https://github.com/<username>/kantinku-rpl1`
- Tautan PR yang di-merge: *(tempel link PR kamu di sini)*

## Menjalankan Unit Test
```bash
PYTHONPATH=. pytest -v
