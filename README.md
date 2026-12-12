# Hi there, I'm Deep Sharma 👋
### Data Scientist | ML Explorer | Data Enthusiast

[![Profile Views](https://komarev.com/ghpvc/?username=Data-MLexplorer&color=blue&style=flat-square)](https://github.com/Data-MLexplorer)

---

## 🚀 About Me
# Hi there, I'm Deep Sharma 👋
### Data Scientist | Machine Learning | Applied AI

I build machine learning systems that go from messy data to something people can actually use: models that rank customers by likelihood to respond, agents that explain their pricing decisions step by step, and apps that put predictions behind a clean interface.

I care about getting the evaluation right, not just getting a high score. I've thrown out a model that scored a suspiciously perfect 1.000 as likely leakage, chosen PR-AUC over accuracy for an imbalanced target, and dug into a reinforcement learning agent whose reward curve looked fine but failed 53% of its episodes.

## 🚀 About Me
🔭 **What I build:** Predictive models for business decisions (propensity scoring, forecasting), LLM agents with LangGraph, and reinforcement learning agents  
🧪 **How I work:** Leakage-safe preprocessing, the right metric for the problem, and failure analysis beyond the headline number  
🚢 **Shipping:** FastAPI backends, Streamlit and custom dashboards, and agents with a live reasoning trace  
🌱 **Currently:** Working through my Deep Learning certification and going deeper on reinforcement learning, model deployment, and MLOps  
🎯 **Looking for:** [roles, e.g. Data Scientist / ML Engineer / Applied AI]  
📫 **Let's talk:** [LinkedIn](https://www.linkedin.com/in/ds-deep-sharma/)




*****************************************************************************************************************************************************

📈 Highlight Project – Response Propensity Model: Insurance Marketing Campaign

A LightGBM classifier that scores insurance customers by likelihood of responding to a policy offer, replacing broad email blasts with a prioritized, high-propensity contact list —> with a custom interactive results dashboard translating model output into business-facing targeting metrics.

![LightGBM](https://img.shields.io/badge/LightGBM-model-02569B)
![XGBoost](https://img.shields.io/badge/XGBoost-benchmarked-EB0028)
![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-orange?logo=scikit-learn)

Benchmarked 4 models (Logistic Regression, Random Forest, XGBoost, LightGBM) under an 11.3% class imbalance; selected LightGBM on 0.868 PR-AUC / 0.971 ROC-AUC
Caught and excluded a Random Forest scoring a suspicious 1.000 on both metrics as a likely leakage artifact, rather than reporting the top number
PR-AUC chosen as the primary metric over accuracy, given the imbalanced target; validated with stratified 5-fold CV and threshold analysis for the precision/recall trade-off
Leakage-safe preprocessing: train-only median/mode imputation, model-specific categorical encoding (native LightGBM categorical dtype vs. one-hot for linear models)
Sanity-checked model predictions on an unseen test set against known historical response drivers (prior campaign outcome, contact channel, occupation) to confirm the model amplifies real signal, not noise

Tech Stack: Python, LightGBM, XGBoost,RandomForest,  scikit-learn, pandas

🔗 View Repo


----------------------------------------------------------------------------------------------------
## 🤖 Highlight Project – PromoDesk: LangGraph Pricing Decision Agent

A retail pricing & promotion decision support agent built with **LangGraph**, reasoning step-by-step through tool calls to recommend discount depths with the full reasoning trace visible in a live UI, not just a final answer.

![LangGraph](https://img.shields.io/badge/LangGraph-agent-6E56CF)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green?logo=fastapi)
![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Anthropic](https://img.shields.io/badge/Claude-Anthropic-D97757)

- Custom LangGraph `StateGraph` (not the prebuilt agent helper) implementing an explicit reason → act → observe loop
- 3 tools: price elasticity lookup, sales trend analysis, and a promotion simulation tool projecting unit lift, revenue, and margin dollar impact
- Agent explicitly weighs revenue lift against margin erosion before recommending a discount depth, encoding a real merchandising heuristic into the reasoning loop
- FastAPI backend + live "Reasoning Ledger" UI showing every tool call and result as the agent works
- Stubbed-LLM test harness validates routing/tool-execution logic without needing a live API key

**Tech Stack:** LangGraph, LangChain, FastAPI, Python, OpenAI GPT/ Claude ANTHROPIC

🔗 [View Repo](https://github.com/Data-MLexplorer/Pricing-Promotion-Decision-Support-Agent)



----------------------------------------------------------------------------------------------------
## 🚕 Highlight Project – Self-Driving Taxi Agent: Q-learning vs SARSA (Reinforcement Learning)

Reinforcement learning agents trained to pick up and drop off passengers in the Gymnasium Taxi environment in as few steps as possible, with **Q-learning (off-policy)** and **SARSA (on-policy)** both implemented from scratch and compared head to head.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Gymnasium](https://img.shields.io/badge/Gymnasium-RL-0081A5)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)

- Implemented tabular Q-learning and SARSA from scratch (epsilon-greedy policy, 500 states × 6 actions), no RL libraries
- Q-learning agent went from about -800 return (random wandering) to a stable ~+8 within roughly 400 episodes
- Compared learning curves with a 50-episode moving average over raw returns to separate the trend from exploration noise
- Diagnosed a SARSA failure mode that the raw curve hid: **53% of late training episodes hit the 200-step limit** (exactly -200 return) while successful episodes averaged +7.9, tracing it to exploration and update-rule details rather than a plotting issue
- Tuned learning rate, discount factor, and epsilon decay, and visualized the learned policy in the Taxi GUI

**Tech Stack:** Python, Gymnasium, NumPy, Matplotlib

🔗 [View Repo](https://github.com/Data-MLexplorer/[your-repo-name])



__________________________________________________________________________________________

# 🧠 Highlight Project – Stroke Risk Prediction + LLM Assistant

A full-stack **Stroke Risk Prediction** system with a FastAPI backend, Streamlit frontend, and an OpenAI-powered health assistant.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green?logo=fastapi)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8.0-orange?logo=scikit-learn)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?logo=openai&logoColor=white)

- Real-time stroke risk prediction based on patient data
- Logistic Regression pipeline trained on multiple data versions (original, SMOTE, undersampled)
- Evaluated on accuracy, sensitivity, specificity, F1, balanced accuracy, and ROC-AUC
- REST API built with FastAPI, Pydantic validation, and Uvicorn
- Dark-themed Streamlit UI with risk gauge, color-coded risk level, and contributing risk factors panel
- Integrated OpenAI GPT-4o health assistant — API key stays fully client-side
- One-hot encoded feature pipeline with 16 model-ready columns

**Tech Stack:** FastAPI, Streamlit, scikit-learn, pandas, numpy, OpenAI API, imbalanced-learn

> 🔬 Disclaimer: This project is for educational purposes only and must not be used for real medical decisions. Always consult qualified healthcare professionals.

## 💼 Featured Projects

### 🚕 Self-Driving Taxi Agent – Reinforcement Learning (Q-learning vs SARSA)
Trained taxi-driver agents with tabular Q-learning and SARSA, both implemented from scratch, and compared their learning curves in the Gymnasium Taxi environment.  
**Highlights:** off-policy vs on-policy comparison, epsilon-greedy exploration, hyperparameter tuning, moving-average learning curves, failure-rate analysis of SARSA's stalled convergence.  
🔗 [View Repo](https://github.com/Data-MLexplorer/SelfDrivingTaxiAgent)

---

### 🧠 Stroke Risk Prediction + LLM Assistant – ML + FastAPI + Streamlit
Full-stack stroke risk prediction app with a FastAPI backend, dark-themed Streamlit UI, and an OpenAI GPT-4o health assistant for interpreting results.  
**Highlights:** Logistic Regression pipeline, SMOTE oversampling, Pydantic input validation, contributing risk factors panel, client-side OpenAI chat, one-hot encoding for 16 features.  
🔗 [View Repo](https://github.com/Data-MLexplorer/stroke-prediction-llm)

---

### 🤖 Fine-Tuning BERT for Sentiment Analysis – NLP / Deep Learning
Fine-tuned a pre-trained BERT (bert-base-uncased) model for binary sentiment classification using PyTorch and HuggingFace Transformers. Built a custom classification head on a frozen BERT backbone and documented clear improvement paths.

**Key Features:**
- Transfer learning with frozen BERT backbone  
- Custom classification head (Linear → ReLU → Dropout → LogSoftmax)  
- Stratified train/val/test split for class balance  
- Class-weighted loss for imbalanced data  
- Detailed performance analysis and improvement roadmap  

**Tech Stack:** Python, PyTorch, HuggingFace Transformers, scikit-learn, pandas, numpy

---

### 🗄️ Vector Database Foundation – Semantic Search & Embeddings
Hands-on exploration of vector databases and semantic similarity using FAISS and SentenceTransformers. Shows the core building blocks of modern RAG and LLM-powered search systems.

**Key Features:**
- Sentence embeddings with `sentence-transformers/all-MiniLM-L6-v2`  
- FAISS indices: IndexFlatL2 (Euclidean) and IndexFlatIP (inner product / cosine)  
- Semantic similarity measurement and ranking  
- 2D embedding visualization with PCA for intuitive vector space understanding  

**Tech Stack:** Python, FAISS (CPU), ChromaDB, SentenceTransformers, scikit-learn (PCA), Matplotlib

---

### 🥑 [Avocado Retailing – Time Series Model](https://github.com/Data-MLexplorer/avocado_retailing)
Advanced time series forecasting for avocado retail pricing and demand analysis.

**Key Features:**
- Time series analysis and forecasting  
- Price prediction models  
- Demand pattern recognition  
- Retail analytics dashboard  

**Tech Stack:** Python, pandas, scikit-learn, time series analysis
🔗 [View Repo](https://github.com/Data-MLexplorer/avocado_retailing)
---

### 📌 More Projects
Check out my [repositories](https://github.com/Data-MLexplorer?tab=repositories) for more data science and ML work.

---

## 🛠️ Tech Stack

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Data Science & ML
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Gymnasium](https://img.shields.io/badge/Gymnasium-0081A5?style=for-the-badge&logoColor=white)

### Visualization
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)

### Tools & Platforms
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

---

## 📊 GitHub Stats

<div align="center">

![Deep's GitHub Stats](https://github-readme-stats.vercel.app/api?username=Data-MLexplorer&show_icons=true&theme=radical&hide_border=true&count_private=true)

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=Data-MLexplorer&theme=radical&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Data-MLexplorer&layout=compact&theme=radical&hide_border=true)

</div>

---

## 📈 Contribution Graph

[![Deep's github activity graph](https://github-readme-activity-graph.vercel.app/graph?username=Data-MLexplorer&theme=react-dark&hide_border=true)](https://github.com/Data-MLexplorer)

---

## 🏆 GitHub Trophies

<div align="center">

[![trophy](https://github-profile-trophy.vercel.app/?username=Data-MLexplorer&theme=radical&no-frame=true&no-bg=false&margin-w=4&row=1)](https://github.com/Data-MLexplorer)

</div>

---

## 📫 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ds-deep-sharma/)

---

## 📚 Recent Activity

<!--START_SECTION:activity-->
<!--END_SECTION:activity-->

---

## 💡 Random Dev Quote

![https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)

---

<div align="center">

### Show some ❤️ by starring some of the repositories!

![https://hit.yhype.me/github/profile?user_id=43400356](https://hit.yhype.me/github/profile?user_id=43400356)

</div>
