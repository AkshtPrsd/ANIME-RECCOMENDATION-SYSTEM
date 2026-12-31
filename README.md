# Anime Recommender

Describe the kind of anime you want in plain English and get recommendations.

![App screenshot](screenshot.png)

## How it works
1. Anime synopses are loaded from `data/anime_with_synopsis.csv`.
2. They are embedded with `all-MiniLM-L6-v2` and stored in ChromaDB.
3. Your query retrieves the most similar entries.
4. An LLM on Groq (`openai/gpt-oss-20b`) writes recommendations from them.

## Tech stack
Python 3.12, LangChain, ChromaDB, Sentence Transformers, Groq

## Setup (Windows)
```bat
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
py -3.12 -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pip install -e .
```

Create a `.env` file:
```
GROQ_API_KEY=your_key_here
```

## Run
```bat
python pipeline/build_pipeline.py
streamlit run app/app.py
```

## Example
**Query:** <a query you tried>

**Result:** <the app's answer, shortened>

## Future improvements
- Evaluate recommendation quality with a set of test queries
- Deploy a live demo
