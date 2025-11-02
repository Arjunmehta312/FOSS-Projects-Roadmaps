# Email Spam Detector - System Architecture

## System Overview

```
User Interface (Frontend)
    |
    v
API Server (Backend)
    |
    v
ML Model (Classifier)
    |
    v
Data Processing Pipeline
```

## Components

### 1. Frontend
- Single-page web application
- Email input interface
- Results display
- Built with HTML, CSS, JavaScript

### 2. Backend API
- Flask/FastAPI server
- RESTful endpoints
- Request validation
- Error handling

### 3. Machine Learning Model
- Preprocessing module
- Feature extraction
- Trained classifier
- Prediction engine

### 4. Data Storage
- Training dataset
- Model files (pickled)
- Optional: User query history

## Data Flow

1. User submits email text through frontend
2. Frontend sends HTTP POST request to API
3. Backend preprocesses email text
4. Features are extracted from preprocessed text
5. Model makes prediction
6. Results returned to frontend
7. User sees spam/legitimate classification with confidence score

## File Structure

```
email-spam-detector/
├── data/
│   ├── raw/
│   └── processed/
├── models/
│   └── trained_model.pkl
├── src/
│   ├── preprocessing.py
│   ├── model_training.py
│   ├── api.py
│   └── utils.py
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
├── tests/
├── requirements.txt
└── README.md
```

