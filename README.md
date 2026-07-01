# Proyek-Klasifikasi-Gambar

## Ringkasan Proyek

Proyek ini membangun model **klasifikasi gambar** (Cats vs Dogs) menggunakan **Transfer Learning** dengan **MobileNetV2** dan **fine-tuning** agar performa akurasi tinggi.

Model diekspor ke beberapa format agar mudah digunakan kembali:

- **SavedModel**
- **TensorFlow Lite (TFLite)**
- **TensorFlow.js (tfjs_model)**

## Fitur

- Transfer Learning: MobileNetV2
- Fine-tuning untuk meningkatkan akurasi
- Augmentasi data & evaluasi model
- Ekspor multi-format (SavedModel, TFLite, TFJS)

## Struktur Direktori

- `notebook.ipynb` : notebook berisi langkah persiapan data, pelatihan, evaluasi, dan ekspor model.
- `saved_model/` : artefak model SavedModel.
- `tflite/` : model TFLite dan `label.txt`.
- `tfjs_model/` : model siap pakai untuk TensorFlow.js.
- `best_model.h5` : bobot model terbaik.
- `history.json` : history training.

## Cara Menjalankan (opsional)

1. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
2. Jalankan notebook:
   - Buka `notebook.ipynb` di Jupyter Notebook / Google Colab.

## Lisensi

Silakan sesuaikan dengan lisensi dataset dan penggunaan model pada submission Anda.

## Author

**Muhamad Yazid Zinky Arisona**
