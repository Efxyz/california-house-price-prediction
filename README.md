# 🏠 California House Price Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

An automated valuation model that estimates the median house value of a district from its location, income level and housing characteristics.

**Topics:** regression · geospatial EDA · feature engineering · real estate

> 🇹🇷 Türkçe açıklama için [aşağıya bakın](#-türkçe).

## 📊 Results

| Model | RMSE ($) | MAE ($) | R² |
|---|---|---|---|
| **Gradient Boosting** | **43,538** | **29,115** | **0.855** |
| Random Forest | 46,947 | 31,139 | 0.831 |
| Linear Regression | 66,803 | 48,966 | 0.658 |

## ✨ Highlights

- Price map of all districts and an **error map** showing where the model struggles.
- Engineered ratios: rooms / bedrooms / population **per household**.
- Missing `total_bedrooms` imputed with the median **inside** the pipeline; split stratified by income band.
- Strongest drivers: **location (lat/long)**, **median income**, crowding and **ocean proximity**.

<p align="center"><img src="figures/01_price_map.png" width="850" alt="Median house value across California"><br><em>Median house value across California</em></p>

<p align="center"><img src="figures/06_feature_importance.png" width="850" alt="Price drivers"><br><em>Price drivers</em></p>

## 🔍 Approach

Geographic EDA → per-household feature engineering → median imputation + scaling + one-hot (ocean proximity) → Linear Regression, Random Forest, Gradient Boosting tuned with 5-fold CV → RMSE/MAE/R² → error map and permutation importance → investment recommendation.

The notebook is organized in five sections: **1. Data loading & EDA → 2. Preprocessing → 3. Modeling → 4. Evaluation → 5. Conclusions & recommendations**, with every step explained in English and Turkish.

## 📁 Project structure

```
california-house-price-prediction/
├── california_house_price_prediction.ipynb       # full analysis (executed, with outputs)
├── data/housing.csv                              # dataset
├── figures/                                      # charts exported by the notebook
├── requirements.txt
└── LICENSE
```

## 🚀 How to run

```bash
git clone https://github.com/Efxyz/california-house-price-prediction.git
cd california-house-price-prediction
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook california_house_price_prediction.ipynb
```

## 📦 Dataset

California Housing Prices (1990 census) — 20,640 districts × 10 columns. Source: [Kaggle](https://www.kaggle.com/datasets/camnugent/california-housing-prices). The data belongs to its original authors and is included here for reproducibility.

---

## 🇹🇷 Türkçe

### California House Price Prediction

Bölgenin konumu, gelir düzeyi ve konut özelliklerinden medyan ev değerini tahmin eden regresyon projesi.
- Gradient Boosting **R² ≈ 0,86**, ortalama mutlak hata **~29 bin $**.
- Fiyatı en çok etkileyenler: **konum**, **medyan gelir**, hane başı nüfus ve **okyanusa yakınlık**.
- Eksik yatak odası verisi pipeline içinde medyanla dolduruldu; hane başına oranlar türetildi.
- Yatırım önerisi: kıyı metropollerine yakın iç bölgeler en iyi fiyat/potansiyel dengesini sunuyor.

**Çalıştırmak için:** `pip install -r requirements.txt` ardından `jupyter notebook california_house_price_prediction.ipynb`.

---

👤 **Efe Işık** · [GitHub @Efxyz](https://github.com/Efxyz)
