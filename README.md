# 🚀 Enterprise Credit Risk Scoring & Business Simulation Engine

## 📖 Project Overview
Proyek ini mengimplementasikan sistem penilaian risiko kredit end-to-end yang mengintegrasikan teknik **Machine Learning** dengan **Economic Logic Simulation**. Sistem ini memprediksi *Probability of Default* (PD) dan mentransformasikannya menjadi *Scorecard* FICO-style untuk mendukung otomatisasi keputusan kredit perbankan.

## 🎯 Business Questions Answered
1. **Critical Threshold:** Pada level *Debt-to-Income* (DTI) berapa risiko nasabah mulai tidak terkendali?
2. **Policy Resilience:** Apakah strategi *down-selling* (restrukturisasi plafon) efektif menurunkan risiko secara signifikan?
3. **Safety Guardrails:** Bagaimana model merespon kondisi *stress-test* saat nasabah "terbaik" meminta limit di luar kapasitas finansialnya?

## 🛠️ Metodologi Teknis Lengkap

### 1. Data Preprocessing & Cleaning
* **Outlier Mitigation:** Menghapus data biologis anomali (seperti usia > 100 tahun) yang berpotensi menciptakan bias pada pola distribusi umur.
* **Smart Imputation:** Penanganan *missing values* pada fitur krusial:
    * `person_emp_length`: Diimputasi menggunakan median untuk menjaga stabilitas data masa kerja.
    * `loan_int_rate`: Diimputasi berdasarkan rata-rata suku bunga untuk memastikan integritas perhitungan biaya pinjaman.

### 2. Feature Engineering Strategy
* **Categorical Encoding:** Transformasi fitur kualitatif (`loan_intent`, `home_ownership`, `loan_grade`) menggunakan *One-Hot Encoding* atau *Ordinal Mapping*.
* **Quantile Binning (Decile Analysis):** Fitur `loan_percent_income` dibagi menjadi 10 kelompok (desil) untuk menangkap hubungan non-linear dan efek eksponensial beban hutang terhadap risiko.
* **Feature Scaling:** Normalisasi fitur numerik untuk memastikan stabilitas konvergensi algoritma *Gradient Boosting*.

### 3. Modeling & Optimization Strategy
* **Algorithm:** Menggunakan **XGBoost** dan **LightGBM** yang dioptimasi untuk data tabular berskala besar.
* **Automated Tuning (Optuna):** Menggunakan Bayesian Optimization untuk mencari hyperparameter terbaik (Learning Rate, Tree Depth, Gamma, dll) dalam ruang pencarian yang luas secara efisien.
* **Imbalance Handling:** Menggunakan parameter `scale_pos_weight` untuk memberikan bobot lebih pada kelas "Default", memastikan model sensitif terhadap sinyal gagal bayar.

### 4. Evaluation Metrics: The "Gold Standard"
Model tidak dipilih berdasarkan Akurasi, melainkan metrik yang tahan terhadap ketimpangan data (*Class Imbalance*):
* **AUPRC (Area Under the Precision-Recall Curve):** **METRIK UTAMA**. Digunakan karena dataset memiliki *imbalance ratio* yang signifikan. AUPRC fokus pada presisi dan *recall* terhadap nasabah gagal bayar tanpa terpengaruh oleh dominasi nasabah lancar.
* **Recall (Sensitivity):** Memastikan bank meminimalkan kerugian dengan menangkap sebanyak mungkin potensi gagal bayar (*False Negatives* minimal).
* **ROC-AUC:** Mengukur daya pembeda umum antar kelas.
* **Average Precision:** Digunakan untuk memvalidasi stabilitas model pada data pengujian.

## 📈 Key Insights & Project Outcomes

### **Model Terbaik (Key Insight)**
Model final dipilih berdasarkan skor **AUPRC Tertinggi (~0.90)**. Ini menunjukkan model memiliki kemampuan luar biasa dalam mengidentifikasi nasabah berisiko tinggi tanpa terlalu banyak melakukan penolakan salah (*False Alarm*) pada nasabah baik.

### **Business Testing Results:**
* **Unit Test 1 (Down-selling):** Model secara cerdas mendeteksi penurunan risiko saat plafon dipotong 70%, yang dibuktikan dengan kenaikan *Credit Score* secara otomatis.
* **Unit Test 2 (Stress Test):** Model menunjukkan ketegasan kebijakan dengan mengubah status menjadi *DECLINE* saat nasabah memaksakan beban hutang 5x lipat, meskipun riwayat kredit awalnya bersih.

## 💻 Tech Stack
* **Language:** Python 3.12+
* **Core Libraries:** Pandas, NumPy, Scikit-Learn
* **ML Engines:** XGBoost, LightGBM, Optuna
* **Visualization:** Seaborn (Custom Risk Palette: Green/Red)
