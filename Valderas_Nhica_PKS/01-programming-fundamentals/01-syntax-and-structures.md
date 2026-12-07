# 01 · Syntax & Structures

> **Valderas_Nhica_PKS / 01-programming-fundamentals**  
> Core programming concepts applicable across languages, with focus on JavaScript and Python comparisons.

---

## Table of Contents

1. [Variables — Types, Declaration & Scope](#1-variables--types-declaration--scope)
2. [Control Flow](#2-control-flow)
3. [Functions](#3-functions)
4. [Object-Oriented Programming](#4-object-oriented-programming)
5. [Modular Design](#5-modular-design)
6. [External References](#external-references)

---

## 1. Variables — Types, Declaration & Scope

### 1.1 Primitive Data Types

| Type      | JavaScript Example         | Python Example          | Notes                              |
|-----------|---------------------------|-------------------------|------------------------------------|
| Integer   | `let n = 42;`             | `n = 42`                | JS numbers are always floats       |
| Float     | `let f = 3.14;`           | `f = 3.14`              | Python distinguishes int vs float  |
| String    | `let s = "hello";`        | `s = "hello"`           | Both support interpolation         |
| Boolean   | `let b = true;`           | `b = True`              | JS lowercase; Python uppercase     |
| Null/None | `let x = null;`           | `x = None`              | JS also has `undefined`            |
| Array/List| `let a = [1, 2, 3];`      | `a = [1, 2, 3]`         | JS: Array; Python: list            |
| Object/Dict| `let o = {k: "v"};`      | `o = {"k": "v"}`        | JS: plain object; Python: dict     |

### 1.2 `var` vs `let` vs `const` (JavaScript)

```
┌──────────┬─────────────┬───────────────┬─────────────────────────────────┐
│ Keyword  │ Re-declare  │ Re-assign     │ Scope                           │
├──────────┼─────────────┼───────────────┼─────────────────────────────────┤
│ var      │ ✅ Yes      │ ✅ Yes        │ Function scope (hoisted)        │
│ let      │ ❌ No       │ ✅ Yes        │ Block scope ({ })               │
│ const    │ ❌ No       │ ❌ No (value) │ Block scope — ref is immutable  │
└──────────┴─────────────┴───────────────┴─────────────────────────────────┘
```

```js
// var — hoisted, function scoped (avoid in modern code)
function oldStyle() {
  if (true) { var x = 10; }
  console.log(x); // 10 — leaks out of if block!
}

// let — block scoped, mutable
function modern() {
  if (true) { let y = 20; }
  // console.log(y); // ReferenceError — y not accessible here
}

// const — block scoped, immutable binding
const PI = 3.14159;
// PI = 3; // TypeError
const obj = { name: "Alice" };
obj.name = "Bob";  // ✅ Object contents can still change
```

### 1.3 Python Variables

Python is **dynamically typed** — no declaration keyword needed:

```python
# Simple assignment
name = "Alice"
age  = 30
pi   = 3.14159

# Type hints (Python 3.5+) — optional but recommended
def greet(name: str, age: int) -> str:
    return f"Hello {name}, you are {age} years old."

# Constants — convention only (no enforced immutability)
MAX_SIZE = 100   # ALL_CAPS signals "treat as constant"
```

### 1.4 Scope Rules Compared

```
┌───────────────────────────────────────────────────────┐
│              SCOPE HIERARCHY                          │
│                                                       │
│  JavaScript (ES6)          Python (LEGB)              │
│  ─────────────────         ─────────────              │
│  ┌─────────────────┐       ┌──────────────────┐       │
│  │  Global / Module│       │  Built-in (B)    │       │
│  │  ┌─────────────┐│       │  ┌──────────────┐│       │
│  │  │  Function   ││       │  │  Global (G)  ││       │
│  │  │  ┌─────────┐││       │  │  ┌──────────┐││       │
│  │  │  │  Block  │││       │  │  │Enclosing ││││      │
│  │  │  │  (let/  │││       │  │  │  (E)     ││││      │
│  │  │  │  const) │││       │  │  │ ┌───────┐││││      │
│  │  │  └─────────┘││       │  │  │ │Local  │││││      │
│  │  └─────────────┘│       │  │  │ │  (L)  │││││      │
│  └─────────────────┘       └──┘  └─┘└───────┘┘└┘      │
└───────────────────────────────────────────────────────┘
```

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)   # local
    inner()
    print(x)       # enclosing

outer()
print(x)           # global
```

---

## 2. Control Flow

### 2.1 Conditionals — `if / else if / else`

**JavaScript:**

```js
const score = 85;

if (score >= 90) {
  console.log("A");
} else if (score >= 80) {
  console.log("B");   // ← prints this
} else if (score >= 70) {
  console.log("C");
} else {
  console.log("F");
}

// Ternary
const grade = score >= 60 ? "Pass" : "Fail";

// Nullish coalescing (??): use default when null/undefined
const username = null;
console.log(username ?? "Guest");  // "Guest"
```

**Python:**

```python
score = 85

if score >= 90:
    print("A")
elif score >= 80:
    print("B")    # ← prints this
elif score >= 70:
    print("C")
else:
    print("F")

# Ternary (conditional expression)
grade = "Pass" if score >= 60 else "Fail"
```

### 2.2 Switch / Match

**JavaScript — switch:**

```js
const day = "Monday";

switch (day) {
  case "Saturday":
  case "Sunday":
    console.log("Weekend!");
    break;
  case "Monday":
    console.log("Start of week");
    break;
  default:
    console.log("Weekday");
}
```

**Python — match (3.10+):**

```python
day = "Monday"

match day:
    case "Saturday" | "Sunday":
        print("Weekend!")
    case "Monday":
        print("Start of week")
    case _:
        print("Weekday")
```

### 2.3 Loops

#### `for` loop

```js
// JS — traditional for
for (let i = 0; i < 5; i++) {
  console.log(i);  // 0 1 2 3 4
}

// JS — for...of (iterates values)
const fruits = ["apple", "banana", "cherry"];
for (const fruit of fruits) {
  console.log(fruit);
}

// JS — for...in (iterates keys/indices)
const person = { name: "Alice", age: 30 };
for (const key in person) {
  console.log(`${key}: ${person[key]}`);
}
```

```python
# Python — for with range
for i in range(5):
    print(i)  # 0 1 2 3 4

# Python — for over iterable
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# Python — enumerate (index + value)
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")
```

#### `while` loop

```js
// JS
let count = 0;
while (count < 3) {
  console.log(count);
  count++;
}

// do...while — always executes body at least once
do {
  console.log("runs once even if condition is false");
} while (false);
```

```python
# Python
count = 0
while count < 3:
    print(count)
    count += 1

# Break / continue
for n in range(10):
    if n == 3:
        continue   # skip 3
    if n == 7:
        break      # stop at 7
    print(n)
```

### 2.4 Loop Control Summary

| Statement  | Effect                                  |
|------------|-----------------------------------------|
| `break`    | Exit the loop immediately               |
| `continue` | Skip the rest of the current iteration |
| `return`   | Exit function (also exits inner loop)   |

---

## 3. Functions

### 3.1 Declaration Styles (JavaScript)

```js
// 1. Function Declaration — hoisted
function add(a, b) {
  return a + b;
}

// 2. Function Expression — not hoisted
const multiply = function(a, b) {
  return a * b;
};

// 3. Arrow Function — concise, lexical `this`
const square = (x) => x * x;
const greet  = (name) => {
  const msg = `Hello, ${name}!`;
  return msg;
};

// Implicit return for single-expression arrows
const double = x => x * 2;
```

### 3.2 Parameters & Return Values

```js
// Default parameters
function power(base, exp = 2) {
  return base ** exp;
}
power(3);      // 9
power(3, 3);   // 27

// Rest parameters (...args)
function sum(...nums) {
  return nums.reduce((acc, n) => acc + n, 0);
}
sum(1, 2, 3, 4);  // 10

// Destructuring in parameters
function display({ name, age = 0 }) {
  console.log(`${name} is ${age}`);
}
display({ name: "Alice", age: 30 });
```

```python
# Python — default arguments
def power(base, exp=2):
    return base ** exp

# *args — variable positional
def sum_all(*nums):
    return sum(nums)

# **kwargs — variable keyword
def describe(**attrs):
    for k, v in attrs.items():
        print(f"{k} = {v}")

describe(name="Alice", role="dev")
```

### 3.3 Closures

A **closure** is a function that "remembers" its outer scope even after that scope has exited.

```js
function makeCounter(start = 0) {
  let count = start;          // captured variable
  return {
    increment: () => ++count,
    decrement: () => --count,
    value:     () => count,
  };
}

const counter = makeCounter(10);
counter.increment();  // 11
counter.increment();  // 12
counter.value();      // 12
```

```python
def make_multiplier(factor):
    def multiplier(x):
        return x * factor   # `factor` is closed over
    return multiplier

double = make_multiplier(2)
triple = make_multiplier(3)
double(5)   # 10
triple(5)   # 15
```

### 3.4 Arrow Functions vs Regular Functions

| Feature              | Arrow Function (`=>`)       | Regular Function          |
|----------------------|-----------------------------|---------------------------|
| `this` binding       | Lexical (inherits outer)    | Dynamic (own `this`)      |
| `arguments` object   | ❌ Not available            | ✅ Available              |
| Used as constructor  | ❌ Cannot `new` it          | ✅ Allowed                |
| Implicit return      | ✅ For single expressions   | ❌ Must use `return`      |
| Best for             | Callbacks, short utilities  | Methods, constructors     |

```js
const obj = {
  name: "Alice",
  // Regular method — this refers to obj
  greetRegular: function() { return `Hi, I'm ${this.name}`; },
  // Arrow — this refers to outer scope (not obj!)
  greetArrow: () => `Hi, I'm ${this.name}`,  // undefined
};
```

---

## 4. Object-Oriented Programming

### 4.1 Classes & Instantiation

```js
// JavaScript (ES6 class syntax)
class Animal {
  // Private field (ES2022)
  #sound;

  constructor(name, sound) {
    this.name  = name;   // public
    this.#sound = sound; // private
  }

  speak() {
    return `${this.name} says ${this.#sound}!`;
  }

  // Static method — called on the class, not an instance
  static kingdom() {
    return "Animalia";
  }
}

const dog = new Animal("Rex", "Woof");
dog.speak();           // "Rex says Woof!"
Animal.kingdom();      // "Animalia"
```

```python
class Animal:
    kingdom = "Animalia"          # class variable (shared)

    def __init__(self, name: str, sound: str):
        self.name   = name        # public instance variable
        self._sound = sound       # convention: "protected"
        self.__id   = id(self)    # name-mangled "private"

    def speak(self) -> str:
        return f"{self.name} says {self._sound}!"

    @classmethod
    def get_kingdom(cls) -> str:
        return cls.kingdom

    @staticmethod
    def is_animal() -> bool:
        return True

dog = Animal("Rex", "Woof")
dog.speak()                 # "Rex says Woof!"
Animal.get_kingdom()        # "Animalia"
```

### 4.2 Inheritance

```js
class Dog extends Animal {
  #breed;

  constructor(name, breed) {
    super(name, "Woof");  // must call super() first
    this.#breed = breed;
  }

  info() {
    return `${this.name} (${this.#breed})`;
  }

  // Override parent method
  speak() {
    return super.speak() + " 🐾";
  }
}

const lab = new Dog("Buddy", "Labrador");
lab.speak();   // "Buddy says Woof! 🐾"
lab.info();    // "Buddy (Labrador)"
lab instanceof Animal;  // true
```

```python
class Dog(Animal):
    def __init__(self, name: str, breed: str):
        super().__init__(name, "Woof")
        self.breed = breed

    def info(self) -> str:
        return f"{self.name} ({self.breed})"

    def speak(self) -> str:
        return super().speak() + " 🐾"

lab = Dog("Buddy", "Labrador")
lab.speak()              # "Buddy says Woof! 🐾"
isinstance(lab, Animal)  # True
```

### 4.3 Encapsulation & Getters / Setters

```js
class BankAccount {
  #balance = 0;

  get balance() { return this.#balance; }

  deposit(amount) {
    if (amount <= 0) throw new Error("Amount must be positive");
    this.#balance += amount;
  }

  withdraw(amount) {
    if (amount > this.#balance) throw new Error("Insufficient funds");
    this.#balance -= amount;
  }
}
```

```python
class BankAccount:
    def __init__(self):
        self.__balance = 0.0   # private

    @property
    def balance(self) -> float:
        return self.__balance

    @balance.setter
    def balance(self, value: float):
        raise AttributeError("Use deposit/withdraw methods")

    def deposit(self, amount: float):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self.__balance += amount
```

### 4.4 OOP Pillars at a Glance

```
┌──────────────────┬──────────────────────────────────────────────────────┐
│ Pillar           │ Description & Mechanism                              │
├──────────────────┼──────────────────────────────────────────────────────┤
│ Encapsulation    │ Hide internal state; expose only via methods/props   │
│ Abstraction      │ Expose what's needed; hide implementation details    │
│ Inheritance      │ Subclass reuses & extends superclass behavior        │
│ Polymorphism     │ Same interface, different implementations            │
└──────────────────┴──────────────────────────────────────────────────────┘
```

---

## 5. Modular Design

### 5.1 JavaScript Modules (ES Modules)

```js
// math.js — named exports
export const PI = 3.14159;

export function add(a, b) { return a + b; }
export function subtract(a, b) { return a - b; }

// Default export (one per module)
export default class Calculator {
  add(a, b) { return a + b; }
}
```

```js
// main.js — imports
import Calculator, { PI, add } from "./math.js";
import * as MathUtils from "./math.js";  // namespace import

const calc = new Calculator();
console.log(add(2, 3));          // 5
console.log(MathUtils.PI);       // 3.14159
```

### 5.2 CommonJS (Node.js legacy)

```js
// utils.js
module.exports = {
  add: (a, b) => a + b,
  PI: 3.14159,
};

// app.js
const { add, PI } = require("./utils");
```

### 5.3 Python Modules & Packages

```python
# math_utils.py
PI = 3.14159

def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

# __all__ controls `from module import *`
__all__ = ["add", "subtract"]
```

```python
# main.py — importing
import math_utils                    # access as math_utils.add()
from math_utils import add, PI       # direct access
from math_utils import add as plus   # aliased

# Package structure
# my_package/
# ├── __init__.py       ← marks directory as a package
# ├── module_a.py
# └── sub_pkg/
#     ├── __init__.py
#     └── module_b.py

from my_package.sub_pkg.module_b import some_function
```

### 5.4 Module System Comparison

| Feature              | ES Modules (JS)               | CommonJS (Node)          | Python                   |
|----------------------|-------------------------------|--------------------------|--------------------------|
| Import syntax        | `import x from "m"`           | `const x = require("m")` | `import x` / `from m import x` |
| Export syntax        | `export` / `export default`   | `module.exports`         | No keyword needed         |
| Loading              | Static (compile-time)         | Dynamic (runtime)        | Static                    |
| Circular imports     | Handled (live bindings)       | Handled (may be partial) | Handled (may be partial)  |
| File extension       | `.mjs` or `"type":"module"`   | `.js` (default)          | `.py`                     |

---

## External References

- [MDN — JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
- [Python Official Documentation — The Python Tutorial](https://docs.python.org/3/tutorial/index.html)
- [Eloquent JavaScript — Functions (free online book)](https://eloquentjavascript.net/03_functions.html)

---

← [Back to README](../README.md) · Next: [02 — Dart Essentials](./02-dart-essentials.md) →
