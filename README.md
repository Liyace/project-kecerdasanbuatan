# project-kecerdasanbuatan
# Comparative Analysis of Random Forest and Decision Tree for Diabetes Classification

Repository ini berisi implementasi algoritma **Random Forest** dan **Decision Tree** untuk melakukan klasifikasi penyakit diabetes menggunakan bahasa pemrograman Python dan library *Scikit-Learn*.

Penelitian ini bertujuan untuk membandingkan performa kedua algoritma machine learning berdasarkan beberapa metrik evaluasi seperti:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC Curve
* ROC AUC

## Penulis

* **Aulia Fitriani**
  NIM: C030324012
  Program Studi Teknik Informatika
  Jurusan Teknik Elektro
  Politeknik Negeri Banjarmasin

---

# Abstrak

Penelitian ini membahas perbandingan performa algoritma Random Forest dan Decision Tree dalam melakukan klasifikasi penyakit diabetes menggunakan dataset diabetes. Proses klasifikasi dilakukan menggunakan pendekatan machine learning dengan memanfaatkan library Scikit-Learn pada Python.

Dataset diproses menggunakan metode training dan testing data dengan pembagian 70% data latih dan 30% data uji. Evaluasi model dilakukan menggunakan beberapa metrik seperti accuracy, precision, recall, F1-score, confusion matrix, dan ROC curve.

Hasil penelitian menunjukkan bahwa algoritma Random Forest menghasilkan performa klasifikasi yang lebih baik dibandingkan Decision Tree. Random Forest mampu memberikan akurasi dan stabilitas model yang lebih tinggi karena menggunakan metode ensemble learning yang menggabungkan beberapa Decision Tree dalam proses klasifikasi.

---

# Dataset

Dataset yang digunakan pada penelitian ini adalah dataset diabetes dengan target klasifikasi pada kolom:

* `Outcome`

  * `1` : Terindikasi Diabetes
  * `0` : Tidak Terindikasi Diabetes

Dataset disimpan dalam file:

```bash
uas_diabetes.csv
```

---

# Pustaka yang Digunakan

* Python 3
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

Install dependency:

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

# Cara Menjalankan Program

## 1. Clone repository

```bash
git clone https://github.com/Liyace/project-kecerdasanbuatan.git
```

## 2. Masuk ke folder project

```bash
cd project-kecerdasanbuatan
```

## 3. Jalankan notebook

Buka file notebook menggunakan:

* Google Colab
* Jupyter Notebook
* VS Code
  
---

# Metode yang Digunakan

## Decision Tree

Decision Tree merupakan algoritma klasifikasi berbasis struktur pohon yang digunakan untuk melakukan prediksi berdasarkan aturan tertentu.

## Random Forest

Random Forest merupakan algoritma ensemble learning yang menggabungkan beberapa Decision Tree untuk meningkatkan performa klasifikasi dan mengurangi overfitting.

---

# Evaluasi Model

Evaluasi model dilakukan menggunakan:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC Curve
* ROC AUC

---

# Hasil Penelitian

Berdasarkan hasil pengujian:

* Random Forest menghasilkan performa klasifikasi yang lebih baik dibandingkan Decision Tree.
* Random Forest memiliki nilai accuracy dan ROC AUC yang lebih tinggi.
* Decision Tree lebih sederhana dan mudah dipahami, namun lebih rentan terhadap overfitting.

---

# Kesimpulan

Algoritma Random Forest menunjukkan performa yang lebih baik dibandingkan Decision Tree dalam klasifikasi penyakit diabetes. Dengan metode ensemble learning, Random Forest mampu menghasilkan prediksi yang lebih stabil dan akurat.

---

# Referensi

1. Scikit-learn Documentation
2. Hands-On Machine Learning with Scikit-Learn
3. Python Documentation
4. Random Forest and Decision Tree Research Papers
