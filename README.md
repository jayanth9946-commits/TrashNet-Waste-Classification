# TrashNet-Waste-Classification
TrashNet Waste Classification is a deep learning-based web application that uses Convolutional Neural Networks (CNN) and TensorFlow to automatically classify waste images into six categories: Cardboard, Glass, Metal, Paper, Plastic, and Trash. Built using Python and Flask, the application allows users to upload waste images and receive real-time classification results through a simple and user-friendly web interface. The project aims to support efficient waste segregation and promote better waste management practices.
# ♻️ TrashNet Waste Classification

A deep learning-powered web application that classifies waste images into six categories using TensorFlow and Flask.

## 🚀 Overview

This project helps automate waste segregation by classifying uploaded images into one of the following categories:

- 📦 Cardboard
- 🍾 Glass
- 🥫 Metal
- 📄 Paper
- 🧴 Plastic
- 🗑️ Trash

The application combines a Convolutional Neural Network (CNN) with a Flask backend to provide real-time predictions through a clean web interface.

---

## 🛠️ Tech Stack

### Machine Learning
- TensorFlow / Keras
- NumPy

### Backend
- Flask

### Frontend
- HTML
- CSS

### Deployment
- Render

---

## ✨ Features

- Upload waste images through a web interface
- Real-time image classification
- Six-category waste prediction
- Image validation and preprocessing
- User-friendly result page
- Responsive and modern UI

---

## 📂 Project Structure

```text
TrashNet-Waste-Classification/
│
├── model/
│   └── TrashNetModel.keras
│
├── static/
│   ├── home.css
│   └── predict.css
│
├── template/
│   ├── home.html
│   └── predict.html
│
├── app.py
├── requirements.txt
├── Procfile
└── README.md
```

---

## 🧠 Model Pipeline

### Image Preprocessing

- Decode uploaded image
- Resize to 224 × 224
- Normalize pixel values
- Convert to model input tensor

### Prediction

The trained CNN predicts one of six classes:

| Class Index | Category |
|------------|----------|
| 0 | Cardboard |
| 1 | Glass |
| 2 | Metal |
| 3 | Paper |
| 4 | Plastic |
| 5 | Trash |

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/ChSumedh/TrashNet-Waste-Classification.git
cd TrashNet-Waste-Classification
```

### Create Virtual Environment

```bash
python -m venv myvenv
```

### Activate Environment

#### Windows

```bash
myvenv\Scripts\activate
```

#### Linux / Mac

```bash
source myvenv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Locally

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

---

## 📸 Application Workflow

1. Upload an image of waste material.
2. Application preprocesses the image.
3. TensorFlow model performs inference.
4. Predicted category is displayed on the results page.

## 📚 What I Learned

- Convolutional Neural Networks (CNNs)
- TensorFlow model deployment
- Flask backend development
- Image preprocessing pipelines
- Frontend-backend integration
- End-to-end machine learning application development
