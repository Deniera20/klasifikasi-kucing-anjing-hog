# klasifikasi-kucing-anjing-hog
Klasifikasi gambar kucing vs anjing (25.000 image) menggunakan ekstraksi fitur HOG dan perbandingan model SVM, Logistic Regression, dan Decision Tree. Akurasi terbaik: SVM 76,5%.

# Klasifikasi Gambar Kucing vs Anjing dengan HOG + Machine Learning

Proyek UAS mata kuliah Artificial Intelligence, Departemen Teknik Informatika,
Fakultas Industri Kreatif, Universitas Teknologi Bandung.

## Deskripsi
Sistem klasifikasi biner untuk membedakan gambar kucing dan anjing menggunakan
ekstraksi fitur Histogram of Oriented Gradients (HOG) dan tiga model machine
learning klasik, lalu membandingkan performanya.

## Dataset
- Sumber: open dataset gambar kucing dan anjing
- Jumlah: 25.000 gambar (12.500 kucing + 12.500 anjing), seimbang
- Struktur folder:
  ```
  dataset/
  ├── kucing/   (cat.0.jpg, cat.1.jpg, ...)
  └── anjing/   (dog.0.jpg, dog.1.jpg, ...)
  ```

## Preprocessing
1. Resize gambar ke 128 x 128 px
2. Konversi ke grayscale
3. Normalisasi implisit lewat block normalization L2-Hys pada HOG
4. Split data 80:20 (20.000 train, 5.000 test), stratified, `random_state=42`

## Ekstraksi Fitur (HOG)
| Parameter | Nilai |
|---|---|
| Orientations | 9 |
| Pixels per cell | 8 x 8 |
| Cells per block | 2 x 2 |
| Block norm | L2-Hys |

Hasilnya adalah vektor fitur berdimensi 8.100 per gambar.

## Model
- **SVM** (kernel RBF)
- **Logistic Regression** (`max_iter=1000`)
- **Decision Tree**

## Hasil

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| SVM | 0,765 | 0,765 | 0,765 | 0,765 |
| Logistic Regression | 0,719 | 0,719 | 0,719 | 0,719 |
| Decision Tree | 0,583 | 0,583 | 0,583 | 0,583 |

**Kesimpulan:** kombinasi HOG + SVM memberikan performa terbaik (akurasi 76,5%).
Logistic Regression terbatas karena bersifat linear, sedangkan Decision Tree
mudah overfitting pada fitur berdimensi tinggi.

## Cara Menjalankan
```bash
pip install opencv-python scikit-image scikit-learn numpy pandas joblib
cd script
python main.py
```
Output: `hasil_perbandingan_model.csv` dan model tersimpan (`model_*.pkl`).

## Screenshot Hasil Program
![Hasil training model](images/hasil-program-2.jpg)
![Perbandingan model](images/hasil-program-3.jpg)

## Teknologi
Python, OpenCV, scikit-image, scikit-learn, NumPy, Pandas, Joblib

## Dataset & Berkas Lengkap
[Google Drive](https://drive.google.com/drive/folders/1DrlqqW5rfCftbkVys56CrOywRQXA3r44)

## Penulis
Deniera Rafiu Farras Hady (23552012010), TIF RM 22 B
Dosen pengampu: Dedi Rosadi, S.Kom.
