# FaceAging AI — Realistic Face Aging and De-Aging with AI

**FaceAging AI** is an AI-powered web application that transforms face images to appear older or younger with realistic results. It leverages deep learning models for face detection and age transformation, providing an intuitive interface for users to upload images and instantly generate aged or de-aged versions.

---

## 🔗 Demo

> Add your Hugging Face Space URL here once deployed.

```text
https://huggingface.co/spaces/your-space-name
```

---

## ✨ Features

* **Face Aging & De-Aging** — Convert young faces to old and vice versa with realistic visual transformations.
* **Automatic Face Detection** — Detects and processes valid faces using OpenCV.
* **Efficient Image Handling** — Returns transformed images as Base64-encoded data for seamless frontend rendering.
* **FastAPI Backend** — Lightweight and scalable API architecture.
* **Responsive UI** — Clean interface built using HTML, CSS, JavaScript, and Jinja2 templates.
* **CORS Support** — Enables frontend-backend communication across domains.

---

## 🛠️ Tech Stack

### Backend

* FastAPI
* Python

### Frontend

* HTML
* CSS
* JavaScript
* Jinja2 Templates

### AI & Image Processing

* OpenCV
* Pillow
* NumPy
* Custom Face Aging Models

### Deployment

* Render
* Heroku
* Any ASGI-Compatible Platform

---

## 📂 Project Structure

```text
faceaging-ai/
├── main.py
├── helper.py
├── static/
├── templates/
├── requirements.txt
├── README.md
└── Procfile
```

---

## 🚀 Setup and Installation

### Prerequisites

* Python 3.8+
* Virtual Environment (venv)
* FastAPI
* Uvicorn
* OpenCV
* Pillow
* NumPy

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/pxxad/faceaging-ai.git
cd faceaging-ai
```

#### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Linux / macOS**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

#### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

#### 4. Start the Application

```bash
uvicorn main:app --reload
```

#### 5. Open in Browser

```text
http://127.0.0.1:8000
```

Upload an image, choose the transformation mode, and generate the result instantly.

---

## 📡 API Endpoints

### GET /

Serves the main web interface.

### POST /convert/

Accepts:

* Image file
* Conversion type

Returns:

* Base64-encoded transformed image

---

## 🌍 Deployment

You can deploy this project on:

* Render
* Heroku
* Railway
* VPS Servers
* Any ASGI-Compatible Cloud Platform

Make sure Python 3.8+ and the required dependencies are installed.

---

## 🤝 Contributing

Contributions are welcome.

Possible improvements:

* Improve aging model accuracy
* Enhance UI/UX
* Add batch image processing
* Optimize inference performance
* Support multiple face transformations

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Prasad J B**
GitHub: https://github.com/pxxad
LinkedIn: https://www.linkedin.com/in/prasad-jb-a67416339

---

⭐ If you found this project useful, consider giving it a star.
