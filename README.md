# 🚀 Student Performance Prediction System

## Overview
This project is a full-stack, machine learning web application designed to predict a student's final grade. It demonstrates proficiency in applying an ML model (Regression) within a modern, integrated application architecture using **FastAPI** and **React/Vite**.

The system's core innovation is handling a complex **41-feature model** while maintaining excellent user experience by only requiring **10 key inputs** from the user.

## Key Features
* **Full-Stack Integration:** Seamless connection between a high-performance **FastAPI** backend and a professional **React/Vite** frontend.
* **ML Regression:** Uses a scikit-learn model to predict a continuous final score (0-20).
* **Categorization Logic:** The API converts the predicted score into clear, actionable categories: **Fail, Pass, Good,** or **Excellent.**
* **Intelligent Feature Handling:** The user provides 10 critical inputs, and the backend safely accounts for the remaining 31 features to ensure the 41-feature model runs reliably.
* **Database Ready:** Includes code structure for logging all predictions to a **PostgreSQL** database.

## 🛠️ Tech Stack
| Component | Technologies Used |
| :--- | :--- |
| **Backend/ML** | Python, **FastAPI**, Scikit-learn, Joblib |
| **Frontend/UI** | **React**, **Vite**, TypeScript |
| **Data** | pandas, NumPy (PostgreSQL logging included) |

## 🏗️ Architecture Flow
The application runs on two servers that communicate via API calls:

1.  **User Interface (React)**: Collects 10 inputs.
2.  **API Server (FastAPI)**: Receives the 10 inputs, creates the 41-feature array, runs the prediction, and returns the result/category.

## 🚀 How to Run Locally

You must run the backend and frontend in separate terminals.

### 1. Backend Setup (FastAPI)
1.  Navigate to the **Project Root**.
2.  Install dependencies: `pip install fastapi uvicorn scikit-learn joblib`
3.  Run the server:
    ```bash
    py -m uvicorn backend.main:app --reload
    ```
    (Runs on `http://127.0.0.1:8000`)

### 2. Frontend Setup (React/Vite)
1.  Navigate to the main frontend directory: `cd frontend/student-performance-predictor-ml-main`
2.  Install dependencies: `npm install`
3.  Start the development server: `npm run dev`
    (Runs on `http://localhost:8080` or similar.)
