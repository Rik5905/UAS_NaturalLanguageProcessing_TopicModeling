

# 📌 NLP Topic Modelling – Indonesian News Dataset

Proyek ini merupakan bagian dari **Ujian Akhir Semester (UAS)** mata kuliah  
**DSF06 – Natural Language Processing**.

Tujuan proyek ini adalah menerapkan teknik **Topic Modelling** untuk menemukan topik atau tema utama pada kumpulan berita berbahasa Indonesia menggunakan beberapa pendekatan *machine learning*.

---

## 🎯 Tujuan Proyek

- Menerapkan proses **text preprocessing** pada data teks berbahasa Indonesia
- Melakukan **Exploratory Data Analysis (EDA)** pada korpus berita
- Membangun dan membandingkan model **Topic Modelling**
- Mengevaluasi kualitas topik menggunakan metrik **Topic Coherence**
- Menginterpretasikan dan memvisualisasikan topik yang dihasilkan

---

## 📂 Dataset

- **Nama Dataset:** Indonesian News Dataset  
- **Sumber:** Kaggle  
- **Bahasa:** Bahasa Indonesia  
- **Jumlah Dokumen:** ±37.000 artikel berita  
- **Atribut Utama:** `content` (isi berita)

### 📥 Cara Mendapatkan Dataset
1. Kunjungi https://www.kaggle.com/datasets/iqbalmaulana/indonesian-news-dataset
2. Download dataset dalam format `.csv`
3. Simpan dataset ke folder: data/data.csv


---

## 🗂️ Struktur Proyek

```bash
UAS_NLP/
│
├── data/
│ └── data.csv
│
├── notebook.ipynb
├── requirements.txt
└── README.md
```

---

## ⚙️ Teknologi & Library

### Bahasa Pemrograman
- **Python 3.8+**

### Library yang Digunakan
- pandas
- numpy
- matplotlib
- seaborn
- nltk
- scikit-learn
- gensim
- wordcloud

---

## 📦 Instalasi

Gunakan file `requirements.txt` untuk menginstal seluruh dependensi:

```bash
pip install -r requirements.txt
```

---
## ▶️ Cara Menjalankan Proyek

- Pastikan dataset berada di folder data/
- Buka folder proyek menggunakan Visual Studio Code
- Jalankan file notebook.ipynb
- Jalankan seluruh cell secara berurutan

Notebook mencakup:
- Text Preprocessing
- Exploratory Data Analysis (EDA)
- Topic Modelling (LSA, LDA, NMF)
- Hyperparameter Tuning
- Evaluasi & Visualisasi Topik


---

## 🧠 Metode yang Digunakan
🔹 Text Preprocessing
- Normalisasi teks (lowercase)
- Penghapusan URL & karakter non-alfabet
- Penghapusan stopwords Bahasa Indonesia
- Penghapusan stopwords berbasis domain berita
- Penghapusan data kosong

🔹 Representasi Teks
- Bag of Words → LDA
- TF-IDF → LSA & NMF

🔹 Topic Modelling
- Latent Semantic Analysis (LSA)
- Latent Dirichlet Allocation (LDA)
- Non-negative Matrix Factorization (NMF)

🔹 Evaluasi
- Topic Coherence (c_v)

🔹 Visualisasi
- Word Cloud topik LDA

--- 

## 📊 Hasil Singkat
 
Berdasarkan hasil evaluasi:

* LDA dengan 8 topik dipilih sebagai model utama

Topik yang dihasilkan mencerminkan isu utama berita nasional:
- Politik
- Ekonomi
- Hukum
- Energi
- Sosial
Model LDA menghasilkan topik yang paling seimbang dan mudah diinterpretasikan dibandingkan LSA dan NMF.

---

## 📌 Catatan

Proyek ini dikembangkan untuk keperluan akademik (UAS).
Pengembangan lanjutan dapat dilakukan dengan:

* Menambahkan metrik evaluasi lain
* Menggunakan metode berbasis embedding seperti BERTopic
* Analisis topik berdasarkan periode waktu tertentu

---
## Authors

- [@Rik5905](https://www.github.com/Rik5905)

