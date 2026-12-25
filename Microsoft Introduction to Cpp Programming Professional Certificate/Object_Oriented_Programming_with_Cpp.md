# Object Oriented Programming with C++

Course notes from:

- [Object Oriented Programming in C++ on Coursera](https://www.coursera.org/learn/c-plus-plus-object-oriented-programming/home/welcome)
- [Beginning C++ Programming on Udemy](https://www.udemy.com/course/beginning-c-plus-plus-programming/)

Each note below keeps the original material. **Clarification** and **Fix suggestion** callouts mark a correction or a safer way to write the example. A second, identical copy of the constructors note was in the original file and is not repeated.

## Contents

1. [The Stack and the Heap](#note-1-the-stack-and-the-heap)
2. [Classes, Objects, and Programming Paradigms](#note-2-classes-objects-and-programming-paradigms)
3. [Constructors, Destructors, and RAII](#note-3-constructors-destructors-and-raii)
4. [Access Specifiers, Getters, Setters, and Friends](#note-4-access-specifiers-getters-setters-and-friends)
5. [References, Pointers, and Memory Addressing](#note-5-references-pointers-and-memory-addressing)
6. [Dynamic Allocation and Memory Errors](#note-6-dynamic-allocation-and-memory-errors)
7. [Smart Pointers, RAII, and Custom Deleters](#note-7-smart-pointers-raii-and-custom-deleters)
8. [const and Pointers](#note-8-const-and-pointers)
9. [Address-of, Pointers, and References](#note-9-address-of-pointers-and-references)
10. [Smart Pointer Examples](#note-10-smart-pointer-examples)
11. [Inheritance, Access Control, and Constructor Chains](#note-11-inheritance-access-control-and-constructor-chains)
12. [const Member Functions](#note-12-const-member-functions)
13. [Virtual Functions, Dynamic Binding, VTables, and RTTI](#note-13-virtual-functions-dynamic-binding-vtables-and-rtti)
14. [Pure Virtual Functions, Interfaces, and Multiple Inheritance](#note-14-pure-virtual-functions-interfaces-and-multiple-inheritance)
15. [Exception Handling and Custom Exceptions](#note-15-exception-handling-and-custom-exceptions)
16. [Debugging, Testing, and Testable Design](#note-16-debugging-testing-and-testable-design)

## Note 1. The Stack and the Heap

*Original label: 1. The stack and the heap memory.*

The **stack** and the **heap** are the two primary regions of RAM where a program stores data at runtime. The core difference comes down to **how memory is managed and how long it lives**: the stack handles fast, short-lived, automatic memory tied to function calls, while the heap handles flexible, longer-lived, dynamic memory.

![](https://encrypted-tbn1.gstatic.com/licensed-image?q=tbn:ANd9GcSkH5rH54zi3QKNjDtWDm5BZwDh4Oo1yq2X5Ue3hLezzuPc3XjvhsEqZt9pNo7574AWPCCytyoCLFBAmk8)
---

### Core Comparison

| Feature | Stack | Heap |
| --- | --- | --- |
| **Management** | Automatic (compiler/CPU) | Manual in C++ (`new`/`delete`, smart pointers, or containers) |
| **Speed** | Very fast (single pointer bump) | Slower (allocator searches for free blocks) |
| **Lifetime** | Tied to function scope | Persists until explicitly freed or collected |
| **Size Limit** | Small & fixed (typically 1–8 MB) | Large (limited by available system RAM) |
| **Access Pattern** | LIFO (Last-In, First-Out) | Arbitrary / Random access via pointers |
| **Fragmentation** | None (contiguous allocation) | Can fragment over time as blocks are freed |

> **Clarification:** The original wording said the heap is “manual or garbage collected.” Standard C++ does not garbage-collect the heap. `delete` / `delete[]`, a smart pointer, or a container such as `std::vector` releases it. Garbage collection is how some other languages manage this kind of memory.

---

### How Each Works

**The Stack (Automatic & Contiguous)**
Every thread gets its own call stack. When a function is called, a contiguous block of memory called a **stack frame** is pushed onto the top of the stack to hold its parameters, local variables, and return address.

* Moving the stack pointer is just a single CPU instruction, making allocation virtually free.
* Because stack memory is contiguous, it benefits heavily from CPU cache locality.
* When the function returns, the stack pointer moves back down and the frame is immediately reclaimed—no cleanup code required.
* *Failure mode:* Deep or infinite recursion exhausts the fixed stack limit, causing a **stack overflow**.

**The Heap (Dynamic & Flexible)**
The heap is a large, shared pool of memory used when you don't know the size of data at compile time, or when data needs to outlive the function that created it.

* You allocate space on the heap (e.g., via `new`, `malloc`, or `std::make_unique` in C++), which returns a **pointer** (memory address) stored on the stack or inside another object.
* Allocating and freeing arbitrary sizes leaves gaps in memory (**fragmentation**) and requires bookkeeping, making it slower than stack operations.
* *Failure mode:* Forgetting to free heap memory causes a **memory leak**; freeing it too early and still using the pointer causes a **dangling pointer** (use-after-free).

---

### Quick Example (C++)

```cpp
void processData() {
    int count = 10;                  // Stored on the STACK (freed automatically at '}')

    int* scores = new int[1000];     // Pointer 'scores' is on the STACK;
                                    // the 1000-int array lives on the HEAP

    delete[] scores;                 // Must manually free HEAP memory (or use smart pointers)
}

```

### When to Use Which

* **Default to the stack** for small variables, fixed-size arrays, and objects that only need to exist within the current function.
* **Use the heap** for large data structures (e.g., multi-megabyte buffers), collections that grow or shrink dynamically (`std::vector`, `std::string`), or objects shared across multiple functions and threads.

### Recursion stackframe example

During recursion, the CPU treats every recursive call just like any other function call: it **pushes a brand-new stack frame** onto the call stack with its own isolated copy of local variables and parameters, pauses the caller, and only **pops frames off** in Last-In, First-Out (LIFO) order once the base case is hit.

<img src="https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcT7ArrCVgK3c8VmkgTMEc6EZVnJ3ZCoJBiuz8Yf7qpkbPa5nG-aPv1OUwcs9J2Ifn7CdWyzNEAspMZGPxY" alt="Diagram" width="400">

```cpp
int factorial(int n) {
    if (n <= 1) return 1;          // Base case
    return n * factorial(n - 1);   // Recursive step
}

```

---

### Step-by-Step Call Stack Trace for `factorial(3)`

1. **Call factorial(3) from main():**
`main()` invokes `factorial(3)` and pauses. The CPU pushes a stack frame for `factorial(3)` containing `n = 3` and the return address back to `main()`. Since `3 <= 1` is false, it reaches `3 * factorial(2)`, pauses execution mid-expression, and makes the next call.

2. **Push frame for factorial(2):**
A second, completely separate frame is pushed on top of `factorial(3)` with its own local `n = 2` and a return address pointing back to `factorial(3)`. It evaluates `2 * factorial(1)` and pauses, waiting for the inner call to resolve.

3. **Push frame for factorial(1) and hit the base case:** Maximum stack depth reached (3 active frames).
A third frame is pushed with `n = 1`. This time, `n <= 1` is true. No further calls are made—instead, `factorial(1)` immediately returns `1` and its frame is **popped** off the top of the stack.

4. **Unwind into factorial(2):**
Control returns to the paused frame for `factorial(2)` with the returned value `1`. It finishes computing `2 * 1 = 2`, returns `2` to its caller, and its stack frame is **popped** and reclaimed.

5. **Unwind into factorial(3) and return to main():**
Control resumes in `factorial(3)` with the returned value `2`. It finishes computing `3 * 2 = 6`, returns `6` to `main()`, and its frame is **popped**—leaving the stack pointer right back where it started.

---

### Key Takeaways Under the Hood

* **No shared local variables:** Even though all three frames run the exact same machine instructions, each `n` lives at a distinct memory address inside its own stack frame. Modifying `n` in one frame never affects another.
* **Why stack overflows happen:** Every paused frame remains allocated in RAM until its child calls finish. If the base case is missing or recursion goes too deep (e.g., `factorial(1000000)`), frames accumulate until they exceed the thread's fixed stack limit (typically 1–8 MB), triggering a **stack overflow** crash.
* **Tail-call optimization (TCO):** When the recursive call is the very last operation in a function (nothing left to multiply after it returns), optimizing compilers (`-O2`/`-O3`) can reuse the current stack frame instead of pushing a new one—turning O(n) stack space into O(1).

> **Clarification:** `factorial` above is not a tail call. `n * factorial(n - 1)` still multiplies after the recursive call returns, so every frame has to stay on the stack. Tail-call optimization applies when the recursive call really is the last action, for example `return factorial(n - 1);` after the multiplication has already been folded into an argument. Even then, C++ compilers may apply it, but the language does not require them to.

## Note 2. Classes, Objects, and Programming Paradigms

*Original label: 1. Class Definition, Object Creation, and Programming Paradigms.*

### 1. Class Definition & Object Creation

* **Class:** A user-defined blueprint that groups **data members** (attributes/state) and **member functions** (behaviors/actions).
* **Object:** A concrete instance created from a class blueprint.
* **Member Access:** Use the dot operator (`.`) on an object to read/modify properties or invoke methods.

```cpp
#include <iostream>
#include <string>

// Class Definition (Blueprint)
class Student {
public:
    // Data members
    std::string name;
    int age;

    // Member function
    void introduce() {
        std::cout << "Hello, my name is " << name
                << " and I am " << age << " years old." << std::endl;
    }
};

int main() {
    // Object Instantiation
    Student student1;
    student1.name = "Alice";
    student1.age = 20;

    // Accessing member function
    student1.introduce(); // Output: Hello, my name is Alice and I am 20 years old.
    return 0;
}

```

---

### 2. Unions (Memory-Efficient Alternative)

* A `union` allows multiple data types to share the **same memory location** to save space.
* **Limitation:** Only **one member** can hold a valid value at any given time; assigning a new member overwrites the previous one.

```cpp
#include <iostream>

union Data {
    int integer;
    float decimal;
    char character;
};

int main() {
    Data data;

    data.integer = 42;
    std::cout << "Integer: " << data.integer << std::endl;

    // Overwrites the memory previously used by 'integer'.
    // Read the member you wrote last. Reading data.integer here is not a reliable value.
    data.decimal = 3.14f;
    std::cout << "Decimal: " << data.decimal << std::endl;

    return 0;
}

```

---

### 3. Programming Paradigms in C++

C++ is a multi-paradigm language supporting three primary styles:

* **Procedural Programming:** Focuses on step-by-step routines and standalone functions operating on separate data.
* **Object-Oriented Programming (OOP):** Organizes code around objects using encapsulation, inheritance, and polymorphism.
* **Functional Programming:** Uses features like **lambda expressions** for concise, predictable operations.

```cpp
#include <iostream>

// 1. Procedural style
void printHello() {
    std::cout << "Hello, World!" << std::endl;
}

int main() {
    printHello();

    // 3. Functional style (Lambda expression)
    auto add = [](int a, int b) { return a + b; };
    std::cout << "Sum: " << add(3, 4) << std::endl; // Output: 7

    return 0;
}

```

---

### 4. Procedural vs. OOP Thinking

Transitioning to OOP means bundling data together with the functions that operate on it rather than passing raw variables into standalone functions.

**Procedural Approach:**

```cpp
void printBookDetails(std::string title, std::string author) {
    std::cout << "Title: " << title << ", Author: " << author << std::endl;
}

```

**Object-Oriented Approach:**

```cpp
class Book {
public:
    std::string title;
    std::string author;

    void printDetails() {
        std::cout << "Title: " << title << ", Author: " << author << std::endl;
    }
};

```

---

### 5. Encapsulation & Access Specifiers

**Encapsulation** protects an object's internal state by restricting direct outside access using access specifiers:

| Specifier | Accessibility |
| --- | --- |
| **`public`** | Accessible from anywhere outside the class. |
| **`private`** | Accessible **only** within the class itself (and `friend` classes/functions). |
| **`protected`** | Accessible within the class, its derived subclasses, and `friend`s. |

## Note 3. Constructors, Destructors, and RAII

*Original label: 2. Constructor Types, Destructors, and RAII Principles.* A second identical copy of this note followed it in the original file and is not repeated here.

### 1. Constructors (Object Initialization)

Constructors automatically initialize an object's state upon creation and share the exact same name as the class (with no return type).

* **Default Constructor:** Takes no parameters and sets up a baseline object state.
* **Parameterized Constructor:** Accepts arguments to customize initial member values (often using a member initializer list).
* **Copy Constructor:** Creates a new object as a replica of an existing instance (`const ClassName &other`).

```cpp
#include <iostream>
#include <string>

class Instrument {
public:
    // 1. Default Constructor
    Instrument() : name("Unknown"), volume(0) {
        std::cout << "Instrument created!" << std::endl;
    }

    // 2. Parameterized Constructor
    // name(name) is valid: the member is what is being initialized,
    // and the name in parentheses is the parameter.
    Instrument(std::string name, int volume) : name(name), volume(volume) {
        std::cout << "Instrument " << name << " created with volume " << volume << std::endl;
    }

    // 3. Copy Constructor
    Instrument(const Instrument &other) : name(other.name), volume(other.volume) {
        std::cout << "Instrument " << name << " copied!" << std::endl;
    }

private:
    std::string name;
    int volume;
};

```

---

### 2. Destructors (Cleanup)

A **destructor** runs automatically when an object goes out of scope or is deleted, freeing allocated resources. It uses the class name prefixed with a tilde (`~`), takes no parameters, and cannot be overloaded.

```cpp
class Instrument {
public:
    ~Instrument() {
        std::cout << "Instrument destroyed!" << std::endl;
    }
};

```

---

### 3. RAII (Resource Acquisition Is Initialization)

**RAII** binds the lifecycle of a resource (such as heap memory, file handles, or network sockets) directly to the lifetime of an object:

1. **Acquire** the resource inside the **constructor**.
2. **Release** the resource inside the **destructor**.

This guarantees cleanup even if errors or early returns occur, preventing memory and resource leaks.

```cpp
#include <iostream>
#include <cstddef>

class SoundBuffer {
    char* buffer;
public:
    // Resource acquired on initialization
    SoundBuffer(size_t size) : buffer(new char[size]) {
        std::cout << "Buffer of " << size << " bytes allocated." << std::endl;
    }

    // This class owns a raw pointer. The compiler-generated copy would
    // copy that pointer only, and both objects would delete the same buffer.
    // Suggestion: delete the copy operations unless you define a deep copy.
    // SoundBuffer(const SoundBuffer&) = delete;
    // SoundBuffer& operator=(const SoundBuffer&) = delete;

    // Resource automatically released on destruction
    ~SoundBuffer() {
        delete[] buffer;
        std::cout << "Buffer released." << std::endl;
    }
};

```

---

### 4. Advanced Resource Management & Patterns

* **Smart Pointers (`std::unique_ptr`, `std::shared_ptr`):** Modern C++ alternatives that automate RAII by releasing heap memory automatically when out of scope—eliminating manual `delete` calls.
* **Creational Design Patterns:**
  * **Singleton Pattern:** Restricts a class to a single global instance (often used for logging, configuration, or database connections).

> **Clarification:** A singleton is difficult to replace in a test. The testing note later uses dependency injection so a test can pass a fake service instead of a hidden global instance.
  * **Factory Pattern:** Encapsulates object creation logic to instantiate different derived types dynamically at runtime.

---

### 5. Common Lifecycle Pitfalls to Avoid

| Pitfall | Risk & Prevention |
| --- | --- |
| **Missing Destructor Cleanup** | Allocating memory with `new` without a corresponding `delete` / `delete[]` in the destructor causes **memory leaks**. |
| **Improper Copy Handling** | Shallow-copying raw pointers without a custom copy constructor causes **double deletions** or **segmentation faults**. |
| **Manual Destructor Calls** | Calling `obj.~ClassName()` manually, then letting the object leave scope, destroys it twice. That is undefined behavior. |

> **Clarification:** An explicit destructor call does not cancel the automatic one. When the object later leaves scope, the destructor runs again. Explicit destructor calls are for objects you created with placement `new`, where you are managing the lifetime yourself.

## Note 4. Access Specifiers, Getters, Setters, and Friends

*Original label: 4. Access Specifiers, Getter/Setter Patterns, and Friend Relationships.*

### 1. Access Specifiers (Structuring Visibility)

Access specifiers control which parts of a program can read or modify class members, enforcing encapsulation and protecting data integrity.

| Specifier | Accessibility |
| --- | --- |
| **`public`** | Accessible anywhere the object is visible (intended for external interfaces). |
| **`private`** | Accessible **only** by member functions and `friend`s of the same class. |
| **`protected`** | Accessible within the same class, its `friend`s, and **derived subclasses** (inheritance). |

```cpp
#include <iostream>
#include <string>

class Vehicle {
protected:
    std::string licensePlate; // Accessible in Vehicle and derived classes
};

class Car : public Vehicle {
private:
    int fuelLevel = 100; // Restricted strictly to Car

public:
    void setPlate(std::string plate) {
        licensePlate = plate; // Allowed because Car derives from Vehicle
    }

    void startEngine() {
        std::cout << "Engine started! Plate: " << licensePlate << std::endl;
    }
};

```

---

### 2. Getter and Setter Patterns

Getters (**accessors**) and setters (**mutators**) act as controlled intermediaries for `private` attributes, preventing invalid state changes while hiding internal representation.

* **Data Validation:** Enforce constraints (e.g., rejecting negative deposits) before updating state.
* **Maintenance:** Allows changing internal variable types or logic later without breaking external code.
* **Security:** Prevents arbitrary direct mutations that could corrupt object invariants.

```cpp
class BankAccount {
private:
    double balance = 0.0;

public:
    // Getter (marked const since it doesn't modify state)
    double getBalance() const {
        return balance;
    }

    // Setter / Mutator with validation logic
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }
};

```

---

### 3. Friend Relationships

The `friend` keyword grants specific external functions or classes controlled access to a class's `private` and `protected` members.

#### A. Friend Functions

Useful when an external helper or operator overload needs direct access to private internals without belonging to the class interface.

```cpp
#include <iostream>

class Box {
private:
    int width;

public:
    Box(int w) : width(w) {}

    // Grant access to external function
    friend void printWidth(const Box&);
};

void printWidth(const Box& b) {
    std::cout << "Width: " << b.width << std::endl; // Direct private access
}

```

#### B. Friend Classes

Allows one class to access all `private` and `protected` members of another tightly coupled class.

```cpp
class Engine; // Forward declaration

class Car {
    friend class Engine; // Engine can access Car's private members
private:
    int power = 150;
};

class Engine {
public:
    void increasePower(Car& c) {
        c.power += 10; // Direct modification of private member
    }
};

```

#### Best Practices for `friend`

* **Use Sparingly:** Overusing `friend` weakens encapsulation and increases coupling.
* **One-Way & Non-Inherited:** Friendship is not mutual (`Engine` being a friend of `Car` does not make `Car` a friend of `Engine`) and is not inherited by subclasses.

## Note 5. References, Pointers, and Memory Addressing

*Original label: 5. Reference Semantics, Pointer Operations, and Memory Addressing.*

### 1. Reference Semantics (Aliasing Variables)

* **Definition:** A reference (`&`) is an alias—another name—for an existing variable. It shares the exact same memory location without duplicating data.
* **Key Rules:**
  * Must be initialized when declared.
  * Cannot be reassigned to alias a different variable later (immutable binding).
  * Ideal for passing large objects to functions efficiently without copying.

```cpp
#include <iostream>
#include <string>

struct Book {
    std::string title;
    std::string author;
};

// Pass by reference to modify the original variable
void addFive(int& input) {
    input += 5;
}

// Pass by const reference to avoid copying while preventing modification
void printBookDetails(const Book& book) {
    std::cout << book.title << " by " << book.author << std::endl;
}

int main() {
    int value = 10;
    int& refValue = value; // Alias to 'value'
    refValue = 20;         // 'value' is now 20

    addFive(value);        // 'value' becomes 25

    Book b{"Clean Code", "Robert C. Martin"};
    printBookDetails(b);
    return 0;
}

```

---

### 2. Pointer Operations (Direct Memory Control)

* **Definition:** A pointer (`*`) is a variable that stores the **memory address** of another variable.
* **Core Operators:**
  * **Address-of (`&`):** Retrieves the memory address of a variable.
  * **Dereference (`*`):** Accesses or modifies the value stored at the pointed-to memory address.

* **Pointer Arithmetic:** Incrementing (`ptr++`) or decrementing a pointer moves it forward or backward across contiguous memory blocks (such as arrays) by the byte size of its data type.

```cpp
#include <iostream>

int main() {
    int number = 100;
    int* ptr = &number; // Stores the memory address of 'number'

    std::cout << *ptr << std::endl; // Dereference -> Outputs: 100
    *ptr += 50;                     // Modifies 'number' via pointer
    std::cout << number << std::endl; // Outputs: 150

    // Pointer arithmetic with arrays
    int arr[3] = {10, 20, 30};
    int* arrPtr = arr;              // Points to arr[0]
    std::cout << *arrPtr << std::endl; // Outputs: 10
    arrPtr++;                       // Advances to arr[1]
    std::cout << *arrPtr << std::endl; // Outputs: 20

    return 0;
}

```

---

### 3. Memory Addressing & Indirection

* **Memory Addressing:** Every variable stored in RAM occupies a unique hexadecimal memory address.
* **Memory Indirection:** Accessing data indirectly through a pointer holding its address rather than by variable name. This enables dynamic heap allocation (`new` / `delete`) and flexible data structures (like linked lists and trees).

```cpp
#include <iostream>
#include <string>

class Student {
public:
    std::string name;
    int id;
    Student(std::string n, int i) : name(n), id(i) {}
};

int main() {
    int x = 42;
    int* p = &x;

    // Inspecting actual memory addresses
    std::cout << "Address of x: " << &x << std::endl;
    std::cout << "Value stored in p: " << p << std::endl;

    // Dynamic heap allocation via pointer
    Student* studentPtr = new Student("John", 1234);
    std::cout << studentPtr->name << " (" << studentPtr->id << ")" << std::endl;

    delete studentPtr;    // Free heap memory
    studentPtr = nullptr; // Prevent dangling pointer
    return 0;
}

```

---

### 4. References vs. Pointers

| Feature | References (`Type&`) | Pointers (`Type*`) |
| --- | --- | --- |
| **Initialization** | Required at declaration | Optional (can be `nullptr`) |
| **Reassignment** | Cannot be rebound to another target | Can be reassigned to different addresses |
| **Syntax** | Used directly like a normal variable | Requires `*` (dereference) or `->` (member access) |
| **Pointer Arithmetic** | Not supported | Supported (`ptr++`, `ptr + n`) |
| **Primary Use Case** | Function parameters, return aliases, safe aliasing | Dynamic memory, optional targets, arrays/data structures |

## Note 6. Dynamic Allocation and Memory Errors

*Original label: 6. Dynamic Allocation, Memory Lifecycle, and Error Prevention.*

### 1. Why Dynamic Memory Matters

* **Static Memory (Stack):** Fixed size determined at compile time; limited to local scope and rigid lifetimes.
* **Dynamic Memory (Heap):** Allocated manually at runtime, allowing scalable applications (like web servers or data processors) to request and release memory flexibly as workloads fluctuate.

---

### 2. `new` and `delete` Operators

* **`new` / `new[]`:** Allocates memory on the heap at runtime and returns a pointer to it.
* **`delete` / `delete[]`:** Reclaims heap memory when it is no longer needed. Always match `new` with `delete` and `new[]` with `delete[]`.

```cpp
#include <iostream>

int main() {
    // 1. Single variable allocation
    int* singleNum = new int(42);
    std::cout << *singleNum << std::endl; // Output: 42
    delete singleNum;                     // Free single object

    // 2. Dynamic array allocation
    int* arr = new int[5]{10, 20, 30, 40, 50};
    std::cout << arr[2] << std::endl;     // Output: 30
    delete[] arr;                         // Free entire array

    return 0;
}

```

---

### 3. Common Memory Pitfalls

| Issue | What Happens | Code Example (What to Avoid) |
| --- | --- | --- |
| **Memory Leak** | Heap memory is allocated with `new` but never freed, gradually exhausting RAM. | `int* p = new int(5);` *(function exits without `delete p;`)* |
| **Dangling Pointer** | A pointer still holds the address of memory that has already been freed. Accessing it causes crashes or undefined behavior. | `delete p; *p = 10;` *(accessing freed memory)* |
| **Double Deletion** | Calling `delete` twice on the same memory address, corrupting the heap allocator. | `delete p; delete p;` *(runtime crash)* |

---

### 4. Lifecycle Management & Error Prevention Strategies

#### A. Balanced Allocation & Safe Null Checks

Pair every `new` with a `delete`, verify pointers before freeing, and reset pointers to `nullptr` afterward to eliminate dangling pointers.

```cpp
int* ptr = new int(100);

if (ptr != nullptr) {
    delete ptr;
    ptr = nullptr; // Prevents dangling pointer & makes a second delete safe
}

```

#### B. Smart Pointers & RAII (Modern C++)

* **RAII (Resource Acquisition Is Initialization):** Ties heap memory to an object's scope so cleanup happens automatically in its destructor.
* **Smart Pointers (`<memory>`):** `std::unique_ptr` and `std::shared_ptr` implement RAII out of the box—no manual `delete` needed.

```cpp
#include <iostream>
#include <memory>

int main() {
    // Automatically frees memory when 'smartPtr' goes out of scope
    std::unique_ptr<int> smartPtr = std::make_unique<int>(99);
    std::cout << *smartPtr << std::endl; // Output: 99

    return 0; // Memory automatically reclaimed here
}

```

---

### 5. Debugging & Allocation Tracking Practices

* **Valgrind:** Dynamic analysis tool that detects memory leaks, unfreed blocks, and invalid pointer reads/writes.
* **GDB (GNU Debugger):** Allows stepping through execution line-by-line, inspecting pointer addresses, and diagnosing segmentation faults.
* **Allocation Tracking & Custom Allocators:** Track `new`/`delete` counts in performance-critical apps or build custom memory pools to reduce fragmentation.

## Note 7. Smart Pointers, RAII, and Custom Deleters

*Original label: 7. Smart Pointer Types, RAII Implementation, and Custom Deleters.*

### Smart Pointer Types, RAII Implementation, and Custom Deleters

Smart pointers automate memory allocation and deallocation in modern C++, eliminating common bugs like memory leaks and dangling pointers by tying resource lifecycles to object scopes.

---

#### 1. RAII (Resource Acquisition Is Initialization)

* **Core Concept:** Resource management is bound to object lifetime. When a smart pointer is created, it acquires the resource; when it goes out of scope, its destructor automatically releases the resource.
* **Benefit:** Guarantees cleanup even if an exception occurs or a function exits early, removing the need for manual `delete` calls.

---

#### 2. Core Smart Pointer Types

##### `std::unique_ptr` (Exclusive Ownership)

* **Ownership:** Strictly one `unique_ptr` can own a resource at any given time. It cannot be copied (only moved via `std::move`).
* **Cleanup:** Automatically deallocates the resource the moment the `unique_ptr` leaves its scope.

```cpp
#include <memory>
#include <iostream>

void processResource() {
    std::unique_ptr<int> uniquePtr(new int(42));
    // Note: std::make_unique<int>(42) is also preferred in C++14+
    std::cout << "Resource Value: " << *uniquePtr << std::endl;
} // 'uniquePtr' is automatically deleted here

```

##### `std::shared_ptr` (Shared Ownership)

* **Ownership:** Allows multiple pointers to share ownership of the same underlying resource simultaneously.
* **Reference Counting:** Tracks how many `shared_ptr` instances point to the resource. The resource is only destroyed when the **last** `shared_ptr` referencing it goes out of scope (reference count drops to 0).

```cpp
#include <memory>
#include <iostream>

void shareResource() {
    auto sharedPtr1 = std::make_shared<int>(42);
    {
        auto sharedPtr2 = sharedPtr1; // Reference count increases to 2
        std::cout << "Resource Value in Inner Scope: " << *sharedPtr2 << std::endl;
    } // sharedPtr2 goes out of scope (count drops to 1); resource stays alive

    std::cout << "Resource Value in Outer Scope: " << *sharedPtr1 << std::endl;
} // sharedPtr1 goes out of scope (count drops to 0); resource is deleted here

```

##### `std::weak_ptr` (Non-Owning Observer)

* **Ownership:** Holds a non-owning ("weak") reference to an object managed by a `shared_ptr` without increasing its reference count.
* **Purpose:** Prevents **circular dependencies** (ownership loops where two `shared_ptr` objects reference each other and never reach a count of 0).
* **Safe Access:** Must be converted to a temporary `shared_ptr` using `.lock()` before accessing the resource to ensure it still exists.

```cpp
#include <memory>
#include <iostream>

void observeResource() {
    std::shared_ptr<int> sharedPtr = std::make_shared<int>(42);
    std::weak_ptr<int> weakPtr(sharedPtr);

    if (auto lockedPtr = weakPtr.lock()) {
        std::cout << "Resource accessed through weak_ptr: " << *lockedPtr << std::endl;
    } else {
        std::cout << "Resource no longer exists." << std::endl;
    }
}

```

---

#### 3. Custom Deleters

* **Purpose:** By default, smart pointers call `delete` on managed objects. Custom deleters let you define custom cleanup logic for non-memory resources such as C-style file handles (`FILE*`), network sockets, or database connections.

```cpp
#include <memory>
#include <iostream>
#include <cstdio>

void deleteFile(FILE* f) {
    if (f) fclose(f);
}

int main() {
    std::unique_ptr<FILE, decltype(&deleteFile)> filePtr(fopen("file.txt", "w"), &deleteFile);
    if (filePtr) {
        fprintf(filePtr.get(), "Writing to file.\n");
    }
} // 'deleteFile' is called automatically to close the file when 'filePtr' goes out of scope

```

---

#### 4. Legacy Code Modernization Strategy

Since the reading outlines refactoring strategies without standalone code examples, here is how each migration rule looks in practice:

* **Replace `new`/`delete` pairs with `unique_ptr`** for exclusive ownership:

```cpp
// Legacy raw pointer approach
void legacyFunc() {
    int* ptr = new int(10);
    // ... work with ptr ...
    delete ptr; // Easy to forget or skip if an exception is thrown
}

// Modern C++ approach
void modernFunc() {
    auto ptr = std::make_unique<int>(10);
    // ... work with ptr ...
} // Automatically cleaned up

```

* **Use `shared_ptr`** wherever multiple components need shared access to the same resource.
* **Adopt `weak_ptr`** to break circular references between objects (e.g., parent-child or observer relationships):

```cpp
#include <memory>

struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev; // Using weak_ptr prevents a memory leak cycle
};

```

## Note 8. const and Pointers

*Original label: 8. `const` and Pointers.*

Using the `const` qualifier with pointers gives you fine-grained control over what can be modified: the **data being pointed to**, the **pointer itself (the address it holds)**, or **both**.

| Type | Syntax | Can Data Change? | Can Pointer Address Change? |
| --- | --- | --- | --- |
| **Pointer to const** | `const int *ptr` | No | Yes |
| **`const` Pointer** | `int *const ptr` | Yes | No |
| **const pointer to const** | `const int *const ptr` | No | No |

> **Quick Tip:** Read pointer declarations from **right to left** around the `*` to remember what is constant (e.g., `int *const ptr` → `ptr` is a `const` pointer to an `int`).

---

### C++ Code Examples

#### 1. Pointers to Constants (`const` before the type)

The **data** being pointed to is read-only and cannot be changed through the pointer, but the **pointer itself** can be reassigned to point to a different memory address.

```cpp
int high_score {100};
int low_score {65};

const int *score_ptr {&high_score};

// *score_ptr = 86;        // COMPILER ERROR: Cannot modify the data through this pointer
// high_score = 50;       // OK: the variable itself is not const
score_ptr = &low_score;    // OK: Pointer can point somewhere else

```

#### 2. Constant Pointers (`const` after the `*`)

The **pointer itself** is fixed to the address it was initialized with and cannot point elsewhere, but the **data** at that address *can* be modified through the pointer.

```cpp
int high_score {100};
int low_score {65};

int *const score_ptr {&high_score};

*score_ptr = 86;           // OK: Data pointed to can be changed
// score_ptr = &low_score; // COMPILER ERROR: Cannot change the pointer's address

```

#### 3. Constant Pointers to Constants (`const` in both places)

Neither the **data** nor the **pointer** can be changed. Attempting to modify either results in a compiler error.

```cpp
int high_score {100};
int low_score {65};

const int *const score_ptr {&high_score};

// *score_ptr = 86;        // COMPILER ERROR: Cannot modify the data
// score_ptr = &low_score; // COMPILER ERROR: Cannot change the pointer's address

```

## Note 9. Address-of, Pointers, and References

*Original label: 9. Address of, Pointer, and Reference Example.*

```cpp
#include <iostream>

using namespace std;

int main()
{
    /*
    * REFERENCES AND POINTERS
    * -----------------------
    * A normal variable stores a value.
    * The & operator can be used to obtain the variable's memory address.
    *
    * A reference is another name for an existing variable.
    * A pointer is a separate variable that stores the address of another variable.
    */

    int id = 20027;

    // The ampersand here means "address of".
    cout << "Original value:\n";
    cout << "  id = " << id << '\n';
    cout << "  Address of id (&id) = " << &id << '\n';

    // The ampersand here means "reference", not "address".
    // idAlias is another name for id, so they share the same value and address.
    int& idAlias = id;

    cout << "\nReference example:\n";
    cout << "  idAlias = " << idAlias << '\n';
    cout << "  Address of idAlias (&idAlias) = " << &idAlias << '\n';

    // Changing the reference changes the original variable.
    idAlias = 21000;
    cout << "  After idAlias is changed to 21000:\n";
    cout << "  id = " << id << '\n';
    cout << "  idAlias = " << idAlias << '\n';

    /*
    * A pointer declaration has this structure:
    *     int* pointerName;
    *
    * int* means "pointer to an int".
    * The & on the right of '=' obtains the address of id.
    */
    int* ptrId = &id;

    cout << "\nPointer example:\n";
    cout << "  ptrId stores the address " << ptrId << '\n';
    cout << "  *ptrId means dereference the pointer, giving " << *ptrId << '\n';

    // A pointer can also change the value stored at the address it contains.
    *ptrId = 22000;
    cout << "  After *ptrId is changed to 22000:\n";
    cout << "  id = " << id << '\n';
    cout << "  *ptrId = " << *ptrId << '\n';

    /*
    * POINTERS CAN CHANGE WHICH VARIABLE THEY REFER TO
    * ------------------------------------------------
    * Assigning ptrId = &anotherId makes the pointer store another address.
    * This is different from changing the value with *ptrId.
    */
    int anotherId = 30001;
    ptrId = &anotherId;

    cout << "\nPointer reassignment example:\n";
    cout << "  ptrId now stores the address " << ptrId << '\n';
    cout << "  *ptrId = " << *ptrId << '\n';
    cout << "  id is still " << id << '\n';

    /*
    * ARRAYS AND POINTERS
    * -------------------
    * In most expressions, an array name acts like a pointer to the first
    * element. It does not itself create a separate pointer variable.
    *
    * Pointer arithmetic uses the size of the pointed-to type.
    * For an int pointer: ptr + 1 moves to the next int, ptr + 2 moves
    * to the int after that, and so on.
    */
    int numbers[] = {1, 2, 3, 5, 4, 0};
    int* ptrNumber = numbers;
    const int numberCount = sizeof(numbers) / sizeof(numbers[0]);

    cout << "\nArray example:\n";
    cout << "  Address of first element using array name: " << numbers << '\n';
    cout << "  Address of first element using pointer:   " << ptrNumber << '\n';

    cout << "\n  Reading the first element:\n";
    cout << "  numbers[0] = " << numbers[0] << '\n';
    cout << "  *ptrNumber = " << *ptrNumber << '\n';

    cout << "\n  Reading the third element:\n";
    cout << "  numbers[2] = " << numbers[2] << '\n';
    cout << "  *(ptrNumber + 2) = " << *(ptrNumber + 2) << '\n';

    cout << "\n  Printing the complete array with pointer arithmetic:\n";
    for (int i = 0; i < numberCount; ++i)
    {
        cout << "  Index " << i
            << ": address " << (ptrNumber + i)
            << ", value " << *(ptrNumber + i) << '\n';
    }

    /*
    * SIZE DIFFERENCES
    * ----------------
    * sizeof(ptrId) is the size of the pointer variable, usually 8 bytes
    * on a 64-bit system. It is not the size of the value it points to.
    *
    * sizeof(numbers) is the complete size of the array in bytes.
    * We used sizeof(numbers) / sizeof(numbers[0]) to calculate its
    * number of elements.
    */
    cout << "\nSize example:\n";
    cout << "  sizeof(ptrId) = " << sizeof(ptrId) << " bytes\n";
    cout << "  sizeof(int) = " << sizeof(int) << " bytes\n";
    cout << "  sizeof(numbers) = " << sizeof(numbers) << " bytes\n";
    cout << "  Number of array elements = " << numberCount << '\n';

    return 0;
}
```

## Note 10. Smart Pointer Examples

*Original label: 10. Example of Smart Pointers.*

### Example 1

```cpp
#include <iostream>
#include <memory> // Required header for std::unique_ptr and std::make_unique

class Test {
private:
    int data;
public:
    // Default constructor: initializes data to 0
    Test() : data{0} {
        std::cout << "Test constructor (" << data << ")" << std::endl;
    }

    // Overloaded constructor: initializes data with a provided integer
    Test(int data) : data{data} {
        std::cout << "Test constructor (" << data << ")" << std::endl;
    }

    // Copy constructor: creates an independent copy of another Test object
    Test(const Test& other) : data{other.data} {
        std::cout << "Test copy constructor (" << data << ")" << std::endl;
    }

    // Copy assignment operator: replaces this object's value with another Test
    Test& operator=(const Test& other) {
        if (this != &other) {
            data = other.data;
            std::cout << "Test copy assignment (" << data << ")" << std::endl;
        }
        return *this;
    }

    // Const getter: guarantees this method won't modify member variables
    int get_data() const { return data; }

    // Destructor: automatically fires when the object is destroyed (crucial for proving cleanup!)
    ~Test() {
        std::cout << "Test destructor (" << data << ")" << std::endl;
    }
};

using namespace std;

// int main() {
//     Test original{10};

//     Test copied{original};  // Calls the copy constructor: creates a new object

//     Test assigned{30};      // Constructs an object first
//     assigned = original;    // Calls copy assignment: updates that object
// }

int main() {
    // --- THE OLD WAY (Raw Pointers) ---
    // Test *t1 = new Test {1000};
    // delete t1;  // If you forget this or an exception occurs before it, you get a memory leak!

    // --- THE MODERN C++ WAY (Smart Pointers) ---
    // 1. Direct initialization: 't1' lives on the STACK and owns the 'Test(100)' object on the HEAP.
    std::unique_ptr<Test> t1 {new Test{100}};

    // 2. Best practice (C++14+): std::make_unique avoids 'new' completely and is exception-safe.
    std::unique_ptr<Test> t2 = std::make_unique<Test>(1000);

    return 0;
    // Out of scope! Destructors run in reverse order of creation (LIFO on the stack):
    // 1. t2 is destroyed -> frees Test(1000)
    // 2. t1 is destroyed -> frees Test(100)
}
```

### Example 2

```cpp
#include <iostream>
#include <memory>
#include <vector>
#include <utility> // For std::move

// (Assuming the same Test class from above)

int main() {
    // ---------------------------------------------------------
    // EXAMPLE 1: Accessing members & checking pointer validity
    // ---------------------------------------------------------
    auto ptr1 = std::make_unique<Test>(50);

    // Use '->' just like a raw pointer to call methods on the heap object
    std::cout << "Value inside ptr1: " << ptr1->get_data() << std::endl;

    // Smart pointers convert to bool: true if owning an object, false if nullptr
    if (ptr1) {
        std::cout << "ptr1 currently owns memory at address: " << ptr1.get() << std::endl;
    }

    // ---------------------------------------------------------
    // EXAMPLE 2: Exclusive Ownership (Copying fails, Moving works)
    // ---------------------------------------------------------
    // auto ptr2 = ptr1;               // COMPILER ERROR! Copy constructor is deleted.
    auto ptr2 = std::move(ptr1);       // OK! Ownership transfers from ptr1 to ptr2.

    if (!ptr1) {
        std::cout << "ptr1 is now empty (nullptr) after std::move!" << std::endl;
    }
    std::cout << "ptr2 now owns: " << ptr2->get_data() << std::endl;

    // ---------------------------------------------------------
    // EXAMPLE 3: Resetting & Releasing Early
    // ---------------------------------------------------------
    // .reset() immediately destroys the managed object without waiting for '}'
    ptr2.reset(); // Triggers "~Test() destructor (50)" right here!

    auto ptr3 = std::make_unique<Test>(75);
    // .release() gives up ownership and returns the raw pointer WITHOUT deleting it
    Test* raw_ptr = ptr3.release();
    delete raw_ptr; // Because we released it, manual delete is now our responsibility again

    // ---------------------------------------------------------
    // EXAMPLE 4: Storing unique_ptrs in a std::vector
    // ---------------------------------------------------------
    std::vector<std::unique_ptr<Test>> test_vec;

    // push_back(ptr) would fail because vectors copy by default—use std::move or emplace_back:
    test_vec.push_back(std::make_unique<Test>(10));
    test_vec.push_back(std::make_unique<Test>(20));
    test_vec.push_back(std::make_unique<Test>(30));

    // Loop by reference ('const auto&') so we don't accidentally attempt to copy the unique_ptr!
    for (const auto& item : test_vec) {
        std::cout << "Vector item: " << item->get_data() << std::endl;
    }

    return 0;
    // When test_vec goes out of scope, it automatically destroys all 3 Test objects on the heap!
}
```

### Example 3

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>
#include <utility> // std::move

// Helper class so you can visually watch heap allocation & cleanup
class Resource {
    private:
        std::string name;
        int value;
    public:
        Resource(std::string name, int value) : name{std::move(name)}, value{value} {
            std::cout << "  [+] Acquired: " << this->name << " (val=" << value << ")\n";
        }
        ~Resource() {
            std::cout << "  [-] Released: " << name << " (val=" << value << ")\n";
        }
        void set_value(int v) { value = v; }
        int get_value() const { return value; }
        const std::string& get_name() const { return name; }
};

// -----------------------------------------------------------------
// TASK 4 Helper: Factory Function
// -----------------------------------------------------------------
// TODO: Change the return type to std::unique_ptr<Resource> and
// return a newly created Resource using std::make_unique.
// std::unique_ptr<Resource> create_resource(const std::string& name, int val) { ... }
std::unique_ptr<Resource> create_resource(const std::string& name, int val) {
    return std::make_unique<Resource>(name, val);
}

// -----------------------------------------------------------------
// TASK 5 Helper: Borrowing without taking ownership
// -----------------------------------------------------------------
// TODO: Write a function `inspect_resource(const Resource* res)` that
// checks if `res != nullptr` and prints its name and value.
// (Why raw pointer? Because this function only *borrows* the object.)
void inspect_resource(const Resource* res) {
    if (res != nullptr) {
        std::cout << "Inspected Name: " << res->get_name() << "\n";
        std::cout << "Inspected Value: " << res->get_value() << "\n";
    }
}

int main() {
    std::cout << "=== TASK 1: Creation & .get() ===\n";
    // TODO:
    // 1. Create a unique_ptr<Resource> named 'r1' using std::make_unique ("Alpha", 100).
    // std::unique_ptr<Resource> r1 {new Resource {"Alpha", 100}};
    auto r1 = std::make_unique<Resource>("Alpha", 100);

    // 2. Print its raw heap address using r1.get().
    std::cout << "Address: " << r1.get() << std::endl;

    // 3. Print its name and value using the '->' operator.
    std::cout << "Name: " << r1 -> get_name()  << std::endl; // shorthand for (*r1).get_name()
    std::cout << "Value: " << r1 -> get_value()  << std::endl;

    std::cout << "\n=== TASK 2: .reset() & bool check ===\n";
    // TODO: (Matches the lecture slide!)
    // 1. Call r1.reset() to immediately destroy "Alpha".
    r1.reset();
    // 2. Write an `if (r1)` check that prints "r1 is alive" or else "r1 is nullptr".
    if(r1){
        std::cout << "r1 is alive" << std::endl;
    }
    else{
        std::cout << "r1 is nullptr" << std::endl;
    }

    // 3. Re-assign r1 to a new Resource("Beta", 200) using r1.reset(new Resource(...))
    //    or r1 = std::make_unique<Resource>(...).
    r1 = std::make_unique<Resource>("Beta", 200);

    std::cout << "\n=== TASK 3: Move Semantics (Exclusive Ownership) ===\n";
    // TODO:
    // 1. Transfer ownership from 'r1' to a new unique_ptr named 'r2' using std::move.
    // 2. Verify with `if (!r1)` that r1 is now empty (nullptr).
    // 3. Update r2's value to 250 and print it.
    auto r2 = std::move(r1);
    if (!r1) {
        std::cout << "r1 is now nullptr\n";
    }
    r2->set_value(250);
    std::cout << "r2 Value: " << r2->get_value() << "\n";

    std::cout << "\n=== TASK 4: Factory Function ===\n";
    // TODO:
    // 1. Call your create_resource("Gamma", 300) function and store it in 'r3'.
    // 2. Print r3's value.
    auto r3 = create_resource("Gamma", 300);
    std::cout << "r3 Value: " << r3->get_value() << "\n";

    std::cout << "\n=== TASK 5: Borrowing with .get() ===\n";
    // TODO:
    // 1. Call inspect_resource(r3.get()) to read r3 without moving or copying it.
    // 2. Verify r3 is still valid afterward.
    inspect_resource(r3.get());
    if (r3) {
        std::cout << "r3 is still valid: " << r3->get_name()
                << " (" << r3->get_value() << ")\n";
    }

    std::cout << "\n=== TASK 6: Storing unique_ptr in std::vector ===\n";
    std::vector<std::unique_ptr<Resource>> inventory;
    // TODO:
    // 1. Move 'r2' and 'r3' into `inventory` using push_back(std::move(...)).
    // 2. Push a brand-new temporary Resource("Delta", 400) directly using std::make_unique.
    // 3. Loop through `inventory` using `const auto&` and print each item's name & value.
    inventory.push_back(std::move(r2));
    inventory.push_back(std::move(r3));
    inventory.push_back(std::make_unique<Resource>("Delta", 400));

    for (const auto& resource : inventory) {
        std::cout << "Inventory: " << resource->get_name()
                << " (val=" << resource->get_value() << ")\n";
    }

    std::cout << "\n=== TASK 7: Exiting main() (Watch automatic cleanup!) ===\n";
    return 0;
}
```

## Note 11. Inheritance, Access Control, and Constructor Chains

*Original label: 12. Base/Derived Classes, Inheritance Access Control, and Constructor Chains.*

### 1. Base and Derived Classes

Inheritance lets a **derived class** acquire properties and behaviors from a **base class**, forming a classification hierarchy for code reuse and specialization. Derived classes can define or override functions (such as `show()`) to tailor behavior for specific types.

```cpp
#include <iostream>

class Base {
public:
    void show() {
        std::cout << "Base class show function" << std::endl;
    }
};

class Derived : public Base {
public:
    void show() {
        std::cout << "Derived class show function" << std::endl;
    }
};

```

---

### 2. Inheritance Access Specifiers

Access specifiers on inheritance (`public`, `protected`, `private`) control how accessible the base class's `public` and `protected` members become inside the derived class:

* **Public inheritance (`: public Base`):** Keeps `public` members `public` and `protected` members `protected` in the derived class.
* **Protected inheritance (`: protected Base`):** Turns both `public` and `protected` members of the base class into `protected` members in the derived class.
* **Private inheritance (`: private Base`):** Demotes both `public` and `protected` members of the base class to `private` in the derived class.

```cpp
class Animal {
public:
    int age = 5;
protected:
    double weight = 12.5;
};

class Dog : public Animal {
public:
    void printInfo() {
        // age is accessible here (public in Animal -> public in Dog)
        // weight is accessible here (protected in Animal -> protected in Dog)
        std::cout << "Age: " << age << ", Weight: " << weight << std::endl;
    }
};

```

---

### 3. Constructor and Destructor Chaining

When creating a derived object, C++ constructs the base part before the derived part so the foundation exists first. When destroying the object, C++ cleans up in the exact reverse order.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRWEhzmcCXDO9cqNixvEoe4o2MrUfH2_4KKzjXg9Uo7MITBZr7iSWlWsRQ&s=10)
* **Construction order:** Base Class Constructor → Derived Class Constructor
* **Destruction order:** Derived Class Destructor → Base Class Destructor

```cpp
#include <iostream>

class Base {
public:
    Base() { std::cout << "Base Constructor" << std::endl; }
    ~Base() { std::cout << "Base Destructor" << std::endl; }
};

class Derived : public Base {
public:
    Derived() { std::cout << "Derived Constructor" << std::endl; }
    ~Derived() { std::cout << "Derived Destructor" << std::endl; }
};

int main() {
    Derived d; // Prints: Base Constructor, Derived Constructor
    return 0;  // Exiting scope prints: Derived Destructor, Base Destructor
}

```

---

### 4. Hierarchy Design Patterns & Practical Guidance

* **Generalization:** Group genuinely shared attributes and behaviors into a base class to avoid duplication.
* **Specialization:** Override or add functionality in derived classes to handle distinct subclass behavior.
* **Design checklist:**
  * Are shared members truly common across all subclasses rather than artificial bloat?
  * Does the base interface keep encapsulation intact without exposing internal details unnecessarily?
  * Will the hierarchy stay clear and maintainable as new types are added?

#### Example: Animal Management System

A superclass like `Animal` can hold common traits (`age`, `weight`) and a `speak()` method, while `Dog` and `Cat` specialize `speak()` for their own behavior:

```cpp
#include <iostream>
#include <string>

class Animal {
protected:
    int age;
    double weight;
public:
    Animal(int a, double w) : age(a), weight(w) {}
    void speak() {
        std::cout << "Animal makes a sound" << std::endl;
    }
};

class Dog : public Animal {
public:
    Dog(int a, double w) : Animal(a, w) {}
    void speak() {
        std::cout << "Dog barks (age " << age << ")" << std::endl;
    }
};

class Cat : public Animal {
public:
    Cat(int a, double w) : Animal(a, w) {}
    void speak() {
        std::cout << "Cat meows (weight " << weight << " kg)" << std::endl;
    }
};

```

### Multiple inheritance

In C++, a derived class can inherit from more than one base class—this is called **multiple inheritance**.

You separate the base classes with commas in the derived class declaration, and each base class gets its own access specifier:

```cpp
#include <iostream>

class Base1 {
public:
    void greet() { std::cout << "Hello from Base1\n"; }
};

class Base2 {
public:
    void farewell() { std::cout << "Goodbye from Base2\n"; }
};

class Derived : public Base1, public Base2 {
public:
    void show() {
        greet();
        farewell();
    }
};

int main() {
    Derived d;
    d.show();
    return 0;
}

```

#### A few things to keep in mind

* **Constructor / destructor order:** Base class constructors run in the exact order they are listed in the declaration (`Base1`, then `Base2`, then `Derived`). Destructors run in the exact reverse order (`Derived`, then `Base2`, then `Base1`).
* **Name collisions:** If both `Base1` and `Base2` have a method with the same name (e.g., `print()`), calling `d.print()` causes a compiler ambiguity error. You resolve it with the scope resolution operator: `d.Base1::print();`.
* **The Diamond Problem:** If `Base1` and `Base2` both inherit from the same grandparent class, `Derived` ends up with two copies of that grandparent's members. In C++, you solve this with **virtual inheritance** (`class Base1 : virtual public Grandparent`).

Notice in your Coursera sidebar there's a reading coming up under *Abstract Classes*—[Pure Virtual Functions, Interface Design, and Multiple Inheritance](https://www.coursera.org/learn/c-plus-plus-object-oriented-programming/supplement/do5JJ/pure-virtual-functions-interface-design-and-multiple-inheritance)—that covers how multiple inheritance is typically used in practice.

---

The **Diamond Problem** happens when a derived class inherits from two base classes that both inherit from the same common grandparent class—forming a diamond shape (`A` → `B` & `C` → `D`).

Without special handling, `D` ends up containing **two separate copies** of `A`, which wastes memory and causes compiler ambiguity whenever you try to access a member of `A`.

---

### 1. The Problem (Ambiguity Error)

In this example, `Copier` inherits from both `Scanner` and `Printer`, which both inherit from `Device`:

```cpp
#include <iostream>

class Device {
public:
    void powerOn() {
        std::cout << "Device powered on\n";
    }
};

class Scanner : public Device {};
class Printer : public Device {};

class Copier : public Scanner, public Printer {};

int main() {
    Copier c;
    c.powerOn(); // ❌ Compiler Error: request for member 'powerOn' is ambiguous
    return 0;
}

```

**Why it fails:** `Copier` has *two* `Device` subobjects—one through `Scanner` and one through `Printer`. The compiler doesn't know which `powerOn()` you mean. (You could work around it with `c.Scanner::powerOn()`, but that still leaves you with two duplicate `Device` objects in memory.)

---

### 2. The Fix: Virtual Inheritance

Add the `virtual` keyword to the inheritance declarations in the intermediate classes (`Scanner` and `Printer`). This tells C++ to share a **single** instance of `Device` across the entire hierarchy:

```cpp
#include <iostream>

class Device {
public:
    int serialNumber;
    Device(int sn = 0) : serialNumber(sn) {
        std::cout << "Device constructor (" << sn << ")\n";
    }
    void powerOn() {
        std::cout << "Device " << serialNumber << " powered on\n";
    }
};

// Virtual inheritance ensures only ONE shared Device subobject exists
class Scanner : virtual public Device {
public:
    Scanner(int sn = 0) : Device(sn) {}
};

class Printer : virtual public Device {
public:
    Printer(int sn = 0) : Device(sn) {}
};

class Copier : public Scanner, public Printer {
public:
    // The most-derived class (Copier) is responsible for constructing Device
    Copier(int sn) : Device(sn), Scanner(sn), Printer(sn) {}
};

int main() {
    Copier c(101);
    c.powerOn(); // ✅ Works! Only one Device instance exists
    return 0;
}

```

**Output:**

```text
Device constructor (101)
Device 101 powered on

```

---

### Key Rule to Remember

With **virtual inheritance**, the **most-derived class** (`Copier`) initializes the virtual base class (`Device`) directly. The `Device(sn)` calls inside `Scanner` and `Printer`'s initializer lists are automatically ignored when constructing a `Copier`—they only run if you instantiate a standalone `Scanner` or `Printer`.

## Note 12. const Member Functions

*Original label: 12. const member function.*

The const after draw() marks it as a const member function: a promise that calling draw() will not modify the object it's called on.

### What it means

Inside a non-static member function, there's a hidden `this` pointer. For a normal member function, its type is `Shape*`. For a `const` member function, it becomes `const Shape*`. That means:

- You can't assign to the object's data members inside `draw()`.
- You can't call other non-`const` member functions from inside it.

```cpp
class Shape {
    int drawCount = 0;
public:
    virtual void draw() const {
        drawCount++;   // ERROR: can't modify a member in a const function
        setup();       // ERROR: setup() is non-const
    }
    void setup() {}
};
```

### Why it matters: calling on const objects

Only `const` member functions can be called on a `const` object, reference, or pointer:

```cpp
void render(const Shape& s) {
    s.draw();   // OK only because draw() is const
}
```

If `draw()` were not `const`, `render` wouldn't compile. Since drawing normally shouldn't change a shape, marking it `const` is the right design, and it lets the function work with both const and non-const objects.

### Interaction with `virtual` and `override`

`const` is part of the function's **signature**, so `draw()` and `draw() const` are two *different* functions. This is why the `const` in `Circle` is essential:

```cpp
class Circle : public Shape {
public:
    void draw() const override { ... }   // overrides Shape::draw() const
};
```

If you forgot `const` in the derived class:

```cpp
void draw() override { ... }   // ERROR: doesn't override anything
```

Thanks to the `override` keyword, the compiler catches this mistake. Without `override`, it would silently compile as a *new* function that hides the base version, and calling `draw()` through a `Shape&` or `Shape*` would run the base class version instead of `Circle`'s.

### Quick summary

| Part | Meaning |
|---|---|
| `virtual` | Enables runtime polymorphism |
| `const` | `draw()` doesn't modify the object; callable on const objects |
| `override` | Compiler checks that it matches a base virtual function, including its `const` |

One related note: if a member truly needs to change inside a `const` function (e.g., a cache or counter), you can declare it `mutable`, but use that sparingly.

## Note 13. Virtual Functions, Dynamic Binding, VTables, and RTTI

*Original label: 13. Virtual Functions, Dynamic Binding, VTables, and RTTI in C++.*

These notes explain the concepts from the lesson in a structured, beginner-friendly way, with additional C++ examples, code explanations, practical applications, and important points for exams and programming interviews.

### 1. Introduction to Polymorphism

One of the most important concepts in Object-Oriented Programming (OOP) is **polymorphism**.

The word polymorphism means *many forms*.

In C++, polymorphism allows us to use a common interface while allowing different objects to implement their own behavior.

#### Real-world example

Imagine a drawing application that supports different shapes:

- Circle
- Rectangle
- Triangle

All three shapes have a `draw()` operation, but each shape needs to be drawn differently.

Instead of writing separate code for every shape, we can create a common base class called `Shape` and let each derived class implement its own version of `draw()`.

This is polymorphism.

#### Types of polymorphism in C++

| Type                      | Description                                   | Example                                    |
| ------------------------- | --------------------------------------------- | ------------------------------------------ |
| Compile-time polymorphism | Function selection happens during compilation | Function overloading, operator overloading |
| Runtime polymorphism      | Function selection happens during execution   | Virtual functions, overriding              |

Our primary focus is runtime polymorphism.

### 2. Virtual Functions

#### 2.1 What is a virtual function?

A virtual function is a member function declared using the `virtual` keyword in a base class.

It allows a derived class to override the function and provides runtime polymorphism.

**Syntax:**

```cpp
class Base {
public:
    virtual void display() {
        cout << "Base class";
    }
};
```

The keyword `virtual` tells the compiler that this function can be overridden and that calls through base-class pointers or references should use runtime dispatch.

#### 2.2 Example: Without virtual function

Consider the following program:

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    void draw() {
        cout << "Drawing a Shape" << endl;
    }
};

class Circle : public Shape {
public:
    void draw() {
        cout << "Drawing a Circle" << endl;
    }
};

int main() {

    Shape* ptr;
    Circle c;

    ptr = &c;

    ptr->draw();

    return 0;
}
```

**Output:**

```text
Drawing a Shape
```

#### Why does this happen?

Although `ptr` points to a `Circle` object, its declared type is `Shape*`.

Because `draw()` is not virtual, the compiler uses the pointer's static type to determine which function to call.

Therefore:

```text
ptr->draw();
```

calls:

```text
Shape::draw();
```

This is called static binding.

#### 2.3 Example: With virtual function

Now add the `virtual` keyword to the base class.

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() {
        cout << "Drawing a Shape" << endl;
    }
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing a Circle" << endl;
    }
};

int main() {

    Shape* ptr;
    Circle c;

    ptr = &c;

    ptr->draw();

    return 0;
}
```

**Output:**

```text
Drawing a Circle
```

#### Why does this happen?

1. `ptr` is declared as a pointer to `Shape`.
2. It points to an actual `Circle` object.
3. The function `draw()` is virtual.
4. C++ determines the actual object's type at runtime.
5. It executes `Circle::draw()`.

This is runtime polymorphism.

#### 2.4 Understanding the override keyword

The `override` keyword explicitly tells the compiler that a derived-class function is intended to override a virtual function from its base class.

Example:

```cpp
class Animal {
public:
    virtual void sound() {
        cout << "Animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Dog barks" << endl;
    }
};
```

If you accidentally change the function signature:

```cpp
void sound(int x) override {
    cout << "Dog barks";
}
```

The compiler generates an error because this does not override the base class's `sound()` function.

**Best practice:** Always use `override` when overriding virtual functions.

### 3. Dynamic Binding (Late Binding)

#### 3.1 What is dynamic binding?

Dynamic binding is the process of determining which function should execute at runtime rather than at compile time.

It is also known as:

- Late binding
- Dynamic dispatch
- Runtime dispatch

Dynamic binding is one of the mechanisms that makes runtime polymorphism possible in C++.

#### 3.2 Static binding vs Dynamic binding

| Feature            | Static binding       | Dynamic binding               |
| ------------------ | -------------------- | ----------------------------- |
| Resolution         | Compile time         | Runtime                       |
| Function selection | Based on static type | Based on actual object type   |
| Virtual keyword    | Not required         | Required for virtual dispatch |
| Performance        | Generally faster     | Small additional overhead     |
| Polymorphism       | Compile-time         | Runtime                       |

#### 3.3 Example of dynamic binding

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() {
        cout << "Animal makes sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    void sound() override {
        cout << "Cat meows" << endl;
    }
};

int main() {

    Animal* animals[3];

    Dog d;
    Cat c;
    Animal a;

    animals[0] = &d;
    animals[1] = &c;
    animals[2] = &a;

    for (int i = 0; i < 3; i++) {
        animals[i]->sound();
    }

    return 0;
}
```

**Output:**

```text
Dog barks
Cat meows
Animal makes sound
```

#### Explanation

We created an array of base-class pointers:

```text
Animal* animals[3];
```

Each pointer can point to an object of `Animal` or one of its derived classes.

When we execute:

```text
animals[i]->sound();
```

C++ determines the actual object's type and calls the corresponding overridden function.

This allows us to write one loop that handles different object types.

**Important:** Runtime polymorphism through virtual functions works when calling through a base-class pointer or reference. Calling a virtual function directly on an object also works, but there is no need for runtime selection between different derived objects in that case.

### 4. Virtual Tables (VTable)

Now let's understand what happens internally when we use virtual functions.

C++ compilers commonly implement virtual function dispatch using a mechanism called a Virtual Table (vtable).

#### 4.1 What is a VTable?

A virtual table is a compiler-generated lookup table containing entries used to locate virtual function implementations.

For a class containing virtual functions, the compiler typically generates a vtable.

Each polymorphic object typically contains a hidden pointer called a `vptr` (virtual pointer), which points to the appropriate vtable.

There are two important terms:

| Term   | Meaning                                                  |
| ------ | -------------------------------------------------------- |
| VTable | Table containing virtual function dispatch entries       |
| VPtr   | Hidden pointer connecting an object to its virtual table |

#### 4.2 Example of VTable

Consider:

```cpp
class Shape {
public:
    virtual void draw() {
        cout << "Shape Draw";
    }

    virtual void area() {
        cout << "Shape Area";
    }
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Circle Draw";
    }

    void area() override {
        cout << "Circle Area";
    }
};
```

Conceptually, the compiler may generate something similar to this:

**Shape vtable**

| Index | Function |
| --- | --- |
| 0 | `Shape::draw()` |
| 1 | `Shape::area()` |

**Circle vtable**

| Index | Function |
| --- | --- |
| 0 | `Circle::draw()` |
| 1 | `Circle::area()` |

This is a conceptual illustration, not a guaranteed physical layout. Actual implementation details depend on the compiler and C++ ABI.

#### 4.3 How does VTable work?

Consider:

```text
Shape* ptr = new Circle();

ptr->draw();
```

The process is conceptually:

1. The pointer points to a `Circle` object.
2. The object has a hidden `vptr`.
3. The `vptr` identifies the appropriate virtual dispatch table.
4. The dispatch table provides the implementation of `draw()`.
5. The program executes `Circle::draw()`.

#### Simplified visualization


<div style="border:1px solid #ddd; border-radius:12px; padding:12px; text-align:center;">

  <div style="background:#e8ecf7; border-radius:8px; padding:14px;">
    <strong>Base pointer</strong><br>
    <code>Shape* ptr</code>
  </div>

  <div style="padding:8px;">↓</div>

  <div style="border:1px solid #ddd; border-radius:8px; padding:14px;">
    <strong>Circle object</strong><br>
    <span style="display:inline-block; background:#d9ecdf; color:#00843d; border-radius:12px; padding:2px 8px; margin:8px 0;">
      vptr
    </span><br>
    <small>Actual object type: Circle</small>
  </div>

  <div style="padding:8px;">↓</div>

  <div style="background:#e7f0ec; border-radius:8px; padding:14px;">
    <strong>Circle VTable</strong><br>
    <small>draw → Circle::draw()</small><br>
    <small>area → Circle::area()</small>
  </div>

  <div style="padding:8px;">↓</div>

  <span style="display:inline-block; background:#d9ecdf; color:#00843d; border-radius:12px; padding:4px 12px;">
    Execute Circle::draw()
  </span>

</div>

#### 4.4 Performance implications of VTables

Virtual functions introduce some overhead.

**Memory overhead:**

- Each polymorphic object typically contains an additional hidden pointer.
- On many 64-bit systems, this pointer occupies 8 bytes.
- Each class's vtable also occupies memory.

**Runtime overhead:**

- A virtual call generally requires an indirect function call.
- The program must determine the appropriate implementation through runtime dispatch.

However, this overhead is usually small and often worth the flexibility.

Note that compilers can optimize some virtual calls, so the extra cost is not necessarily present in every situation.

### 5. Runtime Type Information (RTTI)

#### 5.1 What is RTTI?

Runtime Type Information (RTTI) is a C++ feature that allows programs to obtain information about an object's type during execution.

It is especially useful when working with inheritance and polymorphism.

> **Fix suggestion:** If a class has a virtual function, give it a virtual destructor before anyone `delete`s a derived object through a base pointer. Without that, the derived destructor does not run and the behavior is undefined. The `typeid` and `dynamic_cast` examples below delete through `Animal*`, so those classes now declare `virtual ~Animal() = default;`. The same fix belongs on other polymorphic bases in these notes (`Shape`, `Character`, `Plugin`, `Payment`, `Printer`, `Scanner`) whenever ownership is released through the base.

C++ provides two major RTTI mechanisms:

1. `typeid`
2. `dynamic_cast`

Let's understand both.

#### 5.2 typeid operator

The `typeid` operator allows us to retrieve type information about an expression or object.

**Syntax:**

```text
typeid(expression)
```

It returns a reference to a `std::type_info` object.

Example:

```cpp
#include <iostream>
#include <typeinfo>
using namespace std;

class Animal {
public:
    virtual ~Animal() = default; // Required: main() deletes a Dog through Animal*
    virtual void sound() {}
};

class Dog : public Animal {
};

int main() {

    Animal* ptr = new Dog();

    cout << typeid(*ptr).name() << endl;

    delete ptr;

    return 0;
}
```

**Output:**

The exact output is implementation-dependent. It identifies the dynamic type, which is `Dog` in this example.

#### Explanation

```text
Animal* ptr = new Dog();
```

The pointer type is `Animal*`, but the actual object type is `Dog`.

When we write:

```text
typeid(*ptr)
```

C++ retrieves the dynamic type because the expression is a polymorphic class object.

**Important distinction:**

- `typeid(ptr)` examines the pointer expression itself.
- `typeid(*ptr)` examines the object being pointed to.

For polymorphic objects, `typeid(*ptr)` identifies the actual dynamic type.

#### 5.3 dynamic_cast operator

dynamic_cast allows us to safely convert a base-class pointer or reference into a derived-class pointer or reference at runtime.

It checks whether the conversion is valid.

**Syntax:**

```text
dynamic_cast<DerivedType*>(basePointer);
```

Example:

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual ~Animal() = default; // Required: main() deletes a Dog through Animal*
    virtual void sound() {
        cout << "Animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Dog barking!" << endl;
    }
};

int main() {

    Animal* ptr = new Dog();

    Dog* dogPtr = dynamic_cast<Dog*>(ptr);

    if (dogPtr != nullptr) {
        dogPtr->bark();
    }
    else {
        cout << "Conversion failed";
    }

    delete ptr;

    return 0;
}
```

**Output:**

```text
Dog barking!
```

#### Explanation

First:

```text
Animal* ptr = new Dog();
```

We create a `Dog` object but store its address in an `Animal*` pointer.

Next:

```text
Dog* dogPtr = dynamic_cast<Dog*>(ptr);
```

C++ checks whether the object pointed to by `ptr` can safely be treated as a `Dog`.

Since the actual object is a `Dog`, the conversion succeeds.

Then:

```text
if (dogPtr != nullptr)
```

checks whether the conversion was successful.

#### What happens if the conversion fails?

Consider:

```text
Animal* ptr = new Animal();

Dog* dogPtr = dynamic_cast<Dog*>(ptr);
```

The conversion fails because the object is not a `Dog`.

For pointer casts, `dynamic_cast` returns:

```text
nullptr
```

For reference casts, it throws:

```cpp
std::bad_cast
```

#### 5.4 Important requirement of dynamic_cast

For the usual runtime-checked downcasting examples, the base class must be polymorphic.

A class becomes polymorphic when it declares or inherits at least one virtual function.

Example:

```cpp
class Animal {
public:
    virtual void sound() {}
};
```

Without a virtual function, this class is not polymorphic, and a runtime-checked downcast using `dynamic_cast` will not compile.

### 6. Virtual Functions vs RTTI

These concepts are related, but they serve different purposes.

| Feature                   | Virtual functions           | RTTI                                              |
| ------------------------- | --------------------------- | ------------------------------------------------- |
| Purpose                   | Enable runtime polymorphism | Identify/check runtime types                      |
| Main mechanism            | Virtual dispatch            | Type information                                  |
| Main keywords             | `virtual`, `override`       | `typeid`, `dynamic_cast`                          |
| Common usage              | Call derived-class behavior | Type inspection and safe casting                  |
| Requires polymorphic base | For runtime dispatch        | For dynamic-type inspection and usual downcasting |

#### Simple way to remember

- Virtual functions: What should this object do?
- RTTI: What type of object is this?

### 7. Practical Applications of Virtual Functions

Virtual functions are widely used in software development.

#### 7.1 Graphics systems

Imagine a graphics application that supports different shapes.

```cpp
class Shape {
public:
    virtual void draw() = 0;
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle";
    }
};

class Rectangle : public Shape {
public:
    void draw() override {
        cout << "Drawing Rectangle";
    }
};
```

Here, `draw()` is a pure virtual function.

Different shape classes provide their own implementation.

The application can work with all shapes through a common interface.

#### 7.2 Game development

A game may contain:

- Player
- Enemy
- NPC
- Boss

Each entity may have a different behavior.

For example:

```cpp
class Character {
public:
    virtual ~Character() = default; // Needed if a Character* is later deleted
    virtual void attack() {
        cout << "Character attacks";
    }
};

class Warrior : public Character {
public:
    void attack() override {
        cout << "Warrior uses sword";
    }
};

class Archer : public Character {
public:
    void attack() override {
        cout << "Archer shoots arrow";
    }
};
```

A game engine can call:

```text
Character* character = new Warrior();

character->attack();
```

The correct behavior is selected at runtime.

#### 7.3 Plugin architectures

Suppose an application supports different plugins.

Each plugin implements a common interface:

```cpp
class Plugin {
public:
    virtual void execute() = 0;
};
```

Different developers can implement different plugins without changing the main application logic.

This improves extensibility and maintainability.

## Note 14. Pure Virtual Functions, Interfaces, and Multiple Inheritance

*Original label: 15. Pure Virtual Functions, Interface Design, and Multiple Inheritance in C++.*

### 1. Introduction

In Object-Oriented Programming (OOP), software is organized around objects and classes.

As software systems become larger, we need ways to ensure that different classes follow a consistent structure while still allowing them to implement their own behavior.

Three important concepts help us achieve this:

1. Abstract classes
2. Pure virtual functions
3. Multiple inheritance and interfaces

They allow programmers to create flexible, reusable, and maintainable software.

**Real-world example:**

Imagine a payment system supporting:

- Credit card payments
- PayPal payments
- Bank transfers

Every payment method should have a `pay()` function, but each method performs the payment differently.

Instead of implementing completely unrelated classes, we can define a common interface that every payment method must follow.

### 2. Abstract Classes in C++

#### 2.1 What is an abstract class?

An abstract class is a class that cannot be used to create objects directly.

> **Fix suggestion:** A polymorphic base, including an abstract interface, should have a virtual destructor if derived objects are destroyed through a base pointer. `virtual ~Animal() = default;` is enough when the base has nothing else to release.

It acts as a blueprint for other classes.

An abstract class defines:

- What functionality derived classes must provide.
- Common properties and methods.
- A consistent structure for related classes.

However, it does not necessarily implement every function itself.

##### Example

```cpp
class Animal {
public:
    virtual void makeSound() = 0;
};
```

Here:

- `Animal` is an abstract class.
- `makeSound()` is a pure virtual function.
- We cannot directly create an object of `Animal`.

For example:

```cpp
Animal a;  // ERROR
```

Why?

Because `Animal` contains a pure virtual function that has no implementation in the class.

#### 2.2 Characteristics of abstract classes

| Characteristic                    | Explanation                             |
| --------------------------------- | --------------------------------------- |
| Cannot be instantiated            | Cannot directly create objects          |
| Acts as a blueprint               | Defines a common structure              |
| Supports inheritance              | Other classes inherit from it           |
| Can contain data members          | Can store variables                     |
| Can contain constructors          | Can initialize shared data              |
| Can contain implemented functions | Not every function must be pure virtual |

**Important:** A class becomes abstract if it has at least one pure virtual function that remains unimplemented.

### 3. Pure Virtual Functions

#### 3.1 What is a pure virtual function?

A pure virtual function is a virtual function declared in a base class with `= 0`.

It tells the compiler that derived classes must provide an implementation before they can become concrete classes.

##### Syntax

```cpp
virtual return_type functionName(parameters) = 0;
```

Example:

```cpp
class AbstractLogger {
public:
    virtual void log(const std::string& message) = 0;
};
```

Let's understand each component:

| Component            | Meaning                                                 |
| -------------------- | ------------------------------------------------------- |
| `virtual`            | Enables runtime polymorphism                            |
| `void`               | Function returns nothing                                |
| `log`                | Function name                                           |
| `const std::string&` | Receives a string without modifying it or making a copy |
| `= 0`                | Declares a pure virtual function                        |

#### 3.2 Why do we need pure virtual functions?

Suppose we are developing a system with three types of animals:

- Dog
- Cat
- Cow

All animals make sounds, but their sounds are different.

We want every animal class to implement `makeSound()`.

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void makeSound() = 0;
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    void makeSound() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Dog d;
    Cat c;

    d.makeSound();
    c.makeSound();

    return 0;
}
```

**Output:**

```text
Dog barks
Cat meows
```

##### Explanation

1. `Animal` defines the required function.
2. `Dog` inherits from `Animal`.
3. `Cat` also inherits from `Animal`.
4. Both derived classes implement `makeSound()`.
5. Each class provides its own behavior.

This ensures consistency without forcing all animals to make the same sound.

#### 3.3 What happens if a derived class does not implement the function?

Consider:

```cpp
class Animal {
public:
    virtual void makeSound() = 0;
};

class Dog : public Animal {
};
```

Now:

```cpp
Dog d;  // ERROR
```

Why?

Because `Dog` has inherited the pure virtual function but has not implemented it.

Therefore, `Dog` is also an abstract class.

**Important rule:**

A derived class must implement all inherited pure virtual functions to become a concrete class.

### 4. Interface Design Principles

#### 4.1 What is an interface?

An interface defines what a class must be able to do without specifying exactly how it should do it.

In C++, interfaces are commonly implemented using abstract classes containing pure virtual functions.

For example:

A printer interface might require a `print()` function.

However, it does not specify whether the printer uses:

- Inkjet technology
- Laser technology
- Wireless printing
- USB printing

Each implementation can decide how to perform the operation.

#### 4.2 Why are interfaces important?

Interfaces provide several benefits.

##### A. Simplicity

An interface should contain only the functions necessary for its purpose.

##### B. Cohesion

Functions inside an interface should be related to a single responsibility.

For example, a printing interface should focus on printing rather than database management.

##### C. Separation of concerns

An interface separates what a class does from how it does it.

This makes it easier to change implementations without changing the overall design.

#### 4.3 Example: Printer and Scanner interfaces

Consider a machine that can print and scan documents.

Instead of putting everything into one large interface, we create two separate interfaces.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Printer {
public:
    virtual void print(const string& document) = 0;
};

class Scanner {
public:
    virtual void scan(string& document) = 0;
};
```

Now we can create different devices.

```cpp
class SimplePrinter : public Printer {
public:
    void print(const string& document) override {
        cout << "Printing: " << document << endl;
    }
};

class OfficeMachine : public Printer, public Scanner {
public:
    void print(const string& document) override {
        cout << "Printing: " << document << endl;
    }

    void scan(string& document) override {
        document = "Scanned: " + document;
    }
};
```

##### Why is this design better?

A simple printer only needs printing functionality.

It does not need to implement scanning functionality.

An office machine can implement both.

This follows the Interface Segregation Principle (ISP).

**Main idea:** Classes should not be forced to implement functions they do not need.

### 5. Multiple Inheritance in C++

#### 5.1 What is multiple inheritance?

Multiple inheritance is an OOP feature that allows one derived class to inherit from multiple base classes.

##### Syntax

```cpp
class Derived : public Base1, public Base2 {
    // Class members
};
```

This means that `Derived` inherits functionality from both `Base1` and `Base2`.

##### Example

Imagine a smartphone that has both camera and music-player functionality.

```cpp
#include <iostream>
using namespace std;

class Camera {
public:
    void takePhoto() {
        cout << "Taking a photo" << endl;
    }
};

class MusicPlayer {
public:
    void playMusic() {
        cout << "Playing music" << endl;
    }
};

class Smartphone : public Camera, public MusicPlayer {
};

int main() {
    Smartphone phone;

    phone.takePhoto();
    phone.playMusic();

    return 0;
}
```

**Output:**

```text
Taking a photo
Playing music
```

##### Explanation

- `Camera` provides camera functionality.
- `MusicPlayer` provides music functionality.
- `Smartphone` inherits from both.
- Therefore, `Smartphone` can use functions from both parent classes.

#### 5.2 Advantages of multiple inheritance

1. Code reuse: Reuse functionality from multiple classes.
2. Modularity: Divide functionality into separate classes.
3. Flexibility: Combine different capabilities.
4. Interface implementation: A class can implement multiple interfaces.

#### 5.3 Disadvantages of multiple inheritance

1. Increased complexity.
2. Potential ambiguity between inherited functions.
3. Duplicate base-class members.
4. More complicated object construction and destruction.

One of the most important problems associated with multiple inheritance is the diamond problem.

### 6. The Diamond Problem

#### 6.1 What is the diamond problem?

The diamond problem occurs when:

1. Two classes inherit from the same base class.
2. Another class inherits from both of those classes.
3. The final class receives multiple copies of the shared base class.

Consider this inheritance structure:

##### Diamond inheritance structure

```mermaid
flowchart TD
    A["Class A"]
    B["Class B"]
    C["Class C"]
    D["Class D"]

    A --- B
    A --- C
    B --- D
    C --- D

    style A fill:#e4e9f7,stroke:none,color:#111
    style B fill:#e1efea,stroke:none,color:#111
    style C fill:#e1efea,stroke:none,color:#111
    style D fill:#f6ebdf,stroke:none,color:#111
```

The inheritance relationship is:

- B inherits from A.
- C inherits from A.
- D inherits from B and C.

Without virtual inheritance, D contains two separate A subobjects.

#### 6.2 Example without virtual inheritance

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void showMessage() {
        cout << "Hello from A" << endl;
    }
};

class B : public A {
};

class C : public A {
};

class D : public B, public C {
};

int main() {
    D obj;

    // obj.showMessage(); // ERROR: ambiguous

    return 0;
}
```

Why does this create an error?

Because the compiler finds two possible versions of `showMessage()`:

- One inherited through B.
- One inherited through C.

It cannot determine which one should be called.

We can visualize the problem:

##### Object D without virtual inheritance

```mermaid
flowchart TD
    B["B"] --> A1["A copy 1"]
    C["C"] --> A2["A copy 2"]

    style B fill:#e1efea,stroke:none,color:#111
    style C fill:#e1efea,stroke:none,color:#111
    style A1 fill:#e4e9f7,stroke:none,color:#111
    style A2 fill:#e4e9f7,stroke:none,color:#111
```

*Two separate A subobjects exist inside D.*

### 7. Virtual Inheritance

#### 7.1 What is virtual inheritance?

Virtual inheritance solves the duplicate shared-base-class problem in diamond inheritance.

It ensures that the final derived class contains only one shared base-class subobject.

##### Syntax

```cpp
class B : virtual public A {
};

class C : virtual public A {
};
```

Notice the keyword `virtual`.

#### 7.2 Example: Solving the diamond problem

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void showMessage() {
        cout << "Hello from A" << endl;
    }
};

class B : virtual public A {
};

class C : virtual public A {
};

class D : public B, public C {
};

int main() {
    D obj;

    obj.showMessage();

    return 0;
}
```

**Output:**

```text
Hello from A
```

##### Explanation

1. B virtually inherits from A.
2. C virtually inherits from A.
3. D inherits from B and C.
4. Both inheritance paths share one A subobject.
5. Therefore, `obj.showMessage()` is no longer ambiguous.

##### Object D with virtual inheritance

```mermaid
flowchart TD
    A["One A"] --- B["B"]
    A --- C["C"]
    B --- D["D"]
    C --- D

    style A fill:#e4e9f7,stroke:none,color:#111
    style B fill:#e1efea,stroke:none,color:#111
    style C fill:#e1efea,stroke:none,color:#111
    style D fill:#f6ebdf,stroke:none,color:#111
```

*Both paths share the same A subobject.*

**Important distinction:**

- `virtual` in a virtual function supports runtime polymorphism.
- `virtual` in inheritance supports shared base-class inheritance.

They are related C++ features, but they solve different problems.

### 8. Combining Abstract Classes and Multiple Inheritance

One of the most powerful applications of these concepts is implementing multiple interfaces in a single class.

A class can inherit from several abstract classes and implement all their pure virtual functions.

#### Example: Logger and Formatter

Suppose we are developing a logging system.

We want two independent functionalities:

1. Logging messages.
2. Formatting messages.

We can define two abstract classes.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Logger {
public:
    virtual void log(const string& message) = 0;
};

class Formatter {
public:
    virtual string format(const string& message) = 0;
};
```

Now create a class that inherits from both.

```cpp
class LogFormatter : public Logger, public Formatter {
public:

    void log(const string& message) override {
        cout << format(message) << endl;
    }

    string format(const string& message) override {
        return "Formatted: " + message;
    }
};
```

##### Main function

```cpp
int main() {

    LogFormatter logger;

    logger.log("System started");

    return 0;
}
```

**Output:**

```text
Formatted: System started
```

##### Understanding the implementation

| Class        | Responsibility                   |
| ------------ | -------------------------------- |
| Logger       | Defines logging functionality    |
| Formatter    | Defines formatting functionality |
| LogFormatter | Implements both functionalities  |

The class `LogFormatter` must implement both pure virtual functions.

If it implements only one, it remains abstract.

##### Why is this design useful?

Imagine later that we want:

- JSON formatting.
- XML formatting.
- Console logging.
- File logging.

We can create different implementations without changing the original interfaces.

This is an important application of modular software architecture.

### 9. Open/Closed Principle

The Open/Closed Principle is one of the five SOLID design principles.

It states:

> Software entities should be open for extension but closed for modification.

In simpler words:

- We should be able to add new functionality.
- We should avoid repeatedly modifying existing, working code.

##### Example

Consider a payment-processing application.

Instead of writing separate conditional logic for every payment type, define a common interface.

```cpp
#include <iostream>
using namespace std;

class Payment {
public:
    virtual void pay(double amount) = 0;
};

class CreditCard : public Payment {
public:
    void pay(double amount) override {
        cout << "Paid by card: " << amount << endl;
    }
};

class PayPal : public Payment {
public:
    void pay(double amount) override {
        cout << "Paid by PayPal: " << amount << endl;
    }
};
```

Now add another payment method:

```cpp
class BankTransfer : public Payment {
public:
    void pay(double amount) override {
        cout << "Paid by bank transfer: "
            << amount << endl;
    }
};
```

We extended the system by adding a new class without modifying the original `Payment` interface or existing payment classes.

### 10. Important C++ Concepts to Remember

| Concept               | Meaning                                                           |
| --------------------- | ----------------------------------------------------------------- |
| Abstract class        | A class that cannot be instantiated                               |
| Pure virtual function | A virtual function declared with `= 0`                            |
| Interface             | A contract describing required functionality                      |
| Derived class         | A class that inherits from another class                          |
| Multiple inheritance  | Inheriting from multiple base classes                             |
| Virtual inheritance   | Sharing one common base-class subobject                           |
| Diamond problem       | Ambiguity and duplication caused by diamond inheritance           |
| `override`            | Indicates that a function overrides a virtual base-class function |
| Runtime polymorphism  | Selecting overridden behavior at runtime                          |

## Note 15. Exception Handling and Custom Exceptions

*Original label: 16. Exception Mechanisms, Try-Catch Implementation, and Custom Exception Design in C++.*

### 1. Introduction to Exception Handling

Exception handling is a mechanism in C++ that allows a program to detect, report, and handle runtime errors without abruptly terminating the program.

During program execution, unexpected situations may occur, such as:

- Division by zero.
- Attempting to open a file that does not exist.
- Accessing unavailable resources.
- Invalid user input.
- Memory allocation failure.
- Network or database connection failure.

Without proper error handling, these situations can cause a program to crash or behave unpredictably.

**Exception handling separates error-handling logic from the normal program logic.**

#### Example: Without Exception Handling

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int b = 0;

    int result = a / b;

    cout << "Result: " << result << endl;

    return 0;
}
```

This program attempts to divide an integer by zero, which results in undefined behavior in C++. Integer division by zero does not throw a C++ exception by itself. The next example throws a string on purpose so `catch` has something to handle.

A better approach is to detect the invalid operation and handle it appropriately.

#### Example: With Exception Handling

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int b = 0;

    try {
        if (b == 0) {
            throw "Division by zero!";
        }

        cout << a / b << endl;
    }
    catch (const char* message) {
        cout << "Error: " << message << endl;
    }

    cout << "Program continues..." << endl;

    return 0;
}
```

**Output:**

```text
Error: Division by zero!
Program continues...
```

The program catches the error and continues executing statements after the exception-handling structure.

### 2. Why Do We Need Exception Handling?

In C++, there are several approaches to handling errors.

#### 2.1 Traditional Error Handling

Traditional error handling often uses:

- Return codes.
- Global error flags.
- Conditional statements.
- Special error values.

Example:

```cpp
#include <iostream>
using namespace std;

int divide(int a, int b) {
    if (b == 0) {
        return -1;
    }

    return a / b;
}

int main() {
    int result = divide(10, 0);

    if (result == -1) {
        cout << "Error: Division by zero";
    }
    else {
        cout << "Result: " << result;
    }

    return 0;
}
```

**Problem:**

The value `-1` is being used to indicate an error. However, this approach can become problematic when legitimate results overlap with error values.

It also requires the caller to remember to check every return value.

#### 2.2 Exception-Based Error Handling

C++ provides three primary keywords:

| Keyword | Purpose                                                  |
| ------- | -------------------------------------------------------- |
| `try`   | Defines a block containing potentially problematic code. |
| `throw` | Signals an exception.                                    |
| `catch` | Handles an exception.                                    |

Example:

```cpp
try {
    throw 404;
}
catch (int errorCode) {
    cout << "Error code: " << errorCode;
}
```

**Advantages:**

1. Separates normal logic from error-handling logic.
2. Makes programs easier to maintain.
3. Supports error propagation between functions.
4. Allows different types of errors to be handled differently.
5. Helps build more reliable applications.

### 3. Understanding C++ Exceptions

An exception is an object or value that represents an abnormal condition during program execution.

When an exception occurs, C++ transfers control from the normal execution path to an appropriate exception handler.

The exception-handling process involves three main operations:

1. Exception generation.
2. Exception propagation.
3. Exception handling.

#### Example

```cpp
#include <iostream>
using namespace std;

int main() {

    try {
        cout << "Inside try block" << endl;

        throw 100;

        cout << "This statement will not execute" << endl;
    }
    catch (int error) {
        cout << "Exception caught: " << error << endl;
    }

    cout << "Program continues" << endl;

    return 0;
}
```

**Output:**

```bash
Inside try block
Exception caught: 100
Program continues
```

Notice that after `throw 100`, the remaining statements in the `try` block are skipped.

### 4. Try-Catch Implementation

The `try-catch` structure is the foundation of exception handling in C++.

#### 4.1 General Syntax

```cpp
try {
    // Code that may generate an exception

    throw exception;
}
catch (exception_type variable) {
    // Handle the exception
}
```

#### 4.2 Understanding the Try Block

The `try` block contains code that might produce an exception.

Example:

```cpp
try {
    int age = -5;

    if (age < 0) {
        throw age;
    }
}
```

If the condition is true, an exception is generated.

#### 4.3 Understanding the Throw Statement

The `throw` keyword is used to generate an exception.

Syntax:

```cpp
throw expression;
```

C++ allows different types of values to be thrown.

Examples:

```cpp
throw 100;                  // Integer
throw 3.14;                 // Double
throw 'A';                  // Character
throw "Something went wrong"; // String literal
```

In production code, exception objects and standard exception classes are generally preferred over throwing primitive values.

#### 4.4 Understanding the Catch Block

The `catch` block receives and handles an exception.

Example:

```cpp
try {
    throw 10;
}
catch (int x) {
    cout << "Caught integer: " << x;
}
```

The catch parameter must be compatible with the thrown exception type.

### 5. Multiple Catch Blocks

A single `try` block can have multiple `catch` blocks.

This allows different exceptions to be handled separately.

#### Example

```cpp
#include <iostream>
using namespace std;

int main() {

    try {
        int choice = 2;

        if (choice == 1) {
            throw 100;
        }
        else if (choice == 2) {
            throw 3.14;
        }
        else {
            throw 'A';
        }
    }

    catch (int x) {
        cout << "Integer exception: " << x << endl;
    }

    catch (double x) {
        cout << "Double exception: " << x << endl;
    }

    catch (char x) {
        cout << "Character exception: " << x << endl;
    }

    return 0;
}
```

**Output:**

```text
Double exception: 3.14
```

#### Important Rules

- Only the first matching `catch` block executes.
- A `catch` block must immediately follow its associated `try` block.
- Multiple catch blocks can handle different exception types.
- Catching exceptions by reference is generally preferable for class-type exceptions.

### 6. Catch-All Exception Handler

C++ provides a special catch-all handler:

```cpp
catch (...) {
    // Handle any exception
}
```

The ellipsis (`...`) means that the handler can catch any exception type.

#### Example

```cpp
#include <iostream>
using namespace std;

int main() {

    try {
        throw 3.14;
    }

    catch (int x) {
        cout << "Integer exception" << endl;
    }

    catch (...) {
        cout << "An unknown exception occurred" << endl;
    }

    return 0;
}
```

**Output:**

```text
An unknown exception occurred
```

#### When Should We Use catch (...)?

Use it when you need a final fallback handler for exceptions that are not handled by more specific handlers.

**Important:** Place the catch-all handler after specific handlers.

### 7. What Happens During Exception Handling?

C++ follows a specific process when an exception occurs.

#### Step 1: Exception Occurrence

An error condition is detected.

Example:

```cpp
throw 100;
```

The `throw` statement generates an exception.

#### Step 2: Stack Unwinding

C++ searches for a matching exception handler.

During this process, local objects in functions that are exited are destroyed automatically.

This process is called **stack unwinding**.

#### Step 3: Catch Execution

When a matching `catch` block is found, its code executes.

#### Step 4: Program Continuation

After the catch block completes, execution continues after the entire try-catch structure.

#### Example: Stack Unwinding

```cpp
#include <iostream>
using namespace std;

class Test {
public:
    Test() {
        cout << "Constructor called" << endl;
    }

    ~Test() {
        cout << "Destructor called" << endl;
    }
};

int main() {

    try {
        Test obj;

        cout << "Inside try block" << endl;

        throw 10;
    }

    catch (int x) {
        cout << "Exception caught: " << x << endl;
    }

    return 0;
}
```

**Output:**

```text
Constructor called
Inside try block
Destructor called
Exception caught: 10
```

Notice that the destructor executes before the catch block.

This is an important feature of C++ exception handling.

### 8. Custom Exception Design

C++ provides several built-in exception classes. However, sometimes an application requires more specific error descriptions.

In such situations, we can create custom exception classes.

A custom exception is a programmer-defined class that represents a particular type of error.

#### Why Create Custom Exceptions?

Suppose you are developing a banking application.

Possible errors include:

- Insufficient balance.
- Invalid account number.
- Unauthorized transaction.
- Invalid withdrawal amount.

Using a generic error message such as `"Something went wrong"` does not provide enough information.

Custom exceptions allow us to communicate the exact reason for failure.

### 8.1 Creating a Custom Exception Class

A common approach is to inherit from `std::exception`.

The `std::exception` class provides a virtual function called `what()`.

We can override this function to provide our own error message.

#### Example

```cpp
#include <iostream>
#include <exception>
using namespace std;

class MyException : public exception {

public:

    const char* what() const noexcept override {
        return "Custom Exception Occurred!";
    }
};

int main() {

    try {
        throw MyException();
    }

    catch (const MyException& e) {
        cout << "Error: " << e.what() << endl;
    }

    return 0;
}
```

**Output:**

```text
Error: Custom Exception Occurred!
```

#### Explanation

- `MyException` inherits from `std::exception`.
- `what()` overrides the base class function.
- `const char*` represents a pointer to a character string.
- `noexcept` indicates that the function promises not to throw exceptions.
- `override` ensures that the function correctly overrides a virtual function.
- `e.what()` retrieves the error message.

### 8.2 Custom Exception with a Dynamic Error Message

We can also design custom exceptions that store error messages.

#### Example: File IOException

```cpp
#include <iostream>
#include <exception>
#include <string>
using namespace std;

class FileIOException : public exception {

private:
    string message;

public:

    explicit FileIOException(const string& msg)
        : message("File IO Exception: " + msg) {}

    const char* what() const noexcept override {
        return message.c_str();
    }
};

int main() {

    try {
        throw FileIOException("File not found");
    }

    catch (const FileIOException& e) {
        cout << e.what() << endl;
    }

    return 0;
}
```

**Output:**

```text
File IO Exception: File not found
```

#### Explanation

The class contains:

1. A private string variable called `message`.
2. A constructor that initializes the error message.
3. A `what()` function that returns the stored message.

The `c_str()` function converts a C++ string into a null-terminated character sequence.

This design is useful when exception messages need to contain additional information.

### 9. Standard Exception Classes in C++

C++ provides a collection of standard exception classes through its standard library.

Some commonly used classes include:

| Exception               | Meaning                                             |
| ----------------------- | --------------------------------------------------- |
| `std::exception`        | General base class for standard exceptions.         |
| `std::runtime_error`    | Error detected during program execution.            |
| `std::logic_error`      | Error associated with program logic.                |
| `std::invalid_argument` | Invalid argument supplied to a function.            |
| `std::out_of_range`     | Attempt to access an element outside a valid range. |
| `std::bad_alloc`        | Memory allocation failure.                          |
| `std::overflow_error`   | Arithmetic overflow condition.                      |

#### Example: std::runtime_error

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

int main() {

    try {
        throw runtime_error("Runtime error occurred!");
    }

    catch (const runtime_error& e) {
        cout << e.what() << endl;
    }

    return 0;
}
```

**Output:**

```text
Runtime error occurred!
```

#### Example: std::invalid_argument

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

void setAge(int age) {

    if (age < 0) {
        throw invalid_argument("Age cannot be negative");
    }

    cout << "Age: " << age << endl;
}

int main() {

    try {
        setAge(-10);
    }

    catch (const invalid_argument& e) {
        cout << "Error: " << e.what() << endl;
    }

    return 0;
}
```

**Output:**

```text
Error: Age cannot be negative
```

### 10. Exception Propagation

Exception propagation refers to the process of transferring an exception from the function where it occurs to another function that can handle it.

An exception does not necessarily need to be handled in the same function where it is generated.

If a function cannot handle an exception, it can propagate to its caller.

#### Example

```cpp
#include <iostream>
using namespace std;

void functionC() {
    throw 100;
}

void functionB() {
    functionC();
}

void functionA() {
    functionB();
}

int main() {

    try {
        functionA();
    }

    catch (int x) {
        cout << "Exception caught in main: " << x << endl;
    }

    return 0;
}
```

**Output:**

```text
Exception caught in main: 100
```

#### Understanding the Flow

```mermaid
flowchart TD
    main["main()"] --> functionA["functionA()"]
    functionA --> functionB["functionB()"]
    functionB --> functionC["functionC()"]
    functionC --> thrown["throw 100"]
    thrown --> unwind["Exception propagates backward through the call stack"]
    unwind --> caught["main() catches exception"]
```

This technique is useful in large applications where low-level functions should not necessarily decide how the entire application handles errors.

### 11. Exception Handling Strategies

In professional software development, exception handling should be organized into different layers.

### 11.1 Low-Level Handling

Low-level functions handle problems close to where they occur.

Example:

A file-reading function detects that a file cannot be opened.

It can throw a `FileIOException`.

### 11.2 Mid-Level Handling

Mid-level functions can catch exceptions, add context, log information, or rethrow them.

Example:

A document-processing system catches a file exception and adds the document name before propagating the error.

### 11.3 High-Level Handling

High-level functions handle errors that affect the overall application.

Example:

The main application catches an exception and displays a meaningful message to the user.

#### General Architecture

```mermaid
flowchart TD
    UI["User Interface"]
    APP["Application Layer"]
    BL["Business Logic Layer"]
    FDL["File / Database Layer"]
    EG["Exception Generated"]
    EP["Exception Propagated"]
    H["Appropriate Layer Handles It"]

    UI --> APP --> BL --> FDL --> EG --> EP --> H

```

---

### 12. Exception Safety Guarantees

Exception safety describes how well a program maintains its correctness and resource integrity when an exception occurs.

C++ commonly discusses three important exception safety guarantees.

### 12.1 Basic Guarantee

The basic guarantee ensures that:

- The program remains in a valid state.
- Resources are not leaked.
- Objects maintain their invariants.
- The program can continue operating, although its state may have changed.

Example:

Suppose a banking transaction fails halfway through. The account objects should still remain valid, even if the transaction has not been completed.

### 12.2 Strong Guarantee

The strong guarantee ensures that an operation either:

- Completes successfully, or
- Has no observable effect if it fails.

This is often described as the commit-or-rollback principle.

#### Example: Strong Guarantee Concept

```cpp
#include <iostream>
#include <vector>
#include <stdexcept>
using namespace std;

void addElement(vector<int>& numbers, int value) {

    vector<int> temporary = numbers;

    temporary.push_back(value);

    // Commit only after successful modification.
    numbers.swap(temporary);
}

int main() {

    vector<int> numbers = {10, 20, 30};

    addElement(numbers, 40);

    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

**Output:**

```text
10 20 30 40
```

The original vector is modified only after the temporary copy has been successfully updated.

### 12.3 No-Throw Guarantee

The no-throw guarantee means that a function promises not to allow exceptions to escape.

This is particularly important for destructors.

Example:

```cpp
class Example {

public:

    ~Example() noexcept {
        // Release resources safely.
    }
};
```

A destructor should generally not throw exceptions, particularly during stack unwinding.

#### Comparison

| Guarantee | Meaning                                       |
| --------- | --------------------------------------------- |
| Basic     | Object remains valid; no resource leaks.      |
| Strong    | Failure leaves the original state unchanged.  |
| No-throw  | Function does not allow exceptions to escape. |

---

### 13. Best Practices for Exception Handling

The following practices help create reliable C++ applications.

#### 1. Use Specific Exception Types

Prefer:

```cpp
throw runtime_error("Database connection failed");
```

Instead of:

```cpp
throw "Error";
```

Specific exception types make debugging and handling easier.

#### 2. Catch Exceptions by Const Reference

Prefer:

```cpp
catch (const exception& e) {
    cout << e.what();
}
```

This avoids unnecessary copying and object slicing.

#### 3. Avoid Empty Catch Blocks

Bad practice:

```cpp
catch (...) {
}
```

Silently ignoring exceptions can hide serious problems.

#### 4. Do Not Use Exceptions for Normal Program Flow

Exceptions should represent exceptional conditions, not ordinary decisions.

#### 5. Use RAII

Resource Acquisition Is Initialization (RAII) is a C++ technique that ties resource management to object lifetimes.

It helps ensure that resources are automatically released when objects are destroyed, including during exception handling.

#### 6. Keep Exception Messages Meaningful

Prefer:

```text
File IO Exception: configuration.txt could not be opened.
```

Instead of:

```text
Error occurred.
```

#### 7. Avoid Throwing Exceptions from Destructors

Throwing exceptions from destructors during stack unwinding can cause program termination.

#### 8. Catch at the Appropriate Level

A low-level function should generally report an error, while an application-level component decides how to communicate that error to the user.

### 14. Complete Practical Example: Banking System

The following example combines exception handling, custom exception classes, and object-oriented programming.

```cpp
#include <iostream>
#include <stdexcept>
#include <string>
using namespace std;

class InsufficientBalance : public exception {

public:

    const char* what() const noexcept override {
        return "Insufficient account balance!";
    }
};

class BankAccount {

private:
    double balance;

public:

    BankAccount(double initialBalance) {
        if (initialBalance < 0) {
            throw invalid_argument("Initial balance cannot be negative");
        }

        balance = initialBalance;
    }

    void withdraw(double amount) {

        if (amount <= 0) {
            throw invalid_argument("Invalid withdrawal amount");
        }

        if (amount > balance) {
            throw InsufficientBalance();
        }

        balance -= amount;

        cout << "Withdrawal successful!" << endl;
    }

    void displayBalance() const {
        cout << "Current balance: " << balance << endl;
    }
};

int main() {

    try {

        BankAccount account(1000);

        account.displayBalance();

        account.withdraw(1500);

        account.displayBalance();
    }

    catch (const InsufficientBalance& e) {
        cout << "Error: " << e.what() << endl;
    }

    catch (const invalid_argument& e) {
        cout << "Invalid Input: " << e.what() << endl;
    }

    catch (const exception& e) {
        cout << "General Error: " << e.what() << endl;
    }

    return 0;
}
```

**Output:**

```text
Current balance: 1000
Error: Insufficient account balance!
```

#### Concepts Demonstrated

1. Class creation and encapsulation.
2. Custom exception inheritance.
3. Standard exception handling.
4. Multiple catch blocks.
5. Exception propagation.
6. Input validation.
7. Error reporting.

## Note 16. Debugging, Testing, and Testable Design

*Original label: 17. Debugging Tools, Testing Frameworks, and Testable Code Design.*

### 1. Debugging Tools in C++

Debugging tools let you inspect program behavior step-by-step to find root causes rather than guessing.

| Tool | Primary Purpose | How to Use |
| --- | --- | --- |
| **GDB (GNU Debugger)** | Interactive stepping, breakpoints, and variable inspection | `gdb ./executable` then `break file.cpp:line` |
| **Valgrind** | Detecting memory leaks and invalid memory access | `valgrind --leak-check=full ./your_program` |
| **Visual Studio Debugger** | GUI debugging on Windows (breakpoints, watches, call stack) | Click the margin next to a line number to set a red-dot breakpoint |

#### Example: Setting a Breakpoint in GDB

```cpp
int main() {
    int a = 5, b = 0;
    // Set breakpoint here before the division
    int c = a / b; // Critical division-by-zero error
    return 0;
}

```

```bash
# In terminal (compile with -g for debug symbols)
g++ -g main.cpp -o main
gdb ./main
(gdb) break main.cpp:4
(gdb) run
(gdb) print b   # Inspect b -> 0

> **Clarification:** Integer division by zero is undefined behavior, so the process may die before you can inspect it. Put the breakpoint on the division line and print `b` before the instruction runs. The line number in `break main.cpp:4` only matches if `int c = a / b;` is line 4 of that file.

```

#### Best Practices to Maximize Debugging

* **Set strategic breakpoints** at risky or erratic code segments rather than stepping through everything.
* **Inspect variables** regularly at breakpoints to catch bad state early.
* **Use the call stack** to trace how execution moved from the symptom back to the root cause.

---

### 2. Testing Frameworks in C++

Testing verifies that individual components behave reliably across expected and edge-case scenarios before production.

#### Catch2

Known for concise, readable syntax for unit tests:

```cpp
#define CATCH_CONFIG_MAIN
#include "catch.hpp"

TEST_CASE("Factorials are computed", "[factorial]") {
    REQUIRE(factorial(0) == 1);
    REQUIRE(factorial(5) == 120);
}

```

> **Clarification:** This is Catch2 version 2 (`catch.hpp` and `CATCH_CONFIG_MAIN`). Catch2 version 3 includes `<catch2/catch_test_macros.hpp>` and supplies `main` from a separate file. `factorial` has to be declared before this test; the snippet does not define it.

#### Google Test (GTest)

A robust framework offering rich assertions, test organization, and detailed reports:

```cpp
#include <gtest/gtest.h>

TEST(FactorialTest, HandlesZeroInput) {
    EXPECT_EQ(factorial(0), 1);
}

```

---

### 3. Designing Testable Code

Write code so pieces can be verified in isolation without spinning up the entire application.

* **Separation of Concerns:** Give each class or function a single, focused responsibility so it can be tested independently.
* **Encapsulate Logic:** Break complex operations into smaller, targeted methods.
* **Dependency Injection (DI):** Pass dependencies in from the outside so tests can swap real implementations for stubs or mocks.

#### Example: Dependency Injection with Mock vs. Real Service

```cpp
class Service {
public:
    virtual ~Service() = default;
    virtual void execute() = 0;
};

class RealService : public Service {
public:
    void execute() override {
        // Real production logic (e.g., network/DB call)
    }
};

class MockService : public Service {
public:
    bool wasCalled = false;
    void execute() override {
        wasCalled = true; // Lightweight fake for testing
    }
};

```

---

### 4. Measuring Code Coverage

* **Quantify coverage:** Use tools like **gcov** to see which lines/branches are exercised by your tests and where blind spots remain.
* **Optimize the test suite:** Remove redundant tests and focus effort on critical execution paths.
