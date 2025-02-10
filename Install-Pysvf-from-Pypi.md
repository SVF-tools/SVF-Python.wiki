
# Pysvf: Python Bindings for [[SVF](https://github.com/SVF-tools/SVF)](https://github.com/SVF-tools/SVF)

## 1. Introduction

**pysvf** is a Python wrapper around the [[SVF](https://github.com/SVF-tools/SVF)](https://github.com/SVF-tools/SVF) static analysis framework, allowing you to analyze LLVM bitcode within Python scripts. This guide explains how to install **pysvf** using `pip`, and how to run a quick test to ensure everything is working correctly.

1. If you just want to install **pysvf** and use it, follow the steps in [[Install SVF-Python](https://chatgpt.com/c/67a96218-6494-8013-b87e-98be8e43e7f2#2-install-svf-python)](#2-install-svf-python).
2. If you need to compile from source (e.g., for macOS or other environments without pre-built wheels), see [[Build From Scratch](https://chatgpt.com/c/Build_From_Scratch.md)](./Build_From_Scratch.md).
3. If you are publishing a new release (SVF maintainers only), see [[Build Release Whl](https://chatgpt.com/c/Build_Release_Whl.md)](./Build_Release_Whl.md).

---

## 2. Install SVF-Python

### 2.1 Prerequisite

- **Python Versions**: 3.8 up to 3.13 are supported.  
- **pip** / **setuptools** / **wheel** (latest versions recommended).

### 2.2 Installation Command

Install **pysvf** via pip (replace `test.pypi.org` with the official PyPI index if desired):

```bash
python3 -m pip install -i https://test.pypi.org/simple/ pysvf
```

This fetches a pre-built wheel if available for your platform or triggers an automated setup process (see [[first-time usage output](https://chatgpt.com/c/67a96218-6494-8013-b87e-98be8e43e7f2#3-demo)](#3-demo) below).

---

## 3. Demo

After installation, you can clone the **SVF-Python** repository to access test examples:

```bash
git clone https://github.com/SVF-tools/SVF-Python.git
cd SVF-Python/test_cases
python3 test.py
```

### First-Time Usage

- **Dependency Auto-Installation**  
  On the **first** run, you might see messages like:
  ```text
  SVF/Z3/LLVM dependencies not found.
  Running dependency installation process...
  Starting SVF/Z3/LLVM dependency installation...
  [1/5] Checking and removing existing SVF directory...
  [2/5] Cloning SVF repository...
  ...
  [4/5] Building SVF...
  [5/5] Finalizing installation...
  SVF_DIR: /path/to/site-packages/pysvf/SVF
  LLVM_DIR: /path/to/site-packages/pysvf/SVF/llvm-16.0.0.obj
  Z3_DIR:   /path/to/site-packages/pysvf/SVF/z3.obj
  ```
  This indicates **pysvf** is automatically downloading and building SVF, LLVM, and Z3 for your environment. It may take several minutes depending on your system and internet connection.

### Subsequent Usage

- **No Additional Setup**  
  If you’ve already installed and built the dependencies, you typically won’t see those install logs again.  
- **ICFG Output**  
  Running `test.py` should print details of the interprocedural control-flow graph (ICFG), for example:
  ```text
  CallICFGNode45 {fun: main{ "ln": 21, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }}
     call void @svf_assert(i1 noundef zeroext %cmp), !dbg !47 ...
  
  RetICFGNode46 {fun: main{ "ln": 21, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }}
     call void @svf_assert(i1 noundef zeroext %cmp), !dbg !47 ...
  
  IntraICFGNode47 {fun: main{ "ln": 22, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }}
     ret i32 0, !dbg !48 ...
  ```
  This confirms **pysvf** is installed and working as expected.

---

## 4. Additional Notes

- **Platform Support**:  
  - Pre-built wheels may be available for certain Linux or macOS versions. For unsupported platforms, refer to [[Build From Scratch](https://chatgpt.com/c/Build_From_Scratch.md)](./Build_From_Scratch.md).
- **Usage in Your Own Scripts**:  
  ```python
  import pysvf

  pag = pysvf.analyze("/path/to/bitcode.bc")
  icfg = pag.get_icfg()
  # ...
  ```
- **Troubleshooting**:  
  - If installation fails, ensure you have an updated `pip` and meet the system requirements.
  - If dependency downloads or builds fail, check your network connection or consult `build.log` in the `pysvf/SVF` directory.

---

## 5. Further Information

- **SVF Project**: [https://github.com/SVF-tools/SVF](https://github.com/SVF-tools/SVF)  
- **SVF-Python Repository**: [https://github.com/SVF-tools/SVF-Python](https://github.com/SVF-tools/SVF-Python)  
- For advanced topics (e.g., pointer analysis usage, graph traversal), see the [[SVF documentation](https://github.com/SVF-tools/SVF)](https://github.com/SVF-tools/SVF) or the `pysvf` API reference.
