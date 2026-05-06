# Customer Churn Analysis: Retail Dataset

## 📌 Project Overview
Proyek ini bertujuan untuk menganalisis perilaku pelanggan (customer behavior) di sektor retail, khususnya untuk mengidentifikasi **Churn Customer**. Dengan menganalisis data transaksi historis, kita dapat menentukan kapan seorang pelanggan berhenti berlangganan dan bagaimana tren akuisisi pelanggan dari tahun ke tahun.

## 🛠️ Tech Stack
- **Python** (Core Analysis)
- **Pandas** (Data Manipulation & Cleansing)
- **Matplotlib** (Data Visualization)
- **Google Colab** (Development Environment)

## 📊 Key Features
1. **Data Cleansing**: Mengonversi format timestamp Unix ke objek datetime yang dapat dibaca.
2. **Churn Classification**: Mendefinisikan pelanggan sebagai 'Churn' jika tidak melakukan transaksi dalam kurun waktu tertentu (Threshold: > 6 bulan dari transaksi terakhir di dataset).
3. **Exploratory Data Analysis (EDA)**:
   - Visualisasi tren akuisisi pelanggan baru per tahun.
   - Analisis jumlah transaksi pelanggan berdasarkan tahun transaksi pertama mereka.

## 📈 Insights
- Dataset mencakup data dari tahun 2013 hingga awal 2019.
- Analisis menunjukkan fluktuasi dalam jumlah akuisisi pelanggan dan volume transaksi tahunan.
- Klasifikasi churn membantu tim pemasaran untuk menargetkan strategi retensi pada segmen pelanggan yang tepat.

## 🚀 How to Run
1. Clone repositori ini.
2. Pastikan Anda memiliki library `pandas` dan `matplotlib`.
3. Jalankan file `.ipynb` di Jupyter Notebook atau Google Colab.
4. Dataset akan otomatis diunduh dari source DQLab melalui URL yang tersedia di skrip.

---
*Project ini dikembangkan sebagai bagian dari portofolio Data Science untuk menunjukkan kemampuan pengolahan data dan visualisasi.*
