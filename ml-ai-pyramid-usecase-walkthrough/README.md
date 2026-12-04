# ML-to-AI Use Case Demonstration Laboratory

This package contains the single-notebook front end and the complete 20-domain methodology catalog.

## Files
- `ML_to_AI_Use_Case_Demonstration_Laboratory.ipynb` — interactive laboratory and complete catalog
- `README.md` — setup and usage
- `requirements.txt` — baseline dependencies

## Quick start
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```
Open the notebook and run cells from top to bottom.

## Data
The built-in reference is scikit-learn's Wine dataset. Import a CSV by setting `load_csv("path/to/file.csv", target="target_column")`. For unlabeled data, set target to `None` and use unsupervised experiments.

## Coverage
The notebook includes the original 20-domain taxonomy. Each method is identified as runnable on tabular data, runnable with transformed/synthetic data, optional-package dependent, or a modality/architecture demonstration. This prevents invalid comparisons (for example, treating a small tabular classification dataset as a meaningful training corpus for image diffusion or a foundation LLM).
