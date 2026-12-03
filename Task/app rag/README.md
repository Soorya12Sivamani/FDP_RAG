# UNIT-1 AI PDF RAG Chatbot

A local Streamlit chatbot that retrieves relevant passages from the supplied PDF with BM25 and asks a Groq chat model to answer from those passages. Answers include PDF page citations. The PDF is already included in `docs/`.

## Step-by-step setup on Windows

### 1. Install Python

Install Python 3.11 or newer from [python.org](https://www.python.org/downloads/windows/). During setup, select **Add Python to PATH**. Open a new PowerShell window and check:

```powershell
py --version
```

If `py` is not recognized, rerun the Python installer and enable the launcher/PATH options.

### 2. Open this project folder

In PowerShell, change to the folder where you extracted this project. For example:

```powershell
cd "C:\RAG APP"
```

The folder should contain `app.py`, `requirements.txt`, and `docs\UNIT-1 AI.pdf`.

### 3. Create a virtual environment

```powershell
py -m venv .venv
```

### 4. Activate it

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use this for the current terminal only, then activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 5. Install the required packages

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 6. Get a Groq API key

Create a key at [Groq Console](https://console.groq.com/keys). In the app, paste it into the **Groq API key** box in the sidebar. The app uses the key only for model requests; it is not written to a file. You can instead copy `.env.example` to `.env` and place the key after `GROQ_API_KEY=`.

### 7. Start the chatbot

```powershell
python -m streamlit run app.py
```

The browser will open the chat page. The included UNIT-1 PDF loads by default. Ask a question in the box at the bottom; expand **Retrieved PDF passages** to inspect the passages and page numbers used.

## Use another PDF

Use **Use a different PDF (optional)** in the left sidebar. The uploaded PDF is processed in memory for that app session and replaces the bundled PDF for the current run.

## How this RAG app works

1. `pypdf` extracts text from each PDF page.
2. The app splits text into overlapping chunks while retaining page numbers.
3. BM25 ranks the chunks that best match your question.
4. The top passages and question go to the Groq model.
5. The model answers only from those passages and includes page citations.

This version uses lexical BM25 retrieval to keep Windows setup lightweight. Scanned PDFs need OCR before their text can be searched.

## Common fixes

- **`Python was not found`:** install Python and open a new terminal; check `py --version`.
- **`No module named ...`:** activate `.venv`, then run `python -m pip install -r requirements.txt` in this folder.
- **`No readable text was found`:** the PDF may contain scanned images; OCR it first.
- **Groq authentication/model error:** confirm the API key and check Groq's current supported model IDs. Set `GROQ_MODEL` in `.env` if you want another model.
- **Run command from the wrong folder:** use `cd` to enter the folder containing `app.py` before launching Streamlit.
