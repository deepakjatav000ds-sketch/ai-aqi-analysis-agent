# ai-aqi-analysis-agent

# 🌍 AI AQI Analysis Agent

An AI-powered Air Quality Index (AQI) analysis application that provides personalized health recommendations based on real-time air quality and weather conditions.

## 🚀 Features

- 🌍 Real-time AQI data retrieval
- 🤖 AI-generated personalized health recommendations
- 📍 Supports multiple cities and countries
- 🌡️ Displays:
  - AQI
  - PM2.5
  - PM10
  - Carbon Monoxide (CO)
  - Temperature
  - Humidity
  - Wind Speed
- 🏥 Considers medical conditions
- 🚶 Provides activity-specific recommendations
- 💻 Gradio-based interactive web interface

---

## 🛠️ Tech Stack

- Python
- Gradio
- Firecrawl API
- OpenAI GPT-4o
- Agno Framework
- Pydantic

---

## 📂 Project Structure

```
ai-aqi-analysis-agent/
│
├── ai_aqi_analysis_agent_gradio.py
├── ai_aqi_analysis_agent_streamlit.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/deepakjatav000ds-sketch/ai-aqi-analysis-agent.git
```

Go to the project directory:

```bash
cd ai-aqi-analysis-agent
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

Windows

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🔑 API Keys

This project requires:

- Firecrawl API Key
- OpenAI API Key

Enter both keys in the Gradio interface before running the analysis.

---

## ▶️ Run the Project

```bash
python ai_aqi_analysis_agent_gradio.py
```

Then open:

```
http://127.0.0.1:7860
```

---

## 📸 Screenshots

_Add screenshots of the application here._

---

## 🎯 Future Improvements

- Better AQI visualizations
- Weather forecast integration
- Multi-language support
- Email alerts
- Mobile-friendly interface

---

## 👨‍💻 Author

**Deepak Jatav**

- GitHub: https://github.com/deepakjatav000ds-sketch

---

## ⭐ Support

If you found this project useful, please ⭐ the repository.
