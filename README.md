# 🏠 House Price Prediction — ML-Powered Web Application

> A full-stack machine learning web application that predicts house prices based on key property features, with a Flask backend and a clean HTML/CSS frontend.

---

## 📌 Overview

Buying or selling a house is one of life's biggest financial decisions. This project makes pricing more transparent by predicting house prices using machine learning — accessible to anyone through a simple web form, no technical knowledge required.

Built end-to-end: from raw data and model training to a deployed web application with a user-friendly interface.

---

## 🎯 Features

- 🌐 Web-based interface — input property details and get an instant price prediction
- 🤖 Machine learning model trained on real housing data
- 📊 Full data pipeline: EDA → Feature Engineering → Model Training → Deployment
- ⚡ Real-time predictions via Flask REST backend
- 📱 Responsive HTML/CSS frontend — works on desktop and mobile

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.x |
| ML Model | Linear Regression (scikit-learn) |
| Backend | Flask |
| Frontend | HTML5, CSS3 |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Dataset | Kaggle Housing Dataset |
| IDE | Jupyter Notebook, VS Code |

---

## 🧠 How It Works

```
User inputs property details (area, bedrooms, location, etc.)
                ↓
        Flask receives POST request
                ↓
     Data preprocessed (scaling, encoding)
                ↓
   Linear Regression model predicts price
                ↓
      Result displayed on web page
```

**Model pipeline:**
1. **EDA** — Explored correlations, distributions, and outliers
2. **Feature Engineering** — Encoded categorical variables, handled missing values, scaled numerical features
3. **Model Training** — Linear Regression with cross-validation
4. **Evaluation** — R² Score and Mean Absolute Error on test set
5. **Deployment** — Integrated with Flask web app

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/yadavkushal01/House_Price_Prediction.git
cd House_Price_Prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the Flask app
python app.py
```

Then open `http://localhost:5000` in your browser, fill in the property details, and get your price prediction instantly!

---

## 📁 Project Structure

```
House_Price_Prediction/
│
├── app.py                  # Flask web application
├── model.pkl               # Trained ML model (serialized)
├── templates/
│   └── index.html          # Frontend HTML page
├── static/
│   └── style.css           # CSS styling
├── notebook.ipynb          # EDA + model training notebook
├── dataset.csv             # Housing dataset
└── requirements.txt        # Python dependencies
```

---

## 📈 Model Performance

| Metric | Score |
|--------|-------|
| Algorithm | Linear Regression |
| R² Score | ~0.82 |
| Features Used | Area, Bedrooms, Bathrooms, Location, Age, etc. |

---

## 🔮 Future Improvements

- [ ] Try advanced models (Random Forest, XGBoost) for higher accuracy
- [ ] Add location-based filtering using maps API
- [ ] Deploy on Render / Railway cloud platform
- [ ] Add price trend visualization charts

---

## 👨‍💻 Author

**Kushal Yadav** — B.Tech AI & ML, ADGITM New Delhi  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/kushal-yadav-067ab4334)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/yadavkushal01)

---

> ⭐ If you found this project useful, please consider giving it a star!
