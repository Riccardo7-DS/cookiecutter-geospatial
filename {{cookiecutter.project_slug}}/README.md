# {{cookiecutter.project_name}}

{{cookiecutter.description}}

## Setup

Install with [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

Or install in editable mode:

```bash
pip install -e ".[dev]"
```

## Project structure

```
{{cookiecutter.project_slug}}/
├── pyproject.toml
├── src/
│   └── {{cookiecutter.package_name}}/
│       ├── __init__.py
│       └── definitions.py      # ROOT_DIR, DATA_PATH, OUTPUT_PATH
├── data/                       # Input data (git-ignored)
├── notebooks/                  # Jupyter notebooks
├── output/                     # Results (git-ignored)
└── tests/
```

## Usage

```python
from {{cookiecutter.package_name}} import DATA_PATH, OUTPUT_PATH
```
