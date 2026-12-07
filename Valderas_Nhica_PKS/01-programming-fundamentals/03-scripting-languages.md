# 03 · Scripting Languages

> **Valderas_Nhica_PKS / 01-programming-fundamentals**  
> Modern JavaScript (ES6+), TypeScript, and Python — features, patterns, and cross-language comparisons.

---

## Table of Contents

1. [JavaScript — ES6+ Features](#1-javascript--es6-features)
2. [JavaScript — The DOM & Browser APIs](#2-javascript--the-dom--browser-apis)
3. [JavaScript — Async Patterns](#3-javascript--async-patterns)
4. [TypeScript — Static Typing Layer](#4-typescript--static-typing-layer)
5. [Python — Modern Idioms](#5-python--modern-idioms)
6. [Cross-Language Comparison Tables](#6-cross-language-comparison-tables)
7. [External References](#external-references)

---

## 1. JavaScript — ES6+ Features

### 1.1 Destructuring

```js
// Array destructuring
const [first, second, ...rest] = [10, 20, 30, 40, 50];
console.log(first);  // 10
console.log(rest);   // [30, 40, 50]

// Object destructuring
const { name, age, role = "user" } = { name: "Alice", age: 30 };
// `role` gets default value "user" since it's absent

// Rename while destructuring
const { name: userName, age: userAge } = { name: "Bob", age: 25 };
console.log(userName);  // "Bob"

// Nested destructuring
const { address: { city, zip } } = { address: { city: "Nairobi", zip: "00100" } };

// Function parameter destructuring
function display({ title, author = "Unknown" }) {
  console.log(`${title} by ${author}`);
}
```

### 1.2 Spread & Rest Operators

```js
// Spread — expand iterable
const nums  = [1, 2, 3];
const more  = [...nums, 4, 5, 6];   // [1, 2, 3, 4, 5, 6]

// Merge objects (last wins on conflict)
const defaults = { theme: "light", lang: "en" };
const custom   = { lang: "fr", fontSize: 14 };
const config   = { ...defaults, ...custom };
// { theme: "light", lang: "fr", fontSize: 14 }

// Clone (shallow)
const original = { a: 1, nested: { b: 2 } };
const clone    = { ...original };

// Rest — collect remaining args
function logger(level, ...messages) {
  messages.forEach(m => console.log(`[${level}] ${m}`));
}
logger("INFO", "Server started", "Listening on :3000");
```

### 1.3 Template Literals

```js
const name = "Alice";
const score = 95;

// Multi-line + interpolation
const report = `
  Student: ${name}
  Score:   ${score}
  Grade:   ${score >= 90 ? "A" : "B"}
`;

// Tagged templates (advanced)
function highlight(strings, ...values) {
  return strings.reduce((result, str, i) =>
    result + str + (values[i] ? `<b>${values[i]}</b>` : ""), "");
}
const html = highlight`Hello ${name}, your score is ${score}!`;
```

### 1.4 Symbols, Iterators & Generators

```js
// Symbol — unique primitive
const id = Symbol("id");
const obj = { [id]: 123, name: "Alice" };
obj[id];  // 123 — not enumerable in for...in

// Generator function — lazy sequence
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}

const fib = fibonacci();
fib.next().value;  // 0
fib.next().value;  // 1
fib.next().value;  // 1
fib.next().value;  // 2

// Custom iterable using Symbol.iterator
class Range {
  constructor(start, end) { this.start = start; this.end = end; }
  [Symbol.iterator]() {
    let current = this.start;
    const end   = this.end;
    return { next: () => current <= end
      ? { value: current++, done: false }
      : { done: true } };
  }
}
[...new Range(1, 5)];  // [1, 2, 3, 4, 5]
```

### 1.5 ES6+ Quick Reference

| Feature              | Syntax                                   | Purpose                              |
|----------------------|------------------------------------------|--------------------------------------|
| Arrow functions      | `(x) => x * 2`                           | Concise, lexical `this`              |
| Template literals    | `` `Hello ${name}` ``                    | String interpolation + multi-line    |
| Destructuring        | `const { a, b } = obj`                   | Unpack values                        |
| Spread               | `[...arr]` / `{...obj}`                  | Copy/merge iterables/objects         |
| Default params       | `fn(x = 10)`                             | Fallback values                      |
| Optional chaining    | `obj?.prop?.method?.()`                  | Safe nested access                   |
| Nullish coalescing   | `val ?? fallback`                        | Default when null/undefined          |
| Classes              | `class Dog extends Animal {}`            | OOP sugar over prototypes            |
| Modules              | `import / export`                        | Native module system                 |
| `Promise` / `async`  | `async fn() { await promise }`           | Async control flow                   |
| `Map` / `Set`        | `new Map()` / `new Set()`                | Keyed collection / unique values     |
| Logical assignment   | `a \|\|= b` / `a &&= b` / `a ??= b`     | Short-circuit assignment (ES2021)    |

---

## 2. JavaScript — The DOM & Browser APIs

### 2.1 Selecting & Manipulating Elements

```js
// Selecting elements
const btn   = document.getElementById("submit-btn");
const items = document.querySelectorAll(".list-item");  // NodeList
const first = document.querySelector("h1");

// Modifying content
first.textContent = "New Title";
first.innerHTML   = "<em>Italic Title</em>";  // beware XSS

// Modifying attributes & styles
btn.setAttribute("disabled", true);
btn.classList.add("active");
btn.classList.toggle("hidden");
btn.style.backgroundColor = "#f00";

// Creating & inserting elements
const li = document.createElement("li");
li.textContent = "New item";
document.querySelector("ul").appendChild(li);
```

### 2.2 Events & the Event Loop

```js
// Event listener
btn.addEventListener("click", function(event) {
  event.preventDefault();   // stop default browser action
  event.stopPropagation();  // stop bubbling to parent
  console.log("Clicked!", event.target);
});

// Event delegation — attach to parent, filter by target
document.querySelector("#list").addEventListener("click", (e) => {
  if (e.target.matches(".list-item")) {
    e.target.classList.toggle("done");
  }
});

// Common events
// "DOMContentLoaded"  — HTML parsed (before images load)
// "load"             — everything loaded
// "resize"           — window resized
// "keydown" / "keyup"— keyboard
// "submit"           — form submitted
// "input"            — input value changed
```

### 2.3 The Event Loop

```
┌──────────────────────────────────────────────────────────────────┐
│                    JavaScript Event Loop                         │
│                                                                  │
│   ┌──────────────┐       ┌───────────────────────────────────┐  │
│   │  Call Stack  │       │        Web APIs / Node APIs       │  │
│   │  ────────    │       │  (setTimeout, fetch, DOM events)  │  │
│   │  main()      │──────►│                                   │  │
│   │  console.log │       └──────────────┬────────────────────┘  │
│   └──────────────┘                      │ callbacks pushed       │
│          ▲                              ▼                        │
│          │              ┌──────────────────────────┐            │
│          │              │     Task Queue           │            │
│          │◄─────────────│  (Macro: setTimeout, IO) │            │
│          │              └──────────────────────────┘            │
│          │              ┌──────────────────────────┐            │
│          │◄─────────────│   Microtask Queue        │ (priority) │
│                         │  (Promise.then, queueMicrotask)       │
│                         └──────────────────────────┘            │
│                                                                  │
│   Execution Order: Call Stack → Microtasks → Macro Task → …     │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. JavaScript — Async Patterns

### 3.1 Callbacks → Promises → Async/Await Evolution

```js
// ❌ Callback hell
getUser(id, (err, user) => {
  if (err) return handleError(err);
  getPosts(user.id, (err, posts) => {
    if (err) return handleError(err);
    getComments(posts[0].id, (err, comments) => {
      // pyramid of doom continues...
    });
  });
});

// ✅ Promises — chainable
getUser(id)
  .then(user => getPosts(user.id))
  .then(posts => getComments(posts[0].id))
  .then(comments => render(comments))
  .catch(handleError)
  .finally(() => setLoading(false));

// ✅✅ Async/Await — most readable
async function loadData(userId) {
  try {
    const user     = await getUser(userId);
    const posts    = await getPosts(user.id);
    const comments = await getComments(posts[0].id);
    render(comments);
  } catch (err) {
    handleError(err);
  } finally {
    setLoading(false);
  }
}
```

### 3.2 Promise Combinators

```js
// Promise.all — all must succeed (fails fast)
const [user, prefs, stats] = await Promise.all([
  fetchUser(id),
  fetchPreferences(id),
  fetchStats(id),
]);

// Promise.allSettled — wait for all, regardless of failure
const results = await Promise.allSettled([fetch(urlA), fetch(urlB)]);
results.forEach(r =>
  r.status === "fulfilled" ? use(r.value) : log(r.reason)
);

// Promise.race — first to settle wins
const fast = await Promise.race([fetch(primary), fetch(mirror)]);

// Promise.any — first to fulfil (ignores rejections)
const first = await Promise.any([mirror1(), mirror2(), mirror3()]);
```

---

## 4. TypeScript — Static Typing Layer

### 4.1 Basic Types & Type Annotations

```ts
// Primitives
let name:    string  = "Alice";
let age:     number  = 30;
let active:  boolean = true;
let nothing: null    = null;
let undef:   undefined;

// Arrays
let nums:   number[]        = [1, 2, 3];
let strs:   Array<string>   = ["a", "b"];

// Tuple — fixed length, fixed types
let pair: [string, number] = ["Alice", 30];

// Enum
enum Direction { Up, Down, Left, Right }
const dir: Direction = Direction.Up;

// any (escape hatch — avoid), unknown (safer escape hatch)
let risky:  any     = fetchData();
let safer:  unknown = fetchData();
if (typeof safer === "string") safer.toUpperCase();  // type narrowing required
```

### 4.2 Interfaces & Type Aliases

```ts
// Interface — describe object shape (open, extendable)
interface User {
  id:      number;
  name:    string;
  email:   string;
  role?:   "admin" | "user";  // optional
  readonly createdAt: Date;   // immutable
}

// Extending interfaces
interface AdminUser extends User {
  permissions: string[];
}

// Type alias — can describe any type
type Point = { x: number; y: number };
type ID    = string | number;          // union
type Maybe<T> = T | null | undefined;  // generic alias

// Interface vs Type alias
// | Feature         | interface  | type alias |
// |-----------------|------------|------------|
// | Extendable      | ✅ extends | ✅ & (intersection) |
// | Declaration merge | ✅       | ❌         |
// | Can alias primitives | ❌   | ✅         |
// | Preference      | Objects/classes | Unions, primitives |
```

### 4.3 Generics

```ts
// Generic function
function identity<T>(arg: T): T { return arg; }
identity<string>("hello");
identity(42);           // inferred as number

// Generic interface
interface ApiResponse<T> {
  data:    T;
  status:  number;
  message: string;
}
type UserResponse = ApiResponse<User>;

// Generic class
class Stack<T> {
  private items: T[] = [];
  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
  get size(): number { return this.items.length; }
}

// Constraints
function getLength<T extends { length: number }>(arg: T): number {
  return arg.length;
}
getLength("hello");   // 5
getLength([1,2,3]);   // 3

// keyof — type-safe key access
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

### 4.4 Type Guards & Narrowing

```ts
// typeof guard
function process(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();  // TS knows it's string here
  }
  return value.toFixed(2);       // TS knows it's number here
}

// instanceof guard
function formatDate(d: Date | string): string {
  if (d instanceof Date) return d.toISOString();
  return d;
}

// in guard
interface Cat { meow(): void; }
interface Dog { bark(): void; }
function speak(animal: Cat | Dog) {
  if ("meow" in animal) animal.meow();
  else animal.bark();
}

// Discriminated unions (tagged unions)
type Result<T> =
  | { status: "success"; data: T }
  | { status: "error";   error: string };

function handle<T>(result: Result<T>) {
  switch (result.status) {
    case "success": return result.data;   // T is known
    case "error":   throw new Error(result.error);
  }
}

// User-defined type guard (type predicate)
function isString(value: unknown): value is string {
  return typeof value === "string";
}
```

### 4.5 Utility Types

| Utility Type           | Description                                            | Example                                          |
|------------------------|--------------------------------------------------------|--------------------------------------------------|
| `Partial<T>`           | All properties optional                                | `Partial<User>` — all fields optional            |
| `Required<T>`          | All properties required                                | `Required<Partial<User>>`                        |
| `Readonly<T>`          | All properties immutable                               | `Readonly<User>`                                 |
| `Pick<T, K>`           | Select subset of properties                            | `Pick<User, "id" \| "name">`                     |
| `Omit<T, K>`           | Exclude properties                                     | `Omit<User, "password">`                         |
| `Record<K, V>`         | Object type with keys K and values V                   | `Record<string, number>`                         |
| `Exclude<T, U>`        | Remove union members assignable to U                   | `Exclude<"a"\|"b"\|"c", "a">` → `"b"\|"c"`      |
| `Extract<T, U>`        | Keep only members assignable to U                      | `Extract<string\|number, string>` → `string`     |
| `NonNullable<T>`       | Remove null and undefined                              | `NonNullable<string \| null>` → `string`         |
| `ReturnType<T>`        | Extract return type of a function type                 | `ReturnType<typeof fn>`                          |
| `Parameters<T>`        | Extract parameter types as tuple                       | `Parameters<typeof fn>`                          |

```ts
// Practical example — partial update pattern
type UpdatePayload<T> = Partial<Omit<T, "id" | "createdAt">>;

async function updateUser(id: number, data: UpdatePayload<User>) {
  return await db.users.update(id, data);
}
```

---

## 5. Python — Modern Idioms

### 5.1 List Comprehensions

```python
# Basic: [expression for item in iterable if condition]
squares    = [x ** 2 for x in range(10)]
evens      = [x for x in range(20) if x % 2 == 0]
even_sq    = [x ** 2 for x in range(10) if x % 2 == 0]

# Nested comprehensions
matrix     = [[i * j for j in range(1, 4)] for i in range(1, 4)]

# Dict comprehension
word_len   = {word: len(word) for word in ["apple", "fig", "kiwi"]}

# Set comprehension
unique_len = {len(w) for w in ["apple", "fig", "kiwi"]}  # {3, 4, 5}

# Generator expression (lazy — memory efficient)
total      = sum(x ** 2 for x in range(1_000_000))

# Walrus operator (:= ) — assign and test (Python 3.8+)
while chunk := file.read(8192):
    process(chunk)
```

### 5.2 Decorators

Decorators are higher-order functions that wrap another function to extend or modify its behaviour.

```python
import functools
import time

# 1. Basic decorator
def timer(func):
    @functools.wraps(func)       # preserves func metadata
    def wrapper(*args, **kwargs):
        start  = time.perf_counter()
        result = func(*args, **kwargs)
        end    = time.perf_counter()
        print(f"{func.__name__} ran in {end - start:.4f}s")
        return result
    return wrapper

@timer
def slow_operation():
    time.sleep(0.5)
    return "done"

slow_operation()  # slow_operation ran in 0.5002s

# 2. Decorator with arguments
def retry(times=3, delay=1.0):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == times:
                        raise
                    print(f"Attempt {attempt} failed: {e}. Retrying...")
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(times=3, delay=2.0)
def fetch_data(url: str):
    # may raise on failure
    ...

# 3. Class-based decorator
class memoize:
    def __init__(self, func):
        functools.update_wrapper(self, func)
        self.func  = func
        self.cache = {}

    def __call__(self, *args):
        if args not in self.cache:
            self.cache[args] = self.func(*args)
        return self.cache[args]

@memoize
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

### 5.3 Virtual Environments & Package Management

```bash
# Create a virtual environment
python3 -m venv .venv

# Activate
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate.bat       # Windows CMD
.venv\Scripts\Activate.ps1       # Windows PowerShell

# Deactivate
deactivate

# pip — package installer
pip install requests              # install package
pip install requests==2.31.0     # specific version
pip install "requests>=2.28,<3"  # version range

pip list                          # installed packages
pip show requests                 # package info
pip freeze > requirements.txt     # snapshot dependencies
pip install -r requirements.txt   # install from snapshot

# Upgrade
pip install --upgrade pip
pip install --upgrade requests
```

```
# requirements.txt example
requests>=2.28.0
flask==3.0.0
sqlalchemy~=2.0        # compatible release: >=2.0, <3.0
pytest>=7.0
black                  # dev tool — format checker
```

### 5.4 Python Tooling Quick Reference

| Tool        | Purpose                              | Command                       |
|-------------|--------------------------------------|-------------------------------|
| `pip`       | Package installation                 | `pip install package`         |
| `venv`      | Virtual environments (stdlib)        | `python -m venv .venv`        |
| `pipenv`    | Manages venv + Pipfile               | `pipenv install package`      |
| `poetry`    | Dependency & packaging management    | `poetry add package`          |
| `black`     | Code formatter (opinionated)         | `black .`                     |
| `ruff`      | Fast linter (replaces flake8+isort)  | `ruff check .`                |
| `mypy`      | Static type checker                  | `mypy src/`                   |
| `pytest`    | Testing framework                    | `pytest tests/`               |

---

## 6. Cross-Language Comparison Tables

### 6.1 Core Syntax Comparison

| Concept            | JavaScript (ES6+)              | TypeScript                      | Python                        |
|--------------------|--------------------------------|---------------------------------|-------------------------------|
| Variable           | `let x = 1`                    | `let x: number = 1`             | `x = 1`                       |
| Constant           | `const PI = 3.14`              | `const PI: number = 3.14`       | `PI = 3.14` (convention)      |
| String template    | `` `Hi ${name}` ``             | `` `Hi ${name}` ``              | `f"Hi {name}"`                |
| Arrow/Lambda       | `x => x * 2`                   | `(x: number): number => x * 2`  | `lambda x: x * 2`             |
| Null check         | `val ?? "default"`             | `val ?? "default"`              | `val or "default"`            |
| Optional chain     | `obj?.prop`                    | `obj?.prop`                     | N/A (use `getattr`)           |
| Async function     | `async function f() {}`        | `async function f(): Promise<T>`| `async def f():`              |
| Await              | `await promise`                | `await promise`                 | `await coroutine`             |
| Import             | `import { x } from "m"`        | `import { x } from "m"`         | `from module import x`        |
| Type annotation    | N/A (runtime only)             | `let x: string`                 | `x: str` (hint only)          |
| List/array literal | `[1, 2, 3]`                    | `[1, 2, 3]` (typed)             | `[1, 2, 3]`                   |
| Dictionary/object  | `{ key: value }`               | `{ key: value }` (typed)        | `{"key": value}`              |

### 6.2 Async Comparison

| Feature              | JavaScript          | TypeScript          | Python                     |
|----------------------|---------------------|---------------------|----------------------------|
| Async function       | `async function`    | `async function`    | `async def`                |
| Return type          | `Promise<T>`        | `Promise<T>`        | `Coroutine` / `Awaitable`  |
| Await keyword        | `await`             | `await`             | `await`                    |
| Run async in main    | Top-level `await`   | Top-level `await`   | `asyncio.run(main())`      |
| Parallel exec        | `Promise.all([])`   | `Promise.all([])`   | `asyncio.gather(*coros)`   |
| Streaming values     | `ReadableStream`    | `AsyncGenerator`    | `async for` + `AsyncGen`   |

### 6.3 Error Handling Comparison

```js
// JavaScript / TypeScript
try {
  const data = JSON.parse(rawText);
} catch (e) {
  if (e instanceof SyntaxError) console.error("Bad JSON");
  else throw e;
} finally {
  cleanup();
}
```

```python
# Python
try:
    data = json.loads(raw_text)
except json.JSONDecodeError as e:
    print(f"Bad JSON: {e}")
except Exception as e:
    raise
else:
    process(data)   # runs only if no exception
finally:
    cleanup()
```

---

## External References

- [MDN — JavaScript (ES6+) Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [TypeScript Handbook — typescriptlang.org](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Python 3 Docs — functools & decorators](https://docs.python.org/3/library/functools.html)

---

← [Back to README](../README.md) · [← 02 — Dart Essentials](./02-dart-essentials.md) · Next: [04 — Version Control](./04-version-control.md) →
