# Experiment 11: LLM Sampling Sweep & Interactive Demo

## Setup in VS Code

1. Extract this ZIP and open the `exp11_sampling` folder in **VS Code** (`File > Open Folder...`).
2. Open the VS Code Terminal (`Ctrl + ~` or `Terminal > New Terminal`) and create/activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running the Project

### Option A: Interactive Web Demo (`app.py`)
Run in terminal (or press `F5` and select **1. Run Web Demo**):
```bash
uvicorn app:app --reload
```
Open **http://127.0.0.1:8000** in your browser to adjust `Temperature`, `Top-k`, `Top-p`, and `Greedy` settings live.

### Option B: Batch Sampling Sweep (`sweep.py`)
- Quick test (first 5 questions, 45 generations):
  ```bash
  python sweep.py --quick
  ```
- Full sweep (all 10 questions, 90 generations):
  ```bash
  python sweep.py
  ```
Outputs `sweep_raw.csv`, `sweep_summary.csv`, and `pass_rate.png`.

### Option C: Human Review Comparison (`review.py`)
After editing the `reviewed_label` column in `sweep_raw.csv`, run:
```bash
python review.py
```

> **Note:** On the first run, Hugging Face will download `Qwen/Qwen2.5-0.5B-Instruct` (~1 GB).
