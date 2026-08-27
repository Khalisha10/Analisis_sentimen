# Analisis_sentimen
# Analisis Sentimen: Ulasan Aplikasi Shopee

Proyek ini merupakan implementasi *Machine Learning* untuk melakukan Analisis Sentimen pada teks berbahasa Indonesia. Model ini mengklasifikasikan data teks ke dalam tiga kategori sentimen: **Positif**, **Netral**, dan **Negatif**.

Proyek ini dikembangkan sebagai bagian dari **Cohort Coding Camp 2026 - AI Engineer Path, Dicoding Indonesia**.

## 📌 Alur Kerja dan Fitur Utama

1. **Exploratory Data Analysis (EDA)**
   * Melakukan pengecekan distribusi kelas sentimen dan analisis struktur dataset.
2. **Text Preprocessing**
   * **Cleaning**: Menghapus karakter khusus, angka, tanda baca, dan tautan.
   * **Case Folding**: Mengubah seluruh teks menjadi huruf kecil (*lowercase*).
   * **Tokenisasi & Stopword Removal**: Memecah kalimat menjadi kumpulan kata (token) dan menghapus kata-kata yang tidak bermakna menggunakan **NLTK**.
   * **Stemming**: Mengembalikan kata ke bentuk dasarnya menggunakan **Sastrawi** agar relevan untuk teks berbahasa Indonesia.
3. **Data Labeling**
   * Pemetaan dan pelabelan data secara akurat ke dalam tiga sentimen (Positif, Netral, Negatif).
4. **Modeling**
   * Menggunakan algoritma **Logistic Regression** dan **Random Forest** untuk melakukan klasifikasi berbasis teks.

## 🚀 Performa Model
**Logistic Regression**:
* **Training Accuracy**: 95%
* **Testing Accuracy**: 89%

**Random Forest**:
* **Training Accuracy**: 99%
* **Testing Accuracy**: 92%

## 🛠️ Teknologi dan *Libraries*
* **Bahasa Pemrograman**: Python
* **Library Data & Matematika**: Pandas, NumPy
* **Library Machine Learning / Framework**: Scikit-Learn, TensorFlow
* **Library NLP**: NLTK, Sastrawi

## 💻 Cara Menjalankan Proyek Secara Lokal

1. Lakukan *clone* pada repositori ini:
   ```bash
   git clone [https://github.com/khalisha10/Analisis_sentimen.git](https://github.com/khalisha10/Analisis_sentimen.git)
