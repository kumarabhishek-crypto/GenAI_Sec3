# Experiment 10 – Three Transformer Families (DSA Tutor)

FastAPI web application comparing three distinct Transformer architectures on Data Structures & Algorithms (DSA) tasks:
- **Encoder-only (`bert-base-uncased`)**: Masked language modeling (`[MASK]` token prediction)
- **Decoder-only (`distilgpt2`)**: Autoregressive next-token continuation
- **Encoder-Decoder (`google/flan-t5-small`)**: Sequence-to-sequence instruction following

## Project Structure

```text
exp10-transformer-dsa-tutor/
├── app.py               # FastAPI server and Hugging Face model pipelines
├── requirements.txt     # Python dependencies
├── README.md            # Setup & execution instructions
└── static/
    └── index.html         # Web UI served at http://127.0.0.1:8000
```

## How to Run in VS Code

1. **Extract** this ZIP folder and open `exp10-transformer-dsa-tutor` in **VS Code** (`File > Open Folder...`).
2. **Open the integrated terminal** (`Ctrl + ~` or `Terminal > New Terminal`).
3. **Create and activate a virtual environment** (recommended):
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
4. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
5. **Start the server:**
   ```bash
   uvicorn app:app --reload
   ```
   *(Or run `python app.py` directly.)*
   > **Note:** On first startup, Hugging Face will download `bert-base-uncased`, `distilgpt2`, and `google/flan-t5-small` (~1.1 GB total). Subsequent runs load from local cache.
6. **Open in browser:**
   - Web interface: [http://127.0.0.1:8000](http://127.0.0.1:8000)
   - Interactive API docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
