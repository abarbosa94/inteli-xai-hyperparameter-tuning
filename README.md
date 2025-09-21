# XAI Course

An Explainable AI course with interactive Jupyter notebook presentations covering model performance, hyperparameter tuning, and interpretability techniques.

## Quick Start

### Prerequisites
- Python 3.8+
- [uv package manager](https://docs.astral.sh/uv/)

### Installation

1. **Install uv** (choose one method):

   **Windows (PowerShell):**
   ```powershell
   powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

   **Unix/Linux/macOS:**
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

   **Or via pip:**
   ```bash
   pip install uv
   ```

2. **Clone and setup project**:
   ```bash
   git clone <repository-url>
   cd xai-course
   uv sync
   ```

3. **Activate virtual environment**:

   **Windows:**
   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   **Unix/Linux/macOS:**
   ```bash
   source .venv/bin/activate
   ```

## Running the Course

### Start Jupyter Notebook

1. **Ensure virtual environment is activated** (see installation steps above)

2. **Launch Jupyter:**
   ```bash
   jupyter notebook
   ```

3. **Open the course slides:**
   - Navigate to `ml_class_slides.ipynb` in the browser interface
   - Or directly: `jupyter notebook ml_class_slides.ipynb`

### Alternative: JupyterLab

```bash
jupyter lab
```

## Course Content

The interactive presentation covers:

- **Part 1:** Beyond Accuracy - Precision, Recall, F1-Score
- **Part 2:** Hyperparameter Tuning - Grid Search, Random Search
- **Part 3:** Explainable AI - Linear Models, SHAP
- **Synthesis:** Performance, Complexity, and Interpretability Trade-offs
- **Hands-on Activity:** Model evolution challenge

## Project Structure

```
xai-course/
├── .venv/                     # Virtual environment
├── pyproject.toml             # Project configuration and dependencies
├── ml_class_slides.ipynb      # Main course presentation
├── images/                    # Course visual assets
│   └── interpretability-tradeoff.jpg
└── README.md                  # This file
```

## Troubleshooting

### Jupyter Issues

**404 Not Found errors:**
1. Restart Jupyter (Ctrl+C, then restart)
2. Clear browser cache or use incognito mode
3. Verify notebook exists: `ls *.ipynb`

**Environment corruption:**
```bash
# Recreate virtual environment
rm -rf .venv        # Unix/Linux/macOS
# Remove-Item -Recurse -Force .venv    # Windows PowerShell

uv sync
```

### Package Issues

**Missing dependencies:**
```bash
uv sync --reinstall
```

**Python version conflicts:**
Check `pyproject.toml` for required Python version and ensure compatibility.

## Technical Details

This project uses:
- **uv** - Fast, reliable Python package manager
- **Virtual environment** - Isolated dependency management
- **pyproject.toml** - Modern Python project configuration

The setup ensures reproducible environments across different systems and Python installations.