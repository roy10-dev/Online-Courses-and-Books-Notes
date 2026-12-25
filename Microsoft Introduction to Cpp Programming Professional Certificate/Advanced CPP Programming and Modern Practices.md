# Advanced C++ Programming and Modern Practices

**Course notes from:** [Coursera — Advanced C++ Modern Practices](https://www.coursera.org/learn/advanced-c-plus-plus-modern-practices/)

---

## Contents

- [Note 1: Generic Programming with Templates in C++](#note-1-generic-programming-with-templates-in-c)
  - [1. Why do we need templates?](#1-why-do-we-need-templates)
  - [2. Function templates](#2-function-templates)
  - [3. Multiple template parameters](#3-multiple-template-parameters)
  - [4. Class templates](#4-class-templates)
  - [5. Template specialization](#5-template-specialization)
  - [6. Non-type template parameters](#6-non-type-template-parameters)
  - [7. Templates and the C++ STL](#7-templates-and-the-c-stl)
  - [8. `typename` vs `class` in templates](#8-typename-vs-class-in-templates)
  - [9. Important modern C++ concept: Concepts](#9-important-modern-c-concept-concepts)
  - [10. Templates vs Function Overloading](#10-templates-vs-function-overloading)
  - [11. When should you use templates?](#11-when-should-you-use-templates)
  - [12. The bigger picture: What templates teach you about programming](#12-the-bigger-picture-what-templates-teach-you-about-programming)
- [Note 2: STL Container Types, Performance Characteristics, and Selection Criteria](#note-2-stl-container-types-performance-characteristics-and-selection-criteria)
  - [1. Introduction to STL Containers](#1-introduction-to-stl-containers)
  - [2. Understanding Performance Complexity](#2-understanding-performance-complexity)
  - [3. Sequence Containers](#3-sequence-containers)
  - [4. Associative Containers](#4-associative-containers)
  - [5. Unordered Associative Containers](#5-unordered-associative-containers)
  - [6. Container Adaptors](#6-container-adaptors)
  - [7. STL Container Performance Comparison](#7-stl-container-performance-comparison)
  - [8. Selection Criteria: Choosing the Right STL Container](#8-selection-criteria-choosing-the-right-stl-container)
  - [9. Practical Container Selection Examples](#9-practical-container-selection-examples)
  - [10. Modern C++ Considerations for Container Performance](#10-modern-c-considerations-for-container-performance)
- [Note 3: STL Algorithm Categories and Modern Range Processing in C++20](#note-3-stl-algorithm-categories-and-modern-range-processing-in-c20)
  - [1. Introduction to STL Algorithms](#1-introduction-to-stl-algorithms)
  - [2. Categories of STL Algorithms](#2-categories-of-stl-algorithms)
  - [3. Non-Modifying Sequence Algorithms](#3-non-modifying-sequence-algorithms)
  - [4. Modifying Sequence Algorithms](#4-modifying-sequence-algorithms)
  - [5. Sorting and Related Algorithms](#5-sorting-and-related-algorithms)
  - [6. Introduction to Modern Range Processing in C++20](#6-introduction-to-modern-range-processing-in-c20)
  - [7. Advantages of Range-Based Algorithms](#7-advantages-of-range-based-algorithms)
  - [8. Range Adaptors and Views](#8-range-adaptors-and-views)
  - [9. Understanding `std::views::filter()`](#9-understanding-stdviewsfilter)
  - [10. Understanding `std::views::transform()`](#10-understanding-stdviewstransform)
  - [11. Combining Filter and Transform](#11-combining-filter-and-transform)
  - [12. Lazy Evaluation in Modern Ranges](#12-lazy-evaluation-in-modern-ranges)
  - [13. Practical Application: Data Processing Pipeline](#13-practical-application-data-processing-pipeline)
  - [14. Performance Implications of STL Algorithms and Ranges](#14-performance-implications-of-stl-algorithms-and-ranges)
  - [15. Important Technical Considerations](#15-important-technical-considerations)
  - [16. Complete Example: Combining Multiple STL Concepts](#16-complete-example-combining-multiple-stl-concepts)
  - [17. Key Concepts and Syntax Reference](#17-key-concepts-and-syntax-reference)
  - [18. Important Distinctions to Remember](#18-important-distinctions-to-remember)
  - [19. Final Conceptual Understanding](#19-final-conceptual-understanding)
- [Note 4: Iterator Categories, Function Objects, and Modern Range Programming in C++](#note-4-iterator-categories-function-objects-and-modern-range-programming-in-c)
  - [1. Introduction](#1-introduction)
  - [2. Understanding Iterators](#2-understanding-iterators)
  - [3. Categories of Iterators](#3-categories-of-iterators)
  - [4. Function Objects (Functors)](#4-function-objects-functors)
  - [5. Lambda Expressions](#5-lambda-expressions)
  - [6. Modern C++20 Ranges](#6-modern-c20-ranges)
  - [7. Important Range Views](#7-important-range-views)
  - [8. Integrating Iterators, Functors, and Ranges](#8-integrating-iterators-functors-and-ranges)
  - [9. Performance and Efficiency Considerations](#9-performance-and-efficiency-considerations)
  - [10. Common Mistakes and Their Solutions](#10-common-mistakes-and-their-solutions)
- [Note 5: Thread Fundamentals, Lifecycle Management, and Best Practices in C++](#note-5-thread-fundamentals-lifecycle-management-and-best-practices-in-c)
  - [1. What Are Threads and Why Do They Matter?](#1-what-are-threads-and-why-do-they-matter)
  - [2. Thread Lifecycle Management](#2-thread-lifecycle-management)
  - [3. Handling Exceptions Safely (RAII & `ThreadGuard`)](#3-handling-exceptions-safely-raii--threadguard)
  - [4. Common Threading Pitfalls & How to Fix Them](#4-common-threading-pitfalls--how-to-fix-them)
  - [Quick Cheat Sheet](#quick-cheat-sheet)
- [Note 6: Synchronization Primitives, Deadlock Prevention, and Thread-Safe Design](#note-6-synchronization-primitives-deadlock-prevention-and-thread-safe-design)
  - [1. Why Synchronization Matters: The Race Condition](#1-why-synchronization-matters-the-race-condition)
  - [2. Synchronization Primitives (The Building Blocks)](#2-synchronization-primitives-the-building-blocks)
  - [3. Deadlocks and How to Prevent Them](#3-deadlocks-and-how-to-prevent-them)
  - [4. Designing Thread-Safe Structures](#4-designing-thread-safe-structures)
- [Note 7: Asynchronous Programming, Thread Pools, and Lock-Free Programming](#note-7-asynchronous-programming-thread-pools-and-lock-free-programming)
  - [1. Asynchronous Programming (Futures & Promises)](#1-asynchronous-programming-futures--promises)
  - [2. Thread Pools](#2-thread-pools)
  - [3. Lock-Free Programming (Atomics)](#3-lock-free-programming-atomics)
  - [Quick Comparison](#quick-comparison)
- [Note 8: C++17 Features, C++20 Capabilities, and Language Evolution](#note-8-c17-features-c20-capabilities-and-language-evolution)
  - [1. Why Modern C++ Matters](#1-why-modern-c-matters)
  - [2. C++17 Features](#2-c17-features)
  - [3. C++20 Capabilities](#3-c20-capabilities)
  - [4. Language Evolution Snapshot (C++11 → C++20)](#4-language-evolution-snapshot-c11--c20)
  - [5. Quick Pitfalls & Review Checks](#5-quick-pitfalls--review-checks)
- [Note 9: Code Commenting, API Documentation, and Project Organization](#note-9-code-commenting-api-documentation-and-project-organization)
  - [1. Code Commenting](#1-code-commenting)
  - [2. API Documentation](#2-api-documentation)
  - [3. Project Organization](#3-project-organization)
- [Note 10: Memory Optimization, Algorithm Analysis, and Compiler Optimization](#note-10-memory-optimization-algorithm-analysis-and-compiler-optimization)
  - [1. Memory Optimization Techniques](#1-memory-optimization-techniques)
  - [2. Algorithm Analysis and Big O Notation](#2-algorithm-analysis-and-big-o-notation)
  - [3. Compiler Optimization Techniques and Pragma Directives](#3-compiler-optimization-techniques-and-pragma-directives)
  - [4. Pre- vs. Post-Optimization Example](#4-pre--vs-post-optimization-example)
- [Note 11: RAII Principles, Move Semantics, and Modern Design Patterns](#note-11-raii-principles-move-semantics-and-modern-design-patterns)
  - [1. RAII Principles (Resource Acquisition Is Initialization)](#1-raii-principles-resource-acquisition-is-initialization)
  - [2. Move Semantics](#2-move-semantics)
  - [3. Modern Design Patterns](#3-modern-design-patterns)
  - [Quick Comparison](#quick-comparison-1)
- [Note 12: Profiling Tools, Measurement Methodologies, and Data-Driven Optimization](#note-12-profiling-tools-measurement-methodologies-and-data-driven-optimization)
  - [1. Understanding the Importance of Profiling](#1-understanding-the-importance-of-profiling)
  - [2. Key Profiling Tools](#2-key-profiling-tools)
  - [3. Measurement Methodologies](#3-measurement-methodologies)
  - [4. Data-Driven Optimization](#4-data-driven-optimization)
  - [5. Profiling in Action: Sorting Use Case](#5-profiling-in-action-sorting-use-case)

---

# Note 1: Generic Programming with Templates in C++

**Templates are a feature of C++ that allow you to write generic code that works with different data types without rewriting the same code multiple times.**

In simple terms, templates allow you to write a function or class once and use it with `int`, `double`, `float`, `string`, and other data types.

This concept is called **Generic Programming**.

## **1. Why do we need templates?**

Imagine you want to write a function that returns the larger of two numbers.

Without templates, you might write separate functions for different data types.

```cpp
#include <iostream>
using namespace std;

// Function for integers
int getMax(int a, int b) {
    return (a > b) ? a : b;
}

// Function for doubles
double getMax(double a, double b) {
    return (a > b) ? a : b;
}

// Function for floats
float getMax(float a, float b) {
    return (a > b) ? a : b;
}

int main() {
    cout << getMax(10, 20) << endl;
    cout << getMax(10.5, 20.5) << endl;

    return 0;
}
```

Notice something?

All three functions perform exactly the same operation. The only difference is their data types.

This creates unnecessary code duplication.

**Templates solve this problem.**

## **2. Function templates**

A function template allows you to create a generic function that works with multiple data types.

### **Syntax**

```cpp
template <typename T>
return_type functionName(T parameter1, T parameter2) {
    // Function body
}
```

Here:

- `template` declares a template.
    
- `typename` indicates a generic type parameter.
    
- `T` is a placeholder for an actual data type.
    
- `T` can represent `int`, `double`, `float`, `string`, etc.
    

### **Example**

```cpp
#include <iostream>
using namespace std;

template <typename T>
T getMax(T a, T b) {
    return (a > b) ? a : b;
}

int main() {

    cout << getMax(10, 20) << endl;

    cout << getMax(10.5, 20.5) << endl;

    cout << getMax(5.5f, 3.2f) << endl;

    return 0;
}
```

**Output:**

```
20
20.5
5.5
```

### **How does it work?**

When you call:

```cpp
getMax(10, 20);
```

C++ determines that `T` should be `int`.

Conceptually, the compiler generates a version equivalent to:

```cpp
int getMax(int a, int b) {
    return (a > b) ? a : b;
}
```

When you call:

```cpp
getMax(10.5, 20.5);
```

C++ determines that `T` should be `double`.

Conceptually, it generates:

```cpp
double getMax(double a, double b) {
    return (a > b) ? a : b;
}
```

This process is called **template instantiation**.

**Template instantiation**

`template <typename T>`

`T getMax(T a, T b)`

**T = int**

Integer version

**T = double**

Double version

**T = string**

String version

## **3. Multiple template parameters**

You are not limited to one template parameter.

You can use multiple types in a single function.

```cpp
#include <iostream>
using namespace std;

template <typename T1, typename T2>
void display(T1 a, T2 b) {
    cout << "First value: " << a << endl;
    cout << "Second value: " << b << endl;
}

int main() {

    display(10, 20.5);
    display("Age", 25);

    return 0;
}
```

**Output:**

```
First value: 10
Second value: 20.5
First value: Age
Second value: 25
```

Here:

- `T1` represents the first parameter's type.
    
- `T2` represents the second parameter's type.
    

The compiler independently determines each type.

## **4. Class templates**

Templates are not limited to functions. You can also create generic classes.

Suppose you want to create a class that stores a value.

Without templates, you might need separate classes for integers, floating-point numbers and strings.

With class templates, one class can handle all these types.

### **Syntax**

```cpp
template <typename T>
class ClassName {
    T variable;

public:
    void setValue(T value) {
        variable = value;
    }

    T getValue() {
        return variable;
    }
};
```

### **Example: Generic Box class**

```cpp
#include <iostream>
#include <string>
using namespace std;

template <typename T>
class Box {

private:
    T value;

public:
    Box(T v) {
        value = v;
    }

    T getValue() {
        return value;
    }
};

int main() {

    Box<int> box1(100);

    Box<double> box2(25.5);

    Box<string> box3("Hello");

    cout << box1.getValue() << endl;
    cout << box2.getValue() << endl;
    cout << box3.getValue() << endl;

    return 0;
}
```

**Output:**

```
100
25.5
Hello
```

Notice this syntax:

```cpp
Box<int> box1(100);
Box<double> box2(25.5);
Box<string> box3("Hello");
```

The type inside the angle brackets tells the compiler which type to use for `T`.

## **5. Template specialization**

Sometimes you want a template to behave differently for a particular data type.

This is called **template specialization**.

For example, suppose you want a generic function to print values, but you want special behavior when printing strings.

```cpp
#include <iostream>
#include <string>
using namespace std;

template <typename T>
void display(T value) {
    cout << "Value: " << value << endl;
}

// Specialization for string
template <>
void display<string>(string value) {
    cout << "Text: " << value << endl;
}

int main() {

    display(100);
    display(3.14);
    display(string("Hello World"));

    return 0;
}
```

**Output:**

```
Value: 100
Value: 3.14
Text: Hello World
```

The specialized version is selected for `string`.

## **6. Non-type template parameters**

Template parameters do not always have to represent data types.

They can also represent compile-time values, such as integers.

Example:

```cpp
#include <iostream>
using namespace std;

template <typename T, int SIZE>
class Array {

private:
    T arr[SIZE];

public:
    void displaySize() {
        cout << "Array size: " << SIZE << endl;
    }
};

int main() {

    Array<int, 5> a1;

    Array<double, 10> a2;

    a1.displaySize();
    a2.displaySize();

    return 0;
}
```

**Output:**

```
Array size: 5
Array size: 10
```

Here:

- `T` is a type parameter.
    
- `SIZE` is a non-type parameter.
    
- `SIZE` is known at compile time.
    

## **7. Templates and the C++ STL**

One of the most important applications of templates is the **Standard Template Library (STL)**.

Many STL components use templates so that they can work with different data types.

For example:

### **Vector**

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {

    vector<int> numbers = {10, 20, 30};

    vector<double> prices = {10.5, 20.5, 30.5};

    vector<string> names = {"Alice", "Bob", "John"};

    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Here, `vector` is a class template.

The following are different specializations:

```cpp
vector<int>
vector<double>
vector<string>
```

Other examples of STL components that use templates:

|STL component|Purpose|
|---|---|
|`vector<T>`|Dynamic array|
|`list<T>`|Doubly linked list|
|`stack<T>`|Stack|
|`queue<T>`|Queue|
|`map<K, V>`|Key-value storage|
|`set<T>`|Unique sorted elements|
|`pair<T1, T2>`|Stores two values|
|`priority_queue<T>`|Priority-based queue|

## **8.** `typename` **vs** `class` **in templates**

You might encounter both:

```cpp
template <typename T>
```

and:

```cpp
template <class T>
```

For ordinary type parameters, they mean exactly the same thing.

Both are valid:

```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}
```

```cpp
template <class T>
T add(T a, T b) {
    return a + b;
}
```

`typename` is often preferred because it communicates that `T` represents a type.

There are also situations involving dependent names where `typename` has a specific additional role.

## **9. Important modern C++ concept: Concepts**

C++20 introduced **concepts**, which allow you to specify requirements for template types.

For example, suppose you want a function that accepts only types supporting addition.

```cpp
#include <iostream>
#include <concepts>
using namespace std;

template <typename T>
requires requires(T a, T b) {
    a + b;
}
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << add(10, 20) << endl;
    cout << add(2.5, 3.5) << endl;
}
```

Concepts make generic programming more expressive and help produce clearer compile-time errors when a type does not satisfy the required operations.

## **10. Templates vs Function Overloading**

These two concepts are related but different.

|Feature|Function overloading|Templates|
|---|---|---|
|Main purpose|Multiple functions with the same name|Generic code|
|Implementation|Separate function definitions|Generalized definition|
|Data types|Explicitly defined|Can be deduced|
|Code duplication|Often higher|Usually lower|
|Flexibility|Limited to defined overloads|Works with compatible types|

## **11. When should you use templates?**

Use templates when:

1. You want the same algorithm to work with multiple data types.
    
2. You want to create reusable data structures.
    
3. You are implementing generic libraries.
    
4. You want compile-time type safety.
    
5. You want to avoid unnecessary code duplication.
    

For example, STL containers such as `vector`, `map`, and `set` are built around generic programming.

## **12. The bigger picture: What templates teach you about programming**

Templates introduce several important computer science concepts:

- **Generic programming:** Writing algorithms independent of specific data types.
    
- **Compile-time polymorphism:** Selecting or generating behavior at compile time.
    
- **Type systems:** Understanding how types constrain operations.
    
- **Code generation:** Understanding how the compiler instantiates templates.
    
- **Abstraction:** Separating an algorithm from the type of data it processes.
    

One important distinction:

| Polymorphism                  | When it happens |
| ----------------------------- | --------------- |
| Function overloading          | Compile time    |
| Template polymorphism         | Compile time    |
| Virtual function polymorphism | Runtime         |
# Note 2:  STL Container Types, Performance Characteristics, and Selection Criteria

## **1. Introduction to STL Containers**

The **Standard Template Library (STL)** is an important part of C++ that provides reusable data structures and algorithms.

STL containers are classes designed to store and organize collections of data efficiently. They provide built-in operations for inserting, deleting, searching, accessing, and managing elements.

Instead of implementing data structures manually, programmers can use STL containers to write cleaner, safer, and more efficient code.

### **Why are STL containers important?**

STL containers are useful because they:

1. Provide optimized implementations of common data structures.
2. Reduce the amount of code required to manage data.
3. Support generic programming through templates.
4. Offer different performance characteristics for different operations.
5. Work seamlessly with STL algorithms and iterators.
6. Help develop scalable, maintainable applications.

### **Categories of STL containers**

STL containers can be divided into three major categories:

**STL Containers**

**1. Sequence Containers**

Store elements in a linear sequence.

`vector`, `list`, `deque`, `array`, `forward_list`

**2. Associative Containers**

Store elements in `sorted order` based on keys.

`set`, `multiset`, `map`, `multimap`

**3. Unordered Associative Containers**

Use hash tables to provide fast average-case lookup.

`unordered_set`, `unordered_multiset`, `unordered_map`, `unordered_multimap`

**Container Adaptors**

Provide restricted interfaces built on other containers.

`stack`, `queue`, `priority_queue`

## **2. Understanding Performance Complexity**

Before selecting an STL container, it is important to understand how its operations perform as the amount of stored data increases.

Computer scientists use **Big-O notation** to describe the growth rate of an algorithm's time or space requirements.

### **2.1 What is Big-O notation?**

Big-O notation describes how the computational cost of an operation grows as the input size increases.

Suppose a program needs to process a collection  `n` elements.

The complexity of an operation tells us how its execution cost changes when `n` becomes larger.

### **Common Big-O complexities**

| Complexity   | Name         | Explanation                                             |
| ------------ | ------------ | ------------------------------------------------------- |
| $O(1)$       | Constant     | Execution cost does not grow with input size.           |
| $O(\log n)$  | Logarithmic  | Cost grows slowly as input increases.                   |
| $O(n)$       | Linear       | Cost grows proportionally to input size.                |
| $O(n\log n)$ | Linearithmic | Common in efficient sorting algorithms.                 |
| $O(n^2)$     | Quadratic    | Cost grows approximately with the square of input size. |

### **A. Constant Time — O(1)**

An operation takes approximately the same amount of time regardless of the number of elements.

For example, accessing an element in a vector using its index.


```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> numbers = {10, 20, 30, 40, 50};

    cout << numbers[2];

    return 0;
}
```

Output:

```
30
```

The vector directly calculates the memory location of the requested element.

Therefore, accessing an element by index takes $O(1)$ time.

### **B. Logarithmic Time — O(log n)**

The number of operations grows logarithmically as the dataset increases.

Binary search is a common example.

It repeatedly divides a sorted search space into two halves.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> numbers = {10, 20, 30, 40, 50, 60};

    bool found = binary_search(
        numbers.begin(),
        numbers.end(),
        40
    );

    cout << found;

    return 0;
}
```

Output:

```
1
```

Binary search has $O(\log n)$ time complexity because each comparison eliminates approximately half of the remaining search space.

### **C. Linear Time — O(n)**

An operation takes time proportional to the number of elements.

For example, searching through an unsorted vector.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> numbers = {10, 20, 30, 40, 50};

    int target = 40;

    for (int x : numbers) {
        if (x == target) {
            cout << "Found";
            break;
        }
    }

    return 0;
}
```

In the worst case, every element must be checked.

Therefore, the complexity is $O(n)$

### **D. Quadratic Time — O(n²)**

An operation has quadratic complexity when it involves two nested iterations over the dataset.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> numbers = {1, 2, 3, 4};

    for (int i = 0; i < numbers.size(); i++) {
        for (int j = 0; j < numbers.size(); j++) {
            cout << numbers[i] << " " << numbers[j] << endl;
        }
    }

    return 0;
}
```

If the vector contains ``n`` elements, the inner statement executes $(n \times n)$ times.

Therefore: $T(n) = O(n^2)$

### **2.2 Why Big-O matters when selecting containers**

Different containers provide different performance characteristics.

For example:

- A vector provides constant-time random access.
- A list provides constant-time insertion when the insertion position is already known through an iterator.
- A map provides logarithmic-time search.
- An unordered map provides average constant-time search.

Choosing the appropriate container can significantly improve application performance.

## **3. Sequence Containers**

Sequence containers store elements in a linear arrangement. They are useful when the order of elements matters and data is primarily accessed through positions or iterators.

The main sequence containers are:

- `vector`
- `list`
- `deque`
- `array`
- `forward_list`

### **3.1 Vector**

A `vector` is a dynamic array that automatically manages its storage as elements are inserted or removed.

Unlike a traditional fixed-size array, a vector can grow and shrink dynamically.

### **Important characteristics**

**1. Dynamic resizing**

A vector automatically allocates additional memory when its current capacity is insufficient.

**2. Contiguous memory**

All vector elements are stored in consecutive memory locations.

This makes accessing elements using indexes very efficient.

**3. Fast random access**

Elements can be accessed directly using their indexes.

**4. Efficient insertion at the end**

Adding elements using `push_back()` is amortized $O(1)$.

However, an individual insertion may require $O(n)$ time if reallocation occurs.

**5. Expensive insertion in the middle**

Inserting an element in the middle requires shifting subsequent elements.

Therefore, insertion and deletion in the middle generally take $O(n)$ time.

### **Vector example**

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {

    vector<int> numbers = {1, 2, 3, 4, 5};

    // Add an element at the end
    numbers.push_back(6);

    // Add an element at the beginning
    numbers.insert(numbers.begin(), 0);

    // Access an element
    cout << numbers[2] << endl;

    // Remove the last element
    numbers.pop_back();

    // Display all elements
    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```
2
0 1 2 3 4
```

### **Important vector functions**

| Function      | Description                              | Complexity     |
| ------------- | ---------------------------------------- | -------------- |
| `push_back()` | Inserts at the end                       | Amortized O(1) |
| `pop_back()`  | Removes the last element                 | O(1)           |
| `at(i)`       | Accesses element with bounds checking    | O(1)           |
| `operator[]`  | Accesses element without bounds checking | O(1)           |
| `insert()`    | Inserts at a specified position          | O(n)           |
| `erase()`     | Removes an element                       | O(n)           |
| `size()`      | Returns the number of elements           | O(1)           |
| `clear()`     | Removes all elements                     | O(n)           |

### **Vector capacity and size**

Two important vector properties are `size()` and `capacity()`.

- `size()` represents the number of elements currently stored.
- `capacity()` represents how many elements can be stored without requiring reallocation.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {

    vector<int> numbers;

    numbers.reserve(100);

    numbers.push_back(10);
    numbers.push_back(20);
    numbers.push_back(30);

    cout << "Size: " << numbers.size() << endl;
    cout << "Capacity: " << numbers.capacity() << endl;

    return 0;
}
```

Possible output:

```
Size: 3
Capacity: 100
```

`reserve(100)` requests capacity for at least 100 elements without changing the vector's size.

This can reduce repeated memory reallocations when the approximate number of elements is known in advance.

### **When should you use vector?**

Use a vector when:

- You need fast random access.
- You frequently add elements at the end.
- You want contiguous memory storage.
- You need an efficient general-purpose dynamic array.
- You rarely insert or delete elements in the middle.

**Practical application:** Managing inventory records, storing numerical datasets, processing image pixels, and maintaining collections of objects.

### **3.2 List**

A `list` is a doubly linked list.

Unlike vectors, list elements are not stored in consecutive memory locations.

Each node contains:

1. The actual data.
2. A pointer to the previous node.
3. A pointer to the next node.

### Doubly Linked List

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 410" width="100%" style="max-width: 1200px; background: #ffffff; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;">
  <defs>
    <!-- Green arrowhead for next pointers -->
    <marker id="green-arrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4ce332" />
    </marker>
    <!-- Orange arrowhead for prev pointers -->
    <marker id="orange-arrow" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#ff9e42" />
    </marker>
  </defs>

  <!-- Title -->
  <text x="600" y="68" text-anchor="middle" font-size="52" font-weight="400" fill="#111111">Doubly Linked List</text>

  <!-- Head & Tail Labels -->
  <text x="186" y="138" text-anchor="middle" font-size="36" fill="#4ce332">head</text>
  <text x="1006" y="372" text-anchor="middle" font-size="36" fill="#ff9e42">tail</text>

  <!-- Null Labels -->
  <text x="52" y="275" text-anchor="middle" font-size="36" fill="#111111">null</text>
  <text x="1148" y="275" text-anchor="middle" font-size="36" fill="#111111">null</text>

  <!-- Next Labels -->
  <text x="325" y="118" text-anchor="middle" font-size="34" fill="#111111">next</text>
  <text x="598" y="118" text-anchor="middle" font-size="34" fill="#111111">next</text>
  <text x="868" y="118" text-anchor="middle" font-size="34" fill="#111111">next</text>

  <!-- Prev Labels -->
  <text x="325" y="342" text-anchor="middle" font-size="34" fill="#111111">prev</text>
  <text x="598" y="342" text-anchor="middle" font-size="34" fill="#111111">prev</text>
  <text x="868" y="342" text-anchor="middle" font-size="34" fill="#111111">prev</text>

  <!-- Node 1 -->
  <rect x="115" y="150" width="142" height="142" fill="#ffffff" stroke="#111111" stroke-width="6" />
  <text x="186" y="236" text-anchor="middle" font-size="48" fill="#111111">10</text>

  <!-- Node 2 -->
  <rect x="388" y="150" width="142" height="142" fill="#ffffff" stroke="#111111" stroke-width="6" />
  <text x="459" y="236" text-anchor="middle" font-size="48" fill="#111111">10</text>

  <!-- Node 3 -->
  <rect x="661" y="150" width="142" height="142" fill="#ffffff" stroke="#111111" stroke-width="6" />
  <text x="732" y="236" text-anchor="middle" font-size="48" fill="#111111">10</text>

  <!-- Node 4 -->
  <rect x="934" y="150" width="142" height="142" fill="#ffffff" stroke="#111111" stroke-width="6" />
  <text x="1005" y="236" text-anchor="middle" font-size="48" fill="#111111">10</text>

  <!-- Green Arrows (next) -->
  <line x1="257" y1="150" x2="372" y2="150" stroke="#4ce332" stroke-width="6" marker-end="url(#green-arrow)" />
  <line x1="530" y1="150" x2="645" y2="150" stroke="#4ce332" stroke-width="6" marker-end="url(#green-arrow)" />
  <line x1="803" y1="150" x2="918" y2="150" stroke="#4ce332" stroke-width="6" marker-end="url(#green-arrow)" />
  <line x1="1076" y1="221" x2="1158" y2="221" stroke="#4ce332" stroke-width="6" marker-end="url(#green-arrow)" />

  <!-- Orange Arrows (prev) -->
  <line x1="115" y1="221" x2="33" y2="221" stroke="#ff9e42" stroke-width="6" marker-end="url(#orange-arrow)" />
  <line x1="388" y1="292" x2="273" y2="292" stroke="#ff9e42" stroke-width="6" marker-end="url(#orange-arrow)" />
  <line x1="661" y1="292" x2="546" y2="292" stroke="#ff9e42" stroke-width="6" marker-end="url(#orange-arrow)" />
  <line x1="934" y1="292" x2="819" y2="292" stroke="#ff9e42" stroke-width="6" marker-end="url(#orange-arrow)" />
</svg>


### **Important characteristics**

**1. Non-contiguous memory**

Each element is stored in a separate node.

**2. Bidirectional traversal**

Each node maintains links to both the previous and next nodes.

**3. Efficient insertion and deletion**

Insertion and deletion take $O(1)$ time when the required position is already represented by a valid iterator.

Finding that position may require O(n) traversal.

**4. No random access**

Unlike vectors, lists do not support direct indexing.

For example, `numbers[3]` is invalid.

### **List example**

```cpp
#include <iostream>
#include <list>
using namespace std;

int main() {

    list<int> numbers = {1, 2, 3, 4, 5};

    // Insert at the beginning
    numbers.push_front(0);

    // Insert at the end
    numbers.push_back(6);

    // Remove the first element
    numbers.pop_front();

    // Remove the last element
    numbers.pop_back();

    // Insert 100 before the third element
    auto it = numbers.begin();
    advance(it, 2);

    numbers.insert(it, 100);

    // Display elements
    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```
1 2 100 3 4 5
```

### **Important list functions**

| Function       | Description                    | Complexity |
| -------------- | ------------------------------ | ---------- |
| `push_front()` | Inserts at beginning           | O(1)       |
| `push_back()`  | Inserts at end                 | O(1)       |
| `pop_front()`  | Removes first element          | O(1)       |
| `pop_back()`   | Removes last element           | O(1)       |
| `insert()`     | Inserts before an iterator     | O(1)       |
| `erase()`      | Removes an element at iterator | O(1)       |
| `remove()`     | Removes matching values        | O(n)       |
| `sort()`       | Sorts the list                 | O(n log n) |

### **When should you use list?**

Use a list when:

- You frequently insert and delete elements at known positions.
- Random access is not important.
- You need stable iterators and references when inserting elements.
- You need efficient operations such as `splice()` to transfer nodes between lists.

**Practical application:** Implementing frequently modified sequences, task management systems, and certain event-processing structures.

### **3.3 Deque (Double-Ended Queue)**

A `deque` is a double-ended queue that supports efficient insertion and deletion at both the beginning and the end.

Unlike a vector, which is optimized for operations at the end, a deque is designed to handle both ends efficiently.

<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 1200 427" width="100%"
     font-family="Arial, sans-serif" font-size="30">

  <defs>
    <marker id="green" markerWidth="7" markerHeight="7"
            refX="6" refY="3.5" orient="auto">
      <path d="M0 0 L7 3.5 L0 7 Z" fill="#80ad68"/>
    </marker>
    <marker id="red" markerWidth="7" markerHeight="7"
            refX="6" refY="3.5" orient="auto">
      <path d="M0 0 L7 3.5 L0 7 Z" fill="#b54747"/>
    </marker>
    <marker id="black" markerWidth="7" markerHeight="7"
            refX="6" refY="3.5" orient="auto">
      <path d="M0 0 L7 3.5 L0 7 Z" fill="#000"/>
    </marker>
  </defs>

  <!-- Background -->
  <rect width="1200" height="427" fill="#f8f8f8"/>

  <!-- Queue boundaries -->
  <g stroke="#000" stroke-width="4">
    <line x1="255" y1="126" x2="939" y2="126"/>
    <line x1="260" y1="297" x2="943" y2="297"/>
  </g>

  <!-- Elements -->
  <g fill="#f9e3cc" stroke="#cc9900" stroke-width="4">
    <rect x="300" y="158" width="171" height="107"/>
    <rect x="514" y="158" width="171" height="107"/>
    <rect x="728" y="158" width="171" height="107"/>
  </g>

  <g text-anchor="middle" fill="#000">
    <text x="385" y="221">Element</text>
    <text x="599" y="221">Element</text>
    <text x="813" y="221">Element</text>
  </g>

  <!-- Front and rear pointers -->
  <g stroke="#000" stroke-width="4" marker-end="url(#black)">
    <line x1="317" y1="44" x2="317" y2="123"/>
    <line x1="894" y1="44" x2="894" y2="123"/>
  </g>

  <!-- Insert arrows -->
  <g fill="none" stroke="#80ad68" stroke-width="4"
     stroke-dasharray="4 5" marker-end="url(#green)">
    <path d="M100 45 Q116 148 254 168"/>
    <path d="M1109 45 Q1090 148 944 168"/>
  </g>

  <!-- Delete arrows -->
  <g fill="none" stroke="#b54747" stroke-width="4"
     stroke-dasharray="4 5" marker-end="url(#red)">
    <path d="M258 254 Q145 251 103 371"/>
    <path d="M941 254 Q1055 251 1103 371"/>
  </g>

  <!-- Labels -->
  <g fill="#000" text-anchor="middle">
    <text x="100" y="35">Insert Front</text>
    <text x="317" y="35">Front</text>
    <text x="894" y="35">Rear</text>
    <text x="1109" y="35">Insert Rear</text>
    <text x="100" y="407">Delete Front</text>
    <text x="1109" y="407">Delete Rear</text>
  </g>
</svg>

### **Important characteristics**

**1. Efficient insertion at both ends**

A deque supports:

- `push_front()`
- `push_back()`

Both operations have constant-time complexity.

**2. Efficient deletion at both ends**

It supports:

- `pop_front()`
- `pop_back()`

Both operations take $O(1)$ time.

**3. Random access**

Elements can be accessed using indexes, just like vectors.

**4. Non-contiguous storage**

Unlike vectors, deque elements are not guaranteed to occupy one continuous memory block.

### **Deque example**

```cpp
#include <iostream>
#include <deque>
using namespace std;

int main() {

    deque<int> numbers = {1, 2, 3};

    // Insert at the front
    numbers.push_front(0);

    // Insert at the back
    numbers.push_back(4);

    // Access elements
    cout << numbers[0] << endl;
    cout << numbers[3] << endl;

    // Remove from the front
    numbers.pop_front();

    // Remove from the back
    numbers.pop_back();

    // Display remaining elements
    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```
0
3
1 2 3
```

### **Important deque functions**

| Function       | Description                   | Complexity |
| -------------- | ----------------------------- | ---------- |
| `push_front()` | Inserts at beginning          | O(1)       |
| `push_back()`  | Inserts at end                | O(1)       |
| `pop_front()`  | Removes first element         | O(1)       |
| `pop_back()`   | Removes last element          | O(1)       |
| `operator[]`   | Random access                 | O(1)       |
| `insert()`     | Inserts at arbitrary position | O(n)       |
| `erase()`      | Deletes at arbitrary position | O(n)       |

### **When should you use deque?**

Use a deque when:

- You frequently insert or remove elements at both ends.
- You need random access.
- You want to implement queue-like structures.
- You need a sliding-window data structure.

**Practical application:** Task scheduling, buffering systems, sliding-window algorithms, and double-ended processing queues.

### **3.4 Array**

The `std::array` container is a fixed-size array introduced in C++11.

Unlike a vector, its size cannot change after initialization.

It provides the performance characteristics of a traditional array while offering STL-compatible functionality.

### **Example**

```cpp
#include <iostream>
#include <array>
using namespace std;

int main() {

    array<int, 5> numbers = {10, 20, 30, 40, 50};

    cout << numbers[2] << endl;

    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```
30
10 20 30 40 50
```

### **Important characteristics**

- Fixed-size storage.
- Contiguous memory.
- Constant-time random access.
- No automatic resizing.
- Compatible with STL iterators and algorithms.

Use `std::array` when the number of elements is known at compile time and does not need to change.

### **3.5 Forward List**

A `forward_list` is a singly linked list.

Unlike `std::list`, each node stores only a pointer to the next node.

### Singly Linked List

```mermaid
flowchart LR
    H["Head"] --> A
    A["A"] --> B["B"]
    B --> C["C"]
    C --> D["D"]
    D --> N["NULL"]

    classDef node fill:#bdbdbd,stroke:#999,color:#fff,font-weight:bold
    classDef label fill:transparent,stroke:none,color:#666

    class A,B,C,D node
    class H,N label
```
### **Example**

```cpp
#include <iostream>
#include <forward_list>
using namespace std;

int main() {

    forward_list<int> numbers = {10, 20, 30};

    numbers.push_front(5);

    numbers.pop_front();

    numbers.insert_after(numbers.begin(), 15);

    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```
15 10 20 30
```

### **Characteristics**

- Singly linked structure.
- Forward-only traversal.
- Efficient insertion and deletion after a known iterator.
- Lower per-node pointer overhead than a doubly linked list.
- No random access.

## **4. Associative Containers**

Associative containers store data in an organized manner using keys.

Unlike sequence containers, where elements are primarily accessed by position, associative containers allow elements to be accessed using keys.

>The standard ordered associative containers use balanced search trees, typically red-black trees.

Their main advantage is maintaining sorted order while providing logarithmic-time operations.

### **4.1 Set**

A `set` stores unique elements in sorted order.

Duplicate elements are automatically rejected.

### **Important characteristics**

1. Stores unique values.
2. Maintains sorted order.
3. Uses a balanced search tree.
4. Provides logarithmic-time insertion, deletion, and lookup.
5. Does not support direct indexing.

### **Example**

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {

    set<int> numbers = {5, 2, 8, 2, 1, 5};

    // Insert a new element
    numbers.insert(10);

    // Search for an element
    if (numbers.find(8) != numbers.end()) {
        cout << "Element found" << endl;
    }

    // Remove an element
    numbers.erase(2);

    // Display elements
    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```
Element found
1 5 8 10
```

Notice that duplicate values are automatically removed.

### **Important set functions**

| Function        | Description                           | Complexity |
| --------------- | ------------------------------------- | ---------- |
| `insert()`      | Inserts a value                       | O(log n)   |
| `erase()`       | Removes a value                       | O(log n)   |
| `find()`        | Searches for a value                  | O(log n)   |
| `count()`       | Checks whether a value exists         | O(log n)   |
| `lower_bound()` | Finds first element not less than key | O(log n)   |
| `upper_bound()` | Finds first element greater than key  | O(log n)   |

### **When should you use set?**

Use a set when:

- You need to store unique values.
- You need elements in sorted order.
- You frequently search, insert, and delete elements.
- You need ordered traversal.

**Practical application:** Maintaining unique student IDs, sorted product codes, and collections of unique records.

### **4.2 Map**

A `map` stores data as key-value pairs.

Each key is unique, and the keys are maintained in sorted order.

For example, a student database can use student IDs as keys and student names as values.

### **Example**

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {

    map<int, string> students;

    // Insert key-value pairs
    students[101] = "Alice";
    students[102] = "Bob";
    students[103] = "Charlie";

    // Access a value using its key
    cout << students[101] << endl;

    // Insert using insert()
    students.insert({104, "David"});

    // Search for a key
    if (students.find(102) != students.end()) {
        cout << "Student found" << endl;
    }

    // Display all records
    for (const auto& student : students) {
        cout << student.first << " : "
             << student.second << endl;
    }

    return 0;
}
```

Output:

```
Alice
Student found
101 : Alice
102 : Bob
103 : Charlie
104 : David
```

### **Understanding map structure**

A map stores each element in the form:

$\text{Key} \rightarrow \text{Value}$

For example:

| Key | Value   |
| --- | ------- |
| 101 | Alice   |
| 102 | Bob     |
| 103 | Charlie |

The key is used to identify and retrieve the associated value.

### **Important map functions**

| Function     | Description                         | Complexity |
| ------------ | ----------------------------------- | ---------- |
| `insert()`   | Inserts a key-value pair            | O(log n)   |
| `find()`     | Searches for a key                  | O(log n)   |
| `erase()`    | Removes a key                       | O(log n)   |
| `count()`    | Checks key existence                | O(log n)   |
| `at(key)`    | Accesses value with bounds checking | O(log n)   |
| `operator[]` | Accesses or creates a mapped value  | O(log n)   |

### **Important distinction:**`map[]`versus  `map.at()`

Consider:

```cpp
map<int, string> students;

students[101] = "Alice";
```

Using `operator[]`, with a `key that does not exist`, creates a new entry with a default-initialized mapped value.

However:

```cpp
cout << students.at(102);
```

If key `102` does not exist, `at()` throws a `std::out_of_range` exception.

### **When should you use map?**

Use a map when:

- You need key-value storage.
- Keys must remain sorted.
- Duplicate keys are not allowed.
- You need efficient searching and updating.

**Practical application:** Student databases, employee records, dictionaries, configuration management, and inventory systems.

### **4.3 Multiset**

A `multiset` is similar to a set, but it allows duplicate values.

Elements are maintained in sorted order.

### **Example**

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {

    multiset<int> numbers = {10, 20, 20, 30, 30, 30};

    numbers.insert(20);

    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```
10 20 20 20 30 30 30
```

Use a multiset when duplicate values must be preserved while maintaining sorted order.

### **4.4 Multimap**

A `multimap` stores key-value pairs but allows multiple entries with the same key.

Unlike a normal map, one key can be associated with several values.

### **Example**

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {

    multimap<int, string> students;

    students.insert({101, "Alice"});
    students.insert({101, "Bob"});
    students.insert({102, "Charlie"});

    for (const auto& student : students) {
        cout << student.first << " : "
             << student.second << endl;
    }

    return 0;
}
```

Output:

```
101 : Alice
101 : Bob
102 : Charlie
```

Use a multimap when one key needs to be associated with multiple values.

## **5. Unordered Associative Containers**

Unordered associative containers use hash tables instead of ordered search trees.

Their primary objective is fast insertion, deletion, and searching.

Unlike `set` and `map`, they do not maintain elements in sorted order.

The four main unordered containers are:

- `unordered_set`
- `unordered_map`
- `unordered_multiset`
- `unordered_multimap`

### **5.1 Understanding Hash Tables**

A hash table stores elements using a hash function.

A hash function converts a key into a numerical hash value, which helps determine the bucket where the corresponding element should be stored.

<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 1496 976" width="100%"
     font-family="Arial, sans-serif" fill="#142b64">

  <defs>
    <marker id="arrow" markerWidth="6" markerHeight="6"
            refX="6" refY="3" orient="auto">
      <path d="M0 0 L6 3 L0 6 Z" fill="#142b64"/>
    </marker>
  </defs>

  <!-- Background -->
  <rect width="1496" height="976" fill="#f8f8f8"/>

  <!-- Title -->
  <text x="748" y="135" font-size="90" font-weight="bold"
        text-anchor="middle">Hash Tables</text>

  <!-- Column headings -->
  <g font-size="50" font-weight="bold" text-anchor="middle">
    <text x="283" y="308">Keys</text>
    <text x="687" y="249">Hash</text>
    <text x="687" y="309">Function</text>
    <text x="1186" y="309">Buckets</text>
  </g>

  <!-- Hash function -->
  <rect x="556" y="344" width="262" height="584"
        fill="#142967"/>

  <!-- Keys -->
  <g fill="#d9e6fa" stroke="#142b50" stroke-width="2">
    <rect x="149" y="475" width="320" height="73"/>
    <rect x="149" y="600" width="320" height="73"/>
    <rect x="149" y="727" width="320" height="72"/>
  </g>

  <g font-size="40" text-anchor="middle">
    <text x="309" y="525">Mitchel Mark</text>
    <text x="309" y="650">Anna Mark</text>
    <text x="309" y="777">Karen jose</text>
  </g>

  <!-- Lines entering the hash function -->
  <g stroke="#142b64" stroke-width="4" fill="none">
    <path d="M473 513 H556"/>
    <path d="M473 643 H556"/>
    <path d="M473 763 H556"/>
  </g>

  <!-- Lines inside the hash function -->
  <g stroke="#ffffff" stroke-width="4" fill="none">
    <path d="M556 513 H580 L785 529 H818"/>
    <path d="M556 643 H582 L780 456 H818"/>
    <path d="M556 763 H580 L793 817 H818"/>
  </g>

  <!-- Arrows entering buckets -->
  <g stroke="#142b64" stroke-width="4" fill="none"
     marker-end="url(#arrow)">
    <path d="M818 529 H900"/>
    <path d="M818 456 H900"/>
    <path d="M818 817 H900"/>
  </g>

  <!-- Bucket indices -->
  <g stroke="#142b50" stroke-width="2">
    <rect x="905" y="344" width="98" height="74" fill="#d9e6fa"/>
    <rect x="905" y="418" width="98" height="73" fill="#a6c8ff"/>
    <rect x="905" y="491" width="98" height="73" fill="#a6c8ff"/>
    <rect x="905" y="564" width="98" height="73" fill="#d9e6fa"/>

    <rect x="905" y="709" width="98" height="73" fill="#d9e6fa"/>
    <rect x="905" y="782" width="98" height="74" fill="#a6c8ff"/>
    <rect x="905" y="856" width="98" height="72" fill="#d9e6fa"/>
  </g>

  <!-- Index labels -->
  <g font-size="40" text-anchor="middle">
    <text x="954" y="395">00</text>
    <text x="954" y="469">01</text>
    <text x="954" y="542">02</text>
    <text x="954" y="615">03</text>

    <text x="954" y="760">13</text>
    <text x="954" y="833">14</text>
    <text x="954" y="906">15</text>
  </g>

  <!-- Bucket values -->
  <g stroke="#142b50" stroke-width="2">
    <rect x="1025" y="344" width="321" height="74" fill="#d9e6fa"/>
    <rect x="1025" y="418" width="321" height="73" fill="#a6c8ff"/>
    <rect x="1025" y="491" width="321" height="73" fill="#a6c8ff"/>
    <rect x="1025" y="564" width="321" height="73" fill="#d9e6fa"/>

    <rect x="1025" y="709" width="321" height="73" fill="#d9e6fa"/>
    <rect x="1025" y="782" width="321" height="74" fill="#a6c8ff"/>
    <rect x="1025" y="856" width="321" height="72" fill="#d9e6fa"/>
  </g>

  <!-- Stored values -->
  <g font-size="40" text-anchor="middle">
    <text x="1186" y="469">213-8956</text>
    <text x="1186" y="542">213-2567</text>
    <text x="1186" y="833">213-9862</text>
  </g>

  <!-- Omitted buckets -->
  <g font-size="40" text-anchor="middle">
    <text x="954" y="682">⋮</text>
    <text x="1186" y="682">⋮</text>
  </g>

</svg>

For example, suppose we want to store employee records using employee IDs.

The hash function calculates a hash value from the ID and determines the appropriate bucket.

This allows the program to locate records without traversing all stored elements.

### **Average and worst-case complexity**

Hash tables provide:

- Average insertion: $O(1)$
- Average search: $O(1)$
- Average deletion: $O(1)$

However, in the worst case, when many keys collide into the same bucket, these operations can take  $O(n)$

This distinction is important when evaluating performance.

### **5.2 Unordered Set**

An `unordered_set` stores unique values without maintaining sorted order.

### **Example**

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {

    unordered_set<int> numbers = {10, 20, 30, 40};

    numbers.insert(50);

    // Search for an element
    if (numbers.find(30) != numbers.end()) {
        cout << "Found" << endl;
    }

    // Remove an element
    numbers.erase(20);

    for (int x : numbers) {
        cout << x << " ";
    }

    return 0;
}
```

The output order is not guaranteed.

### **Characteristics**

- Stores unique values.
- Does not maintain sorted order.
- Uses a hash table.
- Average-case insertion and lookup are $O(1)$
- Worst-case lookup can be $O(n)$

### **5.3 Unordered Map**

An `unordered_map` stores key-value pairs using a hash table.

Unlike a normal map, keys are not maintained in sorted order.

### **Example**

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {

    unordered_map<int, string> employees;

    employees[101] = "Alice";
    employees[102] = "Bob";
    employees[103] = "Charlie";

    // Search for an employee
    auto it = employees.find(102);

    if (it != employees.end()) {
        cout << it->second << endl;
    }

    // Insert a new employee
    employees[104] = "David";

    // Display records
    for (const auto& employee : employees) {
        cout << employee.first << " : "
             << employee.second << endl;
    }

    return 0;
}
```

Possible output:

```
Bob
101 : Alice
104 : David
102 : Bob
103 : Charlie
```

The order may differ between executions.

### **Map versus unordered_map**

| Feature            | Map                  | Unordered Map                  |
| ------------------ | -------------------- | ------------------------------ |
| Internal structure | Balanced search tree | Hash table                     |
| Ordering           | Sorted by key        | No ordering guarantee          |
| Search             | O(log n)             | Average O(1)                   |
| Insertion          | O(log n)             | Average O(1)                   |
| Deletion           | O(log n)             | Average O(1)                   |
| Worst-case search  | O(log n)             | O(n)                           |
| Memory overhead    | Tree-node overhead   | Bucket and hash-table overhead |

### **When should you use unordered_map?**

Use an unordered map when:

- You need fast average-case lookups.
- Key ordering is unnecessary.
- You frequently insert, search, and update records.
- You are building caches or lookup tables.

**Practical application:** Frequency counting, caching, indexing, and fast record retrieval.

### **Example: Frequency counting using unordered_map**

One common application of unordered maps is counting the frequency of elements.

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
using namespace std;

int main() {

    vector<int> numbers = {
        10, 20, 10, 30, 20, 10
    };

    unordered_map<int, int> frequency;

    for (int x : numbers) {
        frequency[x]++;
    }

    for (const auto& item : frequency) {
        cout << item.first << " appears "
             << item.second << " times" << endl;
    }

    return 0;
}
```

Possible output:

```
10 appears 3 times
20 appears 2 times
30 appears 1 times
```

The order of output is not guaranteed.

## **6. Container Adaptors**

Container adaptors are special STL classes that provide restricted interfaces to underlying containers.

They do not provide all the functionality of the underlying container.

The three main container adaptors are:

1. Stack
2. Queue
3. Priority queue

### **6.1 Stack**

A stack follows the **Last In, First Out (LIFO)** principle.

This means the most recently inserted element is the first one removed.

<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 1025 475" width="100%"
     font-family="Arial, sans-serif">

  <!-- Background -->
  <rect width="1025" height="475" fill="#f5f9f9"/>

  <!-- Title -->
  <text x="512" y="56" text-anchor="middle"
        font-size="26" fill="#123b50">
    STACK DATA STRUCTURE
  </text>

  <!-- Push and Pop labels -->
  <g font-size="23" fill="#123b50" text-anchor="middle">
    <text x="333" y="114">Push</text>
    <text x="691" y="114">Pop</text>
  </g>

  <!-- Stack containers -->
  <g fill="none" stroke="#123b50" stroke-width="3.5">
    <path d="M335 180 V415 Q335 432 352 432
             H463 Q480 432 480 415 V180"/>
    <path d="M545 180 V415 Q545 432 562 432
             H673 Q690 432 690 415 V180"/>
  </g>

  <!-- Left stack: A, B, C -->
  <g fill="#266a9c">
    <rect x="353" y="224" width="109" height="59" rx="8"/>
    <rect x="353" y="289" width="109" height="59" rx="8"/>
    <rect x="353" y="354" width="109" height="59" rx="8"/>
  </g>

  <!-- Right stack: A, B -->
  <g fill="#266a9c">
    <rect x="563" y="289" width="109" height="59" rx="8"/>
    <rect x="563" y="354" width="109" height="59" rx="8"/>
  </g>

  <!-- Removed C position -->
  <rect x="564" y="225" width="107" height="57" rx="8"
        fill="#88b6da" stroke="#266a9c"
        stroke-width="2.5" stroke-dasharray="3 3"/>

  <!-- Stack element labels -->
  <g fill="white" font-size="25" font-weight="bold"
     text-anchor="middle">
    <text x="407.5" y="263">C</text>
    <text x="407.5" y="328">B</text>
    <text x="407.5" y="393">A</text>

    <text x="617.5" y="263">C</text>
    <text x="617.5" y="328">B</text>
    <text x="617.5" y="393">A</text>
  </g>

  <!-- Incoming C -->
  <g transform="translate(224 168) rotate(-25)">
    <rect x="-55" y="-29" width="110" height="58" rx="8"
          fill="#88b6da" stroke="#266a9c"
          stroke-width="2.5" stroke-dasharray="3 3"/>
    <text x="0" y="9" text-anchor="middle"
          font-size="25" font-weight="bold" fill="white">C</text>
  </g>

  <!-- Outgoing C -->
  <g transform="translate(800 168) rotate(25)">
    <rect x="-55" y="-29" width="110" height="58" rx="8"
          fill="#266a9c"/>
    <text x="0" y="9" text-anchor="middle"
          font-size="25" font-weight="bold" fill="white">C</text>
  </g>

  <!-- Push arrow -->
  <path d="M309 141
           Q330 118 360 145
           L369 137 L367 164 L342 161 L350 153
           Q329 132 309 141 Z"
        fill="#ff690d"/>

  <!-- Pop arrow -->
  <path d="M659 164
           Q661 133 697 130
           L697 122 L720 144 L697 157 L697 146
           Q673 147 659 164 Z"
        fill="#ff690d"/>

  <!-- Top pointers -->
  <g stroke="#ff690d" stroke-width="1.5">
    <line x1="304" y1="254" x2="360" y2="254"/>
    <line x1="664" y1="319" x2="723" y2="319"/>
  </g>

  <g fill="#ff690d">
    <circle cx="360" cy="254" r="2.5"/>
    <circle cx="664" cy="319" r="2.5"/>
    <text x="273" y="260" font-size="16">Top</text>
    <text x="728" y="325" font-size="16">Top</text>
  </g>

</svg>

Imagine a stack of plates:

- You add a new plate to the top.
- You remove the top plate first.

### **Important operations**

| Operation | Description                | Complexity |
| --------- | -------------------------- | ---------- |
| `push()`  | Inserts an element         | O(1)       |
| `pop()`   | Removes the top element    | O(1)       |
| `top()`   | Accesses the top element   | O(1)       |
| `empty()` | Checks whether empty       | O(1)       |
| `size()`  | Returns number of elements | O(1)       |

### **Example**

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {

    stack<int> stk;

    // Insert elements
    stk.push(10);
    stk.push(20);
    stk.push(30);

    // Access top element
    cout << stk.top() << endl;

    // Remove top element
    stk.pop();

    cout << stk.top() << endl;

    return 0;
}
```

Output:

```
30
20
```

### **Practical applications**

- Undo and redo systems.
- Function call management.
- Expression evaluation.
- Parentheses matching.
- Backtracking algorithms.
- Depth-first search.

### **6.2 Queue**

A queue follows the **First In, First Out (FIFO)** principle.

The first inserted element is the first one removed.



Imagine people standing in a line:

- The first person to enter the line is served first.
- New people join at the rear.
- People leave from the front.

### **Important operations**

| Operation | Description            | Complexity |
| --------- | ---------------------- | ---------- |
| `push()`  | Inserts at rear        | O(1)       |
| `pop()`   | Removes from front     | O(1)       |
| `front()` | Accesses first element | O(1)       |
| `back()`  | Accesses last element  | O(1)       |
| `empty()` | Checks whether empty   | O(1)       |
| `size()`  | Returns element count  | O(1)       |

### **Example**

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {

    queue<int> q;

    // Insert elements
    q.push(10);
    q.push(20);
    q.push(30);

    // Access front element
    cout << q.front() << endl;

    // Remove front element
    q.pop();

    cout << q.front() << endl;

    return 0;
}
```

Output:

```
10
20
```

### **Practical applications**

- CPU task scheduling.
- Printer job management.
- Breadth-first search.
- Customer service systems.
- Message-processing systems.

### **6.3 Priority Queue**

A priority queue is a container adaptor that processes elements according to their priority rather than their insertion order.

By default, C++ implements a maximum priority queue, where the largest element has the highest priority.

Internally, it is commonly implemented using a heap.

<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 1600 580" width="100%"
     font-family="Times New Roman, serif">

  <rect width="1600" height="580" fill="#fafafa"/>

  <!-- (a) Max Heap Tree -->

  <!-- Tree edges -->
  <g stroke="#111" stroke-width="3" fill="none">
    <path d="M405 82 L205 205 M405 82 L605 205"/>
    <path d="M205 205 L105 328 M205 205 L305 328"/>
    <path d="M605 205 L505 328 M605 205 L705 328"/>
    <path d="M105 328 L55 451 M105 328 L155 451"/>
    <path d="M305 328 L255 451"/>
  </g>

  <!-- Heap nodes -->
  <g fill="#f7d795" stroke="#dc651c" stroke-width="2.5">
    <circle cx="405" cy="82" r="36"/>

    <circle cx="205" cy="205" r="36"/>
    <circle cx="605" cy="205" r="36"/>

    <circle cx="105" cy="328" r="36"/>
    <circle cx="305" cy="328" r="36"/>
    <circle cx="505" cy="328" r="36"/>
    <circle cx="705" cy="328" r="36"/>

    <circle cx="55" cy="451" r="36"/>
    <circle cx="155" cy="451" r="36"/>
    <circle cx="255" cy="451" r="36"/>
  </g>

  <!-- Node values -->
  <g font-size="34" fill="#111" text-anchor="middle"
     dominant-baseline="central">
    <text x="405" y="82">16</text>

    <text x="205" y="205">14</text>
    <text x="605" y="205">10</text>

    <text x="105" y="328">8</text>
    <text x="305" y="328">7</text>
    <text x="505" y="328">9</text>
    <text x="705" y="328">3</text>

    <text x="55" y="451">2</text>
    <text x="155" y="451">4</text>
    <text x="255" y="451">1</text>
  </g>

  <!-- Node indices -->
  <g font-size="27" fill="#111" text-anchor="middle">
    <text x="405" y="32">1</text>

    <text x="205" y="155">2</text>
    <text x="605" y="155">3</text>

    <text x="105" y="278">4</text>
    <text x="305" y="278">5</text>
    <text x="505" y="278">6</text>
    <text x="705" y="278">7</text>

    <text x="55" y="401">8</text>
    <text x="155" y="401">9</text>
    <text x="255" y="401">10</text>
  </g>

  <!-- (b) Array Representation -->

  <!-- Array cells -->
  <g fill="#f7d795" stroke="#111" stroke-width="2">
    <rect x="825"  y="300" width="76" height="76"/>
    <rect x="901"  y="300" width="76" height="76"/>
    <rect x="977"  y="300" width="76" height="76"/>
    <rect x="1053" y="300" width="76" height="76"/>
    <rect x="1129" y="300" width="76" height="76"/>
    <rect x="1205" y="300" width="76" height="76"/>
    <rect x="1281" y="300" width="76" height="76"/>
    <rect x="1357" y="300" width="76" height="76"/>
    <rect x="1433" y="300" width="76" height="76"/>
    <rect x="1509" y="300" width="76" height="76"/>
  </g>

  <!-- Array values -->
  <g font-size="34" fill="#111" text-anchor="middle"
     dominant-baseline="central">
    <text x="863"  y="338">16</text>
    <text x="939"  y="338">14</text>
    <text x="1015" y="338">10</text>
    <text x="1091" y="338">8</text>
    <text x="1167" y="338">7</text>
    <text x="1243" y="338">9</text>
    <text x="1319" y="338">3</text>
    <text x="1395" y="338">2</text>
    <text x="1471" y="338">4</text>
    <text x="1547" y="338">1</text>
  </g>

  <!-- Array indices -->
  <g font-size="27" fill="#111" text-anchor="middle">
    <text x="863"  y="246">1</text>
    <text x="939"  y="246">2</text>
    <text x="1015" y="246">3</text>
    <text x="1091" y="246">4</text>
    <text x="1167" y="246">5</text>
    <text x="1243" y="246">6</text>
    <text x="1319" y="246">7</text>
    <text x="1395" y="246">8</text>
    <text x="1471" y="246">9</text>
    <text x="1547" y="246">10</text>
  </g>

  <!-- Parent-child connections above array -->
  <g fill="none" stroke="#111" stroke-width="2.2">
    <path d="M863 300 Q901 263 939 300"/>
    <path d="M863 300 Q939 247 1015 300"/>

    <path d="M1015 300 Q1129 258 1243 300"/>
    <path d="M1015 300 Q1167 247 1319 300"/>

    <path d="M1167 300 Q1357 259 1547 300"/>
  </g>

  <!-- Parent-child connections below array -->
  <g fill="none" stroke="#111" stroke-width="2.2">
    <path d="M939 376 Q1015 412 1091 376"/>
    <path d="M939 376 Q1053 451 1167 376"/>

    <path d="M1091 376 Q1243 412 1395 376"/>
    <path d="M1091 376 Q1281 451 1471 376"/>
  </g>

  <!-- Figure captions -->
  <g font-size="32" fill="#111" text-anchor="middle">
    <text x="380" y="552">(a)</text>
    <text x="1205" y="552">(b)</text>
  </g>

</svg>

### **Important operations**

| Operation | Description                       | Complexity |
| --------- | --------------------------------- | ---------- |
| `push()`  | Inserts an element                | O(log n)   |
| `pop()`   | Removes highest-priority element  | O(log n)   |
| `top()`   | Accesses highest-priority element | O(1)       |
| `empty()` | Checks whether empty              | O(1)       |
| `size()`  | Returns element count             | O(1)       |

### **Example: Maximum priority queue**

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {

    priority_queue<int> pq;

    pq.push(10);
    pq.push(30);
    pq.push(20);
    pq.push(5);

    cout << pq.top() << endl;

    pq.pop();

    cout << pq.top() << endl;

    return 0;
}
```

Output:

```
30
20
```

The largest element is always accessible through `top()`.

### **Example: Minimum priority queue**

A minimum priority queue returns the smallest element first.

```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <functional>
using namespace std;

int main() {

    priority_queue<
        int,
        vector<int>,
        greater<int>
    > pq;

    pq.push(30);
    pq.push(10);
    pq.push(20);

    cout << pq.top();

    return 0;
}
```

Output:

```
10
```

### **Practical applications**

- CPU scheduling.
- Dijkstra's shortest-path algorithm.
- Event-driven simulation.
- Task prioritization.
- Graph algorithms.
- Emergency service management.

## **7. STL Container Performance Comparison**

Understanding the time complexity of different containers helps determine which one is appropriate for a particular application.

The following table compares the most important STL containers.

### **7.1 Sequence container comparison**

| Operation           | Vector         | List           | Deque          |
| ------------------- | -------------- | -------------- | -------------- |
| Random access       | O(1)           | O(n)           | O(1)           |
| Insert at beginning | O(n)           | O(1)           | O(1)           |
| Insert at end       | Amortized O(1) | O(1)           | O(1)           |
| Delete at beginning | O(n)           | O(1)           | O(1)           |
| Delete at end       | O(1)           | O(1)           | O(1)           |
| Insert in middle    | O(n)           | O(1)\*         | O(n)           |
| Memory layout       | Contiguous     | Non-contiguous | Non-contiguous |

\*For list, O(1) assumes the insertion position is already known through an iterator. Finding the position can take O(n).

### **7.2 Associative container comparison**

| Operation              | Set      | Map      | Unordered Set | Unordered Map |
| ---------------------- | -------- | -------- | ------------- | ------------- |
| Search                 | O(log n) | O(log n) | Average O(1)  | Average O(1)  |
| Insert                 | O(log n) | O(log n) | Average O(1)  | Average O(1)  |
| Delete                 | O(log n) | O(log n) | Average O(1)  | Average O(1)  |
| Maintains sorted order | Yes      | Yes      | No            | No            |
| Allows duplicate keys  | No       | No       | No            | No            |
| Key-value storage      | No       | Yes      | No            | Yes           |

### **7.3 Container adaptor comparison**

| Container      | Principle      | Insert   | Remove   | Access |
| -------------- | -------------- | -------- | -------- | ------ |
| Stack          | LIFO           | O(1)     | O(1)     | O(1)   |
| Queue          | FIFO           | O(1)     | O(1)     | O(1)   |
| Priority Queue | Priority-based | O(log n) | O(log n) | O(1)   |

## **8. Selection Criteria: Choosing the Right STL Container**

Selecting an STL container is not simply about choosing the container with the lowest theoretical time complexity.

The correct choice depends on the application's requirements, access patterns, memory constraints, and performance expectations.

There are several important factors to consider.

### **8.1 Access Pattern**

The first consideration is how the application accesses its data.

Ask yourself:

- Do you frequently access elements by index?
- Do you frequently search for elements using keys?
- Do you process elements sequentially?
- Do you frequently insert and delete elements?

Examples:

**Scenario 1: Frequent random access**

If an application frequently accesses elements using their indexes, use a vector.

```cpp
vector<int> data = {10, 20, 30, 40};

cout << data[2];
```

**Scenario 2: Frequent insertion and deletion**

If an application frequently inserts and deletes elements at known positions, a list may be suitable.

```cpp
list<int> data = {10, 20, 30};

auto it = data.begin();
advance(it, 1);

data.insert(it, 15);
```

**Scenario 3: Fast key-based lookup**

If an application frequently retrieves information using keys, consider an unordered map.

```cpp
unordered_map<int, string> employees;

employees[101] = "Alice";

cout << employees[101];
```

### **8.2 Memory Considerations**

Memory layout is another important factor.

Different containers use different memory allocation strategies.

### **Contiguous memory**

Vectors and arrays store elements in consecutive memory locations.

Advantages:

- Better cache locality.
- Efficient memory access.
- Low per-element overhead.

### **Non-contiguous memory**

Lists store elements in separate nodes.

Advantages:

- Efficient insertion and deletion at known positions.
- No need to shift subsequent elements during insertion.

Disadvantages:

- Additional pointer memory.
- Potentially poor cache locality.
- Additional memory allocation overhead.

Deque uses a segmented memory structure, balancing efficient access with insertion and deletion at both ends.

### **8.3 Performance Requirements**

Consider which operations are most important for your application.

For example:

- If searching is the primary operation, consider `unordered_map` or `unordered_set`.
- If maintaining sorted data is essential, consider `map` or `set`.
- If random access is important, consider `vector`.
- If both-end insertion and deletion are important, consider `deque`.
- If priority-based processing is required, consider `priority_queue`.

### **8.4 Ordering Requirements**

Another important question is whether the application needs elements to remain sorted.

| Requirement                     | Suitable Container |
| ------------------------------- | ------------------ |
| Sorted unique values            | `set`              |
| Sorted key-value pairs          | `map`              |
| Sorted values with duplicates   | `multiset`         |
| Multiple values per sorted key  | `multimap`         |
| Unique values without sorting   | `unordered_set`    |
| Key-value pairs without sorting | `unordered_map`    |

## **9. Practical Container Selection Examples**

### **Example 1: Managing an Inventory System**

Suppose you are developing an inventory application.

You need to:

- Store product information.
- Retrieve products using product IDs.
- Update product quantities.
- Search products frequently.

An `unordered_map` is a good choice when sorted product IDs are unnecessary.

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {

    unordered_map<int, int> inventory;

    // Product ID -> Quantity
    inventory[1001] = 50;
    inventory[1002] = 30;
    inventory[1003] = 20;

    // Update quantity
    inventory[1001] += 10;

    // Search for product
    int productID = 1001;

    auto it = inventory.find(productID);

    if (it != inventory.end()) {
        cout << "Available quantity: "
             << it->second;
    }

    return 0;
}
```

This provides average $O(1)$ lookup and update operations.

### **Example 2: Managing a Task Scheduling System**

Suppose an application needs to execute tasks based on their priority.

A priority queue is appropriate.

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {

    priority_queue<int> tasks;

    tasks.push(3);
    tasks.push(10);
    tasks.push(5);
    tasks.push(1);

    while (!tasks.empty()) {

        cout << "Processing priority: "
             << tasks.top() << endl;

        tasks.pop();
    }

    return 0;
}
```

Output:

```
Processing priority: 10
Processing priority: 5
Processing priority: 3
Processing priority: 1
```

The highest-priority task is processed first.

### **Example 3: Managing a Student Database**

Suppose a university stores student records using student IDs.

A map is appropriate when the records need to remain sorted by ID.

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {

    map<int, string> students;

    students[105] = "Alice";
    students[101] = "Bob";
    students[103] = "Charlie";

    for (const auto& student : students) {

        cout << "ID: " << student.first
             << ", Name: " << student.second
             << endl;
    }

    return 0;
}
```

Output:

```
ID: 101, Name: Bob
ID: 103, Name: Charlie
ID: 105, Name: Alice
```

The map automatically maintains the records in ascending key order.

## **10. Modern C++ Considerations for Container Performance**

Beyond selecting the correct container, modern C++ provides several techniques for improving container performance.

### **10.1 Using reserve() with vectors**

When the approximate number of elements is known, `reserve()` can reduce unnecessary memory reallocations.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {

    vector<int> numbers;

    numbers.reserve(10000);

    for (int i = 0; i < 10000; i++) {
        numbers.push_back(i);
    }

    cout << numbers.size() << endl;
    cout << numbers.capacity() << endl;

    return 0;
}
```

This requests sufficient capacity in advance, reducing the likelihood of repeated reallocations.

### **10.2 Using emplace_back()**

`emplace_back()` constructs an object directly inside a vector's storage.

Consider:

```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Student {
public:
    string name;
    int age;

    Student(string n, int a)
        : name(move(n)), age(a) {}
};

int main() {

    vector<Student> students;

    students.emplace_back("Alice", 20);

    students.emplace_back("Bob", 22);

    return 0;
}
```

Unlike constructing a temporary `Student` object and passing it to `push_back()`, `emplace_back()` forwards constructor arguments directly to the element's constructor.

This can avoid unnecessary temporary objects, although it is not automatically faster in every situation.

### **10.3 Using iterators**

Iterators provide a uniform way to access elements in STL containers.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {

    vector<int> numbers = {10, 20, 30, 40};

    for (auto it = numbers.begin();
         it != numbers.end(); ++it) {

        cout << *it << " ";
    }

    return 0;
}
```

Here:

- `begin()` returns an iterator to the first element.
- `end()` returns an iterator representing the position after the last element.
- `*it` accesses the element pointed to by the iterator.
- `++it` advances the iterator.

Iterators make STL algorithms work with different container types.

**Important:** Container modifications can invalidate iterators, pointers, and references. The invalidation rules differ between containers. For example, vector reallocation invalidates all iterators, pointers, and references to its elements.

### **10.4 Choosing between map and unordered_map in real applications**

Although `unordered_map` has average $O(1)$ lookup complexity, it is not always faster than `map`.

The actual performance depends on:

- Dataset size.
- Hash function quality.
- Number of hash collisions.
- Memory allocation behavior.
- Cache locality.
- Key type.
- Frequency of insertions and searches.

For small datasets, a map can sometimes perform competitively despite its higher theoretical complexity.

For performance-critical applications, benchmark both containers using representative workloads rather than relying exclusively on Big-O notation.


# Note 3: STL Algorithm Categories and Modern Range Processing in C++20

## **1. Introduction to STL Algorithms**

The **Standard Template Library (STL)** is a collection of reusable C++ components designed to make programming more efficient, organized, and maintainable.

The STL consists of three major components:

1. **Containers:** Store collections of data.
2. **Iterators:** Provide a way to access and traverse elements.
3. **Algorithms:** Perform operations on data stored in containers.

For example:

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> numbers = {10, 20, 30, 40, 50};

    auto it = std::find(numbers.begin(), numbers.end(), 30);

    if (it != numbers.end()) {
        std::cout << "Found: " << *it << '\n';
    }

    return 0;
}
```

Output:

```
Found: 30
```

### **Understanding the components**

- `std::vector<int>` is the container.
    
- `numbers.begin()` returns an iterator pointing to the first element.
- `numbers.end()` returns an iterator pointing one position past the last element.
    
- `std::find()` is the algorithm.
    
- `*it` accesses the value pointed to by the iterator.

### **Why use STL algorithms?**

Without STL algorithms, programmers frequently write manual loops for searching, sorting, copying, and transforming data.

STL algorithms provide:

- Reusable implementations.
- Less repetitive code.
- Well-tested operations.
- Consistent interfaces.
- Opportunities for optimized implementations.

## **2. Categories of STL Algorithms**

STL algorithms can be organized into several categories based on what they do to the data.

|Category|Purpose|Examples|
|---|---|---|
|Non-modifying algorithms|Examine data without changing it|`find`, `count`, `for_each`|
|Modifying algorithms|Change, copy, or transform data|`copy`, `transform`, `replace`|
|Sorting algorithms|Arrange elements in a particular order|`sort`, `stable_sort`|
|Binary search algorithms|Search efficiently in sorted ranges|`binary_search`, `lower_bound`|
|Set algorithms|Perform operations on sorted ranges|`merge`, `set_union`|
|Numeric algorithms|Perform mathematical operations|`accumulate`, `iota`|

We will examine the main categories individually.

## **3. Non-Modifying Sequence Algorithms**

### **3.1 What are non-modifying algorithms?**

Non-modifying algorithms examine elements in a container without changing the original data.

They are particularly useful when:

- Searching for a specific element.
    
- Counting occurrences.
    
- Checking whether a condition is satisfied.
    
- Inspecting or processing existing data.
    

For example, suppose you have a dataset:

```cpp
std::vector<int> numbers = {10, 20, 30, 20, 40, 20};
```

You want to determine whether `30` exists without modifying the vector.

This is where non-modifying algorithms become useful.

### **3.2** `std::find()`

The `std::find()` algorithm searches a range for a particular value.

**Syntax:**

```cpp
std::find(begin, end, value);
```

Parameters:

- `begin`: Iterator pointing to the beginning of the range.
    
- `end`: Iterator pointing one position after the range.
    
- `value`: Element you want to find.
    

**Example:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {10, 20, 30, 40, 50};

    auto it = std::find(
        numbers.begin(),
        numbers.end(),
        30
    );

    if (it != numbers.end()) {
        std::cout << "Element found: " << *it;
    }
    else {
        std::cout << "Element not found";
    }

    return 0;
}
```

Output:

```
Element found: 30
```

### **How does it work?**

Suppose the vector contains:

<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 635 174" width="100%"
     font-family="Arial, sans-serif">

  <!-- Container -->
  <rect x="7.5" y="15.5" width="613" height="151"
        rx="12" fill="#f7f7f7" stroke="#ddd"/>

  <!-- Header -->
  <text x="20" y="47" font-size="16"
        font-weight="bold" fill="#111">Vector</text>

  <text x="608" y="40" font-size="13"
        text-anchor="end" fill="#666">Target = 30</text>

  <!-- Highlighted match -->
  <rect x="257" y="62" width="114" height="64"
        rx="8" fill="#d6e9dc"/>

  <!-- Vector values -->
  <g font-size="16" font-weight="bold"
     text-anchor="middle" fill="#111">
    <text x="77"  y="89">10</text>
    <text x="196" y="89">20</text>
    <text x="314" y="89">30</text>
    <text x="433" y="89">40</text>
    <text x="551" y="89">50</text>
  </g>

  <!-- Vector indices -->
  <g font-size="14" text-anchor="middle" fill="#666">
    <text x="77"  y="114">0</text>
    <text x="196" y="114">1</text>
    <text x="314" y="114" fill="#007a35">2</text>
    <text x="433" y="114">3</text>
    <text x="551" y="114">4</text>
  </g>

  <!-- Match badge -->
  <rect x="20" y="134" width="152" height="20"
        rx="10" fill="#d9efdf"/>

  <text x="30" y="148" font-size="12"
        fill="#00843d">Match found at index 2</text>

</svg>

1. Check the first element: 10.
    
2. Check the second element: 20.
    
3. Check the third element: 30.
    
4. Return an iterator pointing to 30.
    

If the element does not exist, `find()` returns `numbers.end()`.

**Time complexity:** $O(n)$, where \(n\) is the number of elements.

### **Important:** `find()` **vs** `binary_search()`

- `find()` works on unsorted and sorted ranges.
    
- `binary_search()` requires a range sorted according to the same ordering.
    

### **3.3** `std::count()`

The `std::count()` algorithm determines how many times a particular value appears in a range.

**Syntax:**

```cpp
std::count(begin, end, value);
```

**Example:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {
        10, 20, 30, 20, 40, 20
    };

    int frequency = std::count(
        numbers.begin(),
        numbers.end(),
        20
    );

    std::cout << "Frequency: " << frequency;

    return 0;
}
```

Output:

```
Frequency: 3
```

### **Explanation**

The algorithm examines every element and increments its internal count whenever it encounters `20`.

|Element|Is it 20?|Count|
|---|---|---|
|10|No|0|
|20|Yes|1|
|30|No|1|
|20|Yes|2|
|40|No|2|
|20|Yes|3|

**Time complexity:** \(O(n)\).

### **Practical application: Data analysis**

Suppose you are analyzing student examination results:

```cpp
std::vector<int> grades = {
    85, 90, 75, 90, 60, 90, 85
};

int students_with_90 = std::count(
    grades.begin(),
    grades.end(),
    90
);

std::cout << students_with_90;
```

Output:

```
3
```

This can be useful for frequency analysis and basic statistical processing.

### **3.4** `std::for_each()`

The `std::for_each()` algorithm applies a function to every element in a specified range.

**Syntax:**

```cpp
std::for_each(begin, end, function);
```

**Example:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {
        10, 20, 30, 40, 50
    };

    std::for_each(
        numbers.begin(),
        numbers.end(),
        [](int n) {
            std::cout << n << " ";
        }
    );

    return 0;
}
```

Output:

```
10 20 30 40 50
```

### **Understanding Lambda Expressions**

Consider:

```cpp
[](int n) {
    std::cout << n << " ";
}
```

This is a lambda expression.

A lambda is an anonymous function that can be defined directly where it is needed.

Its general structure is:

```cpp
[capture](parameters) {
    // Function body
};
```

For example:

```cpp
[](int x) {
    return x * x;
}
```

This lambda receives a number and returns its square.

### **Practical example: Calculating a sum**

```cpp
std::vector<int> numbers = {1, 2, 3, 4, 5};

int sum = 0;

std::for_each(
    numbers.begin(),
    numbers.end(),
    [&sum](int n) {
        sum += n;
    }
);

std::cout << sum;
```

Output:

```
15
```

Notice the capture:

```
[&sum]
```

It allows the lambda to modify the external variable `sum` by reference.

**Time complexity:** $O(n)$

## **4. Modifying Sequence Algorithms**

### **4.1 Introduction**

Unlike non-modifying algorithms, modifying algorithms can change the values or arrangement of elements in a range.

They are particularly useful for:

- Data transformation.
    
- Copying datasets.
    
- Replacing invalid values.
    
- Preparing data for further computation.
    
- Data cleaning and preprocessing.
    

The main algorithms in this section are:

1. `std::copy()`
    
2. `std::transform()`
    
3. `std::replace()`
    

### **4.2** `std::copy()`

The `std::copy()` algorithm copies elements from one range into another range.

**Syntax:**

```cpp
std::copy(source_begin, source_end, destination_begin);
```

**Example:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {
        10, 20, 30, 40, 50
    };

    std::vector<int> copied(numbers.size());

    std::copy(
        numbers.begin(),
        numbers.end(),
        copied.begin()
    );

    for (int n : copied) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
10 20 30 40 50
```

### **Explanation**

Initially:

```
numbers = [10, 20, 30, 40, 50]

copied  = [0,  0,  0,  0,  0]
```

After `std::copy()`:

```
numbers = [10, 20, 30, 40, 50]

copied  = [10, 20, 30, 40, 50]
```

The original vector remains unchanged.

### **Important consideration**

The destination range must have enough space for the copied elements.

This is valid:

```cpp
std::vector<int> destination(numbers.size());

std::copy(
    numbers.begin(),
    numbers.end(),
    destination.begin()
);
```

This is also valid:

```cpp
std::vector<int> destination;

std::copy(
    numbers.begin(),
    numbers.end(),
    std::back_inserter(destination)
);
```

The second example uses `std::back_inserter`, which appends elements to the destination vector.

Include:

```cpp
#include <iterator>
```

**Time complexity:** \(O(n)\).

### **4.3** `std::transform()`

The `std::transform()` algorithm applies a specified operation to elements and stores the results in an output range.

It is particularly useful for mathematical transformations and data preprocessing.

**Syntax:**

```
std::transform(
    input_begin,
    input_end,
    output_begin,
    operation
);
```

### **Example 1: Doubling every element**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {
        1, 2, 3, 4, 5
    };

    std::vector<int> result(numbers.size());

    std::transform(
        numbers.begin(),
        numbers.end(),
        result.begin(),
        [](int n) {
            return n * 2;
        }
    );

    for (int n : result) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
2 4 6 8 10
```

### **How does it work?**

|Original|Operation|Result|
|---|---|---|
|1|1 × 2|2|
|2|2 × 2|4|
|3|3 × 2|6|
|4|4 × 2|8|
|5|5 × 2|10|

### **Example 2: Squaring elements in place**

You can also use `transform()` to overwrite the original vector.

```cpp
std::vector<int> numbers = {1, 2, 3, 4, 5};

std::transform(
    numbers.begin(),
    numbers.end(),
    numbers.begin(),
    [](int n) {
        return n * n;
    }
);
```

Result:

```
[1, 4, 9, 16, 25]
```

### **Example 3: Adding two vectors**

`transform()` also supports two input ranges.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> a = {1, 2, 3};
    std::vector<int> b = {10, 20, 30};

    std::vector<int> result(a.size());

    std::transform(
        a.begin(),
        a.end(),
        b.begin(),
        result.begin(),
        [](int x, int y) {
            return x + y;
        }
    );

    for (int n : result) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
11 22 33
```

The binary version takes two input ranges and applies an operation to corresponding elements.

**Time complexity:** \(O(n)\).

### **4.4** `std::replace()`

The `std::replace()` algorithm replaces every occurrence of a particular value with another value.

**Syntax:**

```cpp
std::replace(begin, end, old_value, new_value);
```

**Example:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {
        10, 20, 30, 20, 40, 20
    };

    std::replace(
        numbers.begin(),
        numbers.end(),
        20,
        99
    );

    for (int n : numbers) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
10 99 30 99 40 99
```

### **Explanation**

Every occurrence of `20` is replaced with `99`.

Original:

```
[10, 20, 30, 20, 40, 20]
```

Modified:

```
[10, 99, 30, 99, 40, 99]
```

### **Practical application: Data cleaning**

Imagine you have a dataset in which `-1` represents missing information.

```cpp
std::vector<int> measurements = {
    10, 20, -1, 30, -1, 40
};

std::replace(
    measurements.begin(),
    measurements.end(),
    -1,
    0
);
```

Result:

```
[10, 20, 0, 30, 0, 40]
```

Note that replacing missing values with zero is only appropriate when zero is a meaningful replacement in your application. In statistical analysis, missing-value handling requires more care.

**Time complexity:** \(O(n)\).

## **5. Sorting and Related Algorithms**

Sorting is one of the most important operations in computer science.

Sorting means arranging elements according to a particular ordering.

Examples:

- Smallest to largest.
    
- Largest to smallest.
    
- Alphabetical order.
    
- Increasing examination scores.
    
- Sorting products by price.
    

Sorting is useful because it can make other operations, particularly searching, more efficient.

### **5.1** `std::sort()`

The `std::sort()` algorithm sorts elements in ascending order by default.

**Syntax:**

```cpp
std::sort(begin, end);
```

**Example:**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {
        50, 10, 40, 20, 30
    };

    std::sort(
        numbers.begin(),
        numbers.end()
    );

    for (int n : numbers) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
10 20 30 40 50
```

### **Sorting in descending order**

You can use `std::greater<int>()`.

```cpp
#include <functional>

std::sort(
    numbers.begin(),
    numbers.end(),
    std::greater<int>()
);
```

Result:

```
50 40 30 20 10
```

### **Sorting using a custom lambda**

Suppose you have a vector of student marks and want to sort them in descending order.

```cpp
std::vector<int> marks = {
    75, 90, 60, 85, 95
};

std::sort(
    marks.begin(),
    marks.end(),
    [](int a, int b) {
        return a > b;
    }
);
```

Result:

```
95 90 85 75 60
```

The lambda returns `true` when `a` should appear before `b`.

### **Sorting objects**

Consider a student structure:

```cpp
struct Student {
    std::string name;
    int marks;
};
```

You can sort students according to their marks.

```cpp
std::vector<Student> students = {
    {"Alice", 85},
    {"Bob", 95},
    {"Charlie", 75}
};

std::sort(
    students.begin(),
    students.end(),
    [](const Student& a, const Student& b) {
        return a.marks > b.marks;
    }
);
```

The resulting order is:

```
Bob       95
Alice     85
Charlie   75
```

**Time complexity:** \(O(n \log n)\) on average and worst case for `std::sort()`.

### **Important: Is** `std::sort()` **stable?**

No.

A stable sorting algorithm preserves the relative order of elements that have equivalent sorting keys.

For stable sorting, use:

```cpp
std::stable_sort(
    students.begin(),
    students.end(),
    [](const Student& a, const Student& b) {
        return a.marks > b.marks;
    }
);
```

### **5.2** `std::merge()`

The `std::merge()` algorithm combines two sorted ranges into a single sorted range.

**Important:** Both input ranges must already be sorted according to the same ordering.

**Syntax:**

```cpp
std::merge(
    first1,
    last1,
    first2,
    last2,
    destination
);
```

### **Example**

```cppÍ›
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> v1 = {
        1, 3, 5
    };

    std::vector<int> v2 = {
        2, 4, 6
    };

    std::vector<int> result(
        v1.size() + v2.size()
    );

    std::merge(
        v1.begin(), v1.end(),
        v2.begin(), v2.end(),
        result.begin()
    );

    for (int n : result) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
1 2 3 4 5 6
```

### **How does merging work?**

<div style="border: 1px solid #e0e0e0; border-radius: 12px; padding: 18px; background-color: #ffffff; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; color: #111111; max-width: 720px;">
  
  <!-- Input 1 -->
  <div style="font-weight: 600; font-size: 14px; margin-bottom: 8px;">Input 1</div>
  <div style="display: flex; gap: 10px; margin-bottom: 16px;">
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">1</div>
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">3</div>
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">5</div>
  </div>

  <!-- Input 2 -->
  <div style="font-weight: 600; font-size: 14px; margin-bottom: 8px;">Input 2</div>
  <div style="display: flex; gap: 10px; margin-bottom: 12px;">
    <div style="flex: 1; background-color: #f3e8ff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">2</div>
    <div style="flex: 1; background-color: #f3e8ff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">4</div>
    <div style="flex: 1; background-color: #f3e8ff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">6</div>
  </div>

  <!-- Arrow -->
  <div style="text-align: center; font-size: 18px; color: #5f6368; margin-bottom: 12px;">↓</div>

  <!-- Merged output -->
  <div style="font-weight: 600; font-size: 14px; margin-bottom: 8px;">Merged output</div>
  <div style="display: flex; gap: 8px;">
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">1</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">2</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">3</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">4</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">5</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500;">6</div>
  </div>

</div>


The algorithm repeatedly compares the current elements from both input ranges and outputs the smaller one.

**Time complexity:** $O(n+m)$, where:

- \(n\) = number of elements in the first range.
    
- \(m\) = number of elements in the second range.

### **Practical application**

Imagine two departments maintain separate sorted employee salary records.

```
Department A: [25000, 35000, 50000]

Department B: [30000, 40000, 60000]
```

You can combine them into one sorted dataset using `std::merge()` without sorting the entire combined dataset again.

### **5.3** `std::binary_search()`

The `std::binary_search()` algorithm checks whether a value exists in a sorted range.

It is significantly faster than linear search for sufficiently large sorted datasets.

**Syntax:**

```cpp
std::binary_search(begin, end, value);
```

It returns a Boolean:

- `true`: The element exists.
    
- `false`: The element does not exist.
    

### **Example**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {

    std::vector<int> numbers = {
        10, 20, 30, 40, 50, 60
    };

    bool found = std::binary_search(
        numbers.begin(),
        numbers.end(),
        40
    );

    if (found) {
        std::cout << "Element exists";
    }
    else {
        std::cout << "Element does not exist";
    }

    return 0;
}
```

Output:

```
Element exists
```

### **How binary search works**

Binary search repeatedly divides the search range into two halves.

Suppose you want to find `50`:

```
[10, 20, 30, 40, 50, 60]
```

1. Check the middle element: 30.
    
2. Since 50 is greater than 30, ignore the left half.
    
3. Check the middle of the remaining range.
    
4. Find 50.
    

<div style="border: 1px solid #e0e0e0; border-radius: 12px; padding: 18px; background-color: #ffffff; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; color: #111111; max-width: 720px;">
  
  <!-- Title & Subtitle -->
  <div style="font-weight: 600; font-size: 16px; margin-bottom: 6px;">Binary search visualization</div>
  <div style="font-size: 13px; color: #5f6368; margin-bottom: 12px;">Searching for 50</div>

  <!-- Array Boxes -->
  <div style="display: flex; gap: 8px; margin-bottom: 14px;">
    <div style="flex: 1; background-color: #f3f3f4; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">10</div>
    <div style="flex: 1; background-color: #f3f3f4; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">20</div>
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">30</div>
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">40</div>
    <div style="flex: 1; background-color: #d9f0e1; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">50</div>
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">60</div>
  </div>

  <!-- Description -->
  <div style="font-size: 13px; color: #5f6368; margin-bottom: 10px;">The search progressively eliminates half of the remaining candidates.</div>

  <!-- Badge -->
  <div>
    <span style="display: inline-block; background-color: #e1f5e8; color: #1e7e45; font-size: 12px; font-weight: 500; padding: 4px 10px; border-radius: 12px;">50 found</span>
  </div>

</div>

**Time complexity:** $O(\log n)$ for random-access iterators, as with `std::vector`.

### **Why must the data be sorted?**

Binary search makes decisions based on ordering.

If the dataset is unsorted, it cannot safely determine which half contains the target.

Incorrect:

```cpp
std::vector<int> numbers = {
    50, 10, 40, 20, 30
};

bool found = std::binary_search(
    numbers.begin(),
    numbers.end(),
    40
);
```

Correct:

```cpp
std::sort(numbers.begin(), numbers.end());

bool found = std::binary_search(
    numbers.begin(),
    numbers.end(),
    40
);
```

## **6. Introduction to Modern Range Processing in C++20**

One of the major improvements introduced by C++20 is the Ranges library.

Before C++20, STL algorithms typically required two iterators:

```cpp
std::sort(
    numbers.begin(),
    numbers.end()
);
```

With ranges, you can write:

```cpp
std::ranges::sort(numbers);
```

This makes the code more expressive and reduces repetitive syntax.

### **6.1 What is a Range?**

A range is an abstraction representing a sequence of elements that can be iterated over.

Examples include:

- `std::vector`
    
- `std::array`
    
- `std::list`
    
- `std::string`
    
- Certain views and custom iterable objects.

For example:

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        10, 20, 30, 40, 50
    };

    for (int n : numbers) {
        std::cout << n << " ";
    }

    return 0;
}
```

The vector is a range because it provides the required iteration interface.

### **6.2 Traditional STL vs Modern Ranges**

Consider sorting a vector.

**Traditional STL:**

```cpp
std::sort(
    numbers.begin(),
    numbers.end()
);
```

**C++20 Ranges:**

```cpp
std::ranges::sort(numbers);
```

The ranges version accepts the entire range directly.

Other examples:

|Traditional STL|C++20 Ranges|
|---|---|
|`std::find(v.begin(), v.end(), 5)`|`std::ranges::find(v, 5)`|
|`std::count(v.begin(), v.end(), 5)`|`std::ranges::count(v, 5)`|
|`std::sort(v.begin(), v.end())`|`std::ranges::sort(v)`|
|`std::for_each(v.begin(), v.end(), f)`|`std::ranges::for_each(v, f)`|

The ranges algorithms are found in:

```cpp
#include <algorithm>
```

## **7. Advantages of Range-Based Algorithms**

C++20 ranges provide several important benefits.

### **7.1 Simplicity**

Traditional STL algorithms often require manually passing iterator pairs.

For example:

```cpp
std::count(
    numbers.begin(),
    numbers.end(),
    10
);
```

With ranges:

```cpp
std::ranges::count(numbers, 10);
```

The range itself provides the necessary iteration information.

### **7.2 Readability**

Ranges can make complicated data-processing operations easier to understand.

Consider:

```cpp
auto result = numbers
    | std::views::filter([](int n) {
        return n > 10;
    })
    | std::views::transform([](int n) {
        return n * 2;
    });
```

This can be interpreted as:

1. Start with the numbers.
    
2. Keep numbers greater than 10.
    
3. Double the remaining numbers.
    

### **7.3 Composability**

This is one of the most powerful features of ranges.

You can combine multiple operations into one pipeline.

For example:

```
Original dataset
       |
       v
Filter invalid values
       |
       v
Transform values
       |
       v
Process results
```

This approach is particularly useful when building data-processing applications.

## **8. Range Adaptors and Views**

To understand modern range processing, you need to understand two concepts:

- Range adaptors.
    
- Views.
### **8.1 What is a View?**

A view is a lightweight object that provides access to a sequence of elements without necessarily storing a new collection.

For example:

```cpp
std::vector<int> numbers = {
    1, 2, 3, 4, 5
};

auto result = numbers | std::views::filter(
    [](int n) {
        return n % 2 == 0;
    }
);
```

The resulting view represents:

```
[2, 4]
```

However, it does not create a new vector containing `[2, 4]`.

It provides a filtered view over the original vector.

### **Important distinction**

<div style="border: 1px solid #e0e0e0; border-radius: 12px; padding: 18px; background-color: #ffffff; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; color: #111111; max-width: 720px;">
  
  <!-- Original vector -->
  <div style="font-weight: 600; font-size: 16px; margin-bottom: 16px;">Original vector</div>
  <div style="display: flex; margin-bottom: 16px;">
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">1</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">2</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">3</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">4</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">5</div>
  </div>

  <!-- Down Arrow -->
  <div style="text-align: center; font-size: 18px; color: #5f6368; margin-bottom: 12px;">↓</div>

  <!-- Filtered view -->
  <div style="font-weight: 600; font-size: 16px; margin-bottom: 10px;">Filtered view (even values)</div>
  <div style="display: flex; gap: 10px; margin-bottom: 14px;">
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">2</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 12px 0; text-align: center; font-weight: 500; font-size: 15px;">4</div>
  </div>

  <!-- Description -->
  <div style="font-size: 13px; color: #5f6368;">The view provides access to selected elements without creating a separate vector.</div>

</div>

### **8.2 What is a Range Adaptor?**

A range adaptor modifies how a range is viewed or processed.

Common adaptors include:

|Adaptor|Purpose|
|---|---|
|`std::views::filter`|Select elements satisfying a condition|
|`std::views::transform`|Apply a transformation|
|`std::views::take`|Select the first N elements|
|`std::views::drop`|Skip the first N elements|
|`std::views::reverse`|Reverse the iteration order|
|`std::views::take_while`|Take elements until a condition fails|
|`std::views::drop_while`|Skip elements while a condition holds|

These adaptors can be combined using the pipe operator `|`.

## **9. Understanding** `std::views::filter()`

The `filter()` adaptor selects only the elements that satisfy a condition.

**Syntax:**

```cpp
std::views::filter(predicate);
```

A predicate is a function that returns `true` or `false`.

### **Example: Extract even numbers**

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        1, 2, 3, 4, 5, 6
    };

    auto even_numbers = numbers
        | std::views::filter([](int n) {
            return n % 2 == 0;
        });

    for (int n : even_numbers) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
2 4 6
```

### **Understanding the condition**

```
n % 2 == 0
```

The modulo operator `%` returns the remainder after division.

|Number|Remainder after division by 2|Selected?|
|---|---|---|
|1|1|No|
|2|0|Yes|
|3|1|No|
|4|0|Yes|
|5|1|No|
|6|0|Yes|

Only even numbers pass the predicate.

### **Example: Filter passing examination scores**

```cpp
std::vector<int> marks = {
    45, 65, 90, 35, 80, 55
};

auto passing = marks
    | std::views::filter([](int mark) {
        return mark >= 50;
    });

for (int mark : passing) {
    std::cout << mark << " ";
}
```

Output:

```
65 90 80 55
```

## **10. Understanding** `std::views::transform()`

The `transform()` adaptor applies a transformation to every element in a range.

Unlike the traditional `std::transform()` algorithm, a transform view does not automatically store transformed results in a new container.

**Syntax:**

```cpp
std::views::transform(operation);
```

### **Example: Square every number**

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        1, 2, 3, 4, 5
    };

    auto squared = numbers
        | std::views::transform([](int n) {
            return n * n;
        });

    for (int n : squared) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
1 4 9 16 25
```

### **How is this different from** `std::transform()`**?**

Traditional algorithm:

```cpp
std::vector<int> result(numbers.size());

std::transform(
    numbers.begin(),
    numbers.end(),
    result.begin(),
    [](int n) {
        return n * n;
    }
);
```

Modern range adaptor:

```cpp
auto result = numbers
    | std::views::transform([](int n) {
        return n * n;
    });
```

|Feature|`std::transform()`|`std::views::transform()`|
|---|---|---|
|Type|Algorithm|View adaptor|
|Requires output iterator|Yes, for this overload|No|
|Creates output container automatically|No|No|
|Evaluation|Executes transformation|Generally lazy|
|Can be composed with views|Not directly as a view|Yes|

## **11. Combining Filter and Transform**

This is where modern ranges become particularly powerful.

You can apply multiple operations in one pipeline.

Consider the following dataset:

```cpp
std::vector<int> numbers = {
    1, 2, 3, 4, 5, 6
};
```

Suppose you want to:

1. Select only odd numbers.
    
2. Square the selected numbers.
    
3. Display the results.
    

### **Complete example**

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        1, 2, 3, 4, 5, 6
    };

    auto results = numbers
        | std::views::filter([](int n) {
            return n % 2 != 0;
        })
        | std::views::transform([](int n) {
            return n * n;
        });

    for (int num : results) {
        std::cout << num << " ";
    }

    return 0;
}
```

Output:

```
1 9 25
```

### **Step-by-step execution**

<div style="border: 1px solid #e0e0e0; border-radius: 12px; padding: 20px; background-color: #ffffff; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; color: #111111; max-width: 720px;">
  
  <!-- Step 1 -->
  <div style="font-weight: 600; font-size: 16px; margin-bottom: 20px;">Step 1: Original data</div>
  <div style="display: flex; margin-bottom: 22px;">
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">1</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">2</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">3</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">4</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">5</div>
    <div style="flex: 1; text-align: center; font-weight: 500; font-size: 15px;">6</div>
  </div>

  <hr style="border: none; border-top: 1px solid #eeeeee; margin: 18px 0;">

  <!-- Step 2 -->
  <div style="font-weight: 600; font-size: 16px; margin-bottom: 12px;">Step 2: Filter odd numbers</div>
  <div style="display: flex; gap: 8px; margin-bottom: 12px;">
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 14px 0; text-align: center; font-weight: 500; font-size: 15px;">1</div>
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 14px 0; text-align: center; font-weight: 500; font-size: 15px;">3</div>
    <div style="flex: 1; background-color: #e8efff; border-radius: 8px; padding: 14px 0; text-align: center; font-weight: 500; font-size: 15px;">5</div>
  </div>
  <div style="font-size: 13px; color: #5f6368;">Condition: n % 2 != 0</div>

  <hr style="border: none; border-top: 1px solid #eeeeee; margin: 18px 0;">

  <!-- Step 3 -->
  <div style="font-weight: 600; font-size: 16px; margin-bottom: 12px;">Step 3: Square the remaining numbers</div>
  <div style="display: flex; gap: 8px;">
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 14px 0; text-align: center; font-weight: 500; font-size: 15px;">1<sup>2</sup> = 1</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 14px 0; text-align: center; font-weight: 500; font-size: 15px;">3<sup>2</sup> = 9</div>
    <div style="flex: 1; background-color: #e1f1e7; border-radius: 8px; padding: 14px 0; text-align: center; font-weight: 500; font-size: 15px;">5<sup>2</sup> = 25</div>
  </div>

  <hr style="border: none; border-top: 1px solid #eeeeee; margin: 18px 0;">

  <!-- Final Output -->
  <div style="display: flex; justify-content: space-between; align-items: center;">
    <div style="font-weight: 600; font-size: 16px;">Final output</div>
    <div style="font-weight: 600; font-size: 20px; color: #0a6c34;">1, 9, 25</div>
  </div>

</div>


### **Understanding the pipe operator**

The `|` operator connects range adaptors.

```cpp
auto results = numbers
    | std::views::filter(...)
    | std::views::transform(...);
```

It means:

```
numbers
   |
   v
filter()
   |
   v
transform()
   |
   v
results
```

The output of the first adaptor becomes the input to the second adaptor.

This programming style is called **pipeline processing**.

## **12. Lazy Evaluation in Modern Ranges**

One of the most important concepts in modern C++ ranges is lazy evaluation.

### **What is lazy evaluation?**

Lazy evaluation means that an operation is not necessarily executed immediately when the view is created.

Instead, elements are processed when they are accessed or iterated over.

Consider:

```cpp
std::vector<int> numbers = {
    1, 2, 3, 4, 5
};

auto result = numbers
    | std::views::transform([](int n) {
        std::cout << "Processing: " << n << '\n';
        return n * n;
    });
```

At this point, the transform view has been created, but its elements have not yet been traversed.

Now execute:

```cpp
for (int n : result) {
    std::cout << n << '\n';
}
```

The transformation occurs as the elements are accessed.

### **Lazy vs eager evaluation**

|Lazy evaluation|Eager evaluation|
|---|---|
|Work happens when elements are accessed|Work happens immediately|
|Often avoids intermediate containers|May create intermediate containers|
|Useful for pipelines|Useful when results must be stored|
|Can process large or infinite ranges incrementally|Usually processes the entire requested range|

### **Why is lazy evaluation useful?**

Imagine processing one million records.

You want to:

1. Filter records with valid values.
    
2. Convert valid values.
    
3. Process only the first 100 results.
    

A lazy pipeline can avoid processing unnecessary elements.

However, lazy does not automatically mean faster. Repeated iteration may repeat computations, and some views have restrictions on how they can be used.

## **13. Practical Application: Data Processing Pipeline**

Let's combine everything into a more realistic application.

Suppose you are analyzing examination scores.

Your dataset contains:

```cpp
std::vector<int> scores = {
    45, 60, 75, 30, 90, 85, 50, 95
};
```

Your objectives are:

1. Remove failing scores.
    
2. Increase the remaining scores by 5 points.
    
3. Display the resulting scores.
    

### **Complete C++20 program**

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> scores = {
        45, 60, 75, 30, 90, 85, 50, 95
    };

    auto results = scores

        | std::views::filter([](int score) {
            return score >= 50;
        })

        | std::views::transform([](int score) {
            return score + 5;
        });

    std::cout << "Processed scores: ";

    for (int score : results) {
        std::cout << score << " ";
    }

    return 0;
}
```

Output:

```
Processed scores: 65 80 95 90 55 100
```

### **Explanation**

|Original score|Passes filter?|New score|
|---|---|---|
|45|No|—|
|60|Yes|65|
|75|Yes|80|
|30|No|—|
|90|Yes|95|
|85|Yes|90|
|50|Yes|55|
|95|Yes|100|

Notice that the original `scores` vector is not modified.

The view provides transformed values when iterated over.

## **14. Performance Implications of STL Algorithms and Ranges**

Performance is an important consideration when working with large datasets.

Different algorithms have different computational complexities.

### **14.1 Time Complexity Comparison**

| Algorithm              | Time complexity                            |
| ---------------------- | ------------------------------------------ |
| `std::find()`          | \(O(n)\)                                   |
| `std::count()`         | \(O(n)\)                                   |
| `std::for_each()`      | \(O(n)\)                                   |
| `std::copy()`          | \(O(n)\)                                   |
| `std::transform()`     | \(O(n)\)                                   |
| `std::replace()`       | \(O(n)\)                                   |
| `std::sort()`          | \(O(n log n)\)                             |
| `std::merge()`         | \(O(n+m)\)                                 |
| `std::binary_search()` | \(O(\log n)\) with random-access iterators |

Here, \(n\) represents the number of elements in a range.

### **14.2 Linear Search vs Binary Search**

Consider a dataset containing one million elements.

Linear search may need to examine all one million elements.

Binary search repeatedly halves the search space.

For one million elements:

$$\log_2(1,000,000) \approx 20 $$

This means binary search requires roughly 20 comparisons in the worst case for a random-access sorted range.

**Approximate search comparisons**

Illustrative worst-case comparison counts for one million elements.
<div style="border: 1px solid #e0e0e0; border-radius: 12px; padding: 24px 20px 18px 20px; background-color: #ffffff; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; color: #111111; max-width: 680px;">
  <div style="position: relative; height: 220px; display: flex; flex-direction: column; justify-content: space-between; font-size: 13px; color: #5f6368;">
    
    <!-- Grid lines & Y-axis labels -->
    <div style="display: flex; align-items: center; gap: 12px;">
      <span style="width: 38px; text-align: right;">1.2M</span>
      <div style="flex: 1; border-top: 1px dashed #e8eaed;"></div>
    </div>
    <div style="display: flex; align-items: center; gap: 12px;">
      <span style="width: 38px; text-align: right;">900K</span>
      <div style="flex: 1; border-top: 1px dashed #e8eaed;"></div>
    </div>
    <div style="display: flex; align-items: center; gap: 12px;">
      <span style="width: 38px; text-align: right;">600K</span>
      <div style="flex: 1; border-top: 1px dashed #e8eaed;"></div>
    </div>
    <div style="display: flex; align-items: center; gap: 12px;">
      <span style="width: 38px; text-align: right;">300K</span>
      <div style="flex: 1; border-top: 1px dashed #e8eaed;"></div>
    </div>
    <div style="display: flex; align-items: center; gap: 12px;">
      <span style="width: 38px; text-align: right;">0</span>
      <div style="flex: 1; border-top: 1px dashed #e8eaed;"></div>
    </div>

    <!-- Bars overlay -->
    <div style="position: absolute; left: 50px; right: 0; top: 8px; bottom: 8px; display: flex; align-items: flex-end; justify-content: space-around; padding: 0 24px;">
      <!-- Linear search (~1M out of 1.2M = 83.3%) -->
      <div style="width: 110px; height: 83.3%; background-color: #569af8; border-radius: 6px;"></div>
      <!-- Binary search (negligible line) -->
      <div style="width: 110px; height: 2px; background-color: #569af8; border-radius: 1px;"></div>
    </div>
  </div>

  <!-- X-axis labels -->
  <div style="display: flex; justify-content: space-around; padding-left: 50px; padding-right: 24px; margin-top: 10px; font-size: 13px; color: #202124;">
    <div style="width: 110px; text-align: center;">Linear search</div>
    <div style="width: 110px; text-align: center;">Binary search</div>
  </div>
</div>


This is a substantial difference.

However, remember that binary search requires sorted data. If you must sort the data first, the sorting cost must also be considered.

### **14.3 Ranges and Memory Efficiency**

Traditional transformations frequently use additional containers.

For example:

```cpp
std::vector<int> result(numbers.size());

std::transform(
    numbers.begin(),
    numbers.end(),
    result.begin(),
    [](int n) {
        return n * 2;
    }
);
```

This requires additional storage for the result.

A view-based approach:

```cpp
auto result = numbers
    | std::views::transform([](int n) {
        return n * 2;
    });
```

does not automatically allocate a separate vector.

This can reduce memory consumption, especially in complex processing pipelines.

However, if you need to retain the results independently of the original data, you should materialize them into a container.

For example, in C++20:

```cpp
std::vector<int> stored;

for (int n : result) {
    stored.push_back(n);
}
```

## **15. Important Technical Considerations**

There are several details worth understanding when using these algorithms in real projects.

### **15.1 Algorithms do not automatically modify container sizes**

For example:

```cpp
std::vector<int> numbers = {1, 2, 3};

std::transform(
    numbers.begin(),
    numbers.end(),
    numbers.begin(),
    [](int n) {
        return n * 2;
    }
);
```

This modifies existing elements but does not change the vector's size.

Similarly, `std::copy()` requires a valid destination range or an output iterator such as `std::back_inserter()`.

### **15.2** `std::sort()` **requires random-access iterators**

You can sort:

- `std::vector`
    
- `std::array`
    
- `std::deque`
    

But you cannot use ordinary `std::sort()` directly on `std::list`, because list iterators do not support random access.

For a list, use:

```cpp
std::list<int> numbers = {5, 2, 4, 1, 3};

numbers.sort();
```

### **15.3 Views do not own their underlying data**

Consider:

```cpp
std::vector<int> numbers = {1, 2, 3, 4};

auto even = numbers
    | std::views::filter([](int n) {
        return n % 2 == 0;
    });
```

The view depends on the original vector.

If the vector is destroyed or invalidated through certain modifications, using the view may become unsafe.

### **15.4 Views are not always cached**

A view can evaluate operations during iteration. Iterating multiple times may repeat transformations or predicate evaluations.

Avoid assuming that creating a view means its results have been permanently calculated and stored.

### **15.5 Prefer pure transformations when possible**

A pure transformation does not modify external state and produces consistent results for the same input.

For example:

```cpp
[](int n) {
    return n * n;
}
```

This is generally easier to reason about than a lambda that changes unrelated variables.

## **16. Complete Example: Combining Multiple STL Concepts**

The following example combines searching, counting, sorting, transforming, and range processing.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        10, 25, 15, 30, 20, 25, 40
    };

    // 1. Count occurrences of 25

    int frequency = std::count(
        numbers.begin(),
        numbers.end(),
        25
    );

    std::cout << "Frequency of 25: "
              << frequency << '\n';


    // 2. Search for 30

    auto it = std::find(
        numbers.begin(),
        numbers.end(),
        30
    );

    if (it != numbers.end()) {
        std::cout << "30 found\n";
    }


    // 3. Sort the original vector

    std::ranges::sort(numbers);

    std::cout << "Sorted data: ";

    for (int n : numbers) {
        std::cout << n << " ";
    }

    std::cout << '\n';


    // 4. Filter numbers greater than 20

    auto filtered = numbers
        | std::views::filter([](int n) {
            return n > 20;
        });


    // 5. Transform filtered numbers

    auto transformed = filtered
        | std::views::transform([](int n) {
            return n * 2;
        });


    // 6. Display final results

    std::cout << "Final results: ";

    for (int n : transformed) {
        std::cout << n << " ";
    }

    return 0;
}
```

Output:

```
Frequency of 25: 2
30 found
Sorted data: 10 15 20 25 25 30 40
Final results: 50 50 60 80
```

### **What concepts does this program demonstrate?**

|Operation|STL feature|
|---|---|
|Count occurrences|`std::count()`|
|Search for a value|`std::find()`|
|Sort the dataset|`std::ranges::sort()`|
|Select values greater than 20|`std::views::filter()`|
|Double selected values|`std::views::transform()`|

This is a good example of how traditional STL algorithms and modern range processing work together.

## **17. Key Concepts and Syntax Reference**

Keep this section as a quick reference when writing C++ programs.

|Algorithm / Adaptor|Syntax|
|---|---|
|Find|`std::find(v.begin(), v.end(), x)`|
|Count|`std::count(v.begin(), v.end(), x)`|
|For each|`std::for_each(v.begin(), v.end(), f)`|
|Copy|`std::copy(a.begin(), a.end(), b.begin())`|
|Transform|`std::transform(a.begin(), a.end(), b.begin(), f)`|
|Replace|`std::replace(v.begin(), v.end(), old, new)`|
|Sort|`std::sort(v.begin(), v.end())`|
|Merge|`std::merge(a.begin(), a.end(), b.begin(), b.end(), out.begin())`|
|Binary search|`std::binary_search(v.begin(), v.end(), x)`|
|Range sort|`std::ranges::sort(v)`|
|Filter view|`v \\| std::views::filter(predicate)`|
|Transform view|`v \\| std::views::transform(operation)`|
|Reverse view|`v \\| std::views::reverse`|

## **18. Important Distinctions to Remember**

These differences are especially important when choosing an STL algorithm.

|Concept|Important distinction|
|---|---|
|`find()` vs `binary_search()`|Linear search works on unsorted ranges; binary search requires sorted ranges.|
|`count()` vs `find()`|`count()` returns the number of matches; `find()` returns an iterator to the first match.|
|`copy()` vs `transform()`|`copy()` copies values; `transform()` applies an operation to values.|
|`sort()` vs `merge()`|`sort()` orders one range; `merge()` combines two already-sorted ranges.|
|`std::transform()` vs `views::transform()`|The algorithm writes results to an output range; the view provides transformed elements lazily.|
|`std::sort()` vs `std::ranges::sort()`|Both sort; the ranges version accepts a range directly and provides additional constraints and customization support.|
|Container vs View|A container owns elements; a view provides an interface to a sequence of elements.|

## **19. Final Conceptual Understanding**

The central idea of this section is that modern C++ provides multiple ways to process collections of data.

**Traditional STL algorithms** are useful for performing specific operations:

- Search.
    
- Count.
    
- Copy.
    
- Replace.
    
- Sort.
    
- Merge.
    

**Modern C++20 ranges** make it possible to combine multiple processing operations into readable pipelines.

For example:

```cpp
auto result = data
    | std::views::filter(condition)
    | std::views::transform(operation);
```

This allows you to describe a data-processing workflow rather than manually implementing every iteration step.

For applications involving large datasets, scientific computing, data analysis, and machine learning preprocessing, understanding these techniques is particularly valuable.

# Note 4: Iterator Categories, Function Objects, and Modern Range Programming in C++

## **1. Introduction**

When working with data structures in C++, we frequently need to perform operations such as:

- Reading elements from a collection.
    
- Writing data to a file.
    
- Searching for specific elements.
    
- Filtering data based on conditions.
    
- Transforming values.
    
- Sorting and processing large datasets.

Consider a vector:

```cpp
std::vector<int> numbers = {10, 20, 30, 40, 50};
```

Suppose we want to print every element.

A traditional approach:

```cpp
for (int i = 0; i < numbers.size(); i++) {
    std::cout << numbers[i] << " ";
}
```

An iterator-based approach:

```cpp
for (auto it = numbers.begin(); it != numbers.end(); ++it) {
    std::cout << *it << " ";
}
```

A range-based approach:

```cpp
for (int x : numbers) {
    std::cout << x << " ";
}
```

All three approaches accomplish the same task, but they demonstrate different levels of abstraction.

**The central idea:** Iterators provide a standard way to access elements, function objects define what operations to perform, and ranges provide a modern way to combine data and algorithms.

## **2. Understanding Iterators**

### **2.1 What is an iterator?**

An iterator is an object that behaves similarly to a pointer.

> It provides a way to access and navigate elements inside a container without needing to understand the internal implementation of that container.

For example, consider:

```cpp
std::vector<int> numbers = {10, 20, 30, 40, 50};

auto it = numbers.begin();

std::cout << *it;
```

Output:

```
10
```

Let's understand the important operations.

|Operation|Meaning|
|---|---|
|`begin()`|Returns an iterator to the first element|
|`end()`|Returns an iterator one position past the last element|
|`*it`|Accesses the element at the iterator|
|`++it`|Moves iterator forward|
|`--it`|Moves iterator backward, if supported|
|`it + n`|Moves iterator forward by n positions, if supported|
|`it == other`|Checks whether two iterators refer to the same position|

**Important:** `end()` does not point to the last element. It points to the position immediately after the last element.

<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 873 479" width="80%"
     font-family="Arial, sans-serif">

  <defs>
    <marker id="arrow" markerWidth="6" markerHeight="6"
            refX="5.5" refY="3" orient="auto">
      <path d="M0 0 L6 3 L0 6 Z" fill="#111"/>
    </marker>

    <marker id="openArrow" markerWidth="7" markerHeight="7"
            refX="6" refY="3.5" orient="auto">
      <path d="M0 0 L6 3.5 L0 7"
            fill="none" stroke="#111" stroke-width="1.5"/>
    </marker>
  </defs>

  <!-- Background -->
  <rect width="873" height="479" fill="#f8f8f8"/>

  <!-- Iterator labels -->
  <g font-size="38" fill="#111" text-anchor="middle">
    <text x="285" y="110">i = v.begin()</text>
    <text x="696" y="110">v.end()</text>
  </g>

  <!-- Iterator pointers -->
  <g fill="none" stroke="#111" stroke-width="2"
     marker-end="url(#openArrow)">
    <path d="M285 119 L284 165"/>
    <path d="M697 119 L695 165"/>
  </g>

  <!-- Allocated memory -->
  <rect x="24" y="166" width="825" height="105"
        fill="#f8f8f8" stroke="#111" stroke-width="2"/>

  <!-- Active vector elements -->
  <rect x="230" y="166" width="413" height="105"
        fill="#86dcf7"/>

  <!-- Memory cell boundaries -->
  <g stroke="#111" stroke-width="2">
    <line x1="127.5" y1="166" x2="127.5" y2="271"/>
    <line x1="230.5" y1="166" x2="230.5" y2="271"/>
    <line x1="333.5" y1="166" x2="333.5" y2="271"/>
    <line x1="436.5" y1="166" x2="436.5" y2="271"/>
    <line x1="539.5" y1="166" x2="539.5" y2="271"/>
    <line x1="642.5" y1="166" x2="642.5" y2="271"/>
    <line x1="745.5" y1="166" x2="745.5" y2="271"/>
  </g>

  <!-- Vector values -->
  <g font-size="38" fill="#111" text-anchor="middle">
    <text x="281.5" y="232">v[0]</text>
    <text x="385" y="232">v[1]</text>
    <text x="488" y="232">v[2]</text>
    <text x="591" y="232">v[3]</text>
  </g>

  <!-- Memory label -->
  <text x="29" y="313" font-size="38" fill="#111">
    MEMORY
  </text>

  <!-- Iterator increments -->
  <g fill="none" stroke="#111" stroke-width="1.8"
     marker-end="url(#arrow)">
    <path d="M303 272 Q337 342 368 273"/>
    <path d="M406 272 Q440 342 471 273"/>
    <path d="M509 272 Q543 342 574 273"/>
    <path d="M612 272 Q646 342 677 273"/>
  </g>

  <!-- Increment labels -->
  <g font-family="monospace" font-size="26"
     fill="#111" text-anchor="middle">
    <text x="335" y="330">++i</text>
    <text x="438" y="330">++i</text>
    <text x="541" y="330">++i</text>
    <text x="644" y="330">++i</text>
  </g>

  <!-- Indexing equation -->
  <text x="458" y="441" font-family="monospace"
        font-size="38" fill="#111" text-anchor="middle">
    v[k] = *(v.begin()+k)
  </text>

</svg>

### **2.2 Why do we need iterators?**

Different STL containers have different internal structures.

For example:

- `vector` uses contiguous memory.
    
- `list` uses linked nodes.
    
- `forward_list` uses singly linked nodes.
    
- `set` uses an ordered tree structure.

Without iterators, algorithms would need different implementations for every container.

Iterators solve this problem by providing a common interface.

Consider:

```cpp
std::vector<int> v = {5, 10, 15};
std::list<int> l = {5, 10, 15};
```

We can use the same STL algorithm with both:

```cpp
std::find(v.begin(), v.end(), 10);
std::find(l.begin(), l.end(), 10);
```

The algorithm does not need to know how the containers store their elements.

This is an important principle of generic programming.

## **3. Categories of Iterators**

C++ traditionally defines five iterator categories.

Each category provides different navigation capabilities.

### Iterator capability hierarchy

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 436" width="70%" style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;">
  <!-- Outer Card -->
  <rect x="2" y="2" width="676" height="432" rx="14" fill="#ffffff" stroke="#e0e0e0" stroke-width="1.5"/>

  <!-- Title -->
  <text x="20" y="34" font-size="16" font-weight="600" fill="#111111">Iterator capability hierarchy</text>

  <!-- Input Iterator -->
  <rect x="20" y="52" width="640" height="74" rx="10" fill="#eef3ff"/>
  <text x="340" y="82" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Input Iterator</text>
  <text x="340" y="106" font-size="14" text-anchor="middle" fill="#111111">Read elements, one pass</text>

  <!-- Down Arrow 1 -->
  <text x="340" y="151" font-size="18" text-anchor="middle" fill="#5f6368">↓</text>

  <!-- Forward Iterator -->
  <rect x="20" y="168" width="640" height="74" rx="10" fill="#eef3ff"/>
  <text x="340" y="198" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Forward Iterator</text>
  <text x="340" y="222" font-size="14" text-anchor="middle" fill="#111111">Read/write, move forward, multiple passes</text>

  <!-- Down Arrow 2 -->
  <text x="340" y="267" font-size="18" text-anchor="middle" fill="#5f6368">↓</text>

  <!-- Bidirectional -->
  <rect x="20" y="284" width="314" height="74" rx="10" fill="#e6f4ee"/>
  <text x="177" y="314" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Bidirectional</text>
  <text x="177" y="338" font-size="14" text-anchor="middle" fill="#111111">Forward and backward</text>

  <!-- Random Access -->
  <rect x="346" y="284" width="314" height="74" rx="10" fill="#f5ebff"/>
  <text x="503" y="314" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Random Access</text>
  <text x="503" y="338" font-size="14" text-anchor="middle" fill="#111111">Direct jumps to positions</text>

  <!-- Footer Note -->
  <text x="20" y="384" font-size="13" fill="#5f6368">Random access has all the capabilities of bidirectional iterators. C++20 additionally defines contiguous</text>
  <text x="20" y="404" font-size="13" fill="#5f6368">iterators, which guarantee contiguous element storage.</text>
</svg>

### **3.1 Input Iterators**

An input iterator allows you to read elements sequentially.

Its primary characteristics:

- Reads elements.
    
- Moves forward.
    
- Generally supports only one traversal pass.
    
- Cannot move backward.
    
- Does not support arbitrary position jumps.
    

### **Example: Reading input from the console**

```cpp
#include <iostream>
#include <iterator>
#include <algorithm>

int main() {

    std::istream_iterator<int> start(std::cin);
    std::istream_iterator<int> finish;

    std::copy(
        start,
        finish,
        std::ostream_iterator<int>(std::cout, " ")
    );

    return 0;
}
```

Input:

```
10 20 30 40 50
```

Output:

```
10 20 30 40 50
```

### **Understanding the code**

`std::istream_iterator<int>` reads integers from an input stream.

```cpp
std::istream_iterator<int> start(std::cin);
```

Creates an iterator connected to standard input.

```cpp
std::istream_iterator<int> finish;
```

Creates a default-constructed iterator representing the end-of-stream condition.

```cpp
std::copy(start, finish, destination);
```

Copies the input values to the destination.

**Real-world application:**

Input iterators are useful for:

- Reading large files.
    
- Processing console input.
    
- Reading streaming data.
    
- Processing sequential data sources.

They are especially useful when data does not need to be stored entirely in memory.

### **3.2 Output Iterators**

An output iterator allows sequential writing to a destination.

Characteristics:

- Writes elements.
    
- Moves forward.
    
- Does not need to support reading.
    
- Generally supports one-way output operations.
    

### **Example: Writing to a file**

```cpp
#include <iostream>
#include <fstream>
#include <iterator>

int main() {

    std::ofstream file("data.txt");

    std::ostream_iterator<int> out(file, ", ");

    *out++ = 10;
    *out++ = 20;
    *out++ = 30;

    file.close();

    return 0;
}
```

The file will contain:

```
10, 20, 30,
```

### **Understanding** `*out++`

This expression might initially look confusing.

```
*out++ = 10;
```

It writes the value `10` through the output iterator and advances the iterator.

The iterator abstraction hides the underlying output operation.

**Real-world applications:**

- Writing data to files.
    
- Generating reports.
    
- Exporting processed datasets.
    
- Sending output to streams.

### **3.3 Forward Iterators**

A forward iterator supports reading and writing (when the underlying iterator permits writing) and moving forward through a sequence.

Unlike input iterators, forward iterators support multiple independent passes over the same sequence.

They cannot move backward.

### **Example:** `std::forward_list`

```cpp
#include <iostream>
#include <forward_list>

int main() {

    std::forward_list<int> numbers = {
        10, 20, 30, 40, 50
    };

    auto it = numbers.begin();

    std::cout << *it << "\n";

    ++it;

    std::cout << *it << "\n";

    ++it;

    std::cout << *it << "\n";

    return 0;
}
```

Output:

```
10
20
30
```

Notice that we can only move forward.

```
++it;  // Valid
```

But:

```
--it;  // Invalid
```

### **Why use forward iterators?**

They are suitable when:

- You need repeated sequential traversal.
    
- You do not need reverse navigation.
    
- You work with singly linked structures.
    
- You need algorithms that require forward traversal.
    

Example container:

`std::forward_list`.

### **3.4 Bidirectional Iterators**

Bidirectional iterators support both forward and backward movement.

Characteristics:

- Read elements.
    
- Write elements if permitted.
    
- Move forward using `++`.
    
- Move backward using `--`.
    
- Cannot jump directly to an arbitrary position.
    

### **Example:** `std::list`

```cpp
#include <iostream>
#include <list>

int main() {

    std::list<int> numbers = {
        10, 20, 30, 40, 50
    };

    auto it = numbers.end();

    --it;

    std::cout << *it << "\n";

    --it;

    std::cout << *it << "\n";

    return 0;
}
```

Output:

```
50
40
```

We can also use reverse iterators:

```cpp
for (auto it = numbers.rbegin();
     it != numbers.rend();
     ++it) {

    std::cout << *it << " ";
}
```

Output:

```
50 40 30 20 10
```

Notice that `rbegin()` starts at the last element.

### **Real-world applications**

- Reverse traversal.
    
- Linked-list processing.
    
- Navigating ordered collections.
    
- Algorithms that need to move in both directions.
    

Common containers:

- `std::list`
    
- `std::set`
    
- `std::map`
    

### **3.5 Random Access Iterators**

Random access iterators provide the ability to jump directly to any position in a sequence.

They support:

- Forward movement.
    
- Backward movement.
    
- Arbitrary position access.
    
- Addition and subtraction.
    
- Comparison of positions.
    
- Constant-time distance calculation.
    

### **Example:** `std::vector`

```cpp
#include <iostream>
#include <vector>

int main() {

    std::vector<int> numbers = {
        100, 200, 300, 400, 500
    };

    auto it = numbers.begin();

    std::cout << *(it + 2) << "\n";

    std::cout << *(it + 4) << "\n";

    std::cout << numbers.end() - numbers.begin();

    return 0;
}
```

Output:

```
300
500
5
```

The expression:

```
it + 2
```

moves directly to the third element.

This operation takes constant time for random access iterators.

### **Random access vs bidirectional**

Consider:

```cpp
std::list<int> l = {10, 20, 30, 40, 50};
std::vector<int> v = {10, 20, 30, 40, 50};
```

This is valid:

```
v.begin() + 3;
```

But this is invalid:

```
l.begin() + 3;
```

Why?

A vector supports direct position access, while a linked list must traverse node by node.

![Complete DSA Series Part 6: Linked Lists - Wasil Zafar](https://images.openai.com/static-rsc-4/-is-1UikTmFwYE1YdZHm3YtTPQdWQOfiXmzxpVWTkPaFAlYJzxtJKXv3utx_q47-kEpuNglLvWrnpn0Xp6yKSlDNXUX7csMgSgIZSi-b58ACSOJ_lHXmYPRyP2eueHjhX2PAZ-ZmRCnn3eFcsOv1DI9Ej9cAvT4RgwrtSjjS0eM?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/data-structures/dsa-linked-lists-guide.html?utm_source=chatgpt.com)

### **3.6 Comparison of Iterator Categories**

|Feature|Input|Output|Forward|Bidirectional|Random Access|
|---|---|---|---|---|---|
|Read|Yes|No|Yes|Yes|Yes|
|Write|No|Yes|Yes*|Yes*|Yes*|
|Forward|Yes|Yes|Yes|Yes|Yes|
|Backward|No|No|No|Yes|Yes|
|Direct jumps|No|No|No|No|Yes|
|Multiple passes|No guarantee|No guarantee|Yes|Yes|Yes|

_Writing depends on whether the iterator is mutable or constant._

### **Common STL container iterator categories**

|Container|Iterator category|
|---|---|
|`vector`|Random access|
|`array`|Random access|
|`deque`|Random access|
|`list`|Bidirectional|
|`forward_list`|Forward|
|`map`|Bidirectional|
|`set`|Bidirectional|
|`unordered_map`|Forward|
|`unordered_set`|Forward|

**Important C++20 distinction:** Contiguous iterators form a stronger category than random access iterators. For example, `vector` iterators are contiguous, while `deque` iterators are random access but not contiguous.

## **4. Function Objects (Functors)**

### **4.1 What is a function object?**

A function object, commonly called a _functor_, is an object that can be used like a function.

It is created by defining a class or struct and overloading the function call operator:

```
operator()
```

### **Basic example**

```cpp
#include <iostream>

struct SquareFunctor {

    int operator()(int x) const {
        return x * x;
    }

};

int main() {

    SquareFunctor square;

    std::cout << square(5);

    return 0;
}
```

Output:

```
25
```

### **Understanding the code**

First, we define a structure:

```cpp
struct SquareFunctor
```

Then we overload the function call operator:

```cpp
int operator()(int x) const
```

This makes the object callable like a normal function.

```cpp
SquareFunctor square;
```

Creates an object.

```cpp
square(5);
```

Internally invokes:

```cpp
square.operator()(5);
```

The result is:

```
25
```

### **4.2 Why use function objects?**

Function objects have several advantages.

1. They can store internal state.
    
2. They can be reused.
    
3. They work naturally with STL algorithms.
    
4. They can provide customized behavior.
    
5. They can be optimized by the compiler, often through inlining.
    

### **Example: A functor with state**

Suppose we want to multiply every number by a configurable multiplier.

```cpp
#include <iostream>

struct Multiplier {

    int factor;

    Multiplier(int f) : factor(f) {}

    int operator()(int x) const {
        return x * factor;
    }

};

int main() {

    Multiplier multiplyBy3(3);

    std::cout << multiplyBy3(10) << "\n";

    Multiplier multiplyBy5(5);

    std::cout << multiplyBy5(10) << "\n";

    return 0;
}
```

Output:

```
30
50
```

Here, the functor stores a value called `factor`.

This is something that an ordinary function cannot do through its own local state between calls without using external or static state.

### **4.3 Using functors with STL algorithms**

One of the most important applications of functors is customizing STL algorithms.

Example: Sorting numbers in descending order.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

struct Descending {

    bool operator()(int a, int b) const {
        return a > b;
    }

};

int main() {

    std::vector<int> numbers = {
        5, 2, 8, 1, 9
    };

    std::sort(
        numbers.begin(),
        numbers.end(),
        Descending()
    );

    for (int x : numbers) {
        std::cout << x << " ";
    }

    return 0;
}
```

Output:

```
9 8 5 2 1
```

The functor determines how the sorting algorithm compares two values.

## **5. Lambda Expressions**

### **5.1 What is a lambda expression?**

A lambda is an anonymous function that can be defined directly where it is needed.

It is particularly useful when a small function is required temporarily.

General syntax:

```cpp
[capture](parameters) -> return_type {
    // Function body
};
```

Example:

```cpp
auto add = [](int a, int b) {
    return a + b;
};

std::cout << add(10, 20);
```

Output:

```
30
```

Here:

- `[]` is the capture clause.
    
- `(int a, int b)` contains parameters.
    
- `{}` contains the function body.
    
- `auto` stores the compiler-generated lambda type.
    

### **5.2 Understanding lambda capture**

Capture determines how a lambda accesses variables from its surrounding scope.

Consider:

```cpp
int multiplier = 5;

auto multiply = [multiplier](int x) {
    return x * multiplier;
};
```

Output for `multiply(10)`:

```
50
```

The lambda captures `multiplier` by value.

### **Capture types**

|Capture|Meaning|
|---|---|
|`[]`|Capture nothing|
|`[x]`|Capture x by value|
|`[&x]`|Capture x by reference|
|`[=]`|Capture used local variables by value|
|`[&]`|Capture used local variables by reference|
|`[this]`|Capture the current object pointer|
|`[*this]`|Capture a copy of the current object (C++17)|

### **Example: Capture by value**

```cpp
int x = 10;

auto show = [x]() {
    std::cout << x;
};

x = 50;

show();
```

Output:

```
10
```

The lambda stores its own copy of `x`.

### **Example: Capture by reference**

```cpp
int x = 10;

auto show = [&x]() {
    std::cout << x;
};

x = 50;

show();
```

Output:

```
50
```

The lambda accesses the original variable.

### **Example: Mutable lambda**

A lambda capturing by value cannot normally modify its captured copy because its call operator is `const` by default.

Use `mutable` to allow modification:

```cpp
int x = 10;

auto increment = [x]() mutable {
    x++;
    return x;
};

std::cout << increment() << "\n";
std::cout << increment() << "\n";

std::cout << x;
```

Output:

```
11
12
10
```

The original `x` remains unchanged.

### **5.3 Lambda vs Function Object**

|Feature|Function Object|Lambda|
|---|---|---|
|Definition|Class or struct|Inline expression|
|Syntax|More verbose|Concise|
|State|Class members|Captured variables|
|Reusability|Excellent|Can be stored and reused|
|Best use|Complex reusable behavior|Short, local behavior|

A lambda is essentially an object of a compiler-generated type with a function call operator.

Therefore, lambdas and functors are closely related concepts.

## **6. Modern C++20 Ranges**

### **6.1 What are ranges?**

C++20 introduced the Ranges library to make working with collections more expressive.

Traditionally, STL algorithms require two iterators:

```cpp
std::sort(numbers.begin(), numbers.end());
```

Ranges allow algorithms to accept a range directly:

```cpp
std::ranges::sort(numbers);
```

A range is generally an object that provides a beginning and an end iterator.

Examples include:

- Vectors.
    
- Arrays.
    
- Lists.
    
- Views.
    
- Other suitable iterable objects.
    

The biggest advantage is that ranges make it easier to combine multiple operations.

### **6.2 Traditional approach vs ranges**

Suppose we have:

```cpp
std::vector<int> numbers = {
    1, 2, 3, 4, 5
};
```

We want to square every number.

### **Traditional approach**

```cpp
std::vector<int> result;

for (int x : numbers) {
    result.push_back(x * x);
}
```

Output:

```
1 4 9 16 25
```

### **C++20 range approach**

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        1, 2, 3, 4, 5
    };

    auto result =
        numbers | std::views::transform(
            [](int x) {
                return x * x;
            }
        );

    for (int x : result) {
        std::cout << x << " ";
    }

    return 0;
}
```

Output:

```
1 4 9 16 25
```

Notice this expression:

```cpp
numbers | std::views::transform(...)
```

The pipe operator `|` connects the original data to a transformation operation.

This is called a pipeline.

### **6.3 Understanding** `std::views::transform`

Transform applies a function to each element of a range.

Example:

```cpp
std::vector<int> values = {1, 2, 3, 4};

auto squared = values | std::views::transform(
    [](int x) {
        return x * x;
    }
);
```

The resulting view represents:

```
1 4 9 16
```

**Important:** `transform` normally creates a lazy view rather than immediately creating a new vector.

This means the transformation is evaluated as elements are accessed.

For example:

```cpp
for (int x : squared) {
    std::cout << x << " ";
}
```

The values are calculated during iteration.

If you need an actual vector:

```cpp
std::vector<int> result;

for (int x : squared) {
    result.push_back(x);
}
```

### **6.4 Filtering with** `std::views::filter`

Suppose we want only even numbers.

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        1, 2, 3, 4, 5, 6, 7, 8
    };

    auto evenNumbers =
        numbers | std::views::filter(
            [](int x) {
                return x % 2 == 0;
            }
        );

    for (int x : evenNumbers) {
        std::cout << x << " ";
    }

    return 0;
}
```

Output:

```
2 4 6 8
```

The lambda returns:

- `true` if the element is even.
    
- `false` if the element is odd.
    

Only elements satisfying the condition are included in the view.

### **6.5 Combining multiple range operations**

This is where ranges become particularly powerful.

Suppose we want to:

1. Start with a collection of integers.
    
2. Select only even numbers.
    
3. Square those numbers.
    
4. Print the result.
    

### **Complete example**

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        1, 2, 3, 4, 5, 6, 7, 8
    };

    auto result =
        numbers
        | std::views::filter(
            [](int x) {
                return x % 2 == 0;
            }
        )
        | std::views::transform(
            [](int x) {
                return x * x;
            }
        );

    for (int x : result) {
        std::cout << x << " ";
    }

    return 0;
}
```

Output:

```
4 16 36 64
```

**Understanding the pipeline**


<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 486" width="80%" style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;">
  <!-- Outer Card -->
  <rect x="2" y="2" width="676" height="482" rx="14" fill="#ffffff" stroke="#e0e0e0" stroke-width="1.5"/>

  <!-- Title -->
  <text x="20" y="36" font-size="16" font-weight="600" fill="#111111">Understanding the pipeline</text>

  <!-- Step 1: Original data -->
  <rect x="20" y="54" width="640" height="74" rx="10" fill="#eef3ff"/>
  <text x="340" y="82" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Original data</text>
  <rect x="256" y="92" width="168" height="24" rx="4" fill="#f1f3f5"/>
  <text x="340" y="109" font-size="14" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" text-anchor="middle" fill="#111111">1 2 3 4 5 6 7 8</text>

  <!-- Arrow 1 -->
  <text x="340" y="152" font-size="18" text-anchor="middle" fill="#5f6368">↓</text>

  <!-- Step 2: Filter even numbers -->
  <rect x="20" y="168" width="640" height="74" rx="10" fill="#e6f4ee"/>
  <text x="340" y="196" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Filter even numbers</text>
  <rect x="292" y="206" width="96" height="24" rx="4" fill="#f1f3f5"/>
  <text x="340" y="223" font-size="14" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" text-anchor="middle" fill="#111111">2 4 6 8</text>

  <!-- Arrow 2 -->
  <text x="340" y="266" font-size="18" text-anchor="middle" fill="#5f6368">↓</text>

  <!-- Step 3: Transform: x × x -->
  <rect x="20" y="282" width="640" height="74" rx="10" fill="#f5ebff"/>
  <text x="340" y="310" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Transform: x × x</text>
  <rect x="282" y="320" width="116" height="24" rx="4" fill="#f1f3f5"/>
  <text x="340" y="337" font-size="14" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" text-anchor="middle" fill="#111111">4 16 36 64</text>

  <!-- Arrow 3 -->
  <text x="340" y="380" font-size="18" text-anchor="middle" fill="#5f6368">↓</text>

  <!-- Step 4: Final output -->
  <rect x="20" y="396" width="640" height="74" rx="10" fill="#e6f4ee"/>
  <text x="340" y="424" font-size="15" font-weight="600" text-anchor="middle" fill="#111111">Final output</text>
  <rect x="282" y="434" width="116" height="24" rx="4" fill="#f1f3f5"/>
  <text x="340" y="451" font-size="14" font-family="ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace" text-anchor="middle" fill="#111111">4 16 36 64</text>
</svg>

This programming style is closely related to functional programming.

## **7. Important Range Views**

Here are some useful C++20 range operations.

|Range operation|Purpose|Example|
|---|---|---|
|`views::filter`|Select elements|Keep even numbers|
|`views::transform`|Transform elements|Square numbers|
|`views::take`|Take first n elements|First 5 numbers|
|`views::drop`|Skip first n elements|Skip first 3|
|`views::reverse`|Reverse traversal|Read backward|
|`views::iota`|Generate sequences|1, 2, 3, 4...|
|`views::take_while`|Take while condition is true|Stop at first negative|
|`views::drop_while`|Skip while condition is true|Skip initial zeros|

### **Example:** `views::take`

```cpp
#include <iostream>
#include <vector>
#include <ranges>

int main() {

    std::vector<int> numbers = {
        10, 20, 30, 40, 50, 60
    };

    auto result = numbers | std::views::take(3);

    for (int x : result) {
        std::cout << x << " ";
    }
}
```

Output:

```
10 20 30
```

### **Example:** `views::reverse`

```cpp
std::vector<int> numbers = {1, 2, 3, 4, 5};

auto reversed = numbers | std::views::reverse;

for (int x : reversed) {
    std::cout << x << " ";
}
```

Output:

```
5 4 3 2 1
```

### **Example:** `views::iota`

```
#include <iostream>
#include <ranges>

int main() {

    for (int x : std::views::iota(1, 6)) {
        std::cout << x << " ";
    }

}
```

Output:

```
1 2 3 4 5
```

The second argument is the exclusive upper bound.

## **8. Integrating Iterators, Functors, and Ranges**

Now let's combine all three concepts into one practical application.

Suppose we are processing student examination scores.

Our requirements:

1. Store examination scores.
    
2. Select scores greater than or equal to 60.
    
3. Increase qualifying scores by 5.
    
4. Calculate the final average.
    

We can implement this using modern C++.

### **Complete program**

```cpp
#include <iostream>
#include <vector>
#include <ranges>
#include <numeric>

struct Bonus {

    int operator()(int score) const {
        return score + 5;
    }

};

int main() {

    std::vector<int> scores = {
        45, 55, 60, 70, 80, 90
    };

    Bonus addBonus;

    auto processed =
        scores
        | std::views::filter(
            [](int score) {
                return score >= 60;
            }
        )
        | std::views::transform(addBonus);

    int sum = 0;
    int count = 0;

    for (int score : processed) {

        std::cout << score << " ";

        sum += score;
        count++;

    }

    std::cout << "\n";

    if (count > 0) {
        std::cout << "Average: "
                  << static_cast<double>(sum) / count;
    }

    return 0;
}
```

Output:

```
65 75 85 95

Average: 80
```

### **What did we use?**

|Concept|Implementation|
|---|---|
|STL container|`std::vector`|
|Functor|`Bonus`|
|Lambda|Filtering scores|
|Range|Pipeline|
|Filter|Scores greater than or equal to 60|
|Transform|Add 5 bonus points|
|Iterator|Range-based loop internally traverses the view|

This example demonstrates how different STL features work together.

## **9. Performance and Efficiency Considerations**

Understanding performance is important when writing advanced C++ applications.

### **9.1 Iterator complexity**

|Operation|Complexity|
|---|---|
|Increment iterator `++it`|Usually O(1)|
|Decrement iterator `--it`|O(1), when supported|
|Random access `it + n`|O(1), when supported|
|Calculate distance for random access iterators|O(1)|
|Calculate distance for forward/bidirectional iterators|O(n)|

### **9.2 Lazy evaluation in ranges**

One major advantage of ranges is lazy evaluation.

Consider:

```cpp
auto result =
    numbers
    | std::views::filter(
        [](int x) { return x > 10; }
    )
    | std::views::transform(
        [](int x) { return x * 2; }
    );
```

The operations are not necessarily executed when `result` is created.

They are evaluated when the view is traversed.

Advantages:

- Avoids creating intermediate collections.
    
- Can reduce memory usage.
    
- Allows pipeline composition.
    
- Can process data incrementally.
    

However, lazy evaluation also means repeated traversal may repeat calculations.

Also, modifying the underlying container or using a view after the container's lifetime ends can invalidate the view.

### **9.3 Important performance warning**

Consider:

```cpp
auto result = numbers | std::views::filter(
    [](int x) {
        return x > 10;
    }
);
```

This does not create a separate vector.

If you need independent storage, explicitly materialize the results.

For example, in C++20:

```cpp
std::vector<int> output;

for (int x : result) {
    output.push_back(x);
}
```

## **10. Common Mistakes and Their Solutions**

|Mistake|Why it is wrong|Solution|
|---|---|---|
|Dereferencing `end()`|`end()` is not an element|Stop at `end()`|
|Using `--` on a forward iterator|Backward movement is unsupported|Use a bidirectional iterator|
|Using `it + n` on a list|List iterators do not support random access|Use `std::advance`|
|Forgetting lambda captures|Variables outside the lambda are inaccessible unless captured|Use `[x]` or `[&x]`|
|Assuming ranges create vectors|Views are often lazy and non-owning|Materialize when necessary|
|Using a view after its source is destroyed|The view may hold invalid references|Keep the source alive|
|Modifying data unexpectedly through reference capture|Lambda modifies the original variable|Choose capture mode carefully|
# Note 4: **Thread Fundamentals, Lifecycle Management, and Best Practices in C++**
  
### 1. What Are Threads and Why Do They Matter?

A **process** is a running program (for example, your web browser). A **thread** is the smallest unit of execution _inside_ a process. Think of a process as a kitchen and threads as individual chefs working inside it simultaneously—sharing the same ingredients (memory) while performing different tasks.

In C++, the `std::thread` class (from the `<thread>` header) lets you launch functions or callable objects to run concurrently with your `main()` function.

**Why use multithreading?**

- **Enhanced Responsiveness:** Offload slow background work (like saving a file or downloading data) to a separate thread so the main thread stays responsive to user input.
- **Improved Computation:** Split CPU-heavy work across multiple CPU cores so it finishes faster.
- **Parallel Processing:** Run multiple tasks truly simultaneously, increasing throughput for high-performance software like games and real-time systems.

### 2. Thread Lifecycle Management

Every thread has a lifecycle: it is **created**, it **executes**, and it must be properly **cleaned up** before its `std::thread` object is destroyed.

#### Creating a Thread

You create a thread by passing a function (or callable object like a lambda) to `std::thread`:

```cpp
#include <iostream>
#include <thread>

void printTask() {
    std::cout << "Hello from a worker thread!\n";
}

int main() {
    // 1. Create and start the thread running printTask
    std::thread t1(printTask);

    // 2. Wait for t1 to finish before continuing
    t1.join();

    std::cout << "Main thread finished.\n";
    return 0;
}
```

#### Joining vs. Detaching Threads

Before a `std::thread` object goes out of scope, you **must** decide whether to `join()` or `detach()` it. Otherwise, C++ calls `std::terminate()` and crashes your program.

| **Method**        | **What it does**                                                                         | **When to use**                                                                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`t1.join()`**   | Blocks the calling thread (e.g., `main`) until `t1` finishes executing.                  | **Most of the time.** Guarantees orderly shutdown and safe resource cleanup.                                                                                         |
| **`t1.detach()`** | Separates `t1` from the `std::thread` object so it runs independently in the background. | Rare cases like fire-and-forget daemon tasks. **Caution:** Once detached, a thread cannot be joined later, making resource cleanup and safe termination much harder. |

### 3. Handling Exceptions Safely (RAII & `ThreadGuard`)

If an exception is thrown _between_ creating a thread and calling `t1.join()`, the `join()` line is skipped and the program crashes when `t1` is destroyed.

To prevent this, C++ uses **RAII (Resource Acquisition Is Initialization)**: wrap the thread in a small class whose destructor automatically calls `join()` whenever the object leaves scope—even if an exception occurs.


```cpp
#include <iostream>
#include <thread>

class ThreadGuard {
public:
    explicit ThreadGuard(std::thread& t) : t_(t) {}

    ~ThreadGuard() {
        // Only join if the thread hasn't already been joined or detached
        if (t_.joinable()) {
            t_.join();
        }
    }

    // Prevent copying so two guards don't manage the same thread
    ThreadGuard(const ThreadGuard&) = delete;
    ThreadGuard& operator=(const ThreadGuard&) = delete;

private:
    std::thread& t_;
};

void doWork() {
    std::cout << "Working...\n";
}

int main() {
    std::thread t(doWork);
    ThreadGuard guard(t); // Guarantees t.join() runs when main() exits

    // Even if an exception were thrown here, ~ThreadGuard() still joins t.
    return 0;
}
```

**Best Practices for Thread Management:**

- **Minimalist Thread Usage:** Don't spawn unnecessary threads. Creating and switching between too many threads causes overhead and resource contention.
    
- **Resource Management:** Carefully manage shared memory and locks to avoid leaks and bottlenecks.
    
- **Resource Cleanup:** Always release resources like file descriptors and handles so other threads don't starve.

### 4. Common Threading Pitfalls & How to Fix Them

Because threads share the same memory space, two threads interacting with the same data at the same time can cause subtle bugs.
#### Race Conditions

A **race condition** happens when two or more threads read and modify the same shared data simultaneously, making the final result depend on unpredictable timing.

- **The Fix — Mutexes (`std::mutex`):** A mutex (mutual exclusion) acts like a lock on a room. Only one thread can lock it and enter the "critical section" (the code accessing shared data) at a time.
    

```cpp
#include <iostream>
#include <thread>
#include <mutex>

int counter = 0;
std::mutex myMutex;

void increment() {
    for (int i = 0; i < 10000; ++i) {
        myMutex.lock();
        ++counter;          // Critical section: safe because only 1 thread is here
        myMutex.unlock();
    }
}
```

_(In modern C++, you'll typically use `std::lock_guard<std::mutex>` instead of manual `.lock()` / `.unlock()` for the same RAII exception safety.)_

#### Deadlocks

A **deadlock** occurs when two or more threads wait forever for each other to release a resource. For example:

- Thread A locks `mutex1` and waits for `mutex2`.
    
- Thread B locks `mutex2` and waits for `mutex1`.
    
- Neither can proceed, and the program freezes permanently.
    
- **The Fix:** Avoid complex nested locking, and always acquire multiple mutexes in the **exact same consistent order** across all threads.

#### Consistency & Synchronization

When threads need to coordinate _without_ wasting CPU cycles constantly checking a variable in a loop:

- **Atomic Operations:** For simple shared data (like counters or flags), atomic operations guarantee each read/write completes in a single, uninterruptible step without needing a full mutex.
    
- **Condition Variables (`std::condition_variable`):** Let a thread go to sleep until another thread notifies it that a specific condition is true.

```cpp
#include <mutex>
#include <condition_variable>

std::condition_variable condVar;
std::mutex mut;
bool dataReady = false;

void waitForData() {
    std::unique_lock<std::mutex> lock(mut);
    // Sleeps until dataReady is true, automatically releasing the mutex while waiting
    condVar.wait(lock, [] { return dataReady; });
    // Proceeds safely once notified and dataReady == true
}
```

### Quick Cheat Sheet

|**Concept**|**Core Idea**|**C++ Tool**|
|---|---|---|
|**Thread**|Smallest unit of concurrent execution inside a process|`std::thread`|
|**Join**|Wait for a thread to finish before continuing|`t.join()`|
|**Detach**|Let a thread run independently in the background|`t.detach()`|
|**RAII Guard**|Auto-join a thread on scope exit/exception|Custom `ThreadGuard` class|
|**Race Condition**|Unpredictable state from simultaneous unsynchronized writes|`std::mutex`|
|**Deadlock**|Circular wait where threads freeze forever|Lock in consistent order|
|**Condition Variable**|Sleep until another thread signals a condition is met|`std::condition_variable`|

# Note 5: **Synchronization Primitives, Deadlock Prevention, and Thread-Safe Design**. 
  
### 1. Why Synchronization Matters: The Race Condition

Think of multiple people trying to write on the exact same sheet of paper at the same time—the result becomes unreadable.

In C++, when multiple threads read and modify the same shared data concurrently without coordination, you get a **race condition**. The final value of your data depends unpredictably on the exact order in which the operating system schedules the threads.

**Critical Section:** The specific block of code that accesses shared resources (like a global variable, a file, or a shared object). Only one thread should execute this section at a time.

### 2. Synchronization Primitives (The Building Blocks)

#### A. Mutexes and `std::lock_guard`

A **mutex** (short for _mutual exclusion_) acts like a lock on a door. Before entering the critical section, a thread must lock the mutex. If another thread tries to enter while it is locked, it has to wait until the first thread unlocks it.

Instead of manually calling `lock()` and `unlock()` (which is error-prone if an exception occurs or a function returns early), modern C++ uses **RAII** (Resource Acquisition Is Initialization) via `std::lock_guard`:

```cpp
#include <mutex>

std::mutex mtx;
int sharedCounter = 0;

void criticalSection() {
    // Mutex is automatically locked here
    std::lock_guard<std::mutex> lock(mtx);
    
    // Safe zone: only one thread can be here at a time
    sharedCounter++;
    
} // 'lock' goes out of scope here, automatically unlocking 'mtx'
```

#### B. Types of Mutexes in C++

Different scenarios need different locking behaviors:

| **Mutex Type**         | **When to Use It**                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `std::mutex`           | General-purpose exclusive access. One thread at a time.                                                                         |
| `std::recursive_mutex` | When the **same thread** needs to lock the same mutex multiple times (e.g., in recursive functions) without deadlocking itself. |
| `std::shared_mutex`    | Read-heavy workloads. Allows **multiple threads to read** simultaneously, or **one thread to write** exclusively.               |

#### C. Condition Variables (Coordinating Threads)

Sometimes you don't just want to protect data—you want a thread to **wait** until another thread finishes a task or changes a state.

Using a loop to repeatedly check a flag wastes CPU power ("busy waiting"). A **condition variable** (`std::condition_variable`) lets a thread go to sleep and wake up only when notified.

```cpp
#include <mutex>
#include <condition_variable>

std::condition_variable cv;
std::mutex cv_mtx;
bool ready = false;

// Thread 1: Waits for work
void waitForTask() {
    // std::unique_lock is required here (unlike lock_guard) 
    // because cv.wait needs to temporarily unlock the mutex while sleeping
    std::unique_lock<std::mutex> lock(cv_mtx);
    
    // Sleeps until ready == true (protects against spurious wakeups)
    cv.wait(lock, []{ return ready; });
    
    // Once woken up and 'ready' is true, mutex is locked again. Do work here.
}

// Thread 2: Signals that work is ready
void signalTask() {
    {
        std::lock_guard<std::mutex> lock(cv_mtx);
        ready = true;
    } // Unlock before notifying (good practice)
    cv.notify_one(); // Wakes up one waiting thread
}
```

> **Key Detail:** Notice that `waitForTask()` uses `std::unique_lock` instead of `std::lock_guard`. That is because `cv.wait()` must unlock the mutex while the thread sleeps (so `signalTask()` can actually acquire it and set `ready = true`), and then re-lock it when waking up.

### 3. Deadlocks and How to Prevent Them

#### What is a Deadlock?

A **deadlock** happens when two or more threads are permanently stuck waiting for each other to release resources.

- **Classic Example:**
    
    - Thread 1 locks **Mutex A**, then tries to lock **Mutex B**.
        
    - Thread 2 locks **Mutex B**, then tries to lock **Mutex A**.
        
    - Neither thread can proceed—they wait forever.

#### 3 Prevention Strategies

1. **Resource Hierarchies (Lock Ordering):** Always acquire multiple locks in the exact same predefined order across your entire program (e.g., always lock `mutexA` before `mutexB`). This makes circular waiting impossible.
    
2. **Lock Timeouts:** Give up and retry later if a lock cannot be acquired within a certain time limit (using `std::timed_mutex` or `try_lock_for`).
    
3. **Avoid Nested Locks:** Keep locking simple. Whenever possible, avoid holding more than one lock at the same time.
    

#### Locking Multiple Mutexes Safely with `std::lock`

C++ provides `std::lock()` to lock multiple mutexes at once using a deadlock-avoidance algorithm:

```cpp
#include <mutex>

std::mutex mutexA, mutexB;

void processOne() {
    // Locks both mutexes safely without deadlocking
    std::lock(mutexA, mutexB);
    
    // std::adopt_lock tells lock_guard: "I already locked this, just unlock it when you go out of scope"
    std::lock_guard<std::mutex> lockA(mutexA, std::adopt_lock);
    std::lock_guard<std::mutex> lockB(mutexB, std::adopt_lock);
    
    // Safely access shared resources protected by both mutexA and mutexB
}
```

### 4. Designing Thread-Safe Structures

Instead of forcing every developer to remember to lock mutexes before touching shared data, you should design your classes to be thread-safe by default.

#### Core Design Principles

- **Immutable Data:** If data never changes after initialization, multiple threads can read it simultaneously with zero locks and zero risk.
    
- **Encapsulation:** Keep shared data `private` and force all reads/writes through `public` methods that manage the synchronization internally.
    
- **Atomic Operations:** For simple types (like counters or boolean flags), use `std::atomic` to perform lock-free, thread-safe updates faster than a mutex.

#### Example: A Thread-Safe Counter Class

Here is how encapsulation and `mutable` mutexes work together:

```cpp
#include <mutex>

class ThreadSafeCounter {
public:
    void increment() {
        std::lock_guard<std::mutex> lock(mtx_);
        ++counter_;
    }
    
    int getValue() const {
        std::lock_guard<std::mutex> lock(mtx_);
        return counter_;
    }
    
private:
    // 'mutable' allows locking inside const member functions like getValue()
    mutable std::mutex mtx_;
    int counter_ = 0;
};
```

- **Why is `mtx_` marked `mutable`?** Because `getValue()` is a `const` method (it promises not to modify the object's state). However, locking and unlocking a mutex modifies the mutex itself. Marking `mtx_` as `mutable` tells the compiler it's okay to lock it inside a `const` method.

# Note 6:  **Asynchronous Programming**, **Thread Pools**, and **Lock-Free Programming**.

## 1. Asynchronous Programming (Futures & Promises)

### The Core Idea

Normally, code runs **synchronously**—line by line, waiting for each step to finish before starting the next. **Asynchronous programming** lets you launch a slow task on a separate thread so your main thread can keep doing useful work instead of freezing.

> **Coffee Shop Analogy:** When you order coffee, the cashier gives you a **receipt/buzzer** (`std::future`). You don't stand frozen at the counter staring at the espresso machine; you sit down and check your phone. Meanwhile, the barista (`std::promise`) makes the drink and fulfills your order by ringing the buzzer.

### Key Components

- **`std::promise<T>` (The Producer):** Lives in the worker thread. It promises to eventually deliver a value of type `T` via `set_value()`.
    
- **`std::future<T>` (The Consumer):** Lives in the main thread. It holds the handle to receive that value later via `.get()`. If the value isn't ready yet, `.get()` pauses (blocks) until it is.

### Annotated Example

```cpp
#include <future>
#include <iostream>
#include <thread>

// 1. Worker function receives the promise by rvalue reference (&&)
void asyncTask(std::promise<int>&& promise) {
    int result = 42;           // Pretend this is a slow calculation
    promise.set_value(result); // Fulfill the promise!
}

int main() {
    // 2. Create the promise-future pair
    std::promise<int> promise;
    std::future<int> future = promise.get_future();

    // 3. Move the promise into a new thread (promises can't be copied)
    std::thread t(asyncTask, std::move(promise));
    t.detach(); // Let the thread run independently

    // --- Main thread could do other work right here ---

    // 4. Retrieve the result (waits if asyncTask isn't done yet)
    std::cout << "The result is: " << future.get() << std::endl;
    return 0;
}
```

- **Why `std::move(promise)`?** A promise represents a _unique_ one-time delivery. Moving it transfers ownership to the worker thread without making a copy.
    
- **Why `t.detach()`?** It tells C++ not to crash when `main()` finishes without calling `t.join()`. (In production code, `t.join()` is usually safer to avoid lifetime bugs.)

## 2. Thread Pools

### The Core Idea

Creating and destroying OS threads is expensive—it takes time and memory. If a web server handles 1,000 requests per second and spawns a brand-new thread for each one, it wastes more time managing threads than doing actual work.

A **Thread Pool** creates a fixed number of reusable **worker threads** once at startup. They sit in a loop waiting for tasks in a shared queue, execute them, and go right back to waiting for the next task.

> **Restaurant Kitchen Analogy:** Instead of hiring a new chef for every single order and firing them when the plate leaves the kitchen, you hire 4 chefs (**worker threads**). Orders are clipped onto a ticket rail (**task queue**), and whichever chef is free grabs the next ticket.

### Key Building Blocks

|**Component**|**Role in the Thread Pool**|
|---|---|
|**`workers`** (`std::vector<std::thread>`)|The fixed team of reusable threads.|
|**`tasks`** (`std::queue<std::function<void()>>`)|Waiting line of jobs to run.|
|**`queueMutex`** (`std::mutex`)|Ensures only one thread modifies `tasks` at a time.|
|**`condition`** (`std::condition_variable`)|Lets idle workers sleep and wakes them up when a new task arrives.|
|**`stop`** (`bool`)|Flag to tell workers to shut down gracefully.|

### Annotated Example


```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <queue>
#include <mutex>
#include <condition_variable>
#include <functional>

class ThreadPool {
    std::vector<std::thread> workers;
    std::queue<std::function<void()>> tasks;
    std::mutex queueMutex;
    std::condition_variable condition;
    bool stop;

public:
    // Constructor: launch `threads` worker threads
    ThreadPool(size_t threads) : stop(false) {
        for (size_t i = 0; i < threads; ++i) {
            workers.emplace_back([this] {
                while (true) {
                    std::function<void()> task;

                    { // <-- Critical section scope (locks mutex)
                        std::unique_lock<std::mutex> lock(this->queueMutex);

                        // Sleep until there is a task OR the pool is stopping
                        this->condition.wait(lock, [this] {
                            return this->stop || !this->tasks.empty();
                        });

                        // Exit the thread only if stopping AND no tasks left
                        if (this->stop && this->tasks.empty())
                            return;

                        // Grab the next task from the front of the queue
                        task = std::move(this->tasks.front());
                        this->tasks.pop();
                    } // <-- Lock is automatically released here!

                    // Run the task OUTSIDE the lock so other threads can grab work
                    task();
                }
            });
        }
    }

    // Add a new task to the queue
    template<class F>
    void enqueue(F&& f) {
        {
            std::unique_lock<std::mutex> lock(queueMutex);
            tasks.emplace(std::forward<F>(f));
        }
        condition.notify_one(); // Wake up one sleeping worker
    }

    // Destructor: stop accepting work and wait for workers to finish
    ~ThreadPool() {
        {
            std::unique_lock<std::mutex> lock(queueMutex);
            stop = true;
        }
        condition.notify_all(); // Wake up ALL workers so they can exit
        for (std::thread& worker : workers)
            worker.join();
    }
};

int main() {
    ThreadPool pool(4); // 4 reusable worker threads
    pool.enqueue([] { std::cout << "Task 1" << std::endl; });
    pool.enqueue([] { std::cout << "Task 2" << std::endl; });
    pool.enqueue([] { std::cout << "Task 3" << std::endl; });
    pool.enqueue([] { std::cout << "Task 4" << std::endl; });
    return 0;
}
```

- **Why the extra `{ ... }` braces?** Those create a narrow scope for `std::unique_lock`. The lock is released immediately after popping the task so `task()` runs in parallel without blocking the queue.

## 3. Lock-Free Programming (Atomics)

### The Core Idea

When two threads update a regular variable (`int x = 0; ++x;`) at the exact same time, they can overwrite each other's changes (a **race condition**). Usually, we fix this with a `std::mutex`, which forces threads to wait in line.

**Lock-free programming** avoids mutexes entirely by using **atomic operations** (`std::atomic`). An atomic operation is indivisible—the CPU guarantees it happens in one uninterruptible step. No other thread can sneak in halfway through.

> **Turnstile vs. Door Lock Analogy:** A mutex is like locking a bathroom door—everyone else has to wait outside until you finish. An atomic operation is like a mechanical click-counter at a stadium gate—two steps happen so cleanly in hardware that no count is ever lost, without making people wait for a key.
### Annotated Example

C++

```cpp
#include <atomic>
#include <thread>
#include <iostream>

// Atomic integer: safe to read/write from multiple threads without a mutex
std::atomic<int> sharedValue{0};

void increment() {
    for (int i = 0; i < 100; ++i) {
        ++sharedValue; // Guaranteed atomic increment (read-modify-write)
    }
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);

    // Wait for both threads to finish before printing
    t1.join();
    t2.join();

    // Always prints 200 (a plain `int` could give less due to race conditions!)
    std::cout << "Final value: " << sharedValue.load() << std::endl;
    return 0;
}
```

- **Why `.load()`?** It explicitly performs an atomic read of `sharedValue`.
    
- **When to use atomics vs. mutexes?** Use `std::atomic` for simple shared state like counters, flags, or pointers. Use `std::mutex` when you need to protect complex multi-step operations (like modifying a `std::queue`).
    

## Quick Comparison

- **Futures & Promises:** Best for passing a **single result** from one async task back to another thread.
    
- **Thread Pools:** Best for executing **many tasks** efficiently without paying the cost of creating new threads each time.
    
- **Lock-Free / Atomics:** Best for **fast, simple shared updates** (like counters) where mutex overhead would slow things down.

# Note 7: C++17 Features, C++20 Capabilities, and Language Evolution

### 1. Why Modern C++ Matters

- **Goals:** Improve safety, expressiveness, maintainability, and runtime/compile-time efficiency while preserving backward compatibility.
    
- **Trajectory:** Stronger parallelism support, safer abstractions, richer standard library utilities, and clearer compile-time diagnostics.
### 2. C++17 Features

#### Structured Bindings

- **Concept:** Unpack tuples, pairs, or structs directly into named variables instead of indexing (`.first`/`.second` or `std::get<N>`).

- **Best for:** Functions returning multiple values or clean deconstruction.

- **Example:**
    
    ```cpp
    #include <iostream>
    #include <tuple>
    
    int main() {
        auto [x, y, z] = std::make_tuple(1, 2.5, "Hello");
        std::cout << x << ", " << y << ", " << z << '\n';
    }
    ```

#### `if constexpr`

- **Concept:** Compile-time conditional branching inside templates. Discarded branches are not instantiated as runtime paths.
    
- **Best for:** Type-specific template logic without runtime overhead or SFINAE clutter.
    
- **Example:**
    
    ```cpp
    #include <type_traits>
    
    template <typename T>
    void process(T val) {
        if constexpr (std::is_integral<T>::value) {
            // Compile-time path for integral types
        } else {
            // Compile-time path for non-integral types
        }
    }
    ```

#### `std::optional`

- **Concept:** Represents a value that may or may not be present without falling back to raw pointers or sentinel values.
    
- **Best for:** Nullable return values where you want explicit presence/absence checks.
    
- **Example:**

    ```cpp
    #include <iostream>
    #include <optional>
    #include <vector>
    
    std::optional<int> findValue(const std::vector<int>& vec, int target) {
        for (int num : vec) {
            if (num == target) return num;
        }
        return std::nullopt;
    }
    
    int main() {
        std::vector<int> someVector{1, 3, 5};
        auto result = findValue(someVector, 3);
        if (result) {
            std::cout << "Found: " << *result << '\n';
        } else {
            std::cout << "Not found\n";
        }
    }
    ```

#### `std::variant`

- **Concept:** Type-safe discriminated union that holds one value from a fixed set of types at a time.
    
- **Best for:** Heterogeneous values (e.g., config entries, AST nodes) visited safely via `std::visit`.
    
- **Example:**
    
    ```cpp
    #include <iostream>
    #include <string>
    #include <variant>
    
    int main() {
        std::variant<int, float, std::string> data;
        data = "Hello, World";
        std::visit([](const auto& arg) { std::cout << arg << '\n'; }, data);
    }
    ```

### 3. C++20 Capabilities

#### Concepts

- **Concept:** Named compile-time predicates that constrain template parameters.
    
- **Best for:** Self-documenting generic APIs and readable compiler errors instead of deep template instantiation traces.
    
- **Example:**
    
    ```cpp
    #include <type_traits>
    
    template <typename T>
    concept Integral = std::is_integral<T>::value;
    
    template <Integral T>
    T add(T a, T b) {
        return a + b;
    }
    ```
    
#### Ranges

- **Concept:** Composable, lazy views and range-based algorithms chained with the pipe operator (`|`).
    
- **Best for:** Declarative data-transformation pipelines with less boilerplate.
    
- **Example:**
    
    ```cpp
    #include <iostream>
    #include <ranges>
    #include <vector>
    
    int main() {
        std::vector<int> vec = {1, 2, 3, 4, 5};
        auto evenSquares = vec
            | std::views::filter([](int n) { return n % 2 == 0; })
            | std::views::transform([](int n) { return n * n; });
    
        for (int n : evenSquares) {
            std::cout << n << " ";
        }
    }
    ```
    

#### Coroutines

- **Concept:** Functions that can suspend and resume execution, backed by a `promise_type` and awaiter interface.
    
- **Best for:** Asynchronous or generator-style workflows without hand-written state machines.
    
- **Example (from reading):**
    
    ```cpp
    #include <coroutine>
    
    template <typename T>
    class SimpleCoroutine {
    public:
        struct promise_type {
            T value;
            SimpleCoroutine get_return_object() { return SimpleCoroutine{this}; }
            std::suspend_always initial_suspend() { return {}; }
            std::suspend_always final_suspend() noexcept { return {}; }
            void return_value(T val) { value = val; }
            void unhandled_exception() {}
        };
        bool await_ready() { return false; }
        void await_suspend(std::coroutine_handle<>) {}
        T await_resume() { return p_->value; }
    private:
        promise_type* p_;
        explicit SimpleCoroutine(promise_type* p) : p_(p) {}
    };
    ```
    

### 4. Language Evolution Snapshot (C++11 → C++20)

|**Standard**|**Core Shift**|**Highlights in Reading**|
|---|---|---|
|**C++11**|Modern baseline|Smart pointers, lambdas|
|**C++14**|Ergonomics & refinement|Relaxed `constexpr`, return type deduction|
|**C++17**|Safety & expressiveness|Structured bindings, `if constexpr`, `std::optional`, `std::variant`|
|**C++20**|Abstractions & async|Concepts, Ranges, Coroutines|

### 5. Quick Pitfalls & Review Checks

- **`std::optional` vs. `std::variant`:** Use `optional` for "value or nothing"; use `variant` for "type A or type B or type C".
    
- **`if constexpr`:** Remember it only prunes branches in templates where the condition depends on a template parameter; don't expect it to replace runtime feature flags.
    
- **Coroutines:** The reading's `SimpleCoroutine` is a minimal skeleton—in real code you also need lifetime/destruction management (`coroutine_handle::destroy()`) and proper `co_await`/`co_return` usage.

# Note 8: **Code Commenting, API Documentation, and Project Organization** 

## 1. Code Commenting

- **Purpose:** Clarifies intent, logic flow, and usage so code stays maintainable and reduces "mysteries" for teammates and future maintainers.
    
- **Practices:**
    
    - **Comment the _why_, not the _what_:** Skip obvious comments; explain non-trivial constraints or trade-offs.
        
    - **Maintain consistency:** Stick to one style (inline vs. block) across the codebase.
        
    - **Prefer self-documenting code:** Use clear names and structure first (`additionCount = firstVariable + secondVariable` over `c = a + b`).
        

## 2. API Documentation

- **Purpose:** Acts as the contract for callers—what an interface does, how to invoke it, and what to expect.
    
- **Practices:**
    
    - **Use generators:** Annotate headers/interfaces for tools like [Doxygen](https://www.doxygen.nl/) so docs stay closer to source changes.
        
    - **Target audiences:** Separate high-level overviews, developer details, and QA/test perspectives.
        
    - **Document examples & edge cases:** Show concrete calls, expected outputs, and atypical/error behavior.
        


```cpp
/**
 * @brief Calculates the interest for a given amount.
 * @param principal The principal amount
 * @param rate The interest rate as a decimal
 * @return double The calculated interest
 */
double calculateInterest(double principal, double rate);

// Example usage
double interest = calculateInterest(1000.0, 0.05); // Expected output: 50.0
```

## 3. Project Organization

- **Hierarchy:** Keep top-level guides separate from implementation notes:
    

```
Documentation/
├── Introduction.md
├── Getting_Started.md
├── API_Reference.md
└── Developer_Notes/
    ├── Contributing.md
    └── Design_Decisions.md
```

- **Audience separation:** Keep executive summaries distinct from developer-facing architecture notes.
- **Version control:** Update documentation alongside code changes and review it regularly.

# Note 8: **Memory Optimization, Algorithm Analysis, and Compiler Optimization** 
### 1. Memory Optimization Techniques

#### Cache-Friendly Data Layout

- **Concept:** The CPU cache acts like a well-organized library. When data is stored contiguously in memory, the CPU can load it in fewer cache lines, minimizing slow **cache misses** and speeding up data retrieval.
    
- **Best Practice:** Group related attributes together inside structs/classes so they sit side by side in memory.
    
- **Example:**

```cpp
struct Point3D {
    double x, y, z; // Stored contiguously in memory
};
```

#### Memory Pool Allocation

- **Concept:** Frequent dynamic memory allocation (`new`/`delete`) creates significant overhead and can become a bottleneck—especially in real-time systems where predictable performance is critical.
    
- **Solution:** Pre-allocate a fixed set of memory blocks up front and manage them with a free list, recycling blocks instead of repeatedly requesting memory from the OS.
    
- **Example:**

```cpp
class MemoryPool {
    std::vector<void*> freeList;
    size_t blockSize;
public:
    MemoryPool(size_t numBlocks, size_t blockSz) : blockSize(blockSz) {
        freeList.reserve(numBlocks);
        for (size_t i = 0; i < numBlocks; ++i) {
            freeList.push_back(operator new(blockSize));
        }
    }

    void* allocate() {
        if (freeList.empty()) {
            freeList.push_back(operator new(blockSize));
        }
        void* ptr = freeList.back();
        freeList.pop_back();
        return ptr;
    }

    void deallocate(void* ptr) {
        freeList.push_back(ptr);
    }

    ~MemoryPool() {
        for (auto ptr : freeList) {
            operator delete(ptr);
        }
    }
};
```

### 2. Algorithm Analysis and Big O Notation

#### Understanding Big O Notation

- **Concept:** Big O notation measures an algorithm's **worst-case time complexity**, helping you predict how performance scales as input size ($n$) grows.
    
- **Common Comparisons:**
    
    - **$O(n)$ (Linear Search):** Checks each element one by one. Simple, but slows down noticeably on large datasets.
        
    - **$O(\log n)$ (Binary Search):** Dramatically faster than linear search, provided the data is already sorted.
        
- **Example (Linear Search — $O(n)$):**

```cpp
int linearSearch(const std::vector<int>& data, int target) {
    for (size_t i = 0; i < data.size(); ++i) {
        if (data[i] == target) {
            return i;
        }
    }
    return -1;
}
```

#### Algorithm Optimization Strategies

- **Concept:** Reduce time complexity by pairing better algorithms with the right data structures.
    
- **Example (Dijkstra's Algorithm for Pathfinding):** Using **priority queues** alongside **adjacency lists** significantly speeds up finding shortest paths in a graph.

```cpp
// Simplified pseudocode for Dijkstra's algorithm
for (each vertex v in Graph) {
    distance[v] = infinity;
}
distance[source] = 0;
priorityQueue.push(source);
// The graph's vertices and edges are processed to find shortest paths
```

### 3. Compiler Optimization Techniques and Pragma Directives

#### Compiler Optimization Levels

Compilers can automatically transform your code to trade off between execution speed, binary size, and debuggability:

|**Flag**|**Optimization Level**|**Best Use Case**|
|---|---|---|
|`-O0`|No optimization (default)|Initial compilation and exact debugging|
|`-O1` / `-Og`|Minimal optimization|Slightly faster code while preserving debugging experience|
|`-O2`|Standard optimizations|General production use (e.g., `g++ -O2`)|
|`-O3`|Maximum optimization|Prioritizing peak execution speed|

#### Pragma Directives

- **Concept:** `#pragma` directives give the compiler targeted optimization instructions for specific functions or loops—especially helpful for repetitive computations.
    
- **Example (Loop Unrolling):**

```cpp
#pragma GCC optimize ("unroll-loops")
void exampleFunction() {
    for (int i = 0; i < N; ++i) {
        // Computation
    }
}
```

### 4. Pre- vs. Post-Optimization Example

Switching from a naive sorting algorithm to the STL's optimized implementation demonstrates the massive impact of lowering Big O complexity:

- **Pre-Optimization — Bubble Sort ($O(n^2)$):** Only practical for small datasets.

```cpp
std::vector<int> data = ...;
for (size_t i = 0; i < data.size(); ++i) {
    for (size_t j = i + 1; j < data.size(); ++j) {
        if (data[j] < data[i])
            std::swap(data[i], data[j]);
    }
}
```

- **Post-Optimization — `std::sort` ($O(n \log n)$):** Far more efficient for large datasets thanks to the STL's implementation.

```cpp
std::vector<int> data = ...;
std::sort(data.begin(), data.end());
```


# Note 9: **RAII Principles, Move Semantics, and Modern Design Patterns**.

## 1. RAII Principles (Resource Acquisition Is Initialization)

- **Definition:** A core C++ principle where the acquisition and release of resources (memory, file handles, network sockets) are tied directly to the lifetime of an object.
    
- **Why It Matters:**
    
    - Predictably prevents resource leaks by guaranteeing cleanup, which is critical in high-stakes systems (e.g., airline reservation platforms, real-time analytics engines).
        
    - Automatically releases resources when an object goes out of scope because the class destructor is invoked automatically.
        
- **How It Works (File Management Example):** The `FileHandler` class opens a file in its constructor and closes it in its destructor. Even if an exception occurs, stack unwinding ensures the destructor runs and closes the file.


```cpp
#include <fstream>
#include <iostream>

class FileHandler {
    std::fstream file;
public:
    FileHandler(const std::string& filename) {
        file.open(filename, std::ios::in | std::ios::out);
        if (!file.is_open()) {
            throw std::runtime_error("Failed to open the file");
        }
    }

    ~FileHandler() {
        if (file.is_open()) {
            file.close();
        }
    }

    void writeToFile(const std::string& data) {
        file << data;
    }
};

int main() {
    try {
        FileHandler fh("example.txt");
        fh.writeToFile("Hello, RAII!");
    } catch (const std::exception& e) {
        std::cerr << e.what() << '\n';
    }
    return 0;
}
```

## 2. Move Semantics

- **Definition:** A technique using **rvalue references (`&&`)**, move constructors, and move assignment operators to transfer ownership of resources from temporary (rvalue) objects to other objects.
    
- **Why It Matters:**
    
    - Eliminates unnecessary copying and redundant memory allocations.
        
    - Conserves system resources and boosts speed in performance-intensive applications (e.g., rendering engines, scientific computing simulations).
        
- **How It Works (Buffer Ownership Example):** Instead of allocating new memory and copying data, `std::move` transfers the pointer and size from `buf1` to `buf2`, leaving `buf1` in a safe, empty (`nullptr`, `size = 0`) state.
    

```cpp
#include <iostream>
#include <vector>

class Buffer {
    size_t size;
    int* data;
public:
    Buffer(size_t sz) : size(sz), data(new int[sz]) {
        std::cout << "Constructing Buffer\n";
    }

    ~Buffer() {
        delete[] data;
        std::cout << "Destroying Buffer\n";
    }

    // Move constructor
    Buffer(Buffer&& other) noexcept : size(other.size), data(other.data) {
        other.size = 0;
        other.data = nullptr;
    }

    // Move assignment
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data;
            size = other.size;
            data = other.data;
            other.size = 0;
            other.data = nullptr;
        }
        return *this;
    }
};

int main() {
    Buffer buf1(100);
    Buffer buf2 = std::move(buf1); // Transfers ownership; buf1 becomes invalid
    return 0;
}
```

## 3. Modern Design Patterns

- **Definition:** Reusable architectural solutions to common design challenges that leverage C++11 and newer features—such as **lambda expressions**, **smart pointers**, and **async operations**.
    
- **Why It Matters:**
    
    - Enhances code clarity, reduces complexity, and creates scalable, maintainable systems.
        
    - Particularly useful in agile development environments where speed and adaptability are essential.
        
    - Common examples include **Singletons** (implemented with smart pointers) and **Observers** (implemented with lambda expressions).
        
- **How It Works (Observer Pattern Example):** Using `std::function` and lambda expressions, subscribers can attach dynamic behavior without complex class hierarchies or code rewrites.
    

```cpp
#include <iostream>
#include <functional>
#include <vector>

class EventNotifier {
    std::vector<std::function<void(int)>> observers;
public:
    void subscribe(const std::function<void(int)>& observer) {
        observers.push_back(observer);
    }

    void notify(int data) {
        for (auto& observer : observers) {
            observer(data);
        }
    }
};

int main() {
    EventNotifier notifier;
    notifier.subscribe([](int data) { std::cout << "Observer 1: " << data << '\n'; });
    notifier.subscribe([](int data) { std::cout << "Observer 2: " << data << '\n'; });
    notifier.notify(42);
    return 0;
}
```

## Quick Comparison

|**Concept**|**Core Mechanism**|**Primary Benefit**|
|---|---|---|
|**RAII**|Constructors & Destructors|Automatic, leak-free resource cleanup|
|**Move Semantics**|`&&` (rvalue refs) & `std::move`|Avoids costly copies and redundant allocations|
|**Modern Patterns**|Lambdas, smart pointers, async|Flexible, clean, and maintainable architecture|
# Note 10:  **Profiling Tools, Measurement Methodologies, and Data-Driven Optimization**

### 1. Understanding the Importance of Profiling

Performance profiling acts like a "medical check-up" for your code. Instead of guessing where slowdowns happen, profiling gives you precise data on how your application uses time and system resources.

- **Pinpoint Resource Bottlenecks:** Locate exact areas consuming excessive CPU, memory, or I/O—critical in stringent environments like real-time systems.
    
- **Improve Application Efficiency:** Focus your time on high-cost functions where optimizations deliver the highest return on investment.
    
- **Drive Data-Driven Improvements:** Replace trial-and-error tuning with evidence-based decisions, which helps prevent accidental performance regressions.

### 2. Key Profiling Tools

Selecting the right tool depends on whether you are measuring CPU time, memory usage, or overall system performance.

|**Tool Category**|**Purpose**|**Mentioned Tools**|
|---|---|---|
|**CPU Profilers**|Analyze function call statistics to find where the code spends the most execution time.|`gprof`, Valgrind's `Callgrind`|
|**Memory Analyzers**|Detect memory leaks and identify wasted or erroneous memory usage.|Valgrind's `Memcheck`|
|**Performance Monitors**|Provide a broad overview across CPU, memory, and I/O metrics.|`perf`, `htop`|

#### Command-Line Examples

**CPU Profiling with `gprof`:**

1. Compile your code with profiling enabled using the `-pg` flag:

    ```shell
    gcc -pg -o myapp myapp.c
    ```

2. Run the compiled executable (this generates a `gmon.out` profiling data file):

    ```shell
    ./myapp
    ```

3. Analyze the output and save it to a readable text file:

    ```shell
    gprof myapp gmon.out > analysis.txt
    ```


**Memory Analysis with Valgrind (`Memcheck`):**

Run your application through `Memcheck` with full leak detection enabled:

```shell
valgrind --leak-check=full ./myapp
```

### 3. Measurement Methodologies

Gathering raw profiling data is only the first step; you need sound methodologies to draw accurate conclusions from it:

- **Statistical Significance:** Single runs can be skewed by background noise. Take multiple measurements and average the results to confirm that any speedup (or slowdown) is real.
    
- **Benchmark Design:** Build realistic benchmarks that mirror actual production usage—using representative data sizes and real-world tasks—so your optimizations stay relevant to how the software is actually used.

### 4. Data-Driven Optimization

Once you have reliable data, use it to guide both immediate fixes and long-term maintenance:

- **Profiler-Guided Optimization:** Prioritize optimizing the specific functions and processes that the profiler flags as the heaviest resource consumers.
    
- **Performance Regression Detection:** Integrate continuous performance monitoring into your CI/CD pipeline (using tools like **Jenkins**) to automatically catch performance drops early and keep the application meeting its targets.

### 5. Profiling in Action: Sorting Use Case

The reading illustrates the full optimization workflow using an analytics application that sorts large datasets:

1. **Profile:** Run a CPU profiler on the application to gather execution data:

    ```shell
    gprof ./analytics_app gmon.out
    ```
    
2. **Analyze:** Inspect the report and discover that `custom_sort()` is consuming a disproportionate amount of CPU time.
    
3. **Optimize:** Replace the custom implementation with the standard library's optimized `std::sort()`:

    ```cpp
    std::vector<int> data = {/*...*/};
    std::sort(data.begin(), data.end());
    ```

4. **Re-profile:** Run the profiler again to verify that the change actually improved performance.
