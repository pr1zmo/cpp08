# CPP Module 08 - Templated Containers, Iterators and Algorithms

This project is part of the 42 school C++ curriculum, focusing on **STL containers**, **templates**, and **iterators** in C++98.

## 📚 Learning Objectives

- Understanding and using templated containers
- Working with STL iterators
- Implementing templated functions and classes
- Mastering C++ exception handling
- Understanding container adaptors

## 🎯 Project Structure

```
cpp08/
├── ex00/          # easyfind - Find elements in containers
├── ex01/          # Span - Store and analyze integer spans
├── ex02/          # MutantStack - Iterable stack implementation
└── README.md
```

## 📝 Exercises

### Exercise 00: easyfind

**Objective:** Create a templated function to find the first occurrence of an element in a container.

**Description:**
- Template function that works with any container type
- Uses STL algorithms (std::find)
- Throws exception if element is not found
- Works with vector, list, deque, set, etc.

**Files:**
- `easyfind.hpp` - Template function implementation
- `main.cpp` - Comprehensive tests with multiple container types

**Build and Run:**
```bash
cd ex00
make
./easyfind
```

**Key Concepts:**
- Function templates
- Template type deduction
- STL iterators
- Exception handling

---

### Exercise 01: Span

**Objective:** Create a class that stores integers and can find the shortest and longest span between them.

**Description:**
- Stores a maximum of N integers
- `addNumber()` - Add a single number
- `shortestSpan()` - Returns the smallest difference between any two numbers
- `longestSpan()` - Returns the largest difference between any two numbers
- Throws exceptions for invalid operations

**Files:**
- `Span.hpp` - Class declaration
- `Span.cpp` - Class implementation
- `main.cpp` - Tests with various scenarios

**Build and Run:**
```bash
cd ex01
make
./span
```

**Key Concepts:**
- Container management
- STL vector usage
- Algorithm implementation
- Exception handling for edge cases

---

### Exercise 02: MutantStack

**Objective:** Make the standard `std::stack` iterable by adding iterator support.

**Description:**
- Inherits from `std::stack<T>`
- Adds `begin()` and `end()` methods
- Supports both regular and const iterators
- Maintains all standard stack functionality

**Files:**
- `MutantStack.hpp` - Class declaration
- `MutantStack.tpp` - Template implementation
- `main.cpp` - Comprehensive iterator tests

**Build and Run:**
```bash
cd ex02
make
./mutant
```

**Key Concepts:**
- Template inheritance
- Container adaptors
- Iterator implementation
- Accessing underlying container

---

## 🛠️ Compilation

All exercises follow the same compilation pattern:

**Compiler:** `c++`  
**Flags:** `-Wall -Wextra -Werror -std=c++98`  
**Standard:** C++98

Each exercise has its own Makefile with the following rules:
- `make` or `make all` - Compile the exercise
- `make clean` - Clean object files (if any)
- `make fclean` - Remove compiled binary
- `make re` - Recompile from scratch

## ✅ Requirements

- C++98 standard compliance
- No memory leaks
- Exception safety
- Orthodox Canonical Form for classes (where applicable)
- Compile with `-Wall -Wextra -Werror`

## 🎓 Skills Demonstrated

- ✅ Template programming
- ✅ STL container usage
- ✅ Iterator implementation
- ✅ Exception handling
- ✅ Container adaptors
- ✅ Algorithm design

## 📖 Resources

- [C++ STL Containers](https://en.cppreference.com/w/cpp/container)
- [C++ Iterators](https://en.cppreference.com/w/cpp/iterator)
- [C++ Templates](https://en.cppreference.com/w/cpp/language/templates)
- [C++ Exception Handling](https://en.cppreference.com/w/cpp/language/exceptions)

---

**Note:** This project follows 42 school's norm and coding standards.
