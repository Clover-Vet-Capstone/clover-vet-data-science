# Clover Vet Business Analytics

Dashboard analitik booking untuk pemilik dan manajer Clover Vet Pamulang, dibangun dengan Streamlit sebagai bagian dari proyek Capstone Asah 2026 (Tim A26-CS123, Learning Path Data Science). Aplikasi ini terpisah dari Dashboard Admin (React) dan dapat dibuka melalui tombol **Business Analytics** pada Dashboard Admin, atau langsung di <https://analytics.clovervet.tech>.

> **Catatan penting:** data yang dipakai adalah **data simulasi (dummy)**, bukan catatan booking aktual Clover Vet. Data tidak memuat pembayaran, sehingga dashboard tidak menampilkan pendapatan atau omzet.

## Ringkasan

Dashboard menampilkan lima indikator utama (total booking, selesai, dikonfirmasi, menunggu, dan dibatalkan), tren booking, pola layanan dan jenis hewan, serta pola hari dan jam kedatangan. Seluruh tampilan dapat disaring berdasarkan periode jadwal, layanan, status, jenis hewan, dan tanggal acuan status. Data diperbarui dengan mengunggah berkas CSV, tanpa koneksi langsung ke database backend.

Ketepatan angkanya diperiksa dengan mengunggah `clover_vet_booking_clean.csv` dan membandingkannya dengan notebook analisis: total booking (578), booking dibatalkan (48), dan booking aktif (530) pada dashboard sesuai dengan hasil notebook.

## Pemenuhan Side Quest "Dasbor untuk Memantau Bisnis"

| Butir rubrik | Penerapan |
| --- | --- |
| Dasbor interaktif Streamlit | `app.py` dengan grafik Plotly |
| Indikator bisnis dan filter | Lima kartu KPI, serta filter periode, layanan, status, jenis hewan, dan tanggal acuan status |
| Pembaruan data | Unggah CSV pada sidebar, atau ganti berkas di `data/`; dashboard memeriksa kualitas data yang diunggah |
| Integrasi dengan web tim Full-Stack | Tombol Business Analytics pada Dashboard Admin membuka dashboard ini, dan dashboard menyediakan tombol kembali ke Admin Dashboard. Panduan integrasi ada di `API_INTEGRATION.md` |

## Teknologi

Python 3.12 atau lebih baru, Streamlit, Pandas, NumPy, dan Plotly.

## Menjalankan

Jalankan perintah berikut dari folder `dashboard/`.

```bash
pip install -r requirements.txt
streamlit run app.py
```

Buka `http://localhost:8501`. Variabel opsional dibaca oleh `config.py` dan diatur lewat terminal atau layanan deploy, karena berkas `.env` tidak dibaca otomatis.

## Struktur Folder

```text
app.py               tampilan dan filter
config.py            pengaturan
analysis/            pemuatan data, KPI, insight, ekspor JSON
components/          kartu KPI, kartu insight, grafik, tabel
assets/style.css     gaya visual
data/                CSV booking tanpa data pribadi
outputs/             analytics_data.json untuk tim FS
.streamlit/          tema
```

## Sumber Data

`data/clover_vet_booking_clean.csv` pada folder dashboard berasal dari dataset simulasi tim Data Science (578 booking, jadwal 1 Oktober sampai 30 November 2026). Kolom nama pemilik, nomor HP, alamat, catatan, dan kolom lain yang tidak dipakai telah dihapus dari salinan ini, sedangkan jumlah baris tidak berubah. Salinan ini berbeda dengan `data/clover_vet_booking_clean.csv` di root repositori, yang memuat seluruh kolom hasil pembersihan.

Status pada data disusun dengan tanggal acuan **31 Oktober 2026**. Booking November berstatus menunggu atau dikonfirmasi karena belum berlangsung pada tanggal tersebut, sehingga tidak boleh dibaca sebagai penurunan penyelesaian.

## Komponen Dashboard

| Tab atau bagian | Isi |
| --- | --- |
| Ringkasan | Tren harian, mingguan, atau bulanan, distribusi status, jam kedatangan, dan rata-rata booking per hari |
| Layanan & Hewan | Popularitas layanan, komposisi jenis hewan, dan tingkat pembatalan |
| Peringatan status | Muncul di atas tab bila ada jadwal yang sudah lewat tetapi masih berstatus menunggu |
| Business Insights | Temuan, data pendukung, implikasi, dan rekomendasi yang dihitung ulang sesuai filter (minimal 30 booking) |
| Data Booking | Pencarian, pagination, dan unduhan CSV |

## Definisi KPI

| KPI | Rumus |
| --- | --- |
| Total booking | Jumlah baris pada filter aktif |
| Selesai, dikonfirmasi, menunggu, dibatalkan | Jumlah baris per status |
| Persentase penyelesaian | Selesai dibagi booking berjadwal sampai tanggal acuan, dikali 100 |
| Persentase pembatalan | Dibatalkan dibagi total booking, dikali 100 |
| Layanan teratas | Layanan dengan jumlah booking terbanyak |

## Memperbarui Data

Unggah CSV UTF-8 dengan kolom `booking_id`, `tanggal_final` (YYYY-MM-DD), `jam_final` (HH:MM), `keperluan`, `status_booking`, dan `jenis_hewan`. Kolom `ras_hewan` bersifat opsional. Berkas yang tidak valid ditolak beserta alasannya. Unggahan hanya berlaku selama sesi dan tidak disimpan ke disk.

Setelah mengganti berkas di `data/`, perbarui JSON dengan `python -m analysis.export`.

### Memasang Data Aktual

Tanpa mengubah kode, atur dua variabel berikut sebelum menjalankan aplikasi.

```bash
# macOS atau Linux
export DATA_PATH=data/booking_aktual.csv DATA_IS_DUMMY=false

# Windows PowerShell
$env:DATA_PATH="data/booking_aktual.csv"; $env:DATA_IS_DUMMY="false"

streamlit run app.py
```

Label data simulasi akan hilang dan status dibaca per hari ini (WIB). Jalankan `python -m analysis.export` di terminal yang sama untuk memperbarui JSON. Jangan unggah data aktual ke repositori publik, dan jangan pasang secara online sebelum autentikasi tersedia.

## Deploy

Alamat awal dashboard saat deploy adalah <https://clover-vet-analytics.streamlit.app/> (Streamlit Community Cloud), dan saat ini dashboard juga dapat diakses melalui domain <https://analytics.clovervet.tech> yang tertaut dari Dashboard Admin. Untuk deploy sendiri di Streamlit Community Cloud, unggah folder ke GitHub, buat aplikasi baru dengan `app.py` sebagai berkas utama, lalu atur `ADMIN_DASHBOARD_URL` pada bagian Secrets dengan format `ADMIN_DASHBOARD_URL = "https://alamat-admin"`. Pada layanan hosting lain, atur variabel yang sama sebagai variabel lingkungan.

## Keterbatasan

Dashboard belum terhubung ke database aktual karena datanya berasal dari berkas CSV yang diunggah. Dashboard juga belum memiliki autentikasi, sehingga siapa pun yang mengetahui alamatnya dapat membukanya; hal ini dapat diterima selama datanya masih simulasi, tetapi perlu ditangani sebelum data aktual dipasang. Periode data hanya dua bulan, sehingga pola musiman belum dapat disimpulkan, dan seluruh angka tidak boleh dibaca sebagai kondisi operasional aktual Clover Vet.
