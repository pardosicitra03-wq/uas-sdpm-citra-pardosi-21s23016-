
# DOKUMENTASI TEKNIS PROYEK UAS SDPM

## 1. Informasi Proyek

Nama Proyek:
Klasifikasi Sentimen Ulasan Produk Berbahasa Indonesia
Menggunakan Dataset PRDECT-ID.

Nama: Citra Pardosi
NIM: 21S23016
Mata Kuliah: Sains Data dan Pembelajaran Mesin

## 2. Dataset

Nama Dataset: PRDECT-ID

Sumber:
https://data.mendeley.com/datasets/574v66hf2v/1

Lisensi: CC BY 4.0

Unit Observasi:
Satu ulasan produk.

Target:
Sentiment

Kelas Target:
- Negative = 0
- Positive = 1

Fitur Teks:
Customer Review

Catatan:
Emotion dan Customer Rating tidak digunakan sebagai
fitur model untuk menghindari data leakage.

## 3. Data Dictionary

Data dictionary menjelaskan nama kolom, definisi,
peran dalam pemodelan, dan keterangan setiap variabel.

Data dictionary lengkap mengikuti hasil pemeriksaan
dataset pada notebook utama.

## 4. Environment

Platform pengembangan:
Google Colab

Bahasa pemrograman:
Python

Komputasi:
CPU

Library utama:
- NumPy
- Pandas
- Scikit-learn
- TensorFlow/Keras
- Matplotlib
- Seaborn

## 5. Requirements

Seluruh dependensi proyek dicantumkan dalam file
requirements.txt pada direktori utama repository.

Instalasi:

pip install -r requirements.txt

## 6. Konfigurasi dan Random Seed

Random seed utama: 42

Konfigurasi model, preprocessing, dan eksperimen
mengikuti parameter yang tercantum pada notebook.

## 7. Metode dan Model

Model yang dikembangkan:
1. TF-IDF + Logistic Regression
2. TF-IDF + MLP
3. Embedding + CNN 1D
4. Embedding + BiLSTM

## 8. Instruksi Menjalankan Proyek

1. Clone atau unduh repository.
2. Siapkan environment Python.
3. Instal dependensi melalui requirements.txt.
4. Unduh dataset dari sumber resmi.
5. Siapkan dataset sesuai petunjuk notebook.
6. Buka notebooks/uas_sdpm.ipynb.
7. Jalankan sel notebook secara berurutan.

## 9. Catatan Reproduksibilitas

- Gunakan pembagian train, validation, dan test
  yang telah ditetapkan pada Tahap 2.
- Jangan melakukan pembagian ulang secara sembarangan.
- Fitting preprocessing dilakukan sesuai data training.
- Validation digunakan untuk pemilihan model dan eksperimen.
- Test digunakan untuk evaluasi akhir model terpilih.
- Catat random seed dan konfigurasi eksperimen.
- Perbedaan versi library dan lingkungan komputasi
  dapat menyebabkan hasil yang sedikit berbeda.

## 10. Batasan

- Dataset memiliki keterbatasan representasi
  terhadap prevalensi sentimen pasar sebenarnya.
- Distribusi sentimen pada dataset tidak dapat
  langsung dianggap sebagai distribusi pasar.
- Hasil model bergantung pada karakteristik dataset
  dan prosedur pengumpulan data.
