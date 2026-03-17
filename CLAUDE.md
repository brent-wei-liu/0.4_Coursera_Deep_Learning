# CLAUDE.md

## Project Overview

This repository contains coursework and exercises from the [Coursera Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning). It is a Python-based educational project authored by Wei Liu, licensed under MIT.

## Repository Structure

```
/
├── .gitignore       # Python-specific ignore rules
├── LICENSE          # MIT License
├── README.md        # Project readme
└── CLAUDE.md        # This file
```

The repository is in an early stage. Future content is expected to include:
- Jupyter notebooks (`.ipynb`) with course exercises and assignments
- Python scripts (`.py`) for deep learning models and utilities
- Datasets or data-loading scripts used in coursework

## Tech Stack

- **Language**: Python
- **Domain**: Deep learning, neural networks, machine learning
- **Expected libraries**: NumPy, TensorFlow/Keras, Matplotlib (typical for this Coursera specialization)
- **Notebooks**: Jupyter Notebook support (`.ipynb_checkpoints` in `.gitignore`)

## Development Setup

```bash
# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies (when requirements.txt is added)
pip install -r requirements.txt

# Launch Jupyter notebooks
jupyter notebook
```

No `requirements.txt` or dependency manifest exists yet. When adding one, include at minimum:
- `numpy`
- `matplotlib`
- `jupyter`
- Framework dependencies (e.g., `tensorflow` or `keras`)

## Conventions

### Code Style
- No linter or formatter is configured. When adding Python files, follow PEP 8.
- No type-checking tools (mypy, pyright) are configured.

### Git
- **Default branch**: `master`
- **Commit messages**: Short, descriptive (e.g., "Initial commit")
- No CI/CD pipelines or pre-commit hooks are configured.

### File Organization
- Keep notebooks organized by course/week if content grows (e.g., `Course1/Week1/`)
- Place utility functions in separate `.py` modules rather than duplicating across notebooks
- Do not commit large dataset files; use `.gitignore` or document download instructions instead

## Notes for AI Assistants

- This is an educational/personal project — keep changes simple and focused
- No build system, test suite, or CI pipeline exists; do not assume their presence
- The `.gitignore` is comprehensive for Python projects; respect its patterns
- When adding new files, prefer Jupyter notebooks for exploratory work and `.py` files for reusable code
- Do not add unnecessary tooling or configuration unless explicitly requested
