# AI-Powered Attendance Management System

This project is a professional-grade Attendance Management System featuring face recognition, geolocation tracking, and an integrated AI assistant.

---

## 🛠 Prerequisites

Before starting, ensure you have the following installed:
1. **Python 3.9 or higher**
2. **Node.js (v18+)** and **npm**
3. **MongoDB Compass** (for local database)
4. **C++ Build Tools** (Required for `dlib` library):
   - Install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and select "Desktop development with C++".

---

## 🚀 Backend Setup

1. **Open a terminal** and navigate to the `backend` folder:
   ```bash
   cd backend
   ```

2. **Create a Virtual Environment** (Recommended):
   ```bash
   python -m venv venv
   ```

3. **Activate the Virtual Environment**:
   - **Windows (PowerShell)**: `.\venv\Scripts\Activate.ps1`
   - **Windows (CMD)**: `.\venv\Scripts\activate.bat`

4. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   pip install email-validator
   ```

5. **Configure Environment Variables**:
   - Open `.env` and ensure the following values are set:
     ```env
     MONGODB_URL=mongodb://localhost:27017
     DATABASE_NAME=attendance_db
     OPENROUTER_API_KEY=your_api_key_here
     SECRET_KEY=your_secret_key
     ```

6. **Run the Backend**:
   - **PowerShell**:
     ```powershell
     $env:PYTHONPATH="."; uvicorn src.main:app --reload --port 8000
     ```
   - **CMD**:
     ```cmd
     set PYTHONPATH=. && uvicorn src.main:app --reload --port 8000
     ```

---

## 💻 Frontend Setup

1. **Open a new terminal** and navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```

2. **Install Node Modules**:
   ```bash
   npm install
   ```

3. **Run the Frontend**:
   ```bash
   npm run dev
   ```

---

## 📖 How to Use

1. **Access the App**: Open [http://localhost:5173](http://localhost:5173) (or the port shown in your terminal).
2. **Register**: Go to the Signup page and **register your face** using the webcam.
3. **Login**: Sign in with your registered email and password.
4. **Punch In/Out**: Use the "Punch" page to capture a live selfie. The system will verify your identity and log your GPS location automatically.
5. **Admin Access**: If registered as an Admin, access the "Admin Panel" to monitor the team, view punch photos, and interact with the AI Assistant.

---

## ⚠️ Common Issues
- **dlib installation fails**: Ensure you have CMake installed and Visual Studio C++ build tools correctly configured.
- **MongoDB Connection**: Make sure MongoDB Compass is running locally on port `27017`.
