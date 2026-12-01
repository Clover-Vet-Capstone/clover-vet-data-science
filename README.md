# Clover Vet — Data Science Specialist

Repository ini berisi hasil pekerjaan **Data Science** pada proyek capstone **Peningkatan Efisiensi Booking dan Pengelolaan Data Pasien Clover Vet Pamulang** (Tim **A26-CS123**).

---

## Ringkasan Proyek

Clover Vet Pamulang adalah klinik hewan yang mulai beroperasi pada awal Oktober 2026. Berdasarkan wawancara dengan Drh. Indra Permana pada 9 Oktober 2026, pencatatan booking dan data pasien saat ini masih berjalan melalui dua alur terpisah (WhatsApp–Google Form yang diinput ulang ke petclinic.id, serta pencatatan manual untuk pasien *walk-in*).

Pada tahap analisis dan perencanaan awal ini, tim Data Science bertugas memastikan kesiapan struktur data, kualitas data, aturan validasi jadwal, serta kesiapan dataset *intent* untuk mendukung perancangan prototipe chatbot booking dan dashboard admin.

> **Catatan Keterbatasan Data:** Seluruh data booking pada repositori ini merupakan **data simulasi (*dummy*)** yang disusun berdasarkan struktur Google Form Clover Vet karena tim tidak memiliki akses ke data konsumen asli. Masalah kualitas data sengaja dimasukkan untuk menguji proses pembersihan dan validasi sistem, sehingga angka yang dihasilkan tidak menggambarkan kondisi operasional aktual Clover Vet Pamulang.

---

## Pertanyaan Bisnis

1. **Kualitas Data & Validasi Input:** Field mana saja pada 600 baris dataset simulasi *booking* Clover Vet periode Oktober–November 2026 yang memiliki persentase *missing values*, duplikasi, dan inkonsistensi format tertinggi sebagai dasar penyusunan *data dictionary* dan aturan validasi sistem?
2. **Validasi Aturan Jadwal:** Berapa persentase *booking* aktif pada dataset simulasi Clover Vet periode Oktober–November 2026 yang jatuh pada hari Rabu (jadwal libur drh. Indra), berada di luar interval 30 menit, atau berbagi slot tanggal-jam yang sama sebagai acuan aturan pengecekan ketersediaan jadwal?
3. **Kesiapan Dataset Intent:** Bagaimana persentase distribusi kelas dan variasi gaya bahasa pada 8 kategori *intent* dalam 704 baris dataset percakapan tahap persiapan MVP periode Oktober–November 2026 untuk memastikan kesiapan data sebelum pelatihan model chatbot?

---

## Isi Repositori & Deliverables

| File | Deskripsi |
| :--- | :--- |
| `Clover_Vet_Data_Analysis.ipynb` | Notebook analisis lengkap: *Data Wrangling* (Gathering, Assessing, Cleaning), EDA, Visualisasi 3 Pertanyaan Bisnis, serta *Conclusion & Recommendation*. |
| `clover_vet_booking_raw.csv` | Dataset simulasi booking mentah (600 baris, 15 kolom) yang memuat kasus uji masalah kualitas data. |
| `clover_vet_booking_clean.csv` / `.xlsx` | Dataset booking hasil pembersihan dan validasi (578 baris, 18 kolom). |
| `dataset_intent_clover_vet_synthetic.csv` | Dataset percakapan *intent* sintetis (704 baris, 8 kategori *intent*). |
| `clover_vet_data_dictionary.xlsx` | Kamus data dataset booking (Raw & Clean), daftar kategori/status valid, serta log 62 catatan masalah data. |
| `data_dictionary_services.xlsx` | Draf kamus data pemetaan katalog layanan (85 item layanan, termasuk 4 item yang menunggu konfirmasi harga). |
| `Laporan_Analisis_Data_Science_Clover_Vet.docx` | Dokumen laporan analisis, peran data, asumsi sementara, dan rekomendasi untuk tim sistem. |

---

## Proses Analisis

1. **Data Wrangling (Booking):**
   - **Gathering:** Memuat 600 baris data mentah dengan menjaga format string pada nomor HP.
   - **Assessing:** Mengidentifikasi *missing values*, duplikasi (baik dengan `booking_id` sama maupun berbeda), tanggal/jam tidak valid, nomor HP pendek, variasi format, serta *typo* kategori.
   - **Cleaning:** Menghapus 22 baris bermasalah (8 duplikat, 8 data wajib kosong, 2 tanggal tidak valid, 2 jam tidak valid, 2 no HP < 10 digit) menjadi **578 baris bersih**, menyeragamkan format nomor HP (`62...`, 10–15 digit) dan tanggal (`YYYY-MM-DD`), mengonversi umur ke satuan bulan, serta memberi penanda `jam_sesuai_interval` dan `umur_perlu_verifikasi`.
2. **Exploratory Data Analysis (EDA):** Eksplorasi statistik deskriptif, distribusi umur hewan, komposisi jenis hewan, sebaran booking per hari, dan distribusi 10 jenis layanan.
3. **Visualization & Explanatory Analysis:** Visualisasi grafik batang, *pie chart*, dan distribusi kelas/variasi bahasa untuk menjawab 3 Pertanyaan Bisnis secara langsung.

---

## Ringkasan Insight

- **Kualitas Data Booking (Pertanyaan 1):** Dari 600 baris mentah, kolom dengan data kosong tertinggi adalah `notes` (146 baris / 24,33%, opsional), diikuti kolom krusial `no_hp` (4 baris / 0,67%), serta `nama_owner`, `ras_hewan`, `umur`, dan `jam_kedatangan` (masing-masing 2 baris / 0,33%). Selain itu ditemukan 8 baris duplikat, 279 jam di luar kelipatan 30 menit, variasi format nomor HP/tanggal, dan *typo* kategori.
- **Validasi Aturan Jadwal (Pertanyaan 2):** Dari 530 *booking* aktif (setelah mengeluarkan 48 *booking* `dibatalkan`), terdapat **4,72% (25 *booking*)** layanan dokter pada hari Rabu (diasumsikan 4 dari 10 layanan membutuhkan dokter), **29,62% (157 baris pada 70 slot)** yang berbagi tanggal-jam yang sama, serta 271 baris di luar interval 30 menit. Karena klinik saat ini memiliki **2 dokter aktif** (tetap ada dokter yang bertugas pada hari Rabu) dan berencana menambah menjadi **3 dokter**, jadwal tidak perlu diblokir kaku per hari melainkan diatur secara dinamis.
- **Kesiapan Dataset Intent (Pertanyaan 3):** Seluruh 704 baris bersih dari *missing values*, duplikasi, maupun konflik label, dengan distribusi seimbang sempurna pada 8 kategori *intent* (**88 data / 12,5% per kelas**) dan didominasi gaya bahasa `informal` (**289 data / 41,05%**).

---

## Rekomendasi untuk Tim Sistem

1. **Backend — Alda (FS-1):** Terapkan validasi ketat untuk *field* wajib (nama pemilik, nomor HP awalan `62`, tanggal ISO, jam kelipatan 30 menit), pencegahan duplikasi, serta pengecekan ketersediaan slot secara dinamis agar kapasitas mudah disesuaikan dengan jumlah dokter yang bertugas (2 dokter saat ini maupun 3 dokter di masa depan).
2. **Data & Model Intent — Bening (DS) & Hanna (AE-1):** Lanjutkan pembagian data latih dan uji menggunakan *stratified split* agar proporsi 8 kelas terjaga, pastikan tidak ada irisan teks (*data leakage*), dan siapkan skenario uji terpisah untuk mengukur ketahanan model terhadap variasi bahasa baru.
3. **Chatbot & Dashboard Admin — Saphira (AE-2), Ironia (FS-2), & Putri (FS-3):** Arahkan alur *booking* chatbot agar meminta data wajib, menanyakan `notes` secara opsional, dan mengarahkan pilihan jam sesuai interval 30 menit tanpa memblokir hari tertentu secara kaku. Pada dashboard admin, tampilkan keterangan rapi saat `notes` kosong serta penanda visual untuk memantau kepadatan slot dan pembagian jadwal dokter.

---

## Cara Menjalankan Notebook

1. Pastikan Python 3.8+ sudah terpasang bersama library berikut:
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
   ```
2. Letakkan `clover_vet_booking_raw.csv` dan `dataset_intent_clover_vet_synthetic.csv` pada direktori yang sama dengan `Clover_Vet_Data_Analysis.ipynb`.
3. Buka notebook menggunakan Jupyter Notebook, VS Code, atau Google Colab lalu jalankan seluruh sel secara berurutan (*Run All*).
