# Pandas for Beginners/Intermediate

Welcome to the Pandas Tutorial!
In this tutorial we will go through some basic to intermediate concepts in Python

- How to load data and select subsets of it
- How to aggregate data
- How to concisely manipulate data using
- Putting it all together - analyse a dataset using the functions we've learned

Make sure you have [git](https://git-scm.com/)
and [uv](https://docs.astral.sh/uv/getting-started/installation/) installed

## Clone the repo

```bash
git clone https://github.com/andersbogsnes/pandas_tutorial.git`
cd pandas_tutorial
```

## Install dependencies

```bash
uv sync
```

## Start JupyterLab

```bash
uv run jupyter lab
```

# If you don't have/want uv (though I highly recommend it!)

### Create a virtualenv

```bash
python -m venv venv
```

### Activate Virtualenv

- Non-Windows
  ```bash
  source venv/bin/activate
  ```

- Windows
    ```powershell 
    env\Scripts\activate.bat
    ```

### Pip install requirements

```bash
pip install .
```

### Start JupyterLab

```bash
jupyter lab
```
