# Nazanin Mohammadzadeh

AI/ML engineer. I build **LLM agents, retrieval systems and machine-learning models**, and the backends and
interfaces that put them in front of users. I care about measuring whether a model actually works: baselines,
honest evaluation, and the failure cases.

Open to AI/ML engineering roles · [LinkedIn](https://www.linkedin.com/in/nazanin-mohammadzadeh/) · [Kaggle](https://www.kaggle.com/nazaninmhz)

## Featured work

- **[ai-code-detector](https://github.com/Nazaninmohammadzadeh/ai-code-detector)**: detects whether code was written by
  a person or by ChatGPT. The code behind my published study: TF-IDF + XGBoost with **99.3% held-out accuracy** on
  10,000 C, C++, Java and Python samples, per-prediction SHAP explanations, robustness tests that expose where the model
  breaks, and an out-of-domain guard in a Django app and API.
- **[time-traveler](https://github.com/Nazaninmohammadzadeh/time-traveler)**: LLM role-play game where historical
  characters guard a secret, plus a **prompt-injection red-team study**: 13 attack types × 3 defences on Gemini 3.6
  Flash. The hardened prompt leaked in 0 of 39 attacks and never spoiled the answer for fair players.
- **[ai-product-manager](https://github.com/Nazaninmohammadzadeh/ai-product-manager)**: **multi-agent AI Product Owner**
  built with LangGraph. Analyst, planner and revision agents turn meeting notes into a backlog, a human-in-the-loop step
  approves it, and the approved issues are opened in Jira. Google/Microsoft OAuth and encrypted credentials.
- **[Best-Article-Matching](https://github.com/Nazaninmohammadzadeh/Best-Article-Matching)**: semantic article search
  with Gemini `text-embedding-004` vectors in a Qdrant database, served through FastAPI and a Streamlit interface.
- **[ar-menu](https://github.com/Nazaninmohammadzadeh/ar-menu)**: restaurant menu that places dishes on the table as
  real-size 3D models through web AR, with no app to install. Includes a phone-scan-to-model pipeline, Android and
  iPhone formats, and table QR codes. **[Live demo](https://nazaninmohammadzadeh.github.io/ar-menu/)**
- **[Hangster](https://github.com/Nazaninmohammadzadeh/Hangster)**: full-stack **realtime multiplayer** quiz and
  party-game platform. Players join a room with a 6-digit code from the Expo mobile app or a browser, and a shared host
  screen runs the game. Django Channels WebSocket server with server-authoritative scoring and timing, reconnect,
  rotating refresh tokens and i18n; tested with pytest, Jest and Playwright.

## Publication

**Distinguishing Human-Written and AI-Generated Source Code: A Comparative Study on Text Representations and Machine
Learning Models.** *International Journal of Management Information Systems and Computer Science.*
Compares TF-IDF, Doc2Vec and CodeBERT representations with four classifiers. Code:
[ai-code-detector](https://github.com/Nazaninmohammadzadeh/ai-code-detector).

## Tools

- **Machine learning:** Python, scikit-learn, XGBoost, TensorFlow/Keras, PyTorch, pandas
- **LLMs and agents:** LangChain, LangGraph, CrewAI, RAG with Qdrant, Gemini and OpenAI APIs, promptfoo for evaluation
- **Backend:** Django, Django Channels (WebSockets), FastAPI, Flask, Node.js, PostgreSQL, Redis, Docker
- **Frontend and mobile:** React, Next.js, React Native (Expo), Streamlit
