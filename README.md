# C++ Modules — from fundamentals to algorithms

My series of C++ exercises from the 1337 / 42 Common Core. Each exercise is a standalone C++98 program with its own Makefile; the progression moves from memory and object lifetime to inheritance, generic programming, containers and sorting.

| Module | Engineering focus |
| --- | --- |
| [00](cpp00) | Classes, member functions, streams and a small phonebook |
| [01](cpp01) | Dynamic allocation, references, pointers and object lifetime |
| [02](cpp02) | Canonical form, operator overloading and fixed-point arithmetic |
| [03](cpp03) | Inheritance and class hierarchy |
| [04](cpp04) | Polymorphism, abstract interfaces and deep copies |
| [05](cpp05) | Exceptions, forms and object creation |
| [06](cpp06) | Casts and type conversions |
| [07](cpp07) | Function and class templates |
| [08](cpp08) | STL containers, iterators and generic algorithms |
| [09](cpp09) | Bitcoin exchange parsing, RPN evaluation and merge-insertion sorting |

## Build an exercise

Requirements: a C++98-compatible compiler and GNU Make.

```sh
cd cpp00/ex00
make
./megaphone "hello, world"
```

## Highlights to explore

```sh
# Reverse Polish notation
cd cpp09/ex01
make
./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
```

```sh
# Merge-insertion sorting
cd cpp09/ex02
make
./PmergeMe 9 3 7 1 4 2
```

Run these independently from the repository root. Each directory has its own executable and clean targets. The Bitcoin exchange exercise uses its supplied data/input format; consult the source before supplying a custom file.

**Author:** [Abderrahmane Habibi Ihlane](https://github.com/abdoihlane) · C++98 · STL · Algorithms
