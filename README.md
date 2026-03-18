<!-- 🌊 Animated Wave Header -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6a11cb,100:2575fc&height=200&section=header&text=AI%20Jira%20Ticket%20Evaluator&fontSize=40&fontColor=ffffff&animation=fadeIn" />
</p>

---

<p align="center">
  <img src="https://img.shields.io/badge/Backend-FastAPI-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI-Gemini-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frontend-JS-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge" />
</p>

---

# 🚀 AI Jira Ticket Evaluator

An **AI-powered developer assistant** that analyzes Jira tickets and generates:

* 📊 Task breakdown
* ⚡ Complexity estimation
* 🧪 Test cases
* 💡 Smart implementation suggestions

Powered by **Google Gemini + FastAPI + GitHub + Jira APIs**

---

## 🌟 Demo Preview

![Demo](https://user-images.githubusercontent.com/placeholder/demo.gif)

> 📌 Replace this GIF with your actual project screenshot later

---

## 📌 Features

✨ AI-based ticket understanding
📊 Intelligent task breakdown
🧠 Complexity & priority estimation
🧪 Automatic test generation
🔗 GitHub + Jira integration
⚡ Mock mode (no API needed)

---

## 🛠️ Tech Stack

| Layer    | Tech Used             |
| -------- | --------------------- |
| Backend  | FastAPI               |
| Frontend | HTML, CSS, JavaScript |
| AI Model | Google Gemini         |
| APIs     | Jira API, GitHub API  |

---

## 📁 Project Structure

```
jira/
│
├── agents/
├── frontend/
├── samples/
├── main.py
├── config.py
├── models.py
├── requirements.txt
├── .env.example
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```
git clone https://github.com/Akshatsrii/Jira-for-Reckon.git
cd jira
```

---

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

---

### 3️⃣ Configure Environment

Create `.env` file:

```
GEMINI_API_KEY=your_key
GITHUB_TOKEN=your_token
JIRA_BASE_URL=https://yourcompany.atlassian.net
JIRA_EMAIL=your_email
JIRA_API_TOKEN=your_token

MOCK_MODE=true
ENABLE_TEST_GENERATION=true
```

---

## ▶️ Run the Project

```
python main.py
```

OR

```
python -m uvicorn main:app --reload
```

---

## 🌐 Access

👉 http://localhost:8000
APi is onload
---

## 🧠 How It Works

```mermaid
graph TD;
A[User Input Ticket] --> B[FastAPI Backend]
B --> C[AI Agent System]
C --> D[Gemini Analysis]
D --> E[Generate Insights]
E --> F[Frontend Display]
```

---

## 🚀 Future Enhancements

* 🔥 Auto GitHub PR generation
* 🧠 AI bug fixing
* ⚙️ CI/CD integration
* 🤝 Multi-agent collaboration

---

## 👨‍💻 Author

**Akshat Srivastava**
BTech IT 🚀

---

<p align="center">
  ⭐ Star this repo if you like it!
</p>

<!-- 🌊 Footer Wave -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2575fc,100:6a11cb&height=120&section=footer"/>
</p>
