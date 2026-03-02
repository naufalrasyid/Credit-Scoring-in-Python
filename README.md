# 🚀 Advanced Credit Risk Scoring & Policy Simulation Engine

## 📖 Project Overview
Proyek ini mengimplementasikan sistem penilaian risiko kredit (*Credit Risk Scoring*) *end-to-end* yang mengintegrasikan teknik **Machine Learning** mutakhir dengan **Economic Logic Simulation**. Sistem ini tidak hanya memprediksi *Probability of Default* (PD), tetapi juga mentransformasikannya menjadi sistem *Scorecard* bergaya FICO untuk mendukung otomatisasi keputusan kredit perbankan secara *real-time*.

## 🎯 Business Goals & Questions Answered
Sistem ini dirancang untuk menjawab tantangan strategis perbankan dan manajemen risiko:
1. **Critical Thresholds:** Pada level rasio hutang terhadap pendapatan (*Debt-to-Income* / DTI) berapakah risiko nasabah mulai tidak terkendali secara eksponensial?
2. **Policy Resilience (Restrukturisasi):** Apakah strategi *down-selling* (menawarkan plafon pinjaman yang lebih rendah) terbukti secara matematis mampu mengubah nasabah dari status *Decline* (Ditolak) menjadi *Approve* (Disetujui)?
3. **Safety Guardrails (Over-leverage):** Bagaimana ketegasan model merespons kondisi *stress-test* ketika nasabah "terbaik" mencoba memaksakan limit pinjaman di luar kapasitas finansialnya?

---

## 🛠️  Methodology

### 1. Data Preprocessing & Integrity
Tahap ini berfokus pada pembersihan *noise* dan memastikan kualitas data sebelum masuk ke model:
* **Outlier Mitigation:** Menghapus anomali biologis ekstrem (seperti nasabah dengan `person_age` = 144 tahun) yang dapat mendistorsi pola distribusi usia dan riwayat kredit.
* **Smart Imputation:** Penanganan nilai yang hilang (*missing values*) secara cerdas menggunakan `SimpleImputer`. Pendekatan *median* digunakan untuk fitur yang memiliki *skewness* tinggi seperti `person_emp_length` (masa kerja) dan `loan_int_rate` (suku bunga).

### 2. Feature Engineering Strategy
Rekayasa fitur dilakukan untuk mengekstraksi sinyal risiko maksimum dari data mentah:
* **Categorical Encoding:** Menggunakan `OneHotEncoder` untuk mentransformasi fitur kualitatif nominal.
* **Numeric Scaler:** Menggunakan `RobustScaler`
* * **Missing Values:** Menggunakan `Median` 
* **Risk Binning (Deciles Analysis):** Mengelompokkan `loan_percent_income` ke dalam 10 bagian (*deciles*) untuk menangkap hubungan non-linear. Hal ini membantu model mengenali titik jenuh (*tipping point*) di mana beban pinjaman merusak probabilitas bayar.
* **Feature Scaling:** Menstandarkan distribusi data agar model dapat berkonvergensi lebih optimal dan meminimalkan bias pada fitur yang memiliki rentang nominal besar (seperti `person_income`).

### 3. Modeling Strategy (Algorithm & Imbalance Handling)
Strategi pemodelan difokuskan pada penggunaan algoritma *Tree-Based Ensembles* yang tangguh terhadap data perbankan:
* **Algorithm Selection:** Mengevaluasi dan membandingkan *State-of-the-Art Gradient Boosting algorithms*: **XGBoost, LightGBM, dan CatBoost**.
* **Imbalance Handling:** Mengatasi rasio minoritas kelas *Default* (Gagal Bayar) tanpa membuang data (seperti pada *Undersampling*). Strategi difokuskan pada manipulasi bobot penalti algoritma secara algoritmik menggunakan parameter `scale_pos_weight` dan `class_weight`.

### 4. Hyperparameter Tuning (Optuna)
Untuk mencapai performa maksimal, proyek ini menggunakan **Optuna** (Framework optimasi *Bayesian*):
* Menggunakan algoritma *Tree-structured Parzen Estimator* (TPE) untuk mencari ruang hiperparameter secara efisien.
* Memaksimalkan keseimbangan pembagian *node*, *learning rate*, dan regularisasi untuk mencegah *overfitting* pada *training set*.

---

## 📊 Evaluation Matrix: The "Gold Standard"
Dalam konteks data kredit yang sangat tidak seimbang (*highly imbalanced*), menggunakan metrik *Accuracy* adalah sebuah kesalahan fatal. Proyek ini dievaluasi menggunakan metrik yang sangat ketat:

* **AUPRC (Area Under the Precision-Recall Curve) - METRIK UTAMA:**
  Proyek ini menggunakan AUPRC sebagai acuan utama (bukan sekadar ROC-AUC). AUPRC mengukur kemampuan prediktif model yang berfokus **hanya pada kelas minoritas (Macet/Default)**. Model terbaik dalam proyek ini mampu mencapai skor AUPRC **~0.90**, menunjukkan presisi dan *recall* yang sangat konsisten tanpa terdistorsi oleh tingginya populasi nasabah lancar.
* **Recall (Sensitivity):** Fokus untuk meminimalkan *False Negatives* (nasabah macet yang diprediksi lancar), yang merupakan sumber kerugian terbesar bagi bank.
* **ROC-AUC:** Digunakan sebagai metrik komplementer untuk melihat kemampuan daya pisah umum model (*discriminative power*).

---

## 📈 Key Insight & Business Simulation (Testing Model Terbaik)

Tahap paling krusial dari proyek ini adalah menguji **Model Terbaik** (Tuned Gradient Boosting) pada kondisi simulasi dunia nyata (*Business Sanity Checks*), bukan sekadar pada data *testing* statis:

1. **Unit Test 1: Simulasi Restrukturisasi (*Down-Selling*)**
   * **Skenario:** Seorang nasabah secara historis ditolak oleh AI karena risiko gagal bayar yang tinggi.
   * **Testing:** Plafon pinjaman dipotong secara simulasi sebesar 70%.
   * **Hasil (Insight):** Model menunjukkan **Intuisi Ekonomi** yang brilian. Secara otomatis, rasio *Debt-to-Income* (DTI) nasabah turun, *Probability of Default* (PD) mengecil, dan *Credit Score* melonjak, mengubah keputusan akhir menjadi *Approve*.

2. **Unit Test 2: Stress Testing (*Over-leverage Prevention*)**
   * **Skenario:** Profil "Nasabah Sempurna" (Gaji tinggi, riwayat kredit panjang) disimulasikan meminta pinjaman ekstrem hingga 5x lipat dari biasanya.
   * **Testing:** Validasi apakah AI hanya melihat masa lalu nasabah yang bersih, atau menimbang risiko masa depan.
   * **Hasil (Insight):** Model langsung merespons dengan lonjakan probabilitas gagal bayar dan menurunkan status menjadi *Decline*. Ini membuktikan model berfungsi sempurna sebagai **Anti-NPL Guardrail** (Penahan Kredit Macet).

3. **Unit Test 3: The Golden Cutoff (Profit Optimization)**
   * **Skenario:** Mengonversi model prediktif menjadi simulasi moneter dengan memperhitungkan Pendapatan Bunga (Revenue) dan Loss Given Default (LGD) di angka 55%.
   * **Testing:** Melakukan backtesting pada data uji dengan rentang batas cutoff risiko dari 1% hingga 40%.
   * **Hasil (Insight):** Model berhasil menemukan titik cutoff optimal yang memaksimalkan Realized Profit, mencegah persetujuan membabi buta sekaligus menghindari penolakan yang terlalu konservatif.
---

## 💻 Tech Stack
* **Language:** Python 3.12+
* **Data Processing & Engineering:** Pandas, NumPy
* **Machine Learning Engines:** Scikit-Learn, XGBoost, LightGBM, CatBoost
* **Optimization:** Optuna
* **Visualization & Analytics:** Seaborn, Matplotlib (Customized Corporate Risk Dashboard)
