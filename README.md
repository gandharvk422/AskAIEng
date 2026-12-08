# AskAIEng

A question-answering app for AI/ML topics, built to answer from the open-source course [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) and cite the lessons it used.

**Status:** early development. Project setup is done; nothing is built yet.

## Project structure

```
AskAIEng/
├── ai-engineering-from-scratch/   # Cloned course repo (source content, not committed)
├── backend/                       # Python backend
├── frontend/                      # React frontend
├── data/                          # Generated files (not committed)
├── THIRD_PARTY_LICENSES
└── README.md
```

## Setup so far

1. Created the project folder and cloned the course repo into it:
   ```
   git clone https://github.com/rohitg00/ai-engineering-from-scratch.git
   ```
2. Created the `backend/`, `frontend/` and `data/` folders.
3. Created a Python virtual environment in `backend/` and installed:
   `fastapi`, `uvicorn`, `chromadb`, `rank_bm25`, `anthropic`, `sentence-transformers`.

## Credits and license

The course content comes from **AI Engineering from Scratch** by Rohit Ghumare, released under the MIT License. See `THIRD_PARTY_LICENSES` for the full license text.

This project is unofficial and is not affiliated with or endorsed by the original author.