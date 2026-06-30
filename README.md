##  Projects Included

1. **AI-Powered Resume Ranker**
2. **Plant Disease Detection from Leaf Images**

---

#  Project 1: AI-Powered Resume Ranker

An intelligent recruitment system that automatically analyzes and ranks resumes based on a given job description using Natural Language Processing (NLP) and Machine Learning techniques.
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image1.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image2.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image3.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image4.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image5.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image6.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image7.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image8.png)
![GUI](AI%20powered%20Resume%20Ranker/screenshots/image9.png)




##  Features

-  PDF Resume Parsing
-  SpaCy NLP Preprocessing
-  TF-IDF Vectorization
-  Smart Skills Matching (150+ Skills)
-  Implied Skills Detection using BERT
-  Multi-factor Resume Scoring
-  Experience Auto Detection
-  HR Report Excel Download
-  Modern React User Interface

##  Tech Stack

### Backend
- Python
- Flask
- SpaCy
- Scikit-learn
- pdfplumber
- pandas

### Frontend
- React.js
- Axios
- CSS3

## ⚙️ Installation

### Backend

```bash
cd ResumeRanker/backend
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python app.py
```

### Frontend

```bash
cd ResumeRanker/frontend
npm install
npm start
```

##  Usage

1. Open `http://localhost:3000`
2. Enter Job Title and Job Description
3. Upload one or more PDF resumes
4. Click **Rank Resumes**
5. View ranked candidates
6. Download the HR Excel report

##  Resume Scoring Formula

```
Final Score =
(TF-IDF × 15%)
+ (Skills Match × 70%)
+ (Keywords × 15%)

Grades

65%+  → Excellent
45%+  → Good
25%+  → Average
Below → Poor
```

---

#  Project 2: Plant Disease Detection from Leaf Images

A Deep Learning application that detects plant diseases from leaf images using a Convolutional Neural Network (CNN). The trained model is deployed with Streamlit for real-time predictions.

![GUI](Plant%20Disease%20Prediction/screenshots/image.png)
![GUI](Plant%20Disease%20Prediction/screenshots/image1.png)
![GUI](Plant%20Disease%20Prediction/screenshots/image2.png)
![GUI](Plant%20Disease%20Prediction/screenshots/image3.png)
##  Features

-  Plant disease detection from leaf images
-  Upload images through Streamlit
-  CNN model built with TensorFlow & Keras
-  Displays prediction confidence
-  Training accuracy visualization
-  Simple and interactive UI

##  Tech Stack

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Streamlit

##  Dataset

**PlantVillage Dataset**

- 20,000+ leaf images
- 15 healthy and diseased plant classes

##  Installation

```bash
cd Plant-Disease-Detection
pip install -r requirements.txt
```

##  Run the Project

### Train the Model

```bash
python train.py
```

### Launch the Application

```bash
python -m streamlit run app.py
```

The application will automatically open in your browser.

## 📈 Model Performance

| Parameter | Value |
|-----------|-------|
| Model | CNN |
| Dataset | PlantVillage |
| Classes | 15 |
| Image Size | 128 × 128 |
| Optimizer | Adam |
| Loss | Categorical Crossentropy |
| Framework | TensorFlow / Keras |

### Sample Prediction

| Input | Prediction | Confidence |
|--------|------------|------------|
| Potato Leaf | Potato Late Blight | 97.97% |

---

#  Repository Structure

```text
AI-ML-Projects/
│
├── ResumeRanker/
│   ├── backend/
│   ├── frontend/
│   └── README.md
│
├── Plant-Disease-Detection/
│   ├── dataset/
│   ├── models/
│   ├── uploads/
│   ├── screenshots/
│   ├── train.py
│   ├── predict.py
│   ├── app.py
│   ├── requirements.txt
│   └── README.md
│
└── README.md
```

---

#  Skills Demonstrated

- Machine Learning
- Deep Learning
- Natural Language Processing (NLP)
- Computer Vision
- Resume Parsing
- Feature Engineering
- CNN Image Classification
- TensorFlow & Keras
- Flask API Development
- React.js
- Streamlit
- Scikit-learn
- Python

---


---

#  Author

**Sujitha B**

- GitHub: https://github.com/sujibaskar
- Email: bsujitha186@gmail.com

---

##  If you found these projects useful, consider giving this repository a Star!
```
````
