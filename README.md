<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B2545,100:13A89E&height=230&section=header&text=NETRA&fontSize=76&fontColor=FFFFFF&fontAlignY=38&desc=Sistem%20Pelayanan%20Aksesibilitas%20Publik%20Berbasis%20AI&descSize=18&descAlignY=60" alt="Banner NETRA" width="100%"/>

### 👁️‍🗨️ Teknologi untuk Mendukung Mobilitas dan Aksesibilitas yang Lebih Inklusif

**Sistem Pelayanan Aksesibilitas Publik Berbasis AI untuk Disabilitas Netra di Surabaya**

Deteksi objek real-time · Peringatan suara & getaran · Pencatatan temuan aksesibilitas

<br/>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO26n-Ultralytics-111F68?style=for-the-badge&logo=yolo&logoColor=white)
![TFLite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

![Agile Scrum](https://img.shields.io/badge/Method-Agile%20Scrum-F5B700?style=flat-square&labelColor=0B2545)
![Fitur](https://img.shields.io/badge/Fitur-12-13A89E?style=flat-square&labelColor=0B2545)
![Sprint](https://img.shields.io/badge/Sprint-3-F5B700?style=flat-square&labelColor=0B2545)
![Story Points](https://img.shields.io/badge/Story%20Points-30-13A89E?style=flat-square&labelColor=0B2545)
![SRS](https://img.shields.io/badge/SRS-v1.0%20approved-F5B700?style=flat-square&labelColor=0B2545)
![Kelompok](https://img.shields.io/badge/Kelompok-06%20%7C%20Kelas%20I3-13A89E?style=flat-square&labelColor=0B2545)

<br/>

[🎯 Tentang](#tentang) · [✨ Fitur](#fitur) · [🔄 Alur Kerja](#alur) · [🏗️ Arsitektur](#arsitektur) · [🧰 Teknologi](#teknologi) · [🛡️ Kebutuhan Non-Fungsional](#nfr) · [🗄️ Database](#database) · [🚀 Sprint](#sprint) · [🧪 Pengujian](#pengujian) · [▶️ Menjalankan](#menjalankan) · [👥 Tim](#tim) · [📚 Dokumentasi](#dokumentasi)

</div>

---

<a id="tentang"></a>
## 🎯 Tentang NETRA

> **NETRA** adalah sistem berbasis *Artificial Intelligence* (AI) yang dirancang untuk mendukung mobilitas dan aksesibilitas penyandang tunanetra melalui deteksi objek secara real-time, peringatan suara dan getaran, serta pencatatan temuan aksesibilitas lingkungan.

**Pembangunan Perangkat Lunak (Praktikum) — Kelompok 06 Kelas I3**

NETRA hadir sebagai solusi teknologi yang bertujuan membantu penyandang tunanetra memperoleh informasi mengenai kondisi lingkungan di sekitar mereka.

Dengan memanfaatkan kamera perangkat dan teknologi *Computer Vision*, NETRA dirancang untuk mengenali objek serta potensi hambatan selama perjalanan. Informasi deteksi kemudian disampaikan melalui **suara** dan **getaran** sebagai bentuk umpan balik yang lebih aksesibel, sehingga pengguna tidak perlu melihat layar.

Selain aplikasi bagi pengguna, NETRA juga mencakup **sistem administrator (dashboard admin)** untuk mendukung pengelolaan dan verifikasi temuan aksesibilitas oleh **Dinas PU Bina Marga Provinsi Jawa Timur**.

### 🧭 Tujuan Pengembangan

| | Tujuan |
|:-:|---|
| 👀 | Membantu pengguna tunanetra mengenali objek dan hambatan di sekitarnya |
| 🔊 | Memberikan informasi lingkungan melalui peringatan suara dan getaran |
| 🛣️ | Mendukung identifikasi potensi kerusakan jalan atau trotoar |
| 📍 | Mencatat informasi temuan aksesibilitas selama perjalanan |
| ✅ | Mendukung pengelolaan dan verifikasi temuan melalui sistem administrator |
| 📸 | Menyediakan dokumentasi foto dan lokasi pada data temuan |
| 🤝 | Mendukung pelayanan publik yang lebih inklusif melalui teknologi aksesibilitas berbasis AI |

### 🧠 Dua Model AI yang Berjalan Bersamaan

| Model | Fungsi |
|---|---|
| **YOLO26n** | Mendeteksi objek umum di sekitar pengguna |
| **netra.tflite** (TensorFlow Lite) | Mendeteksi **jalan rusak** secara khusus |

Kedua model dijalankan secara bersamaan selama fitur kamera deteksi aktif.

---

<a id="fitur"></a>
## ✨ Fitur Sistem

NETRA memiliki **12 fitur utama** yang terbagi menjadi dua bagian.

### 📱 Aplikasi Pengguna

| Fitur | Deskripsi |
|---|---|
| 🏠 **Beranda** | Halaman utama untuk mengakses fitur aplikasi |
| 📷 **Kamera Deteksi** | Mendeteksi objek serta potensi hambatan menggunakan AI |
| 🔊 **Peringatan Suara & Getaran** | Memberikan informasi hasil deteksi kepada pengguna |
| 🏁 **Selesai Perjalanan** | Mengakhiri sesi perjalanan pengguna |
| 📋 **Ringkasan Temuan Aksesibilitas** | Menampilkan informasi temuan selama perjalanan |
| ⚙️ **Pengaturan** | Mengelola preferensi penggunaan aplikasi (bahasa, kecepatan bicara, getaran) |

> Pengguna **tidak perlu registrasi atau login manual**. Aplikasi memakai autentikasi anonim melalui Supabase Auth.

### 🛡️ Sistem Administrator

| Fitur | Deskripsi |
|---|---|
| 🔐 **Login** | Autentikasi administrator |
| 📊 **Dashboard** | Ringkasan informasi temuan aksesibilitas |
| 🗂️ **Daftar Temuan** | Pengelolaan daftar temuan yang tercatat |
| 🔎 **Detail Temuan** | Menampilkan informasi lengkap suatu temuan |
| ✅ **Verifikasi Temuan** | Memeriksa dan memperbarui status verifikasi temuan (valid atau ditolak) |
| 🚪 **Logout** | Mengakhiri sesi administrator |

> Antarmuka dashboard juga menyediakan halaman **Profil Admin**: informasi akun petugas, hak otoritas verifikator, ubah password, dan keluar dari akun.

---

<a id="alur"></a>
## 🔄 Alur Kerja

### 📱 Alur Pengguna

```mermaid
flowchart LR
    A["🏠 Beranda"] --> B["📷 Mulai Perjalanan<br/>Kamera Deteksi"]
    B --> C["🧠 Deteksi Objek<br/>YOLO26n + netra_v4"]
    C --> D["🔊 Suara &<br/>Getaran"]
    D --> E["🏁 Selesai<br/>Perjalanan"]
    E --> F["📋 Ringkasan<br/>Temuan"]
    F --> G["📤 Kirim Temuan<br/>(Ya / Tidak)"]

    style A fill:#0B2545,stroke:#13A89E,color:#fff
    style B fill:#13A89E,stroke:#0B2545,color:#fff
    style C fill:#0B2545,stroke:#F5B700,color:#fff
    style D fill:#F5B700,stroke:#0B2545,color:#0B2545
    style E fill:#13A89E,stroke:#0B2545,color:#fff
    style F fill:#0B2545,stroke:#13A89E,color:#fff
    style G fill:#F5B700,stroke:#0B2545,color:#0B2545
```

1. Pengguna membuka aplikasi melalui halaman Beranda.
2. Pengguna memulai perjalanan dan mengaktifkan kamera deteksi.
3. Sistem memproses gambar menggunakan teknologi deteksi objek.
4. Sistem memberikan umpan balik suara atau getaran berdasarkan hasil deteksi.
5. Pengguna mengakhiri sesi melalui fitur Selesai Perjalanan.
6. Sistem menyediakan Ringkasan Temuan Aksesibilitas sesuai data yang tercatat.
7. Pengguna dapat memilih mengirim temuan. Sistem menyimpan data temuan, lokasi GPS, waktu, dan dokumentasi foto ke Supabase.

### 🛡️ Alur Administrator (Dinas PU Bina Marga Provinsi Jawa Timur)

```mermaid
flowchart LR
    A["🔐 Login"] --> B["📊 Dashboard"]
    B --> C["🗂️ Daftar<br/>Temuan"]
    C --> D["🔎 Detail<br/>Temuan"]
    D --> E["✅ Verifikasi<br/>Temuan"]
    E --> F["🚪 Logout"]

    style A fill:#0B2545,stroke:#13A89E,color:#fff
    style B fill:#13A89E,stroke:#0B2545,color:#fff
    style C fill:#0B2545,stroke:#F5B700,color:#fff
    style D fill:#F5B700,stroke:#0B2545,color:#0B2545
    style E fill:#13A89E,stroke:#0B2545,color:#fff
    style F fill:#0B2545,stroke:#13A89E,color:#fff
```

1. Administrator melakukan Login.
2. Sistem menampilkan Dashboard Admin.
3. Administrator mengakses Daftar Temuan.
4. Administrator membuka Detail Temuan untuk melakukan pemeriksaan.
5. Administrator melakukan Verifikasi Temuan.
6. Status temuan diperbarui sesuai hasil verifikasi.
7. Administrator dapat mengakhiri sesi melalui Logout.

> *Alur di atas merupakan rancangan fungsional yang menjadi acuan pengembangan sistem.*

---

<a id="arsitektur"></a>
## 🏗️ Arsitektur Sistem

NETRA menggunakan arsitektur **client-server** dengan **Supabase** sebagai backend. Komunikasi antar komponen memakai **HTTPS** (HTTP GET untuk mengambil data, HTTP POST untuk mengirim temuan dan laporan).

```mermaid
flowchart TB
    U["👤 Penyandang Disabilitas Netra"] --> APP

    subgraph APP["📱 Aplikasi Mobile NETRA (Flutter, Android)"]
        direction LR
        CAM["📷 Kamera"] --> AI["🧠 YOLO26n +<br/>netra_v4.tflite"]
        AI --> OUT["🔊 Suara &<br/>📳 Getaran"]
        GPS["📍 GPS"] --> AI
    end

    APP <-->|"HTTPS"| SB

    subgraph SB["☁️ Supabase"]
        direction LR
        AUTH["🔑 Auth<br/>(anonim & admin)"]
        DB[("🗄️ PostgreSQL")]
        ST["🖼️ Storage<br/>(foto temuan)"]
    end

    SB <-->|"HTTPS"| DASH["🖥️ Dashboard Admin (Flutter)<br/>Dinas PU Bina Marga Jatim"]
    ADM["👷 Admin"] --> DASH

    style APP fill:#0B2545,stroke:#13A89E,color:#fff
    style SB fill:#13A89E,stroke:#0B2545,color:#fff
    style DASH fill:#F5B700,stroke:#0B2545,color:#0B2545
```

### 🔧 Lingkungan Operasi

| Komponen | Keterangan |
|---|---|
| **Sistem operasi** | Smartphone Android (aplikasi mobile); dashboard admin dibangun dengan Flutter |
| **Jaringan** | Koneksi internet untuk pengiriman data, penyimpanan temuan, dan akses dashboard |
| **Perangkat keras** | Smartphone dengan kamera, GPS, speaker, dan fitur getar |
| **Framework & bahasa** | Flutter, Dart |
| **Model AI** | YOLO26n (objek umum) + TensorFlow Lite `netra.tflite` (jalan berlubang) |
| **Basis data** | PostgreSQL melalui Supabase |
| **Penyimpanan berkas** | Supabase Storage |
| **Autentikasi** | Supabase Auth: anonim untuk pengguna, akun terdaftar untuk admin |
| **Pertukaran data** | HTTP/HTTPS (GET dan POST) |

---

<a id="teknologi"></a>
## 🧰 Teknologi

| Teknologi | Fungsi |
|---|---|
| ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) | Pengembangan aplikasi mobile dan dashboard admin |
| ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) | Bahasa pemrograman Flutter |
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | Pengembangan dan evaluasi model AI |
| ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=yolo&logoColor=white) | Deteksi objek berbasis Computer Vision |
| ![TFLite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) | Menjalankan model `netra_v4.tflite` di perangkat |
| ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) | Layanan backend, autentikasi, dan pengelolaan data |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) | Basis data temuan, perjalanan, dan verifikasi |
| ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) | Version control dan kolaborasi pengembangan |

<details>
<summary><b>📦 Package Flutter yang digunakan</b></summary>

<br/>

| Package | Fungsi |
|---|---|
| `supabase_flutter` | Integrasi Supabase |
| `ultralytics_yolo` | Integrasi deteksi YOLO |
| `camera` | Dukungan kamera |
| `flutter_tts` | Text-to-Speech |
| `vibration` | Getaran perangkat |
| `geolocator` | Pengambilan koordinat GPS |
| `geocoding` | Konversi koordinat dan alamat |
| `speech_to_text` | Pengenalan suara |
| `shared_preferences` | Penyimpanan preferensi lokal |
| `google_fonts` | Penggunaan Google Fonts |

</details>

---

<a id="nfr"></a>
## 🛡️ Keselamatan, Keamanan, Privasi, dan Aksesibilitas

> ⚠️ **Penting:** NETRA adalah **alat bantu informasi lingkungan**, bukan pengganti tongkat, pendamping, atau alat bantu mobilitas lainnya. Hasil deteksi AI **tidak boleh dijadikan satu-satunya acuan keselamatan**. Akurasi deteksi jalan berlubang masih memiliki keterbatasan dan dipengaruhi kualitas gambar, pencahayaan, jarak objek, sudut pengambilan, dan kondisi lingkungan.

<table>
<tr>
<td width="50%" valign="top">

### 🦺 Keselamatan
- Peringatan hanya disampaikan jika hasil deteksi memenuhi **ambang batas confidence**.
- Deteksi berjalan berulang selama kamera aktif.
- Pengguna diberi tahu bila izin kamera belum diberikan atau deteksi gagal.
- Sistem tidak menyatakan data berhasil disimpan/dikirim sebelum benar-benar berhasil.
- Pengguna tetap perlu memperhatikan kondisi sekitar.

</td>
<td width="50%" valign="top">

### 🔐 Keamanan
- Supabase Auth untuk pengguna (anonim) dan admin (akun terdaftar).
- Akses dashboard hanya untuk admin yang berhasil login.
- Sesi admin berakhir saat logout.
- Pembatasan hak akses data dan foto melalui Supabase.
- Kredensial admin dirahasiakan; pesan error tidak membuka informasi sensitif.
- Komunikasi data menggunakan jaringan aman (HTTPS).

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔒 Privasi
- Data perjalanan, lokasi GPS, dan foto temuan dilindungi dari akses tidak berwenang.
- Akses foto di Supabase Storage dibatasi sesuai hak akses.
- Data hanya digunakan untuk deteksi, pencatatan, pelaporan, pemantauan, dan verifikasi temuan.

</td>
<td width="50%" valign="top">

### ♿ Aksesibilitas
- Informasi utama disampaikan secara **nonvisual** (suara dan getaran).
- Memanfaatkan *Text-to-Speech* dengan istilah yang mudah dipahami.
- Interaksi sederhana, tidak bergantung penuh pada tampilan visual.
- Umpan balik suara/getaran untuk tindakan penting (aktifkan kamera, terima peringatan, selesaikan perjalanan).

</td>
</tr>
</table>

<details>
<summary><b>📜 Aturan Bisnis (BR-01 s.d. BR-19)</b></summary>

<br/>

| Kode | Aturan |
|---|---|
| BR-01 | Pengguna dapat memakai aplikasi tanpa registrasi atau login manual |
| BR-02 | Aplikasi memakai autentikasi anonim melalui Supabase Auth |
| BR-03 | Kamera deteksi dapat digunakan selama aplikasi memiliki izin kamera |
| BR-04 | Sistem meminta izin kamera bila belum diberikan |
| BR-05 | YOLO26n digunakan untuk mendeteksi objek umum |
| BR-06 | `netra_v4.tflite` digunakan khusus untuk mendeteksi jalan berlubang |
| BR-07 | Kedua model AI berjalan bersamaan selama deteksi |
| BR-08 | Hasil deteksi disampaikan sebagai peringatan hanya jika memenuhi ambang confidence |
| BR-09 | Temuan hambatan yang tercatat menjadi data ringkasan perjalanan |
| BR-10 | Perjalanan selesai setelah pengguna memberikan konfirmasi |
| BR-11 | Data perjalanan dan temuan disimpan di basis data Supabase |
| BR-12 | Foto temuan disimpan di Supabase Storage dan dihubungkan dengan data temuan |
| BR-13 | Data temuan dapat diakses melalui dashboard admin untuk pemantauan dan verifikasi |
| BR-14 | Admin Dinas PU Bina Marga Jatim wajib login dengan akun terdaftar |
| BR-15 | Admin yang login dapat melihat statistik, daftar temuan, dan detail temuan |
| BR-16 | Admin berwenang memverifikasi temuan: valid atau ditolak |
| BR-17 | Sistem menyimpan hasil verifikasi dan menampilkan status temuan |
| BR-18 | Pengguna tanpa hak admin tidak boleh mengakses dashboard dan verifikasi |
| BR-19 | Data temuan dipakai Dinas PU Bina Marga Jatim sebagai informasi pendukung pemantauan aksesibilitas fasilitas publik |

</details>

<details>
<summary><b>📌 Batasan, Asumsi, dan Ketergantungan</b></summary>

<br/>

**Batasan desain dan implementasi**
- Deteksi bergantung pada kamera dan kemampuan smartphone yang digunakan.
- Kemampuan deteksi dipengaruhi kualitas gambar, pencahayaan, jarak objek, sudut pengambilan, dan kondisi lingkungan.
- Akurasi deteksi jalan berlubang masih terbatas berdasarkan pengujian sistem.
- Penyimpanan dan pengambilan data bergantung pada layanan Supabase dan koneksi internet.
- Foto temuan disimpan di Supabase Storage, informasi temuan di PostgreSQL.
- Informasi hasil deteksi disampaikan melalui speaker dan getaran smartphone.

**Asumsi**
- Pengguna memiliki smartphone Android dengan kamera, speaker, dan fitur getaran.
- Pengguna memberikan izin akses kamera dan lokasi.
- Admin Dinas PU Bina Marga Jatim memiliki akun terdaftar dan akses internet.

**Ketergantungan**
- Kamera, speaker, getaran, dan GPS smartphone.
- Model YOLO26n dan `netra_v4.tflite`.
- Supabase (Auth, PostgreSQL, Storage) dan koneksi internet.
- Dashboard admin sebagai sarana pemantauan dan verifikasi.

**Belum ditentukan (TBD)**
- Kebijakan retensi data: jangka waktu penyimpanan data pengguna, perjalanan, temuan, lokasi, dan foto, termasuk ketentuan penghapusannya.

</details>

---

<a id="database"></a>
## 🗄️ Basis Data

Data disimpan di **PostgreSQL (Supabase)**, foto temuan di **Supabase Storage**. Struktur tabel utama: pengguna, pengaturan, perjalanan, deteksi, temuan, dan verifikasi.

```mermaid
erDiagram
    PENGGUNA ||--o| PENGATURAN : memiliki
    PENGGUNA ||--o{ PERJALANAN : melakukan
    PERJALANAN ||--o{ DETEKSI : menghasilkan
    PERJALANAN ||--o{ TEMUAN : mencatat
    DETEKSI ||--o{ TEMUAN : mendasari
    TEMUAN ||--o{ VERIFIKASI : diperiksa
    ADMIN ||--o{ VERIFIKASI : melakukan
    PERJALANAN ||--o{ LAPORAN : dikirim
    LAPORAN }o--o{ TEMUAN : memuat
    FASILITAS_PUBLIK ||--o{ DETEKSI : terkait
```

> *Diagram mengacu pada Physical Data Model di dokumen SRS v1.0. Skema aktual di Supabase dapat berbeda seiring perkembangan implementasi.*

---

<a id="sprint"></a>
## 🚀 Metode Pengembangan

Pengembangan NETRA menerapkan pendekatan **Agile Scrum** melalui tiga sprint.

| Sprint | Periode | Fokus Pengembangan | Story Points |
|:-:|:-:|---|:-:|
| 🟦 **Sprint 1** | Minggu 9–10 | Beranda, Kamera Deteksi, Peringatan Suara & Getaran, Selesai Perjalanan | **11** |
| 🟩 **Sprint 2** | Minggu 11–12 | Ringkasan Temuan Aksesibilitas, Pengaturan, Login, Dashboard | **10** |
| 🟨 **Sprint 3** | Minggu 13–14 | Daftar Temuan, Detail Temuan, Verifikasi Temuan, Logout | **9** |
| | **Total** | **12 fitur** | **30** |

Pelaksanaan sprint mencakup perencanaan, implementasi, integrasi, pengujian, dan evaluasi secara berkala.

---

<a id="pengujian"></a>
## 🧪 Pengujian

NETRA menerapkan pendekatan pengujian untuk memastikan kesesuaian fungsi sistem terhadap kebutuhan yang telah ditentukan.

| Pendekatan | Keterangan |
|---|---|
| 🥒 **Behavior-Driven Development (BDD)** | Pengujian berbasis skenario *Given–When–Then* |
| ⚙️ **Functional Testing** | Memastikan setiap fitur berfungsi sesuai kebutuhan |
| 🔗 **Integration Testing** | Memeriksa komunikasi dan integrasi antarkomponen |
| 🧠 **AI Model Evaluation** | Mengevaluasi model deteksi dengan metrik Precision, Recall, dan mAP |

Pengujian dilakukan secara bertahap mengikuti perkembangan implementasi sistem.

---

<a id="menjalankan"></a>
## ▶️ Menjalankan Aplikasi

**Prasyarat:** Flutter SDK, perangkat Android (USB debugging aktif), dan project Supabase.

```powershell
git clone https://github.com/AgilePemdigi-2026/Netra.git
cd Netra
flutter pub get
flutter devices
```

---

<a id="tim"></a>
## 👥 Tim Pengembang

**Pembangunan Perangkat Lunak (Praktikum) — Kelompok 06 Kelas I3 · Universitas Airlangga**

NETRA dikembangkan oleh tim beranggotakan empat mahasiswa dengan pembagian tanggung jawab sebagai berikut.

| No | Nama | NIM | Peran |
|:-:|---|:-:|---|
| 1 | Rehat Reisa Tanzil | 187241030 | 🧭 Project Manager |
| 2 | Mohammad Nafi Ainur Riskiyanto | 187241084 | 💻 Developer |
| 3 | Arsiandita Vienna Pramita | 187241095 | 💻 Developer |
| 4 | Prithvy Adelya Zolla Vega | 187241099 | 💻 Developer |

Seluruh anggota berkolaborasi dalam perencanaan, implementasi, pengujian, dan dokumentasi proyek sesuai pembagian pekerjaan masing-masing sprint.

---

<a id="dokumentasi"></a>
## 📚 Dokumentasi

[![Repository](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/AgilePemdigi-2026/Netra)
[![Issues](https://img.shields.io/badge/GitHub-Issues-13A89E?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AgilePemdigi-2026/Netra/issues)
[![AI Training History](https://img.shields.io/badge/AI-Training%20History-F5B700?style=for-the-badge&logo=python&logoColor=0B2545)](https://github.com/AgilePemdigi-2026/Netra/blob/main/ai/TRAINING_HISTORY.md)

**Software Requirements Specification (SRS)** — *Netra: Sistem Pelayanan Aksesibilitas Publik Berbasis AI untuk Disabilitas Netra di Surabaya*, Versi 1.0 (disetujui), 18 Desember 2026, Kelompok 6, Universitas Airlangga.

<details>
<summary><b>📖 Referensi</b></summary>

<br/>

1. Thomas, N. R., Widiartha, I. M., & Santiyasa, I. W. (2023). *Prototype Aplikasi Dampingi Berbasis Android dalam Membantu Tunanetra untuk Mengenali Objek.* Jurnal Pengabdian Informatika, 1(4), 1147–1152. https://ejournal1.unud.ac.id/index.php/jupita/article/view/421
2. E. Salcedo, M. Jaber, and J. Requena Carrión, "A Novel Road Maintenance Prioritisation System Based on Computer Vision and Crowdsourced Reporting," *Journal of Sensor and Actuator Networks*, vol. 11, no. 1, Art. no. 15, 2022, doi: 10.3390/jsan11010015.
3. H. Maeda, Y. Sekimoto, T. Seto, T. Kashiyama, and H. Omata, "Road Damage Detection and Classification Using Deep Neural Networks with Smartphone Images," *Computer-Aided Civil and Infrastructure Engineering*, vol. 33, no. 12, pp. 1127–1141, 2018, doi: 10.1111/mice.12387.
4. R. Tapu, B. Mocanu, and T. Zaharia, "DEEP-SEE: Joint Object Detection, Tracking and Recognition with Application to Visually Impaired Navigational Assistance," *Sensors*, vol. 17, no. 11, Art. no. 2473, 2017, doi: 10.3390/s17112473.

</details>

<br/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:13A89E,100:0B2545&height=120&section=footer&text=NETRA&fontSize=28&fontColor=FFFFFF&fontAlignY=70" alt="Footer NETRA" width="100%"/>

**Teknologi untuk Mendukung Mobilitas dan Aksesibilitas yang Lebih Inklusif.**

</div>
