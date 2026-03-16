# 📩 SMS Spam Detection using Naive Bayes

## 📌 Project Overview

Spam messages are a major problem in modern communication systems.
This project builds a **Machine Learning model** that automatically classifies SMS messages as:

* **Spam** 📛 (unwanted promotional or fraudulent messages)
* **Ham** ✅ (legitimate messages)

The project uses **Natural Language Processing (NLP)** techniques and a **Naive Bayes classifier** to detect spam messages with high accuracy.

---

# 📊 Dataset

Dataset used: **SMS Spam Collection Dataset**

🔗 https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

### Dataset Details

| Feature | Description               |
| ------- | ------------------------- |
| label   | Message type (spam / ham) |
| message | SMS text                  |

* Total messages: **5572**
* Spam messages: **747**
* Ham messages: **4825**

---

# ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* NLTK
* TF-IDF Vectorization

---

# 🔍 Project Workflow

The project follows a complete **Machine Learning pipeline**:

### 1️⃣ Data Loading

Load the dataset and inspect the structure.

### 2️⃣ Exploratory Data Analysis (EDA)

* Label distribution
* Message length analysis
* Spam vs Ham comparison

### 3️⃣ Data Visualization

Visualizations include:

* Count plots
* Histogram of message length
* Box plots
* Distribution plots

### 4️⃣ Text Preprocessing

Steps applied:

* Lowercasing
* Removing punctuation
* Removing stopwords
* Stemming using **PorterStemmer**

### 5️⃣ Feature Engineering

Using **TF-IDF Vectorization** to convert text into numerical features.

### 6️⃣ Model Training

Model used:

Naive Bayes (MultinomialNB)

### 7️⃣ Model Evaluation

Evaluation metrics:

* Accuracy
* Confusion Matrix
* Precision
* Recall
* F1-score

---

# 📈 Results

The Naive Bayes classifier achieved high performance in detecting spam messages.

Example metrics:

Accuracy: **~97%**

Confusion Matrix:

|             | Predicted Ham | Predicted Spam |
| ----------- | ------------- | -------------- |
| Actual Ham  | High          | Very Low       |
| Actual Spam | Low           | High           |

---

# 📊 Example Visualizations

Some visualizations included in the project:

* Spam vs Ham distribution
* Message length distribution
* Boxplot for message length
* Confusion matrix heatmap

---

# 📁 Project Structure

```
SMS-Spam-Detection
│
├── data
│   └── spam.csv
│
├── notebooks
│   └── spam_detection.ipynb
│
├── images
│   └── visualizations.png
│
├── README.md
│
└── requirements.txt
```

---

# 🚀 How to Run the Project

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/SMS-Spam-Detection.git
```

### 2️⃣ Navigate to project folder

```bash
cd SMS-Spam-Detection
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Run the notebook

```bash
jupyter notebook
```

Open:

```
spam_detection.ipynb
```

---

# 🧪 Example Prediction

Example SMS:

```
Congratulations! You have won a free ticket.
```

Prediction:

```
Spam
```

---

# 💡 Future Improvements

Possible improvements for the project:

* Add **WordCloud visualization**
* Compare multiple models:

  * Logistic Regression
  * Support Vector Machine (SVM)
  * Random Forest
* Deploy the model using **Streamlit**
* Build a **real-time spam detection web app**

---

# 👨‍💻 Author

**Heema**

Machine Learning & Deep Learning Enthusiast

---

# ⭐ If you like this project

Give it a **Star ⭐ on GitHub**
