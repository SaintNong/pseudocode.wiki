## Quick Start
1. Download the [Latest Release](https://github.com/SaintNong/pseudocode/releases/latest) for your operating system. Then move the downloaded binary to a place accessible by your system's [PATH](https://en.wikipedia.org/wiki/PATH_(variable)).
2. Install the [VSCode Extension](https://marketplace.visualstudio.com/items?itemName=SaintNong.scsa-pseudocode) by clicking the link or searching 'SCSA Pseudocode' on the extension marketplace.
3. You are now ready to write and run pseudocode programs! Just run `scsa` from your terminal to access the interpreter.

### Requirements
- Current **directly** supported operating systems (others likely still work):
    - Ubuntu 24.04+
    - Windows 10+
- Terminal with [ANSI Colour Code](https://en.wikipedia.org/wiki/ANSI_escape_code) support
    - While not a strict requirement to *only* run scripts, the error codes and REPL rely on this feature.
- For Syntax Highlighting and Snippets
    - [Visual Studio Code](https://code.visualstudio.com/download)


For non direct support operating systems, or if you want to contribute, you will need to head to our [manual compile instructions](#manually-compiling-the-interpreter).


## Visual Studio Code Extension (Highly recommended)

- For syntax highlighting and snippets it is recommended you download the compatible [VSCode Extension](https://marketplace.visualstudio.com/items?itemName=SaintNong.scsa-pseudocode)!

- If you want take a look at what the extension is doing or package the extension yourself, you can check the `/vscode` folder in this repository.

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
