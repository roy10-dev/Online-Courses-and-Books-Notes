# Intermediate C++ Programming Techniques — Course Notes

## Course Links
* **Course Link:** [Intermediate C++ Programming Techniques (Coursera)](https://www.coursera.org/learn/intermediate-c-programming-techniques/home/module/1)

---

## Table of Contents
1. [Array Declaration, Initialization, and Memory Layout](#1-array-declaration-initialization-and-memory-layout)
2. [C++ Operators, Delimiters, and Basic I/O Symbols](#2-c-operators-delimiters-and-basic-io-symbols)
3. [Comparing C-Style Arrays and `std::array` (Range-Based Loops & Exceptions)](#3-comparing-c-style-arrays-and-stdarray-range-based-loops--exceptions)
4. [2D Arrays, Memory Layout, Matrix Algorithms, and Jagged Arrays](#4-2d-arrays-memory-layout-matrix-algorithms-and-jagged-arrays)
5. [C-Style Strings vs. Modern `std::string`](#5-c-style-strings-vs-modern-stdstring)
6. [Advanced Stream Usage & Formatting Manipulators](#6-advanced-stream-usage--formatting-manipulators)
7. [File Streams, Binary vs. Text Operations, and Filesystem API](#7-file-streams-binary-vs-text-operations-and-filesystem-api)
8. [Stream State Management, Modern Formatting, and Regex Validation](#8-stream-state-management-modern-formatting-and-regex-validation)
9. [Function Syntax, Parameter Passing, and Return Types](#9-function-syntax-parameter-passing-and-return-types)
10. [Recursion and the Call Stack](#10-recursion-and-the-call-stack)
11. [Function Overloading, Default Parameters, and Recursion Trade-offs](#11-function-overloading-default-parameters-and-recursion-trade-offs)
12. [Namespace Creation, Code Organization, and C++20 Modules](#12-namespace-creation-code-organization-and-c20-modules)
13. [Library Discovery, Integration, and Build Systems](#13-library-discovery-integration-and-build-systems)

> **Note on Reorganization & Fixes:** In the original notes, Note #7 (`Stream State Management and Modern Formatting Features`) was duplicated verbatim as Note #9, and numbering jumped from 13 to 15. Duplicate content has been consolidated into Section 8 without losing any information, and all sections are sequentially numbered. Minor code mistakes and missing headers are flagged with inline suggestions.

---

## 1. Array Declaration, Initialization, and Memory Layout

### 1.1 Core Concept & Memory Layout
* **Array:** A collection of same-type elements stored in **contiguous memory locations** (zero-indexed).
* **Locality of Reference:** Contiguous storage ensures high performance and cache efficiency.
* **C-Style vs. `std::array`:** Both share the exact same memory layout and zero runtime overhead, but `std::array` acts as a safer wrapper with built-in size tracking and bounds checking.

### 1.2 C-Style Arrays vs. `std::array`

| Feature | C-Style Array | `std::array` (`<array>`) |
| :--- | :--- | :--- |
| **Declaration** | `int arr[5];` | `std::array<int, 5> arr;` |
| **Initialization** | `int arr[5] = {1, 2, 3, 4, 5};` | `std::array<int, 5> arr = {1, 2, 3, 4, 5};` |
| **Safe Access** | `arr[2]` (No bounds check) | `arr.at(2)` (Throws `std::out_of_range` if out of bounds) |
| **Size Check** | Tracked manually | `arr.size()` |

### 1.3 Common Operations & Sorting
* **Traversal:** Loop using indices or range-based `for` loops (`for (const auto& val : arr)`).
* **STL Sorting (`<algorithm>`):**
  * C-style: `std::sort(arr, arr + 5);`
  * `std::array`: `std::sort(arr.begin(), arr.end());`
* **Bubble Sort:** ([Visualization Tool](https://csvistool.com/BubbleSort)) Repeatedly swaps adjacent elements if `left > right`. Runs in $O(n)$ best case (already sorted) and $O(n^2)$ average/worst case. Use `std::sort` ($O(n \log n)$) for production code.

### 1.4 Quick Code Example
```cpp
#include <iostream>
#include <array>
#include <algorithm>

int main() {
    // 1. Declaration & Initialization
    std::array<int, 4> nums = {64, 34, 25, 12};

    // 2. Safe Element Access
    std::cout << "Third element: " << nums.at(2) << "\n"; // Outputs: 25

    // 3. Sorting with STL
    std::sort(nums.begin(), nums.end());

    // 4. Traversal using const reference to avoid unnecessary copies
    for (const auto& n : nums) {
        std::cout << n << " "; // Outputs: 12 25 34 64
    }
    return 0;
}
```

---

## 2. C++ Operators, Delimiters, and Basic I/O Symbols

In C++ (such as the code in your Coursera lab), these symbols are operators and delimiters used to organize code and handle input/output:

* **`::` (Scope Resolution Operator):** Tells the compiler which namespace or class a feature belongs to.
  * *Example:* `std::cout` and `std::array` mean "look inside the `std` (standard) namespace to find `cout` and `array`."
* **`<<` (Insertion / Output Operator):** Sends data to an output stream (like printing to the screen). Think of the arrows pointing toward `std::cout`.
  * *Example:* `std::cout << "Hello";` pushes `"Hello"` to the console output. *(Note: In pure math/bitwise operations, it also acts as a left bit-shift operator).*
* **`>>` (Extraction / Input Operator):** Pulls data from an input stream (like keyboard input) and stores it into a variable. Think of the arrows pointing into the variable.
  * *Example:* `std::cin >> age;` takes what the user types and puts it into `age`. *(Note: Also acts as a right bit-shift operator).*
* **`" "` (Double Quotes / String Literal):** Encloses a sequence of characters (text) so C++ treats it as plain text rather than variable names or commands. Putting a space inside `" "` simply prints a blank space between outputs.
  * *Example:* `std::cout << temp << " ";` prints the temperature value followed by a single space. *(Single quotes `' '` are used for single characters like `'A'`).*

### Quick Example in Action
```cpp
#include <iostream>

int main() {
    int temp = 75;
    
    // Uses :: (scope), << (output), and " " (text/space strings)
    std::cout << "Current temp: " << temp << " " << "degrees" << std::endl;
    
    return 0;
}
```

---

## 3. Comparing C-Style Arrays and `std::array` (Range-Based Loops & Exceptions)

### 3.1 Range-Based `for` Loop Example
```cpp
#include <iostream>
#include <array>

int main() {
    int c_temps[10] = {72, 75, 68, 80, 77, 73, 69, 82, 78, 76};
    std::array<int, 10> std_temps = {72, 75, 68, 80, 77, 73, 69, 82, 78, 76};

    // Modify 3rd reading (index 2) to 85 degrees
    c_temps[2] = 85;
    std_temps[2] = 85;

    // Modify 8th reading (index 7) to 90 degrees
    c_temps[7] = 90;
    std_temps[7] = 90;

    std::cout << "C-style temperatures: ";
    for (int i = 0; i < 10; i++) {
        std::cout << c_temps[i] << " ";
    }
    std::cout << std::endl;

    std::cout << "std::array temperatures: ";
    for (const auto& temp : std_temps) {
        std::cout << temp << " ";
    }
    std::cout << std::endl;

    // std::array safety advantages:
    // 1. Bounds checking with .at() prevents buffer overflows
    // 2. Exception handling allows graceful error recovery
    // 3. STL compatibility enables use with standard algorithms
    return 0;
}
```

### 3.2 Bounds Checking & `try-catch` Example
```cpp
#include <iostream>
#include <array>
#include <stdexcept> // Required for std::out_of_range

int main() {
    int c_temps[10] = {72, 75, 68, 80, 77, 73, 69, 82, 78, 76};
    std::array<int, 10> std_temps = {72, 75, 68, 80, 77, 73, 69, 82, 78, 76};

    std::cout << "5th reading - C-style: " << c_temps[4] << std::endl;
    std::cout << "5th reading - std::array: " << std_temps[4] << std::endl;
    std::cout << "7th reading - C-style: " << c_temps[6] << std::endl;
    std::cout << "7th reading - std::array: " << std_temps[6] << std::endl;
    std::cout << "10th reading - C-style: " << c_temps[9] << std::endl;
    std::cout << "10th reading - std::array: " << std_temps[9] << std::endl;

    std::cout << "Out-of-bounds test:" << std::endl;
    // WARNING: c_temps[10] causes Undefined Behavior (UB) — reads garbage memory or crashes!
    std::cout << "C-style[10]: " << c_temps[10] << " (unsafe!)" << std::endl;

    try {
        // .at() safely checks bounds and throws std::out_of_range
        std::cout << "std::array.at(10): " << std_temps.at(10) << std::endl;
    }
    catch (const std::out_of_range& e) {
        std::cout << "Exception caught: " << e.what() << std::endl;
    }

    return 0;
}
```

---

## 4. 2D Arrays, Memory Layout, Matrix Algorithms, and Jagged Arrays

### 4.1 Declaration & Initialization
2D arrays store tabular data in a grid accessed via `[row][column]` indices.

```cpp
int matrix[3][3] = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

### 4.2 Memory Layout (Row-Major Order)
C++ stores 2D arrays in **row-major order**, meaning entire rows sit in consecutive memory addresses. Traversing row-by-row aligns with how CPUs fetch memory blocks, minimizing cache misses and boosting speed.

```cpp
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        std::cout << matrix[i][j] << " ";
    }
    std::cout << std::endl;
}
```

### 4.3 Core Matrix Algorithms

* **Matrix Addition** (Element-wise sum of two matrices):
  ```cpp
  int matrixB[3][3] = {
      {9, 8, 7},
      {6, 5, 4},
      {3, 2, 1}
  };
  int result[3][3];

  for (int i = 0; i < 3; i++) {
      for (int j = 0; j < 3; j++) {
          result[i][j] = matrix[i][j] + matrixB[i][j];
      }
  }
  ```

* **Matrix Multiplication** (Rows of first matrix × columns of second matrix):
  ```cpp
  int product[3][3] = {0}; // Zero-initialize before accumulating sums

  for (int i = 0; i < 3; i++) {
      for (int j = 0; j < 3; j++) {
          for (int k = 0; k < 3; k++) {
              product[i][j] += matrix[i][k] * matrixB[k][j];
          }
      }
  }
  ```

* **Matrix Transposition** (Flipping over the main diagonal by swapping row and column indices):
  ```cpp
  int transpose[3][3];

  for (int i = 0; i < 3; i++) {
      for (int j = 0; j < 3; j++) {
          transpose[i][j] = matrix[j][i];
      }
  }
  ```

### 4.4 Special Array Types & Layout Notes
* **Jagged Arrays:** Arrays where each row can have a different number of columns (forming a staircase-like structure rather than a fixed rectangle), useful for uneven datasets like categorized inventory counts.
* **C-style Arrays vs. `std::array`:** Both share identical contiguous memory layouts and element addresses, though `std::array` provides safer modern features such as bounds checking.

### 4.5 Implementing Jagged Arrays in C++
A **jagged array** avoids wasted memory on uneven datasets. There are two main ways to implement one:

#### Option A: Modern C++ Approach — `std::vector` of Vectors (Recommended)
Handles dynamic row sizes and memory cleanup automatically:
```cpp
#include <iostream>
#include <vector>

int main() {
    // Each row represents a store department with a different number of items
    std::vector<std::vector<int>> inventory = {
        {25, 15, 8, 12, 30}, // Electronics (5 items)
        {45, 22, 10},        // Clothing (3 items)
        {35, 28}             // Books (2 items)
    };

    // Traverse and print each row according to its specific size
    for (size_t i = 0; i < inventory.size(); i++) {
        for (size_t j = 0; j < inventory[i].size(); j++) {
            std::cout << inventory[i][j] << " ";
        }
        std::cout << std::endl;
    }

    return 0;
}
```

#### Option B: Traditional C-Style Approach — Array of Pointers
Creates an array of pointers where each pointer allocates a separate dynamic array on the heap using `new`:
```cpp
#include <iostream>

int main() {
    int* inventory[3]; // Array of 3 integer pointers (rows)

    // Allocate different column sizes for each row
    inventory[0] = new int[5]{25, 15, 8, 12, 30}; // Electronics
    inventory[1] = new int[3]{45, 22, 10};        // Clothing
    inventory[2] = new int[2]{35, 28};            // Books

    // Access elements just like a standard 2D array
    std::cout << "Clothing item 2: " << inventory[1][1] << std::endl; // Outputs 22

    // Manual cleanup is required to prevent memory leaks
    for (int i = 0; i < 3; i++) {
        delete[] inventory[i];
    }

    return 0;
}
```

---

## 5. C-Style Strings vs. Modern `std::string`

### 5.1 C-Style Strings (Limitations)
Null-terminated (`'\0'`) character arrays inherited from C.
* **Buffer Overflows:** Manual memory management risks exceeding allocated bounds.
* **Complex Memory & Inefficiency:** Functions like `strcpy` and `strcat` do not resize buffers automatically, leading to leaks or cumbersome manual handling.

```cpp
char buffer[5];
strcpy(buffer, "Hello, World!"); // Potential buffer overflow (requires <cstring>)
```

### 5.2 Modern Strings (`std::string`)
Standard Library class that replaces C-style strings for safer, dynamic text handling.
* **Automatic Memory Management:** Dynamically resizes to prevent buffer overflows.
* **Rich Methods & Type Safety:** Built-in utilities like `find()`, `substr()`, `replace()`, and `length()`.

```cpp
std::string greeting = "Hello";
greeting += ", World!"; // Automatically resizes and appends

std::string statement = "The quick brown fox";
size_t position = statement.find("brown"); // Locates substring
if (position != std::string::npos) {       // Best practice: verify substring was found
    statement.replace(position, 5, "white"); // Modifies substring
}
```

### 5.3 Unicode and Encoding
* **UTF-8 Support:** `std::string` seamlessly stores UTF-8 encoded text, the global standard for Unicode.
* **Caveat:** Byte-level operations can be tricky because UTF-8 characters vary in byte size.

```cpp
std::string unicodeText = u8"你好，世界"; // "Hello, World" in Chinese
```
> **C++20 Note:** In C++20 and later, the `u8""` literal has type `const char8_t[]` instead of `const char[]`, so initializing a `std::string` directly with `u8""` will cause a compiler error in C++20 mode. Use `std::u8string` or `reinterpret_cast<const char*>` if targeting C++20+.

### 5.4 Best Practices & Use Cases
* **Prioritize Safety:** Use `std::string` and operators like `+=` instead of `strcpy`/`strcat`.
* **Optimize Read-Only Access:** Use `std::string_view` (`<string_view>`, C++17+) for lightweight, non-owning views of strings.
  ```cpp
  std::string_view view = "Hello";
  ```
* **Common Applications:** Text analysis (parsing, extraction), localization (multi-language UIs), and data serialization (JSON, XML).

---

## 6. Advanced Stream Usage & Formatting Manipulators

### 6.1 Streams Overview
* **`std::cin` & `std::cout`** (`<iostream>`): Standard input (keyboard) and output (console) streams used to manage data flow cleanly.

### 6.2 Mastering Input (`std::cin`)
* **Clearing Stream States:** When unexpected input triggers a fail state, reset the error flag and flush the buffer *(requires `<limits>` header)*.
  ```cpp
  std::cin.clear(); // Clears the error flag on cin
  std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // Discards the input buffer
  ```
* **Validating User Input:** Wrap input extraction in a `while` loop to reject invalid entries until valid data is received.
  ```cpp
  int number;
  while (!(std::cin >> number)) {
      std::cin.clear(); // Reset the state
      std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // Clear invalid input
      std::cout << "Invalid input, please enter a number: ";
  }
  ```

### 6.3 Enhancing Output (`std::cout` & `<iomanip>`)
* **Decimal Precision (`std::setprecision`):** Controls displayed decimal places (essential for financial data).
  ```cpp
  #include <iomanip>
  std::cout << std::fixed << std::setprecision(2) << 123.456; // Outputs: 123.46
  ```
* **Width & Padding (`std::setw`, `std::setfill`):** Sets field width and fills unused space for consistent alignment.
  ```cpp
  std::cout << std::setw(10) << std::setfill('*') << "Hello"; // Outputs: *****Hello
  ```
* **Combining Manipulators (Alignment):** Use `std::left` and `std::setw` to format structured columns.
  ```cpp
  std::cout << std::left << std::setw(15) << "Name"
            << std::setw(10) << "Score" << std::endl;
  std::cout << std::left << std::setw(15) << "Alice" // Fixed from 20 to 15 to align with header!
            << std::setw(10) << 88 << std::endl;
  ```
  > **Fix Suggestion:** The original example used `std::setw(15)` for `"Name"` and `std::setw(20)` for `"Alice"`, which misaligns the `"Score"` column. Matching both to `15` keeps the columns aligned.

### 6.4 Practical Application: Data Tables & UI
* **Tabular Data:** Combining alignment and width produces clean, readable console reports.
  ```cpp
  std::cout << std::left << std::setw(12) << "Product"
            << std::setw(8) << "Price"
            << std::setw(16) << "Quantity Available" << std::endl;
  std::cout << std::left << std::setw(12) << "Apples"
            << "$" << std::setw(7) << "1.20"
            << std::setw(16) << "150" << std::endl;
  ```
* **Best Practices:** Convey data clearly, validate all user inputs to prevent crashes, and apply consistent formatting for intuitive console UIs.

---

## 7. File Streams, Binary vs. Text Operations, and Filesystem API

### 7.1 File Streams (`<fstream>`)
Enables persistent data storage across program runs via three classes in [Intermediate C++ Programming Techniques](https://www.coursera.org/learn/intermediate-c-programming-techniques/home/welcome):
* **`std::ifstream`**: Reads from files.
* **`std::ofstream`**: Writes to files.
* **`std::fstream`**: Reads and writes files.

**Reading a File (Check `is_open()` & read line-by-line):**
```cpp
#include <fstream>
#include <iostream>
#include <string>

int main() {
    std::ifstream inputFile("example.txt");
    if (!inputFile.is_open()) {
        std::cerr << "Error opening file." << std::endl;
        return 1;
    }
    std::string line;
    while (std::getline(inputFile, line)) {
        std::cout << line << std::endl;
    }
    inputFile.close();
    return 0;
}
```

**Appending to a File (`std::ios::app` prevents overwriting):**
```cpp
#include <fstream>
#include <iostream>

int main() {
    std::ofstream outputFile("output.txt", std::ios::app);
    if (!outputFile) {
        std::cerr << "Error opening file for writing." << std::endl;
        return 1;
    }
    outputFile << "Appending new line to file.\n";
    outputFile.close();
    return 0;
}
```

### 7.2 Binary vs. Text File Operations
* **Text Files:** Store character sequences (e.g., logs, configs); read with `std::getline` and convert types manually.
* **Binary Files:** Store raw bytes with `std::ios::binary` for smaller sizes, faster I/O, and non-textual or structured data.

```cpp
#include <fstream>

int main() {
    std::ofstream outputFile("data.bin", std::ios::binary);
    int number = 42;
    outputFile.write(reinterpret_cast<const char*>(&number), sizeof(number));
    outputFile.close();
    return 0;
}
```

### 7.3 C++17 Filesystem API (`<filesystem>`)
Standardized in C++17 for cross-platform paths, directories, and file operations.

**Path Creation and Checking:**
```cpp
#include <filesystem>
#include <iostream>

int main() {
    std::filesystem::path pathToDir{"./exampleDir"};
    bool created = std::filesystem::create_directory(pathToDir);
    if (created) {
        std::cout << "Directory created successfully." << std::endl;
    } else {
        std::cout << "Directory already exists or could not be created." << std::endl;
    }
    return 0;
}
```

**Renaming and Moving Files:**
```cpp
std::filesystem::rename("oldname.txt", "newname.txt");
```

### 7.4 Data Integrity & Error Handling
* **Existence Checks:** Use `std::filesystem::exists()` before operating on files.
* **Stream & Exception Safety:** Check stream states and configure `exceptions()` to catch I/O failures reliably.

---

## 8. Stream State Management, Modern Formatting, and Regex Validation

### 8.1 Stream State Flags & Error Recovery
Flags track stream health in [Intermediate C++ Programming Techniques](https://www.coursera.org/learn/intermediate-c-programming-techniques/home/welcome):
* **`std::ios::goodbit`**: Healthy stream with no errors.
* **`std::ios::eofbit`**: Reached end-of-file during input.
* **`std::ios::failbit`**: Logical error (e.g., reading letters into an `int`).
* **`std::ios::badbit`**: Severe error (e.g., hardware failure or corrupted data).

**Recovering from Invalid Input:**
```cpp
#include <iostream>
#include <limits>

int main() {
    int number;
    std::cout << "Enter a number: ";
    std::cin >> number;

    // Validate the input
    if (std::cin.fail()) {
        std::cerr << "Input error! Please enter a valid number." << std::endl;
        std::cin.clear(); // Clear the error flag
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // Discard the invalid input
    }
    return 0;
}
```

### 8.2 Modern Formatting (`std::format` & `std::print`)
C++20 and later introduce safer, type-checked formatting over legacy stream manipulators.

* **`std::format` (`<format>`, C++20):** Returns a formatted `std::string` with type safety.
  ```cpp
  #include <format>
  #include <iostream>

  int main() {
      double value = 123.456789;
      std::string message = std::format("Formatted value: {:.2f}", value);
      std::cout << message << std::endl;
      return 0;
  }
  ```

* **`std::print` (`<print>`, C++23):** Writes formatted output directly with less boilerplate.
  ```cpp
  #include <format>
  #include <print>

  int main() {
      int id = 101;
      std::print("Processing ID: {}\n", id);
      return 0;
  }
  ```

### 8.3 Regular Expressions for Validation (`<regex>`)
* **Core Metacharacters:** `.` (any char), `*` (0+), `+` (1+), `[]` (char class), `()` (group), `\` (escape), `^` (start), `$` (end).
* **Raw String Literals (`R"(...)"`):** Avoids excessive backslash escaping.
  ```cpp
  // Without raw strings (harder to read and maintain)
  std::regex pattern1("\\d{2}\\/\\d{2}\\/\\d{4}");

  // With raw strings (cleaner and more intuitive)
  std::regex pattern2(R"(\d{2}/\d{2}/\d{4})");
  ```

* **Email Validation:**
  ```cpp
  #include <iostream>
  #include <regex>
  #include <string>

  int main() {
      std::string email = "user@example.com";
      std::regex email_pattern(R"([a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})");

      if (std::regex_match(email, email_pattern)) {
          std::cout << "Valid email address" << std::endl;
      } else {
          std::cout << "Invalid email format" << std::endl;
      }
      return 0;
  }
  ```

* **Simple JSON Object Validation:**
  ```cpp
  #include <iostream>
  #include <regex>

  bool isValidSimpleJSON(const std::string& json) {
      // Pattern for simple JSON object: {"key": "value", "key2": "value2"}
      std::regex json_pattern(R"(\s*\{\s*("[\w\s]+"\s*:\s*"[^"]*"\s*,?\s*)*\}\s*)");
      return std::regex_match(json, json_pattern);
  }

  int main() {
      std::string test_json = R"({"name": "John", "age": "25"})";

      if (isValidSimpleJSON(test_json)) {
          std::cout << "Valid JSON structure" << std::endl;
      } else {
          std::cout << "Invalid JSON format" << std::endl;
      }
      return 0;
  }
  ```

* **Catching Malformed Regex Patterns (`std::regex_error`):**
  ```cpp
  #include <iostream> // Added missing header for std::cerr
  #include <regex>
  #include <stdexcept>

  bool safeRegexValidation(const std::string& input, const std::string& pattern) {
      try {
          std::regex regex_pattern(pattern);
          return std::regex_match(input, regex_pattern);
      } catch (const std::regex_error& e) {
          std::cerr << "Regex error: " << e.what() << std::endl;
          return false;
      }
  }
  ```

### 8.4 Best Practices
* **Validate input early** before parsing or type conversion.
* **Use exceptions** (`std::regex_error` and stream exceptions) for structured error recovery.
* **Standardize output formatting** with modern formatting utilities for clear, consistent results.

---

## 9. Function Syntax, Parameter Passing, and Return Types

### 9.1 Function Syntax & Blueprint
Functions break complex software into modular, reusable units. A basic declaration and definition requires a **return type**, an identifier (**function name**), and a **parameter list**.

```cpp
// Function Signature & Definition
void greetUser() {
    std::cout << "Welcome to Software Architecture!" << std::endl;
}
```
* **`void`:** Indicates the function does not return a value.
* **`greetUser`:** The function's identifier.
* **`()`:** Empty parameter list means no inputs are needed.

### 9.2 Parameter Passing Strategies
Choosing how to pass data balances safety (preventing accidental edits) against performance (avoiding unnecessary memory copying).

| Strategy | Syntax | Behavior | Pros / Cons |
| :--- | :--- | :--- | :--- |
| **Pass-by-Value** | `void fn(int num)` | Copies argument into parameter | **Pro:** No unintended side effects.<br>**Con:** Slow for large objects (copy overhead). |
| **Pass-by-Reference** | `void fn(int &num)` | References original variable directly | **Pro:** Fast (no copy).<br>**Con:** Risk of accidentally mutating caller's data. |
| **Pass-by-Const Reference** | `void fn(const int &num)` | Read-only reference to original variable | **Pro:** Fast and safe (ideal for large read-only inputs). |

```cpp
void increaseByValue(int num) {
    num += 10; // Modifies the local copy only
}

void increaseByReference(int &num) {
    num += 10; // Directly modifies the original variable
}

void showValue(const int &num) {
    std::cout << "Value is: " << num << std::endl;
    // num += 10; // Compiler error: modification not allowed
}
```

### 9.3 Return Types
The return type defines what data type a function sends back to the caller using the `return` keyword.

* **Void Return** (performs an action without computing/returning a value):
  ```cpp
  void printMessage() {
      std::cout << "Hello, World!" << std::endl;
  }
  ```

* **Single Value Return:**
  ```cpp
  double calculateArea(double length, double width) {
      return length * width; // Returns a double
  }
  ```

* **Returning Multiple Values (`struct`):**
  ```cpp
  struct Result {
      int sum;
      int difference;
  };

  Result calculate(int a, int b) {
      return {a + b, a - b}; // Returns a struct containing both results
  }
  ```

### 9.4 Design Principles & Implementation Considerations
* **Single Responsibility Principle:** Each function should do one specific task well.
* **DRY (Don't Repeat Yourself):** Encapsulate repetitive logic into reusable functions.
* **Descriptive Naming:** Use clear names that communicate intent.
* **Stack Frame Behavior:** Every function call allocates a temporary **stack frame** for its parameters and local variables, which is popped off memory when the function finishes. Optimizing parameter passing reduces stack overhead in performance-critical applications.

---

## 10. Recursion and the Call Stack

**Recursion** is a programming technique where a function calls itself directly or indirectly to solve a problem by breaking it down into smaller, similar subproblems. Every valid recursive function needs two parts:

* **Base Case:** The stopping condition that answers the smallest subproblem directly without making another recursive call. Without it, recursion loops infinitely until memory runs out.
* **Recursive Step:** The rule that reduces the current problem toward the base case and combines the subproblem's result into the final answer.

### 10.1 C++ Example: Factorial (`n!`)
Computing $n! = n \times (n - 1) \times \dots \times 1$ is a classic example because $n! = n \times (n - 1)!$, with $0! = 1$ and $1! = 1$ as stopping points.

```cpp
#include <iostream>

int factorial(int n) {
    // Base case: stops further recursive calls
    if (n <= 1) {
        return 1;
    }
    // Recursive step: shrinks problem size toward the base case
    return n * factorial(n - 1);
}

int main() {
    int result = factorial(4);
    std::cout << "4! = " << result << '\n'; // Outputs: 4! = 24
    return 0;
}
```

### 10.2 How Recursion Works Internally & With the Call Stack
In C++, each function invocation creates a **stack frame** (or activation record) on the **call stack** (Last-In, First-Out / LIFO). A stack frame holds:
* **Parameters & local variables** (such as `n` for that specific call).
* **Return address** (the instruction in the caller to resume after returning).
* **Saved register / frame state** needed to restore the caller's environment.

![](https://encrypted-tbn3.gstatic.com/licensed-image?q=tbn:ANd9GcTA85Nuo1XRRzns6z7p8cMD72y8sTjk0rRctpNldaGuxZ_FPBLVAwsDqBH6EsPV9S0aNH7oyHDTRzOOFZ0)

#### Phase 1: Unwinding Down (Pushing Stack Frames)
Calling `factorial(4)` does not finish immediately because `4 * factorial(3)` is paused waiting on `factorial(3)`. Each call pushes a new frame on top of the stack:
1. `main()` calls `factorial(4)` $\rightarrow$ waits for `4 * factorial(3)`.
2. `factorial(4)` calls `factorial(3)` $\rightarrow$ waits for `3 * factorial(2)`.
3. `factorial(3)` calls `factorial(2)` $\rightarrow$ waits for `2 * factorial(1)`.
4. `factorial(2)` calls `factorial(1)` $\rightarrow$ hits `n <= 1` (base case) and returns `1`.

#### Phase 2: Winding Back Up (Popping Stack Frames)
Once the base case returns, paused frames resume from top to bottom, popping off the stack as each finishes:
1. `factorial(1)` returns `1` to `factorial(2)`.
2. `factorial(2)` computes `2 * 1 = 2` and returns `2` to `factorial(3)`.
3. `factorial(3)` computes `3 * 2 = 6` and returns `6` to `factorial(4)`.
4. `factorial(4)` computes `4 * 6 = 24` and returns `24` to `main()`.

### 10.3 Recursion Trees & Performance Trade-offs
When a recursive function makes **more than one** recursive call per invocation, its execution forms a **recursion tree** rather than a single linear chain.

![](https://encrypted-tbn3.gstatic.com/licensed-image?q=tbn:ANd9GcT8X0cslUVzzRPOudIyK90MN_3fJEYWl823OBrGidMV0WHnqvy5ge1riMC14slKZcBMmQ58tVdLRxZlJRI)

In naive Fibonacci (`fib(n) = fib(n - 1) + fib(n - 2)`), subproblems like `F(2)` and `F(1)` are recomputed repeatedly, resulting in exponential time complexity $O(2^n)$. In contrast, factorial makes one call per step ($O(n)$ time and $O(n)$ stack space).

* **Stack Overflow:** Too many nested frames (for example, deep recursion or a missing base case) exhausts the call stack's fixed memory limit and crashes the program.
* **Iteration vs. Recursion:** Loops avoid per-call stack frame overhead and can be faster or use $O(1)$ space, whereas recursion is often cleaner for trees, graphs, and divide-and-conquer algorithms.

---

## 11. Function Overloading, Default Parameters, and Recursion Trade-offs

### 11.1 Function Overloading
* **Concept:** Defining multiple functions with the **same name** in the same scope, provided their **parameter lists differ** (by parameter type, number of parameters, or sequence of types).
* **Why use it:** Performs similar operations across different inputs without inventing redundant function names (e.g., `areaCircle`, `areaRect`).

```cpp
#include <iostream>

// Area of a circle (1 parameter)
double area(double radius) {
    return 3.14159 * radius * radius;
}

// Area of a rectangle (2 parameters)
double area(double length, double width) {
    return length * width;
}

// Area of a triangle (3 parameters)
double area(double base, double height, bool isTriangle) {
    return 0.5 * base * height;
}

int main() {
    std::cout << "Circle: " << area(5.0) << std::endl;
    std::cout << "Rectangle: " << area(4.0, 6.0) << std::endl;
    std::cout << "Triangle: " << area(4.0, 6.0, true) << std::endl;
    return 0;
}
```

### 11.2 Default and Optional Parameters
* **Concept:** Assigning fallback values to parameters directly in the function signature so callers can omit trailing arguments.
* **Why use it:** Simplifies function calls, reduces boilerplate, and promotes code reuse.

```cpp
#include <iostream>
#include <string>

void printUserInfo(const std::string& name, int age = 18, const std::string& city = "Unknown") {
    std::cout << name << ", " << age << " years old, from " << city << std::endl;
}

int main() {
    printUserInfo("Alice");                   // Uses defaults: age = 18, city = "Unknown"
    printUserInfo("Bob", 25);                 // Uses default: city = "Unknown"
    printUserInfo("Charlie", 30, "New York"); // Overrides all defaults
    return 0;
}
```

### 11.3 Recursion Summary & Trade-offs
* **Concept:** A function calling itself to break a problem down into smaller, identical subproblems.
* **Core Components:**
  1. **Base Case:** The stopping condition that prevents infinite recursion.
  2. **Recursive Step:** The self-call with a smaller/simpler argument moving toward the base case.

```cpp
#include <iostream>

int factorial(int n) {
    if (n <= 1) return 1;        // Base case
    return n * factorial(n - 1); // Recursive step
}

int main() {
    std::cout << "Factorial of 5 is: " << factorial(5) << std::endl;
    return 0;
}
```

* **Trade-offs (Recursive vs. Iterative):**
  * **Recursion:** Cleaner and more concise for naturally hierarchical/divide-and-conquer problems (e.g., tree traversal with DFS, quicksort, mergesort).
  * **Iteration:** Usually faster with lower memory overhead; avoids **stack overflow** risks on large inputs.

### 11.4 Key Best Practices
* **Prioritize clarity:** Only overload functions or add default parameters when it makes the API more intuitive, not ambiguous.
* **Control recursion depth:** Guard against deep recursion to prevent stack overflow.
* **Test edge cases:** Verify base cases, omitted default arguments, and overloaded type matches thoroughly.

---

## 12. Namespace Creation, Code Organization, and C++20 Modules

### 12.1 Why Code Organization Matters
* As projects scale, unorganized code becomes hard to maintain and error-prone.
* **Namespaces** prevent name collisions across different parts of a program and group related classes, functions, and variables logically.
* **C++20 Modules** address limitations of traditional header files—such as slow compilation and awkward dependency management—by providing unified, importable code units.

### 12.2 Creating and Using Namespaces
* **Purpose:** Prevent naming conflicts and clarify logical boundaries.
* **Nested Namespaces:** Group sub-functionalities hierarchically (e.g., `Graphics::Detail`).

```cpp
#include <iostream>

// Declaring a namespace with a nested namespace
namespace Graphics {
    void render() {
        std::cout << "Rendering the graphic." << std::endl;
    }

    namespace Detail {
        void renderDetail() {
            std::cout << "Rendering in detail." << std::endl;
        }
    }
}

int main() {
    // Accessing functions via scope resolution
    Graphics::render();
    Graphics::Detail::renderDetail();
    return 0;
}
```

#### Key Practices for Namespaces
* **Avoid overusing `using namespace ...;`:** Bringing an entire namespace into scope can cause name collisions, especially in large scopes. Use it carefully.
* **Use strategic nesting:** Nest namespaces when it clarifies hierarchy and aligns related responsibilities in larger systems.

### 12.3 C++20 Modules: Beyond Traditional Headers
Modules bundle declarations and definitions into an importable unit instead of relying on repeated textual header inclusion.

#### Core Steps
1. **Declare the module** at the top of the module unit with `export module <Name>;`.
2. **Export public components** using the `export` keyword so external code can access them.
3. **Import the module** in consumers with `import <Name>;`.

```cpp
// 1. Module declaration and exported function (e.g., VectorMath.ixx / VectorMath.cppm)
export module VectorMath;

export int add(int a, int b) {
    return a + b;
}
```

```cpp
// 2. Importing and using the module (e.g., main.cpp)
#include <iostream> // Tip: In C++20 modules, place #include headers before `import` statements (or in a global module fragment)
import VectorMath;

int main() {
    std::cout << "Sum: " << add(2, 3) << std::endl;
    return 0;
}
```

#### Advantages & Transitioning
* **Faster compilation:** Cuts redundant header parsing across translation units.
* **Improved encapsulation:** Gives explicit control over what is exported vs. kept internal.
* **Better dependency management:** Streamlines how dependencies are structured and imported.
* **Incremental adoption:** Start with small, commonly used components first, and verify compatibility with third-party or legacy code.

### 12.4 Bridging Namespaces and Modules in Large Projects
Combining namespaces and modules gives both **hierarchical/name-collision structure** and **clean build/encapsulation boundaries**.
1. **Define clear boundaries:** Separate distinct project areas using namespaces and modules.
2. **Maintain documentation:** Document namespaces and modules clearly for team collaboration.
3. **Use consistent naming:** Pick concise, descriptive names to reduce ambiguity.
4. **Adopt incrementally:** Roll out gradually and test effectiveness before scaling across the whole codebase.

---

## 13. Library Discovery, Integration, and Build Systems

Structured notes from [Library Discovery, Integration, and Build Systems](https://www.coursera.org/learn/intermediate-c-programming-techniques/supplement/zse8k/library-discovery-integration-and-build-systems) in [Intermediate C++ Programming Techniques](https://www.coursera.org/learn/intermediate-c-programming-techniques/home/welcome) (Module 4).

### 13.1 Why Use External Libraries?
* **Accelerate Development:** Reuse pre-built, tested solutions rather than writing complex logic (e.g., JSON parsing, encryption, graphics) from scratch.
* **Expand Functionality:** Bring advanced, specialized capabilities into your C++ projects.
* **Gain Community Insight:** Benefit from ongoing maintenance, security updates, and community support.

### 13.2 Discovering & Evaluating Libraries
Before integrating a library (such as **nlohmann/json** via GitHub or **cppreference**), assess it on three criteria:
1. **Documentation:** Clear guides, API references, and practical examples signal a well-maintained project.
2. **Community & Updates:** Active contributors and frequent updates ensure long-term stability and security fixes.
3. **Compatibility:** Confirm it works smoothly with your compiler, C++ standard, and existing dependencies without conflicts.

### 13.3 Configuring Headers & Environment
* **Path Configuration:** Point your compiler/build system to the library's include directory so you can include its headers cleanly (`#include <nlohmann/json.hpp>`).
* **Header Management:**
  * Use **include guards** (`#ifndef` / `#define` / `#endif`) or `#pragma once` to prevent duplicate inclusion errors and speed up compilation.
  * Organize headers hierarchically by feature/module for maintainability.

```cpp
// Include guard pattern to prevent multiple inclusions
#ifndef MYLIB_H
#define MYLIB_H

// Header declarations here

#endif // MYLIB_H
```

### 13.4 Build Systems & Dependency Management
Tools like **CMake** (alongside package managers like **vcpkg** and **Conan**) automate cross-platform compilation and library linking.

#### Linking Strategies
* **Static Linking:** Library code is bundled directly into the final executable—ideal for standalone distribution with no external runtime dependencies.
* **Dynamic Linking:** Library stays separate as a shared file (`.dll`, `.so`, `.dylib`)—keeps executables smaller and allows updating the library independently.

#### CMake Integration Example (`CMakeLists.txt`)
```cmake
cmake_minimum_required(VERSION 3.10)
project(MyProject)

# Locate the installed nlohmann_json package
find_package(nlohmann_json 3.2.0 REQUIRED)

# Define executable and link the library target
add_executable(MyApp main.cpp)
target_link_libraries(MyApp PRIVATE nlohmann_json::nlohmann_json)
```

### 13.5 Practical Implementation Example
Once linked in CMake, include the header and parse JSON strings directly:

```cpp
#include <iostream>
#include <string>
#include <nlohmann/json.hpp>

using json = nlohmann::json;

void parseJSONData(const std::string& jsonData) {
    auto jsonObj = json::parse(jsonData);
    std::cout << "Parsed name: " << jsonObj["name"] << std::endl;
}

int main() {
    std::string raw = R"({"name": "C++ Project", "version": 1.0})";
    parseJSONData(raw);
    return 0;
}
```

### 13.6 Troubleshooting Common Integration Issues
* **Compile Errors (`No such file or directory`):** Usually caused by missing or misconfigured include paths—double-check `target_include_directories()` or package paths.
* **Version Conflicts:** Mismatched versions across dependent libraries can cause linker or runtime failures—check compatibility notes and version constraints in `find_package()`.