# AI-Powered Text-to-Presentation

A single-notebook project that converts text into concise summaries, question-answer pairs, evaluation metrics, and a styled PowerPoint presentation using both a direct LLM approach and a RAG (retrieval-augmented generation) method. The interactive Gradio UI (in `Main.ipynb`) accepts a `.txt` file, runs both methods, compares their performance, and generates a downloadable PPTX and evaluation artifacts.

## Key Features

- Two text-processing pipelines:
  - `Qwen` (direct LLM prompts): summarization + QA generation
  - `RAG_Qwen` (retrieval + LLM): FAISS indexing, reranking, then summarization + QA generation
- Automatic slide generation: creates a professional PowerPoint (`.pptx`) with themed slides, highlights, and Q&A sections.
- Evaluation module comparing methods by Relevance, Conciseness, and Coverage; exports `evaluation_results.csv` and `evaluation_chart.png`.
- Simple Gradio-based UI to upload a `.txt` file and run the pipeline interactively.
- Optional translation support via an external Google Apps Script endpoint.

## Project Structure

- `Main.ipynb` — primary notebook implementing the full pipeline and Gradio demo (single file project).

## Requirements & Dependencies

The notebook installs or imports the following Python packages (detected from `Main.ipynb`):

- faiss-cpu
- langdetect
- python-pptx
- sentence_transformers
- gradio
- torch
- transformers
- numpy
- pandas
- matplotlib
- scikit-learn (sklearn)
- requests
- faiss

Note: `Main.ipynb` contains a cell that runs:

```bash
!pip install faiss-cpu langdetect python-pptx sentence_transformers gradio
```

(Other libraries used are imported in the notebook and may need to be installed separately depending on your environment.)

## Installation & Setup

1. Install Python (version compatible with the above packages). Create and activate a virtual environment:

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# or Command Prompt
.\.venv\Scripts\activate
```

2. Install core dependencies (from the notebook):

```bash
pip install faiss-cpu langdetect python-pptx sentence_transformers gradio torch transformers numpy pandas matplotlib scikit-learn requests
```

3. Launch Jupyter Notebook and open `Main.ipynb`:

```bash
jupyter notebook Main.ipynb
```

4. Run the notebook cells in order. The Gradio demo block at the end will start a local web UI; follow the printed URL to open it.

## Usage Examples

- Run the notebook, then in the Gradio UI upload a `.txt` file and click the `Generate` button. The pipeline will:
  - Run the old LLM-based method and the RAG-based method
  - Produce `evaluation_results.csv` and `evaluation_chart.png`
  - Generate a presentation file (e.g., `presentation.pptx`) and attempt to open it automatically

- Programmatic (within the notebook) examples:

```python
# Example: run evaluation pipeline on a text string (within notebook environment)
from Main import run_evaluation  # if notebook converted to script, otherwise run cells and call functions
results = run_evaluation("Long input text goes here...")
# returns paths: ("evaluation_chart.png", "evaluation_results.csv", "presentation.pptx")
```

- The Gradio demo is launched by `demo.launch(share=True)` inside the notebook; after running the cell the terminal output will show a local URL.

## Contribution Guidelines

- This repository currently consists of a single notebook. If you want to contribute:
  - Open an issue describing the improvement or bug.
  - Fork the repository and make changes in a script/module form (prefer `.py` files for reusability), then open a pull request.
  - Keep changes focused and provide small, testable commits.
  - If adding new dependencies, update the README and include a `requirements.txt` or `pyproject.toml`.

## Additional Notes

- The notebook references a remote translation endpoint (`TRANSLATE_URL`) implemented as a Google Apps Script. That endpoint is used for optional translation and is external to this repo.
- The notebook expects access to local hardware for model loading (e.g., CPU/GPU) and may attempt to download large model weights via `transformers` when using `Qwen/Qwen2.5-1.5B-Instruct`.
- If you plan to run the LLM-based parts locally, ensure sufficient RAM/VRAM or adapt the code to use a remote inference endpoint.

## Contact / Further Documentation

If you are the repository owner or maintainer and want to add more context (goals, roadmap, license, or example data), add a brief `CONTRIBUTING.md` and a proper `LICENSE` file. For questions, open an issue in this repository.
