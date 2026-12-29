# Project Design & Requirements (`pdr.md`) — Python_Works

## 1. Purpose & Target Audience

**Python_Works** is a structured, notebook-first learning repository designed for a developer who is **already comfortable with C++17** and wants to:

1. Master **Python fundamentals** quickly and deeply by comparing core programming concepts against C++17.
2. Transition into **Advanced Python** (iterators, generators, decorators, context managers, memory model, concurrency, testing).
3. Build production-ready backends with **FastAPI** from scratch to advanced, completely independent of C++ comparisons.
4. Explore applied Python tracks (**Data Analysis**, **Databases**, **Flask**, **Streamlit**, **APIs**, and **Capstone Projects**).

---

## 2. Learning Path Architecture

```text
C++17 Fundamentals
   │
   ▼
Python_Basics/ (Core Fundamentals + C++17 Comparisons)
   │  ├── 1-Python Basics & 2-Control Flow
   │  ├── 3-Data Structures & 4-Functions
   │  ├── 5-Modules, 6-File Handling, 7-Exception Handling
   │  └── 8-Class And Objects
   ▼
Advanced Python (Inside Python_Basics/)
   │  ├── 9-Advance Python Concepts
   │  ├── 12-Logging In Python & 15-Memory Management
   │  └── 16-Multithreading/Async & 17-Testing
   ▼
Applied Tracks & Frameworks (Top-Level, Outside Python_Basics/)
   ├── FastAPI/          (32 modules + 10 projects, pure Python + Swagger UI + Postman)
   ├── Flask/            (WSGI web apps & Jinja2)
   ├── Streamlit/        (Interactive data apps)
   ├── Data_Analysis/    (NumPy, Pandas, Matplotlib, Seaborn)
   ├── Databases/        (SQLite3, MySQL, SQLAlchemy ORM)
   ├── APIs_And_Web/     (requests, BeautifulSoup, Pydantic/FastAPI intro)
   └── Projects/         (Beginner, Intermediate, Advanced capstones)
```

---

## 3. Repository Directory Contract

| Location | Scope | Rules |
|---|---|---|
| `Python_Basics/` | Core Python syntax, data structures, functions, OOP, memory, stdlib, concurrency, testing, assignments | Fundamental topics include **C++17 vs Python** comparison sections |
| `FastAPI/` | Complete FastAPI curriculum (`01`–`32` + `Projects/`) | **No C++ comparisons.** Pure Python, step-by-step code, Swagger UI (`/docs`), Postman, practical exercises |
| `Data_Analysis/` | NumPy, Pandas, Matplotlib, Seaborn | Top-level ecosystem module (outside `Python_Basics/`) |
| `Databases/` | SQLite3, MySQL, SQLAlchemy ORM | Top-level ecosystem module (outside `Python_Basics/`) |
| `Flask/` | Flask WSGI web applications | Top-level framework module (outside `Python_Basics/`) |
| `Streamlit/` | Streamlit interactive apps | Top-level framework module (outside `Python_Basics/`) |
| `APIs_And_Web/` | `requests`, BeautifulSoup, Pydantic/FastAPI intro | Top-level ecosystem module (outside `Python_Basics/`) |
| `Projects/` | End-to-end capstones | Top-level portfolio projects |

---

## 4. C++17 vs Python Comparison Specification

### 4.1 Included Fundamental Domains

1. **Basic Programming (`1-Python Basics/`, `2-Control Flow/`):**
   Variables, declarations, data types, static vs dynamic typing, constants, I/O, type conversion, operators, operator precedence, conditionals, loops, nested loops, `break`/`continue`, scope.
2. **Data Structures (`3-Data Structures/`, `9.8`):**
   Arrays vs lists, `std::vector` vs `list`, `std::string` vs `str`, `std::pair`/`std::tuple` vs `tuple`, `std::set`/`std::unordered_set` vs `set`, `std::map`/`std::unordered_map` vs `dict`, stack, queue, `deque`, `std::priority_queue` vs `heapq`, iteration, comprehensions.
3. **Functions (`4-Functions/`):**
   Declaration/definition, parameters/arguments, return values, pass by value/reference vs Python object references, default arguments, function overloading alternatives, lambdas, recursion, scope (LEGB), `*args` and `**kwargs`.
4. **Object-Oriented Programming (`8-Class And Objects/`):**
   Classes and objects, constructors, instance vs class variables, methods, encapsulation (`@property`), inheritance, polymorphism, method overriding, static methods, operator overloading.
5. **Memory & Object Behavior (`15-Memory Management/`, `3.6`):**
   Variables & objects, pointers/references vs Python object references, stack & heap, dynamic allocation, reference counting, garbage collection, mutable vs immutable objects, shallow & deep copying.
6. **Additional Fundamentals (`5-Modules/`, `6-File Handling/`, `9-Advance Python Concepts/`):**
   Iterators, generators (Python-specific), modules & packages, file handling, comprehensions, decorators (Python-specific), context managers (vs RAII), type hints.

### 4.2 Explicitly Excluded Comparisons

The following comparisons are **intentionally excluded** and must not be added:
- FastAPI request handling vs C++ server request handling
- Dependency injection vs dependency passing in C++
- Python exceptions vs C++ exceptions
- Async/await vs C++ asynchronous programming
- Python object serialization vs C++ serialization

### 4.3 Mandatory 9-Part Comparison Format

Every applicable comparison section in `Python_Basics/` follows this structure:
1. Simple English explanation
2. Simple C++17 example
3. Equivalent Python example
4. Statement-by-statement explanation of both codes
5. Expected output
6. Important differences
7. Small dry run (where useful)
8. Common mistakes
9. Practice exercises

---

## 5. FastAPI Curriculum Requirements

- Completely independent of C++ comparisons.
- Teaches via simple Python explanations, step-by-step small examples, statement-level breakdowns, **Swagger UI (`/docs`)** walkthroughs, **Postman** testing guides, and practical backend exercises.

---

## 6. Quality & Verification Standards

- All `.ipynb` files must remain valid `nbformat` JSON.
- Notebook structure preserves the **A–H** pedagogical sections alongside the C++17 comparison section.
- Code examples use **C++17** (`std::` standard library, structured bindings, smart pointers where needed) and **modern Python 3.12+**.
- `README.md` must accurately reflect every folder path and link in the repository.
