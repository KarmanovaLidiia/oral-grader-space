# 🧠 Автооценка устных ответов (RFL • CatBoost + ruSBERT)
---
title: Exam Evaluator (RFL)
emoji: 🧠
colorFrom: pink
colorTo: purple
sdk: streamlit
app_file: app.py
pinned: false
license: mit
---

# Автооценка устных ответов (RFL • CatBoost + ruSBERT)


### 📌 Описание
Проект предназначен для автоматической оценки устных ответов на экзаменах по русскому языку как иностранному (RFL).  
Используются модели **CatBoost Q1–Q4** и признаки из **ruSBERT** (эмбеддинги).

---

### 🚀 Быстрый старт

#### 1️⃣ Локальный запуск

```bash
pip install -r requirements.txt
python src/predict.py -i "data/raw/Данные для кейса.csv" -o "out/predicted.csv"
