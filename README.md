<div align="center">

# 🎓 Prediksi IPK Akhir Mahasiswa

**Aplikasi web interaktif berbasis Streamlit untuk memprediksi IPK akhir mahasiswa dari IP Semester 1–3 menggunakan Regresi Linear Berganda.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.68.0-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/pandas-2.2.3-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

[🚀 **Live Demo**](https://prediksi-ipk-streamlit.streamlit.app) · [📊 **Dataset & Model**](#-dataset--model) · [🛠️ **Instalasi Lokal**](#️-instalasi--menjalankan-lokal)

</div>

---

## 📌 Tentang Proyek

Proyek ini adalah tahap akhir (*deployment*) dari siklus data mining: model regresi linear yang semula hanya berada di *notebook* diubah menjadi aplikasi web yang dapat dipakai oleh pengguna non-teknis.

Model memprediksi **IPK Akhir (`IPK_Akhir`)** berdasarkan **IP Semester 1 sampai 3 (`IPS1`, `IPS2`, `IPS3`)**, mengelompokkan hasilnya ke dalam predikat kelulusan, dan menampilkannya dalam bentuk grafik batang.

> ⚠️ **Catatan:** Hasil prediksi adalah estimasi statistik berdasarkan pola pada data historis, bukan jaminan IPK akhir mahasiswa.

---

## ✨ Fitur Utama

- **Pipeline end-to-end**: `StandardScaler` dan `LinearRegression` digabung dalam satu objek `Pipeline` Scikit-learn sehingga praproses saat pelatihan dan inferensi selalu identik (mencegah *training-serving skew*).
- **Caching model**: `@st.cache_resource` memastikan model hanya dimuat sekali ke memori.
- **Validasi input berlapis**:
  - Input dibatasi pada rentang IP valid `0.00 – 4.00` (*step* `0.01`).
  - Prediksi ditolak jika seluruh IP semester bernilai `0`.
  - Peringatan ekstrapolasi jika input berada di luar rentang data latih.
- **Penanganan error**: kegagalan pemuatan model atau proses prediksi ditangkap dengan `try-except` dan ditampilkan lewat `st.error`.
- **Clamping hasil**: prediksi dibatasi pada rentang IPK `0.00 – 4.00`.
- **Predikat kelulusan otomatis**: *Kurang*, *Cukup*, *Memuaskan*, *Sangat Memuaskan*, dan *Pujian*.
- **Visualisasi**: grafik batang (`st.bar_chart`) yang membandingkan IPS1–IPS3 dengan IPK hasil prediksi.

---

## 🏗️ Arsitektur Sistem

```mermaid
flowchart TB
    subgraph TRAIN["TAHAP PELATIHAN (Google Colab)"]
        direction TB
        A[("Dataset Alumni<br/>IPS1, IPS2, IPS3, IPK_Akhir")] --> B["Train-Test Split<br/>80% : 20%"]
        B -->|"fit()"| C["Pipeline<br/>StandardScaler + LinearRegression"]
    end

    C -->|"joblib.dump()"| M[/"model_ipk_pipeline.pkl"/]

    subgraph INFER["TAHAP INFERENSI (Aplikasi Streamlit)"]
        direction TB
        D["Input Pengguna<br/>IPS1, IPS2, IPS3"] --> E["Validasi Input<br/>& Penanganan Error"]
        E -->|"DataFrame sesuai urutan fitur"| F["Pipeline.predict()"]
        F --> G["Output<br/>IPK, Predikat, Grafik Batang"]
    end

    M -->|"joblib.load()"| F
```

---

## 📊 Dataset & Model

| Komponen | Keterangan |
| :--- | :--- |
| **Dataset** | `dataset_alumni_2.csv` |
| **Fitur (X)** | `IPS1`, `IPS2`, `IPS3` |
| **Target (y)** | `IPK_Akhir` |
| **Algoritma** | `make_pipeline(StandardScaler(), LinearRegression())` |
| **Pembagian data** | 80% latih / 20% uji (`random_state=42`) |

### 📈 Metrik Evaluasi (Data Uji)

| Metrik | Nilai | Interpretasi |
| :---: | :---: | :--- |
| **MAE** | `0.0224` | Rata-rata selisih absolut prediksi sekitar 0,0224 poin IPK |
| **RMSE** | `0.0259` | Akar rata-rata kuadrat galat sekitar 0,0259 poin IPK |
| **R²** | `0.9964` | 99,64% variasi `IPK_Akhir` pada data uji dijelaskan model |

> 💡 Nilai R² yang sangat tinggi wajar karena IP semester awal berkorelasi kuat dengan IPK akhir, tetapi ukuran dataset dan sebaran nilainya tetap menjadi batas keandalan model. Gunakan hasil prediksi sebagai gambaran, bukan kepastian.

### 📏 Rentang Data Latih (Batas Peringatan Ekstrapolasi)

| Fitur | Batas Bawah | Batas Atas |
| :---: | :---: | :---: |
| `IPS1` | 2.40 | 3.80 |
| `IPS2` | 2.60 | 3.70 |
| `IPS3` | 2.70 | 3.75 |

Input di luar rentang ini tetap diprediksi, tetapi disertai peringatan karena model belum pernah melihat data pada area tersebut.

---

## 📂 Struktur Proyek

```text
prediksi-ipk-streamlit/
├── ipk_app.py                  # Kode utama aplikasi Streamlit
├── model_ipk_pipeline.pkl      # Pipeline hasil serialisasi (StandardScaler + LinearRegression)
├── requirements.txt            # Daftar dependensi beserta versi
├── dataset_alumni_2.csv        # Dataset (opsional, untuk reproduksi)
└── README.md                   # Dokumentasi proyek
```

---

## 🛠️ Instalasi & Menjalankan Lokal

### 1. Prasyarat
**Python 3.10+** sudah terpasang.

### 2. Clone repository
```bash
git clone https://github.com/USERNAME/prediksi-ipk-streamlit.git
cd prediksi-ipk-streamlit
```

### 3. Buat virtual environment (disarankan)
```bash
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Pasang dependensi
```bash
pip install -r requirements.txt
```

> ⚠️ **Penting:** file `.pkl` dibuat dengan scikit-learn **1.6.1**. Memuatnya dengan versi berbeda dapat memunculkan peringatan atau error, jadi pertahankan versi pada `requirements.txt`.

### 5. Jalankan aplikasi
```bash
streamlit run ipk_app.py
```

Aplikasi terbuka di browser pada alamat `http://localhost:8501`.

---

## 🧠 Alur Validasi & Inferensi

1. **Pemuatan model**: `model_ipk_pipeline.pkl` dimuat satu kali lewat fungsi `muat_model()` yang di-cache.
2. **Input**: tiga widget `st.number_input` (`0.00 – 4.00`, *step* `0.01`).
3. **Validasi**:
   - Semua nilai `0` → `st.error`, prediksi dibatalkan.
   - Ada nilai di luar `RENTANG_LATIH` → `st.warning`, prediksi tetap dihitung.
4. **Inferensi**: data dibentuk menjadi `pd.DataFrame` dengan urutan kolom `["IPS1", "IPS2", "IPS3"]`, lalu `pipeline.predict()` dijalankan.
5. **Output**: hasil di-*clamp* ke `0.0 – 4.0`, lalu ditampilkan lewat `st.metric`, `st.success` (predikat), dan `st.bar_chart`.

### 🏅 Kategori Predikat Kelulusan

| Rentang IPK | Predikat |
| :---: | :--- |
| `≤ 2.25` | Kurang |
| `> 2.25 – 2.75` | Cukup |
| `> 2.75 – 3.00` | Memuaskan |
| `> 3.00 – 3.50` | Sangat Memuaskan |
| `> 3.50` | Pujian |

---

## ☁️ Deployment ke Streamlit Community Cloud

1. Unggah `ipk_app.py`, `model_ipk_pipeline.pkl`, dan `requirements.txt` ke repository GitHub.
2. Buka [share.streamlit.io](https://share.streamlit.io) dan masuk dengan akun GitHub.
3. Klik **Create app**, pilih repository, branch (`main`), dan *Main file path* `ipk_app.py`.
4. Klik **Deploy** dan tunggu instalasi dependensi selesai.

> 💡 Server Streamlit Cloud berbasis Linux sehingga nama file bersifat *case-sensitive*. Pastikan `model_ipk_pipeline.pkl` di kode sama persis dengan nama file di repository.

---

## 🧰 Teknologi

- **Python**: bahasa pemrograman utama
- **Streamlit**: antarmuka web interaktif
- **Scikit-learn**: `LinearRegression`, `StandardScaler`, `make_pipeline`
- **Pandas**: manipulasi DataFrame
- **Joblib**: serialisasi dan pemuatan model

---

## 👤 Penulis

| | |
| :--- | :--- |
| **Nama** | Muh. Farraz Nawwaf |
| **NIM** | 60900124050 |
| **Kelas** | B |

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan **Praktikum Data Mining, Modul 10: Model Deployment dengan Streamlit**. Bebas digunakan untuk pembelajaran dengan tetap mencantumkan atribusi.