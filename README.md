# cookiecutter-geospatial

A cookiecutter template for geospatial Python projects using `uv` and `hatchling`.

## Requirements

```bash
pip install cookiecutter
```

## Usage

```bash
cookiecutter path/to/cookiecutter-geospatial
```

You will be prompted for:

| Variable | Default | Description |
|---|---|---|
| `project_name` | My Geospatial Project | Human-readable name |
| `project_slug` | my-geospatial-project | Directory and package name (auto-derived) |
| `package_name` | my_geospatial_project | Python import name (auto-derived) |
| `description` | A short description... | One-liner description |
| `author_name` | Riccardo D'Ercole | Author |
| `python_version` | 3.11 | Minimum Python version |

## What you get

```
my-geospatial-project/
├── pyproject.toml          # hatchling build, geospatial deps
├── .gitignore
├── .env.example
├── .python-version
├── README.md
├── data/
├── notebooks/
├── output/
├── tests/
└── src/
    └── my_geospatial_project/
        ├── __init__.py
        └── definitions.py  # ROOT_DIR, DATA_PATH, OUTPUT_PATH
```

## Dependencies included

- `numpy`, `pandas`, `scipy`
- `xarray`, `rasterio`, `rioxarray`
- `shapely`, `geopandas`, `pyproj`
- `tqdm`, `python-dotenv`

Dev extras: `pytest`, `ipykernel`, `matplotlib`

## After generation

```bash
cd my-geospatial-project
uv sync
```
