# Building SVF-Python from Scratch on macOS

## 1. Introduction

This document describes how to build **SVF-Python** from scratch on a Mac. If you can’t use a pre-built wheel due to environment, network, or other constraints, follow these steps to compile and install the package locally.

> **Note**: These instructions assume macOS with the standard Apple Clang toolchain. Some details may vary based on your Xcode or Command Line Tools setup.

## 2. Prerequisites

1. **macOS Toolchain**  
   - Xcode or the Command Line Tools installed. You can verify by running:
     ```bash
     xcode-select --install
     ```
2. **Python 3.8 – 3.13**  
   - Make sure `python3` is installed. If using [[Homebrew](https://brew.sh/)](https://brew.sh/), you can install an up-to-date Python:
     ```bash
     brew install python
     ```
   - Alternatively, you can install multiple Python version via [`pyenv`](https://github.com/pyenv/pyenv) and setup your virtual env.

3. **Pip / Wheel / Setuptools**  
   - It’s often helpful to have the latest versions:
     ```bash
     python3 -m pip install --upgrade pip setuptools wheel
     ```
4. **Git**  
   - Ensure you have Git installed (macOS usually has it by default).

## 3. Download the Source

```bash
git clone https://github.com/SVF-tools/SVF-Python.git
cd SVF-Python
```

The repository includes a script named `build_from_scratch.sh` that automates the compilation steps.

## 4. Prepare for the Build

Inside the `SVF-Python` directory:

1. **Clean Up (If Rebuilding)**  
   If you’ve attempted a previous build, remove cached directories:
   ```bash
   rm -rf build dist pysvf.egg-info pysvf/SVF
   ```

2. **Adjust `build_from_scratch.sh`**  
   - Open the script in a text editor.
   - Update the Python binary path and version, if needed:
     ```bash
     VERSION="0.1.3.dev7"
     PYTHON_BIN="python3"
     ```
   - Confirm it points to the correct `python3` interpreter on your system.

## 5. Building SVF-Python

1. **Clone SVF (Optional Depth)**  
   The script expects an `SVF` directory. You can pull it in with minimal history:
   ```bash
   git clone https://github.com/SVF-tools/SVF.git SVF --depth 1
   ```
2. **Run the Build Script**  
   ```bash
   bash build_from_scratch.sh
   ```
   This script should:
   - Compile SVF using CMake.
   - Build the Python extension.
   - Produce a `.whl` file in the `dist/` folder if all goes well.

> **Note**: The build process may take some time, especially the first time you compile SVF.

## 6. Installing the Wheel

Once the build is finished:

1. Check the generated file name in `dist/`.
2. Install it via `pip`:
   ```bash
   python3 -m pip install dist/YOUR_SVF_PYTHON.whl
   ```
   
If installation completes without errors, you should have `pysvf` available in your Python environment.

## 7. Quick Test

1. Change to `test_cases`:
   ```bash
   cd test_cases
   ```
2. Run the test script:
   ```bash
   python3 test.py
   ```
3. If everything is set up correctly, you’ll see output related to ICFG (e.g., `CallICFGNode`, `RetICFGNode`, etc.) from the example bitcode.

Unlike the `pip install` pre-built wheels from Pypi, it has no dependency installation process. You should see a bunch of output from ICFGNode from the bitcodes.
```angular2html
.... [Other output
CallICFGNode45 {fun: main{ "ln": 21, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }}
   call void @svf_assert(i1 noundef zeroext %cmp), !dbg !47 CallICFGNode: { "ln": 21, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }

RetICFGNode46 {fun: main{ "ln": 21, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }}
   call void @svf_assert(i1 noundef zeroext %cmp), !dbg !47 RetICFGNode: { "ln": 21, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }

IntraICFGNode47 {fun: main{ "ln": 22, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }}
   ret i32 0, !dbg !48 { "ln": 22, "cl": 5, "fl": "src/ae_assert_tests/BASIC_array_2d_0-0.c" }

```

## 8. Troubleshooting

- **Missing or Incompatible CMake**  
  If the build fails, verify your CMake version (`cmake --version`).
- **Command Line Tools**  
  Make sure you installed Xcode or Command Line Tools; missing compilers often cause build issues.
- **Python Development Headers**  
  If you see errors about missing headers, ensure the correct Python dev headers are installed. (On Homebrew Python, this is usually included by default.)

## 9. Conclusion

With the above steps, you can build and install SVF-Python on macOS. Once installed, you can import `pysvf` in your scripts and start using SVF’s static analysis capabilities.

For more in-depth usage, refer to:
- [[Official SVF Documentation](https://github.com/SVF-tools/SVF)](https://github.com/SVF-tools/SVF)
- The `pysvf` API reference in the repository

