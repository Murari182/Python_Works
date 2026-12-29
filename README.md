# Complete Python Bootcamp

A comprehensive, technically rigorous, and practical Python learning repository and long-term reference — authored and maintained by **Mukunda**.

Built to take learners from absolute fundamentals all the way to CPython internals, asynchronous programming, databases, testing, modern APIs, data analysis, and end-to-end projects, **every topic notebook follows a spacious, textbook-style 8-part pedagogical blueprint (A–H)** with a clickable **Contents** section, short readable paragraphs, separated code/output cells, **Visual Understanding** Mermaid diagrams, and spacious **C++17 vs Python** comparison sections where applicable:

- **A. Introduction** — What the concept is, why it matters, where it is used, and learning objectives.
- **B. Theoretical Explanation** — Definitions, terminology, syntax, rules, and mental models.
- **C. Examples** — Basic, Intermediate, Advanced, Real-World, and Edge Cases with code, real outputs (or clearly labeled expected behavior for optional libraries), and output explanations.
- **D. Deep Understanding** — Internal behavior, memory/execution flow, implementation details, and complexity considerations.
- **E. Common Mistakes & Best Practices** — Pitfalls, why they happen, how to fix them, and Pythonic idioms.
- **F. Practical Applications** — Real software engineering scenarios and mini-demonstrations.
- **G. Practice Section** — Basic, intermediate, advanced, and interview-oriented questions with **complete worked solutions**.
- **H. Summary** — Key takeaways, syntax cheat sheet, revision notes, and cross-linked further reading.

---

## 1. Repository Objectives

1. Provide a single, structured, university-grade Python curriculum in executable Jupyter notebook (`.ipynb`) format.
2. Bridge the gap between beginner tutorials and production engineering (typing, testing, logging, security, performance, architecture).
3. Ground explanations in modern **Python 3.12+** syntax while clearly calling out version requirements (e.g., `match`/`case` 3.10+, `TaskGroup`/`except*` 3.11+, PEP 695 generics 3.12+, free-threaded CPython 3.13t–3.14t).
4. Serve equally well for structured coursework, software engineering onboarding, AI/ML engineering foundations, backend development, and technical interview preparation.

---

## 2. Who Should Use This Repository

- **Beginners** starting from zero programming experience who want crystal-clear fundamentals without skipped concepts.
- **University students & self-learners** seeking deep conceptual explanations plus worked exercises and solutions.
- **Software developers & backend engineers** transitioning to Python or strengthening OOP, concurrency, databases, testing, and FastAPI/Flask skills.
- **AI/ML & data engineers** building strong Python foundations before scaling with NumPy, Pandas, Matplotlib, Seaborn, and Streamlit.
- **Interview candidates** reviewing internals, Big-O trade-offs, mutability, closures, decorators, GIL, async, and SOLID principles.

---

## 3. Prerequisites

- A computer running **macOS, Linux, or Windows**.
- **Python 3.12 or newer** (tested on **Python 3.14.11** for standard-library execution).
- Basic familiarity with a terminal/command prompt and a code editor (e.g., VS Code, PyCharm, or JupyterLab).
- No prior programming experience is required for Module 1.

---

## 4. Python Installation Instructions

### macOS
```bash
brew install python@3.12
python3 --version
```
Or download the official installer from [python.org/downloads](https://www.python.org/downloads/).

### Linux (Ubuntu / Debian)
```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip
python3 --version
```

### Windows
Download the installer from [python.org/downloads](https://www.python.org/downloads/), check **"Add python.exe to PATH"**, and verify:
```powershell
python --version
```

---

## 5. Conda Environment Setup

If you use [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or Anaconda:

```bash
conda create -n python-bootcamp python=3.12 -y
conda activate python-bootcamp
pip install -r requirements.txt
```

To deactivate later:
```bash
conda deactivate
```

---

## 6. Virtual Environment (`venv`) Setup

### macOS / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Windows (PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Minimal / Modular Installation (`pyproject.toml`)
You can install only the dependency groups you need:
```bash
pip install -e ".[dev]"          # Jupyter, pytest, ruff, mypy
pip install -e ".[data]"         # NumPy, Pandas, Matplotlib, Seaborn, Excel/HTML
pip install -e ".[db]"           # SQLAlchemy 2.0
pip install -e ".[web]"          # Flask, Streamlit, FastAPI, Pydantic, Requests, BS4
```

> **Note on Notebook Execution Status:** Every standard-library notebook (and the Pydantic/FastAPI core cells in `18.3`) has been executed live with **real captured outputs**. Notebooks depending on optional third-party packages (`numpy`, `pandas`, `matplotlib`, `seaborn`, `sqlalchemy`, `mysql-connector-python`, `flask`, `streamlit`, `pytest`, `requests`, `beautifulsoup4`, `httpx`) or blocking/spawned processes are clearly labeled at the top with their `pip install` command and contain **zero fabricated outputs**.

---

## 7. Jupyter Notebook Installation & Launch

```bash
pip install jupyter notebook jupyterlab ipykernel
jupyter lab        # Recommended modern interface
# or
jupyter notebook   # Classic notebook interface
```

To register your virtual environment as a Jupyter kernel:
```bash
python -m ipykernel install --user --name python-bootcamp --display-name "Python Bootcamp"
```

---

### Stage 0: Learning Path (C++17 → Python → FastAPI)

This repository is organized into two clear tiers:

- **`Python_Basics/`** — Core Python fundamentals (`1-Python Basics/` through `9-Advance Python Concepts/`, `12-Logging In Python/`, `15-Memory Management/`, `16-Multithreading and Multiprocessing/`, `17-Testing And Code Quality/`, and `Assignments/`). Topic notebooks include **C++17 vs Python** comparisons focused strictly on programming fundamentals (syntax, data structures, functions, OOP, memory/references, iterators, context managers, and type hints).
- **Top-Level Ecosystem, Web & Projects** — Applied tracks kept outside `Python_Basics/`: `Data_Analysis/`, `Databases/`, `Flask/`, `Streamlit/`, `APIs_And_Web/`, [`FastAPI/`](FastAPI/README.md) (taught independently in pure Python with Swagger UI & Postman, without C++ comparisons), and [`Projects/`](Projects/).

```text
C++17 Fundamentals → Python_Basics/ (via C++ comparisons) → Advanced Python → FastAPI/ & Projects/
```

---

## 8. Complete Topic-Wise Table of Contents

### Module 1 — Python Basics & Execution Model (`Python_Basics/1-Python Basics/`)
| # | Notebook | Key Topics |
|---|---|---|
| 1.0 | [1.0-basic.ipynb](Python_Basics/1-Python%20Basics/1.0-basic.ipynb) | Syntax, semantics, comments, indentation, line continuation, PEP 8 basics |
| 1.1 | [1.1-Variables.ipynb](Python_Basics/1-Python%20Basics/1.1-Variables.ipynb) | Variables, identifiers, keywords, naming conventions, dynamic typing, `id()` |
| 1.2 | [1.2-Datatypes.ipynb](Python_Basics/1-Python%20Basics/1.2-Datatypes.ipynb) | Built-in types (`int`, `float`, `complex`, `bool`, `str`, `bytes`, `NoneType`), IEEE-754 |
| 1.3 | [1.3-operators.ipynb](Python_Basics/1-Python%20Basics/1.3-operators.ipynb) | Arithmetic, comparison, logical, bitwise, `is`, `in`, walrus `:=`, precedence |
| 1.4 | [1.4-execution-model-and-cpython.ipynb](Python_Basics/1-Python%20Basics/1.4-execution-model-and-cpython.ipynb) | CPython vs PyPy/Jython/MicroPython, source → bytecode → PVM, REPL vs scripts |
| 1.5 | [1.5-input-output-and-type-conversion.ipynb](Python_Basics/1-Python%20Basics/1.5-input-output-and-type-conversion.ipynb) | `print()`, `input()`, f-string mini-language, implicit/explicit type casting |

Supporting script: [`Python_Basics/1-Python Basics/test.py`](Python_Basics/1-Python%20Basics/test.py)

### Module 2 — Control Flow & Pattern Programming (`Python_Basics/2-Control Flow/`)
| # | Notebook | Key Topics |
|---|---|---|
| 2.1 | [Conditionalstatements.ipynb](Python_Basics/2-Control%20Flow/Conditionalstatements.ipynb) | `if`/`elif`/`else`, nested conditionals, truthiness, ternary, short-circuiting |
| 2.2 | [Loops.ipynb](Python_Basics/2-Control%20Flow/Loops.ipynb) | `for`, `while`, `range()`, nested loops, `break`/`continue`/`pass`, `for...else` |
| 2.3 | [2.3-pattern-programming.ipynb](Python_Basics/2-Control%20Flow/2.3-pattern-programming.ipynb) | Triangles, pyramids, diamonds, hollow shapes, Floyd's/Pascal's, alphabet patterns |

### Module 3 — Data Structures (`Python_Basics/3-Data Structures/`)
| # | Notebook | Key Topics |
|---|---|---|
| 3.0 | [3.0-Strings.ipynb](Python_Basics/3-Data%20Structures/3.0-Strings.ipynb) | Strings, Unicode/UTF-8, slicing, methods, formatting, interning, `join` vs `+=` |
| 3.1 | [3.1-Lists.ipynb](Python_Basics/3-Data%20Structures/3.1-Lists.ipynb) | Lists, methods, slicing, Timsort stability, dynamic array growth |
| 3.1.1 | [3.1.1-ListExamples.ipynb](Python_Basics/3-Data%20Structures/3.1.1-ListExamples.ipynb) | Real-world list workflows: To-Do, Grades, Inventory, Feedback, Sliding Window |
| 3.2 | [3.2-Tuples.ipynb](Python_Basics/3-Data%20Structures/3.2-Tuples.ipynb) | Tuples, packing/unpacking, immutability nuances, `namedtuple` |
| 3.3 | [3.3-Sets.ipynb](Python_Basics/3-Data%20Structures/3.3-Sets.ipynb) | `set`, `frozenset`, hashability, set algebra, O(1) lookup internals |
| 3.4 | [3.4-Dictionaries.ipynb](Python_Basics/3-Data%20Structures/3.4-Dictionaries.ipynb) | Dicts, insertion order, views, `|`/`|=`, `setdefault`, hash tables, nesting |
| 3.5 | [3.5-comprehensions-unpacking-and-nested.ipynb](Python_Basics/3-Data%20Structures/3.5-comprehensions-unpacking-and-nested.ipynb) | List/dict/set comprehensions, genexps, starred unpacking, nested data |
| 3.6 | [3.6-mutability-copying-and-iterables.ipynb](Python_Basics/3-Data%20Structures/3.6-mutability-copying-and-iterables.ipynb) | Mutability, aliasing, `copy` vs `deepcopy`, iterables vs iterators |

### Module 4 — Functions & Functional Programming (`Python_Basics/4-Functions/`)
| # | Notebook | Key Topics |
|---|---|---|
| 4.1 | [4.1-functions.ipynb](Python_Basics/4-Functions/4.1-functions.ipynb) | Parameters, `/`, `*`, defaults, `*args`/`**kwargs`, returns, docstrings |
| 4.2 | [4.2-examplesfunctions.ipynb](Python_Basics/4-Functions/4.2-examplesfunctions.ipynb) | 7 real-world examples: temp, passwords, cart, palindrome, factorial, word count, email |
| 4.3 | [4.3-Lambda.ipynb](Python_Basics/4-Functions/4.3-Lambda.ipynb) | Lambda expressions, sorting keys, callbacks, late-binding pitfalls |
| 4.4 | [4.4-Mapsfunction.ipynb](Python_Basics/4-Functions/4.4-Mapsfunction.ipynb) | `map()`, laziness, multi-iterable mapping, vs comprehensions |
| 4.5 | [4.5-filterfunction.ipynb](Python_Basics/4-Functions/4.5-filterfunction.ipynb) | `filter()`, truthiness predicate, chaining, vs comprehensions |
| 4.6 | [4.6-scope-legb-and-closures.ipynb](Python_Basics/4-Functions/4.6-scope-legb-and-closures.ipynb) | Namespaces, LEGB, `global`/`nonlocal`, closures, cell objects, HOFs |
| 4.7 | [4.7-recursion.ipynb](Python_Basics/4-Functions/4.7-recursion.ipynb) | Call stack, recursion limit, memoization/`lru_cache`, divide-and-conquer |
| 4.8 | [4.8-builtin-functional-tools.ipynb](Python_Basics/4-Functions/4.8-builtin-functional-tools.ipynb) | `zip(strict=True)`, `enumerate`, `sorted`, `reversed`, `any`/`all`, `reduce` |

> **Related Advanced Topics:** Generators (`yield`/`yield from`) and Decorators live in Module 9 — see [9.2-Generators.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.2-Generators.ipynb) and [9.3-Decorators.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.3-Decorators.ipynb).

### Module 5 — Modules, Packages & Environments (`Python_Basics/5-Modules/`)
| # | Notebook | Key Topics |
|---|---|---|
| 5.1 | [5.1-import.ipynb](Python_Basics/5-Modules/5.1-import.ipynb) | Imports, `sys.modules`, `importlib`, packages, `__init__.py`, `__all__`, PEP 420 |
| 5.2 | [5.2-Standardlibrary.ipynb](Python_Basics/5-Modules/5.2-Standardlibrary.ipynb) | `math`, `statistics`, `random`, `secrets`, `datetime`/`zoneinfo`, `json`, `csv`, `re` |
| 5.3 | [5.3-packages-search-path-and-environments.ipynb](Python_Basics/5-Modules/5.3-packages-search-path-and-environments.ipynb) | `sys.path`, `PYTHONPATH`, `venv`, `conda`, `pip`, `requirements.txt`, `pyproject.toml` |

Supporting package: [`Python_Basics/5-Modules/package/`](Python_Basics/5-Modules/package/) and [`Python_Basics/5-Modules/test.py`](Python_Basics/5-Modules/test.py)

### Module 6 — File Handling & Serialization (`Python_Basics/6-File Handling/`)
| # | Notebook | Key Topics |
|---|---|---|
| 6.1 | [6.1-fileoperation.ipynb](Python_Basics/6-File%20Handling/6.1-fileoperation.ipynb) | File modes, text vs binary, encodings, `seek`/`tell`, `with`, atomic writes |
| 6.2 | [6.2-filepath.ipynb](Python_Basics/6-File%20Handling/6.2-filepath.ipynb) | `pathlib.Path`, `os`, `shutil`, `Path.walk` (3.12+), `tempfile`, traversal safety |
| 6.3 | [6.3-structured-files-csv-json-pickle.ipynb](Python_Basics/6-File%20Handling/6.3-structured-files-csv-json-pickle.ipynb) | `csv` (`DictReader`/`DictWriter`), `json` custom hooks/JSONL, `pickle` security |

### Module 7 — Exception Handling (`Python_Basics/7-Exception Handling/`)
| # | Notebook | Key Topics |
|---|---|---|
| 7.1 | [7.1-exception.ipynb](Python_Basics/7-Exception%20Handling/7.1-exception.ipynb) | Errors vs exceptions, `try`/`except`/`else`/`finally`, hierarchy, `raise`, EAFP/LBYL |
| 7.2 | [7.2-custom-exceptions-and-chaining.ipynb](Python_Basics/7-Exception%20Handling/7.2-custom-exceptions-and-chaining.ipynb) | Custom hierarchies, `raise ... from`, `add_note()`, `ExceptionGroup`/`except*`, `warnings` |

### Module 8 — Object-Oriented Programming (`Python_Basics/8-Class And Objects/`)
| # | Notebook | Key Topics |
|---|---|---|
| 8.1 | [8.1-oops.ipynb](Python_Basics/8-Class%20And%20Objects/8.1-oops.ipynb) | Classes, objects, `__new__`/`__init__`, instance/class vars, class/static methods |
| 8.2 | [8.2-inheritance.ipynb](Python_Basics/8-Class%20And%20Objects/8.2-inheritance.ipynb) | Single/multiple inheritance, diamond problem, C3 MRO, `super()`, mixins |
| 8.3 | [8.3-Polymorphism.ipynb](Python_Basics/8-Class%20And%20Objects/8.3-Polymorphism.ipynb) | Duck typing, overriding, ABC polymorphism, `functools.singledispatch` |
| 8.4 | [8.4-Encapsulation.ipynb](Python_Basics/8-Class%20And%20Objects/8.4-Encapsulation.ipynb) | Public/protected/private, name mangling, `@property` getters/setters/deleters |
| 8.5 | [8.5-Abstraction.ipynb](Python_Basics/8-Class%20And%20Objects/8.5-Abstraction.ipynb) | `abc.ABC`, `@abstractmethod`, template method, ABCs vs `Protocol` |
| 8.6 | [8.6-magicmethods.ipynb](Python_Basics/8-Class%20And%20Objects/8.6-magicmethods.ipynb) | `__repr__`/`__str__`, container dunders, `__call__`, `__eq__`/`__hash__`, `__enter__` |
| 8.7 | [8.7-OperatorOverloading.ipynb](Python_Basics/8-Class%20And%20Objects/8.7-OperatorOverloading.ipynb) | Arithmetic, reflected, in-place, rich comparisons, `total_ordering`, `NotImplemented` |
| 8.8 | [8.8-composition-dataclasses-and-solid.ipynb](Python_Basics/8-Class%20And%20Objects/8.8-composition-dataclasses-and-solid.ipynb) | Composition vs aggregation, `@dataclass`, `NamedTuple`, all 5 SOLID principles |

### Module 9 — Advanced Python Concepts (`Python_Basics/9-Advance Python Concepts/`)
| # | Notebook | Key Topics |
|---|---|---|
| 9.1 | [9.1-Iterators.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.1-Iterators.ipynb) | Iteration protocol, `__iter__`/`__next__`, sentinel `iter()`, custom iterators |
| 9.2 | [9.2-Generators.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.2-Generators.ipynb) | `yield`, `yield from`, `.send()`/`.throw()`/`.close()`, streaming pipelines |
| 9.3 | [9.3-Decorators.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.3-Decorators.ipynb) | `@wraps`, parameterized & class decorators, stacking, caching/retry/timing |
| 9.4 | [9.4-context-managers.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.4-context-managers.ipynb) | `__enter__`/`__exit__`, `@contextmanager`, `ExitStack`, `suppress`, `redirect_stdout` |
| 9.5 | [9.5-descriptors-and-metaclasses.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.5-descriptors-and-metaclasses.ipynb) | Descriptor protocol, data vs non-data, `type()`, `__init_subclass__`, metaclasses |
| 9.6 | [9.6-type-hints-generics-and-protocols.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.6-type-hints-generics-and-protocols.ipynb) | Unions, `TypedDict`, `Literal`, `TypeVar`, PEP 695 generics (3.12+), `Protocol` |
| 9.7 | [9.7-pattern-matching-and-regex.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.7-pattern-matching-and-regex.ipynb) | Structural pattern matching (`match`/`case` 3.10+), `re` module, ReDoS safety |
| 9.8 | [9.8-collections-itertools-functools-enums.ipynb](Python_Basics/9-Advance%20Python%20Concepts/9.8-collections-itertools-functools-enums.ipynb) | `collections` (`deque`), `heapq`, `itertools`, `functools`, `operator`, `enum` |

### Module 12 — Logging In Python (`Python_Basics/12-Logging In Python/`)
| # | Notebook | Key Topics |
|---|---|---|
| 12.1 | [12.1-logging.ipynb](Python_Basics/12-Logging%20In%20Python/12.1-logging.ipynb) | Levels, handlers, rotation, formatters, JSON logging, lazy `%s`, PII safety |
| 12.2 | [12.2-multiplelogger.ipynb](Python_Basics/12-Logging%20In%20Python/12.2-multiplelogger.ipynb) | Logger hierarchy, propagation, filters, `dictConfig`, production setup |

Supporting scripts: [`Python_Basics/12-Logging In Python/app.py`](Python_Basics/12-Logging%20In%20Python/app.py), [`Python_Basics/12-Logging In Python/logs/logger.py`](Python_Basics/12-Logging%20In%20Python/logs/logger.py)

### Module 15 — Memory Management & Python Internals (`Python_Basics/15-Memory Management/`)
| # | Notebook | Key Topics |
|---|---|---|
| 15.1 | [memory_manage.ipynb](Python_Basics/15-Memory%20Management/memory_manage.ipynb) | `pymalloc`, stack vs heap, refcounting, cyclic GC, `weakref`, `tracemalloc` |
| 15.2 | [15.2-python-internals-and-gil.ipynb](Python_Basics/15-Memory%20Management/15.2-python-internals-and-gil.ipynb) | `tokenize` → `ast` → `dis` → PVM, `PyObject`, GIL & free-threading, `__slots__`, interning |

### Module 16 — Concurrency & Async Python (`Python_Basics/16-Multithreading and Multiprocessing/`)
| # | Notebook | Key Topics |
|---|---|---|
| 16.1 | [16.1-threading-and-synchronization.ipynb](Python_Basics/16-Multithreading%20and%20Multiprocessing/16.1-threading-and-synchronization.ipynb) | Threads, race conditions, `Lock`/`RLock`/`Semaphore`/`Event`/`Condition`, `ThreadPoolExecutor` |
| 16.2 | [16.2-multiprocessing-and-futures.ipynb](Python_Basics/16-Multithreading%20and%20Multiprocessing/16.2-multiprocessing-and-futures.ipynb) | `spawn`/`fork`/`forkserver`, IPC `Queue`/`Pipe`, `SharedMemory`, `ProcessPoolExecutor` |
| 16.3 | [16.3-asyncio-and-async-python.ipynb](Python_Basics/16-Multithreading%20and%20Multiprocessing/16.3-asyncio-and-async-python.ipynb) | Event loop, `async`/`await`, `TaskGroup`, cancellation, timeouts, async context managers & generators |

Supporting scripts: [`multi_threading.py`](Python_Basics/16-Multithreading%20and%20Multiprocessing/multi_threading.py), [`multi_processing.py`](Python_Basics/16-Multithreading%20and%20Multiprocessing/multi_processing.py), [`advance_multi_threading.py`](Python_Basics/16-Multithreading%20and%20Multiprocessing/advance_multi_threading.py), [`advance_multi_processing.py`](Python_Basics/16-Multithreading%20and%20Multiprocessing/advance_multi_processing.py), [`factorial_multi_processing.py`](Python_Basics/16-Multithreading%20and%20Multiprocessing/factorial_multi_processing.py), [`webscrapping_multi_threading.py`](Python_Basics/16-Multithreading%20and%20Multiprocessing/webscrapping_multi_threading.py)

### Module 17 — Testing & Code Quality (`Python_Basics/17-Testing And Code Quality/`)
| # | Notebook | Key Topics |
|---|---|---|
| 17.1 | [17.1-unittest-and-pytest.ipynb](Python_Basics/17-Testing%20And%20Code%20Quality/17.1-unittest-and-pytest.ipynb) | `unittest`, `unittest.mock`, `pytest` fixtures, `parametrize`, `tmp_path`, TDD *(pytest optional)* |
| 17.2 | [17.2-debugging-typing-and-code-quality.ipynb](Python_Basics/17-Testing%20And%20Code%20Quality/17.2-debugging-typing-and-code-quality.ipynb) | `pdb`/`breakpoint()`, `traceback`, `doctest`, PEP 8, Ruff, `mypy`, docstrings, CI |

### Assignments (`Python_Basics/Assignments/`)
| Module | Questions | Solutions |
|---|---|---|
| Python Basics | [assignment_question.ipynb](Python_Basics/Assignments/1-Python-Basics/assignment_question.ipynb) | [assignment_solution.ipynb](Python_Basics/Assignments/1-Python-Basics/assignment_solution.ipynb) |
| Control Flow | [assignments.ipynb](Python_Basics/Assignments/2-Control_Flow/assignments.ipynb) | [assignment_solutions.ipynb](Python_Basics/Assignments/2-Control_Flow/assignment_solutions.ipynb) |

---

### Top-Level Ecosystem, Web & Projects (Outside `Python_Basics/`)

### Data Analysis & Visualization (`Data_Analysis/`)
> Requires: `pip install numpy pandas matplotlib seaborn openpyxl lxml html5lib`

| # | Notebook | Key Topics |
|---|---|---|
| 1 | [10.1-numpy.ipynb](Data_Analysis/10.1-numpy.ipynb) | ndarrays, broadcasting, vectorization, ufuncs, `linalg`, `default_rng`, views/copies |
| 2 | [10.2-pandas.ipynb](Data_Analysis/10.2-pandas.ipynb) | Series, DataFrame, `loc`/`iloc`, Copy-on-Write, nullable/Arrow dtypes |
| 3 | [10.3-datamanipulation.ipynb](Data_Analysis/10.3-datamanipulation.ipynb) | Missing values, `groupby`/`agg`/`transform`, `merge`, `pivot_table`, `melt`, time series |
| 4 | [10.4-readdata.ipynb](Data_Analysis/10.4-readdata.ipynb) | CSV, JSON, Excel, HTML tables, SQLite, Pickle vs Parquet/Feather |
| 5 | [10.5-matplotlib.ipynb](Data_Analysis/10.5-matplotlib.ipynb) | OO `fig, ax` API, chart types, `subplot_mosaic`, palettes, high-DPI export |
| 6 | [10.6-seaborn.ipynb](Data_Analysis/10.6-seaborn.ipynb) | Statistical plots, figure vs axes-level API, heatmaps, pairplots, themes |

### Working With Databases (`Databases/`)
| # | Notebook | Key Topics |
|---|---|---|
| 1 | [11.1-sqlite.ipynb](Databases/11.1-sqlite.ipynb) | RDBMS/ACID, SQLite CRUD, parameterized queries, SQLi prevention, indexes, transactions |
| 2 | [11.2-mysql-and-sqlalchemy-orm.ipynb](Databases/11.2-mysql-and-sqlalchemy-orm.ipynb) | MySQL connectivity, pooling, env vars, ORM concepts, SQLAlchemy 2.0, N+1, Alembic *(requires `SQLAlchemy` / MySQL driver)* |

### Flask Web Applications (`Flask/`)
> Requires: `pip install Flask`

| # | Notebook | Key Topics |
|---|---|---|
| 1 | [13.1-flask-web-apps.ipynb](Flask/13.1-flask-web-apps.ipynb) | WSGI, routing, HTTP verbs, Jinja2 & XSS safety, REST APIs, blueprints, code audit |

Supporting app files: [`Flask/flask/app.py`](Flask/flask/app.py), [`main.py`](Flask/flask/main.py), [`getpost.py`](Flask/flask/getpost.py), [`jinja.py`](Flask/flask/jinja.py), [`api.py`](Flask/flask/api.py)

### Streamlit Data Apps (`Streamlit/`)
> Requires: `pip install streamlit pandas numpy scikit-learn`

| # | Notebook | Key Topics |
|---|---|---|
| 1 | [streamlit.ipynb](Streamlit/streamlit.ipynb) | Rerun model, widgets, layouts, `@st.cache_data`/`cache_resource`, `session_state` |

Supporting app files: [`Streamlit/app.py`](Streamlit/app.py), [`widgets.py`](Streamlit/widgets.py), [`classification.py`](Streamlit/classification.py)

### APIs & Web Ecosystem (`APIs_And_Web/`)
| # | Notebook | Key Topics |
|---|---|---|
| 1 | [18.1-requests-json-apis-and-env.ipynb](APIs_And_Web/18.1-requests-json-apis-and-env.ipynb) | HTTP, `requests` sessions/retries/timeouts, JSON APIs, auth, `.env` & secrets |
| 2 | [18.2-beautifulsoup-web-scraping.ipynb](APIs_And_Web/18.2-beautifulsoup-web-scraping.ipynb) | HTML DOM, CSS selectors, `robots.txt` & ethics, `BeautifulSoup`, stdlib `html.parser` |
| 3 | [18.3-fastapi-and-pydantic.ipynb](APIs_And_Web/18.3-fastapi-and-pydantic.ipynb) | Pydantic v2 validation, FastAPI routes, DI (`Depends`), OpenAPI, `TestClient` |

### FastAPI Track — Zero to Production (`FastAPI/`)
Complete 32-module + 10-project FastAPI curriculum taught in pure Python with Swagger UI (`/docs`) and Postman demonstrations — see [`FastAPI/README.md`](FastAPI/README.md).

### Tiered Capstone Projects (`Projects/`)
| Level | Notebook | Skills Combined |
|---|---|---|
| Beginner | [01-cli-expense-tracker.ipynb](Projects/Beginner/01-cli-expense-tracker.ipynb) | `Decimal`, dicts/lists, atomic JSON & CSV export, `argparse`, validation |
| Intermediate | [02-sqlite-task-manager.ipynb](Projects/Intermediate/02-sqlite-task-manager.ipynb) | Layered OOP, custom exceptions, `logging`, SQLite parameterized CRUD, `unittest` |
| Advanced | [03-async-log-analyzer-and-pipeline.ipynb](Projects/Advanced/03-async-log-analyzer-and-pipeline.ipynb) | `dataclasses`, regex, generators, bounded `asyncio` pipeline, benchmarks, async tests |

---

## 9. Learning Roadmap (Beginner → Advanced)

```mermaid
flowchart LR
    A["Stage 1: Foundations<br/>Modules 1–3"] --> B["Stage 2: Core Engineering<br/>Modules 4–7"]
    B --> C["Stage 3: Design & Mastery<br/>Modules 8–9"]
    C --> D["Stage 4: Systems & Quality<br/>Modules 12, 15, 16, 17"]
    D --> E["Stage 5: Data, DB & Web<br/>Modules 10, 11, 13, 14, 18"]
    E --> F["Stage 6: Capstone Projects<br/>Beginner → Advanced"]
```

---

## 10. Recommended Learning Order

1. **Core Syntax & Mental Model:** Modules `1` → `2` → `3` → `Assignments/`
2. **Abstraction & Reliability:** Modules `4` → `5` → `6` → `7`
3. **Architecture & Idiomatic Python:** Modules `8` → `9`
4. **Build Your First Project:** `Projects/Beginner/01-cli-expense-tracker.ipynb`
5. **Production Python & Internals:** Modules `12` → `17` → `15` → `16`
6. **Choose Your Specialization Track:**
   - **Data / AI / ML Track:** Module `10` → Module `14` → Module `11`
   - **Backend / API Track:** Module `11` → Module `13` → Module `18`
7. **Capstones:** `Projects/Intermediate/` → `Projects/Advanced/`

---

## 11. Projects & Practical Applications

Beyond the real-world demonstrations embedded inside **Section F** of every notebook, the repository includes three self-contained, test-verified capstone notebooks in [`Projects/`](Projects/) covering CLI tooling, persistent database applications, and high-throughput asynchronous log analysis — plus runnable Flask (`Flask/flask/`) and Streamlit (`Streamlit/`) apps.

---

## 12. How to Use This Repository

1. Read **Sections A & B** before running code so you understand *why* a feature works.
2. Execute **Section C** cell by cell and experiment by modifying inputs and edge cases.
3. Study **Sections D & E** closely before technical interviews or code reviews.
4. Attempt **Section G** exercises *before* expanding/reading the worked solutions.
5. Use **Section H** syntax cheat sheets as quick revision notes.
6. Run `ruff check .` and `mypy .` (configured in `pyproject.toml`) as you write your own Python modules.

---

## 13. Contribution Guidelines

Contributions that raise educational clarity, fix bugs, or add Python 3.12+ examples are welcome:

1. Fork the repository and create a descriptive feature branch.
2. Follow the **A–H notebook structure** for new or updated topic notebooks.
3. Run every executable notebook cell cleanly — never commit fabricated outputs or empty placeholder cells.
4. Keep third-party dependencies minimal and clearly listed in `requirements.txt` and `pyproject.toml`.
5. Run syntax and formatting checks (`ruff check`, valid JSON for `.ipynb`) before opening a Pull Request.
6. Update this `README.md` if you add or rename any notebook.

---

## 14. Technologies & Tools

- **Core Language:** Python 3.12+ (stdlib notebooks executed & validated on Python 3.14.11)
- **Notebooks:** JupyterLab / Jupyter Notebook (`nbformat 4.5`)
- **Data & Visualization:** NumPy, Pandas, Matplotlib, Seaborn, OpenPyXL, lxml
- **Databases:** SQLite (`sqlite3`), MySQL, SQLAlchemy 2.0
- **Web & APIs:** Flask, Jinja2, Streamlit, FastAPI, Pydantic v2, Requests, BeautifulSoup4, `python-dotenv`
- **Testing & Quality:** `unittest`, `pytest`, `unittest.mock`, `pdb`, `logging`, Ruff, mypy

---

## 15. License

No `LICENSE` file is currently present in this repository. Before redistributing or publishing derivative works, please add a `LICENSE` file (for example, MIT or Apache 2.0) to explicitly specify reuse terms.

---

*Maintained by Mukunda — Happy Python coding!*
