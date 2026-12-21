# Dokumentasi Pengembangan SimpanAja

**SimpanAja** adalah platform penitipan barang khusus penghuni kost berbasis web yang menghubungkan **Pelanggan** (mahasiswa/pekerja perantau penghuni kost) dengan **Penyedia Tempat** (pemilik kost/ruang kosong terverifikasi) dengan mekanisme **Non Door-to-Door (Antar-Ambil Mandiri)**, **Escrow Pembayaran**, serta **Verifikasi Identitas (KTP/KTM)**.

Dokumentasi ini disusun berdasarkan dokumen desain `Stefani Amelia Daviera_PROJECT#5.pdf` (Program Studi Informatika, Universitas Telkom, 2026) dan dipetakan ke rencana pengembangan aplikasi pada repositori **Hanami** (`simpan_aja`).

---

## Daftar Isi Dokumentasi

1. **[01. Use Case Diagram & Skenario Desain](01-use-case-dan-skenario.md)**
   - Daftar aktor (`Pelanggan`, `Penyedia Tempat`, `Admin`)
   - Penjelasan lengkap 16 Use Case (`UC01`–`UC16`) beserta relasi `<<include>>` dan `<<extend>>`
   - Use Case Scenario Versi Desain untuk **UC09: Reservasi Penitipan** (Prekondisi, Alur Utama 1–9, Alur Alternatif 5a.1–5a.4, Postkondisi)
2. **[02. Desain UI, Wireframe & Objek UI](02-desain-ui-dan-objek-ui.md)**
   - Penjelasan 5 halaman utama (`P001`/`W-01` s.d. `P005`/`W-05`)
   - Tabel lengkap Objek UI (`UI-P001-01` s.d. `UI-P005-05`)
   - Aturan perhitungan harga otomatis, filter/sortir, dan perilaku Alur Alternatif 5a
3. **[03. Arsitektur Objek (BCE) & Model Data](03-arsitektur-objek-dan-entitas.md)**
   - Identifikasi 17 Object: **6 Boundary**, **4 Controller**, **7 Entity**
   - Rancangan skema data & relasi antar entitas
   - Alur status pemesanan dan siklus dana *Escrow*
4. **[04. Panduan Pengembangan di Hanami](04-panduan-pengembangan-hanami.md)**
   - Pemetaan desain PDF ke struktur direktori Hanami (`app/actions`, `app/views`, `app/templates`, `app/relations`, `app/repos`, `app/structs`, `config/db/migrate`)
   - Rencana fase implementasi & pengujian (`spec/`)
5. **[05. Pembagian Issue Bertahap (Tim 2 Orang — shadcn/ui)](05-pembagian-issue-tim.md)**
   - 20 issue kecil & detail dibagi rata untuk **Dev A (Backend/DB/Operations)** dan **Dev B (Frontend/shadcn/ui/Views)** dalam 5 tahap paralel
   - Lengkap dengan checklist tugas, dependensi, dan *Acceptance Criteria*

---

## Ringkasan Kebutuhan Fungsional (FR) yang Tercatat di Desain

Berdasarkan dokumen dan wireframe, beberapa kode kebutuhan fungsional (*Functional Requirement*) yang dirujuk secara eksplisit meliputi:

| Kode FR | Keterangan pada Desain | Halaman Terkait |
| :--- | :--- | :--- |
| **FR-05** | Katalog ruang penyimpanan aktif, filter kuota tersedia, fasilitas (CCTV & rak kering), dan penerimaan elektronik | `P001` |
| **FR-06** | Input detail barang yang akan dititipkan (nama barang, perkiraan dimensi, jumlah unit, tambah banyak item) | `P003` |
| **FR-07** | Perhitungan otomatis ringkasan harga sewa (unit × durasi × tarif + biaya tambahan − diskon paket) | `P003` |
| **FR-08** | Pembayaran terintegrasi melalui Payment Gateway (QRIS, Virtual Account, E-Wallet) dengan sistem *Escrow* (dana ditahan sementara) | `P001`, `P004` |
| **FR-11** | Bukti foto fisik *Check-In* barang oleh Penyedia Tempat | `P001` |
| **FR-12** | Filter dan sortir katalog (urutkan jarak terdekat, harga, rating; saring rentang harga, rating ≥ 4.5, kuota, fasilitas) | `P001` |
| **FR-14** | Ketentuan perlindungan barang (dana ditahan sementara hingga masa penyimpanan selesai) | `P003` |
| **FR-18** | Rekomendasi otomatis penyedia tempat terbaik berdasarkan riwayat & lokasi terdekat (*Delighter*) | `P001` |

---

## Prinsip Bisnis Utama SimpanAja

1. **Verifikasi Identitas (KYC KTP/KTM):** Pelanggan dan Penyedia Tempat harus terverifikasi oleh Admin sebelum dapat melakukan atau menerima reservasi.
2. **Non Door-to-Door (Antar-Ambil Mandiri):** Pelanggan mengantarkan dan mengambil barang secara mandiri ke lokasi Penyedia Tempat sesuai perkiraan jam yang diinputkan.
3. **Sistem Escrow (Penahanan Dana Sementara):** Dana pembayaran dari Pelanggan ditahan oleh sistem dan baru diteruskan ke rekening Penyedia Tempat setelah masa penyimpanan selesai.
4. **Perlindungan Pembatalan (Refund 100%):** Jika Penyedia Tempat membatalkan pesanan, sistem otomatis melakukan pengembalian dana penuh dan mempermudah Pelanggan mencari penyedia lain dengan mengecualikan penyedia yang membatalkan tersebut.
