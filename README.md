
Dilanjutkan dari obrolan Anda sebelumnya
uas-sdpm-nama-nim/ 
├── README.md 
├── requirements.txt 
├── data/                 # hanya data yang boleh didistribusikan 
├── notebooks/ 
│   └── uas_sdpm.ipynb 
├── src/ 
│   ├── preprocessing.py 
│   ├── models.py 
│   ├── training.py 
│   └── evaluation.py 
├── experiments/ 
│   └── experiment_log.csv 
├── outputs/ 
│   ├── figures/ 
│   └── metrics/ 
├── models/               # artefak model bila relevan 
├── dashboard/ 
├── report/ 
└── presentation/


buatlah tahap membuat repository github sesuai struktur ini
Berikut panduan lengkap membuat repository GitHub sesuai struktur resmi yang diberikan dalam instruksi UAS SDPM. Kita akan menggunakan GitHub melalui browser, sehingga kamu tidak perlu menginstal Git atau menggunakan Command Prompt.

Saya susun tahapannya dari membuat repository, membuat folder, mengunggah file, sampai memeriksa hasil akhirnya.

A. Membuat repository baru
1. Masuk ke GitHub
Buka https://github.com.

Login menggunakan akun GitHub.

Klik tanda + di pojok kanan atas.

Pilih New repository.

2. Mengisi informasi repository
Gunakan pengaturan berikut:

Repository name

uas-sdpm-citra-pardosi-21s23016

Description

Proyek UAS Sains Data dan Pembelajaran Mesin: Klasifikasi Sentimen Ulasan Produk Berbahasa Indonesia menggunakan Dataset PRDECT-ID.

Visibility

Pilih Public jika repository akan dijadikan portofolio dan boleh diakses dosen.

Initialize this repository

Add a README file: centang.

Add .gitignore: pilih Python.

Choose a license: None untuk sementara.

3. Klik Create repository.

Catatan: ganti nama repository apabila instruksi dosen mewajibkan format nama atau identitas yang berbeda.

B. Membuat struktur folder repository
Ini bagian yang perlu diperhatikan. GitHub tidak memiliki fitur untuk membuat folder kosong secara langsung. Folder dibuat dengan cara membuat atau mengunggah file menggunakan nama path foldernya.

Cara membuat folder:

Masuk ke halaman utama repository.

Klik Add file.

Pilih Create new file.

Ketik nama file beserta foldernya pada kolom nama file.

Masukkan isi file.

Klik Commit changes.

Contohnya, untuk membuat folder src/ sekaligus file pertama di dalamnya, ketik:

src/preprocessing.py

Jangan hanya mengetik src, karena GitHub akan menganggapnya sebagai nama file, bukan folder.

3. Membuat folder data/
Applied Data Analysis 2026 - 5  Basics of Version Control

Langkah:

Klik Add file → Create new file.

Ketik data/README.md.

Isi dengan keterangan sumber dataset:

# Dataset

Dataset yang digunakan adalah PRDECT-ID.

Sumber:
https://data.mendeley.com/datasets/574v66hf2v/1

Lisensi:
CC BY 4.0.

Dataset diperoleh dari sumber resmi Mendeley Data.
File dataset tidak disertakan di repository
apabila tidak diperlukan untuk distribusi.
4. Klik Commit changes.

Dengan demikian, folder data/ akan terbentuk.

4. Membuat folder notebooks/
Lakukan cara yang sama:

Klik Add file → Create new file.

Ketik notebooks/README.md.

Isi dengan:

# Notebooks

Folder ini berisi notebook utama pelaksanaan
proyek UAS Sains Data dan Pembelajaran Mesin.

Notebook utama:
uas_sdpm.ipynb
4. Klik Commit changes.

Selanjutnya, unggah notebook utama bernama uas_sdpm.ipynb ke folder tersebut. Caranya dijelaskan pada bagian C.

5. Membuat folder src/ dan empat file Python
Buat empat file berikut satu per satu menggunakan menu Add file → Create new file.

File pertama
src/preprocessing.py

Isi sementara:

"""
Modul preprocessing data ulasan PRDECT-ID.
Berisi fungsi pembersihan dan persiapan teks.
"""

File kedua
src/models.py

"""
Modul definisi model klasifikasi sentimen.
Berisi Logistic Regression, MLP, CNN 1D, dan BiLSTM.
"""

File ketiga
src/training.py

"""
Modul pelatihan model klasifikasi sentimen.
Berisi konfigurasi dan fungsi training.
"""

File keempat
src/evaluation.py

"""
Modul evaluasi model klasifikasi sentimen.
Berisi perhitungan metrik dan evaluasi prediksi.
"""

Penting: kode di atas hanya komentar sementara agar file dapat dibuat. Nantinya kita harus mengisinya dengan implementasi fungsi yang benar-benar digunakan dalam notebook, bukan membiarkannya kosong sampai pengumpulan tugas.

6. Membuat folder experiments/
Buat file:

experiments/experiment_log.csv

Isi awalnya:

experiment_id,model,parameter,seed,training_time,accuracy,macro_f1,recall_negative,notes
File ini digunakan untuk mencatat seluruh hasil eksperimen model.

Setelah eksperimen selesai, isikan nilai aktual berdasarkan hasil notebook.

7. Membuat folder outputs/
Buat dua file berikut:

outputs/figures/.gitkeep

outputs/metrics/.gitkeep

Isi masing-masing dengan satu baris komentar, misalnya:

Folder ini digunakan untuk menyimpan hasil visualisasi proyek.
Untuk .gitkeep, isinya tidak berpengaruh terhadap fungsi proyek. Tujuannya hanya agar folder kosong tetap terlihat di GitHub.

Nantinya:

figures/ berisi grafik distribusi data, confusion matrix, dan visualisasi evaluasi.

metrics/ berisi tabel hasil evaluasi, classification report, dan ringkasan metrik.

8. Membuat folder models/
Buat:

models/.gitkeep

Folder ini digunakan untuk menyimpan artefak model yang sudah dilatih, apabila memang diperlukan.

Contohnya:

Model Logistic Regression.

Model MLP.

Model CNN 1D.

Model BiLSTM.

Tokenizer dan konfigurasi model.

Tidak harus mengunggah seluruh model jika ukurannya besar. Kamu dapat mendokumentasikan cara memperolehnya.

9. Membuat folder dashboard/
Buat:

dashboard/README.md

Isi:

# Dashboard

Folder ini berisi file dashboard untuk menampilkan
hasil klasifikasi sentimen dan analisis proyek.

File dashboard utama akan disimpan di folder ini.
Jika dashboard yang sudah kamu buat berupa HTML, nantinya unggah file HTML tersebut ke folder ini.

10. Membuat folder report/
Buat:

report/README.md

Isi:

# Report

Folder ini berisi laporan akhir proyek UAS SDPM.

Dokumen laporan akhir akan disimpan dalam folder ini.
Nantinya unggah laporan final dalam format PDF.

11. Membuat folder presentation/
Buat:

presentation/README.md

Isi:

# Presentation

Folder ini berisi file presentasi proyek UAS SDPM.

File presentasi akhir akan disimpan dalam folder ini.
Nantinya unggah file PowerPoint final.

C. Mengunggah file yang sudah tersedia dari laptop
Setelah semua folder terbentuk, kita masukkan file proyek yang sebenarnya.

Chapter 12 Collaboration with version control |  Data Science

Cara mengunggah:

Buka folder tujuan di GitHub.

Klik Add file → Upload files.

Klik Choose your files.

Pilih file dari laptop.

Tunggu proses upload.

Isi pesan commit.

Pilih Commit directly to the main branch.

Klik Commit changes.

Gunakan pemetaan berikut:

File dari laptop

Folder tujuan GitHub

Notebook utama yang sudah digabung

notebooks/

pipeline_lengkap.py dan predict.py

Periksa dan pisahkan fungsinya ke src/ jika relevan

File dashboard HTML

dashboard/

Laporan akhir PDF

report/

Presentasi PPTX

presentation/

Grafik hasil evaluasi

outputs/figures/

Tabel metrik

outputs/metrics/

Artefak model

models/

Untuk file notebook, pastikan nama akhirnya adalah uas_sdpm.ipynb, sesuai instruksi.

Perhatian untuk source code: jangan langsung menempatkan pipeline_lengkap.py dan predict.py sebagai pengganti empat file wajib. Periksa isi keduanya terlebih dahulu, kemudian distribusikan fungsi kode ke preprocessing.py, models.py, training.py, dan evaluation.py sesuai tanggung jawabnya.

D. Mengisi README.md utama
README utama adalah halaman pertama yang dilihat dosen ketika membuka repository.

Buka README.md pada halaman utama, klik ikon pensil, lalu isi dengan dokumentasi proyek. Berikut kerangka yang dapat digunakan:


# UAS Sains Data dan Pembelajaran Mesin

## Identitas Proyek
- Nama: Citra Pardosi
- NIM: 21S23016
- Mata Kuliah: Sains Data dan Pembelajaran Mesin

## Judul Proyek
Klasifikasi Sentimen Ulasan Produk Berbahasa Indonesia
Menggunakan Dataset PRDECT-ID.

## Deskripsi
Proyek ini bertujuan mengembangkan model klasifikasi
sentimen terhadap ulasan produk berbahasa Indonesia
ke dalam dua kelas, yaitu Positive dan Negative.

## Dataset
PRDECT-ID (Indonesian Product Reviews Dataset)

Sumber:
https://data.mendeley.com/datasets/574v66hf2v/1

Lisensi: CC BY 4.0.

## Metodologi
1. Perumusan Proyek
2. Eksplorasi dan Preprocessing Data
3. Pengembangan Model
4. Eksperimen dan Evaluasi
5. Analisis Keputusan Bisnis
6. Tren Teknologi, Keamanan, dan Responsible AI
7. Finalisasi dan Reproduksibilitas

## Model
- TF-IDF + Logistic Regression
- TF-IDF + MLP
- Embedding + CNN 1D
- Embedding + BiLSTM

## Teknologi
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras
- Matplotlib
- Seaborn

## Struktur Repository
Lihat folder dan file pada repository ini untuk
kode sumber, notebook, eksperimen, hasil,
dashboard, laporan, dan presentasi.

## Cara Menjalankan
1. Clone atau unduh repository.
2. Instal library dari requirements.txt.
3. Unduh dataset dari sumber resmi.
4. Buka notebooks/uas_sdpm.ipynb.
5. Jalankan notebook sesuai urutan tahapan.
Jangan mencantumkan angka performa model di README sebelum angka final dari evaluasi test sudah dipastikan.

E. Membuat requirements.txt
Buat atau buka file requirements.txt di halaman utama repository.

Contoh isi awal:

numpy
pandas
scikit-learn
matplotlib
seaborn
tensorflow
jupyter
Sebaiknya nanti kita sesuaikan dengan versi library yang benar-benar digunakan di Google Colab agar proyek lebih mudah direproduksi.

F. Struktur akhir yang harus terlihat
Setelah seluruh langkah selesai, repository harus memiliki struktur seperti ini:

uas-sdpm-citra-pardosi-21s23016/

README.md

requirements.txt

data/

notebooks/

└── uas_sdpm.ipynb

src/

├── preprocessing.py

├── models.py

├── training.py

└── evaluation.py

experiments/

└── experiment_log.csv

outputs/

├── figures/

└── metrics/

models/

dashboard/

report/

presentation/

G. Checklist sebelum dikumpulkan
Progres repository

0/14

Repository berhasil dibuat dengan nama sesuai instruksi.

README.md sudah diisi.

requirements.txt sudah diisi.

Folder data/ sudah tersedia.

notebooks/uas_sdpm.ipynb sudah diunggah.

Empat file Python di src/ sudah tersedia dan berisi kode aktual.

experiments/experiment_log.csv sudah diisi.

outputs/figures/ sudah tersedia.

outputs/metrics/ sudah tersedia.

models/ tersedia jika artefak model relevan.

Dashboard sudah diunggah.

Laporan PDF sudah diunggah.

Presentasi PPTX sudah diunggah.

Semua file dapat diakses dan tidak ada informasi rahasia.
H. Urutan pengerjaan yang paling aman
Saya menyarankan kamu tidak membuat semua file sekaligus. Kerjakan dengan urutan berikut:

Buat repository.

Buat README.md dan requirements.txt.

Buat folder data/ dan notebooks/.

Unggah notebook utama.

Buat folder src/ beserta empat file Python.

Buat experiments/ dan outputs/.

Buat folder models/, dashboard/, report/, dan presentation/.

Unggah hasil akhir ke folder masing-masing.

Khusus untuk folder src/, kita perlu memisahkan kode aktual dari notebook dan file Python yang sudah kamu miliki. Jangan hanya membuat file kosong untuk memenuhi struktur.

Satu hal yang perlu kamu lakukan sekarang: mulai dari membuat README.md dan requirements.txt, lalu buat folder data/ dan notebooks/. Setelah itu kirim screenshot halaman utama repository. Saya bisa memandu pengunggahan berikutnya berdasarkan tampilan GitHub-mu agar tidak terjadi kesalahan seperti kasus src sebelumnya.

buat tahapan yang beururtan sesuai struktur yg saya berikan , langsung detail namanya apa diketik apa
Berikut saya susun tahapan pembuatan repository GitHub secara berurutan, mulai dari bagian paling atas hingga paling bawah, persis mengikuti struktur instruksi UAS SDPM.

Kita akan menggunakan menu Add file → Create new file untuk membuat file dan folder. Untuk setiap langkah, saya tuliskan nama yang harus diketik dan isi yang harus dimasukkan.

Nama repository yang digunakan:

uas-sdpm-citra-pardosi-21s23016

Tahap 1. Membuat repository
Buka https://github.com.

Login ke akun GitHub.

Klik tanda + di pojok kanan atas.

Pilih New repository.

Isi pengaturan berikut:

Kolom

Yang diketik/dipilih

Repository name

uas-sdpm-citra-pardosi-21s23016

Description

Proyek UAS Sains Data dan Pembelajaran Mesin – Klasifikasi Sentimen PRDECT-ID

Visibility

Public

Add README

Centang

Add .gitignore

Python

Choose a license

None

6. Klik Create repository.

Setelah itu, kamu akan masuk ke halaman utama repository.

Tahap 2. Membuat README.md
File ini sudah dibuat otomatis jika pada tahap sebelumnya kamu mencentang Add README.

Klik file README.md.

Klik ikon pensil Edit.

Hapus isi bawaan.

Masukkan teks berikut.


# UAS Sains Data dan Pembelajaran Mesin

## Identitas
- Nama: Citra Pardosi
- NIM: 21S23016
- Mata Kuliah: Sains Data dan Pembelajaran Mesin

## Judul Proyek
Klasifikasi Sentimen Ulasan Produk Berbahasa Indonesia
Menggunakan Dataset PRDECT-ID.

## Deskripsi
Proyek ini bertujuan mengembangkan model klasifikasi
sentimen terhadap ulasan produk berbahasa Indonesia
ke dalam dua kelas, yaitu Positive dan Negative.

## Dataset
PRDECT-ID: Indonesian Product Reviews Dataset.

Sumber:
https://data.mendeley.com/datasets/574v66hf2v/1

Lisensi: CC BY 4.0.

## Metode
- TF-IDF + Logistic Regression
- TF-IDF + Multi-Layer Perceptron
- Embedding + CNN 1D
- Embedding + BiLSTM

## Tahapan Proyek
1. Perumusan Proyek
2. Eksplorasi dan Preprocessing Data
3. Pengembangan Model
4. Eksperimen dan Evaluasi
5. Analisis Keputusan Bisnis
6. Tren Teknologi, Keamanan, dan Responsible AI
7. Finalisasi dan Reproduksibilitas

## Tools
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras
- Matplotlib
- Seaborn

## Struktur Repository
- data/
- notebooks/
- src/
- experiments/
- outputs/
- models/
- dashboard/
- report/
- presentation/

## Cara Menjalankan
1. Unduh repository.
2. Instal library melalui requirements.txt.
3. Unduh dataset dari sumber resmi.
4. Buka notebooks/uas_sdpm.ipynb.
5. Jalankan notebook sesuai urutan tahapan.
5. Klik Commit changes.

Pesan commit:

Menambahkan dokumentasi utama proyek UAS SDPM

Tahap 3. Membuat requirements.txt
Kembali ke halaman utama repository.

Klik Add file → Create new file.

Pada kolom nama file, ketik:

requirements.txt
4. Pada area isi file, ketik:

numpy
pandas
scikit-learn
matplotlib
seaborn
tensorflow
jupyter
5. Klik Commit changes.

Pesan commit:

Menambahkan daftar dependensi proyek

Catatan: versi library dapat ditambahkan kemudian berdasarkan versi yang benar-benar digunakan di Google Colab.

Tahap 4. Membuat folder data/
Klik Add file → Create new file.

Pada kolom nama file, ketik:

data/README.md
3. Isi file dengan:

# Dataset

Nama dataset: PRDECT-ID

Deskripsi:
Dataset ulasan produk berbahasa Indonesia
untuk klasifikasi sentimen.

Sumber dataset:
https://data.mendeley.com/datasets/574v66hf2v/1

Lisensi:
CC BY 4.0.

Catatan:
Dataset diperoleh dari sumber resmi Mendeley Data.
File dataset hanya akan disertakan apabila
diizinkan untuk didistribusikan.
4. Klik Commit changes.

Pesan commit:

Membuat dokumentasi folder dataset

Jangan unggah dataset mentah secara otomatis. Folder ini cukup berisi dokumentasi sumber data jika dataset tidak perlu didistribusikan.

Tahap 5. Membuat folder notebooks/
Klik Add file → Create new file.

Ketik nama file:

notebooks/README.md
3. Isi:

# Notebooks

Folder ini berisi notebook utama proyek UAS
Sains Data dan Pembelajaran Mesin.

Notebook utama:
uas_sdpm.ipynb

Notebook memuat seluruh tahapan pengerjaan proyek
mulai dari perumusan hingga finalisasi.
4. Klik Commit changes.

Pesan commit:

Membuat folder notebook proyek

5.1 Mengunggah notebook utama
Setelah folder notebooks/ terbentuk:

Buka folder notebooks/.

Klik Add file → Upload files.

Klik Choose your files.

Pilih notebook utama dari laptop.

Pastikan nama file yang diunggah adalah:

uas_sdpm.ipynb
Jika nama notebook-mu masih berbeda, ubah nama file di laptop terlebih dahulu sebelum mengunggah.

6. Klik Commit changes.

Pesan commit:

Mengunggah notebook utama UAS SDPM

Tahap 6. Membuat folder src/
Bagian ini berisi empat file Python yang wajib ada sesuai instruksi.

Penting: buat keempat file satu per satu. Jangan mengetik src saja karena akan dianggap sebagai nama file.

6.1 Membuat preprocessing.py
Kembali ke halaman utama repository.

Klik Add file → Create new file.

Ketik:

src/preprocessing.py
4. Masukkan isi sementara:

"""
PREPROCESSING MODULE

Modul ini berisi fungsi pengolahan data teks
ulasan produk PRDECT-ID.

Fungsi utama:
- Pembersihan teks
- Normalisasi teks
- Persiapan data
- Encoding label sentimen
"""

5. Klik Commit changes.

Pesan commit:

Menambahkan modul preprocessing

6.2 Membuat models.py
Klik Add file → Create new file.

Ketik:

src/models.py
3. Masukkan:

"""
MODELS MODULE

Modul ini berisi definisi model klasifikasi sentimen.

Model:
- TF-IDF + Logistic Regression
- TF-IDF + MLP
- Embedding + CNN 1D
- Embedding + BiLSTM
"""

4. Klik Commit changes.

Pesan commit:

Menambahkan modul models

6.3 Membuat training.py
Klik Add file → Create new file.

Ketik:

src/training.py
3. Masukkan:

"""
TRAINING MODULE

Modul ini berisi fungsi pelatihan model.

Fungsi utama:
- Pengaturan random seed
- Pelatihan model
- Pengaturan parameter training
- Pencatatan waktu pelatihan
- Penyimpanan model
"""

4. Klik Commit changes.

Pesan commit:

Menambahkan modul training

6.4 Membuat evaluation.py
Klik Add file → Create new file.

Ketik:

src/evaluation.py
3. Masukkan:

"""
EVALUATION MODULE

Modul ini berisi fungsi evaluasi model.

Metrik evaluasi:
- Accuracy
- Precision
- Recall
- Macro F1-score
- Recall Negative
- Precision Negative
- ROC-AUC
- Confusion Matrix
"""

4. Klik Commit changes.

Pesan commit:

Menambahkan modul evaluation

Catatan penting Isi empat file di atas masih berupa kerangka dokumentasi, bukan implementasi fungsi model. Sebelum pengumpulan, kode aktual harus dimasukkan dan diuji agar sesuai dengan notebook utama.

Tahap 7. Membuat folder experiments/
Klik Add file → Create new file.

Ketik:

experiments/experiment_log.csv
3. Masukkan:

experiment_id,model,experiment,parameter,seed,training_time,accuracy,macro_f1,recall_negative,notes
4. Klik Commit changes.

Pesan commit:

Menambahkan log eksperimen

Nantinya file ini diisi hasil eksperimen E01 dan seterusnya sesuai hasil aktual notebook.

Tahap 8. Membuat folder outputs/
Folder ini memiliki dua subfolder.

8.1 Membuat outputs/figures/
Klik Add file → Create new file.

Ketik:

outputs/figures/.gitkeep
3. Isi dengan:

Folder untuk menyimpan grafik dan visualisasi hasil proyek.
4. Klik Commit changes.

Pesan commit:

Membuat folder visualisasi hasil

8.2 Membuat outputs/metrics/
Klik Add file → Create new file.

Ketik:

outputs/metrics/.gitkeep
3. Isi dengan:

Folder untuk menyimpan hasil evaluasi dan metrik model.
4. Klik Commit changes.

Pesan commit:

Membuat folder metrik evaluasi

Tahap 9. Membuat folder models/
Klik Add file → Create new file.

Ketik:

models/.gitkeep
3. Isi:

Folder untuk menyimpan artefak model apabila relevan.
4. Klik Commit changes.

Pesan commit:

Membuat folder artefak model

Tidak wajib mengunggah file model jika tidak diperlukan atau ukurannya terlalu besar.

Tahap 10. Membuat folder dashboard/
Klik Add file → Create new file.

Ketik:

dashboard/README.md
3. Isi:

# Dashboard

Folder ini berisi dashboard visualisasi proyek
klasifikasi sentimen PRDECT-ID.

Dashboard digunakan untuk menyajikan:
- Ringkasan data
- Hasil klasifikasi sentimen
- Perbandingan model
- Hasil eksperimen
- Analisis keputusan bisnis
4. Klik Commit changes.

Pesan commit:

Membuat folder dashboard

Jika kamu sudah memiliki file dashboard HTML, unggah ke folder ini menggunakan Add file → Upload files.

Tahap 11. Membuat folder report/
Klik Add file → Create new file.

Ketik:

report/README.md
3. Isi:

# Report

Folder ini berisi laporan akhir proyek UAS SDPM.

Dokumen laporan mencakup:
- Perumusan proyek
- Eksplorasi dan preprocessing data
- Pengembangan model
- Eksperimen dan evaluasi
- Analisis keputusan bisnis
- Tren teknologi dan Responsible AI
- Finalisasi proyek
4. Klik Commit changes.

Pesan commit:

Membuat folder laporan

Unggah laporan akhir PDF ke folder report/ setelah siap.

Tahap 12. Membuat folder presentation/
Klik Add file → Create new file.

Ketik:

presentation/README.md
3. Isi:

# Presentation

Folder ini berisi materi presentasi akhir
proyek UAS Sains Data dan Pembelajaran Mesin.

File presentasi utama:
PowerPoint (.pptx)
4. Klik Commit changes.

Pesan commit:

Membuat folder presentasi

Unggah file PPTX final ke folder tersebut.

I. Hasil akhir struktur repository
Setelah semua tahap di atas selesai, struktur yang terlihat di GitHub harus seperti berikut:

uas-sdpm-citra-pardosi-21s23016/





