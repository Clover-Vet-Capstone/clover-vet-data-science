# Clover Vet: Data Science

Repositori ini berisi seluruh hasil pekerjaan Data Science pada proyek Capstone Asah 2026, **Peningkatan Efisiensi Booking dan Pengelolaan Data Pasien Clover Vet Pamulang** (Tim A26-CS123, produk **Clovie**: WhatsApp AI Chatbot dan Dashboard Admin). Isinya mencakup persiapan dan validasi data, analisis untuk menjawab pertanyaan bisnis, dataset dan kamus data yang dipakai tim lain, katalog layanan dan harga untuk knowledge base chatbot, serta Dashboard Business Analytics.

## Daftar Isi

1. [Ringkasan Proyek](#1-ringkasan-proyek)
2. [Pertanyaan Bisnis](#2-pertanyaan-bisnis)
3. [Struktur Repositori](#3-struktur-repositori)
4. [Data yang Digunakan](#4-data-yang-digunakan)
5. [Proses Analisis](#5-proses-analisis)
6. [Ringkasan Insight](#6-ringkasan-insight)
7. [Katalog Layanan dan Harga](#7-katalog-layanan-dan-harga)
8. [Dashboard Business Analytics](#8-dashboard-business-analytics)
9. [Rekomendasi untuk Tim Lain](#9-rekomendasi-untuk-tim-lain)
10. [Cara Menjalankan](#10-cara-menjalankan)
11. [Tim dan Tautan Terkait](#11-tim-dan-tautan-terkait)

## 1. Ringkasan Proyek

Clover Vet Pamulang adalah klinik hewan yang mulai beroperasi pada awal Oktober 2026. Berdasarkan wawancara dengan Drh. Indra Permana pada 9 Oktober 2026, pencatatan booking dan data pasien berjalan melalui dua alur terpisah: pelanggan WhatsApp mengisi Google Form yang kemudian diinput ulang ke petclinic.id, sedangkan pelanggan walk-in dicatat secara manual oleh front desk.

Tim Data Science bertugas memastikan kesiapan struktur dan kualitas data, merumuskan aturan validasi jadwal, menilai kesiapan dataset intent untuk chatbot, menyediakan dataset, kamus data, dan katalog layanan bagi tim Full-Stack dan Gen AI, serta membangun dashboard analitik yang membantu pemilik klinik membaca pola booking.

> **Catatan keterbatasan data.** Seluruh data booking pada repositori ini adalah data simulasi (dummy) yang disusun berdasarkan struktur Google Form Clover Vet, karena tim tidak memiliki akses ke data booking pelanggan yang asli. Masalah kualitas data sengaja dimasukkan untuk menguji proses pembersihan dan validasi sistem, sehingga angka yang dihasilkan tidak menggambarkan kondisi operasional aktual Clover Vet Pamulang. Dataset intent sebagian besar bersifat sintetis (724 dari 800 baris) dengan tambahan 76 percakapan pelanggan nyata. Dampak operasional seperti penghematan waktu atau peningkatan booking belum dapat dinilai karena data operasional untuk mengukurnya belum tersedia.

## 2. Pertanyaan Bisnis

Notebook menjawab tiga pertanyaan bisnis yang disepakati bersama tim AI Engineer.

**Kualitas data dan validasi input.** Field mana saja pada 600 baris dataset simulasi booking Clover Vet periode Oktober sampai November 2026 yang memiliki persentase missing values, duplikasi, dan inkonsistensi format tertinggi sebagai dasar penyusunan data dictionary dan aturan validasi sistem?

**Validasi aturan jadwal.** Berapa persentase booking aktif pada dataset simulasi periode yang sama yang jatuh pada hari Rabu (jadwal libur drh. Indra), berada di luar interval 30 menit, atau berbagi slot tanggal-jam yang sama sebagai acuan aturan pengecekan ketersediaan jadwal?

**Kesiapan dataset intent.** Bagaimana persentase distribusi kelas dan variasi gaya bahasa pada 8 kategori intent dalam dataset percakapan tahap persiapan MVP, untuk memastikan kesiapan data sebelum pelatihan model chatbot?

Penyusunan katalog layanan dan harga (Bagian 7) dikerjakan sebagai pekerjaan tersendiri dan tidak termasuk dalam tiga pertanyaan di atas.

## 3. Struktur Repositori

```
clover-vet-data-science/
├── Notebook/
│   └── Clover_Vet_Data_Analysis.ipynb
├── dashboard/
│   ├── .streamlit/
│   ├── analysis/
│   ├── assets/
│   ├── components/
│   ├── data/
│   ├── outputs/
│   ├── API_INTEGRATION.md
│   ├── README.md
│   ├── app.py
│   ├── config.py
│   └── requirements.txt
├── data/
│   ├── clover_vet_booking_raw.csv
│   ├── clover_vet_booking_clean.csv
│   ├── clover_vet_booking_clean.xlsx
│   ├── dataset_intent_clover_vet_new.csv
│   ├── clover_vet_data_dictionary.xlsx
│   ├── clover_vet_services.json
│   ├── clover_vet_services_flat.csv
│   ├── data_dictionary_services.xlsx
│   └── Laporan_Analisis_Data_Science_Clover_Vet.docx
└── README.md
```

| Lokasi | Deskripsi |
| --- | --- |
| `Notebook/Clover_Vet_Data_Analysis.ipynb` | Notebook analisis lengkap: Data Wrangling (Gathering, Assessing, Cleaning), EDA, visualisasi untuk tiga pertanyaan bisnis, serta Conclusion & Recommendation |
| `data/clover_vet_booking_raw.csv` | Dataset simulasi booking mentah (600 baris, 15 kolom) yang memuat kasus uji masalah kualitas data |
| `data/clover_vet_booking_clean.csv` dan `.xlsx` | Dataset booking hasil pembersihan dan validasi (578 baris, 18 kolom). Berkas CSV juga menjadi sumber data Dashboard Business Analytics |
| `data/dataset_intent_clover_vet_new.csv` | Dataset percakapan untuk klasifikasi intent (800 baris, 8 kategori): 724 baris sintetis dan 76 percakapan pelanggan nyata |
| `data/clover_vet_data_dictionary.xlsx` | Kamus data dataset booking (Raw dan Clean), daftar kategori dan status valid, serta log 62 catatan masalah data |
| `data/clover_vet_services.json` dan `clover_vet_services_flat.csv` | Katalog layanan dan harga (86 item) dalam bentuk JSON bersarang dan CSV datar, sebagai knowledge base chatbot |
| `data/data_dictionary_services.xlsx` | Kamus data katalog layanan: kolom CSV, struktur JSON, daftar item perlu konfirmasi, dan catatan untuk tim Full-Stack |
| `data/Laporan_Analisis_Data_Science_Clover_Vet.docx` | Laporan analisis, peran data, asumsi, dan rekomendasi untuk tim sistem |
| `dashboard/` | Kode Dashboard Business Analytics (Streamlit), konfigurasi, dependensi, dan dokumentasi integrasi (`API_INTEGRATION.md`). Penjelasan rinci ada di `dashboard/README.md` |

## 4. Data yang Digunakan

| Dataset | Jenis | Sumber | Fungsi dalam proyek |
| --- | --- | --- | --- |
| Dataset booking | Dummy atau sintetis | Dibuat tim berdasarkan struktur Google Form Clover Vet (tim memperoleh izin melihat struktur dan kolomnya) | Analisis kualitas data dan aturan jadwal, pengujian validasi oleh tim Full-Stack dan Gen AI, serta sumber data Dashboard Business Analytics |
| Dataset intent | Campuran: 724 sintetis dan 76 percakapan pelanggan nyata | Dibuat bersama tim AE-1; percakapan nyata berasal dari Clover Vet dan digunakan dengan izin | Pelatihan dan evaluasi model klasifikasi intent pada chatbot |
| Informasi layanan dan harga | Primer UMKM dan publik | Katalog Instagram Clover Vet (@clover.vet) dan materi katalog yang diberikan langsung kepada tim Data Science | Referensi chatbot untuk menjawab pertanyaan layanan dan harga |

Setiap baris dataset intent diberi label sumber pada kolom `source_type` (`synthetic_generated` atau `real_customer_chat`). Kolom lainnya adalah `text`, `intent`, `scenario`, dan `variation_type`.

## 5. Proses Analisis

Pada tahap **Gathering**, tim memuat 600 baris data booking mentah dengan menjaga format string pada nomor HP. Tahap **Assessing** mengidentifikasi nilai kosong, duplikasi (dengan `booking_id` sama maupun berbeda), tanggal dan jam tidak valid, nomor HP pendek, variasi format, serta typo kategori.

Tahap **Cleaning** menghapus 22 baris bermasalah (8 duplikat, 8 data wajib kosong, 2 tanggal tidak valid, 2 jam tidak valid, dan 2 nomor HP kurang dari 10 digit) sehingga tersisa 578 baris. Pada tahap ini nomor HP diseragamkan (awalan 62, 10 sampai 15 digit), tanggal diseragamkan ke format YYYY-MM-DD, umur dikonversi ke satuan bulan, dan kategori diseragamkan. Jam yang valid secara format tidak dibulatkan, melainkan diberi penanda pada kolom `jam_sesuai_interval`, sedangkan data umur yang perlu diperiksa ditandai pada kolom `umur_perlu_verifikasi`.

**Exploratory Data Analysis** mencakup statistik deskriptif, distribusi umur hewan, komposisi jenis hewan, sebaran booking per hari, dan distribusi 10 jenis layanan. **Visualization & Explanatory Analysis** menjawab tiga pertanyaan bisnis melalui grafik batang, pie chart, serta distribusi kelas dan variasi bahasa.

## 6. Ringkasan Insight

**Kualitas data booking (Pertanyaan 1).** Dari 600 baris mentah, kolom dengan data kosong tertinggi adalah `notes` (146 baris atau 24,33%, bersifat opsional), diikuti kolom krusial `no_hp` (4 baris atau 0,67%), serta `nama_owner`, `ras_hewan`, `umur`, dan `jam_kedatangan` (masing-masing 2 baris atau 0,33%). Ditemukan pula 8 pasangan data duplikat, 279 jam kedatangan di luar kelipatan 30 menit, variasi format nomor HP dan tanggal, serta typo kategori.

**Validasi aturan jadwal (Pertanyaan 2).** Dari 530 booking aktif (setelah mengeluarkan 48 booking dibatalkan), terdapat 4,72% (25 booking) layanan dokter pada hari Rabu dengan asumsi 4 dari 10 layanan membutuhkan dokter, 29,62% (157 baris pada 70 slot) yang berbagi tanggal dan jam yang sama, serta 271 baris di luar interval 30 menit. Karena klinik saat ini memiliki dua dokter (tetap ada dokter yang bertugas pada hari Rabu) dan berencana menambah menjadi tiga, jadwal tidak perlu diblokir secara kaku per hari, melainkan diatur secara dinamis. Persentase slot yang sama bukan tingkat konflik, karena kapasitas bergantung pada jumlah dokter, ruang, dan durasi treatment.

**Kesiapan dataset intent (Pertanyaan 3).** Dataset berisi 800 baris dengan 8 kategori. Jumlah data per kategori berkisar dari 89 (`darurat`) sampai 105 (`di_luar_konteks`), sehingga distribusi kelas relatif seimbang. Tidak ditemukan nilai kosong, duplikasi, maupun konflik label. Gaya bahasa didominasi `informal` (298 data atau 37,25%) dan `formal` (152 data atau 19,00%). Karena 90,50% datanya sintetis, model tetap perlu diuji pada variasi bahasa baru.

**Pola pada data bersih (data simulasi).** Dari 578 baris, layanan terbanyak adalah Vaksinasi & Pengobatan (169 booking, 29,24%), hari kunjungan terbanyak adalah Sabtu (147 booking), dan hewan yang paling banyak dibawa adalah kucing (325 booking) diikuti anjing (209 booking). Pola ini berasal dari data simulasi sehingga tidak boleh dibaca sebagai pola kunjungan yang sebenarnya.

## 7. Katalog Layanan dan Harga

Katalog layanan Clover Vet disusun menjadi **86 item** dalam 23 grup dan 15 kategori, tersedia dalam bentuk JSON bersarang (`clover_vet_services.json`) dan CSV datar (`clover_vet_services_flat.csv`, 25 kolom). Dari 86 item, 81 berstatus terkonfirmasi dan 5 masih perlu konfirmasi (`show_price = False`), sehingga harganya tidak boleh ditampilkan sebagai harga aktif sebelum dikonfirmasi klinik.

Kolom `service_id` (SVC-001 sampai SVC-086) pada CSV dijadikan kunci tunggal, karena nomor `id` pada JSON hanya sama dengan `service_id` untuk sebagian baris. JSON juga memuat aturan chatbot (dental scaling dan injeksi tidak ditampilkan, rawat inap dan pet hotel per malam, jasa kateter dibedakan dari barang kateter) serta promo tingkat klinik. Kolom `requires_doctor_consultation` merupakan asumsi tim dan perlu dikonfirmasi sebelum dijadikan aturan bisnis. Penjelasan lengkap tersedia di `data/data_dictionary_services.xlsx`.

## 8. Dashboard Business Analytics

Dashboard Streamlit ini membantu pemilik dan manajer klinik memantau data booking. Dashboard membaca data dari berkas CSV yang diunggah pengguna (`clover_vet_booking_clean.csv`) melalui menu *Perbarui data (unggah CSV)* dan tidak terhubung langsung ke database backend. Tampilannya memuat label *Data simulasi* agar angkanya tidak dibaca sebagai catatan booking aktual Clover Vet.

Halaman utama memuat lima indikator (total booking, selesai, dikonfirmasi, menunggu, dan dibatalkan) serta empat tab: **Ringkasan** (termasuk tren booking harian, mingguan, atau bulanan), **Layanan & Hewan**, **Business Insights**, dan **Data Booking**. Filter yang tersedia adalah periode jadwal, layanan, status, jenis hewan, dan tanggal acuan status. Dashboard juga memeriksa kualitas data yang diunggah. Total booking (578), booking dibatalkan (48), dan booking aktif (530) pada dashboard telah dicocokkan dengan hasil notebook.

Dashboard dapat dibuka melalui tombol *Business Analytics* pada Dashboard Admin atau langsung di <https://analytics.clovervet.tech>. Alamat awal saat deploy di Streamlit Community Cloud adalah <https://clover-vet-analytics.streamlit.app/>.

## 9. Rekomendasi untuk Tim Lain

Rekomendasi berikut disusun pada tahap analisis sebagai masukan bagi tim lain.

**Backend (Alda, FS-1).** Terapkan validasi ketat untuk field wajib (nama pemilik, nomor HP berawalan 62, tanggal ISO, dan jam kelipatan 30 menit), pencegahan duplikasi, serta pengecekan ketersediaan slot secara dinamis agar kapasitas mudah disesuaikan dengan jumlah dokter yang bertugas, baik dua dokter saat ini maupun tiga dokter di masa depan.

**Data dan model intent (Hanna, AE-1).** Gunakan stratified split agar proporsi 8 kelas terjaga, pastikan tidak ada irisan teks antara data latih dan data uji, pantau metrik per kelas karena `darurat` dan `tanya_jam_lokasi` memiliki data paling sedikit, serta siapkan skenario uji terpisah, misalnya dengan percakapan pelanggan nyata, untuk mengukur ketahanan model terhadap variasi bahasa baru.

**Chatbot dan Dashboard Admin (Saphira, AE-2, serta Ironia dan Putri, FS-2 dan FS-3).** Arahkan alur booking chatbot agar meminta data wajib, menanyakan `notes` secara opsional, dan mengarahkan pilihan jam sesuai interval 30 menit tanpa memblokir hari tertentu secara kaku. Gunakan `clover_vet_services.json` sebagai knowledge base dan patuhi `show_price` agar harga yang belum dikonfirmasi tidak ditampilkan. Pada Dashboard Admin, tampilkan keterangan yang rapi saat `notes` kosong serta penanda visual untuk memantau kepadatan slot dan pembagian jadwal dokter.

## 10. Cara Menjalankan

**Notebook.** Pastikan Python 3.8 atau lebih baru sudah terpasang, lalu pasang dependensinya:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

Letakkan `clover_vet_booking_raw.csv` dan `dataset_intent_clover_vet_new.csv` pada direktori yang sama dengan `Clover_Vet_Data_Analysis.ipynb`, atau sesuaikan jalur berkas pada sel pemuatan data. Buka notebook di Jupyter Notebook, VS Code, atau Google Colab, lalu jalankan seluruh sel secara berurutan (*Run All*).

Untuk memuat dataset bersih tanpa kehilangan angka 0 di depan, gunakan:

```python
import pandas as pd

df = pd.read_csv("data/clover_vet_booking_clean.csv", dtype=str, keep_default_na=False)
```

**Dashboard.** Pasang dependensi dan jalankan aplikasi dari direktori utama repositori:

```bash
pip install -r dashboard/requirements.txt
streamlit run dashboard/app.py
```

Setelah aplikasi terbuka, unggah `clover_vet_booking_clean.csv` melalui menu *Perbarui data (unggah CSV)*.

## 11. Tim dan Tautan Terkait

| Peran | Anggota |
| --- | --- |
| Data Science | Bening Julya Permata Ayunda |
| Next-Gen AI Engineer | Fatiyah Hanna Lathifah, Saphira Aldyna Masik |
| AI Full-Stack Developer | Alda Medika Agustina Simanjuntak, Ironia Fehibrata Yusri, Putri Alica Bahdar |
| Advisor | Mufti Alie Satriawan (A26-AD143) |

| Komponen | Tautan |
| --- | --- |
| Situs pelanggan | <https://clovervet.tech> |
| Dashboard Admin | <https://admin.clovervet.tech> |
| Business Analytics | <https://analytics.clovervet.tech> |
| API backend | <https://api.clovervet.tech> |
| Repository Capstone | <https://github.com/Clover-Vet-Capstone> |

**Teknologi.** Python, Pandas, NumPy, Matplotlib, Seaborn, dan OpenPyXL untuk persiapan dan analisis data; Streamlit dan Plotly untuk Dashboard Business Analytics.

**Sumber dan referensi.** Wawancara dengan Drh. Indra Permana (9 Oktober 2026), struktur Google Form Clover Vet, katalog Instagram Clover Vet, serta materi katalog yang diberikan langsung kepada tim Data Science.
