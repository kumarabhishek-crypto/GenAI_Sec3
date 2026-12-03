# Transformer Attention Visualization (BERT vs GPT-2)

## Quick Start in VS Code

1. **Extract & Open**: Unzip this folder and open `attention_viz_project` in VS Code (`File > Open Folder...`).
2. **Create a Virtual Environment** (Open Terminal in VS Code with `Ctrl + ~`):
   - **Windows**:
     ```bash
     python -m venv .venv
     .venv\Scripts\activate
     ```
   - **macOS / Linux**:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```
3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
4. **Run the Script**:
   - Press **`F5`** in VS Code (pre-configured via `.vscode/launch.json`), **OR**
   - Run from the terminal:
     ```bash
     python attention_viz.py
     ```
   - Optional custom flags:
     ```bash
     python attention_viz.py --text "The dog chased the ball because it was fast." --layer 6 --head 2
     ```

## Outputs
All generated attention heatmaps are saved automatically inside the `./outputs/` folder. Note that the default `--text` argument must contain the word `"it"` unless you modify line 79 in `attention_viz.py`.
