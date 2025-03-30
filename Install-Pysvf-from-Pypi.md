
# Pysvf: Python Bindings for [SVF](https://github.com/SVF-tools/SVF)

## 1. Introduction

**pysvf** is a Python wrapper around the [SVF](https://github.com/SVF-tools/SVF) static analysis framework, allowing you to analyze LLVM bitcode within Python scripts. This guide explains how to install **pysvf** using `pip`, and how to run a quick test to ensure everything is working correctly.

- If you need to compile from source (e.g., for macOS or other environments without pre-built wheels), see [Build From Scratch](./Install-Pysvf-from-Scratch-(MacOS)).


---

## 2. Install SVF-Python

### 2.1 Prerequisite

- **Python Versions**: 3.8 up to 3.11 are supported.  
- **pip** / **setuptools** / **wheel** (latest versions recommended).

### 2.2 Installation Command

Install **pysvf** via pip (replace `test.pypi.org` with the official PyPI index if desired):

```bash
python3 -m pip install -i https://test.pypi.org/simple/ pysvf
```

This fetches a pre-built wheel from pypi if available for your platform.

---

## 3. Demo

After installation, you can clone the **SVF-Python** repository to access test examples:

```bash
git clone https://github.com/SVF-tools/SVF-Python.git
cd SVF-Python/tutorials
```

We can see some Jupiter notebooks in the `tutorials` folder. Before running the examples, you need to install Jupyter Notebook:

```angular2html
python3 -m pip install jupyter
```

Then, you can run the examples (e.g. `pag.ipynb`) with the following command:

```bash
jupyter notebook pag.ipynb
```

Or you can open jupyter notebook in IDE like PyCharm or VSCode with jupyter notebook plugin.


## 5. Further Information

- **SVF Project**: [https://github.com/SVF-tools/SVF](https://github.com/SVF-tools/SVF)  
- **SVF-Python Repository**: [https://github.com/SVF-tools/SVF-Python](https://github.com/SVF-tools/SVF-Python)  
- For advanced topics (e.g., pointer analysis usage, graph traversal), see the [[SVF documentation](https://github.com/SVF-tools/SVF)](https://github.com/SVF-tools/SVF) or the `pysvf` API reference.
