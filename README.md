# Smart Attendance Predictor

A smart attendance prediction system built using **Python and FastAPI** to calculate projected attendance percentages, identify attendance risks, and determine how many classes students can safely skip while maintaining the required attendance criteria.

The application provides a REST API that helps students understand their current attendance status and make informed decisions about attending upcoming classes.

## ✨ Features

- **Attendance Prediction:** Calculate projected attendance based on attended, total, and remaining classes.
- **Attendance Percentage:** Calculate the expected final attendance percentage.
- **Risk Detection:** Identify whether a student's attendance is Safe or Risky.
- **Skippable Classes:** Estimate how many upcoming classes can be skipped while maintaining the required attendance percentage.
- **REST API:** Access attendance predictions through HTTP requests.
- **Health Check:** Verify whether the API server is running.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend logic |
| FastAPI | REST API development |
| Uvicorn | ASGI server |
| Pydantic | Request data validation |

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Python 3.10+
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Smart-Attendance-Predictor.git
cd Smart-Attendance-Predictor
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install fastapi uvicorn
```

If your project includes a `requirements.txt` file, use:

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
uvicorn main:app --reload
```

The API will run at:

`http://127.0.0.1:8000`

Interactive API documentation:

`http://127.0.0.1:8000/docs`

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Checks API health |
| POST | `/predict` | Predicts final attendance |

## 📊 Example API Request

**POST** `/predict`

Request Body:

```json
{
  "total_classes": 60,
  "attended_classes": 40,
  "remaining_classes": 20
}
```

Example Response:

```json
{
  "predicted_attendance_pct": 75.0,
  "status": "Safe",
  "skippable_classes": 0
}
```

*The response fields and values above illustrate the example project scenario; actual results depend on the implemented prediction logic and attendance criteria.*

## 💡 How It Works

1. The user provides the total classes conducted.
2. The user enters the number of classes attended.
3. The user enters the number of classes remaining.
4. The system calculates the projected final attendance percentage.
5. The API returns the attendance status and estimated skippable classes.

## 📂 Project Structure

```text
Smart-Attendance-Predictor/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

*Update the structure if your repository contains additional files.*

## 📌 Project Status

Completed as a learning project to explore Python backend development, REST API creation, and basic predictive calculations using FastAPI.

---

**Smart Attendance Predictor – Make smarter decisions about your attendance.**
