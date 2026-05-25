# LLMS-for-HateSpeech-Detection

## Overview

LLMS-for-HateSpeech-Detection is a Machine Learning and Natural Language Processing (NLP) based web application designed to detect and classify hate speech from textual content. The project uses text preprocessing, TF-IDF vectorization, and an XGBoost model to analyze user input and predict whether the text contains hate speech.

This project demonstrates the practical implementation of NLP techniques and machine learning models for social media text analysis and harmful content detection.

---

## Features

* Detects hate speech from user text input
* Machine Learning based prediction system
* TF-IDF Vectorizer for text feature extraction
* XGBoost model for classification
* Simple and interactive web interface using Flask
* CSV dataset support for training and testing
* Easy deployment and integration

---

## Technologies Used

### Programming Language

* Python

### Libraries and Frameworks

* Flask
* Scikit-learn
* Pandas
* NumPy
* Pickle
* XGBoost
* NLTK

### Frontend

* HTML
* CSS

---

## Project Structure

```bash
LLMS-for-HateSpeech-Detection/
│
├── Code/
│   ├── app.py
│   ├── templates/
│   ├── static/
│   ├── tweets.csv
│   ├── labeled_data.csv
│   ├── TfidfVectorizer.pickle
│   ├── xgbmodel.pickle
│   └── Untitled.ipynb
│
├── README.md
```

---

## Dataset

The project uses datasets containing labeled tweets and social media text data for hate speech classification.

Datasets used:

* tweets.csv
* labeled_data.csv

---

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/jyothi-samberpu/LLMS-for-HateSpeech-Detection.git
```

### Step 2: Navigate to the Project Folder

```bash
cd LLMS-for-HateSpeech-Detection
```

### Step 3: Install Required Libraries

```bash
pip install flask pandas numpy scikit-learn xgboost nltk
```

### Step 4: Run the Application

```bash
python app.py
```

---

## How It Works

1. User enters text in the web interface.
2. Text preprocessing is performed.
3. TF-IDF Vectorizer converts text into numerical features.
4. XGBoost model predicts the class.
5. The application displays whether the text contains hate speech or not.

---

## Future Enhancements

* Integration with Large Language Models (LLMs)
* Real-time social media monitoring
* Multi-language hate speech detection
* Improved UI/UX design
* Deep learning based classification
* Deployment on cloud platforms

---

## Applications

* Social media moderation
* Cyberbullying detection
* Online community management
* Content filtering systems
* AI-based moderation tools

---
## Author

### Jyothi Samberpu

GitHub Profile:
[https://github.com/jyothi-samberpu](https://github.com/jyothi-samberpu)

---

## License

This project is developed for educational and research purposes.
