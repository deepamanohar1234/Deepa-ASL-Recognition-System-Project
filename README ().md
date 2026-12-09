
# Project Title


# American Sign Language Recognition System

# Description
Sign Language Recognition System is a real-time computer vision project that uses deep learning to bridge communication gaps by translating American Sign Language alphabets into text via a live webcam feed.

## 📋 Overview

This project implements an end-to-end pipeline for recognizing static ASL hand signs (A-Z). A Convolutional Neural Network (CNN) is trained on ASL gesture images and integrated with OpenCV to capture live video frames, process regions of interest (ROI), and display real-time character predictions along with confidence scores.

---

## ✨ Features

* *ASL Alphabet Classification:* Recognizes American Sign Language hand gestures using a custom Convolutional Neural Network (CNN).
* *Real-Time Webcam Inference:* Captures and processes live video feeds seamlessly using OpenCV.
* *Live On-Screen Feedback:* Displays the predicted alphabet and model confidence score directly over the video stream.

---

## 🛠️ Tech Stack

* *Language:* Python 3.x
* *Deep Learning:* TensorFlow / Keras (or PyTorch)
* *Computer Vision:* OpenCV (cv2)
* *Data Processing:* NumPy, Pandas, Scikit-learn
* *Data Visualization:* Matplotlib

---

## 📁 Project Structure
```text
asl-recognition-project/
├── data/
│   ├── raw/                     # Original dataset (images/videos)
│   └── processed/               # Preprocessed hand landmarks or cropped images
├── models/
│   ├── asl_cleaned_hand_model.keras
│   └── asl_class_names.json
├── notebooks/
│   └── ASL_data.ipynb           # Data exploration, preprocessing, and model training
├── src/
│   ├── _init_.py
│   ├── config.py                # Paths, hyperparameters, and constants
│   ├── preprocess.py            # Data cleaning and augmentation scripts
│   ├── train.py                 # Standalone training pipeline
│   └── web_cam.py               # Real-time webcam inference script
├── outputs/
│   └── screenshots/             # Saved predictions or demo captures
├── .gitignore                   # Ignore .ipynb_checkpoints, venv, raw data, etc.
├── README.md                    # Project overview, setup, and usage instructions
└── requirements.txt             # Python dependencies
```

---

## 🚀 Setup & Installation

1. *Clone the repository:*
   bash
   git clone https://github.com
   cd sign-language-recognition
   

2. *Create a virtual environment (optional but recommended):*
   bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   

3. *Install dependencies:*
   bash
   pip install -r requirements.txt
   

---

## 💻 Usage

### 1. Train the Model
Ensure the dataset is placed inside the dataset/ directory, then run:
bash
python train_model.py

This will train the CNN and save the weights to models/asl_cnn_model.h5.

### 2. Run Real-Time Recognition
Start the webcam feed and begin detecting hand signs:
bash
python real_time_detection.py

* Place your hand inside the designated Region of Interest (ROI) box on the screen.
* Press *q* to quit the application.

---

## 📊 Dataset

* *Dataset Used:* [ASL Alphabet Dataset (Kaggle)](https://kaggle.com/grassknoted/asl-alphabet-)
* *Classes:* 26 English Alphabets (A to Z) + optional classes (space, del, nothing).

---

## 📦 Deliverables Included

* Complete source code (Web_cam.ipynb)
* Trained CNN model file (ASL_model.ipynb)
