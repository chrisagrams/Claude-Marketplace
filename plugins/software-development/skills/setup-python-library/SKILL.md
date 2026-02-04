---
name: setup-python-library
description: Set up a Python library project with proper structure for PyPI publication.
---

# Python Library Setup

## Overview

This guide covers the essential files and structure needed to create a Python library suitable for publication on PyPI. A properly structured project ensures installability, maintainability, and discoverability.

## Required Project Structure

```
my-library/
├── src/
│   └── my_library/
│       ├── __init__.py
│       └── core.py
├── tests/
│   └── test_basic.py
├── pyproject.toml
├── README.md
├── LICENSE
└── .gitignore
```

## Essential Files

### 1. Package __init__.py File

The `__init__.py` file is required for Python to recognize a directory as a package. Create `src/<package_name>/__init__.py` with:

```python
"""A short description of your library."""

__version__ = "0.1.0"

# Optionally expose public API
from .core import main_function
```

Key elements for `__init__.py`:
- **Docstring** – Describes the package purpose
- **`__version__`** – Defines the package version string
- **Public imports** – Re-export key functions/classes for convenient access

Without an `__init__.py` file, Python won't recognize the directory as an importable package.

### 2. pyproject.toml

The modern standard for Python project configuration:

```toml
[project]
name = "my-library"
version = "0.1.0"
description = "A short description of your library"
readme = "README.md"
license = "MIT"
requires-python = ">=3.10"
authors = [
    { name = "Your Name", email = "you@example.com" },
]
dependencies = []

[project.optional-dependencies]
dev = ["pytest>=8.0", "ruff>=0.4"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/my_library"]
```

### 3. Test Setup

Create `tests/test_basic.py`:

```python
from my_library import __version__

def test_version():
    assert __version__ == "0.1.0"
```

Run tests with:
```bash
uv sync --extra dev
uv run pytest
```

### 4. Supporting Files

- **README.md** – Installation instructions and usage examples
- **LICENSE** – MIT, Apache 2.0, or other appropriate license
- **.gitignore** – Exclude `__pycache__/`, `dist/`, `*.egg-info/`, `.venv/`, `uv.lock`

## Development Workflow with uv

### Initial Setup

```bash
# Create a new project (if starting fresh)
uv init my-library --lib

# Or sync an existing project
uv sync
```

### Installing Dependencies

```bash
# Sync all dependencies including dev extras
uv sync --extra dev

# Add a new dependency
uv add requests

# Add a dev dependency
uv add --optional dev mypy
```

### Running Commands

```bash
# Run tests
uv run pytest

# Run linter
uv run ruff check .

# Run any Python script
uv run python -m my_library
```

### Building and Publishing

```bash
# Build the package
uv build

# Publish to PyPI (requires authentication)
uv publish
```

## Checklist

- [ ] `__init__.py` exists with `__version__` defined
- [ ] `pyproject.toml` has name, version, description, authors, license
- [ ] README.md documents installation and usage
- [ ] LICENSE file is present
- [ ] Tests pass with `uv run pytest`
- [ ] `uv.lock` is committed to version control for reproducibility

## Common Pitfalls

- Missing `__init__.py` prevents Python from recognizing the package
- Forgetting to define `__version__` in `__init__.py`
- Version mismatch between `__init__.py` and `pyproject.toml`
- Forgetting to run `uv sync` after modifying dependencies in `pyproject.toml`