# Installation

To quickly get started, simply download the [Latest Release](https://github.com/SaintNong/pseudocode/releases/latest) for your operating system here!

### Requirements
- Current directly supported operating systems (others will likely still work):
    - Ubuntu 24.04+
    - Windows 10+
- Terminal with [ANSI Colour Code](https://en.wikipedia.org/wiki/ANSI_escape_code) support
    - While not a strict requirement to *only* run scripts, the error codes and REPL rely on this feature.
- For Syntax Highlighting and Snippets
    - [Visual Studio Code](https://code.visualstudio.com/download)
    - [npm](https://www.npmjs.com/) for VSCode extension manager


For other operating systems or if you want to contribute, you will need to head to our [manual compile instructions](#manually-compiling-the-interpreter).


## Visual Studio Code Extension (Highly recommended)

To enable syntax highlighting and snippets for the `.scsa` files you write:
```bash
# 1. Download the Project
# You can download the zip file by clicking the green 'Code' button
# on the repository if you do not have git
git clone https://github.com/SaintNong/pseudocode.git
cd pseudocode/vscode

# 2. Package the Extension
# Package the extension (requires npm)
# You will need to select 'yes' a few times
npx vsce package

# 3. Install the packaged extension file
# Optionally you could just right click the file in VSCode and click Install
code --install-extension *.vsix
```

## Manually compiling the Interpreter

> [!NOTE]
> This part is for people who want to contribute to the project, or have an operating system not already supported by our releases. Manually compiling the interpreter is not a requirement to use it.

#### This section requires
- A C++ compiler with support for C++17
    - Most C++ compilers should support this
- [CMake 3.15+](https://cmake.org/download/)
- [clang-format](https://clang.llvm.org/docs/ClangFormat.html) if you want to contribute

```bash
# 1. Configure the project in CMake
cmake -B build -DCMAKE_BUILD_TYPE=Release

# 2. Build the executable
cmake --build build --config Release

# 3. Executable
# The executable should now be in the 'build' directory
# Linux/macOS: ./build/scsa
# Windows: .\build\scsa.exe
# You can now install the executable yourself by placing it somewhere accessible by PATH
```
