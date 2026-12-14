# shakeeb-wazir# AI Learning Roadmap Generator

A Streamlit app that uses Google Gemini to create a personalized learning roadmap for any field or skill.

## Features

- Inputs for field, skill level, duration, daily study time and goal
- Roadmap with learning stages, schedule, topics, tools, projects, free resources and careers
- Expandable sections
- Download as TXT or PDF (PDF supports English and Western European characters; use TXT for Urdu and other scripts)
- Clear error messages for a missing key, bad input, connection problems, API errors and empty replies

## Technologies

Python, Streamlit, Google Gemini API (`google-genai` SDK), fpdf2, GitHub, Streamlit Community Cloud.

## Get a Gemini API key

1. Open https://aistudio.google.com and sign in.
2. Select **Get API key**, then create a key.
3. Copy it. Never paste it into `app.py` or upload it to GitHub.

Free usage limits depend on the model and your account. Check them in AI Studio.

## Run locally (Windows and VS Code)

Install Python 3.12 from https://python.org and tick **Add Python to PATH**. Open the project folder in VS Code, then open **Terminal > New Terminal**:

```powershell
python -m venv venv
venv\Scripts\python -m pip install -r requirements.txt
mkdir .streamlit
notepad .streamlit\secrets.toml
```

Put this line in the file and save it:

```toml
GEMINI_API_KEY = "your-key-here"
```

Start the app:

```powershell
venv\Scripts\python -m streamlit run app.py
```

It opens at http://localhost:8501. Press `Ctrl+C` to stop it.

## Run in Google Colab

1. Upload `app.py` and `requirements.txt` using the Files panel.
2. Open the Secrets panel (key icon), add `GEMINI_API_KEY`, and allow notebook access.
3. Run these cells:

```python
!pip install -q -r requirements.txt
```

```python
import os, subprocess, time
from google.colab import userdata
from google.colab.output import eval_js

os.environ["GEMINI_API_KEY"] = userdata.get("GEMINI_API_KEY")
subprocess.Popen(["streamlit", "run", "app.py", "--server.port", "8501",
                  "--server.headless", "true", "--server.enableCORS", "false",
                  "--server.enableXsrfProtection", "false"])
time.sleep(8)
print(eval_js("google.colab.kernel.proxyPort(8501)"))
```

Open the printed link. These security settings are turned off only for this temporary Colab preview. If the page stays blank, run the app locally instead.

## Upload to GitHub

Create an empty repository on https://github.com named `ai-roadmap-generator` (no README). With Git installed, run:

```powershell
git init
git add app.py requirements.txt README.md
git commit -m "Add AI Learning Roadmap Generator"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ai-roadmap-generator.git
git push -u origin main
```

Add the files by name as shown, so that `.streamlit/secrets.toml` and `venv` are never uploaded. You can also drag the three files into **Add file > Upload files** on GitHub.

## Deploy on Streamlit Community Cloud

1. Sign in at https://share.streamlit.io with GitHub.
2. Select **Create app**, then deploy from an existing GitHub repository.
3. Choose your repository, branch `main`, and main file `app.py`.
4. Open **Advanced settings**, choose Python 3.12, and paste into **Secrets**:

```toml
GEMINI_API_KEY = "your-key-here"
```

5. Select **Deploy**.

Anyone who can open your app uses your API quota.

## Troubleshooting

| Problem | Fix |
|---|---|
| API key missing | Check the file is `.streamlit/secrets.toml`, not `secrets.toml.txt` |
| Model not available or busy | Choose the other model in the sidebar |
| Usage limit reached | Wait and try again |
| `ModuleNotFoundError` | Run the install command again |
