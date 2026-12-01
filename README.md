# PyTemplate

This is a cookie cutter template for Python projects. It is highly opinionated.

## Features

- A `pyproject.toml` file with strict linting
- A Makefile whose `init` target will ensure Python development packages
  for testing, linting, and documentation are installed and available in
  the virtual environment
- Git hooks to ensure Gitflow, version checks, linting, and unit tests
  are all done prior to commit
- A docs directory pre-filled with boilerplate documentation
- A `mkdocs` configuration that can be used right away.
- Boilerplate unit tests

## How to Use

```sh
cookiecutter https://github.com/PentheusLennuye/pyproject
```
