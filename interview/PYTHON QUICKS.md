# Python Quick Reference Guide

## 1. Basic (1–16)

### 1. What are Python's main features, and is it compiled or interpreted?
Python is high-level, dynamically typed, garbage-collected, multi-paradigm (procedural, OOP, functional), and ships with a rich standard library ("batteries included"). Under the hood (CPython), source code is first **compiled** into platform-independent bytecode (`.pyc`), which is then **interpreted** by the Python Virtual Machine (PVM).

### 2. What are the built-in data types in Python?
* **Numeric:** `int`, `float`, `complex`
* **Sequence:** `str`, `list`, `tuple`, `range`
* **Mapping:** `dict`
* **Set:** `set`, `frozenset`
* **Boolean & Binary:** `bool`, `bytes`, `bytearray`, `memoryview`
* **None:** `NoneType` (`None`)

### 3. What is the difference between a `list`, `tuple`, `set`, and `dict`?
* **`list`:** Ordered, mutable sequence allowing duplicates (`[1, 2, 2]`).
* **`tuple`:** Ordered, immutable sequence allowing duplicates; hashable if all elements are hashable (`(1, 2)`).
* **`set`:** Unordered, mutable collection of unique hashable elements with $O(1)$ average membership lookup (`{1, 2}`).
* **`dict`:** Insertion-ordered, mutable key-value mapping with unique hashable keys and $O(1)$ average lookup (`{"a": 1}`).

### 4. What is the difference between mutable and immutable types? Give examples.
**Mutable** objects can be modified in place after creation without changing their memory identity (`id()`), such as `list`, `dict`, `set`, and `bytearray`. **Immutable** objects cannot be altered once created—any modification produces a new object, such as `int`, `float`, `bool`, `str`, `tuple`, and `frozenset`.

### 5. What is the difference between `==` and `is`?
`==` checks **value equality** (calls `__eq__` to see if two objects have equivalent data), whereas `is` checks **reference identity** (whether both variables point to the exact same object in memory via `id()`). Always use `is` for singletons like `None` (`if x is None:`).

```python
a = [1, 2]
b = [1, 2]
print(a == b)  # True (same content)
print(a is b)  # False (different objects in memory)
```

### 6. How do `if`, `elif`, `else`, `for`, `while`, `break`, `continue`, and `pass` work?
`if`/`elif`/`else` evaluate boolean conditions sequentially for branching; `for` iterates over any iterable, while `while` loops as long as a condition holds true. Inside loops, `break` exits immediately, `continue` skips to the next iteration, and `pass` acts as a syntactic no-op placeholder.

### 7. What is the difference between `range()` and `xrange()` (and what happens in Python 3)?
In Python 2, `range()` materialized an entire list in memory while `xrange()` yielded integers lazily on demand. In **Python 3**, `xrange()` was removed and `range()` itself returns a lazy, memory-efficient `range` sequence object supporting $O(1)$ indexing and `len()`.

### 8. How do you take input and format output (`input()`, f-strings, `format()`)?
`input(prompt)` reads a line from standard input and always returns a `str` (requiring explicit casting like `int(input())`). For output, **f-strings** (`f"{name}: {score:.2f}"`) evaluate expressions inline and are faster and cleaner than `str.format()` (`"{}: {:.2f}".format(name, score)`).

### 9. What is slicing, and what do `a[::-1]` and `a[1:5:2]` do?
Slicing extracts a subsequence using `seq[start:stop:step]` (where `start` is inclusive and `stop` is exclusive). `a[::-1]` steps backward by `-1` to return a reversed copy of `a`, while `a[1:5:2]` selects elements from index `1` up to `4` in increments of `2` (indices `1` and `3`).

### 10. What are `*args` and `**kwargs`?
`*args` collects extra positional arguments into a `tuple`, while `**kwargs` collects extra keyword arguments into a `dict`. They enable flexible function signatures and clean argument forwarding to wrapped or parent functions.

```python
def log_event(event, *args, **kwargs):
    print(event, args, kwargs)
```

### 11. What is the difference between a function and a method?
A **function** is a standalone callable block defined at module or local scope (`len(x)`). A **method** is a function defined inside a class that is bound to an instance (`self`) or class (`cls`) and invoked via dot notation (`"abc".upper()`).

### 12. What is the difference between `return` and `print`?
`print()` writes text to standard output (`sys.stdout`) purely for human display and evaluates to `None`. `return` exits a function immediately and passes an actual Python object back to the caller for further computation.

### 13. What are Python's naming conventions (PEP 8)?
PEP 8 recommends `snake_case` for functions, methods, variables, and modules; `PascalCase` (CapWords) for classes and exceptions; `UPPER_SNAKE_CASE` for module-level constants; and a leading underscore (`_internal`) for non-public attributes.

### 14. How does `try`, `except`, `else`, and `finally` work?
`try` runs risky code, `except` catches and handles specified exceptions, `else` executes **only if no exception was raised** in `try`, and `finally` runs **unconditionally** (even on `return` or unhandled exceptions) for cleanup.

```python
try:
    val = int("42")
except ValueError:
    val = 0
else:
    print("Parsed cleanly")
finally:
    print("Cleanup complete")
```

### 15. What is the difference between `append()`, `extend()`, and `insert()` on a list?
* `lst.append(x)` adds `x` as a single element at the end of the list in amortized $O(1)$ time.
* `lst.extend(iterable)` iterates over `iterable` and appends each item individually in $O(k)$ time.
* `lst.insert(i, x)` places `x` at index `i` and shifts subsequent elements right in $O(n)$ time.

### 16. What are Truthy and Falsy values in Python? *(Added)*
In boolean contexts (`if`, `while`, `bool()`), values evaluating to `False` are **Falsy**: `False`, `None`, numeric zeros (`0`, `0.0`, `0j`), and empty collections (`""`, `[]`, `()`, `{}`, `set()`). Nearly all other objects are **Truthy** unless `__bool__()` or `__len__()` returns `False`/`0`.

## 2. Intermediate (17–32)

### 17. What is a list comprehension, and how do dictionary and set comprehensions differ?
A comprehension is a concise, C-speed syntax for building collections from an iterable with optional filtering. List comprehensions use `[expr for x in it if cond]`, set comprehensions use `{expr for x in it}` (deduplicating items), and dict comprehensions use `{k: v for x in it}` to build key-value pairs.

### 18. What is the difference between a shallow copy and a deep copy?
`copy.copy()` creates a **shallow copy**—a new outer container populated with references to the *same* nested child objects. `copy.deepcopy()` recursively duplicates all nested objects so mutating inner structures in the copy never affects the original.

### 19. What is a `lambda` function, and where would you use `map`, `filter`, and `reduce`?
A `lambda` is an anonymous single-expression function (`lambda x: x * 2`). `map(fn, it)` transforms every item lazily, `filter(fn, it)` retains items where `fn` is truthy, and `functools.reduce(fn, it)` folds items cumulatively into a single value (though comprehensions and built-ins like `sum()` are often more Pythonic).

### 20. What are the scope rules in Python (LEGB), and what do `global` and `nonlocal` do?
Python resolves variable names in **LEGB** order: **L**ocal → **E**nclosing (outer function) → **G**lobal (module) → **B**uilt-in. `global x` allows reassigning a module-level variable inside a function, while `nonlocal x` allows reassigning a variable from an enclosing function scope inside a nested function.

### 21. What is the difference between a module, a package, and a library?
A **module** is a single `.py` file containing Python definitions. A **package** is a directory of modules (typically containing `__init__.py`) structured as a namespace hierarchy. A **library** is a broader distribution of related modules/packages solving a domain problem (e.g., `requests`, `numpy`).

### 22. How does `import` work, and what does `if __name__ == "__main__":` do?
`import` locates a module via `sys.path`, compiles/executes its top-level code once, and caches the module object in `sys.modules`. When a file runs directly as a script, `__name__` equals `"__main__"`, whereas when imported, `__name__` equals the module's name—allowing reusable library code and CLI entry points to coexist cleanly.

### 23. What is a virtual environment, and why use one? How is it different from `pip` and `requirements.txt`?
A **virtual environment** (`venv`) is an isolated Python directory with its own site-packages so different projects avoid dependency version conflicts. `pip` is the package installer that fetches libraries into the active environment, while `requirements.txt` (or `pyproject.toml`) pins exact package versions for reproducible builds.

### 24. How do you read and write files, and why use `with open(...)`?
Files are opened with `open(path, mode, encoding="utf-8")` (e.g., `"r"` read, `"w"` overwrite, `"a"` append) and accessed via `.read()`, `.readline()`, or iterating line by line. Using `with open(...)` invokes the file's context manager, guaranteeing the file descriptor is closed promptly even if an exception occurs.

### 25. How do you handle JSON and CSV files in Python?
The `json` module serializes Python dicts/lists with `json.dump()` / `json.dumps()` and parses JSON with `json.load()` / `json.loads()`. The `csv` module reads and writes tabular text safely (handling quoting and delimiters) via `csv.reader`/`csv.writer` or dictionary-mapped `csv.DictReader`/`csv.DictWriter`.

### 26. What are Python's default argument pitfalls (e.g., `def f(x=[])`)?
Default argument expressions are evaluated **only once at function definition time**, not on each call. If a mutable object like `[]` or `{}` is used as a default and mutated inside the function, state persists across subsequent calls—always use `None` instead:

```python
def append_item(item, target=None):
    if target is None:
        target = []
    target.append(item)
    return target
```

### 27. What is the difference between `sort()` and `sorted()`, and how do you sort by a custom key?
`list.sort()` sorts a list **in place** and returns `None`, whereas `sorted(iterable)` works on **any iterable** and returns a **new sorted list**. Both accept `reverse=True` and a `key` callable (e.g., `sorted(users, key=lambda u: u["age"])`).

### 28. What are `zip`, `enumerate`, `any`, and `all` used for?
* `enumerate(it, start=0)` yields `(index, value)` pairs during iteration.
* `zip(a, b)` pairs elements element-wise across multiple iterables up to the shortest length.
* `any(it)` returns `True` if at least one element is truthy (short-circuits).
* `all(it)` returns `True` if every element is truthy (short-circuits).

### 29. How do you create custom exceptions, and what is the exception hierarchy?
Create custom exceptions by subclassing `Exception` (or a narrower built-in subclass like `ValueError`). Python's exception hierarchy inherits from `BaseException` → `Exception` (for application errors) alongside system-exiting exceptions (`KeyboardInterrupt`, `SystemExit`, `GeneratorExit`) that standard `except Exception:` blocks deliberately avoid catching.

### 30. What is the difference between `__str__` and `__repr__`?
`__repr__` targets **developers** for debugging and logging, aiming to return an unambiguous, valid Python expression that could recreate the object. `__str__` targets **end users** for readable display (`print()`, `str()`), and falls back to `__repr__` if `__str__` is undefined.

### 31. What is recursion in Python, and what is the recursion limit?
Recursion occurs when a function calls itself on smaller subproblems until reaching a base case. Because Python lacks tail-call optimization, it enforces a stack depth limit (`sys.getrecursionlimit()`, defaulting to `1000`) and raises `RecursionError` if exceeded to prevent C stack overflow.

### 32. What is Hashing and why must dictionary keys and set elements be hashable? *(Added)*
A hashable object has an immutable hash value (`__hash__`) throughout its lifetime and supports equality comparison (`__eq__`). `dict` and `set` use hash tables to map keys directly to memory slots in $O(1)$ average time—if a mutable key changed after insertion, its hash bucket would no longer match its lookup location.

## 3. OOP in Python (33–41)

### 33. How do classes, objects, `__init__`, and `self` work?
A `class` defines a blueprint for objects; instantiating it (`obj = MyClass()`) allocates an object via `__new__` and initializes its attributes via `__init__`. `self` is the explicit first parameter passed automatically to instance methods, binding attribute reads and writes (`self.x`) to that specific instance.

### 34. What are class variables vs. instance variables?
**Class variables** are defined directly inside the class body and shared across all instances (useful for constants or shared counters). **Instance variables** are attached to `self` inside `__init__` or methods, giving each object its own independent state.

### 35. What are `@staticmethod`, `@classmethod`, and instance methods?
* **Instance methods** receive `self` and can read or modify both instance and class state.
* **`@classmethod`** receives the class `cls` as its first argument; commonly used for alternative constructors (factory methods).
* **`@staticmethod`** receives neither `self` nor `cls` and behaves like a regular utility function namespaced inside the class.

### 36. How does inheritance work, and what is MRO (Method Resolution Order)?
A subclass inherits attributes and methods from one or more base classes and uses `super()` to delegate to parent implementations. In multiple inheritance, Python computes the **MRO** via **C3 linearization** (`ClassName.__mro__`), ensuring subclasses appear before parents and preserving left-to-right base order without duplicates.

### 37. What are magic (dunder) methods? Give examples such as `__len__`, `__eq__`, and `__add__`.
Dunder (double-underscore) methods let user-defined classes integrate with Python's built-in syntax and operators. For example, `__len__` powers `len(obj)`, `__eq__` defines `==` comparison, `__add__` overloads `+`, and `__getitem__` enables `obj[key]` indexing.

### 38. What is encapsulation in Python, and what do `_single` and `__double` underscore names mean?
Python relies on convention over strict access modifiers: a **single leading underscore** (`_helper`) signals an internal/protected attribute ("use at your own risk"), while a **double leading underscore** (`__secret`) triggers **name mangling** (`_ClassName__secret`) to avoid accidental attribute collisions in subclasses.

### 39. What is the `@property` decorator, and why use it?
`@property` exposes a method as a managed read-only attribute (`obj.radius`), optionally paired with `@radius.setter` and `@radius.deleter`. It lets you start with clean public attribute syntax and add validation, lazy computation, or backward-compatible refactoring later without breaking callers.

```python
class Circle:
    def __init__(self, radius: float):
        self.radius = radius

    @property
    def radius(self) -> float:
        return self._radius

    @radius.setter
    def radius(self, value: float) -> None:
        if value <= 0:
            raise ValueError("Radius must be positive")
        self._radius = value
```

### 40. What are `dataclasses`, and how do they differ from regular classes?
The `@dataclass` decorator automatically generates boilerplate dunder methods (`__init__`, `__repr__`, `__eq__`, and optionally `__hash__` or ordering when `frozen=True` / `order=True`) based on type-annotated fields, making data-centric classes concise and less error-prone than manually written classes.

### 41. What is `__slots__` and when should you use it? *(Added)*
Defining `__slots__ = ("x", "y")` on a class replaces each instance's dynamic `__dict__` with a fixed-size C-struct-like array of attribute references. This dramatically reduces per-instance memory overhead and speeds up attribute access when instantiating millions of small objects, at the cost of disallowing arbitrary dynamic attributes.

## 4. Advanced (42–55)

### 42. What are iterators and iterables, and how do `__iter__` and `__next__` work?
An **iterable** implements `__iter__()` to return an iterator (e.g., `list`, `str`). An **iterator** implements both `__iter__()` (returning `self`) and `__next__()`, which yields the next item on each call and raises `StopIteration` once exhausted—powering `for` loops under the hood.

### 43. What are generators and `yield`, and how are they different from returning a list?
A **generator function** uses `yield` to suspend execution, return a value, and resume from the exact same local state on the next `next()` call. Unlike returning a list that materializes all elements in memory upfront, generators compute values lazily in $O(1)$ auxiliary memory, enabling infinite or streaming pipelines.

### 44. What are decorators, and how would you write one that logs execution time?
A **decorator** is a higher-order callable that wraps another function to extend its behavior without modifying its source code. Always use `@functools.wraps(func)` to preserve the wrapped function's metadata (`__name__`, `__doc__`).

```python
import functools
import time

def log_time(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper
```

### 45. What are closures, and how do they relate to decorators?
A **closure** is a nested function that captures and remembers variables from its enclosing lexical scope even after the outer function has finished executing (stored in `__closure__`). Decorators are built directly on closures: the outer decorator accepts `func`, and the inner `wrapper` closes over `func` to invoke it later.

### 46. What is the GIL (Global Interpreter Lock), and how does it affect threads vs. processes?
The **GIL** is a mutex in CPython that allows only one thread to execute Python bytecode at a time per process, simplifying memory management. Consequently, multithreading cannot parallelize CPU-bound Python code across multiple cores (use `multiprocessing` instead), though threads still release the GIL during blocking I/O and C extensions (like NumPy).

### 47. What is the difference between `multithreading`, `multiprocessing`, and `asyncio`, and when would you use each?
* **`multiprocessing`:** Spawns separate OS processes with independent GILs and memory spaces—best for **CPU-bound** tasks (data crunching, image processing).
* **`multithreading`:** Runs OS-scheduled preemptive threads sharing memory—best for **blocking I/O** with libraries that lack async support.
* **`asyncio`:** Runs single-threaded cooperative multitasking via coroutines—best for **high-concurrency non-blocking I/O** (thousands of network sockets/HTTP calls) with minimal overhead.

### 48. How do `async` and `await` work, and what is an event loop?
`async def` defines a **coroutine** function that returns a coroutine object rather than running immediately. `await` suspends the current coroutine at a non-blocking I/O boundary and yields control back to the **event loop**, which schedules other ready tasks until the awaited operation completes.

### 49. How does Python manage memory (reference counting, garbage collection, cycles)?
Python primarily uses immediate **reference counting** (`sys.getrefcount`), freeing an object's memory the instant its reference count drops to zero. Because reference counting alone cannot reclaim **reference cycles** (e.g., `a.ref = b; b.ref = a`), Python runs a periodic **generational cyclic garbage collector** (`gc` module) across generations 0, 1, and 2.

### 50. What are context managers, and how do you write one with `__enter__`/`__exit__` or `contextlib`?
Context managers govern setup and teardown around a `with` block. You can write a class implementing `__enter__` (returns the resource) and `__exit__(exc_type, exc_val, exc_tb)` (handles cleanup and optional exception suppression), or decorate a generator function with `@contextlib.contextmanager` yielding once between setup and `try/finally` cleanup.

```python
from contextlib import contextmanager

@contextmanager
def managed_resource():
    res = acquire()
    try:
        yield res
    finally:
        res.release()
```

### 51. What are type hints, and what do `typing`, `Optional`, and tools like `mypy` do?
Type hints (`def greet(name: str) -> str:`) annotate expected types for readability, IDE autocomplete, and static analysis without enforcing runtime checks. The `typing` module provides generics (`Optional[T]` / `T | None`, `Callable`, `Protocol`), while static checkers like `mypy` or `pyright` catch type mismatches before code runs.

### 52. How do you test and profile Python code (`unittest`, `pytest`, mocking, `cProfile`, `timeit`)?
* **Testing:** `unittest` provides xUnit-style `TestCase` classes in the standard library, while `pytest` offers concise `assert` introspection, fixtures, and parametrization; `unittest.mock` (`patch`, `MagicMock`) isolates external dependencies.
* **Profiling:** `timeit` benchmarks small snippets accurately, while `cProfile` (and line profilers) measures function call counts and cumulative execution time across full programs.

### 53. How would you write production-quality Python (packaging, logging, configuration, error handling, and large-scale data)?
* **Packaging & Config:** Structure code with `src/` layout and `pyproject.toml`, manage dependencies via lockfiles, and load environment-driven config via `pydantic-settings` (never hardcode secrets).
* **Logging & Errors:** Use structured `logging` (JSON logs with correlation IDs) instead of `print()`, catch specific exceptions with retries/timeouts, and fail fast on unrecoverable states.
* **Large Data Performance:** Stream records with generators, vectorize in-memory analytics with `pandas`/`Polars`, and scale out-of-core distributed workloads with `PySpark` or `Dask`.

### 54. What is Monkey Patching and when is it risky? *(Added)*
Monkey patching dynamically modifies or replaces attributes, methods, or functions on classes or modules at runtime (`module.func = custom_func`). While useful in unit tests (`monkeypatch` / `unittest.mock.patch`) or third-party hotfixes, overusing it in production creates hidden side effects, breaks static analysis, and complicates debugging.

### 55. What are Metaclasses and `type()` in Python? *(Added)*
In Python, classes themselves are objects created by a **metaclass**, with `type` serving as the default metaclass (`type(name, bases, dict)`). Custom metaclasses inherit from `type` and override `__new__` or `__init__` to automatically inspect, register, or transform class definitions at class-creation time (used in ORMs like Django/SQLAlchemy, though `__init_subclass__` or decorators are often simpler).