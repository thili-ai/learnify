# Learnify

**An AI learning assistant.** Upload a PDF, pick the pages, and Learnify turns them into a **summary**, an auto-graded **multiple-choice quiz**, and **analytical questions** — a small but complete LLM app built with **Streamlit**, **PyMuPDF**, and **LangChain**.

## What it does

- 📄 Upload a PDF and see quick stats (pages, words, images, …)
- ✂️ Choose pages of interest (`1-5`, `1,3,5`, or `1-3,5-7`)
- 📝 Generate a concise **summary**
- ❓ Generate a **multiple-choice quiz** and have it **graded**
- 🧠 Generate **analytical questions** and get free-text feedback

The LLM provider is swappable — **OpenAI** or **Groq**.

## 📚 Built in a Learn Fast course

Learnify is the project you build, section by section, in the **[Learn Fast](https://learnfast.thili.ai) course "Learning Assistant."** This repo is the finished reference — use it to **check your work** or just run the app.

| Section | What you build | Files |
|---|---|---|
| 1 · Project Setup | a `uv` project + skeleton Streamlit app with a PDF uploader | `app.py` |
| 2 · PDF Extraction | PDF statistics with PyMuPDF, shown in the UI | `components/pdf_stats.py` |
| 3 · Setting up the LLM | the Settings tab — choose pages and content, then display results | `app.py` |
| 4 · Components | the extraction and summary modules | `components/pdf_extractor.py`, `components/summarizer.py` |
| 5 · Quiz & QA Generator | quiz + analytics generation and grading | `components/quiz_generator.py`, `components/analytics_questions.py` |

## Run it

```bash
uv sync                      # or: pip install -e .
uv run streamlit run app.py
```

Add your key(s) to `.streamlit/secrets.toml` (gitignored — never commit it):

```toml
[openai]
api_key = "sk-..."

# optional — to use Groq instead of OpenAI
[groq]
api_key = "gsk_..."
```

## License

MIT © thili.ai
