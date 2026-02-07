# Tugas-Besar-Kecerdasan-Artifisial
Prediksi Risiko Stroke Menggunakan Machine Learning

📋 Gambaran Umum

Proyek ini mengembangkan model machine learning untuk memprediksi risiko stroke berdasarkan faktor klinis dan gaya hidup. Model yang dibangun berfokus pada interpretabilitas tinggi sehingga dapat digunakan sebagai alat bantu keputusan dalam konteks klinis.

🎯 Tujuan
- Membangun model prediksi stroke yang akurat dan mudah diinterpretasi
- Mengidentifikasi faktor risiko utama yang berkontribusi terhadap stroke
- Menyediakan sistem skrining yang dapat mendukung tenaga kesehatan
- Memberikan rekomendasi tindakan preventif berdasarkan profil risiko individu

📊 Dataset
- Sumber: Kaggle Stroke Prediction Dataset
- Jumlah Sampel: 5.110 data pasien
- Fitur: 11 atribut klinis dan demografis
- Target: Status stroke (1 = ya, 0 = tidak)

🏗️ Arsitektur Model
Proyek ini membandingkan dua algoritma machine learning:
1. Decision Tree
  - Keunggulan: Interpretabilitas tinggi, aturan keputusan transparan
  - Hyperparameter Tuning: max_depth=3, min_samples_split=10, min_samples_leaf=5
  - Class Weight: 'balanced' untuk menangani imbalanced data
2. Logistic Regression
  - Keunggulan: Interpretabilitas melalui odds ratio, stabil secara statistik
  - Hyperparameter Tuning: C=0.01, penalty='l2', class_weight='balanced'
  - Threshold Optimal: 0.639 (dioptimalkan untuk konteks klinis)

⚙️ Teknik Preprocessing
- Handling Missing Values: Imputasi median untuk data numerik
- Outlier Treatment: Winsorizing untuk fitur numerik
- Scaling: RobustScaler untuk normalisasi
- Encoding: One-hot encoding untuk variabel kategorikal
- Class Imbalance: SMOTE dan class_weight balancing

📈 Hasil Evaluasi
- Model terbaik (Logistic Regression) mencapai performa:
- Recall: 75.68% (mendeteksi 28 dari 37 kasus stroke)
- Precision: 22.95%
- ROC-AUC: 0.824
- F2-Score: 0.4253

🔍 Faktor Risiko Penting
- Analisis odds ratio mengidentifikasi faktor dominan:
- Usia: Meningkatkan risiko 6.76 kali (faktor terkuat)
- Kadar Glukosa: Peningkatan risiko 1.22 kali
- Hipertensi: Peningkatan risiko 1.19 kali
- Status Merokok: Pengaruh signifikan terhadap risiko

💡 Fitur Utama Sistem
- Prediksi Real-time: Memprediksi risiko stroke untuk pasien baru
- Tingkat Risiko: Klasifikasi risiko (Rendah, Sedang, Tinggi, Sangat Tinggi)
- Rekomendasi Tindakan: Saran medis terpersonalisasi
- Visualisasi: Dashboard interpretasi model dan hasil prediksi
