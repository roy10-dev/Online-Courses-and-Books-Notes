# C++ Programming Fundamentals — Course Notes

## Course Links & References
* **Course Link:** [C++ Programming Fundamentals (Coursera)](https://www.coursera.org/learn/c-plus-plus-programming-fundamentals/home/welcome)
* **Google C++ Style Guide:** [https://google.github.io/styleguide/cppguide.html](https://google.github.io/styleguide/cppguide.html)
* **VS Code C++ Documentation:** [https://code.visualstudio.com/docs/languages/cpp](https://code.visualstudio.com/docs/languages/cpp)

---

## Table of Contents
1. [Header Files (`.h` / `.hpp`) & Multi-File Separation](#1-header-files-h--hpp--multi-file-separation)
2. [Naming Conventions & Code Documentation](#2-naming-conventions--code-documentation)
3. [Understanding the Compilation Process (Overview)](#3-understanding-the-compilation-process-overview)
4. [The Five Fundamental C++ Data Types](#4-the-five-fundamental-c-data-types)
5. [Type Deduction with `auto`](#5-type-deduction-with-auto)
6. [Explicit Type Conversion with `static_cast`](#6-explicit-type-conversion-with-static_cast)
7. [Enabling Compiler Warnings in VS Code](#7-enabling-compiler-warnings-in-vs-code)
8. [Validation Strategies for Safe Type Conversion](#8-validation-strategies-for-safe-type-conversion)
9. [Pre-Increment (`++a`) vs. Post-Increment (`a++`)](#9-pre-increment-a-vs-post-increment-a)
10. [Bitwise Operations Reference Table](#10-bitwise-operations-reference-table)
11. [Detailed Compilation Stages & Warning Flags](#11-detailed-compilation-stages--warning-flags)
12. [Multi-File C++ Project Organization](#12-multi-file-c-project-organization)
13. [Automating Builds with Makefiles](#13-automating-builds-with-makefiles)
14. [Systematic Debugging Techniques](#14-systematic-debugging-techniques)
15. [VS Code Debugging Resources](#15-vs-code-debugging-resources)
16. [Software Development Phases](#16-software-development-phases)
17. [Cross-Platform Builds with CMake](#17-cross-platform-builds-with-cmake)

---

## 1. Header Files (`.h` / `.hpp`) & Multi-File Separation

A header file (`.h` or `.hpp`) acts as a **table of contents** or **interface** for your C++ code. Its primary purpose is to share declarations (what functions, classes, and variables exist) across multiple `.cpp` files without duplicating the actual implementation code.

### 1.1 Separating "What" from "How" (Declarations vs. Definitions)
C++ compiles each `.cpp` file independently. If `main.cpp` wants to call a function written in `myUtils.cpp`, the compiler needs to know that function's name, parameters, and return type before it compiles `main.cpp`.

* **Header File (`myUtils.h`)** — Holds the **declaration** (the promise that something exists):
  ```cpp
  #pragma once
  void showMessage(); // Tells the compiler: "This function exists"
  ```

* **Source File (`myUtils.cpp`)** — Holds the **definition** (the actual code that runs):
  ```cpp
  #include "myUtils.h"
  #include <iostream>

  void showMessage() {
      std::cout << "Hello!" << std::endl;
  }
  ```

* **Main File (`main.cpp`)** — Uses `#include` to pull in the header so it can call the function:
  ```cpp
  #include "myUtils.h"

  int main() {
      showMessage();
      return 0;
  }
  ```

### 1.2 Key Benefits in Real Projects
* **Code Reusability Without Duplication:** Instead of copying and pasting function signatures or class layouts into 10 different `.cpp` files, you write them once in a header and `#include` that header wherever needed.
* **Faster Compilation:** Because the implementation lives in separate `.cpp` files, changing the internal logic of `myUtils.cpp` only requires recompiling that one file—not every file that includes `myUtils.h`.
* **Cleaner Organization & Team Collaboration:** Developers can look at a `.h` file to immediately see how to use a library or module without wading through thousands of lines of underlying logic.

### 1.3 How to Compile Multi-File Projects in Terminal
Because a header file only contains declarations, you must pass **all `.cpp` files** (not the `.h` file) to `clang++` so the linker can connect them:

```bash
clang++ main.cpp myUtils.cpp -o program
./program
```

---

## 2. Naming Conventions & Code Documentation

Naming conventions occupy a foundational space in making your code understandable:

1. **Variables and Functions:** Use meaningful `camelCase` for readability within variables and function names.  
   *Examples:* `int totalScore;` or `void calculateSum()`
2. **Classes:** Employ `PascalCase` for class names.  
   *Example:* `class GameEngine`
3. **Constants:** Conventionally, constants are all uppercase with underscores (`SCREAMING_SNAKE_CASE`).  
   *Example:* `const float PI_VALUE = 3.14159f;` *(Tip: adding the `f` suffix prevents implicit `double`-to-`float` narrowing warnings).*
4. **Function Documentation (Doxygen-style comments):**
   ```cpp
   /**
    * Calculates the player's new health after receiving damage.
    *
    * @param health The current health of the player.
    * @param damage The damage to be applied.
    * @return The updated health after applying the damage.
    */
   int applyDamage(int health, int damage) {
       return health - damage;
   }
   ```
5. **Class and Module Descriptions:**
   ```cpp
   // Class for managing a simple player's score
   class PlayerScore {
   private:
       int score;  // Current score value

   public:
       // Constructor to initialize score using a member initializer list
       PlayerScore() : score(0) {}

       // Function to update the player's score
       void updateScore(int points) {
           score += points; // Add points to current score
       }

       // Function to get the current score (marked const because it does not modify state)
       int getScore() const {
           return score;
       }
   };
   ```

---

## 3. Understanding the Compilation Process (Overview)

C++ relies on explicit compilation involving several phases:
* **Preprocessing:** Handles directives such as `#include`.
* **Compilation:** Converts code into object files while checking syntax.
* **Linking:** Integrates multiple object files into one executable.

*(See [Section 11](#11-detailed-compilation-stages--warning-flags) for a deeper breakdown and command-line flags.)*

---

## 4. The Five Fundamental C++ Data Types

1. `int` (integers)
2. `float` (single-precision floating-point numbers)
3. `double` (double-precision floating-point numbers)
4. `char` (single characters)
5. `bool` (boolean `true` / `false`)

---

## 5. Type Deduction with `auto`

* You **must initialize** an `auto` variable when you declare it (you can't just declare it without a value, because the compiler needs the initializer to deduce the type).
  ```cpp
  auto count = 10;   // Valid: deduced as int
  // auto uninit;    // Compiler error: cannot deduce type without initializer
  ```

---

## 6. Explicit Type Conversion with `static_cast`

In C++, the keyword is **`static_cast`**. It explicitly converts a value to a compatible type:

```cpp
double price = 19.99;
int roundedDown = static_cast<int>(price); // 19
```

* For numeric conversions, it makes the conversion clear, but it does **not** prevent loss of data—converting `double` to `int` discards (truncates) the fractional part.
* It’s also used for related class types. A downcast with `static_cast` has **no runtime type check**, so only use it when you know the object really is the target type. For a checked downcast of polymorphic classes, use `dynamic_cast` instead.

---

## 7. Enabling Compiler Warnings in VS Code

1. Open VS Code settings (`Ctrl+,`).
2. Search for **`C++ compiler flags`**.
3. Add warning flags such as `-Wall -Wconversion -Wfloat-conversion` to catch unsafe conversions.
4. **Alternative:** Modify your `tasks.json` build configuration to include these flags in your compiler arguments, so VS Code will underline potential conversion issues directly in your editor.

---

## 8. Validation Strategies for Safe Type Conversion

```cpp
#include <cmath>
#include <limits>

bool safeFloatToInt(float floatValue, int& result) {
    // Reject NaN and infinity.
    if (!std::isfinite(floatValue)) {
        return false;
    }

    // Compare using a wider floating-point type.
    // Do not compare against static_cast<float>(INT_MAX), because INT_MAX
    // may round up when converted to float on common 32-bit int systems.
    long double value = static_cast<long double>(floatValue);

    if (value < static_cast<long double>(std::numeric_limits<int>::min()) ||
        value > static_cast<long double>(std::numeric_limits<int>::max())) {
        return false;
    }

    result = static_cast<int>(floatValue);
    return true;
}
```

---

## 9. Pre-Increment (`++a`) vs. Post-Increment (`a++`)

Both `++a` (pre-increment) and `a++` (post-increment) add **1** to `a`, but they differ in **what value the expression evaluates to** when used inside a larger statement:

* **`++a` (pre-increment):** Increments `a` first, then uses the **new** value.
* **`a++` (post-increment):** Uses the **current** value first, then increments `a`.

### C++ Example
```cpp
#include <iostream>

int main() {
    int a = 5;
    int preResult = ++a;   // a becomes 6 first, then preResult gets 6
    std::cout << "After ++a -> preResult: " << preResult << ", a: " << a << "\n";

    a = 5;
    int postResult = a++;  // postResult gets 5 first, then a becomes 6
    std::cout << "After a++ -> postResult: " << postResult << ", a: " << a << "\n";

    return 0;
}
```

**Output:**
```text
After ++a -> preResult: 6, a: 6
After a++ -> postResult: 5, a: 6
```

> **Note:** When written on their own line like `++a;` or `a++;` without using the return value, both have the same net effect of adding `1` to `a`—though `++a` is often preferred for non-primitive types like iterators because it avoids making a temporary copy.

---

## 10. Bitwise Operations Reference Table

### 10.1 Basic Bitwise Operations

| Operation | Symbol | Description | Example Values | Binary Representation | Result |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **AND** | `&` | Returns `1` only when both bits are `1` | `5 & 3` | `0101 & 0011` | `0001` = `1` |
| **OR** | `\|` | Returns `1` when at least one bit is `1` | `5 \| 3` | `0101 \| 0011` | `0111` = `7` |
| **XOR** | `^` | Returns `1` when bits are different | `5 ^ 3` | `0101 ^ 0011` | `0110` = `6` |
| **NOT** | `~` | Flips all bits (`0→1`, `1→0`) | `~5` | `~0101` | `1010` = `-6`* |
| **Left Shift** | `<<` | Shifts bits left; vacated right bits filled with `0` | `5 << 1` | `0101 << 1` | `1010` = `10` |
| **Right Shift** | `>>` | Shifts bits right; for positive integers, vacated left bits filled with `0` | `5 >> 1` | `0101 >> 1` | `0010` = `2` |

*\*Note: The **NOT** operation result depends on the number of bits used (typically 32-bit signed integers using two's complement).*

### 10.2 Memory Aid: Bit-by-Bit Rules

| AND (`&`) | OR (`\|`) | XOR (`^`) |
| :---: | :---: | :---: |
| `0 & 0 = 0` | `0 \| 0 = 0` | `0 ^ 0 = 0` |
| `0 & 1 = 0` | `0 \| 1 = 1` | `0 ^ 1 = 1` |
| `1 & 0 = 0` | `1 \| 0 = 1` | `1 ^ 0 = 1` |
| `1 & 1 = 1` | `1 \| 1 = 1` | `1 ^ 1 = 0` |

### 10.3 Quick Reference: Common Use Cases
* **AND (`&`):** Masking bits (turning specific bits off)
* **OR (`|`):** Setting bits (turning specific bits on)
* **XOR (`^`):** Toggling bits (flipping specific bits)
* **Left Shift (`<<`):** Fast multiplication by powers of 2
* **Right Shift (`>>`):** Fast division by powers of 2

---

## 11. Detailed Compilation Stages & Warning Flags

```text
MyProject/
├── MyProgram.cpp
├── Utility.cpp
└── utils.h
```
*`MyProgram.cpp` contains the `main` function and acts as the central point where your program kicks off. `utils.h` / `Utility.cpp` handle utility functions.*

To compile this, run:
```bash
g++ MyProgram.cpp Utility.cpp -o MyProgram
```

Turning source code into an executable program involves three main stages:

1. **Preprocessing**
   * Expands preprocessor directives (e.g., `#include <iostream>`) and replaces macros (e.g., `#define PI 3.14159`) before compilation begins.
   * Commands: `g++ -E MyProgram.cpp` and `g++ -E Utility.cpp`
   * **`-E`:** Runs only the **preprocessor**—stripping comments, expanding `#define` macros, and pasting `#include` headers—without compiling (prints to `stdout` unless `-o` is specified, e.g., `-o MyProgram.ii`).

2. **Compiling**
   * Validates syntax and translates preprocessed source code into machine-readable **object files** (such as `.o` files), which are not standalone executables yet.
   * Example: `g++ -c MyProgram.cpp` produces `MyProgram.o`; `g++ -c Utility.cpp` produces `Utility.o`.
   * *Internal breakdown (2 sub-stages):*
     1. **Compilation (to assembly):** `g++ -S MyProgram.cpp` and `g++ -S Utility.cpp` produce `MyProgram.s` and `Utility.s` *(runs preprocessing first when given `.cpp` files; pass `.ii` files to skip preprocessing)*. Here **`-S`** stops right after translating C++ into human-readable `.s` assembly code.
     2. **Assembly (to object code):** `g++ -c MyProgram.s` produces `MyProgram.o`, and `g++ -c Utility.s` produces `Utility.o`.

3. **Linking**
   * Merges object files and links required libraries to resolve dependencies and produce the final executable.
   * Example: `g++ MyProgram.o Utility.o -o MyProgram`

### Warnings & Code Quality Flags
* **`g++ -Wall -Wextra ...`**
  * **`-Wall`:** Enables standard compiler warnings for suspicious constructs (including unused local variables, `-Wunused-variable`).
  * **`-Wextra`:** Enables additional warnings not covered by `-Wall` (such as unused function parameters, `-Wunused-parameter`, and signed/unsigned comparisons, `-Wsign-compare`).
* **`g++ -Werror ...`**
  * **`-Werror`:** Forces the compiler to treat **all warnings as errors**, halting compilation until every warning is resolved.

---

## 12. Multi-File C++ Project Organization

* **Header Files (`.h`):** Store declarations (functions, classes, etc.).
* **Source Files (`.cpp`):** Contain implementation details.
* **Sample Layout:**
  * `main.cpp`: Program entry point.
  * `utils.h` / `utils.cpp`: Utility function declarations and implementations.
  * `computation.h` / `computation.cpp`: Computation logic declarations and implementations (placed under `includes/` for headers in the example).
* **Separate Compilation:** Compile each `.cpp` file into an object file with `-c` first, then link the object files together. Only modified files need recompilation when changes are made, speeding up builds.

---

## 13. Automating Builds with Makefiles

Makefiles automate builds, improve consistency, reduce typing errors, and only recompile changed targets. A Makefile describes how to turn source files into executable files. It is useful because `make` only rebuilds targets whose dependencies have changed.

### 13.1 Basic C++ Makefile
```make
CXX := clang++
CXXFLAGS := -std=c++17 -Wall -Wextra -pedantic

TARGET := program
SOURCES := main.cpp myUtils.cpp
HEADERS := myUtils.h

.PHONY: all run clean

all: $(TARGET)

$(TARGET): $(SOURCES) $(HEADERS)
	$(CXX) $(CXXFLAGS) $(SOURCES) -o $(TARGET)

run: $(TARGET)
	./$(TARGET)

clean:
	rm -f $(TARGET)
```

* `CXX`: The compiler command.
* `CXXFLAGS`: Compiler options/flags.
* `TARGET`: The executable to create.
* `SOURCES`: Lists `.cpp` files that need compiling and linking.
* `HEADERS`: Lists dependencies used to invalidate the target when headers change.
* `.PHONY`: Marks names that are actions rather than files.

The rule `$(TARGET): $(SOURCES) $(HEADERS)` means:
> To build `program`, make sure `main.cpp`, `myUtils.cpp`, and `myUtils.h` are available. If any dependency is newer than `program`, run the command.

> **Important:** Commands beneath a rule **must start with a tab**, not spaces.

### 13.2 Common `make` Commands
```bash
make          # Build the default target
make all      # Build explicitly
make run      # Build and run
make clean    # Delete the executable
```
*(A `make clean` followed by `make` forces a complete rebuild.)*

### 13.3 Separate Compilation Pattern for Larger Projects
For larger projects, compile each source file separately and link afterward so only modified files are recompiled:

```make
OBJECTS := main.o myUtils.o

program: $(OBJECTS)
	$(CXX) $(OBJECTS) -o $@

main.o: main.cpp myUtils.h
	$(CXX) $(CXXFLAGS) -c main.cpp

myUtils.o: myUtils.cpp myUtils.h
	$(CXX) $(CXXFLAGS) -c myUtils.cpp
```
*(Here `$@` means the name of the target.)*

---

## 14. Systematic Debugging Techniques

* **Reproduce the Error:** Ensure the error is reproducible to isolate it. Replaying the exact conditions helps in pinpointing the root cause.
* **Isolate the Issue:** Segment the code into smaller parts and test them independently. This helps in narrowing down the erroneous block.
* **Use Logging and Print Statements:** Insert print statements to monitor variable states and process flow, aiding in tracking problematic areas.
* **Review Recent Changes:** If a bug emerged after recent modifications, check these changes first. Often, the bug resides in new or updated code.

---

## 15. VS Code Debugging Resources

* **Official Guide:** [Debug `helloworld.cpp` on macOS (VS Code Docs)](https://code.visualstudio.com/docs/cpp/config-clang-mac#_debug-helloworldcpp)
* **Video Tutorial:** [YouTube Walkthrough](https://www.youtube.com/watch?v=G9gnSGKYIg4)

---

## 16. Software Development Phases

1. **Phase 1: Planning and Design**
   * **Analyze Requirements:** Understand the project's demands thoroughly. Determine which utility functions best fit your needs, ensuring each performs a unique role.
   * **Pseudocode and Flowchart:** Lay out pseudocode to conceptualize the logic of each feature, supported by flowcharts to portray processes visually. This foundational work smooths your transition into coding.

2. **Phase 2: Implementation**
   * **Build Interfaces and Functions:** Develop your command-line menus and utility functions. Ensure you apply the correct data types, and include input validation and error handling for reliability.
   * **Code Organization:** Write clean, readable code following industry-standard style conventions. This not only aids personal understanding but can also simplify collaboration and future revisions.

3. **Phase 3: Testing and Refinement**
   * **Extensive Testing:** Conduct rigorous testing under various conditions, prioritizing edge cases to guarantee the tool's robustness and predictability.
   * **Optimize and Refine:** Once you've resolved any issues, focus on optimizing the tool for performance, ensuring it operates with efficiency without sacrificing stability.

---

## 17. Cross-Platform Builds with CMake

**CMake** is a cross-platform build system generator—instead of compiling your C/C++ code directly, it reads a configuration file (`CMakeLists.txt`) and generates native build files for whatever platform or IDE you use (such as **Makefiles** on Linux, **Visual Studio solutions** on Windows, **Xcode projects** on macOS, or **Ninja** files).

### 17.1 Core Capabilities of CMake
* **Cross-Platform Build Generation:** Write your build rules once in `CMakeLists.txt` and build on Windows, macOS, and Linux without maintaining separate Visual Studio, Xcode, and Makefile setups.
* **Target & Executable Management:** Define what your project produces—executables (`add_executable`), static libraries (`.a` / `.lib`), or shared/dynamic libraries (`.so` / `.dll` / `.dylib`) via `add_library`.
* **External Library & Dependency Integration:**
  * *Header-only & local libraries:* Add include paths (`include_directories` or `target_include_directories`), such as `json/single_include`.
  * *Pre-installed system packages:* Locate and link installed libraries cleanly using `find_package()` (e.g., Boost, OpenCV, SDL2).
  * *Automatic downloading:* Fetch and build third-party Git repositories directly at configure time using `FetchContent`.
* **Compiler & C++ Standard Configuration:** Enforce language standards (e.g., C++17 or C++20), warning flags (`-Wall`, `/W4`), optimization levels (`Debug` vs. `Release`), and preprocessor macros across compilers (GCC, Clang, MSVC).
* **Automated Testing (CTest):** Register unit tests (with frameworks like GoogleTest or Catch2) and run your entire test suite from the terminal with `ctest`.
* **Packaging & Installation (CPack):** Define install rules (`install()`) to copy binaries and headers to system directories, or bundle your software into distributable installers (`.deb`, `.rpm`, `.msi`, `.zip`).

### 17.2 Standard `CMakeLists.txt` Example
Modern CMake scopes settings directly to specific targets:

```cmake
cmake_minimum_required(VERSION 3.20)
project(DemoProject LANGUAGES CXX)

# Enforce C++20 standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Define the executable target
add_executable(demo demo.cpp)

# Attach include directories specifically to the 'demo' target
target_include_directories(demo PRIVATE ${PROJECT_SOURCE_DIR}/../json/single_include)
```

### 17.3 Typical Workflow in the Terminal
1. **Configure & Generate:** `cmake -B build` (creates a `build/` directory and generates native build files).
2. **Compile:** `cmake --build build` (invokes the underlying compiler to produce your executable).
3. **Run:** `./build/demo`