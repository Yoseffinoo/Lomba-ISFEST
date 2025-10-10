# Analisis Pola Mobilitas dan Prediksi Kepadatan Penumpang Bus (ISFEST 2025)

![ISFEST 2025](https://img.shields.io/badge/Kompetisi-ISFEST%20UMN%202025-blue)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow.svg)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)

Proyek ini dikembangkan untuk kompetisi **INFORMATION SYSTEM FESTIVAL (ISFEST) UMN 2025**. Tujuannya adalah untuk menganalisis pola mobilitas penumpang bus dan membangun sebuah model prediktif untuk memberikan rekomendasi optimalisasi alokasi armada bus.

## 📊 Visualisasi Kunci: Pola Aktivitas Harian
Salah satu temuan utama kami adalah pola bimodal aktivitas penumpang, dengan puncak pada jam berangkat (06:00) dan pulang kerja (17:00).

*(**Saran:** Sisipkan gambar Grafik 2 dari laporan Anda di sini untuk visualisasi yang kuat)*
`![Grafik Aktivitas Harian](path/to/your/image.png)`

---

## 🎯 Latar Belakang Masalah
Operator bus sering menghadapi tantangan dalam menyesuaikan jumlah armada dengan permintaan penumpang yang fluktuatif. Hal ini menyebabkan kepadatan di jam sibuk dan kurangnya pemanfaatan armada di jam sepi, yang berdampak pada pengalaman penumpang dan efisiensi operasional.

> **Solusi yang Diusulkan:** Kami mengembangkan sistem *end-to-end* yang mampu memprediksi kepadatan penumpang berdasarkan data historis. Sistem ini memberikan rekomendasi untuk realokasi armada secara dinamis, sehingga keputusan operasional dapat diambil secara proaktif.

## ⚙️ Metodologi Proyek
Proyek ini dilaksanakan melalui beberapa tahapan utama:

1.  **Persiapan Data**
    - Menganalisis dan menangani *missing values*.
    - Memverifikasi tidak adanya data duplikat.
    - Menghapus kolom yang tidak relevan dan melakukan transformasi data.

2.  **Analisis Data Eksploratif (EDA)**
    - Mengidentifikasi koridor terpadat (**Cibubur–Balai Kota** & **Ciputat–CSW**).
    - Menganalisis pola jam sibuk pagi (06:00) dan sore (17:00).
    - Mengkonfirmasi bahwa mayoritas penumpang adalah komuter (perbandingan hari kerja vs. akhir pekan).

3.  **Pemodelan & Evaluasi**
    - Membagi data menjadi 80% latih dan 20% uji.
    - Melatih tiga model: `Linear Regression`, `Decision Tree`, dan `Random Forest`.
    - Mengevaluasi model menggunakan metrik MAE, MSE, dan R-squared ($R^2$).

## 🏆 Hasil Evaluasi Model
Setelah evaluasi, model **Random Forest** menunjukkan performa terbaik dan terpilih sebagai model final.

| Model                 | MAE    | MSE    | R-squared ($R^2$) |
| --------------------- | ------ | ------ | ----------------- |
| Linear Regression     | 1.43   | 3.80   | 0.23              |
| Decision Tree         | 1.18   | 3.17   | 0.36              |
| **Random Forest** | **1.01** | **2.19** | **0.56**          |

## 🛠️ Teknologi yang Digunakan
- **Python** sebagai bahasa pemrograman utama.
- **Pandas** untuk manipulasi dan analisis data.
- **Scikit-learn** untuk membangun dan mengevaluasi model machine learning.
- **Matplotlib / Seaborn** untuk visualisasi data.
