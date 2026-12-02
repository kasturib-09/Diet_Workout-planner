# 🥗 AI-Powered Diet & Workout Planner

An AI-powered web application that generates personalized diet and workout plans based on users' fitness goals, preferences, and personal details.

The project uses **Python, Flask, HTML, CSS, and Generative AI (Gemini API)** to provide customized fitness and nutrition recommendations.

## 🚀 Project Overview

Maintaining a healthy lifestyle requires a proper balance of nutrition and physical activity. However, creating a suitable diet and workout plan can be challenging.

The **AI-Powered Diet & Workout Planner** aims to simplify this process by generating personalized diet and exercise recommendations based on user-provided information.

Users enter their fitness details and goals, and the application processes the information to generate a customized plan using the Gemini API.

## ✨ Features

- **Personalized Diet Plans:** Generates diet recommendations based on user details and fitness goals.
- **Workout Recommendations:** Provides workout suggestions according to individual fitness requirements.
- **AI-Powered Suggestions:** Uses Google's Gemini API to generate customized recommendations.
- **User-Friendly Interface:** Simple and interactive web interface.
- **Dynamic Results:** Displays generated diet and workout plans based on user input.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| HTML5 | Web page structure |
| CSS3 | Styling and user interface |
| Gemini API | AI-powered recommendations |
| Generative AI | Personalized plan generation |

## ⚙️ How It Works

1. User opens the Diet & Workout Planner application.
2. User enters the required personal and fitness details.
3. The Flask backend receives the submitted information.
4. The application prepares a prompt using the user's details.
5. The Gemini API processes the prompt and generates recommendations.
6. The generated diet and workout plans are processed and displayed on the webpage.

## 💻 Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/kasturib-09/Diet_Workout-planner.git
```

### 2. Navigate to the Project Directory

```bash
cd Diet_Workout-planner
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure Gemini API Key

Create a `.env` file in the appropriate project directory and add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

Make sure your application loads this environment variable. Never upload your actual API key to GitHub.

### 7. Run the Application

```bash
python main.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🎯 Project Objective

The main objective of this project is to demonstrate how Generative AI can be integrated into a Python Flask web application to provide personalized fitness and nutrition recommendations.

## 🔮 Future Enhancements

- User registration and login functionality.
- Save and track personalized diet plans.
- Progress tracking and fitness analytics.
- Integration with fitness tracking devices.
- More advanced nutrition and workout recommendations.

## 👩‍💻 Developed By

**Kasturi Ravindra Bhogal**
- GitHub: https://github.com/kasturib-09


---

