# 🫁 TBVision AI
### AI-Based Tuberculosis Detection Using Chest X-Ray Images

TBVision AI is a team-based Final Year Project (FYP) developed to explore the use of Artificial Intelligence and Deep Learning for Tuberculosis (TB) detection from chest X-ray images.

The system uses YOLO-based deep learning models and a Streamlit web interface to provide an interactive platform for image-based TB screening.

## 📌 Project Overview

Tuberculosis is a serious infectious disease that primarily affects the lungs. Early identification can support timely medical evaluation.

TBVision AI aims to demonstrate how computer vision and deep learning can assist in identifying potential TB-related patterns in chest X-ray images.

## ✨ Key Features

- **AI-Based Detection:** Uses a trained YOLO deep learning model.
- **Chest X-Ray Analysis:** Supports image-based TB screening.
- **Interactive Web Interface:** Built with Streamlit.
- **User Authentication:** Login and registration functionality.
- **Prediction Results:** Displays predicted class and confidence information.
- **Dashboard:** Provides an interface for viewing system information and records.
- **Database Integration:** Uses SQLite for application data management.
- **PDF Reports:** Supports report generation.
- **Model Training & Evaluation:** Includes training notebooks and evaluation visualizations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| YOLO | Object detection and deep learning |
| Ultralytics | YOLO model implementation |
| Streamlit | Web application interface |
| OpenCV | Image processing |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Matplotlib | Data visualization |
| SQLite | Database management |
| ReportLab | PDF report generation |
| Jupyter Notebook | Model training and experimentation |

## 📂 Project Structure

```text
TBVision-AI/
│
├── stream.py
├── best.pt
├── .gitignore
├── README.md
│
├── Training YOLOV12s_150/
│   └── Training notebooks and evaluation results
│
├── yolo12s_100/
│   └── YOLOv12 training results and visualizations
│
└── yolov8s_100/
    └── YOLOv8 training results and visualizations
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/maha27798/TBVision-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd TBVision-AI
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install streamlit ultralytics opencv-python numpy matplotlib reportlab pandas
```

### 5. Configure the Model Path

Make sure `stream.py` loads the `best.pt` model from the project directory rather than a machine-specific absolute path.

For a portable configuration, use:

```python
import os

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
MODEL_PATH = os.path.join(BASE_DIR, "best.pt")
```

### 6. Run the Application

```bash
python -m streamlit run stream.py
```

The application will open in your browser.
## 🖥️ Application Screenshots

### Login & Signup
![Login Page](screenshots/login.png.png)

### Dashboard
![Home](screenshots/Home.png.png)

### X-Ray Upload
![Patient](screenshots/addpatient.png.png)

### Prediction Results
![Dashboard](screenshots/Dashboard.png.png)

### PDF Report
![History](screenshots/History.png.png)

## 📊 Model Training & Evaluation

This repository includes experimental training notebooks and evaluation visualizations for YOLOv8 and YOLOv12 models.

The materials include:

- Training notebooks
- Precision and Recall curves
- F1-score curves
- Precision-Recall curves
- Confusion matrices
- Training evaluation results

These resources document the model development and experimentation process.

## 🔒 Data & Privacy

- Patient databases and private records are not included in this repository.
- No private patient X-ray datasets are distributed here.
- Users should only test the application with appropriately authorized and anonymized data.

## ⚠️ Medical Disclaimer

TBVision AI is an academic research prototype developed for educational and experimental purposes.

It is **not a clinically validated diagnostic system** and must not be used as a substitute for professional medical advice, diagnosis, or treatment. All results require evaluation by qualified healthcare professionals.

## 🎓 Project Information

**Project:** TBVision AI  
**Project Type:** Final Year Project (FYP)  
**Degree Program:** BS Software Engineering  
**Institution:** University of Sargodha  
**Focus Areas:** Artificial Intelligence, Deep Learning, Computer Vision and Medical Image Analysis

## 👩‍💻 Contributors

Developed collaboratively as a Final Year Project by a Software Engineering student team.

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.

**Built with Python, Deep Learning, and AI.**
